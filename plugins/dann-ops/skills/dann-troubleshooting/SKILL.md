---
name: dann-troubleshooting
description: 'Diagnose a DANN failure that carries a DANN-xxxxx error code, in a log, on the sign-in error page, in a response or the installation status. Use when a service shows a code, will not start, cannot decrypt, or refuses a licensed feature. Triggers: "DANN-90003", "DANN-70008", "what does this error code mean", "service won''t start".'
---

# DANN troubleshooting (error-code registry)

Applies to DANN `2027.0.x`. Every failure DANN hides from callers has a stable `DANN-xxxxx` code; a code's meaning
never changes once released. For an HTTP status with no code, use `dann-http-diagnostics`.

Confirm the service and its version first; stop if it is outside `2027.0.x`:

```bash
curl -H "Authorization: Bearer $DANN_SECURITY_MONITORING_TOKEN" http://<service>:8080/actuator/info   # build.version
```

## Where to look a code up

Open exactly one file:

| Code | Service | File |
| :--- | :--- | :--- |
| `DANN-600xx`, `610xx`, `620xx`, `650xx`, `680xx` | dann-worker, dann-controller, dann-console, dann-events, dann-webhook-email-relay | [reference-platform.md](./reference-platform.md) |
| `DANN-640xx`, `670xx`, `690xx` | dann-bankid-authentication and dann-ldap-authentication, dann-gateway, dann-oidc-proxy | [reference-edge.md](./reference-edge.md) |
| `DANN-660xx`, `720xx`, `84xxx` | dann-access (`720xx` also the gateway and connectors; `84xxx` is the sign-in error page) | [reference-access.md](./reference-access.md) |
| `DANN-700xx`, `800xx`, `900xx`, `910xx` | every service: licence, crypto, configuration, audit | [reference-shared.md](./reference-shared.md) |
| No code, only message text | a Java service's plain log line | [reference-shared.md](./reference-shared.md#message-text-to-code) |

`DANN-630xx` belong to DANN's own sales site and never appear in an installation.

## Trap: the default log format hides the Java services' codes

Every code is logged as the structured field `error.code`. The default appender, `console-plain`, prints the message
and stack trace only. dann-access, dann-gateway, the two connectors and dann-oidc-proxy start each plain line with the
code, so `grep DANN-` finds theirs. The Java services (dann-console, dann-worker, dann-events, dann-controller,
dann-rules, dann-webhook-email-relay) show a code only where the message names it (`DANN-70008`, `DANN-70010`). To see
every code:

```bash
DANN_LOGGING_APP_APPENDERS=console-otel      # application log; restart the service
DANN_LOGGING_AUDIT_APPENDERS=console-otel    # the audit trail too: its reasons are fields as well
docker logs <container> 2>&1 | grep -oE 'DANN-[0-9]{5}' | sort | uniq -c
```

Codes also appear on the sign-in error page (`DANN-84xxx` with a request reference), in dann-access and dann-gateway
`application/problem+json` answers (`error_code`), in console error responses (`DANN-620xx`), and in the console's
installation status for a worker task's last failure.

## Licence refusals

A refusal for want of a licence is not a fault; the answer is a tier or an add-on, never a fix or a way round.

- **`DANN-70007`** (`FEATURE_NOT_LICENSED`): logged for the operator, naming the flag; audit `event.reason`
  `not-licensed`. Clients and people never see it: they get `404` for a path or the standard's own error (such as
  `invalid_scope` for `openid`). dann-gateway, dann-ldap-authentication and dann-bankid-authentication refuse to start
  with it.
- **`DANN-84003`**: the sign-in page, when the flow is not licensed **or the realm does not permit it**.
- **`DANN-70008`**: every service refuses to start; the image's release year is newer than the licence.
- **`DANN-90002`**: field-level encryption switched on without it.
- The console answers `403` (or `400` for a signing algorithm or recording access tokens), "… is not allowed by license".

Check `GET /actuator/license` (dann-access, dann-console, dann-gateway, a connector): `effective`, then the flags. If a
feature is off, say so first and hand over to `dann-licensing`, which names the smallest tier or add-on.

## Symptom → action

**`DANN-90003` (`UNKNOWN_ENCRYPTION_KEY`) means two opposite things.** A stored personal-data value was written under
a key (`dann.encrypt.key_fingerprint`) this instance has not loaded; the read is refused, never answered
as clear text. Decide which case before acting, and state which you concluded and why:

- **Transient**: a key promotion is in progress and this instance has not reloaded the key file. Clears by itself;
  confirm the fingerprint on `GET /actuator/encryptionkeys` across instances, then wait.
- **Security alert**: no promotion in progress, or it persists past a reload on every instance. A key was removed while
  values under it remain, or a value was tampered with. Restore the key or investigate the value's origin.

dann-access also logs a realm key under an unloaded key as `90003` (answering `500`).

**A decryption failure with no code.** A client secret or identity source secret under an unloaded key: the console
says "No configured encryption key matches this value (key fingerprint …)"; dann-access's token endpoint answers
`401 invalid_client`, `event.reason` `client-secret-wrong`, no log line. Restore that key as decrypt-only
(`dann-field-encryption`).

**`DANN-90001` / `90002`: encryption on, a prerequisite missing.** `90001` no write key; `90002` the licence lacks
field-level encryption. `STRICT` refuses to start; `LENIENT` starts and **writes personal data in plain text**. When
both are missing the code is `90001` and the words say "not licensed": trust the words. `90001` at WARN on a running
service means the key file could not be re-read; the previous key set is kept.

**`DANN-70008`: nothing starts after a new image.** Install a licence for this release year, then move the image; or
keep the previous image. A rolling update leaves the old instances serving.

**A licence "not picked up".** `/actuator/license` shows `source: FILE` or `ENV` with Free flags: the key was given and
is not a valid licence (`70002`, `80009`, `80015`). Re-copy the blob whole, on one line. `licenseStatus: TAMPERED`: the
licence is not valid (`70009`); reinstall it as issued. `REVOKED`: contact DANN.

**`DANN-90004` / `90005`: a realm cannot sign.** No issuer: set it in the console. No signing key: create one in the
console. Callers, the token endpoint included, get `500`.

**`DANN-66001` / `67005`**: a `500` no refusal answered; the line carries the cause; report it as a defect.
**`DATABASE_UNAVAILABLE`** (`66002`, `67001`, `62009`): check the database and `DANN_DATABASE_CONNECTIONS`.

**A rejected token (`401 invalid_token`) has no logged code** (the gateway answers `DANN-67006`; `80010`–`80017` are
not logged). Read the audit entry's `event.reason` (action `request-authenticate`); the reasons are in
`dann-http-diagnostics`. Without the audit trail (Audit add-on or Business Advanced) nothing records why.

## Default action

1. Get the code (search the message text, or switch to `console-otel` and reproduce), then open the one file the
   table names.
2. For `90003`, establish whether a key promotion is in progress before recommending anything.
3. For a licence code, check `/actuator/license` and follow `dann-licensing`.
4. Reading logs and `/actuator/*` changes nothing. Confirm any fix (restoring a key, installing a licence) with the
   operator before running it.
