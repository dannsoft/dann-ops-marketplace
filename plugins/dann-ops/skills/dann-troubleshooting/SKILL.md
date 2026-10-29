---
name: dann-troubleshooting
description: 'Diagnose a DANN failure from its DANN-xxxxx error code: in a container log, on the sign-in error page, in a response body or in the installation status. Use when a service logs or shows a DANN-6xxxx / 7xxxx / 8xxxx / 9xxxx code, when a service will not start, when decryption or token validation fails, when a licensed feature is refused, or when field-level encryption misbehaves. Symptom-first, with the full registry in reference.md. Triggers on: "DANN-90003", "DANN-70007", "DANN-70008", "DANN-84003", "DANN-66001", "what does this error code mean", "decryption failed", "invalid token", "token expired", "unknown encryption key", "feature not licensed", "service won''t start", "realm has no issuer", "no signing key".'
---

# DANN troubleshooting (error-code registry)

Applies to DANN `2026.0.x`. DANN hides exceptions and stack traces from callers behind **stable `DANN-xxxxx` error
codes**. A code's meaning never changes once released; new behaviour gets a new code.

First, confirm which service and version you are reading (mid-upgrade the stack is legitimately version-skewed):

```bash
curl -H "Authorization: Bearer $DANN_SECURITY_MONITORING_TOKEN" http://<service>:8080/actuator/info   # build.version
```

## Licence

A refusal for want of a licence is not a fault, and the answer is always a tier or an add-on, never a fix. How it
shows:

- **`DANN-70007`** (`FEATURE_NOT_LICENSED`): dann-access answers `403` with the body
  `{"message":"Feature not licensed","error_code":"DANN-70007"}`; dann-bankid-authentication refuses to start with it
  (eID add-on, or Business Advanced).
- **`DANN-84003`** (`NOT_LICENSED`): the sign-in error page a person sees when the flow asked for is not licensed, or
  the realm does not permit it.
- **`DANN-70008`** (`BUILD_NEWER_THAN_LICENSE`): every service refuses to start; the image is from a newer release
  year than the licence.
- **`DANN-90002`**: field-level encryption was switched on without Business Advanced.
- The console answers `403` (or `400` for a signing algorithm or recording access tokens) with a message ending
  "… is not allowed by license".

Check the active licence with `GET /actuator/license` on dann-access, dann-console or dann-gateway (`effective`, then
the feature flags). If a feature is off, **say so first**, name the smallest tier or add-on that adds it (table in
[reference.md](./reference.md#which-tier-adds-what)), point at <https://www.dann.se/pricing> for prices (never quote
one), and follow the `dann-licensing` skill. Never present a licence refusal as a defect, and never suggest a way round
it.

## Trap: the default log format hides most codes

Most codes are logged as a **structured field**, `error.code`. The default appender for every category,
`console-plain`, prints **the message and stack trace only, none of the fields**. So with default settings
`docker logs <container> | grep DANN-` finds only the codes that also appear in a message or an exception:
`DANN-70008`, dann-bankid-authentication's start-up `DANN-70007`, and `DANN-90004`/`90005` (in the stack trace under
a "Request failed" line).

To see every code, switch the application log to the structured appender, which writes one JSON object per line with
the fields under `attributes` (OpenTelemetry log shape):

```bash
DANN_LOGGING_APP_APPENDERS=console-otel      # application log; restart the service
DANN_LOGGING_AUDIT_APPENDERS=console-otel    # the audit trail too: its reasons are fields as well
docker logs <container> 2>&1 | grep -oE 'DANN-[0-9]{5}' | sort | uniq -c
```

Until then, search by the message text; the common ones are in [reference.md](./reference.md#message-text-to-code).

Codes also reach people outside the logs: the sign-in error page shows a `DANN-84xxx` code and a request reference;
dann-access's licence refusal carries `DANN-70007` in its body; the console's error responses carry `DANN-620xx`; and
the console's installation status reports a worker task's last failure by its code.

## The families

| Family | Range | Logged by | What broke |
| :--- | :--- | :--- | :--- |
| Scheduler | `DANN-600xx` | dann-worker | A worker task failed, or a schedule is invalid |
| Controller | `DANN-610xx` | dann-controller | Watching or installing a `Dann` resource on Kubernetes |
| Console | `DANN-620xx` | dann-console | Setup, migrations, installation status, console sign-in |
| Connector | `DANN-640xx` | dann-bankid-authentication, dann-ldap-authentication | BankID or the directory |
| Events | `DANN-650xx` | dann-events | Draining or delivering events |
| Access | `DANN-660xx` | dann-access | A request failed with no refusal of its own (`500`) |
| Gateway | `DANN-670xx` | dann-gateway | A request failed before it was proxied, or a route is wrong |
| Licence | `DANN-700xx` | every service | Reading the licence, its release year, a feature refused |
| Crypto | `DANN-800xx` | every service | Reading the licence; the token codes are not logged in this release |
| Sign-in | `DANN-84xxx` | dann-access (shown to the person) | An interactive sign-in failed |
| Configuration | `DANN-900xx` | every service | Encryption set-up, unknown key, a realm missing its issuer or signing key |
| Audit | `DANN-910xx` | every service | The audit trail could not carry everything |

`DANN-630xx` belong to DANN's own sales site and never appear in an installation. The full table with per-code
remediation is in [reference.md](./reference.md).

## Symptom → action (the high-value cases)

**`DANN-90003` (`UNKNOWN_ENCRYPTION_KEY`): the same code means two opposite things.** A stored personal-data value
was written under a key this instance has not loaded. DANN refuses the read and never returns ciphertext as
clear text. Plain log line: "Encrypted value references an unknown encryption key fingerprint; cannot decrypt." Decide
which case you are in *before* acting:

- **Transient**: a key promotion is in progress and this instance has not reloaded the key file yet. It clears by itself. Confirm the fingerprint appears on `GET /actuator/encryptionkeys` across instances, then wait.
- **Security alert**: no promotion is in progress, or the code persists past a reload on every instance. A key was
  removed while values written under it still exist, or a value was tampered with. **Restore the key** (its
  fingerprint is the field `dann.encrypt.key_fingerprint`) or investigate the value's origin.

Nothing in the code tells the two apart, so state which case you concluded and why. A realm signing key, client secret
or door secret under an unloaded key fails **without** this code: see "a decryption failure with no code" below.

**`DANN-90001` / `DANN-90002`: encryption was switched on and a prerequisite is missing.** `90001` = no write key;
`90002` = the licence lacks field-level encryption (Business Advanced). In `STRICT` the service **refuses to start**
("Encryption mode is STRICT but …; refusing to start."); in `LENIENT` it **starts and writes personal data in plain
text**, and values already encrypted still decrypt. When both are missing the code is `90001` and the words say "not
licensed": trust the words. Supply the key, install a licence that includes it, or set `DANN_ENCRYPT_MODE` to
`LENIENT`/`DISABLED` deliberately. `90001` at WARN on a running service can also mean the key file could not be
re-read: the previous key set is kept.

**`DANN-70008`: no service starts after an upgrade.** The image's release year is newer than the licence's. Install a
licence for this release year, then move the image; or keep running the previous year's image. A rolling update leaves
the old instances serving.

**A licence that "is not picked up".** `/actuator/license` says `source: FILE` or `ENV` but the flags are the Free
ones: the key was given and is not a valid licence. Look for `70002`, `80009` or `80015` in the log. The blob is damaged or truncated: re-copy it whole, on one line.
`licenseStatus: TAMPERED` means the licence is not valid (`70009`); reinstall it
as issued. `REVOKED` means DANN has revoked that licence: contact DANN. See `dann-licensing`.

**`DANN-90004` / `DANN-90005`: a realm cannot sign.** `90004` = the realm has no issuer; set it in the console.
`90005` = the realm holds no signing key (one was removed, or the realm was made outside the console); create one in
the console. Both surface as a `500` whose log line is "Request failed" (`DANN-66001`) with the code in the
exception, but at the token endpoint as `401 invalid_client` with no log line at all (see `dann-http-diagnostics`).

**`DANN-66001` (`REQUEST_FAILED`) / `66002` / `67001` / `62009`.** `66001` is a `500` no refusal answered: the line
carries the exception (`error.type`, `error.message`, stack trace); report it unless the exception names a known code.
`DATABASE_UNAVAILABLE` (`66002` access, `67001` gateway, `62009` console) means no connection came free within
`spring.r2dbc.pool.max-acquire-time` or the database was unreachable: check the database and the pool size
(`spring.r2dbc.pool.max-size`).

**A rejected token (`401 invalid_token`) has no DANN code in this release.** The JWT codes `80010`–`80017` exist
but are not logged. The audit trail carries the reason as `denial_reason`: `jwt_expired` (the client must refresh; not a
server fault), `jwt_invalid` (bad signature, wrong issuer or audience, wrong token type), `unknown_key` (a `kid` DANN
does not hold; check `/.well-known/jwks.json` for the realm), `other_realm`, `malformed_jwt`, `jwt_revoked`,
`user_disabled`. The response's `error_description` says "The access token expired", "is invalid" or "is not valid
for this realm". The audit trail needs the Audit add-on (or Business Advanced): without it a refused token leaves no
trace beyond the response.

**A decryption failure with no code.** The crypto codes `80001`–`80008` are reserved and not logged in this release.
A realm signing key, client secret or door secret stored under a key that is no longer loaded fails with "No configured
encryption key matches this value (key fingerprint …)": restore that key as decrypt-only (see `dann-field-encryption`).

## Default action

1. Get the code. If the service logs with `console-plain` (the default) and nothing turns up, search the message text,
   or switch the application log to `console-otel` and reproduce.
2. Look the code up in [reference.md](./reference.md) for its meaning and family.
3. For `90003`, establish the surrounding state (rotation in progress? key removed?) before recommending anything;
   the code alone is not enough.
4. For a licence code, check `/actuator/license`, tell the operator what is off and which tier or add-on adds it.
5. These are **read-only diagnostics**: reading logs and `/actuator/*` changes nothing. Any *fix* (restoring a key,
   installing a licence) is the mutating step: confirm it with the operator before executing.

## Invariants (these survive releases)

- A `DANN-xxxxx` code's **meaning never changes** once released; new behaviour gets a new code.
- The default plain appender prints no fields; `error.code` needs a structured appender.
- `UNKNOWN_ENCRYPTION_KEY` is **refused, never returned as clear text**, and is benign only during an in-progress
  promotion.
- A licence refusal is answered with a tier or an add-on, never treated as a defect.
