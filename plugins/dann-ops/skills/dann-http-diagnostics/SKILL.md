---
name: dann-http-diagnostics
description: 'Diagnose a DANN HTTP failure with no DANN-xxxxx code, where the status or OAuth error hides the cause: a 401 that is not a wrong secret, a 404 or 400 that is a licence refusal, a 503 from an open breaker. Triggers: "401 invalid_client", "invalid_token but token is valid", "503 from the gateway", "429 too many requests", "why is this 404".'
---

# DANN HTTP diagnostics

Applies to DANN `2027.0.x`. For HTTP failures whose status is spec-shaped, ambiguous or misleading and carries **no
`DANN-xxxxx` code**. A failure with a code belongs to `dann-troubleshooting`.

**Don't trust the status; read the trail.** An OAuth/OIDC error body is fixed by its RFC and deliberately
uninformative. DANN records the reason for every refusal in the **audit trail** (`event.action`, `event.reason`), and a
server fault as a `DANN-xxxxx` line in the service's log. Everything here is an inference to confirm against those.

Confirm the service and its version first; stop if it is outside `2027.0.x`:

```bash
curl -H "Authorization: Bearer $DANN_SECURITY_MONITORING_TOKEN" http://<service>:8080/actuator/info   # build.version
```

## Licence

- **The audit trail is the Audit add-on** (or Business Advanced). Without it a refusal leaves nothing but the response:
  say so before diagnosing; you can only reproduce the request and read the answer.
- **A licence refusal is not a fault, and looks like a missing feature.** A path answers `404`, a request the
  standard's error for what is unsupported (`invalid_scope`, `unsupported_grant_type`, `401 invalid_client` for a realm
  signing algorithm, `DANN-84003` on the sign-in page). Only the console and admin API say `403` (or `400`) "… is not
  allowed by license". The operator log has `DANN-70007` naming the flag. Which answer each feature gives:
  [reference.md](./reference.md#licence-refusals).

Check `GET /actuator/license` (dann-access, dann-console, dann-gateway, the connectors). If the feature is off, say so
first and follow `dann-licensing` for the tier or add-on. Never present it as a bug or suggest a way round it.

## The high-value ambiguities

**`401 invalid_client` is not always a wrong secret.** The audit `event.reason` names the cause (list in
reference.md). Two causes hide behind `client-secret-wrong`: a wrong secret, and a secret stored under an encryption
key no longer loaded (no log line; older clients fail, newer ones work). `not-licensed` means the realm signs with an
algorithm the licence lacks. If **every** client of the realm fails, suspect the realm's algorithm or the encryption
keys (`GET /actuator/encryptionkeys`); if one fails, that client. A realm with no issuer, no signing key or an unopenable
key is a `500` (`DANN-90004`, `90005`, `90003` logged), never `invalid_client`.

**`401 invalid_token`**: read `event.reason` (`token-expired`, `invalid-token`, `unknown-signing-key`, `no-token`,
`malformed-header`, `malformed-token`, `token-revoked`, `user-not-enabled`). A wrong issuer almost always means the
realm's **stored** issuer is not the URL clients reach: fix it on the realm; `DANN_OIDC_DEFAULT_ISSUER` only proposes
the issuer of new realms. At UserInfo, a connector answering `404` for the person is also `user-not-enabled`, with no
fallback (`dann-external-identity`).

**A gateway `503` usually means its circuit breaker is open** (`DANN-67003`). One breaker covers every route of a
gateway instance, so one failing downstream makes all routes answer `503` for the open time (30 s). Fix the
downstream; don't raise the threshold. A dann-access `503` with `Retry-After` and the connection closed is its request
gate: the replica is busy, not broken.

**A `429`** from the gateway (`DANN-67008`) or the OIDC proxy (`DANN-69036`) is their rate
limiter, one limit per instance. For any other `429`, check what is in front of DANN.

## Reference

[reference.md](./reference.md) holds the licence-refusal map, then status → cause → disambiguator tables for `400`,
`401` (`invalid_client`, `invalid_token`, actuator), `403`, `404`, `429`, `500`, `502` and `503`.

## Default action

1. Reproduce the request with a `traceparent` (or `X-Correlation-ID`) header; the audit entry carries it as
   `http.request.id`. Read that entry and any `DANN-xxxxx` log line (hand a code to `dann-troubleshooting`). The default
   plain log format prints neither: set `DANN_LOGGING_AUDIT_APPENDERS=console-otel` and
   `DANN_LOGGING_APP_APPENDERS=console-otel`.
2. Map the status with reference.md and run the disambiguator: for `401 invalid_client`, try a second client of the
   same realm before blaming the secret; for a licence-shaped answer, check `/actuator/license` first.
3. These are read-only diagnostics. Confirm any fix (a secret, an issuer, a key, a licence, a downstream) before
   running it.
