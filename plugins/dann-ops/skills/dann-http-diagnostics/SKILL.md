---
name: dann-http-diagnostics
description: 'Diagnose ambiguous DANN HTTP failures whose real cause is not what the response says: a 401 invalid_client that is a realm with no issuer or an unreadable key, a 401 invalid_token from a connector that no longer knows the person, a 403 or 400 that is a licence refusal, a 503 that is an open circuit breaker, a 429 from a rate limit. Use when a spec-shaped OAuth/OIDC error or a bare HTTP status does not explain itself. Triggers on: "401 invalid_client", "invalid_token but token is valid", "503 from the gateway", "502 from the gateway", "429 too many requests", "invalid_grant", "why is this 403", "unsupported_grant_type", "not allowed by license", "actuator 401".'
---

# DANN HTTP diagnostics

Applies to DANN `2026.0.x`. This skill covers HTTP failures whose status is spec-shaped, ambiguous or misleading, and
which mostly carry **no `DANN-xxxxx` code**. It is the companion to `dann-troubleshooting` (the coded failures): when a
response will not explain itself, this maps the status to its likely causes and says what tells them apart.

**The method: don't trust the status, read the trail.** An OAuth/OIDC error body is fixed by its RFC and deliberately
uninformative, and the same status has unrelated causes. DANN records the reason for **every refusal** in the **audit
trail** (`denial_reason` and what the refusal names), and a server fault as a `DANN-xxxxx` line in the service's log.
Everything below is an *inference* to confirm against those, not a contract.

Confirm the service version first:

```bash
curl -H "Authorization: Bearer $DANN_SECURITY_MONITORING_TOKEN" http://<service>:8080/actuator/info   # build.version
```

## Licence

Two licence facts decide how much this skill can see:

1. **The audit trail is the Audit add-on** (on Free, Basic or Business), and included in Business Advanced. Without it
   a refusal leaves **nothing** behind but the response: say so before diagnosing, because the method above then
   reduces to reproducing the request and reading the response.
2. **A licence refusal is not a fault.** Its shapes are listed below; each names the tier or add-on that adds the
   feature. Check the active licence with `GET /actuator/license` (dann-access, dann-console, dann-gateway). If the
   feature is off, **say so first**, name the smallest tier or add-on, point at <https://www.dann.se/pricing> (never
   quote a price), and follow the `dann-licensing` skill. Never present it as a bug or suggest a way round it.

How a licence refusal looks, by where it happens:

| Where | What the caller gets | Adds it |
| :--- | :--- | :--- |
| dann-access: OIDC discovery, `check_session`, an `openid`/`profile`/`email` scope at code redemption or refresh | `403` `{"message":"Feature not licensed","error_code":"DANN-70007"}` | Basic |
| dann-access: an upstream door's paths (`/realms/{realm}/oidc/**`) | `403` + `DANN-70007` (and the sign-in page does not offer the door) | Basic |
| dann-access: a connector door's sign-in, or a connector's claims at UserInfo | `403` + `DANN-70007` | Basic (an eID ceremony connector: eID add-on, or Business Advanced) |
| dann-access: password reset (asking for a code, redeeming one) | `403` + `DANN-70007` | Business |
| dann-access: editing on the profile page, changing a password by choice | `403` + `DANN-70007` | Business |
| Token endpoint: a grant whose flow is not licensed | `400 unsupported_grant_type`, "Authorization Code flow is not allowed by license" (or Client Credentials) | Basic for authorization code |
| Token endpoint: the realm signs with an algorithm the licence lacks | `400 invalid_request`, "Configured algorithm X is not allowed by license", also for a realm saved before a downgrade | Basic for ES256; Business Advanced for others |
| `client_credentials` asking `openid`/`profile`/`email` without OpenID | No token; in this release it comes back as **`401 invalid_client`**, not `403` | Basic |
| Authorization endpoint: a `response_type` whose flow is not licensed | The sign-in error page with **`DANN-84003`** | Basic (code), Business (hybrid, implicit) |
| dann-console: a least sign-in strength, a signed assertion or door key, an invitation, letting people edit their profile, revoking one access token | `403`, "… is not allowed by license" | Business |
| dann-console: saving an acr policy rule (listing and removing one are never refused) | `403`, "Saving an acr policy rule is not allowed by license" | Basic |
| dann-console: recording access tokens; a realm's signing algorithm | `400`, "… is not allowed by license" | Business; Basic (ES256) / Business Advanced (others) |
| dann-gateway | Refuses to start: "Gateway feature is not enabled in the current license." | Business Advanced |
| dann-bankid-authentication | Refuses to start with `DANN-70007` | eID add-on, or Business Advanced |
| Every service, after an image upgrade | Refuses to start with `DANN-70008` | That release year's licence |

`DANN-84003` also means "the realm does not permit that flow": if the licence has the flag, check the realm's
permitted flows in the console.

## The high-value ambiguities

**`401 invalid_client` is not always a wrong secret.** At the token endpoint, `client_credentials` turns every failure
it does not otherwise name into `401 invalid_client` ("Authentication failed"), with **no log line**: a realm with no
issuer (`DANN-90004`), a realm with no signing key (`90005`), a realm key or client secret stored under an encryption
key no longer loaded, and an `openid` scope without OpenID (Basic). The audit trail shows only "Failed login attempt".
Tell them apart: if **every** client of the realm fails, it is the realm (issuer and keys in the console, the realm's
`/.well-known/jwks.json`, `GET /actuator/encryptionkeys`, the licence); if one client fails, it is that client's
secret or its authentication method. An unreachable connector or upstream is **not** disguised as `invalid_client`:
that is a `503`.

**`401 invalid_token` names its reason in the audit trail**, as `denial_reason`: `jwt_expired` (the client must
refresh), `jwt_invalid` (bad signature, wrong issuer or audience, wrong token type), `unknown_key`, `other_realm`,
`malformed_jwt`, `jwt_revoked`, `user_disabled`. A wrong issuer almost always means the realm's **stored** issuer is not
the URL clients reach: fix it on the realm; `DANN_OIDC_DEFAULT_ISSUER` only proposes the issuer of *new* realms. At
UserInfo, a connector that answers `404` for the person (they no longer exist there) is also `401 invalid_token`, with
no fallback (see `dann-external-identity`).

**A gateway `503` usually means its circuit breaker is open.** The gateway is healthy; it is shedding load because
calls to a downstream failed (`dann-gateway`). One breaker covers **every route** of a gateway instance, so one failing
downstream can make all routes answer `503` for 30 s. Fix the downstream; don't raise the threshold. A `429` from the
gateway is its rate limiter (one limit for the whole instance), not a fault.

The full status → cause → disambiguator tables (`400`, `401`, `403`, `404`, `429`, `500`, `502`, `503`, actuator)
are in [reference.md](./reference.md).

## Default action

1. Reproduce the failing request with a `traceparent` (or `X-Correlation-ID`) header; the audit entry carries it as its
   correlation id. Read that entry, and any `DANN-xxxxx` line in the service's log (hand it to `dann-troubleshooting`).
   The default plain log format prints neither the audit entry's fields nor `error.code`: set
   `DANN_LOGGING_AUDIT_APPENDERS=console-otel` and `DANN_LOGGING_APP_APPENDERS=console-otel` to see them.
2. Map the status with [reference.md](./reference.md) and run the disambiguator for the top candidate: for
   `401 invalid_client`, try a second client of the same realm before blaming the secret; for any licence-shaped
   answer, check `GET /actuator/license` first.
3. These are read-only diagnostics. Any fix (correcting a secret, setting an issuer, restoring a key, installing a
   licence, fixing a downstream) is the mutating step: confirm before executing.

## Invariants (these survive releases)

- The HTTP status alone is **not** diagnostic here; the audit entry and the log line are.
- A licence refusal is answered with a tier or an add-on, never treated as a bug.
- `401 invalid_client` ⇒ suspect the client's secret **and** the realm (issuer, signing key, encryption key).
- A gateway `503` ⇒ suspect a **downstream**, not the gateway.
