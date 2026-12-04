# DANN error codes: licence, crypto, configuration, audit; message text to code (`2027.0.x`)

`DANN-700xx`, `800xx`, `900xx`, `910xx`, logged by every service; and, for a line with no code, the message text that names it. For which tier or add-on adds a flag, use the `dann-licensing` skill. Symptom-first guidance and the log-format trap are in `SKILL.md`.

## Message text to code

dann-access, dann-gateway, dann-ldap-authentication, dann-bankid-authentication and dann-oidc-proxy start every plain
line with the code and its name (`DANN-66002 DATABASE_UNAVAILABLE: …`). The Java services (dann-console, dann-worker,
dann-events, dann-controller, dann-rules, dann-webhook-email-relay) print only the message with the default
`console-plain` appender. Their common ones:

| Message (start of) | Code |
| :--- | :--- |
| `DANN-70008: this build is release year …` | `DANN-70008` |
| `Failed to decode base64 license` / `Failed to bind license data` | `DANN-70002` |
| `Failed to read license stream` | `DANN-70001` |
| `No license provided` | `DANN-70004` |
| `Unexpected error during license creation` | `DANN-70006` |
| `Invalid key during license initialization` | `DANN-80015` |
| `Crypto algorithm not found during license initialization` | `DANN-80016` |
| `Encryption mode is STRICT but …; refusing to start.` / `Encryption mode is LENIENT but …` | `DANN-90001` or `DANN-90002` (the words say which) |
| `Field-encryption key file could not be reloaded; keeping the previous key set` | `DANN-90001` |
| `Encrypted value references an unknown encryption key fingerprint; cannot decrypt.` | `DANN-90003` |
| `… is not read; set … instead` (a Java service will not start) | `DANN-90007`: an old name; set the `DANN_*` variable the line names, or unset it |
| `… is not a setting … reads; unset it` (a service will not start) | `DANN-72002` (dann-access, dann-gateway, a connector), `DANN-69002` (the OIDC proxy) or `DANN-90007` (a Java service): a name the service does not read under a start it governs, such as `DANN_BANKID_CLIENT_CERTIFICATE`, or, on a Rust service, `SSL_CERT_FILE` or `DANN_LOGGING_FILE_PATTERN`; unset it, or set the name the service's configuration lists |

A service that will not start for want of a licence flag says so on its first line: dann-gateway needs `GATEWAY`
(Business Advanced), dann-ldap-authentication `BASIC_AUTH_IDP` (Basic), dann-bankid-authentication `EID_PROVIDER` with
`OPENID` (eID add-on, or Business Advanced); each is `DANN-70007`.

## Licence: `DANN-700xx` (every service)

Most `70001`–`70006` codes and `70010` end the same way: the **Free tier** applies (`client_credentials` + RS256
only). `/actuator/license` then shows `source: FILE` or `ENV` with Free flags. See the `dann-licensing` skill.

| Code | Constant | Meaning | Operator action |
| :--- | :--- | :--- | :--- |
| `DANN-70001` | `DECODE_STREAM_READ` | The licence could not be read | Re-install the licence as issued; the Free tier applies until then |
| `DANN-70002` | `DECODE_DATABIND` | The licence is not valid Base64, or its content does not fit this release | Re-copy it whole, unwrapped, on one line; if it still fails, ask DANN for a licence for this release |
| `DANN-70003` | `DECODE_IOEXCEPTION` | Reserved; not logged in this release | — |
| `DANN-70004` | `NO_LICENSE` | The licence decoded to nothing | Check the file or variable holds the whole licence |
| `DANN-70005` | `NO_LICENSE_KEY` | Reserved; not logged in this release | — |
| `DANN-70006` | `PROCESS_FAILURE` | Unexpected error reading the licence | Capture the log line; re-install, and contact DANN if it persists |
| `DANN-70007` | `FEATURE_NOT_LICENSED` | A licensed act was attempted without its flag. The operator log line names the flag; a client or a person is answered as if the feature did not exist, never with this code; the console and admin API answer `403`. dann-gateway, dann-ldap-authentication and dann-bankid-authentication refuse to start with it | Check `/actuator/license`; name the tier or add-on that adds it (`dann-licensing`) |
| `DANN-70008` | `BUILD_NEWER_THAN_LICENSE` | A valid licence covers an earlier release year than this build; the service refuses to start | Install this release year's licence, then move the image; or keep the previous year's image |
| `DANN-70009` | `SIGNATURE_REVERIFICATION_FAILED` | The licence is not valid; it is marked `TAMPERED` and the Free tier applies | Re-install the licence as issued and restart |
| `DANN-70010` | `UNKNOWN_KEY_PAIR` | This build does not accept the licence; the Free tier applies | Upgrade to a newer release, or ask for a licence for this build |

## Crypto: `DANN-800xx` (every service)

In this release only the licence-loading codes are logged. The token codes are carried internally; a rejected token is
diagnosed from the response and the audit entry's `event.reason` (`SKILL.md`).

| Code | Constant | Meaning | Operator action |
| :--- | :--- | :--- | :--- |
| `DANN-80001`–`80008` | `NO_SUCH_ALGORITHM`, `INVALID_KEY_SPEC_EXCEPTION`, `NO_SUCH_PADDING`, `ILLEGAL_BLOCK_SIZE`, `BAD_PADDING`, `INVALID_KEY`, `INVALID_ALGORITHM_PARAMETER`, `SIGNATURE_EXCEPTION` | Reserved; not logged in this release | — |
| `DANN-80009` | `CRYPTO_INITIALIZATION_ERROR` | The licence could not be read | The licence is damaged, truncated, or not a DANN licence: re-install it as issued. the Free tier applies until then |
| `DANN-80010`–`80014`, `80017` | `JWT_EXPIRED`, `JWT_INVALID_SIGNATURE`, `JWT_MALFORMED`, `JWT_UNSUPPORTED`, `JWT_GENERIC_ERROR`, `JWT_INVALID` | Token validation reasons; not logged in this release | Read the audit entry's `event.reason` instead |
| `DANN-80015` | `INVALID_KEY_ERROR` | The licence could not be read | Re-install the licence as issued |
| `DANN-80016` | `ALGORITHM_NOT_FOUND` | The licence could not be read on this image | Should not happen on a published image; report it |

## Configuration: `DANN-900xx` (every service)

| Code | Constant | Meaning | Operator action |
| :--- | :--- | :--- | :--- |
| `DANN-90001` | `MISSING_ENCRYPTION_KEY` | Field-level encryption was switched on and there is no write key; or (WARN, running) the key file could not be re-read and the previous set is kept | Configure `DANN_ENCRYPT_KEY` or the key file. `STRICT` refuses to start; `LENIENT` writes plain text |
| `DANN-90002` | `UNLICENSED_FEATURE_CONFIGURED` | Field-level encryption was switched on and the licence lacks it | Business Advanced adds it; or set `DANN_ENCRYPT_MODE=DISABLED`. `STRICT` refuses to start; `LENIENT` writes plain text |
| `DANN-90003` | `UNKNOWN_ENCRYPTION_KEY` | A stored personal-data value was written under a key that is not loaded; the read is refused, never answered as clear text | **Ambiguous**: transient during a key promotion (wait for the reload), a **security alert** otherwise. Restore the key whose fingerprint is logged |
| `DANN-90004` | `REALM_HAS_NO_ISSUER` | A realm has no stored issuer, so nothing can be signed, advertised or verified for it | Set the realm's issuer in the console |
| `DANN-90005` | `REALM_HAS_NO_SIGNING_KEY` | A realm holds no signing key (removed, or the realm was made outside the console) | Create a signing key for the realm in the console |
| `DANN-90006` | `RECORD_FROM_A_NEWER_RELEASE` | A stored record holds a value a newer release wrote; it is treated as absent. The line names the realm and the record's kind and id | Upgrade to the release that wrote it, or replace the record through its normal flow (a password reset, a new key pair, the identity source saved again) |
| `DANN-90007` | `CONFIGURATION_INVALID` | A Java service's variable holds a value it cannot use, or is one it does not read, such as an old name. One line on standard error names the variable, never the value, and the service does not start | Correct or unset the variable the line names |

## Audit: `DANN-910xx` (every service)

| Code | Constant | Meaning | Operator action |
| :--- | :--- | :--- | :--- |
| `DANN-91001` | `HOST_INFO_UNAVAILABLE` | The host's network addresses could not be read; entries are marked host unavailable | Check the container's network interfaces; the entries are otherwise complete |
| `DANN-91002` | `READ_NOT_AUDITED` | A read was delivered and its audit entry could not be written | Check the audit store's connection and that the schema is current |
| `DANN-91003` | `MASTER_KEY_FILE_UNREADABLE` | The audit master key file exists and could not be read; treated as absent | Check the file's permissions and the mount |
| `DANN-91004` | `MASTER_KEY_INVALID` | The audit master key is not base64 of at least 32 bytes; the service does not start | Generate one with `openssl rand -base64 32` and give every service and the collector the same value |
