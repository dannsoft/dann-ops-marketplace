# Console admin SSO: reference (`2027.1.x`)

Every setting is a `DANN_SECURITY_OAUTH2_*` variable.

## Environment

| Variable | Default | Meaning |
| :--- | :--- | :--- |
| `DANN_SECURITY_OAUTH2_ENABLED` | `false` | Turn SSO on. Read at startup: the same image, no rebuild |
| `DANN_SECURITY_OAUTH2_CLIENT_ID` | — | RP client id (required when enabled) |
| `DANN_SECURITY_OAUTH2_CLIENT_SECRET` | — | RP client secret |
| `DANN_SECURITY_OAUTH2_ISSUER_URI` | — | OIDC issuer (required when enabled). Discovery reads `{issuer}/.well-known/openid-configuration` |
| `DANN_SECURITY_OAUTH2_REGISTRATION_ID` | `oidc` | Path segment in the RP routes (below) |
| `DANN_SECURITY_OAUTH2_SCOPES` | `openid,profile,email` | Requested scopes |
| `DANN_SECURITY_OAUTH2_BUTTON_LABEL` | `Sign in with SSO` | Login-page button text |
| `DANN_SECURITY_OAUTH2_ROLES_CLAIM` | `roles` | The id_token claim a mapping looks in when it names none (your provider's group/role claim) |
| `DANN_SECURITY_OAUTH2_USERNAME_CLAIM` | `preferred_username` | Claim used as the admin's username, assigned once at first sign-in (`sub` when the claim is longer than 50 characters) |
| `DANN_SECURITY_OAUTH2_EMAIL_CLAIM` | `email` | Claim used as the email; an address DANN does not accept as an e-mail address refuses the sign-in |
| `DANN_SECURITY_OAUTH2_RESPONSE_TIMEOUT` | `30s` | How long the provider's answer may take, for discovery, the token and the keys |
| `DANN_SECURITY_OAUTH2_CONNECT_TIMEOUT` | `5s` | How long a connection to the provider may take |
| `DANN_SECURITY_OAUTH2_MAPPINGS_<n>_CLAIM_NAME`, `_CLAIM_VALUE`, `_REALM_ID`, `_OPERATIONS` | none | The deployment mappings, numbered from 0 (below); operations comma-separated |

When `DANN_SECURITY_OAUTH2_ENABLED=true`, `DANN_SECURITY_OAUTH2_CLIENT_ID` and `DANN_SECURITY_OAUTH2_ISSUER_URI`
**must** be set or the console fails at startup.

## RP routes (register the redirect URI at your IdP)

With `DANN_SECURITY_OAUTH2_REGISTRATION_ID=oidc` (default):

- **Initiate:** `GET {console}/oauth2/authorization/oidc`
- **Callback / redirect URI to register at the IdP:** `{console}/login/oauth2/code/oidc`

Register the callback URL at the provider exactly, using your console's public URL (e.g.
`https://console.example.com/login/oauth2/code/oidc`).

## Granting admin access — claim → permission mapping

Authenticating via the IdP does not by itself admit anybody. A mapping matches a **claim value** and names a
**permission**: a realm plus the operations held on it, or no realm at all for the arm about DANN as a whole.

**Mappings live in two places; both apply (a union, not a precedence):**

- **At deployment**, as `DANN_SECURITY_OAUTH2_MAPPINGS_<n>_*` variables: the only way to an **SSO-only console with no
  local admin**, because the API needs a signed-in admin:

  ```bash
  DANN_SECURITY_OAUTH2_MAPPINGS_0_CLAIM_VALUE=dann-admins      # claim name omitted ⇒ DANN_SECURITY_OAUTH2_ROLES_CLAIM
  DANN_SECURITY_OAUTH2_MAPPINGS_0_OPERATIONS=create-realm,view-admin,grant-permission   # no realm ⇒ the whole instance
  DANN_SECURITY_OAUTH2_MAPPINGS_1_CLAIM_NAME=groups
  DANN_SECURITY_OAUTH2_MAPPINGS_1_CLAIM_VALUE=payroll-operators
  DANN_SECURITY_OAUTH2_MAPPINGS_1_REALM_ID=payroll
  DANN_SECURITY_OAUTH2_MAPPINGS_1_OPERATIONS=view-user,write-user
  ```

- **Through the API:** `GET/POST /api/admin/oidc-role-mappings`, `DELETE /api/admin/oidc-role-mappings/{id}` (the
  admin session; see the `dann-realm-provisioning` skill). JSON `{ claim_name, claim_value, realm_id, operations }`.
  Authoring one needs `configure-admin-source-mapping`, and `grant-permission` as well when it names operations,
  because it grants them to whoever next arrives with that claim. `GET /api/admin/operations` lists every operation
  name.

Permissions are seeded once, when DANN first records the admin, not re-synced on every sign-in; losing the claim still
ends access at the next sign-in. A mapping naming no operations admits without granting anything, for permissions
managed in the console. An unknown operation is dropped and logged, and a mapping that cannot be read is ignored.

An admin signing in through SSO is never asked the console's own second step (the `admin-second-step` instance
setting): the provider's second factor is the provider's.

## Provider differences live in three knobs

Adapt to a provider by setting the three claim names to match its id_token:

| Provider | Typical `DANN_SECURITY_OAUTH2_ROLES_CLAIM` | Notes |
| :--- | :--- | :--- |
| Keycloak | `roles` (map a client/realm-roles mapper to a flat `roles` claim) | `preferred_username` / `email` are standard |
| Okta | `groups` | Add a groups claim to the id_token |
| Entra ID | `roles` (app roles) or `groups` | `preferred_username` is standard |
| Google | — (no group claim by default) | Map on `email`/`hd` with a per-mapping `_CLAIM_NAME`, or provision the admin locally |
| Another DANN | A claim that realm releases (e.g. `email`, per mapping) | `DANN_SECURITY_OAUTH2_ISSUER_URI` is that realm's issuer. Register the console there as a system with the redirect URI above, mint its `client_id` and a secret (the `dann-realm-provisioning` skill). That DANN needs Basic |

## Break-glass

Local sign-in always stays beside the SSO button. When no admin can sign in at all, break glass (`DANN_CONSOLE_BREAK_GLASS_KEY`,
the `dann-realm-provisioning` skill) creates an admin holding every instance permission for 24 hours.
