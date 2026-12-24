---
name: dann-external-identity
description: 'Connect a directory, HR system or eID to a DANN realm as a connector identity source: implement the Identity Connector contract (/v1/declaration, /v1/authenticate, /v1/userinfo, /v1/ceremony/*) or deploy the LDAP/Active Directory or BankID connector. Use for "identity connector", "connect LDAP to DANN", "BankID", "401 invalid_token userinfo".'
---

# DANN external identity: connector identity sources

Applies to DANN `2027.1.x`. A **connector identity source** is a base URL DANN calls over the Identity Connector
contract, in front of a source you own: a directory, an HR system, a custom user store, or an eID that does not speak
OpenID Connect. Implement the contract, or deploy `dann-ldap-authentication` (LDAP, Active Directory) or
`dann-bankid-authentication` (Swedish BankID). A provider that **does** speak OpenID Connect (Entra ID, Google, Freja,
BankID Norge, MitID) is an upstream OpenID Provider identity source, configured with no connector
(`dann-realm-provisioning` skill). Confirm the access service's version, and stop if it is outside `2027.1.x`; for a
`2027.0.x` service use this plugin's release `2027.0.0`:

```bash
curl -H "Authorization: Bearer $DANN_SECURITY_MONITORING_TOKEN" http://access:8080/actuator/info   # build.version
```

**reference.md**: registering the identity source, caller-JWT verification, timeouts and the circuit breaker, every
endpoint's JSON and status table (declaration, authenticate, userinfo, roles, attached use, the ceremony), and the
packaged connectors' full `DANN_LDAP_*` / `DANN_BANKID_*` settings, refusals and image details.

## Licence

| What | Needs |
| :--- | :--- |
| `/v1/authenticate` and `/v1/userinfo` (the Identity Connector); `dann-ldap-authentication` | Basic |
| A ceremony (`/v1/ceremony/*`); `dann-bankid-authentication` | eID add-on (on Basic or Business), or Business Advanced |
| An eID that speaks OpenID Connect | Basic, as an upstream identity source |
| A connector attached to an upstream identity source | Business Advanced |

Check `GET /actuator/license`: `basicAuthIdP` is the Identity Connector, `eidProvider` the eID add-on. The console
refuses (`403`) to add one the licence does not cover. One stored before a licence lapsed stays, and dann-access refuses
to use it, so it looks like a sign-in that never works. The packaged connectors refuse to start without their licence. If it is missing, say so first and
name the smallest tier or add-on (<https://www.dann.se/pricing>; never quote a price).

## Traps

1. **Register the base URL only; DANN appends `/v1/…`.** The `base_url` is also the `aud` of every caller JWT, so the
   connector must expect exactly that string.
2. **`/v1/declaration` is required.** Asked once per sign-in attempt; if it fails the identity source
   shows unavailable. A connector with only `/v1/authenticate` never works.
3. **A wrong password is `400`, never `401`.** Answer unknown user and wrong password alike with `400`. `401` means you
   refused DANN's caller JWT; DANN treats it, like `503`, a timeout or any other status, as **connector unavailable**.
4. **No shared secret: trust is the realm's signing key.** Each call carries a five-minute Bearer JWT signed with the
   realm's current key (`kid` in the header), `iss` and `sub` the realm's issuer, `aud` the base URL. Verify against
   the realm's JWKS (`https://<access>/realms/<realm>/.well-known/jwks.json`). Accept RS, PS, ES and EdDSA.
5. **Your `subject` is the person's permanent anchor.** Return a value the source never changes (`entryUUID`,
   `objectGUID`, a database key); a different value is a **new person**. Never a login name, e-mail address or national
   identity number. DANN generates its own token `sub`.
6. **`404` from `/v1/userinfo` means "this person is gone".** The relying party gets `401 invalid_token`, no fallback.
   A lookup glitch must be `503`.

## The contract in short

- `POST /v1/declaration` `{ realm_id }` → `{ capabilities: ["SYNCHRONOUS_CHECK"|"CEREMONY"], launch_schemes, lapses_ms? }`.
- `POST /v1/authenticate` `{ realm_id, username, password }` → `{ subject, username?, domain?, amr?,
  national_identity_number?, label? }`; `400` refused; `503` unavailable.
- `POST /v1/userinfo` `{ realm_id, subject, roles? }` → OIDC claims (only `sub` required), and group names as `roles`
  when asked with `roles: true` (DANN Rules); `404` gone. Never asked of a ceremony-only connector.
- `POST /v1/roles` `{ realm_id }` → `{ roles }`: optional picker list for the console; `404` when not offered.
- `POST /v1/ceremony/start` · `/poll` · `/cancel`: start-and-poll eID ceremony; the browser stays on DANN's page.

**Attached to an upstream identity source** (Business Advanced): the connector is asked only at `/v1/userinfo`, at
every sign-in through that identity source, with the provider's `sub` as `subject`; it finds the person by a directory
attribute holding that value (`DANN_LDAP_MATCH_ATTRIBUTE`). `404` fails the sign-in with `access_denied`; an outage
with `temporarily_unavailable`.

## Default action

- "Identity source shows unavailable": check the licence, that dann-access reaches the base URL, that
  `/v1/declaration` answers `200`, and that the connector accepts the caller JWT (`aud`, realm issuer, JWKS URL).
- "Good passwords refused" or "bad passwords look like outages": `/v1/authenticate` must answer `400` for a refused
  credential, `503` only for a real failure, and never `401` for a wrong password.
- "UserInfo answers `401 invalid_token`": `/v1/userinfo` answered `404` for a person who exists.
- "Everyone became a new person": the `subject` changed (trap 5).

Changing the connector or identity source is the operator's change; confirm first.
