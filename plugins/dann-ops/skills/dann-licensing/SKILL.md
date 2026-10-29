---
name: dann-licensing
description: 'Install, verify, and reason about a DANN licence: which tier and add-ons an installation is on, what that tier lets it do, and what to buy for a feature it lacks. Use before guiding any licensed feature, when a licensed capability is not working (OIDC/discovery denied, a connector or upstream sign-in refused, a JWT algorithm rejected, the gateway will not start), when confirming a licence file is picked up, when a new release will not start on an old licence, or when an operator asks what a tier includes or how to get a feature. Triggers on: "license not working", "which tier am I on", "do I need to buy", "what does Business include", "upgrade my licence", "OIDC returns 403", "install a DANN license", "verify the license", "which features are enabled", "actuator/license", "DANN_LICENSE_KEY", "feature not licensed", "DANN-70007", "DANN-70008", "ES256 rejected".'
---

# DANN licensing

Applies to DANN `2026.0.x`. Before acting on anything below, confirm the version of the service you are about to touch
and stop if it is outside that range:

```bash
curl -H "Authorization: Bearer $DANN_SECURITY_MONITORING_TOKEN" http://<service>:8080/actuator/info
# → build.version, e.g. "2026.0.4". A one-shot dann-worker run serves nothing: its version is the image tag.
```

## How the other DANN skills use this one

Every other skill in this plugin names the tier its feature needs. Before walking an operator through configuring a
licensed feature, establish the tier (below). If the feature is off:

1. **Say so first**, in plain words: what will not work, and why ("your licence is Basic; requiring a stronger
   sign-in on a system is a Business feature").
2. **Name the smallest thing that adds it**: the tier, or the add-on where one exists (an add-on is cheaper than
   moving up a tier). Point at <https://www.dann.se/pricing> for prices; never quote a price yourself.
3. **Then help anyway if asked**: configuration they prepare now is refused with `403` where DANN gates the act, so
   say which steps will be refused until the new licence is installed, and which (reading, removing, turning off)
   never are.

Never present a gated feature as broken, and never suggest working around a gate. On a paid tier, do not volunteer
an upsell; answer the question, and mention a higher tier only when the operator wants something theirs lacks.

## Read this first: the traps

1. **No licence is not permissive; it is the Free tier.** With no key, a blank key, or one that is not valid,
   DANN has the **Free tier** only: the `client_credentials` grant and **RS256 signing only**.
   Nothing crashes; people simply cannot sign in, and OIDC "doesn't work" with no obvious cause.
2. **An invalid licence fails *closed* to the Free tier.** It never escalates, and a reachable endpoint proves nothing
   about entitlement.
3. **Changing a licence needs a restart.** There is no install endpoint; `GET /actuator/license` is read-only.
4. **A licence covers one release year and every earlier one.** It carries the year, not an expiry: a paid licence
   never expires. A build **newer** than the licence's year **refuses to start** with `DANN-70008`
   (`BUILD_NEWER_THAN_LICENSE`); a rolling update leaves the old instances serving. Moving to a new release year is
   buying that year's licence: install the new licence first, then move the image.
5. **JWKS and OAuth 2.0 AS metadata are never gated.** `/.well-known/jwks.json` and
   `/.well-known/oauth-authorization-server` serve the Free tier's `client_credentials`; only
   `/.well-known/openid-configuration` (OIDC discovery) needs OpenID. Their being reachable is not evidence of a tier.
6. **Some services refuse to start without their feature; the rest start and refuse the act.** `dann-gateway` needs
   the gateway (Business Advanced), `dann-bankid-authentication` the eID add-on, `dann-ldap-authentication` the
   Identity Connector (Basic), and any service with `DANN_ENCRYPT_MODE=STRICT` needs field-level encryption (Business
   Advanced; `DANN-90002`). Everything else starts and refuses the gated act. "Won't boot" and "is refused" are
   different failure shapes.
7. **A licence gates the act, not what already exists.** When a licence lapses or moves down a tier, settings already
   saved keep working (a saved least sign-in strength is still enforced, a door keeps its signed assertion, a realm
   that records access tokens keeps recording); only *adding or changing* the gated value is refused, and turning a
   feature off or removing it is not. Events an act produces are delivered on every tier. One exception: a realm
   whose signing algorithm the new licence lacks stops issuing tokens (`400 invalid_request`) until it is moved to
   one the licence has.
8. **One licence covers one installation**, whatever its tier. It counts neither organisations nor realms.

## Tiers and add-ons

A customer buys a tier, and any add-ons beside it. Each tier includes everything in the tiers below it.

| Tier | What it is for | Adds |
| :--- | :--- | :--- |
| **Free** (no licence) | Your systems authenticate to each other | `client_credentials` grant, RS256 signing |
| **Basic** | Your people sign in, through your own directory or identity provider | Authorization code with PKCE (and refresh tokens), OpenID Connect (id_token, discovery, UserInfo, ES256 signing, back-channel logout), Identity Connector (LDAP or your own REST connector), sign-in through an upstream OpenID Provider (Entra ID, Google Workspace, Freja, BankID Norge, MitID, …) |
| **Business** | Control sign-in, strengthen it, and cut it off | Token revocation (record access tokens, revoke one), password reset by code, self-service (profile page, invitations, password change, first password), a least sign-in strength per system, signed assertions for upstream doors (federated credential, `private_key_jwt`), hybrid and implicit flows |
| **Business Advanced** | Infrastructure and compliance | DANN Gateway, field-level encryption of personal data, signing algorithms beyond RS256 and ES256 (EdDSA, PS256, ES384, …), and both add-ons included |
| **Enterprise** | Quoted | Ask DANN |

| Add-on | Adds | May be bought with |
| :--- | :--- | :--- |
| **Audit** | The audit trail: every security event and every refusal, written | Free, Basic, Business (included in Business Advanced) |
| **eID** | The connector ceremony for an eID that is not OpenID Connect (e.g. Swedish BankID through `dann-bankid-authentication`), and the claims it answers | Basic, Business (included in Business Advanced); needs OpenID, so not Free |

Not licence-gated on any tier: passkeys and passwords in DANN's own store, the console, the worker, JWKS and AS
metadata, introspection, blocking or removing a person, revoking or narrowing a grant. An eID that speaks OpenID
Connect (Freja, BankID Norge, MitID) is an upstream door, so it needs Basic, not the eID add-on. The password grant
is refused on every tier.

## Find the tier

`GET /actuator/license` reports the **effective** entitlements, what enforcement reads. It is served by `dann-access`,
`dann-console` and `dann-gateway` (not by `dann-events` or `dann-worker`), and requires the monitoring token:

```bash
curl -H "Authorization: Bearer $DANN_SECURITY_MONITORING_TOKEN" http://access:8080/actuator/license
```

Read in order:

- **`source`**: `FILE`, `ENV` or `DEFAULT`. Answers "is my mounted secret picked up?". `DEFAULT` means neither source
  gave a key; `FILE`/`ENV` means one was given.
- **`licenseStatus`**: `VALID`, `TAMPERED` (the licence is not valid, `DANN-70009`) or `REVOKED`.
- **`effective`**: `true` only when `licenseStatus` is `VALID`. When `false`, the flags below are the Free default,
  not what the licence claims.
- ⚠️ **A blob that cannot be read at all** (truncated, mis-pasted) reports `source: FILE` (or `ENV`),
  `licenseStatus: VALID`, `effective: true`, and Free flags only. So `source` says a key was given while every paid flag is `false`. That is this case; the console's
  `GET /actuator/health/installation` shows its `license` contributor `DOWN`. Ask for the licence again.
- **`releaseYear`**: the newest release year the licence covers. Compare it with the image tag's year.
- **`licenseId`**, **`orderNumber`**, **`customerNumber`**, **`purchaseDate`**: which purchase this is; quote them
  when contacting DANN. `expirationDate` is empty on a paid licence.
- **The feature flags**, and the tier they mean (flags are cumulative; read from the top, the first row that matches):

| Tier | Flags that are `true` |
| :--- | :--- |
| Business Advanced | `gateway`, `fieldLevelEncryption` |
| Business | `tokenRevocation`, `passwordReset`, `selfService`, `signInStrength`, `signedAssertion`, `hybridFlow`, `implicitFlow` |
| Basic | `authorizationCodeFlow`, `openId`, `basicAuthIdP`, `openIdProxy` |
| Free | `clientCredentialsFlow` only |

  Then the add-ons below Business Advanced: `writeAudit: true` is the Audit add-on, `eidProvider: true` the eID
  add-on. `authorize` is reserved and gates nothing. A licence whose flags fit no row was minted to order; read it
  flag by flag rather than naming a tier.
- **`availableAlgorithms`**: the JWT signing algorithms realms may use. RS256 always; ES256 whenever `openId` is true;
  anything else only if listed (Business Advanced).

**Default action:** run the two curls above (info, then licence). If `effective` is `false` or `source` is `DEFAULT`
when the operator expected a paid licence, that is the finding; report it before changing anything.

## How the key is resolved (the file wins)

| Source | Env var | Property | Default |
| :--- | :--- | :--- | :--- |
| Mounted file **(preferred)** | `DANN_LICENSE_KEY_FILE` | `dann.license.key-file` | `/run/secrets/dann-license-key` |
| Environment / property | `DANN_LICENSE_KEY` | `dann.license.key` | — |

The file wins when present and non-blank; whitespace is stripped. Prefer it: it keeps the customer-identifying blob out
of the process environment (`docker inspect`, `/proc/<pid>/environ`). The licence is a base64 blob you were **issued**
on purchase; you do not mint it. Give every DANN service the same licence.

```yaml
services:
  access:
    image: dannsoft/dann-access:2026.0.4
    secrets:
      - dann-license-key            # mounts at /run/secrets/dann-license-key
secrets:
  dann-license-key:
    file: ./license.key
```

## Symptom → cause

| Symptom | Cause | What adds it |
| :--- | :--- | :--- |
| No service starts after an upgrade, log shows `DANN-70008` | The image's release year is newer than the licence's | That year's licence; install it, then the image |
| `/.well-known/openid-configuration` returns 403 | `openId` off | Basic |
| Token request with an `openid`/`profile`/`email` scope refused (for `client_credentials` it surfaces as `401 invalid_client`) | `openId` off | Basic |
| `response_type=code` refused with a `DANN-84003` page; `authorization_code` grant `400 unsupported_grant_type` "… is not allowed by license" | `authorizationCodeFlow` off (an id_token also needs `openId`) | Basic |
| A connector door (LDAP, your own REST connector) does not sign anyone in; `dann-ldap-authentication` will not start | `basicAuthIdP` off | Basic |
| An upstream sign-in door is not offered, or answers as unknown | `openIdProxy` off | Basic |
| `code id_token` / bare `id_token` response types refused | `hybridFlow` / `implicitFlow` off | Business |
| Saving a least sign-in strength, a signed assertion or door key, sending an invitation, widening what people may edit, or revoking one access token refused with 403 | The Business flag for that act is off | Business |
| Saving a realm that asks to record access tokens refused with 400 | `tokenRevocation` off | Business |
| Asking for or redeeming a password-reset code refused with 403 and `DANN-70007` | `passwordReset` off (it also needs `authorizationCodeFlow`) | Business |
| BankID connector will not start, or an eID ceremony door shows unavailable | `eidProvider` off | eID add-on (Basic or Business), or Business Advanced |
| No audit entries are written | `writeAudit` off | Audit add-on, or Business Advanced |
| Saving a realm with an algorithm refused with 400; or a realm stopped issuing tokens (`400 invalid_request`) after a licence change | Not in `availableAlgorithms` (ES256 comes with `openId`) | Basic for ES256; Business Advanced for others |
| `dann-gateway` will not start | `gateway` off | Business Advanced |
| Field-level encryption does not encrypt: `STRICT` refuses to start (`DANN-90002`), `LENIENT` warns and writes plain text | `fieldLevelEncryption` off | Business Advanced. ⚠️ Never run the worker's field-encryption migration without it: the target becomes plain text and it **decrypts** |
| A `403` body `{"message":"Feature not licensed","error_code":"DANN-70007"}`, or "… is not allowed by license" from the console | A gated act was attempted without its flag | Match the act to the rows above |

`DANN-70007` (`FEATURE_NOT_LICENSED`) is in the refusal's response body and its audit entry, not in the application
log. The `dann-troubleshooting` skill covers the full `DANN-700xx` family.

## Reasoning invariants (these survive releases)

- The mounted file **always** wins over the environment variable when non-blank.
- No licence, or an invalid one, is the Free tier: `client_credentials` + RS256, and nothing escalates.
- A licence change **requires a restart**.
- A tier includes every tier below it; an add-on is bought beside a tier, never alone as a tier.
- An id_token, hybrid, implicit and eID **always** require OpenID.
- A licence gates the act that adds a value, never what is already saved, and never turning something off.
- JWKS and OAuth AS metadata are **never** gated; only OIDC discovery is.
