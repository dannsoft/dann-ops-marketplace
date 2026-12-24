# DANN Identity Connector: contract reference (`2027.1.x`)

Every call is a `POST` from dann-access under the registered base URL; DANN appends the path. Bodies are JSON,
snake_case.

## Registering the identity source

In the realm, add an identity source of kind `INTEGRATION_SERVICE` whose `base_url` is the connector's base URL (absolute, no
`/v1`), give it a `label` and an icon, and save it enabled: an enabled identity source has its button on the sign-in page. Through the console admin API:

```bash
session -X POST "$CONSOLE/api/authentication/realms/acme/identity-sources" -H 'Content-Type: application/json' \
  -d '{"identity":"corp-ldap","label":"Company account","kind":"INTEGRATION_SERVICE",
       "base_url":"https://ldap-connector.internal.example.com","enabled":true}'
```

With `dann` (`dann-command-line` skill):

```bash
dann identity-source create --realm acme --identity-source corp-ldap --label "Company account" \
  --kind INTEGRATION_SERVICE --base-url https://ldap-connector.internal.example.com --enabled on
```

`identity` is fixed forever: it is half of every person's anchor at that identity source. Deleting the identity source removes every person
anchored to it. The `session` helper and the admin sign-in are in the `dann-realm-provisioning` skill.

## Caller authentication (DANN → your connector)

Every call carries `Authorization: Bearer <jwt>`:

- Signed with the realm's current signing key, `kid` in the header, in the realm's algorithm.
- `iss` and `sub`: the realm's issuer. `aud`: the identity source's `base_url`, exactly as registered. `iat`, and `exp` five
  minutes later.
- The body's `realm_id` names the realm the token was signed for.

Verify: fetch the realm's JWKS (`https://<access>/realms/<realm>/.well-known/jwks.json`, the `jwks_uri` in its
discovery or OAuth metadata) and configure it per realm rather than deriving it from the issuer; select the key by
`kid`; check the signature, `iss` and `sub` equal the realm's issuer, `aud` contains your base URL, `exp`/`iat` current,
and the body's `realm_id` is that realm. Refuse anything else `401` with a `WWW-Authenticate: Bearer` challenge. Hold
the keys and refetch on an unknown `kid`, rate-limited, so a key rotation does not break sign-in.

On `/v1/ceremony/start` only, DANN also sends the person's address as one `X-Forwarded-For` value (BankID's
`endUserIp`): the address the proxy in front of `dann-access` names in `Forwarded` or `X-Forwarded-For`, else the hop
that connected. The proxy must overwrite those headers, never append, and be the only way to `dann-access`.

DANN connects within `DANN_CONNECTOR_CONNECT_TIMEOUT` (default `5s`) and waits `DANN_CONNECTOR_RESPONSE_TIMEOUT`
on `dann-access` (default `10s`) for the whole answer, head and body, from the call's start, and follows no redirect; either exceeded, or a redirect, is
"connector unavailable". `/v1/declaration` has `DANN_CONNECTOR_DECLARATION_TIMEOUT` (default `3s`) instead. Five such failures in a
row (refused, timed out, or a `5xx`) open the connector's circuit breaker for that realm for 30 s
(`DANN_UPSTREAM_CIRCUIT_BREAKER_FAILURES`, `_OPEN_FOR`): no call is made until one is let through, and the line
`DANN-84016` (`UPSTREAM_BREAKER_OPEN`) is logged once. A `4xx` or an unreadable answer does not count.

At most `DANN_UPSTREAM_CONNECTIONS` calls (default `512`, half of `DANN_SERVER_MAX_CONNECTIONS`) are in progress to
one connector address at once, for each replica. A sign-in beyond it is answered "connector unavailable" at once, and
`DANN-84019` (`UPSTREAM_CONNECTIONS_IN_USE`) is logged once.

## `POST /v1/declaration` (required)

What the connector currently offers, asked once per sign-in attempt. If it fails, the identity source is shown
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
  "amr": ["pwd"],
  "national_identity_number": { "kind": "SWEDISH_PERSONAL_IDENTITY_NUMBER", "number": "199001012385" },
  "label": "jdoe@example.com"
}
```

- `subject` (**required**): the person's source key, stable for the account's life. DANN anchors the person to the
  identity source plus this value and never shows it; a different value is a new person.
- `username` (shown in the audit trail), `domain`: optional. Group names are not answered here but at
  `/v1/userinfo`; a `roles` field here is ignored.
- `label`: optional, what DANN's account picker shows the person by (e.g. their e-mail address). Without it the
  person is not listed there, nor is anyone who brought a national identity number.
- `amr`: the RFC 8176 methods used. DANN keeps only values it knows; omit it for DANN's default for a password check.
  The realm's acr policy derives `acr` from it (an upstream identity source's `acr_mapping` does not apply to a connector).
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

Called when the realm's UserInfo endpoint serves a person anchored to this identity source (Basic, OpenID), and
when DANN Rules asks about a person's group names. A person whose record a ceremony wrote is answered from that
record, so a connector offering only the ceremony is never asked and need not serve this path.

```json
{ "realm_id": "acme", "subject": "3503f74e-699c-4a96-860d-3c1be311ede8", "roles": true }
```

`subject` is the value your `/v1/authenticate` returned. `roles` is optional, default `false`: DANN Rules sends `true` to
ask for the person's group names; DANN Access does not send it. `200` is an OIDC UserInfo object where only `sub` is
required; DANN answers the relying party with its own subject in `sub` and filters the claims by what was granted:

```json
{ "sub": "3503f74e-699c-4a96-860d-3c1be311ede8", "name": "Jane Doe", "given_name": "Jane",
  "family_name": "Doe", "preferred_username": "jdoe", "email": "jane@example.com", "updated_at": 1718000000 }
```

Return every claim you hold. Return the person's group names as `roles` (opaque strings; `[]` for none) when the request
has `"roles": true`; otherwise omit `roles` and look up no groups. The names reach only DANN Rules, never a token or UserInfo. Omit `email_verified` and `phone_number_verified` unless you
verified them; `updated_at` is epoch **seconds**.

| Status | Meaning to DANN |
| :--- | :--- |
| `200` | Claims |
| `404` | **The person no longer exists.** The relying party gets `401 invalid_token`; no fallback |
| `401`, `503`, any other status, timeout | The connector failed; the relying party gets `503` |

## `POST /v1/roles` (optional)

`{ "realm_id": "acme" }` → `{ "roles": ["editors", "billing-admin"] }`: the group names your directory can list, the
same names `roles` carries at `/v1/userinfo`. The console offers them as a picker; a connector that does not offer it
answers `404`, and a name is then typed and shown as not found until seen.

## Attached to an upstream identity source

A connector attached to an upstream identity source (Business Advanced) is asked only at `/v1/userinfo`, at
every sign-in through that identity source, and may offer `/v1/roles`. Its `subject` is the identity source's key for the person,
the provider's `sub`; find the person by the directory attribute holding that value, which is your connector's own
configuration. DANN takes from your answer each detail the operator named you the answerer of; a detail you omit is
stored as absent.

| Status | Meaning to DANN |
| :--- | :--- |
| `200` | Details, and the group names when DANN Rules asks for them |
| `404` | You do not know the person: the sign-in fails and the application is told `access_denied` |
| `401`, `503`, any other `5xx`, timeout | The sign-in fails and the application is told `temporarily_unavailable` |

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

Both run on port 8080, verify DANN's caller JWT exactly as above, refuse `401` onto their own audit trail, and do not
start without their caller settings: an audience (the identity source's `base_url`) and at least one realm, each with its id,
issuer and JWKS URL. Use the same release as every other DANN service, and the same licence.

| Setting | `dann-ldap-authentication` | `dann-bankid-authentication` |
| :--- | :--- | :--- |
| Licence to start | Basic (Identity Connector) | eID add-on or Business Advanced |
| Audience | `DANN_LDAP_CALLERS_AUDIENCE` | `DANN_BANKID_CALLERS_AUDIENCE` |
| Trusted realms | `DANN_LDAP_CALLERS_REALMS_0_REALM_ID`, `…_ISSUER`, `…_JWKS_URI` (`_1_`, … for more) | `DANN_BANKID_CALLERS_REALMS_0_REALM_ID`, `…_ISSUER`, `…_JWKS_URI` |
| Source | `DANN_LDAP_URLS` (`ldap://` or `ldaps://`, comma-separated, tried in order; required), `DANN_LDAP_BASE`, `DANN_LDAP_USERNAME`, `DANN_LDAP_PASSWORD` (unset username: anonymous bind); `DANN_LDAP_USER_SEARCH_BASE` and `DANN_LDAP_USER_SEARCH_FILTER` (e.g. `(sAMAccountName={0})`), both required in practice; optionally `DANN_LDAP_GROUP_SEARCH_BASE` and `DANN_LDAP_GROUP_SEARCH_FILTER`; or `DANN_LDAP_ACTIVE_DIRECTORY=true` with `DANN_LDAP_ACTIVE_DIRECTORY_DOMAIN`, bound to `DANN_LDAP_URLS` | `DANN_BANKID_API_URL` (`https://appapi2.test.bankid.com/rp/v6.0` or `https://appapi2.bankid.com/rp/v6.0`); the relying-party certificate as PEM: `DANN_BANKID_TLS_CERTIFICATE` (the chain) and `DANN_BANKID_TLS_PRIVATE_KEY` (unencrypted, protected by the Secret it is mounted from); `DANN_BANKID_TLS_CA_CERTIFICATES` (PEM, the CA BankID's server certificate is issued by). All three are required |
| TLS and timeouts | `DANN_LDAP_TLS_STARTTLS=true` starts TLS on an `ldap://` URL; `DANN_LDAP_TLS_CA_CERTIFICATES` (PEM) is what the directory's certificate must chain to, else `DANN_OUTBOUND_TLS_CA_CERTIFICATES`, else the image's CA bundle. `DANN_LDAP_CONNECT_TIMEOUT` (default `5s`) for one URL; `DANN_LDAP_RESPONSE_TIMEOUT` (default `10s`) for a request's whole work with the directory, every bind and search together; past it, an outage. `DANN_LDAP_CONNECTIONS` (default `50`) is the most connections one replica opens to the directory; `DANN_LDAP_CONNECTION_MAX_IDLE` (default `1m`, below any idle timeout of the directory or a firewall) and `DANN_LDAP_CONNECTION_MAX_AGE` (default `10m`) are how long one is kept. A breaker (`DANN_UPSTREAM_CIRCUIT_BREAKER_FAILURES`, `_OPEN_FOR`) stands before the directory: `DANN-64012` when it opens, `DANN-64013` when it closes | BankID is trusted by `DANN_BANKID_TLS_CA_CERTIFICATES` alone, never the image's CA bundle. Calls to BankID connect within 5 s and are answered within 10 s. They have a breaker (`DANN_UPSTREAM_CIRCUIT_BREAKER_FAILURES`, `_OPEN_FOR`; `DANN-64009`, `DANN-64010`) and a maximum of connections (`DANN_UPSTREAM_CONNECTIONS`; `DANN-64011`) |
| Anchor | `DANN_LDAP_SOURCE_KEY_ATTRIBUTE`; default `entryUUID`, or `objectGUID` in Active Directory mode. Every person's entry must carry it | `DANN_BANKID_ANCHOR_KEY` (at least 32 random bytes, base64). 🔴 Never change it: every person becomes new |
| Other | Claims are read from `displayName`, `givenName`, `sn`, `mail`, `telephoneNumber`, `preferredLanguage` and `modifyTimestamp` (`whenChanged` in Active Directory); the `label` is `mail`, else `displayName`. Groups (answered at `/v1/userinfo` when asked with `"roles": true`) come from the group search, `{0}` the person's DN and `{1}` their `uid`, followed upward only with `DANN_LDAP_GROUP_NESTING=true`; in Active Directory mode, every group whose `member` is the person, nested groups followed. `DANN_LDAP_BINARY_ATTRIBUTES` (default `objectGUID`; setting it replaces that). Attached to an upstream identity source: `DANN_LDAP_MATCH_ATTRIBUTE`, the attribute holding that identity source's key | `DANN_BANKID_SEALING_KEY` (32 random bytes, base64; rotating fails ceremonies in flight), `DANN_BANKID_DISPLAY_WINDOW` (default `3m`). A completed identification reports `amr` `mfa` |
| Refusals | Wrong username or password, or a blank password, `400`; directory unreachable `503` + `Retry-After: 30`, or the seconds an open breaker has left (`DANN-64007`); a realm's JWKS unreachable `DANN-64006` | BankID not answering within 10 s is `503`: the identity source is unavailable for that attempt |

Both connectors read every setting from its one `DANN_*` environment variable; an empty value counts as unset. A
`DANN_LDAP_*` / `DANN_BANKID_*` name the
connector does not list stops its start, naming it. A PKCS#12 file is not read: convert the relying-party certificate to a PEM chain and an
unencrypted PEM key.

The monitoring token (`DANN_SECURITY_MONITORING_TOKEN`), licence file, audit key, logging (`DANN_LOGGING_*`), tracing
and OTLP export (`DANN_TRACING_SAMPLING_PROBABILITY`, `DANN_OTLP_*`, `DANN_OBSERVABILITY_OTLP_METRICS_ENABLED`), a
management port (`DANN_MANAGEMENT_PORT`) and TLS on the connector's own port (`DANN_SERVER_TLS_CERTIFICATE`,
`DANN_SERVER_TLS_PRIVATE_KEY`, PEM, the key unencrypted) take the same names as on `dann-access` (the `dann-deployment`
and `dann-observability` skills). The images hold no shell; a command probe runs `/dann-ldap-authentication probe
readiness` or `/dann-bankid-authentication probe readiness` (`liveness` likewise), and each image runs as uid and gid
`65532`, so a mounted certificate, key or licence file must be readable by it. The BankID identity source's icon and label are the operator's own upload; BankID's logo guidelines are
the operator's to meet.
