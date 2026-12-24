---
name: dann-troubleshooting
description: 'Diagnose a DANN failure that carries a DANN-xxxxx error code, in a log, on the sign-in error page, in a response or the installation status. Use when a service shows a code, will not start, cannot decrypt, or refuses a licensed feature. Triggers: "DANN-90003", "DANN-70008", "what does this error code mean", "service won''t start".'
---

# DANN troubleshooting

Applies to DANN `2027.1.x`. A failure DANN does not explain to the caller carries a `DANN-xxxxx` code; a code's
meaning never changes once released. Every code, with its meaning and the action to take, is on
<https://dann.se/docs/error-codes>. For an HTTP status with no code, use `dann-http-diagnostics`.

Confirm the service and its version first; stop if it is outside `2027.1.x`; for a `2027.0.x` service use this
plugin's release `2027.0.0`:

```bash
curl -H "Authorization: Bearer $DANN_SECURITY_MONITORING_TOKEN" http://<service>:8080/actuator/info   # build.version
```

dann-oidc-proxy and dann-controller serve no `/actuator/info`: read their image tag.

## Find the code

| Where | What it looks like |
| :--- | :--- |
| A service's log | The start of a plain line: `DANN-66002 DATABASE_UNAVAILABLE: …`. With a `console-otel` appender, the field `error.code` |
| A JSON error response | `error_code` (dann-access, dann-gateway), or the message of a console error response |
| The sign-in error page | A sentence, a `DANN-84xxx` code and a request reference; find the request in the log by the reference |
| The console's installation status | A worker task's last failure |

```bash
docker logs <container> 2>&1 | grep -oE 'DANN-[0-9]{5}' | sort | uniq -c
```

## Look it up

Open `https://dann.se/docs/error-codes#dann-<number>`, for example <https://dann.se/docs/error-codes#dann-70011>,
and do the action it gives. A code the page does not list is not one this release logs: check the version again.

## Whose log and settings

| Code | Service |
| :--- | :--- |
| `DANN-600xx` | dann-worker (`dann-worker-tasks`) |
| `DANN-610xx` | dann-controller (`dann-kubernetes-controller`) |
| `DANN-620xx` | dann-console |
| `DANN-640xx` | dann-bankid-authentication, dann-ldap-authentication (`dann-external-identity`) |
| `DANN-650xx` | dann-events (`dann-events`) |
| `DANN-660xx` | dann-access; `66002` and `66005` every service but dann-oidc-proxy |
| `DANN-670xx` | dann-gateway (`dann-gateway`) |
| `DANN-680xx` | dann-webhook-email-relay (`dann-events`) |
| `DANN-690xx` | dann-oidc-proxy (`dann-oidc-proxy`) |
| `DANN-700xx`, `80009` | every service: the licence (`dann-licensing`) |
| `DANN-720xx` | every service but dann-oidc-proxy: configuration, requests, the audit trail, logs and metrics; `7206x`–`7208x` mostly dann-access |
| `DANN-84xxx` | dann-access, the sign-in error page; `84016` and `84019` also dann-console and dann-rules |
| `DANN-900xx`, `910xx` | every service: realms and field-level encryption, the audit trail |

dann-rules has no range of its own: it logs the `720xx` and shared codes (`dann-rules`).

## Symptom → action

**A service does not start.** Its first lines say why.

- `DANN-72001`, `72002` (`69001`, `69002` on dann-oidc-proxy): a setting is missing, has a value the service cannot
  use, or is a variable the service does not read. The line names the variable, never its value: correct or unset it
  (`dann-deployment`).
- `DANN-70008`: the image's release year is newer than the licence. Install a licence for this release year, then move
  the image; or keep the previous image.
- `DANN-70007` at start: the service needs a tier or add-on the licence lacks (`dann-licensing`).
- `DANN-90001`, `90002` with `DANN_ENCRYPT_MODE=STRICT`: no key to write with, or the licence lacks field-level
  encryption (`dann-field-encryption`).
- `DANN-72003`: the port is taken. `DANN-72010`: the database's TLS settings. `DANN-91004`: the audit master key.

**The licence is not active.** `GET /actuator/license` (every service but dann-controller and dann-oidc-proxy;
dann-worker only as the `schedule` daemon) or `dann licence show`: read `licenseStatus`, `source` and `effective`,
then the flags.

- `source: FILE` or `ENV` with Free flags: the licence was read and could not be used (`70002`, `70006`, `80009`,
  `70010`). Copy it again whole, on one line, and restart.
- `licenseStatus: TAMPERED` (`70009`): install it again as issued. `EXPIRED` (`70011`): install one whose end date is
  ahead. `REVOKED` (`70012`): contact support.
- A feature is refused and the licence is active: the refusal is not a fault. Say so first and hand over to
  `dann-licensing`, which names the smallest tier or add-on; never suggest a way round. Clients and people never see
  `DANN-70007`: they get `404` or the standard's own error (`dann-http-diagnostics`).

**A value cannot be decrypted (`DANN-90003`).** It means one of two things; decide which before acting, and say which
you concluded and why:

- **Transient**: a key rotation is in progress. Compare the fingerprints on `GET /actuator/encryptionkeys` across
  instances; once every instance lists the new key, the code stops.
- **Security alert**: no rotation is in progress, or the code persists on every instance. A key was removed while
  values under it remain. Restore the key (`dann-field-encryption`).

After a field-encryption key is removed, older clients may answer `401 invalid_client` with no code while newer ones
work: restore that key as decrypt-only (`dann-field-encryption`).

**Encryption is on and data is written in plain text.** `DANN-90001` or `90002` at start with
`DANN_ENCRYPT_MODE=LENIENT`: the service starts and writes personal data unencrypted. Fix the key or the licence, or
use `STRICT` (`dann-field-encryption`).

**The audit trail stopped (`DANN-72026`, `69026` on dann-oidc-proxy).** Requests that must be audited are answered
`503`. Read the `72021` (`69021`) line before it, fix the appender's file directory or collector, and restart the
service (`dann-observability`).

**A realm cannot sign (`DANN-90004`, `90005`).** Callers get `500`. Set the realm's issuer, or create a signing key,
in the console.

**A `500` with `DANN-66001` or `67005`.** The line carries the cause; report it to support as a defect.
**`DATABASE_UNAVAILABLE`** (`66002`, `67001`, `62009`): check the database and `DANN_DATABASE_CONNECTIONS`
(`dann-sizing`).

**A rejected token (`401 invalid_token`) has no logged code.** Read the audit entry's `event.reason`
(`dann-http-diagnostics`). Without the audit trail (Audit add-on or Business Advanced) nothing records why.

## Default action

1. Get the code (`grep DANN-` in the service's log) and open its entry on the page.
2. For `90003`, establish whether a key rotation is in progress before recommending anything.
3. For a licence code, check `/actuator/license` and follow `dann-licensing`.
4. Reading logs and `/actuator/*` changes nothing. Confirm any fix (restoring a key, installing a licence) with the
   operator before running it.
