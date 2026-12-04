# DANN realm provisioning: admin API reference (`2027.0.x`)

Everything here is on the **console**, authorized by the admin session cookie `__Host-DANN_CONSOLE_SESSION` with the
anti-CSRF pair on state-changing calls (`SKILL.md` trap 2), unless noted.

**Encodings differ per endpoint.** Most bodies are JSON with snake_case fields. `POST /api/login` is form-encoded.
Realm save is form-bound with **camelCase** field names (query parameters, form-urlencoded or multipart). Query
parameters naming a system, user or client are camelCase too (`systemId`, `clientId`) except `subject`, `identity`,
`id` and `jti`. Most saves answer `200` with an empty body; a system save answers the saved system.

**Licence markers:** 🔒 *Tier, `403`* means the console refuses the act with `403` and stores nothing without that
tier; 🔒 *Tier, at sign-in* means the console stores it and `dann-access` refuses it when used. Unmarked acts are never
licence-gated.

## Which tier each act needs

| What you provision | Needs |
| :--- | :--- |
| Realms (RS256), systems, workloads (`client_credentials`), people, blocking, ending sessions, revoking grants, subscriptions, admins | Free: never gated |
| People signing in to a system (authorization code, id_token, UserInfo); ES256 realms; acr policy rules | Basic |
| A connector identity source (Identity Connector, e.g. LDAP) or an upstream OpenID Provider identity source (Entra ID, Google, Freja, …) | Basic |
| A connector identity source whose connector runs a ceremony (Swedish BankID) | eID add-on (on Basic or Business), or Business Advanced |
| A least sign-in strength on a system; a signed assertion on an upstream identity source; invitations; letting people edit their profile; recording and revoking access tokens; password reset; passkeys; authenticator apps; hybrid and implicit response types | Business |
| Realm signing algorithms beyond RS256 and ES256; gateway routes; a connector attached to an upstream identity source; field-level encryption | Business Advanced |
| An audit trail of every admin act | Audit add-on, or Business Advanced |

## Bootstrap and sign-in

| Method & path | Body | Result |
| :--- | :--- | :--- |
| `GET /api/setup` | none | `200 { setup_required: true, setup_key_configured }` on a fresh install; `403` once set up |
| `POST /api/setup` | JSON `{ setup_key, admin: { username }, instance_application: { label } }` (`admin`, `instance_application` or both) | `201 { admin: { username, password }, instance_application: { client_id, label, client_secret } }`, each secret generated and answered **once**. `403`: no key configured, wrong key, or already set up. `409`: an Instance Application without `DANN_INSTANCE_ISSUER`. Runs the migrations. **First run only** |
| `POST /api/login/replace-password` | JSON `{ username, password, new_password }`, or `{ username, code, replacement_attempt, new_password }` | `204`. A generated or expired password signs nobody in until replaced: `/api/login` answers `403 {"error":"password_must_be_replaced","replaced_by":…}`. The first admin and a break-glass admin replace by presenting the old password; anyone else by a code |
| `POST /api/login` | form `username`, `password`, with the anti-CSRF pair | `200 { subject, issued_at, expires_at }` and the session cookie (`HttpOnly`, `Secure`, `SameSite=Strict`). `400` (no body) for any refused sign-in; `403` (no body) for a missing anti-CSRF pair. `403 {"error":"second_step_required"}` or `"enrolment_required"`, with a `second_step_attempt`: the right password, and an authenticator-app code is owed (the admin holds an app, or the instance setting `admin-second-step` is `required`) |
| `POST /api/login/second-step` | JSON `{ username, second_step_attempt, code }`, plus `label` when enrolling, with the anti-CSRF pair | `200`, the session cookie, as `/api/login`. Never asked of a break-glass admin or of one signing in by SSO |
| `GET /api/session` | none | Who is signed in and until when |
| `POST /api/logout` | none | `204`, clears the cookie |
| `GET /api/login-config` | none | Whether the admin SSO button shows, its label and registration id |
| `GET /api/break-glass` | none | `{ armed }`: whether `DANN_CONSOLE_BREAK_GLASS_KEY` is set |
| `POST /api/break-glass` | JSON `{ break_glass_key, username }` | Only while `DANN_CONSOLE_BREAK_GLASS_KEY` is set: `201 { username, password, expires_ms }`, an admin holding every instance permission for 24 hours, password answered once and replaced before use. `409`: an admin by that name exists |
| `POST /api/instance/token` | form `grant_type=client_credentials`, HTTP Basic `client_id:client_secret` | An Instance Application's five-minute token, sent as `Authorization: Bearer`. Instance permissions only: no act inside a realm |

## Realms: base `/api/authentication`

| Method & path | Notes |
| :--- | :--- |
| `GET /api/authentication/realms` | The realms this admin may see |
| `POST /api/authentication/realms` | Create or update (upserts by `realmId`). Form fields, camelCase: `realmId` (`^[a-zA-Z0-9_-]+$`, never changed), `name` (required on every save, plain text, at most 255), `issuer` (absent ⇒ `{DANN_OIDC_DEFAULT_ISSUER}/realms/{realmId}`, fixed once stored), `signatureAlgorithm` (default `RS256`), `accessTokenExpiration`, and the realm's policy fields (`sessionIdleTimeoutMs`, `sessionMaxLifetimeMs`, `refreshChainLifetimeMs`, `flowCeiling`, `eventRetentionMs`, `inactivityPeriodMs`, `profileEditable`, `accessTokenRecording`, `invitationCodeLifetimeMs`, `passwordResetCodeTtlMs`, `signInCodeLifetimeMs`, `signInLinkLifetimeMs`, `staySignedInWhenBrowserCloses`, locales); an absent field keeps the stored value. Creating mints the signing keys, DANN's own store (`dann`, disabled) and DANN's own systems. 🔒 `ES256` needs Basic and any other non-RS256 algorithm Business Advanced: refused with **`400`**. 🔒 Business: a `profileEditable` that lets people edit a claim they could not before is `403` (one naming `picture` is `400` on any licence); `accessTokenRecording` naming `SCREEN` or `SCREEN_LESS` is **`400`**. Empty turns recording off, never refused |
| `DELETE /api/authentication/realms/{realmId}` | ⚠️ Deletes the realm and everything in it, keys included; every token it issued stops verifying. No undo |
| `GET …/realms/{realmId}/keys` | The realm's signing keys, never key material |
| `POST …/realms/{realmId}/refresh-keys?rotation_period_days=` | Rotate one realm's keys: each kind whose newest key is older than that many days gets a successor; `0` rotates every kind now. A new key is published before it is signed with. A key has no expiry |
| `POST /api/authentication/system/refresh-all-keys?rotation_period_days=` | Rotate every realm's keys, and the instance's own |
| `GET …/realms/{realmId}/key-removals`, `DELETE …/realms/{realmId}/keys/{keyId}` | What removing each key would cost, then remove one. Needs the instance permission `remove-realm-key`, which no realm permission grants. Removing the last key of a kind the realm must hold writes its successor. |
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
| `POST users/workload` | JSON `{ label, may_reach, capabilities: [{system, name}], access_token_expiration, key_pair_algorithm }` → `{ client_id, secret }`, both generated, answered **once**; with `key_pair_algorithm` (`RS256` or `ES256`) a generated key pair in place of the secret → `{ client_id, private_key_pem, private_key_jwk }` |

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
# DANN's own store is created disabled; enabling it puts its button on the sign-in page
session -X POST "$R/identity-sources" -H 'Content-Type: application/json' \
  -d '{"identity":"dann","label":"DANN","kind":"LOCAL_STORE","enabled":true}'
```

The client then uses `{issuer}/.well-known/openid-configuration` (Basic) and `/realms/acme/authorize`.

## Credentials: base `/api/authentication/realms/{realmId}`, `?subject=` on each

| Method & path | Notes |
| :--- | :--- |
| `GET users/credentials` | Every credential held, revoked ones too; never check material |
| `POST users/credentials` | JSON `{ label, expires_ms }` → `{ secret }` once: a client secret or personal access token. Several may live at once, so a secret is rolled without an outage |
| `POST users/credentials/client-key` | JSON `{ label, algorithm }`, `RS256` (RSA 2048) or `ES256` (EC P-256): DANN generates the key pair → `{ credential, private_key_pem, private_key_jwk }`, the private half answered **once**. A client's assertion names the realm's issuer as its only `aud`. A key or key address of the client's own (`check_material`, `check_material_at`) is refused `400` |
| `POST users/credentials/public` | JSON `{ label }`: a public client |
| `POST users/credentials/address` | JSON `{ label, channel: EMAIL\|SMS, address }` |
| `POST users/credentials/{credentialId}/rotate`, `DELETE users/credentials/{credentialId}` | Rotate or revoke one |

## People: base `/api/authentication/realms/{realmId}`

| Method & path | Notes |
| :--- | :--- |
| `GET users` | A page at a time; `subject` or `handle` finds one |
| `POST users` | JSON. Create: `{ source_identity: "dann", address: { label, channel, address } }`; the subject is generated. Only DANN's own store takes people this way: people behind a connector or an upstream identity source are recorded when they first sign in |
| `DELETE users?subject=` | Removes the record. A person who signs in again comes back as a new subject: block instead |
| `POST users/block?subject=`, `POST users/unblock?subject=` | Block: disables, ends every session, deletes every refresh chain |
| `POST users/credential?subject=` | Issue a password DANN generates, answered once, replaced at the next sign-in |
| `POST users/invite?subject=` | 🔒 Business, `403`. Sends an invitation code through the realm's events; the person sets a first password |
| `GET`/`POST users/profile?subject=` | The stored profile claims. `email_verified` is DANN's to set: sending `true` where it is not already `true` for that address is `400`. `picture` is never typed: repeating the stored one keeps it, leaving it out clears it, anything else is `400` |
| `GET users/grants?subject=`, `POST users/grants/revoke?subject=&holderKind=&holderId=` | What the person delegated, and revoking one delegation |
| `GET users/sessions?subject=`, `POST users/sessions/{presenceId}/end?subject=` | Sessions, and ending one |
| `GET users/access-tokens?subject=` | Recorded live access tokens (empty unless the realm records them) |
| `POST users/access-tokens/revoke?subject=&jti=` | 🔒 Business, `403`. Revoke one access token |
| `GET`/`POST erasure-requests`, `POST person-export` | Forget a person, or export what DANN holds for them |

A password reset (a person asking for a code at the sign-in page) is 🔒 Business, at sign-in; there is no admin act.

## Identity sources: base `/api/authentication/realms/{realmId}`

An identity source is where a realm's people come from. Kinds: `LOCAL_STORE` (DANN's own store, `dann`, created with the realm, disabled),
`INTEGRATION_SERVICE` (a connector: the Identity Connector contract, LDAP, BankID; see the `dann-external-identity`
skill) and `UPSTREAM_PROVIDER` (an OpenID Provider DANN signs in to as a client).

| Method & path | Notes |
| :--- | :--- |
| `GET identity-sources` | The realm's identity sources. An upstream secret is never returned (`client_secret_set`) |
| `POST identity-sources` | JSON, upserts on `identity`. Common: `identity` (fixed forever: half of every person's anchor), `label`, `kind` (fixed), `enabled` (an enabled identity source has its button on the sign-in page and its address works; a disabled one has neither, and disabling it ends every session signed in through it), `icon_id`, `credential_recovery_uri`, `registration_uri`. DANN's own store: `ways_to_sign_in`, any of `PASSWORD`, `CODE`, `LINK`, `PASSKEY` (a new one offers `PASSWORD` alone), `layout` (`ALL_AT_ONCE` or `ADDRESS_FIRST`), `offers_authenticator_app`. Connector: `base_url` (absolute; DANN appends `/v1/…`), `ways_to_sign_in` `PASSKEY` or nothing, `offers_authenticator_app`. 🔒 Basic, at sign-in; a ceremony connector 🔒 eID add-on or Business Advanced, at sign-in. Upstream: `issuer` (its token endpoint must be `https`, else `400`), `client_id`, `client_secret` (write-only; omitted keeps it, `client_secret_removed` clears it), `claims` (capability → claim), `acr_claim`, `acr_mapping`, `additional_scopes` (asked beside `openid`; none asks `openid` alone; `offline_access` is never sent), `national_identity_number_claim`, `country_claim` or `fixed_country`, `credential_method` (`client_secret`, `none`, `federated_credential`, `private_key_jwt`), `assertion_audience`, `copied_claims` (custom attribute key → claim), `attached_connector` (`{ base_url, answerers }`: a connector that says more about the identity source's people, each detail answered by `IDENTITY_SOURCE` or `CONNECTOR`). People are anchored to the provider's `sub`. 🔒 Basic, at sign-in. 🔒 Business, `403`: choosing `federated_credential` or `private_key_jwt`, or changing a federated credential's audience; keeping it or leaving it never is. 🔒 Business Advanced, `403`: attaching a connector or widening what it answers; keeping, narrowing or detaching never is |
| `DELETE identity-sources?identity=` | ⚠️ Removes every person anchored to the identity source, then the identity source. Read `GET identity-source-removal?identity=` first for the count. DANN's own store is never removed (`409`): disable it instead |
| `PUT identity-sources/order` | JSON `{ identities: [...] }`, every identity source once |
| `GET identity-source-discovery?issuer=` | What an upstream publishes, read live |
| `GET identity-source-declaration` | What a connector declares it offers now |
| `POST test-sign-in`, `GET test-sign-in` | Run an upstream identity source's real sign-in and stop before admitting anyone; read the report |
| `GET identity-source-keys?identity=` | An upstream identity source's own keys, as certificates |
| `POST identity-source-keys?identity=`, `POST identity-source-keys/{keyId}/in-use?identity=` | 🔒 Business, `403`. Generate a key for `private_key_jwt`; mark it in use once its certificate is uploaded to the provider |
| `GET identity-source-keys/{keyId}/certificate?identity=`, `DELETE identity-source-keys/{keyId}?identity=` | Download a certificate (PEM); remove a key |
| `POST identity-source-icons`, `GET identity-source-icons/{iconId}` | Identity source pictures |

The redirect URI to register at an upstream provider is `{realm issuer}/oidc/{identity}/callback`. An identity source opens directly
at `/realms/{realmId}/signin?source={identity}`. What DANN asks a provider for and trusts is in the `dann-external-identity`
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
| `GET`/`POST …/realms/{realmId}/subscriptions`, `DELETE …/subscriptions/{subscriptionId}` | JSON `{ id, receiver, receives_at, selection }`: who is told what a realm produces. `receives_at` is an `https` address, else `400` |
| `GET …/realms/{realmId}/event-deliveries`, `POST …/event-deliveries/{deliveryId}/redeliver` | Deliveries and redelivery |
| `/api/instance/subscriptions` | JSON `{ id, application_id, selection }` across every realm: `application_id` is the `client_id` of the Instance Application it delivers to, which holds the address (`receives_at` on the application) |
| `/api/instance/event-deliveries` | Deliveries across every realm |

Events are delivered on every tier.

## Console admins and permissions: base `/api/admin`

| Method & path | Notes |
| :--- | :--- |
| `GET /api/admin/users`, `POST /api/admin/users` (form or multipart), `DELETE /api/admin/users` | Console admins |
| `POST /api/admin/users/reset-secret`, `POST /api/admin/users/require-new-password` | Recovery |
| `GET /api/admin/operations` | Every operation name a permission may hold |
| `GET`/`POST`/`DELETE /api/admin/users/permissions` | JSON `{ realm_id, operations, expires_ms }`; no `realm_id` is the instance arm |
| `/api/admin/permission-requests` (`…/{id}/approve`, `…/refuse`, `…/withdraw`) | An admin asking for a permission |
| `GET /api/admin/users/authenticator-apps?username=`, `POST …/authenticator-apps/{id}/revoke?username=` | Another admin's authenticator apps (`view-admin`), and revoking one with a `reason` (`write-admin`) |
| `GET`/`POST /api/admin/oidc-role-mappings, `DELETE …/{id}` | Admin SSO: `{ claim_name, claim_value, realm_id, operations }` (the `dann-console-sso` skill) |
| `GET /api/admin/system/info`, `…/settings`, `…/migrations/status`, `…/migrations/pending`, `POST …/migrations/execute` | Version, settings, schema migrations |

## The instance: base `/api/instance`

| Method & path | Notes |
| :--- | :--- |
| `GET`/`POST`/`DELETE /api/instance/applications` | Instance Applications: programs acting on the instance, or receiving instance subscriptions at `receives_at` (an `https` address, else `400`). One that only receives needs no secret |
| `…/applications/permissions?client_id=`, `…/applications/secrets?client_id=`, `…/applications/own/secrets` | Their instance permissions and secrets |
| `GET /api/instance/settings`, `PUT`/`DELETE /api/instance/settings?name=` | Password rules: `password-minimum-length` (15), `password-history`, `password-maximum-age`, `admin-code-channel-order`; and `admin-second-step` (`required` or not), whether every console admin's password sign-in asks an authenticator app |
| `/api/instance/erasure-requests`, `/api/instance/person-export` | Erasure across every realm |

## Gateway routes: `/api/gateway/realms`

| Method & path | Notes |
| :--- | :--- |
| `GET /api/gateway/realms` | Every realm, with or without a route |
| `POST /api/gateway/realms` | JSON `{ realm_id, url, propagate_errors, system_id }`. `system_id` is required and names a system the realm holds; a token is accepted only when its `aud` holds that system's resource indicator, and a route naming no system refuses every token. 🔒 Business Advanced: stored under any licence, but `dann-gateway` does not start without it (the `dann-gateway` skill) |

## Licence as the console sees it

| Method & path | Notes |
| :--- | :--- |
| `GET /api/license` | The licence being enforced (the Free default when none is valid) |
| `GET /api/license/configured` | The licence that was configured |

The operator view with the key's source is `GET /actuator/license` (the `dann-licensing` skill).
