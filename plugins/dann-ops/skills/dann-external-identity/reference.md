# DANN Identity Connector: contract reference (`2026.0.x`)

The contract a connector implements, called by `dann-access`. Every call is a `POST` under the door's registered
base URL; DANN appends the path. Bodies are JSON, field names snake_case. See `SKILL.md` for the traps and the
licence.

## Registering the door

In the realm, add a door of kind `INTEGRATION_SERVICE` whose `base_url` is the connector's base URL (absolute, no
`/v1`), give it a `label` and an icon, and offer it on the sign-in page. Through the console admin API:

```bash
session -X POST "$CONSOLE/api/authentication/realms/acme/identity-sources" -H 'Content-Type: application/json' \
  -d '{"identity":"corp-ldap","label":"Company account","kind":"INTEGRATION_SERVICE",
       "base_url":"https://ldap-connector.internal.example.com"}'
session -X PUT "$CONSOLE/api/authentication/realms/acme/identity-sources/offered?identity=corp-ldap" \
  -H 'Content-Type: application/json' -d '{"offered":true}'
```

`identity` is fixed forever: it is half of every person's anchor at that door. Deleting the door removes every person
anchored to it. The `session` helper and the admin sign-in are in the `dann-realm-provisioning` skill.

## Caller authentication (DANN → your connector)

Every call carries `Authorization: Bearer <jwt>`:

- Signed with the realm's current signing key, `kid` in the header, in the realm's algorithm.
- `iss` and `sub`: the realm's issuer. `aud`: the door's `base_url`, exactly as registered. `iat`, and `exp` five
  minutes later.
- The body's `realm_id` names the realm the token was signed for.

Verify: fetch the realm's JWKS (`https://<access>/realms/<realm>/.well-known/jwks.json`, the `jwks_uri` in its
discovery or OAuth metadata) and configure it per realm rather than deriving it from the issuer; select the key by
`kid`; check the signature, `iss` and `sub` equal the realm's issuer, `aud` contains your base URL, `exp`/`iat` current,
and the body's `realm_id` is that realm. Refuse anything else `401` with a `WWW-Authenticate: Bearer` challenge. Hold
the keys and refetch on an unknown `kid`, rate-limited, so a key rotation does not break sign-in.

DANN also sends `X-Request-ID` when it has one (log it for correlation), and on `/v1/ceremony/start` only, the
person's address as one `X-Forwarded-For` value (BankID's `endUserIp`). That address is the one `dann-access`'s audit
trail records: behind a proxy, `dann-access` must be told to read forwarded headers
(`SERVER_FORWARD_HEADERS_STRATEGY=native` where the platform does not set it), and the proxy must overwrite them.

DANN connects within 5 s and waits `dann.external-idp.response-timeout` on `dann-access` (default `30s`) for an
answer; either exceeded is "connector unavailable".

## `POST /v1/declaration` (required)

What the connector currently offers, asked once per sign-in attempt and never cached. If it fails, the door is shown
unavailable.

```json
{ "realm_id": "acme" }
```

```json
{ "capabilities": ["SYNCHRONOUS_CHECK", "CEREMONY"], "launch_schemes": ["bankid"], "lapses_ms": 1767225600000 }
```

`capabilities`: `SYNCHRONOUS_CHECK` (username and password at `/v1/authenticate`) and/or `CEREMONY`. A ceremony is
offered only under the eID add-on or Business Advanced. `launch_schemes`: URI schemes beyond `https` your launchable
routes use. `lapses_ms`: when your ability to serve lapses (e.g. a certificate expiry), if you know.

## `POST /v1/authenticate` (the synchronous check)

DANN's own page takes the username and password; your connector checks them.

```json
{ "realm_id": "acme", "username": "jdoe", "password": "…" }
```

`200`:

```json
{
  "subject": "3503f74e-699c-4a96-860d-3c1be311ede8",
  "username": "jdoe",
  "domain": "example.com",
  "roles": ["staff"],
  "amr": ["pwd"],
  "national_identity_number": { "kind": "SWEDISH_PERSONAL_IDENTITY_NUMBER", "number": "199001012385" }
}
```

- `subject` (**required**): the person's source key, stable for the account's life. DANN anchors the person to the
  door plus this value and never shows it; a different value is a new person.
- `username` (shown in the audit trail), `domain`, `roles`: optional.
- `amr`: the RFC 8176 methods used. DANN keeps only values it knows; omit it for DANN's default for a password check.
  The realm's acr policy derives `acr` from it (an upstream door's `acr_mapping` does not apply to a connector).
- `national_identity_number`: optional; `kind` one of `SWEDISH_PERSONAL_IDENTITY_NUMBER`,
  `SWEDISH_COORDINATION_NUMBER`, `NORWEGIAN`, `FINNISH`, `DANISH`. Kept only if the format matches and some system in
  the realm is granted that kind; never an error. A connector sends no other claims here.

| Status | Meaning to DANN |
| :--- | :--- |
| `200` | Authenticated |
| `400` | **Credentials refused.** Unknown user and wrong password answered alike |
| `401` | You refused DANN's caller JWT: treated as **connector unavailable** |
| `503`, any other status, timeout | **Connector unavailable**, never a wrong password. Send `Retry-After` |

## `POST /v1/userinfo`

Called when the realm's UserInfo endpoint serves a person anchored to this door (Basic, OpenID).

```json
{ "realm_id": "acme", "subject": "3503f74e-699c-4a96-860d-3c1be311ede8" }
```

`subject` is the value your `/v1/authenticate` returned. `200` is an OIDC UserInfo object where only `sub` is
required; DANN answers the relying party with its own subject in `sub` and filters the claims by what was granted:

```json
{ "sub": "3503f74e-699c-4a96-860d-3c1be311ede8", "name": "Jane Doe", "given_name": "Jane",
  "family_name": "Doe", "preferred_username": "jdoe", "email": "jane@example.com", "updated_at": 1718000000 }
```

Return everything you hold. Omit `email_verified` and `phone_number_verified` unless you verified them; `updated_at` is
epoch **seconds**.

| Status | Meaning to DANN |
| :--- | :--- |
| `200` | Claims |
| `404` | **The person no longer exists.** The relying party gets `401 invalid_token`; no fallback |
| `401`, `503`, any other status, timeout | The connector failed; the relying party's UserInfo call fails |

## The ceremony: `POST /v1/ceremony/start` · `/poll` · `/cancel`

A start-and-poll identification (an eID app), the person's browser staying on DANN's page. You keep no state: DANN
holds your sealed `envelope` (base64, opaque to DANN) and hands it back on every call.

- **start** `{ realm_id }` (+ `X-Forwarded-For`) → `{ envelope, deadline_ms? }`.
- **poll** `{ realm_id, envelope, extend }` → `{ status, routes, ceremony_state?, envelope?, deadline_ms?,
  poll_interval_ms?, result? }`. `status` is `pending` (with every open route and a `ceremony_state`), `complete`
  (with `result` in `/v1/authenticate`'s shape, `routes: []`) or `failed` (with the `ceremony_state` it ended in).
  Any other status admits nobody. A returned `envelope` replaces the one DANN holds. `extend: true` asks for a new
  display window near the deadline.
- **cancel** `{ realm_id, envelope }` → `200` once the order is no longer live, whether or not it already ended.
  Best effort: its failure never fails a sign-in.

Routes are `{ kind, value }`: `SCANNABLE` (DANN renders the value as a QR code) or `LAUNCHABLE` (a URI whose scheme is
`https` or one declared in `launch_schemes`; any other is dropped). An unknown kind is ignored. `ceremony_state` is
from DANN's closed set (`WAITING_FOR_APP`, `IN_APP`, `CANCELLED_BY_PERSON`, `EXPIRED`, …), worded by DANN and
translatable per realm. DANN polls no faster than once a second whatever `poll_interval_ms` says. Statuses: `400`,
`401` and `503` as for `/v1/authenticate`'s unavailable cases.

## The packaged connectors

Both run on port 8080, answer a caller they refuse `401` (on their own audit trail), and do not
start without their caller settings: an audience (the door's `base_url`) and at least one realm, each with its id,
issuer and JWKS URL. Use the same release as every other DANN service, and the same licence.

| Setting | `dann-ldap-authentication` | `dann-bankid-authentication` |
| :--- | :--- | :--- |
| Licence to start | Basic (Identity Connector) | eID add-on or Business Advanced |
| Audience | `DANN_LDAP_CALLERS_AUDIENCE` | `DANN_BANKID_CALLERS_AUDIENCE` |
| Trusted realms | `DANN_LDAP_CALLERS_REALMS_0_REALMID`, `…_ISSUER`, `…_JWKSURI` (`_1_`, … for more) | `DANN_BANKID_CALLERS_REALMS_0_REALMID`, `…_ISSUER`, `…_JWKSURI` |
| Source | `SPRING_LDAP_URLS`, `SPRING_LDAP_BASE`, `SPRING_LDAP_USERNAME`, `SPRING_LDAP_PASSWORD`; `DANN_LDAP_USER_SEARCH_BASE` and `DANN_LDAP_USER_SEARCH_FILTER` (e.g. `(sAMAccountName={0})`), both required in practice; or `DANN_LDAP_ACTIVE_DIRECTORY=true` with `DANN_LDAP_ACTIVE_DIRECTORY_DOMAIN` | `DANN_BANKID_API_URL` (`https://appapi2.test.bankid.com/rp/v6.0` or `https://appapi2.bankid.com/rp/v6.0`), `DANN_BANKID_CLIENT_CERTIFICATE` (PKCS#12 path) and `…_PASSWORD`, `DANN_BANKID_CA_CERTIFICATE` (PEM path) |
| Anchor | `DANN_LDAP_SOURCE_KEY_ATTRIBUTE`; default `entryUUID`, or `objectGUID` in Active Directory mode. Every person's entry must carry it | `DANN_BANKID_ANCHOR_KEY` (at least 32 random bytes, base64). 🔴 Never change it: every person becomes new |
| Other | Claims and groups are read from Active Directory attributes (`displayName`, `givenName`, `sn`, `mail`, …; nested `member` groups) | `DANN_BANKID_SEALING_KEY` (32 random bytes, base64; rotating fails ceremonies in flight), `DANN_BANKID_DISPLAY_WINDOW` (default `3m`). A completed identification reports `amr` `mfa` |
| Refusals | Wrong username or password `400`; directory unreachable `503` + `Retry-After: 30` (`DANN-64007`); a realm's JWKS unreachable `DANN-64006` | BankID not answering within 10 s is `503`: the door is unavailable for that attempt |

The monitoring token, licence file, audit key, logging and TLS are set as for every DANN service (the
`dann-deployment` skill). The BankID door's icon and label are the operator's own upload; BankID's logo guidelines are
the operator's to meet.
