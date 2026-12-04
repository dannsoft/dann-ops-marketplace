# DANN HTTP diagnostics: reference (`2027.0.x`)

Ambiguous HTTP failures and their real causes. Most of these responses carry **no error code**, so the mapping is
*inferred*: corroborate it with the audit entry (`event.reason`), the service's log (`dann-troubleshooting`) and the
checks below. A row caused by the licence names the tier or add-on that adds the feature; check it with
`GET /actuator/license` and follow `dann-licensing`. The audit trail itself is the Audit add-on (or Business Advanced).

Every error description at the token endpoint is the error's own fixed phrase ("The grant is not valid", …): it never
says which check refused. The audit entry's `event.reason` does.

## Licence refusals

A client or a person meets a missing feature as if it did not exist; only the console and admin API say `403`. Behind each the operator log has a `DANN-70007` line naming the flag, and the audit entry `event.reason` `not-licensed`. `DANN-84003` and `unsupported_grant_type` also mean the realm does not permit the flow (`flow-not-permitted-by-realm`).

| Where | What the caller gets | Adds it |
| :--- | :--- | :--- |
| dann-access: OIDC discovery, UserInfo | `404`, `DANN-72006` "The service does not serve this path." | Basic |
| dann-access: an upstream identity source's paths (`/realms/{realm}/oidc/**`) | `404`, and the sign-in page does not offer the identity source | Basic |
| dann-access: an `openid`/`profile`/`email` scope at code redemption or refresh | `400 invalid_scope` | Basic |
| dann-access: a connector identity source's sign-in, or a connector's claims at UserInfo | The sign-in is refused; UserInfo answers `404` | Basic (an eID ceremony connector: eID add-on, or Business Advanced) |
| dann-access: password reset, editing on the profile page, a first password or a change by choice | `404`, as if the page had no such form | Business |
| Token endpoint: a grant whose flow is not licensed | `400 unsupported_grant_type` | Basic for authorization code |
| Token endpoint: the realm signs with an algorithm the licence lacks, also a realm saved before a downgrade | **`401 invalid_client`** | Basic for ES256; Business Advanced for others |
| Authorization endpoint: a `response_type` whose flow is not licensed | The sign-in error page with **`DANN-84003`** | Basic (code), Business (hybrid, implicit) |
| dann-console: a least sign-in strength, a signed assertion or identity source signing key, an invitation, letting people edit their profile, revoking one access token, custom attributes, requiring a passkey, an authenticator app, account switching | `403`, "… is not allowed by license" | Business |
| dann-console: writing rules or granting a ruleset, attaching a connector to an upstream identity source | `403`, "… is not allowed by license" | Business Advanced |
| dann-console: saving an acr policy rule (listing and removing one are never refused) | `403`, "Saving an acr policy rule is not allowed by license" | Basic |
| dann-console: recording access tokens; a realm's signing algorithm | `400`, "… is not allowed by license" | Business; Basic (ES256) / Business Advanced (others) |
| dann-gateway | Refuses to start with `DANN-70007`: the licence does not carry `GATEWAY` | Business Advanced |
| dann-ldap-authentication | Refuses to start with `DANN-70007`: the licence does not carry `BASIC_AUTH_IDP` | Basic |
| dann-bankid-authentication | Refuses to start with `DANN-70007` | eID add-on, or Business Advanced |
| Every service, after an image upgrade | Refuses to start with `DANN-70008` | That release year's licence |

## `400`

| Answer | Cause | Disambiguator |
| :--- | :--- | :--- |
| `unsupported_grant_type` | The licence lacks that flow, or the realm's permitted flows exclude it | `event.reason` `not-licensed` (and `authorizationCodeFlow` on `/actuator/license`; **Basic** adds it) or `flow-not-permitted-by-realm` (the realm's settings in the console) |
| `unsupported_grant_type` for `password` | The password grant is refused on every tier | Use authorization code with PKCE (Basic) or `client_credentials` |
| `invalid_grant` | The authorization code or refresh token is unknown, expired, already used, not this client's, or its `redirect_uri` or PKCE verifier does not match; the person is blocked or gone; the grant is gone; a system demands a strength the realm has no rule for (`DANN-72063`) | `event.reason` names it. A reused code (`DANN-72066`) ends its chain and revokes the access tokens it minted; a refresh token from another client is `DANN-72067` |
| `invalid_scope` | A scope the client's system or ceiling does not admit; `openid`/`profile`/`email` asked with `client_credentials`, which a workload never gets; or `openid` at code redemption or refresh while the licence lacks OpenID | `event.reason`; for the licence, `openId: false` (**Basic** adds it) |
| `invalid_target` | A `resource` the client may not reach | The client's grant and the system's `resource_indicator` in the console |
| Authorization endpoint, redirected `request_uri_not_supported` | The application sent `request_uri`: a Request Object by reference is not accepted | Send the Request Object by value in `request`, signed with the key pair DANN generated for the client, or encrypted to the realm's key |
| Authorization endpoint, redirected `invalid_request_object` | The Request Object in `request` does not verify or is not valid | `event.reason` `invalid-request-object`; check it is signed with the client's key pair DANN generated and carries `iss` and `aud` |
| dann-console `400`, "… is not allowed by license" | Recording access tokens (**Business**), or a realm signing algorithm (**Basic** for ES256, **Business Advanced** for others) | `tokenRevocation` / `availableAlgorithms` |

## `401`: `invalid_client` (token endpoint)

The body says only "Client authentication failed". The audit entry's `event.reason` names the cause:

| `event.reason` | Cause | Disambiguator |
| :--- | :--- | :--- |
| `client-secret-wrong` | A wrong `client_secret`; or a secret stored under an encryption key no longer loaded | Most common. One client fails, others of the same realm work. If clients given secrets before a key removal fail and newer ones work, restore the key as decrypt-only, or issue new secrets |
| `client-unknown`, `client-disabled` | No such client in the realm, or the client or its system is not enabled | The client in the console |
| `client-authentication-missing`, `client-method-not-held` | No credential presented, or one of a kind the client does not hold | The client's credentials in the console |
| `client-assertion-invalid`, `client-assertion-replayed` | A `private_key_jwt` assertion that does not verify, whose audience is not the realm's issuer alone, or that was used before | The assertion's one audience must be the realm's issuer |
| `credential-revoked` | A revoked credential was presented | Issue the client a new secret or key pair |
| `not-licensed` | The realm signs with an algorithm the licence lacks, also a realm saved before a downgrade; a `DANN-70007` line names it | Every client of the realm fails. `availableAlgorithms`: **Basic** brings ES256, **Business Advanced** the others; or set the realm back to RS256 |

A realm with no issuer, no signing key or a realm key that does not open is **not** `invalid_client`: it is a `500`
(below). An unreachable connector or upstream is a `503`.

## `401`: `invalid_token` (UserInfo, introspection, a system's API through the gateway)

The audit entry's `event.reason` names the cause; the response's `error_description` is the same for every one.
dann-gateway answers with `DANN-67006` in the body.

| `event.reason` | Cause | Action |
| :--- | :--- | :--- |
| `token-expired` | The token's `exp` passed | The client refreshes; not a fault. Check clock skew if fresh tokens fail |
| `invalid-token` | Bad signature, wrong issuer or audience, or not an access token (`typ`) | A wrong issuer means the realm's **stored** issuer differs from what the client trusts: fix it on the realm (`DANN_OIDC_DEFAULT_ISSUER` only proposes new realms' issuers). A wrong audience means the token was asked for another system |
| `unknown-signing-key` | The token names a key the addressed realm does not hold | The token is another realm's, older than its key's removal, or not DANN's; check the realm's JWKS and the address the client calls |
| `no-token`, `malformed-header`, `malformed-token` | No token, not `Bearer`, or not a JWT | Fix the client |
| `token-revoked` | DANN holds the token revoked | Expected after a revocation |
| `user-not-enabled` | The person is blocked or no longer exists; at UserInfo also a connector that answered `404` for the person | Expected. No fallback by design; see `dann-external-identity` |

## `401` on `/actuator/**`

Every actuator endpoint except the health probes needs the monitoring token. A `401` reading `/actuator/prometheus`,
`/actuator/license` or `/actuator/encryptionkeys` means a missing or wrong `DANN_SECURITY_MONITORING_TOKEN`, not a
service fault (`dann-observability`); dann-access and dann-gateway answer it with `DANN-72007`. `/actuator/license` is
served by dann-access, dann-console, dann-gateway and the two connectors.

## `403`

| Answer | Cause | Disambiguator |
| :--- | :--- | :--- |
| dann-console `403`, "… is not allowed by license" | Least sign-in strength, signed assertion or identity source signing key, invitation, letting people edit their profile, revoking one access token, custom attributes, requiring a passkey or an authenticator app, account switching (**Business**); writing rules, granting a ruleset, attaching a connector to an upstream identity source (**Business Advanced**) | The audit entry carries `event.reason` `not-licensed` and the `license_feature` |
| dann-console `403`, "Saving an acr policy rule is not allowed by license" | Saving an acr policy rule (**Basic**); listing and removing one are never refused | `openId` |
| `{"message":"Forbidden"}` or `insufficient_scope` | Not a licence matter: the caller lacks the permission or scope | The audit entry's `event.reason` (`operation-not-held`, `insufficient-scope`, …) |
| The sign-in error page with `DANN-84003` | The flow is not licensed (authorization code: **Basic**; hybrid, implicit: **Business**), or the realm does not permit it | `/actuator/license`, then the realm's permitted flows |
| The sign-in error page with `DANN-84010` | An application ended a presence without the `logout` permission | Grant it, or the refusal is correct |

dann-access never answers a client or a person `403` for want of a licence: see [Licence refusals](#licence-refusals).

## `404`

| Where | Cause |
| :--- | :--- |
| dann-access, `DANN-72006` "The service does not serve this path." | An address the service does not serve, a realm id that names no realm, or a feature the licence lacks (OIDC discovery or UserInfo without OpenID, an upstream identity source's paths, the password page's reset or profile edits): the operator log has a `DANN-70007` line when it is the licence |
| dann-gateway, `DANN-72006` "The gateway does not serve this path." | The realm in the path has no gateway configuration, the route does not exist, the path does not match `DANN_GATEWAY_MODE`, or the licence lacks `GATEWAY` |
| The sign-in error page with `DANN-84005` / `84012` | Unknown realm, or an identity source address naming no identity source |

## `429`: Too Many Requests

| Where | Cause | What to change |
| :--- | :--- | :--- |
| dann-gateway, `DANN-67008` (`RATE_LIMITED`) in the body | The gateway's rate limiter: **one** limit for every route of the instance, default 500 calls a second | `DANN_GATEWAY_RESILIENCE_RATE_LIMITER_LIMIT_FOR_PERIOD`, deliberately; or add instances |
| dann-oidc-proxy, `DANN-69036` | The proxy's rate limiter | `DANN_OIDC_PROXY_RESILIENCE_RATE_LIMITER_LIMIT_FOR_PERIOD` |
| Anywhere else | Something in front of DANN: a firewall, WAF or load balancer | Its own configuration |

## `500`

A genuine internal error. The caller learns nothing; the service's log has the line and its code:
`DANN-90004` (the realm has no issuer), `DANN-90005` (the realm holds no signing key), `DANN-90003` (a realm key under
an encryption key not loaded), `DANN-66001` (dann-access, a defect to report), `DANN-67005` (dann-gateway),
`DANN-66002` / `67001` / `62009` (no database connection), `DANN-62012` / `62013` (an instance token with no
`DANN_INSTANCE_ISSUER` or no instance signing key). A licence refusal is **never** a `500`.

## `502`: Bad Gateway

| Cause | Disambiguator |
| :--- | :--- |
| dann-gateway: the downstream could not be reached, timed out, or closed before its answer | `DANN-67007` (`BAD_GATEWAY`) in the body; the gateway's log has the cause. Slow downstreams: `DANN_GATEWAY_DOWNSTREAM_*_TIMEOUT` |
| dann-gateway: the downstream answered an error status, and the realm's gateway configuration masks downstream errors | Masking is the default unless the realm propagates errors; the downstream's own log has the cause |
| dann-access, token endpoint or UserInfo: a connector or upstream provider answered something DANN cannot use, such as an HTML page | `event.reason` `upstream-answer-unusable`; check the connector or provider |
| dann-oidc-proxy, `DANN-69033` | The application behind the proxy did not answer |

## `503`: Service Unavailable

Transient and retryable by design.

| Cause | Where | Disambiguator |
| :--- | :--- | :--- |
| **Circuit breaker open** | dann-gateway, `DANN-67003` in the body and, once, in the log; `DANN-67004` when it closes | One breaker for every route of the instance: it opens after 5 calls in a row got no answer (timed out, were refused, or closed before their answer), and stays open 30 s (`DANN_GATEWAY_RESILIENCE_CIRCUIT_BREAKER_*`). A downstream's own error statuses do not count. Fix the failing downstream, not the threshold |
| **dann-access is busy** | dann-access, `Retry-After`, connection closed; a browser gets the sign-in page saying so | Its request gate is full: counted by `dann.request-gate.refused`. Add replicas, or size `DANN_REQUEST_GATE_*` |
| A connector identity source or upstream unreachable | dann-access, `{"message":"Identity backend temporarily unavailable"}`, `Retry-After: 30` at UserInfo; `503` with `Retry-After` at the token endpoint; `temporarily_unavailable` to the application during a sign-in | `event.reason` `connector-unavailable` or `upstream-breaker-open` (`DANN-84016` logged once). Your connector's `/v1/authenticate` or `/v1/userinfo`, or the upstream provider |
| The audit trail stopped | dann-access, `DANN-72026`; dann-oidc-proxy, `DANN-69026` | Restart the service; the log line before it says why |
| Every place to hash a chosen password is taken | dann-access, `Retry-After`, connection closed; counted by `dann.password.hashing.refused` | Load on password sign-ins; see the sizing guidance |
| The directory unreachable | dann-ldap-authentication, `DANN-64007`, `Retry-After` | The directory server and the bind account |
| BankID unreachable | dann-bankid-authentication, `DANN-64001`, `Retry-After` | `DANN_BANKID_API_URL`, the certificates, BankID's status |
| A console admin's sign-in could not be decided | dann-console, `DANN-62004` | The console's database |
| The application or Redis behind dann-oidc-proxy | `DANN-69034` (its breaker open), `DANN-69043` (Redis) | The application at `DANN_OIDC_PROXY_UPSTREAM`; Redis |
