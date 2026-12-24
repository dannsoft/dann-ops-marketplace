---
name: dann-http-diagnostics
description: 'Diagnose a DANN HTTP failure with no DANN-xxxxx code, where the status or OAuth error hides the cause: a 401 that is not a wrong secret, a 404 or 400 that is a licence refusal, a 503 from a service that does not answer. Triggers: "401 invalid_client", "invalid_token but token is valid", "503 from the gateway", "429 too many requests", "why is this 404".'
---

# DANN HTTP diagnostics

Applies to DANN `2027.1.x`. For HTTP failures whose status is spec-shaped, ambiguous or misleading and carries **no
`DANN-xxxxx` code**. A failure with a code belongs to `dann-troubleshooting`.

**Don't trust the status; read the trail.** An OAuth/OIDC error body is fixed by its RFC and deliberately
uninformative. DANN records the reason for every refusal in the **audit trail** (`event.action`, `event.reason`), and a
server fault as a `DANN-xxxxx` line in the service's log. Everything here is an inference to confirm against those.

Confirm the service and its version first; stop if it is outside `2027.1.x`; for a `2027.0.x` service use this
plugin's release `2027.0.0`:

```bash
curl -H "Authorization: Bearer $DANN_SECURITY_MONITORING_TOKEN" http://<service>:8080/actuator/info   # build.version
```

dann-oidc-proxy and dann-controller serve no `/actuator/info`: read their image tag.

## Licence

- **The audit trail is the Audit add-on** (or Business Advanced). Without it a refusal leaves nothing but the response:
  say so before diagnosing; you can only reproduce the request and read the answer.
- **A licence refusal is not a fault, and looks like a missing feature.** A path answers `404`, a request the
  standard's error for what is unsupported (`invalid_scope`, `unsupported_grant_type`, `401 invalid_client` for a realm
  signing algorithm, `DANN-84003` on the sign-in page). Only the console and admin API say `403` (or `400`) "… is not
  allowed by license". The service's log has `DANN-70007`. Which answer each feature gives:
  [reference.md](./reference.md#licence-refusals).

Check `GET /actuator/license` (every service but dann-controller and dann-oidc-proxy; dann-worker only as the
`schedule` daemon). If the feature is off, say so first and follow `dann-licensing` for the tier or add-on. Never present it as a bug or suggest a way round it.

## The high-value ambiguities

**`401 invalid_client` is not always a wrong secret.** The audit `event.reason` names the cause (list in
reference.md). Two causes hide behind `client-secret-wrong`: a wrong secret, and a removed
field-encryption key that is still needed (older clients fail, newer ones work). `not-licensed` means the realm signs with an
algorithm the licence lacks. If **every** client of the realm fails, suspect the realm's algorithm or the encryption
keys (`GET /actuator/encryptionkeys`); if one fails, that client. A realm with no issuer or no signing key
is a `500` (`DANN-90004`, `90005` logged), never `invalid_client`.

**`401 invalid_token`**: read `event.reason` (`token-expired`, `invalid-token`, `unknown-signing-key`, `no-token`,
`malformed-header`, `malformed-token`, `token-revoked`, `user-not-enabled`). A wrong issuer almost always means the
realm's **stored** issuer is not the URL clients reach: fix it on the realm; `DANN_OIDC_DEFAULT_ISSUER` only proposes
the issuer of new realms. At UserInfo, a connector answering `404` for the person is also `user-not-enabled`
(`dann-external-identity`).

**A gateway `503` usually means a downstream service does not answer** (`DANN-67003`). One failing downstream makes
every route of the gateway instance answer `503` for a time (30 s by default). Fix the downstream; don't change the
settings. A dann-access `503` with `Retry-After` and the connection closed means the replica is busy, not broken (the
`dann-sizing` skill).

**A `429` is never dann-access's.** From the gateway (`DANN-67008`) or the OIDC proxy (`DANN-69036`) it is their rate
limit, one per instance. Any other `429` comes from something in front of DANN.

## Reference

[reference.md](./reference.md) holds the licence-refusal map, then status → cause → disambiguator tables for `400`,
`401` (`invalid_client`, `invalid_token`, actuator), `403`, `404`, `429`, `500`, `502` and `503`.

## Default action

1. Reproduce the request with a `traceparent` (or `X-Correlation-ID`) header; the audit entry carries it as
   `http.request.id`. Read that entry and any `DANN-xxxxx` log line (look a code up at
   `https://dann.se/docs/error-codes#dann-<number>`; symptoms are in `dann-troubleshooting`). To read
   the audit entry's fields on the console, set `DANN_LOGGING_AUDIT_APPENDERS=console-otel`.
2. Map the status with reference.md and run the disambiguator: for `401 invalid_client`, try a second client of the
   same realm before blaming the secret; for a licence-shaped answer, check `/actuator/license` first.
3. These are read-only diagnostics. Confirm any fix (a secret, an issuer, a key, a licence, a downstream) before
   running it.
