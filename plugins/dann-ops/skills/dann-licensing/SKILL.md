---
name: dann-licensing
description: 'Find, install and verify a DANN licence: the tier and add-ons an installation has, what each includes, and what to buy for a missing feature. Use before guiding any licensed feature, or when one is refused. Triggers: "which tier am I on", "/actuator/license", "DANN_LICENSE_KEY", "feature not licensed", "DANN-70008".'
---

# DANN licensing

Applies to DANN `2027.1.x`. Confirm the version of the service you are about to touch and stop if it is outside
`2027.1.x`; for a `2027.0.x` service use this plugin's release `2027.0.0`:

```bash
curl -H "Authorization: Bearer $DANN_SECURITY_MONITORING_TOKEN" http://<service>:8080/actuator/info
# → build.version, e.g. "2027.1.0". A one-shot dann-worker run serves nothing: its version is the image tag.
```

[reference.md](./reference.md) holds the full tier and add-on tables, every field of `/actuator/license`, the
flag-to-tier table, and the symptom → cause → what-adds-it table. Open it to name a tier from the flags or to match a
refusal.

## Tiers in one line each

Each tier includes the ones below it. **Free** (no licence): `client_credentials`, RS256. **Basic**: people sign in
(authorization code with PKCE, OpenID Connect, ES256, the Identity Connector, upstream OpenID Providers).
**Business**: control and strengthen sign-in (token revocation, password reset, self-service, sign-in strength,
signed assertions, hybrid and implicit flows, passkeys, authenticator app, account switching, custom attributes).
**Business Advanced**: the gateway, field-level encryption, DANN Rules, the Envoy check, attached connectors, further
signing algorithms, both add-ons. **Add-ons** beside a tier: **Audit** (the audit trail) and **eID** (a non-OIDC eID
such as Swedish BankID; needs Basic). Enterprise is quoted.

## How the other skills use this one

Every other skill names the tier its feature needs. Establish the tier first. If the feature is off:

1. **Say so first**, in plain words: what will not work, and why.
2. **Name the smallest thing that adds it**: the tier, or the add-on where one exists. Point at
   <https://www.dann.se/pricing>; never quote a price.
3. **Then help if asked**: say which steps the console and admin API will refuse (`403`) until the new licence is
   installed, and which (reading, removing, turning off) never are.

Never present a gated feature as broken, never suggest working around a gate, and on a paid tier never volunteer an
upsell.

## Traps

1. **No licence is the Free tier, not permissive.** No key, a blank one, or an invalid, tampered, expired or revoked one runs
   as the Free tier: `client_credentials` and RS256 only. Nothing crashes; people cannot sign in. It never
   escalates.
2. **Changing a licence needs a restart.** There is no install endpoint, and a new key is read only at start.
3. **A licence covers one release year and every earlier one.** A build newer than its year
   refuses to start with `DANN-70008`; a rolling update leaves the old instances serving. Install the new year's
   licence first, then move the image. A paid licence has no end date. A trial licence (Business Advanced, one month)
   has one: past it every service runs as the Free tier, without a restart (`DANN-70011`).
4. **A licence this build cannot use** is refused with `DANN-70010` and the Free default runs: upgrade to the release
   the licence was issued for, or ask for a licence for this build.
5. **JWKS and OAuth AS metadata are never gated**; only `/.well-known/openid-configuration` needs OpenID. Their being
   reachable says nothing about the tier.
6. **"Won't start" and "refused" are different shapes.** `dann-gateway` (Business Advanced),
   `dann-bankid-authentication` (eID), `dann-ldap-authentication` (Basic) and any service with
   `DANN_ENCRYPT_MODE=STRICT` (Business Advanced, `DANN-90002`) refuse to start. So does `dann-rules` (Business
   Advanced); it opens its Envoy check port only if its licence has the Envoy check. Everything else starts and refuses the act.
7. **To a client or person an unlicensed feature does not exist**: a path answers `404`, an act as the standard refuses
   the unsupported (`openid` without OpenID is `invalid_scope`). Only the operator gets `403`; the operator log names
   `DANN-70007` and the flag.
8. **A licence gates the act, not what exists.** After a lapse or downgrade, saved settings keep working and held
   passkeys still sign in; only adding or changing the gated value is refused, never turning off or removing.
   Exception: a realm whose signing algorithm the licence lacks stops issuing tokens (`400 invalid_request`) until
   moved to one it has.
9. **One licence covers one installation**, whatever its tier; it counts neither organisations nor realms.

## Find the tier

```bash
curl -H "Authorization: Bearer $DANN_SECURITY_MONITORING_TOKEN" http://access:8080/actuator/license
```

Read `source` (`FILE`, `ENV`, `DEFAULT`: is the mounted secret picked up?), then `licenseStatus` and `effective`
(`false` means Free flags whatever the licence claims), then `releaseYear` against the image tag, then the flags.
⚠️ `source: FILE` with only Free flags where a paid licence was expected: the licence could not be used. Ask for the
licence again.

From the command line: `dann licence show` (`dann-command-line` skill).

**Default action:** run the info and licence curls. If `effective` is `false` or `source` is `DEFAULT` when a paid
licence was expected, report that before changing anything.

## Installing the key (the file wins)

| Source | Variable | Default |
| :--- | :--- | :--- |
| Mounted file **(preferred)** | `DANN_LICENSE_KEY_FILE` | `/run/secrets/dann-license-key` |
| Environment | `DANN_LICENSE_KEY` | — |

The file wins when present and non-blank; whitespace is stripped. Prefer it: it keeps the blob out of the process
environment. The licence is a base64 blob issued on purchase; you do not mint it. Give every service the same licence.
Every service runs as uid and gid `65532`: the file must be readable by that user.

```yaml
services:
  access:
    image: dannsoft/dann-access:2027.1.0
    secrets:
      - dann-license-key            # mounts at /run/secrets/dann-license-key
secrets:
  dann-license-key:
    file: ./license.key
```

Then restart every service and check `/actuator/license` on each.
