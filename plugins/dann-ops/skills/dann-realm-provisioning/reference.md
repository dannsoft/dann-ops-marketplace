# DANN realm provisioning: admin API reference (`2026.0.x`)

The console admin API. Everything here is on the **console** service and authorized by the **admin session**
`POST /api/login` sets as the cookie `__Host-DANN_CONSOLE_SESSION` (never in its body), unless noted. A
state-changing call carrying the cookie also carries the anti-CSRF pair: one value as the cookie `__Host-XSRF-TOKEN`
and as the header `X-XSRF-TOKEN`. A client may send the session as `Authorization: Bearer <value>` instead, which needs
no pair. See `SKILL.md` for the traps.

**Encodings differ per endpoint.** Most bodies are JSON with snake_case fields. `POST /api/login` is form-encoded.
Realm save is form-bound with **camelCase** field names (query parameters, form-urlencoded or multipart). Query
parameters naming a system, user or client are camelCase too (`systemId`, `clientId`) except `subject`, `identity`,
`id` and `jti`. Most saves answer `200` with an empty body; a system save answers the saved system.

**Licence markers:** 🔒 *Tier, `403`* means the console refuses the act with `403` and stores nothing without that
tier; 🔒 *Tier, at sign-in* means the console stores it and `dann-access` refuses it when used. Unmarked acts are never
licence-gated.

## Bootstrap and sign-in

| Method & path | Body | Result |
| :--- | :--- | :--- |
| `GET /api/setup` | none | `200 { setup_required: true, setup_key_configured }` on a fresh install; `403` once set up |
| `POST /api/setup` | JSON `{ setup_key, admin: { username }, instance_application: { label } }` (`admin`, `instance_application` or both) | `201 { admin: { username, password }, instance_application: { client_id, label, client_secret } }`, each secret generated and answered **once**. `403`: no key configured, wrong key, or already set up. `409`: an Instance Application without `dann.instance.issuer`. Runs the migrations. **First run only** |
| `POST /api/login/replace-password` | JSON `{ username, password, new_password }`, or `{ username, code, replacement_attempt, new_password }` | `204`. A generated or expired password signs nobody in until replaced: `/api/login` answers `403 {"error":"password_must_be_replaced","replaced_by":…}`. The first admin and a break-glass admin replace by presenting the old password; anyone else by a code |
| `POST /api/login` | form `username`, `password`, with the anti-CSRF pair | `200 { subject, issued_at, expires_at }` and the session cookie (`HttpOnly`, `Secure`, `SameSite=Strict`). `400` (no body) for any refused sign-in; `403` (no body) for a missing anti-CSRF pair |
| `GET /api/session` | none | Who is signed in and until when |
| `POST /api/logout` | none | `204`, clears the cookie |
| `GET /api/login-config` | none | Whether the admin SSO button shows, its label and registration id |
| `GET`/`POST /api/break-glass` | JSON `{ break_glass_key, username }` | Only while `dann.console.break-glass-key` is set: an admin holding every instance permission for 24 hours, password answered once and replaced before use |
| `POST /api/instance/token` | form `grant_type=client_credentials`, HTTP Basic `client_id:client_secret` | An Instance Application's five-minute token, sent as `Authorization: Bearer`. Instance permissions only: no act inside a realm |

## Realms: base `/api/authentication`

| Method & path | Notes |
| :--- | :--- |
| `GET /api/authentication/realms` | The realms this admin may see |
| `POST /api/authentication/realms` | Create or update (upserts by `realmId`). Form fields, camelCase: `realmId` (`^[a-zA-Z0-9_-]+$`, never changed), `name` (required on every save, plain text, at most 255), `issuer` (absent ⇒ `{dann.oidc.default-issuer}/realms/{realmId}`, fixed once stored), `signatureAlgorithm` (default `RS256`), `accessTokenExpiration`, and the realm's policy fields (`sessionIdleTimeoutMs`, `sessionMaxLifetimeMs`, `refreshChainLifetimeMs`, `flowCeiling`, `eventRetentionMs`, `inactivityPeriodMs`, `profileEditable`, `accessTokenRecording`, `invitationCodeLifetimeMs`, `passwordResetCodeTtlMs`, sign-in-by-code limits, locales); an absent field keeps the stored value. Creating mints the signing keys, DANN's own store (`dann`, off the sign-in page) and DANN's own systems. 🔒 `ES256` needs Basic and any other non-RS256 algorithm Business Advanced: refused with **`400`**. 🔒 Business: a `profileEditable` that lets people edit a claim they could not before is `403`; `accessTokenRecording` naming `SCREEN` or `SCREEN_LESS` is **`400`**. Empty turns recording off, never refused |
| `DELETE /api/authentication/realms/{realmId}` | ⚠️ Deletes the realm and everything in it, keys included; every token it issued stops verifying. No undo |
| `GET …/realms/{realmId}/keys` | The realm's signing keys, never key material |
| `POST …/realms/{realmId}/refresh-keys?rotationThresholdDays=` | Rotate one realm's keys. A new key is published before it is signed with |
| `POST /api/authentication/system/refresh-all-keys?rotationThresholdDays=` | Rotate every realm's keys |
| `GET …/realms/{realmId}/overview`, `GET …/explain` | What the realm holds; why a token may or may not reach a system |

## Systems and who acts: base `/api/authentication/realms/{realmId}`

A **system** is what a token is for (its `resource_indicator` becomes `aud`); people may also sign in to it. A
**workload** is a user that authenticates as itself. An **application user** is the `client_id` a system's
sign-in is identified by.

| Method & path | Notes |
| :--- | :--- |
| `GET protected-systems` | The realm's systems, DANN's own included (`answered_by_dann`) |
| `POST protected-systems` | JSON; creates without `id`, updates the row `id` names. Answers the saved system with its generated `id`. Fields: `resource_indicator` (absolute URI, no fragment, never the realm's issuer), `name`, `capabilities` (`[{name, description}]`), `enabled`, `exclusive`, `max_token_ttl_ms`, `access_token_expiration`, `may_reach` and `capability_ceiling` (`[{system, name}]`) by system id; for sign-in: `redirect_uris` (matched exactly), `response_types` (e.g. `code`), `require_pkce`, `party` (`FIRST_PARTY` never shows a consent screen; default `THIRD_PARTY`), `consent_mode`, `may_act_unattended` (refresh tokens), `post_logout_redirect_uris`, `backchannel_logout_uri`, `frontchannel_logout_uri`, `userinfo_form`, `start_address`. 🔒 Business, `403`: adding or changing `min_acr` (a least sign-in strength); keeping or removing one never is. 🔒 Business, at sign-in: hybrid and implicit `response_types`. 🔒 Basic, at sign-in: `code` |
| `DELETE protected-systems?id=` | Remove a system; DANN's own systems are `409` |
| `POST protected-systems/import` | JSON `{ metadata_uri, name }`: register a system from the RFC 9728 metadata it publishes |
| `GET protected-systems/drift?id=`, `POST protected-systems/reimport?id=` | Compare with, then take, what the system publishes |
| `GET protected-systems/application-users?systemId=` | The system's `client_id`s |
| `POST protected-systems/application-users?systemId=` | Mint one: `{ client_id, logout, enabled }`. Carries no credential yet |
| `DELETE protected-systems/application-users?systemId=&clientId=` | Remove one and its secrets |
| `PUT protected-systems/application-users/logout?systemId=&clientId=` | JSON `{ logout }`: may this client ask DANN to end a presence |
| `POST users/workload` | JSON `{ label, may_reach, capabilities: [{system, name}], access_token_expiration }` → `{ client_id, secret }`, both generated, answered **once** |

### People signing in to a system

🔒 Basic (authorization code and OpenID), enforced by `dann-access` at sign-in.

```bash
R="$CONSOLE/api/authentication/realms/acme"
APP=$(session -X POST "$R/protected-systems" -H 'Content-Type: application/json' \
  -d '{"resource_indicator":"https://intranet.example.com","name":"Intranet","party":"FIRST_PARTY",
       "redirect_uris":["https://intranet.example.com/callback"],"response_types":["code"]}' | jq -r .id)
CLIENT=$(session -X POST "$R/protected-systems/application-users?systemId=$APP" | jq -r .client_id)
session -X POST "$R/users/credentials?subject=$CLIENT" -H 'Content-Type: application/json' \
  -d '{"label":"intranet prod"}'                                           # → {secret}, once
# or a public client (PKCE): POST "$R/users/credentials/public?subject=$CLIENT" -d '{"label":"spa"}'
session -X PUT "$R/identity-sources/offered?identity=dann" -H 'Content-Type: application/json' -d '{"offered":true}'
```

The client then uses `{issuer}/.well-known/openid-configuration` (Basic) and `/realms/acme/authorize`.

## Credentials: base `/api/authentication/realms/{realmId}`, `?subject=` on each

| Method & path | Notes |
| :--- | :--- |
| `GET users/credentials` | Every credential held, revoked ones too; never check material |
| `POST users/credentials` | JSON `{ label, expires_ms }` → `{ secret }` once: a client secret or personal access token. Several may live at once, so a secret is rolled without an outage |
| `POST users/credentials/client-key` | JSON `{ label, check_material }` (a public JWK or PEM) or `{ label, check_material_at }` (an HTTPS JWK Set address) |
| `POST users/credentials/public` | JSON `{ label }`: a public client |
| `POST users/credentials/address` | JSON `{ label, channel: EMAIL\|SMS, address }` |
| `POST users/credentials/{credentialId}/rotate`, `DELETE users/credentials/{credentialId}` | Rotate or revoke one |

## People: base `/api/authentication/realms/{realmId}`

| Method & path | Notes |
| :--- | :--- |
| `GET users` | A page at a time; `subject` or `handle` finds one |
| `POST users` | JSON. Create: `{ source_identity: "dann", address: { label, channel, address } }`; the subject is generated. Only DANN's own store takes people this way: people behind a connector or an upstream door are recorded when they first sign in |
| `DELETE users?subject=` | Removes the record. A person who signs in again comes back as a new subject: block instead |
| `POST users/block?subject=`, `POST users/unblock?subject=` | Block: disables, ends every session, deletes every refresh chain |
| `POST users/credential?subject=` | Issue a password DANN generates, answered once, replaced at the next sign-in |
| `POST users/invite?subject=` | 🔒 Business, `403`. Sends an invitation code through the realm's events; the person sets a first password |
| `GET`/`POST users/profile?subject=` | The stored profile claims |
| `GET users/grants?subject=`, `POST users/grants/revoke?subject=&holderKind=&holderId=` | What the person delegated, and revoking one delegation |
| `GET users/sessions?subject=`, `POST users/sessions/{presenceId}/end?subject=` | Sessions, and ending one |
| `GET users/access-tokens?subject=` | Recorded live access tokens (empty unless the realm records them) |
| `POST users/access-tokens/revoke?subject=&jti=` | 🔒 Business, `403`. Revoke one access token |
| `GET`/`POST erasure-requests`, `POST person-export` | Forget a person, or export what DANN holds for them |

A password reset (a person asking for a code at the sign-in page) is 🔒 Business, at sign-in; there is no admin act.

## Doors: base `/api/authentication/realms/{realmId}`

A door is where a realm's people come from. Kinds: `LOCAL_STORE` (DANN's own store, `dann`, created with the realm),
`INTEGRATION_SERVICE` (a connector: the Identity Connector contract, LDAP, BankID; see the `dann-external-identity`
skill) and `UPSTREAM_PROVIDER` (an OpenID Provider DANN signs in to as a client).

| Method & path | Notes |
| :--- | :--- |
| `GET identity-sources` | The realm's doors. An upstream secret is never returned (`client_secret_set`) |
| `POST identity-sources` | JSON, upserts on `identity`. Common: `identity` (fixed forever: half of every person's anchor), `label`, `kind` (fixed), `enabled`, `icon_id`, `credential_recovery_uri`, `registration_uri`. Connector: `base_url` (absolute; DANN appends `/v1/…`). 🔒 Basic, at sign-in; a ceremony connector 🔒 eID add-on or Business Advanced, at sign-in. Upstream: `issuer`, `client_id`, `client_secret` (write-only; omitted keeps it, `client_secret_removed` clears it), `source_key_claim` (fixed at creation, e.g. `sub` or `oid`), `claims` (capability → claim), `acr_claim`, `acr_mapping`, `additional_scopes`, `national_identity_number_claim`, `country_claim` or `fixed_country`, `credential_method` (`client_secret`, `none`, `federated_credential`, `private_key_jwt`), `assertion_audience`. 🔒 Basic, at sign-in. 🔒 Business, `403`: choosing `federated_credential` or `private_key_jwt`, or changing a federated credential's audience; keeping it or leaving it never is |
| `DELETE identity-sources?identity=` | ⚠️ Removes every person anchored to the door, then the door. Read `GET identity-source-removal?identity=` first for the count |
| `PUT identity-sources/offered?identity=` | JSON `{ offered }`: the door's button on the sign-in page |
| `PUT identity-sources/order` | JSON `{ identities: [...] }`, every door once |
| `GET identity-source-discovery?issuer=` | What an upstream publishes, read live |
| `POST test-sign-in`, `GET test-sign-in` | Run an upstream door's real sign-in and stop before admitting anyone; read the report |
| `GET identity-source-keys?identity=` | An upstream door's own keys, as certificates |
| `POST identity-source-keys?identity=`, `POST identity-source-keys/{keyId}/in-use?identity=` | 🔒 Business, `403`. Generate a key for `private_key_jwt`; mark it in use once its certificate is uploaded to the provider |
| `GET identity-source-keys/{keyId}/certificate?identity=`, `DELETE identity-source-keys/{keyId}?identity=` | Download a certificate (PEM); remove a key |
| `POST identity-source-icons`, `GET identity-source-icons/{iconId}` | Door pictures |

The redirect URI to register at an upstream provider is `{realm issuer}/oidc/{identity}/callback`. A door opens directly
at `/realms/{realmId}/signin?door={identity}`. What DANN asks a provider for and trusts is in the `dann-external-identity`
skill.

## Sign-in strength and acr

| Method & path | Notes |
| :--- | :--- |
| `GET`/`POST acr-policy-rules`, `DELETE acr-policy-rules/{id}` | JSON `{ id, client_id, acr, amr: [...], rule_order }`: a rule grants its `acr` when every `amr` method was used; `client_id` null is the realm default; first satisfied rule in `rule_order` wins. 🔒 Basic, `403` on saving only; listing and deleting are never refused for the licence |
| `min_acr` on a system | The least sign-in strength the system accepts. 🔒 Business, `403` (see systems) |

## Events: subscriptions and deliveries

| Method & path | Notes |
| :--- | :--- |
| `GET /api/authentication/event-kinds` | The event kinds |
| `GET`/`POST …/realms/{realmId}/subscriptions`, `DELETE …/subscriptions/{subscriptionId}` | JSON `{ id, receiver, receives_at, selection }`: who is told what a realm produces |
| `GET …/realms/{realmId}/event-deliveries`, `POST …/event-deliveries/{deliveryId}/redeliver` | Deliveries and redelivery |
| `/api/instance/subscriptions`, `/api/instance/event-deliveries` | The same across every realm |

Events are delivered on every tier.

## Console admins and permissions: base `/api/admin`

| Method & path | Notes |
| :--- | :--- |
| `GET /api/admin/users`, `POST /api/admin/users` (form or multipart), `DELETE /api/admin/users` | Console admins |
| `POST /api/admin/users/reset-secret`, `POST /api/admin/users/require-new-password` | Recovery |
| `GET /api/admin/operations` | Every operation name a permission may hold |
| `GET`/`POST`/`DELETE /api/admin/users/permissions` | JSON `{ realm_id, operations, expires_ms }`; no `realm_id` is the instance arm |
| `/api/admin/permission-requests` (`…/{id}/approve`, `…/refuse`, `…/withdraw`) | An admin asking for a permission |
| `GET`/`POST /api/admin/oidc-role-mappings`, `DELETE …/{id}` | Admin SSO: `{ claim_name, claim_value, realm_id, operations }` (the `dann-console-sso` skill) |
| `GET /api/admin/system/info`, `…/settings`, `…/migrations/status`, `…/migrations/pending`, `POST …/migrations/execute` | Version, settings, schema migrations |

## The instance: base `/api/instance`

| Method & path | Notes |
| :--- | :--- |
| `GET`/`POST`/`DELETE /api/instance/applications` | Instance Applications (programs acting on the instance) |
| `…/applications/permissions?client_id=`, `…/applications/secrets?client_id=`, `…/applications/own/secrets` | Their instance permissions and secrets |
| `GET /api/instance/settings`, `PUT`/`DELETE /api/instance/settings?name=` | Password rules: `password-minimum-length` (15), `password-history`, `password-maximum-age`, `admin-code-channel-order` |
| `/api/instance/erasure-requests`, `/api/instance/person-export` | Erasure across every realm |

## Gateway routes: `/api/gateway/realms`

| Method & path | Notes |
| :--- | :--- |
| `GET /api/gateway/realms` | Every realm, with or without a route |
| `POST /api/gateway/realms` | JSON `{ realm_id, url, propagate_errors, system_id }`. ⚠️ A route with no `system_id` checks no audience. 🔒 Business Advanced: stored under any licence, but `dann-gateway` does not start without it (the `dann-gateway` skill) |

## Licence as the console sees it

| Method & path | Notes |
| :--- | :--- |
| `GET /api/license` | The licence being enforced (the Free default when none is valid) |
| `GET /api/license/configured` | The licence that was configured |

The operator view with the key's source is `GET /actuator/license` (the `dann-licensing` skill).
