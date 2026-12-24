---
name: dann-console-sso
description: 'Delegate DANN console admin sign-in to an external OIDC provider (Entra ID, Google, Okta, Keycloak, another DANN): enable it, register the redirect URI, map provider claims to admin permissions, and debug an SSO sign-in that grants no access. Use for "console admin SSO", "DANN_SECURITY_OAUTH2_ENABLED", "oidc-role-mappings".'
---

# DANN console admin SSO

Applies to DANN `2027.1.x`. The console can delegate **admin** sign-in to any OIDC
provider, discovered from `DANN_SECURITY_OAUTH2_ISSUER_URI`; provider differences are three claim-name settings. This is
admin sign-in only, unrelated to how a realm's people sign in. Confirm the console version, and stop if it is outside
`2027.1.x`; for a `2027.0.x` service use this plugin's release `2027.0.0`:

```bash
curl -H "Authorization: Bearer $DANN_SECURITY_MONITORING_TOKEN" http://console:8080/actuator/info   # build.version
```

**reference.md**: every `DANN_SECURITY_OAUTH2_*` variable with its default, the console's redirect routes, the mapping
rules in full with examples, the per-provider claim table (Keycloak, Okta, Entra ID, Google, another DANN), and break
glass.

## Licence

Console admin SSO is not licence-gated on any tier; do not suggest a tier to make it work. Nearby:

- **Another DANN as the provider** needs Basic on that DANN.
- **The audit trail of admin sign-ins** is written only with the Audit add-on or Business Advanced; sign-in works
  without it.

## Traps

1. **SSO cannot lock admins out.** Local username/password sign-in always stays beside the SSO button. A broken
   provider or expired secret: sign in locally and fix it. **Keep a local admin.** When no admin can sign in, use break
   glass (`DANN_CONSOLE_BREAK_GLASS_KEY`), not SSO.
2. **Only `DANN_SECURITY_OAUTH2_*` variables are read.**
3. **Authenticating is not being admitted.** A sign-in is admitted only if a claim value matches a mapping
   (`DANN_SECURITY_OAUTH2_MAPPINGS_<n>_*` or `/api/admin/oidc-role-mappings`); a disabled admin is refused regardless.
   A mapping names a permission (a realm and its operations, or no realm for the whole instance). A mapping with no
   operations admits without granting anything: the usual "SSO works but I see nothing".
4. **Permissions are seeded once, when DANN first records the admin.** A grant made in the console later survives; a
   mapping changed later does not reach admins already recorded. Losing the claim still ends access at the next
   sign-in.
5. **Register the exact callback** `{console public URL}/login/oauth2/code/oidc` (the last segment is
   `DANN_SECURITY_OAUTH2_REGISTRATION_ID`, default `oidc`).
6. **`DANN_SECURITY_OAUTH2_CLIENT_ID` and `DANN_SECURITY_OAUTH2_ISSUER_URI` are required when enabled**, or the
   console fails at start-up; `{issuer}/.well-known/openid-configuration` must be reachable from the console.

## Enabling SSO

```bash
DANN_SECURITY_OAUTH2_ENABLED=true
DANN_SECURITY_OAUTH2_CLIENT_ID=<rp-client-id>
DANN_SECURITY_OAUTH2_CLIENT_SECRET=<rp-client-secret>
DANN_SECURITY_OAUTH2_ISSUER_URI=https://idp.example.com
DANN_SECURITY_OAUTH2_ROLES_CLAIM=roles                          # your provider's group/role claim
# optional: DANN_SECURITY_OAUTH2_BUTTON_LABEL="Sign in with Okta", …_USERNAME_CLAIM, …_EMAIL_CLAIM
```

Register the console at the provider as a confidential web application (authorization code; DANN always sends PKCE)
with the redirect URI above. Settings are read at start-up: change them and restart.

## Granting admin access

1. Point `DANN_SECURITY_OAUTH2_ROLES_CLAIM` at the provider's group/role claim (`roles`, `groups`, …), or name the
   claim per mapping with `_CLAIM_NAME`.
2. Author mappings. **At deployment** (the only route before any admin exists):

   ```bash
   DANN_SECURITY_OAUTH2_MAPPINGS_0_CLAIM_VALUE=dann-admins
   DANN_SECURITY_OAUTH2_MAPPINGS_0_OPERATIONS=create-realm,view-admin,grant-permission
   ```

   **Or through the API** with the admin session (`dann-realm-provisioning` skill): `POST /api/admin/oidc-role-mappings`
   `{ claim_name, claim_value, realm_id, operations }`. Needs `configure-admin-source-mapping`, plus
   `grant-permission` when it names operations. An unknown operation is dropped and logged, never refused;
   `GET /api/admin/operations` lists the names, as `dann operation list` does. With `dann` (`dann-command-line`
   skill):

   ```bash
   dann admin-source-mapping create --claim-name groups --claim-value dann-admins --dann-wide \
     --operation create-realm --operation view-admin --operation grant-permission
   ```
3. A provider with no group claim (Google by default): map on a claim it emits (`email`, `hd`), or provision the admin
   locally and use SSO for authentication only.
4. A console with **no local admin**: a deployment mapping must admit someone holding `grant-permission`.
   `DANN_SECURITY_SETUP_COMPLETED=true` closes first-run setup from the start.

## Default action

- "SSO succeeds but I have no access": find a mapping for the value in the person's claim, in the variables or
  `/api/admin/oidc-role-mappings`; check it names the expected operations and that the claim it reads is one the
  provider emits.
- "The callback fails": the registered redirect URI must be exactly `{console}/login/oauth2/code/{registration-id}`
  with the console's public URL.
- "SSO won't turn on": client id and issuer set, discovery reachable.

Never disable local sign-in to force SSO.
