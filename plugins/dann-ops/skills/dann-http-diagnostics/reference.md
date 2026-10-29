# DANN HTTP diagnostics: reference (`2026.0.x`)

Ambiguous HTTP failures and their real causes. Most of these responses carry **no error code**, so the mapping is
*inferred*: corroborate it with the audit entry (`denial_reason`), the service's log (`dann-troubleshooting`) and the
checks below. A row caused by the licence names the tier or add-on that adds the feature; check it with
`GET /actuator/license` and follow `dann-licensing`. The audit trail itself is the Audit add-on (or Business Advanced).

## `400`

| Answer | Cause | Disambiguator |
| :--- | :--- | :--- |
| `unsupported_grant_type`, "… flow is not allowed by license" | The licence lacks that flow | `authorizationCodeFlow` on `/actuator/license`; **Basic** adds it |
| `unsupported_grant_type`, "This realm does not permit the … flow" | The realm's permitted flows exclude it | The realm's settings in the console |
| `unsupported_grant_type` for `password` | The password grant is refused on every tier | Use authorization code with PKCE (Basic) or `client_credentials` |
| `invalid_request`, "Configured algorithm X is not allowed by license" | The realm signs with an algorithm the licence lacks, typically after moving to a lower tier | `availableAlgorithms`; **Basic** brings ES256, **Business Advanced** the others. Or set the realm back to RS256 |
| `invalid_grant` | Authorization code or refresh token invalid, expired, already used, or not this client's | Codes are single-use and short-lived; a reused refresh token also revokes what its chain minted |
| `invalid_scope` | A scope the client's system or ceiling does not admit | The grant and the system's capabilities in the console |
| dann-console `400`, "… is not allowed by license" | Recording access tokens (**Business**), or a realm signing algorithm (**Basic** for ES256, **Business Advanced** for others) | `tokenRevocation` / `availableAlgorithms` |

## `401`: `invalid_client` (token endpoint)

The body says only "client authentication failed". Candidates, in order:

| Cause | Disambiguator |
| :--- | :--- |
| Wrong `client_secret`, unknown client, or a client using an authentication method it does not hold | Most common. One client fails, others of the same realm work |
| **The realm has no issuer** (`DANN-90004`) | Every client of the realm fails. The realm's issuer in the console |
| **The realm holds no usable signing key** (`DANN-90005`, or a key stored under an encryption key no longer loaded) | Every client of the realm fails. The realm's `/realms/{realm}/.well-known/jwks.json` and keys in the console; `GET /actuator/encryptionkeys` still lists the key that was in use when the realm key was made |
| **The client secret was stored under an encryption key no longer loaded** | Clients made or given secrets before a key removal fail, newer ones work. Restore the key as decrypt-only, or issue new secrets |
| `client_credentials` asking `openid`/`profile`/`email` while the licence lacks OpenID | The same request without those scopes succeeds; `openId: false`. **Basic** adds it |

None of these server-side causes is logged in this release; the audit trail shows only "Failed login attempt" with
the realm and `client_id`. DANN does **not** disguise an unreachable connector or upstream as `invalid_client`: that is
`503`.

## `401`: `invalid_token` (UserInfo, introspection, a system's API through the gateway)

The audit entry's `denial_reason` names the cause; the `error_description` says "expired", "invalid" or "not valid for
this realm".

| `denial_reason` | Cause | Action |
| :--- | :--- | :--- |
| `jwt_expired` | The token's `exp` passed | The client refreshes; not a fault. Check clock skew if fresh tokens fail |
| `jwt_invalid` | Bad signature, wrong issuer or audience, or not an access token (`typ`) | A wrong issuer means the realm's **stored** issuer differs from what the client trusts: fix it on the realm (`DANN_OIDC_DEFAULT_ISSUER` only proposes new realms' issuers). A wrong audience means the token was asked for another system |
| `unknown_key` | The `kid` is not a key DANN holds | The token is older than the key's removal, or not DANN's; check the realm's JWKS |
| `other_realm` | The token belongs to another realm | The client is calling the wrong realm's address |
| `malformed_jwt` / `malformed_header` | Not a JWT, or not `Bearer` | Fix the client |
| `jwt_revoked` | DANN holds the token revoked | Expected after a revocation |
| `user_disabled` | The person is blocked or no longer exists | Expected |
| (UserInfo) | A connector answered `404` for the person: they no longer exist there | No fallback by design; see `dann-external-identity` |

## `401` on `/actuator/**`

Every actuator endpoint except the health probes needs the monitoring token. A `401` reading `/actuator/prometheus`,
`/actuator/license` or `/actuator/encryptionkeys` means a missing or wrong `DANN_SECURITY_MONITORING_TOKEN`, not a
service fault (`dann-observability`). `/actuator/license` is served by dann-access, dann-console and dann-gateway only.

## `403`

| Answer | Cause | Disambiguator |
| :--- | :--- | :--- |
| `{"message":"Feature not licensed","error_code":"DANN-70007"}` from dann-access | A licensed act without its flag: OIDC discovery or an `openid` scope at code redemption or refresh (**Basic**), an upstream door's paths (**Basic**), a connector sign-in or a connector's claims at UserInfo (**Basic**; an eID ceremony connector needs the **eID add-on** or Business Advanced), password reset (**Business**), profile-page edits or a password change by choice (**Business**) | `/actuator/license`; the audit entry says "Feature not licensed" |
| dann-console `403`, "… is not allowed by license" | Least sign-in strength, signed assertion or door key, invitation, letting people edit their profile, revoking one access token (**Business**) | The audit entry carries `denial_reason: not_licensed` and `license_feature` |
| dann-console `403`, "Saving an acr policy rule is not allowed by license" | Saving an acr policy rule (**Basic**); listing and removing one are never refused | `openId` |
| `{"message":"Forbidden"}` or `insufficient_scope` | Not a licence matter: the caller lacks the permission or scope | The audit entry's reason |
| The sign-in error page with `DANN-84003` | The flow is not licensed (authorization code: **Basic**; hybrid, implicit: **Business**), or the realm does not permit it | `/actuator/license`, then the realm's permitted flows |
| The sign-in error page with `DANN-84010` | An application ended a presence without the `logout` permission | Grant it, or the refusal is correct |

## `404`

| Where | Cause |
| :--- | :--- |
| dann-gateway | The realm in the path has no gateway configuration, or the route does not exist |
| dann-access, an upstream door | The door does not exist |
| The sign-in error page with `DANN-84005` / `84012` | Unknown realm, or a door address naming no door |

## `429`: Too Many Requests

| Where | Cause | What to change |
| :--- | :--- | :--- |
| dann-gateway, body "Too Many Requests" | The gateway's rate limiter: **one** limit for every route of the instance, default 500 requests per second (log "Rate limit exceeded for downstream") | `DANN_GATEWAY_RESILIENCE_RATELIMITER_LIMITFORPERIOD`, deliberately; or add instances |
| dann-access token endpoint, `{"message":"Too many requests"}` | The limit on token requests, when `DANN_AUTHENTICATION_RATELIMIT_ENABLED=true` (off by default) | Back off, or raise the capacity deliberately |

## `500`

A genuine internal error. The caller learns nothing; the service's log has the line and, where one applies, the code:
`DANN-66001` (dann-access, any unanswered exception: read its stack trace, which may name `DANN-90004`/`90005`),
`DANN-66002` / `67001` / `62009` (no database connection). A licence refusal is **never** a `500`.

## `502`: Bad Gateway (dann-gateway)

| Cause | Disambiguator |
| :--- | :--- |
| The downstream could not be reached, timed out, or the call failed | Log "Downstream call failed" with `error.type` |
| The downstream answered an error status, and the realm's gateway configuration masks downstream errors | Masking is the default unless the realm propagates errors; the downstream's own log has the cause |

## `503`: Service Unavailable

Transient and retryable by design.

| Cause | Where | Disambiguator |
| :--- | :--- | :--- |
| **Circuit breaker open** | dann-gateway, body "Service Unavailable", log "Circuit open for downstream" | One breaker for every route of the instance: it opens when half of the last 10 calls (at least 5) failed to connect or timed out, and stays open 30 s. A downstream's own error statuses do not count. Fix the failing downstream, not the threshold |
| A connector door or upstream unreachable | dann-access, `{"message":"Identity backend temporarily unavailable"}`, `Retry-After: 30` | Your connector's `/v1/authenticate` or `/v1/userinfo`, or the upstream provider |
| The directory unreachable | dann-ldap-authentication, `DANN-64007`, `Retry-After` | The directory server and the bind account |
| BankID unreachable | dann-bankid-authentication, `DANN-64001`, `Retry-After` | `DANN_BANKID_API_URL`, the certificates, BankID's status |
| Every place to hash a chosen password is taken | dann-access, `Retry-After`, connection closed; counted by `dann.password.hashing.refused` | Load on password sign-ins; see the sizing guidance |
| A console admin's sign-in could not be decided | dann-console, `DANN-62004` | The console's database |
