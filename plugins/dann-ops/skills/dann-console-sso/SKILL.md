---
name: dann-console-sso
description: 'Delegate DANN console admin login to an external OIDC provider (Entra / Google / Okta / Keycloak / another DANN). Use when enabling admin SSO, mapping IdP claims to console admin permissions, registering the redirect URI, or debugging an SSO login that authenticates but grants no access. Triggers on: "console admin SSO", "admin OIDC login", "DANN_SECURITY_OAUTH2_ENABLED", "sign in with SSO", "map OIDC roles to admin", "oidc-role-mappings", "console redirect URI", "admin login with Okta/Entra/Keycloak".'
---

# DANN console admin SSO

Applies to DANN `2026.0.x`. The console can delegate **admin** login to any spec-compliant OIDC provider: the console
acts as a relying party, discovers the provider from its `issuer-uri`, and there is no provider-specific code — provider
differences are absorbed by three claim-name settings. This is **admin** login only; it is unrelated to how realms'
end users authenticate. Confirm the console version first:

```bash
curl -H "Authorization: Bearer $DANN_SECURITY_MONITORING_TOKEN" http://console:8080/actuator/info   # build.version
```

Stop if the version is outside `2026.0.x`.

## Licence

Console admin SSO is **not licence-gated on any tier, Free included**: no licence flag turns it on or off, and nothing
in `GET /actuator/license` bears on it. Two things nearby are licensed:

- **Another DANN as the provider** needs Basic on *that* DANN (OpenID and the authorization code flow), because the
  console signs in to it like any relying party. A provider realm on the Free tier cannot serve as the console's IdP.
- **The audit trail of admin sign-ins** (SSO admitted or refused) is written only with the Audit add-on or Business
  Advanced. Without it, sign-in still works and nothing is written.

Do not suggest a tier to make SSO work; nothing to buy unlocks it.

## Read this first — the traps

1. **SSO is off by default and never licence-gated, so it cannot lock admins out.** Local username/password sign-in
   **always** stays on the sign-in page beside the SSO button, and nothing disables it. A broken IdP, an expired client
   secret or a licence lapse never locks you out: sign in locally and fix the configuration. **Keep a local admin.**
   When no admin can sign in at all, the way back is break glass (`DANN_CONSOLE_BREAK_GLASS_KEY`), not SSO.
2. **The properties are `dann.security.oauth2.*`, not `spring.security.oauth2.client.*`.** DANN has no Spring OAuth2
   client on the classpath; the standard Spring OAuth2 client properties do nothing. Configure only the
   `DANN_SECURITY_OAUTH2_*` variables (full list in [reference.md](./reference.md)).
3. **Authenticating is not the same as being admitted.** A sign-in is admitted only if a claim value matches a
   mapping, authored at deployment under `dann.security.oauth2.mappings[]` or through `/api/admin/oidc-role-mappings`.
   With no matching mapping the person is **not admitted at all**, and a disabled admin is refused whatever the claim
   says. A mapping names a **permission** (a realm and its operations, or no realm for DANN as a whole); a mapping that
   names no operations admits without granting anything, which is the usual "SSO works but I see nothing" report.
   ⚠️ **Permissions are seeded once, when DANN first records the admin, not re-synced per sign-in**, so a grant made in
   the console afterwards survives, and a mapping changed later does not reach admins already recorded. Losing the
   claim still ends access at the next sign-in, through admission.
4. **Register the exact callback URL at the IdP.** With the default `registration-id=oidc`, the redirect URI is
   `{console}/login/oauth2/code/oidc` (using the console's public URL). A wrong or missing redirect URI fails the
   callback.
5. **Enabling SSO without `client-id` + `issuer-uri` fails startup validation.** Both are required when
   `enabled=true`; discovery reads `{issuer-uri}/.well-known/openid-configuration`, so that must be reachable from the
   console.

## Enabling SSO

```bash
DANN_SECURITY_OAUTH2_ENABLED=true
DANN_SECURITY_OAUTH2_CLIENTID=<rp-client-id>
DANN_SECURITY_OAUTH2_CLIENTSECRET=<rp-client-secret>
DANN_SECURITY_OAUTH2_ISSUERURI=https://idp.example.com          # discovery endpoint derived from this
DANN_SECURITY_OAUTH2_ROLESCLAIM=roles                           # your provider's group/role claim
# optional: DANN_SECURITY_OAUTH2_BUTTONLABEL="Sign in with Okta", …USERNAMECLAIM, …EMAILCLAIM
```

`enabled` is read at startup by a live bean, so the same image switches SSO on by its environment, with no rebuild.
Register the console at the provider as a confidential web application (authorization code; DANN always sends PKCE)
with the redirect URI `{console}/login/oauth2/code/oidc`. Each property also binds with underscores for its dashes
(`DANN_SECURITY_OAUTH2_CLIENT_ID`).

## Granting admin access

1. Point `roles-claim` at the claim your provider emits for group/role membership (`roles`, `groups`, …), or name the
   claim per mapping with `claim-name`.
2. Author the mappings. **At deployment**, the only route that works before any admin exists (as environment
   variables: `DANN_SECURITY_OAUTH2_MAPPINGS_0_CLAIMVALUE=dann-admins`,
   `DANN_SECURITY_OAUTH2_MAPPINGS_0_OPERATIONS_0=create-realm`, …):

   ```yaml
   dann.security.oauth2.mappings:
     - claim-value: dann-admins
       operations: [create-realm, view-admin, grant-permission]
   ```

   **Or through the API** once an admin can sign in: `POST /api/admin/oidc-role-mappings` with the admin session (the
   `dann-realm-provisioning` skill), JSON `{ claim_name, claim_value, realm_id, operations }`. It needs
   `configure-admin-source-mapping`, and also `grant-permission` when the mapping names operations.
3. If your provider emits no group claim (e.g. Google by default), map on a claim it does emit (`email`, `hd`) or
   provision the admin locally and use SSO only for authentication.
4. For a console with **no local admin at all**, a deployment mapping must admit someone holding `grant-permission`,
   or nobody can manage admins. `dann.security.setup.completed=true` closes first-run setup from the start.

Adapting to a provider is only ever `issuer-uri` + credentials + the three claim names (`roles-claim`,
`username-claim`, `email-claim`) — see the provider table in [reference.md](./reference.md).

## Default action

For "SSO login succeeds but I have no access": check that a mapping exists for the value in the user's claim — in
`dann.security.oauth2.mappings[]` **or** `/api/admin/oidc-role-mappings` — that it names the operations you expect, and
that the claim named by `roles-claim` (or the mapping's own `claim-name`) is one your provider actually emits. For "the callback fails":
verify the redirect URI registered at the IdP is exactly `{console}/login/oauth2/code/{registration-id}` with the
console's public URL. For "SSO won't turn on": both `client-id` and `issuer-uri` must be set and discovery must be
reachable. Changing these env vars requires a **restart** to re-read. Never disable local login to "force" SSO — it is
your break-glass.

## Invariants (these survive releases)

- SSO is **off by default** and **never licence-gated**; local username/password sign-in is **always** available.
- Config lives under **`dann.security.oauth2.*`**, never the Spring OAuth2 client properties.
- Authentication ≠ authorization: admission and what an admin may do come from a **claim → permission mapping**
  (configuration or `/api/admin/oidc-role-mappings`), never from logging in.
- The redirect URI is **`{console}/login/oauth2/code/{registration-id}`** (default `oidc`).
