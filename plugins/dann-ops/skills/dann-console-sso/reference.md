# Console admin SSO — reference (`2026.0.x`)

Configuration for delegating **console admin** login to an external OIDC provider. See `SKILL.md` for the model and
traps. All properties live under `dann.security.oauth2.*` — **not** `spring.security.oauth2.client.*`.

## Environment

| Env var | Property | Default | Meaning |
| :--- | :--- | :--- | :--- |
| `DANN_SECURITY_OAUTH2_ENABLED` | `dann.security.oauth2.enabled` | `false` | Turn SSO on. Read at startup by a live bean: the same image, no rebuild |
| `DANN_SECURITY_OAUTH2_CLIENTID` | `…client-id` | — | RP client id (required when enabled) |
| `DANN_SECURITY_OAUTH2_CLIENTSECRET` | `…client-secret` | — | RP client secret |
| `DANN_SECURITY_OAUTH2_ISSUERURI` | `…issuer-uri` | — | OIDC issuer (required when enabled). Discovery reads `{issuerUri}/.well-known/openid-configuration` |
| `DANN_SECURITY_OAUTH2_REGISTRATIONID` | `…registration-id` | `oidc` | Path segment in the RP routes (below) |
| `DANN_SECURITY_OAUTH2_SCOPES` | `…scopes` | `openid,profile,email` | Requested scopes |
| `DANN_SECURITY_OAUTH2_BUTTONLABEL` | `…button-label` | `Sign in with SSO` | Login-page button text |
| `DANN_SECURITY_OAUTH2_ROLESCLAIM` | `…roles-claim` | `roles` | The id_token claim a mapping looks in when it names none (your provider's group/role claim) |
| `DANN_SECURITY_OAUTH2_USERNAMECLAIM` | `…username-claim` | `preferred_username` | Claim used as the admin's username, assigned once at first sign-in (`sub` when the claim is longer than 50 characters) |
| `DANN_SECURITY_OAUTH2_EMAILCLAIM` | `…email-claim` | `email` | Claim used as the email |
| `DANN_SECURITY_OAUTH2_RESPONSETIMEOUT` | `…response-timeout` | `30s` | Timeout for calls to the provider |

When `enabled=true`, `client-id` and `issuer-uri` **must** be set or the console fails at startup. Each variable also
binds with underscores for the dashes (`DANN_SECURITY_OAUTH2_CLIENT_ID`). Mappings as environment variables:
`DANN_SECURITY_OAUTH2_MAPPINGS_0_CLAIMNAME`, `…_0_CLAIMVALUE`, `…_0_REALMID`, `…_0_OPERATIONS_0`, `…_0_OPERATIONS_1`, ….

Not licence-gated on any tier. The audit trail of admin sign-ins is written only with the Audit add-on or Business
Advanced.

## RP routes (register the redirect URI at your IdP)

With `registration-id = oidc` (default):

- **Initiate:** `GET {console}/oauth2/authorization/oidc`
- **Callback / redirect URI to register at the IdP:** `{console}/login/oauth2/code/oidc`

Register the callback URL at the provider exactly, using your console's public URL (e.g.
`https://console.example.com/login/oauth2/code/oidc`).

## Granting admin access — claim → permission mapping

Authenticating via the IdP does not by itself admit anybody. A mapping matches a **claim value** and names a
**permission**: a realm plus the operations held on it, or no realm at all for the arm about DANN as a whole. There are
no admin roles or authorities — what an admin may do is a permission, and the console can grant one directly too.

**Two places a mapping can live, and they are a union rather than a precedence:**

- **At deployment**, under `dann.security.oauth2.mappings[]` — the only way to reach an **SSO-only console with no
  local admin**, because the API below needs an admin to already be signed in:

  ```yaml
  dann.security.oauth2.mappings:
    - claim-value: dann-admins            # claim-name omitted ⇒ the configured roles-claim
      operations: [create-realm, view-admin, grant-permission]   # no realm-id ⇒ the whole instance
    - claim-name: groups
      claim-value: payroll-operators
      realm-id: payroll
      operations: [view-user, edit-user]
  ```

- **Through the API:** `GET/POST /api/admin/oidc-role-mappings`, `DELETE /api/admin/oidc-role-mappings/{id}` (the
  admin session; see the `dann-realm-provisioning` skill). JSON `{ claim_name, claim_value, realm_id, operations }`.
  Authoring one needs `configure-admin-source-mapping`, and `grant-permission` as well when it names operations,
  because it grants them to whoever next arrives with that claim. `GET /api/admin/operations` lists every operation
  name.

**Permissions are seeded once, when DANN first records the admin, not re-synced on every sign-in.** Re-writing them each login would
undo whatever an operator granted in the console afterwards. ⚠️ **Losing the claim still ends access at the next
sign-in**, through admission: a login matching no mapping is not admitted at all. A mapping naming no operations admits
without granting anything — useful when the permission is managed in the console.

⚠️ An operator typo does not take the login down: an unknown operation is dropped and logged, and a mapping that cannot
be read is ignored.

## Provider differences live in three knobs

The console is a generic relying party built from `issuer-uri` via standard discovery — there is no provider-specific
code. Adapt to a provider by setting the three claim names to match its id_token:

| Provider | Typical `roles-claim` | Notes |
| :--- | :--- | :--- |
| Keycloak | `roles` (map a client/realm-roles mapper to a flat `roles` claim) | `preferred_username` / `email` are standard |
| Okta | `groups` | Add a groups claim to the id_token |
| Entra ID | `roles` (app roles) or `groups` | `preferred_username` is standard |
| Google | — (no group claim by default) | Map on `email`/`hd` with a per-mapping `claim-name`, or provision the admin locally |
| Another DANN | A claim that realm releases (e.g. `email`, per mapping) | `issuer-uri` is that realm's issuer. Register the console there as a system with the redirect URI above, mint its `client_id` and a secret (the `dann-realm-provisioning` skill). That DANN needs Basic |

Set `roles-claim` to whatever flat claim your provider emits for group/role membership — or name the claim per mapping
with `claim-name`, which is what you want when matching on something like `email` or `hd`. If the provider emits no
group claim at all, either map on a claim it does emit or provision the admin locally and use SSO only for
authentication.

## Break-glass

Local username/password login is **always** available on the console login page alongside the SSO button, and SSO is
**never** licence-gated. A misconfigured IdP, an expired client secret, or a licence lapse cannot lock admins out: sign
in locally and fix the configuration. When no admin can sign in at all, break glass (`DANN_CONSOLE_BREAK_GLASS_KEY`,
the `dann-realm-provisioning` skill) creates an admin holding every instance permission for 24 hours.
