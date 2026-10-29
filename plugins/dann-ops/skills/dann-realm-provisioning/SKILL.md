---
name: dann-realm-provisioning
description: 'Provision DANN over the console admin API: first-run setup, admin sign-in, and creating realms, systems, the client_ids people sign in with, workloads, people, doors (DANN''s own store, connectors, upstream OpenID Providers), sign-in strength, invitations, token revocation, gateway routes and admin permissions. Use when scripting or automating DANN setup, bootstrapping a fresh install, creating a realm, system or client, or working out which admin endpoint does what and which licence tier it needs. Triggers on: "create a realm", "create a client", "register a system", "bootstrap DANN", "/api/setup", "admin login", "provision DANN", "register an OAuth client", "console admin API", "first run setup", "add a door", "upstream OpenID Provider door", "invite a user", "add gateway route", "Instance Application".'
---

# DANN realm provisioning

Applies to DANN `2026.0.x`. Provisioning is the **console** admin API, a plain JSON/form HTTP surface that suits
automation. The console's screens drive these same endpoints: use the screens for one-off changes and the API for
repeatable setup. Confirm the console version first, and stop if it is outside `2026.0.x`:

```bash
curl -H "Authorization: Bearer $DANN_SECURITY_MONITORING_TOKEN" http://console:8080/actuator/info   # build.version
```

## Licence

Read the tier before provisioning anything licensed (the `dann-licensing` skill has the tier map):

```bash
curl -H "Authorization: Bearer $DANN_SECURITY_MONITORING_TOKEN" http://console:8080/actuator/license
```

| What you provision | Needs |
| :--- | :--- |
| Realms (RS256), systems, workloads (`client_credentials`), people, blocking, ending sessions, revoking grants, subscriptions, admins | Free: never gated |
| People signing in to a system (authorization code, id_token, UserInfo); ES256 realms; acr policy rules | Basic |
| A connector door (Identity Connector, e.g. LDAP) or an upstream OpenID Provider door (Entra ID, Google, Freja, …) | Basic |
| A connector door whose connector runs a ceremony (Swedish BankID) | eID add-on (on Basic or Business), or Business Advanced |
| A least sign-in strength on a system; a signed assertion on an upstream door; invitations; letting people edit their profile; recording and revoking access tokens; password reset; hybrid and implicit response types | Business |
| Realm signing algorithms beyond RS256 and ES256; gateway routes; field-level encryption | Business Advanced |
| An audit trail of every admin act | Audit add-on, or Business Advanced |

If the operator's licence lacks what they ask for, say so first, name the smallest tier or add-on that adds it, and
point at <https://www.dann.se/pricing>; never quote a price. Two shapes of "not licensed" exist here: some acts the
console **refuses** (each marked at its step in [reference.md](./reference.md)), and others it **stores** and
`dann-access` refuses at sign-in (doors, response types, password reset). Reading, removing and turning something off
are never refused for the licence.

## Read this first: the traps

1. **`/api/setup` is first-run only, and works only with the setup key.** `POST /api/setup` presents the key configured
   as `dann.console.setup-key` (`DANN_CONSOLE_SETUP_KEY`, at least 32 characters) and creates the **first** console
   admin, the first **Instance Application**, or both; each is answered its DANN-generated secret **once**. After that
   it is `403` forever, and the key does nothing: it is not a reset. Without a configured key, setup is refused.
   `GET /api/setup` answers `{ "setup_required": true, "setup_key_configured": … }` on a fresh install and `403` once
   set up. When no admin can sign in any more, the way back is **break glass** (`DANN_CONSOLE_BREAK_GLASS_KEY`,
   `POST /api/break-glass`), never setup.
2. **Four credentials, never interchangeable.** The **admin session** from `POST /api/login` comes back as the
   `HttpOnly` cookie `__Host-DANN_CONSOLE_SESSION`, **never in the body**: keep it in a curl cookie jar. Every
   state-changing call carrying that cookie, and every `POST /api/login`, also carries an **anti-CSRF pair**: one value
   of your choosing, sent as the cookie `__Host-XSRF-TOKEN` and as the header `X-XSRF-TOKEN`; without it the call is
   `403` with no body. (A client may instead send the session as `Authorization: Bearer <value>`, which needs no
   pair.) An **Instance Application's** token (`POST /api/instance/token`, `client_credentials`) is the credential for
   a program such as Terraform; it holds instance permissions only, so it may create a realm but not act inside one.
   The **monitoring token** is for `/actuator/*` only, and a **realm's tokens** come from `dann-access` and never
   reach the console. The wrong one is the usual unexplained `401`.
3. **An admin holds exactly what was granted.** The first admin holds every instance permission, and creating a realm
   gives its creator that realm. Every other admin, SSO admins included, holds nothing until someone with
   `grant-permission` grants it. Missing a permission is `403`, not `401`.
4. **A realm holds systems, and a system is what tokens are for.** A realm is DANN's unit of isolation: its own issuer,
   signing keys, doors, people and systems. Nothing is seeded but DANN's own store (identity `dann`, **off the sign-in
   page**) and DANN's own systems: a realm mints no access token until you register a system, and nobody can sign in
   until a door is offered.
5. **Nothing that identifies is typed.** A system's id, a `client_id`, a workload's `client_id` and secret, a person's
   subject: DANN generates each and answers it once. What you type is a name or a label.
6. **The realm's issuer is fixed at creation.** Omit `issuer` and DANN stores `{dann.oidc.default-issuer}/realms/{id}`,
   where the console's default is `http://localhost:8080`. Either pass `issuer` (the address people and resource
   servers reach `dann-access` on) or set `DANN_OIDC_DEFAULTISSUER` on the console before creating realms.

## The core flow

```bash
CONSOLE=https://console.example.com      # the session cookie is Secure: curl keeps it from https:// or localhost

# 1. First run only, with the setup key: the first admin, whose password is generated and answered once
curl -X POST "$CONSOLE/api/setup" -H 'Content-Type: application/json' \
  -d '{"setup_key":"<setup key>","admin":{"username":"admin"}}'          # 201 → {admin:{username,password}}

# 1b. The generated password signs nobody in until it is replaced, by presenting it
curl -X POST "$CONSOLE/api/login/replace-password" -H 'Content-Type: application/json' \
  -d '{"username":"admin","password":"<generated>","new_password":"<at least 15 characters>"}'   # 204

# 2. Sign in → the session cookie, sent from then on with the anti-CSRF pair
JAR="$(mktemp)"; XSRF="$(openssl rand -hex 16)"
session() { curl -fsS -b "$JAR" -b "__Host-XSRF-TOKEN=$XSRF" -H "X-XSRF-TOKEN: $XSRF" "$@"; }
session -c "$JAR" -X POST "$CONSOLE/api/login" \
  --data-urlencode username=admin --data-urlencode 'password=<new password>'   # 200 → {subject, issued_at, expires_at}

# 3. Create a realm (form fields, camelCase); this mints its signing keys and DANN's own store
session -X POST "$CONSOLE/api/authentication/realms" \
  --data-urlencode realmId=acme --data-urlencode name=Acme \
  --data-urlencode issuer=https://access.example.com/realms/acme              # 200, empty body

# 4. Register a system: what a token is for. The answer carries its generated id.
SYSTEM=$(session -X POST "$CONSOLE/api/authentication/realms/acme/protected-systems" \
  -H 'Content-Type: application/json' \
  -d '{"resource_indicator":"https://payroll.example.com","name":"Payroll",
       "capabilities":[{"name":"read","description":"Read payroll"}]}' | jq -r .id)

# 5. A workload: a job that authenticates as itself (client_credentials, Free).
#    DANN generates BOTH its client_id and its secret and answers them once.
session -X POST "$CONSOLE/api/authentication/realms/acme/users/workload" -H 'Content-Type: application/json' \
  -d "{\"label\":\"payroll-export\",\"may_reach\":[\"$SYSTEM\"],
       \"capabilities\":[{\"system\":\"$SYSTEM\",\"name\":\"read\"}]}"         # 200 → {client_id, secret}
```

The workload now gets tokens from `dann-access` at `/realms/acme/token` with `client_credentials`; a token
request names the system it is for with `resource=https://payroll.example.com`. `may_reach` and a
capability name a system by its generated id, never by its resource indicator.

## People signing in (Basic)

A system people sign in to carries its own sign-in configuration (`redirect_uris`, `response_types`, `party`, PKCE,
logout addresses) and is identified on the wire by an **application user** whose generated `client_id` you mint
separately, then give a secret (confidential) or a public credential. People need a door the realm offers. The steps,
with every field, are in [reference.md](./reference.md#people-signing-in-to-a-system):

1. Save the system with `redirect_uris` and `"response_types":["code"]`.
2. `POST …/protected-systems/application-users?systemId=<id>` → `{client_id}`.
3. `POST …/users/credentials?subject=<client_id>` `{label}` → `{secret}` once; or `…/users/credentials/public` for a
   public client (PKCE).
4. Offer a door: DANN's own store (`PUT …/identity-sources/offered?identity=dann` `{"offered":true}`), a connector
   door, or an upstream OpenID Provider door.
5. For DANN's own store, record people (`POST …/users` with `source_identity: "dann"` and an address) and either issue
   a password (`POST …/users/credential`, answered once, replaced at first sign-in) or send an invitation (Business).

## Default action

Detect state with `GET /api/setup`; if `setup_required`, `POST /api/setup` once with the setup key; replace the
generated password; `POST /api/login` with the anti-CSRF pair; read the licence; then realm → system → client_id or
workload → door → people. On `401`, check you are sending the admin session (not the monitoring token or a realm
token); a `403` with no body is a missing or mismatched anti-CSRF pair; a `403` with a message naming the licence is
a gated act. Provisioning writes state: before a destructive call (deleting a realm, a door, a system; rotating keys)
confirm with the operator. Deleting a realm takes everything in it, signing keys included; deleting a door removes
every person anchored to it.

## Invariants (these survive releases)

- `POST /api/setup` works **once**, and only with the configured setup key; it is not a reset.
- The **admin session** (the cookie `/api/login` sets, never its body) authorizes the admin API, with an anti-CSRF pair
  on every state-changing call that carries the cookie; it is not the monitoring token and not a realm token.
- Everything lives under a realm; a realm issues no access token until it has a system.
- Identifiers are generated and answered once; what an operator types is a name or a label.
- A licence gates the act that adds a value, never what is already saved.
