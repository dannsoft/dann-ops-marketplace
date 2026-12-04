# DANN licensing: reference (`2027.0.x`)

The tiers and add-ons, every field of `/actuator/license`, the flag-to-tier table, and symptoms with what adds the
missing feature. See `SKILL.md` for the traps and the procedure.

## Tiers and add-ons

A customer buys a tier, and any add-ons beside it. Each tier includes everything in the tiers below it.

| Tier | What it is for | Adds |
| :--- | :--- | :--- |
| **Free** (no licence) | Your systems authenticate to each other | `client_credentials` grant, RS256 signing |
| **Basic** | Your people sign in, through your own directory or identity provider | Authorization code with PKCE (and refresh tokens), OpenID Connect (id_token, discovery, UserInfo, ES256 signing, back-channel logout), Identity Connector (LDAP or your own REST connector), sign-in through an upstream OpenID Provider (Entra ID, Google Workspace, Freja, BankID Norge, MitID, …) |
| **Business** | Control sign-in, strengthen it, and cut it off | Token revocation (record access tokens, revoke one), password reset by code, self-service (profile page, invitations, password change, first password), a least sign-in strength per system, signed assertions for upstream identity sources (federated credential, `private_key_jwt`), hybrid and implicit flows, passkeys (and requiring every person to hold a credential), an authenticator app as a second step, account switching, custom attributes on a person |
| **Business Advanced** | Infrastructure and compliance | DANN Gateway, field-level encryption of personal data, DANN Rules (rules per system, answered at every request, through `dann-rules`), the Envoy check, a connector attached to an upstream identity source, signing algorithms beyond RS256 and ES256 (EdDSA, PS256, ES384, …), and both add-ons included |
| **Enterprise** | Quoted | Ask DANN |

| Add-on | Adds | May be bought with |
| :--- | :--- | :--- |
| **Audit** | The audit trail: every security event and every refusal, written | Free, Basic, Business (included in Business Advanced) |
| **eID** | The connector ceremony for an eID that is not OpenID Connect (e.g. Swedish BankID through `dann-bankid-authentication`), and the claims it answers | Basic, Business (included in Business Advanced); needs OpenID, so not Free |

Not licence-gated on any tier: passwords in DANN's own store, the console, the worker, `dann-events`, JWKS and AS
metadata, introspection, blocking or removing a person, revoking or narrowing a grant. An eID that speaks OpenID
Connect (Freja, BankID Norge, MitID) is an upstream identity source, so it needs Basic, not the eID add-on. The
password grant is refused on every tier.

## Reading `/actuator/license`

Served by `dann-access`, `dann-console`, `dann-gateway`, `dann-rules`, `dann-ldap-authentication` and
`dann-bankid-authentication` (not by `dann-events`, `dann-worker` or `dann-webhook-email-relay`); needs the monitoring
token. It reports the **effective** entitlements, what enforcement reads. Read in order:

- **`source`**: `FILE`, `ENV` or `DEFAULT`. `DEFAULT` means neither source gave a key; `FILE`/`ENV` means one was
  given.
- **`licenseStatus`**: `VALID`, `TAMPERED` (the licence is not valid, `DANN-70009`) or `REVOKED`.
- **`effective`**: `true` only when `licenseStatus` is `VALID`. When `false`, the flags are the Free default, not what
  the licence claims.
- ⚠️ **A blob that cannot be read at all** (truncated, mis-pasted) reports `source: FILE` (or `ENV`),
  `licenseStatus: VALID`, `effective: true`, and Free flags only. The console's `GET /actuator/health/installation` shows its `license` contributor `DOWN`. Ask for the
  licence again.
- **`releaseYear`**: the newest release year the licence covers. Compare it with the image tag's year.
- **`licenseId`**, **`orderNumber`**, **`customerNumber`**, **`purchaseDate`**: which purchase this is; quote them
  when contacting DANN. `expirationDate` is empty on a paid licence.
- **`availableAlgorithms`**: the JWT signing algorithms realms may use. RS256 always; ES256 whenever `openId` is
  true; anything else only if listed (Business Advanced).
- **The feature flags.** Flags are cumulative; read from the top, the first row that matches is the tier:

| Tier | Flags that are `true` |
| :--- | :--- |
| Business Advanced | `gateway`, `fieldLevelEncryption`, `authorize`, `envoyCheck`, `attachedConnector` |
| Business | `tokenRevocation`, `passwordReset`, `selfService`, `signInStrength`, `signedAssertion`, `hybridFlow`, `implicitFlow`, `passkeys`, `authenticatorApp`, `accountSwitching`, `customAttributes` |
| Basic | `authorizationCodeFlow`, `openId`, `basicAuthIdP`, `openIdProxy` |
| Free | `clientCredentialsFlow` only |

Then the add-ons below Business Advanced: `writeAudit: true` is the Audit add-on, `eidProvider: true` the eID add-on.
A licence whose flags fit no row was minted to order; read it flag by flag rather than naming a tier.

## Symptom → cause

| Symptom | Cause | What adds it |
| :--- | :--- | :--- |
| No service starts after an upgrade, log shows `DANN-70008` | The image's release year is newer than the licence's | That year's licence; install it, then the image |
| `/.well-known/openid-configuration` or `/userinfo` returns 404 | `openId` off | Basic |
| Request with an `openid` scope refused with `invalid_scope` | `openId` off | Basic |
| `response_type=code` refused as `unsupported_response_type`; `authorization_code` or `refresh_token` grant `400 unsupported_grant_type` | `authorizationCodeFlow` off (an id_token also needs `openId`) | Basic |
| A connector identity source (LDAP, your own REST connector) does not sign anyone in; `dann-ldap-authentication` will not start | `basicAuthIdP` off | Basic |
| An upstream sign-in identity source is not offered, or answers as unknown | `openIdProxy` off | Basic |
| `code id_token` / bare `id_token` response types refused as `unsupported_response_type` | `hybridFlow` / `implicitFlow` off | Business |
| Saving a least sign-in strength, a signed assertion or identity source signing key, sending an invitation, widening what people may edit, revoking one access token, turning account switching on, requiring a credential or an authenticator app, or registering a custom attribute refused with 403 | The Business flag for that act is off | Business |
| A person cannot add a passkey or an authenticator app | `passkeys` / `authenticatorApp` off | Business |
| Saving a realm that asks to record access tokens refused with 400 | `tokenRevocation` off | Business |
| Asking for or redeeming a password-reset code refused with 403 and `DANN-70007` | `passwordReset` off (it also needs `authorizationCodeFlow`) | Business |
| BankID connector will not start, or an eID ceremony identity source shows unavailable | `eidProvider` off | eID add-on (Basic or Business), or Business Advanced |
| No audit entries are written | `writeAudit` off | Audit add-on, or Business Advanced |
| Saving a realm with an algorithm refused with 400; or a realm stopped issuing tokens (`400 invalid_request`) after a licence change | Not in `availableAlgorithms` (ES256 comes with `openId`) | Basic for ES256; Business Advanced for others |
| `dann-gateway` will not start | `gateway` off | Business Advanced |
| Writing a ruleset, rule or value refused with 403; no asker can be granted a ruleset | `authorize` off | Business Advanced |
| `dann-rules` does not listen on its Envoy check port | `envoyCheck` off when it started | Business Advanced |
| Attaching a connector to an upstream identity source refused with 403 | `attachedConnector` off (it also needs `openIdProxy` and `basicAuthIdP`) | Business Advanced |
| No service gives the licence's paid flags, log shows `DANN-70010` | This build does not accept the licence | Upgrade to a newer release, or ask for a licence for this build |
| Field-level encryption does not encrypt: `STRICT` refuses to start (`DANN-90002`), `LENIENT` warns and writes plain text | `fieldLevelEncryption` off | Business Advanced. ⚠️ Never run the worker's field-encryption migration without it: the target becomes plain text and it **decrypts** |
| A `403` from the console or the admin API, the operator log naming `DANN-70007` and the flag | A gated act was attempted without its flag | Match the act to the rows above |

The `dann-troubleshooting` skill covers the full `DANN-700xx` family.
