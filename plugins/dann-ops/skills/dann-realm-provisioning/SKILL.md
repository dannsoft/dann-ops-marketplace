---
name: dann-realm-provisioning
description: 'Provision DANN through the console admin API: first-run setup, admin sign-in, realms, systems, client_ids, workloads, people, identity sources, invitations, gateway routes and admin permissions, with the licence each act needs. Use for "create a realm", "register a client", "bootstrap DANN", "/api/setup", "console admin API".'
---

# DANN realm provisioning

Applies to DANN `2027.1.x`. Provisioning is the **console** admin API (JSON and form HTTP); the console's screens drive
the same endpoints, and so does the command line `dann` (`dann-command-line` skill). Use the screens for one-off
changes, and `dann` for repeatable setup, or the API where a program calls it. Confirm the console version, and stop if
it is outside `2027.1.x`; for a `2027.0.x` service use this plugin's release `2027.0.0`:

```bash
curl -H "Authorization: Bearer $DANN_SECURITY_MONITORING_TOKEN" http://console:8080/actuator/info   # build.version
```

**reference.md**: the provisioning endpoints with their bodies, answers and licence markers (bootstrap and sign-in,
realms and keys, appearance and languages, systems and application users, workloads, credentials, people and their
lists, custom attributes, identity sources, acr rules, rulesets, subscriptions, console admins and permissions, the
instance, gateway routes and header rules), the per-endpoint encodings, and a table of which tier each provisioning act
needs.

## Licence

```bash
curl -H "Authorization: Bearer $DANN_SECURITY_MONITORING_TOKEN" http://console:8080/actuator/license
```

Realms, systems, workloads, people and admins are Free. People signing in to a system, connectors and upstream
identity sources need Basic; invitations, password reset, passkeys and a least sign-in strength need Business; gateway
routes need Business Advanced (full map in reference.md; tiers themselves: `dann-licensing` skill).

If the licence lacks what is asked for, say so first, name the smallest tier or add-on that adds it, and point at
<https://www.dann.se/pricing>; never quote a price. The console **refuses** (`403` or `400`) to add or widen
what the licence does not cover; what a lapsed licence leaves stored stays, and stops working at use. Reading, removing and turning something off are never refused for the
licence.

## Traps

1. **`/api/setup` is first-run only.** `POST /api/setup` presents `DANN_CONSOLE_SETUP_KEY` (at least 32 characters)
   and creates the first console admin, the first **Instance Application**, or both; each secret is answered **once**.
   After that it is `403` forever; it is not a reset. When no admin can sign in, use break glass
   (`DANN_CONSOLE_BREAK_GLASS_KEY`, `POST /api/break-glass`).
2. **Four credentials, never interchangeable.**
   - The **admin session** from `POST /api/login` comes back only as the `HttpOnly` cookie
     `__Host-DANN_CONSOLE_SESSION`, never in the body: use a cookie jar. Every state-changing call with that cookie,
     and every `POST /api/login`, also carries an **anti-CSRF pair**: one value as cookie `__Host-XSRF-TOKEN` and
     header `X-XSRF-TOKEN`; without it, `403` with no body. Sending the session as `Authorization: Bearer` needs no
     pair.
   - An **Instance Application's** token (`POST /api/instance/token`, `client_credentials`) is for programs such as
     Terraform; it holds instance permissions only: it may create a realm but not act inside one.
   - The **monitoring token** is for `/actuator/*` only. A **realm's tokens** come from dann-access and never reach
     the console. The wrong one is the usual unexplained `401`.
3. **An admin holds exactly what was granted.** The first admin holds every instance permission; a realm's creator
   holds that realm. Every other admin, SSO admins included, holds nothing until granted. Missing permission is `403`.
4. **A realm mints no access token until it has a system, and nobody signs in until an identity source is enabled.**
   A new realm holds only DANN's own store (identity `dann`, **disabled**) and DANN's own systems.
5. **Nothing that identifies is typed.** System ids, `client_id`s, workload secrets and subjects are generated and
   answered once. You type names and labels.
6. **The realm's issuer is fixed at creation.** Omitted, it is `{DANN_OIDC_DEFAULT_ISSUER}/realms/{id}` (console
   default `http://localhost:8080`). Pass `issuer` (the address people reach dann-access on), or set
   `DANN_OIDC_DEFAULT_ISSUER` before creating realms.
7. **A JSON body holds only the members the endpoint has.** A member it does not have is `400`, naming it, and
   nothing is saved; send only the fields reference.md lists. `If-Match` and `If-None-Match` are honoured: a change
   whose condition is false is `412` and changes nothing.

## The core flow with `dann`

```bash
CONSOLE=https://console.example.com

# 1. First run only: the first admin. dann asks for the setup key, and writes the generated password to a new file
dann setup complete "$CONSOLE" --admin admin --secret-file generated-password

# 1b. Replace the generated password; dann asks for the new one twice
dann console-admin-password replace "$CONSOLE" --username admin --password-file generated-password

# 2. The admin signs in, in their own browser
dann login "$CONSOLE"

# 3. A realm, a system, and a workload that can access it
dann realm create --realm acme --name Acme --issuer https://access.example.com/realms/acme
dann system create --realm acme --name Payroll --resource-indicator https://payroll.example.com \
  --capability "read=Read payroll"
dann workload create --realm acme --label payroll-export --resource-indicator https://payroll.example.com \
  --capability "https://payroll.example.com read" --secret-file payroll-export-secret
```

`dann` names a system by its resource indicator, never by its generated id. `workload create` says the `client_id` on
standard error; with `--json` and no `--secret-file`, both are in the answer.

## The core flow through the API

```bash
CONSOLE=https://console.example.com      # the session cookie is Secure: curl keeps it from https:// or localhost

# 1. First run only: the first admin, whose password is generated and answered once
curl -X POST "$CONSOLE/api/setup" -H 'Content-Type: application/json' \
  -d '{"setup_key":"<setup key>","admin":{"username":"admin"}}'          # 201 → {admin:{username,password}}

# 1b. Replace the generated password before it signs anyone in
curl -X POST "$CONSOLE/api/login/replace-password" -H 'Content-Type: application/json' \
  -d '{"username":"admin","password":"<generated>","new_password":"<at least 15 characters>"}'   # 204

# 2. Sign in with the anti-CSRF pair
JAR="$(mktemp)"; XSRF="$(openssl rand -hex 16)"
session() { curl -fsS -b "$JAR" -b "__Host-XSRF-TOKEN=$XSRF" -H "X-XSRF-TOKEN: $XSRF" "$@"; }
session -c "$JAR" -X POST "$CONSOLE/api/login" \
  --data-urlencode username=admin --data-urlencode 'password=<new password>'   # 200 → {subject, issued_at, expires_at}
# 403 {"error":"second_step_required"|"enrolment_required"}: POST /api/login/second-step {username, second_step_attempt, code}

# 3. Create a realm (form fields, camelCase)
session -X POST "$CONSOLE/api/authentication/realms" \
  --data-urlencode realmId=acme --data-urlencode name=Acme \
  --data-urlencode issuer=https://access.example.com/realms/acme              # 200, empty body

# 4. Register a system: what a token is for
SYSTEM=$(session -X POST "$CONSOLE/api/authentication/realms/acme/protected-systems" \
  -H 'Content-Type: application/json' \
  -d '{"resource_indicator":"https://payroll.example.com","name":"Payroll",
       "capabilities":[{"name":"read","description":"Read payroll"}]}' | jq -r .id)

# 5. A workload (client_credentials, Free): client_id and secret generated, answered once
session -X POST "$CONSOLE/api/authentication/realms/acme/users/workload" -H 'Content-Type: application/json' \
  -d "{\"label\":\"payroll-export\",\"may_reach\":[\"$SYSTEM\"],
       \"capabilities\":[{\"system\":\"$SYSTEM\",\"name\":\"read\"}]}"         # 200 → {client_id, secret}
```

The workload gets tokens from dann-access at `/realms/acme/token`, naming the system with
`resource=https://payroll.example.com`. `may_reach` and capabilities name a system by its generated id, never by its
resource indicator.

## People signing in (Basic)

Full example in [reference.md](./reference.md#people-signing-in-to-a-system):

1. Save the system with `redirect_uris` and `"response_types":["code"]`.
2. `POST …/protected-systems/application-users?systemId=<id>` → `{client_id}`.
3. `POST …/users/credentials?subject=<client_id>` `{label}` → `{secret}` once; or `…/users/credentials/public` for a
   public client (PKCE).
4. Enable an identity source: DANN's own store (`POST …/identity-sources`
   `{"identity":"dann","label":"DANN","kind":"LOCAL_STORE","enabled":true}`), a connector, or an upstream OpenID
   Provider (`dann-external-identity` skill).
5. For DANN's own store, record people (`POST …/users` with `source_identity: "dann"` and an address), then issue a
   password (`POST …/users/credential`, answered once) or send an invitation (Business). Both need events on
   (`dann-events` skill): the password is replaced by a code. While events are off they answer `409`.

## Default action

`GET /api/setup` (`dann setup show`); if `setup_required`, `POST /api/setup` (`dann setup complete`) once; replace the generated password; sign in; read the
licence; then realm → system → client_id or workload → identity source → people.

- `401`: you are not sending the admin session.
- `403` with no body: missing or mismatched anti-CSRF pair. `403` naming the licence: a gated act.
- Before a destructive call, confirm with the operator. Deleting a realm takes everything in it, signing keys
  included, with no undo. Deleting an identity source removes every person anchored to it.
