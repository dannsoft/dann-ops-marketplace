# DANN error-code registry (`2026.0.x`)

Every `DANN-xxxxx` code an installation can meet, by family. See `SKILL.md` for symptom-first guidance, the licence
rule, and why the default plain log format hides most codes (`error.code` is a field; set
`DANN_LOGGING_APP_APPENDERS=console-otel` to see it).

## Which tier adds what

For any licence refusal: the flag `/actuator/license` shows as `false`, and the smallest thing that adds it. Each tier
includes the tiers below it. Prices: <https://www.dann.se/pricing>.

| Flag on `/actuator/license` | What it lets DANN do | Smallest tier or add-on |
| :--- | :--- | :--- |
| `clientCredentialsFlow` | Systems authenticate to each other (`client_credentials`), RS256 signing | Free (no licence) |
| `authorizationCodeFlow`, `openId`, `basicAuthIdP`, `openIdProxy` | People sign in (authorization code with PKCE, refresh tokens), OpenID Connect (id_token, discovery, ES256, back-channel logout), a connector door (LDAP or your own REST connector), an upstream door (Entra ID, Google, Freja, …) | Basic |
| `tokenRevocation`, `passwordReset`, `selfService`, `signInStrength`, `signedAssertion`, `hybridFlow`, `implicitFlow` | Recording and revoking access tokens, password reset by code, invitations and the profile page, a least sign-in strength per system, signed assertions for upstream doors, hybrid and implicit flows | Business |
| `gateway`, `fieldLevelEncryption`, algorithms beyond RS256/ES256 in `availableAlgorithms` | DANN Gateway, field-level encryption of personal data, EdDSA, PS256, ES384, … | Business Advanced |
| `writeAudit` | The audit trail | Audit add-on (on Free, Basic or Business), or Business Advanced |
| `eidProvider` | The connector ceremony for a non-OpenID eID (Swedish BankID through dann-bankid-authentication) | eID add-on (on Basic or Business), or Business Advanced; needs `openId` |

## Message text to code

With the default `console-plain` appender only the message is printed. The common ones:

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
| `Request failed` (dann-access) | `DANN-66001`; the stack trace may name `DANN-90004`/`90005` |
| `Request failed: no database connection was obtained` | `DANN-66002` |
| `Gateway feature is not enabled in the current license.` (dann-gateway will not start) | no code; Business Advanced |
| `DANN-70007: Connector ceremony feature is not enabled …` (dann-bankid-authentication will not start) | `DANN-70007` |

## Scheduler: `DANN-600xx` (dann-worker)

| Code | Constant | Meaning | Operator action |
| :--- | :--- | :--- | :--- |
| `DANN-60001` | `TASK_FAILED` | A worker task failed. Under the `schedule` daemon the schedule survives and the task runs again at its next time; a one-shot run exits non-zero | Read the logged cause (the task is in `dann.scheduler.task`). A task that fails every run is usually the database or configuration: run it one-shot to see it directly |
| `DANN-60002` | `INVALID_SCHEDULE` | A `dann.scheduler.*` schedule cannot be used; the daemon refuses to start its scheduler | The log names the task and the reason: both `cron` and `interval` set, a non-positive interval, an unknown zone, or an unparseable cron. DANN cron has **six** fields (`second minute hour day-of-month month day-of-week`); a five-field crontab line is refused |
| `DANN-60003` | `TASK_RUN_NOT_RECORDED` | The worker could not record a run in `worker_task_run`. The task ran; the installation status will not show this run | Check the worker's database connection and that the schema is current |
| `DANN-60004` | `INVALID_TIME_ZONE` | `TZ` names no time zone the runtime knows; the worker runs on UTC | Set `TZ` to a zone id such as `Europe/Stockholm`, or remove it, and start the worker again |

## Controller: `DANN-610xx` (dann-controller, Kubernetes)

| Code | Constant | Meaning | Operator action |
| :--- | :--- | :--- | :--- |
| `DANN-61001` | `WATCH_FAILED` | Listing or watching `Dann` resources failed; retried after a pause | Check the controller may list and watch `Dann` resources and reaches the API server |
| `DANN-61002` | `MALFORMED_RESOURCE` | A watched or listed object could not be read and was skipped | Correct the `Dann` resource named in the log |
| `DANN-61003` | `CHANGE_NOT_HANDLED` | One change failed; the watch goes on | Read the cause; it is handled again at the next reconciliation |
| `DANN-61004` | `SETUP_FAILED` | First setup did not complete; retried at the next reconciliation | Read the cause and fix it |
| `DANN-61005` | `NO_IDENTITY` | Set up already, and the resource references no Instance Application's credentials | Reference the Secret holding the controller's Instance Application credentials |
| `DANN-61006` | `CREDENTIALS_NOT_KEPT` | The Secret for the new Instance Application's credentials could not be written; the secret is lost | Let the controller write it, then issue a new secret in the console and store it |
| `DANN-61007` | `SECRET_UNREADABLE` | A referenced Secret, or a key in it, is missing | Create it and let the controller read it |
| `DANN-61008` | `TOKEN_REFUSED` | The console issued no token for the controller's credentials | Check the credentials are current and the console is running |
| `DANN-61009` | `OBJECT_NOT_APPLIED` | The API server refused to create, change or remove an object | Usually a missing permission or an invalid object; read the refusal |
| `DANN-61010` | `TASK_WITHOUT_SCHEDULE` | A worker task is enabled with an empty schedule, so it has no CronJob | Give it a schedule or disable it |
| `DANN-61011` | `KEY_SWEEP_FAILED` | The `refresh-keys` run after first setup failed; nothing after it is rolled | Fix the cause and run `refresh-keys` again |
| `DANN-61012` | `INSTALLATION_STATUS_UNREADABLE` | The console's installation status could not be read | Check the console runs and is reachable |
| `DANN-61013` | `MIGRATIONS_FAILED` | Migrations ran and failed or left the schema not current; nothing else is rolled | Read the failure and the database state, fix, reconcile |
| `DANN-61014` | `STATUS_NOT_WRITTEN` | A `Dann` resource's `status` could not be written | Allow the controller to update the status |
| `DANN-61015` | `VERSION_UNREADABLE` | The console's version could not be read from `/actuator/info` | Check the console runs and `/actuator/info` is reachable |
| `DANN-61016` | `MIGRATIONS_NOT_RUN` | The console refused or could not be reached to run migrations | On `401`/`403` grant the controller's Instance Application `run-migration`; otherwise check the console |
| `DANN-61017` | `CREDENTIALS_NOT_ANSWERED` | Setup completed but no `client_id`/`client_secret` came back; the secret is lost | Issue the Instance Application labelled `dann-controller` a new secret and keep it in the Secret `<resource name>-instance-application` |

## Console: `DANN-620xx` (dann-console)

Answered in an error response's message and logged with their cause.

| Code | Constant | Meaning | Operator action |
| :--- | :--- | :--- | :--- |
| `DANN-62001` | `MIGRATION_STATUS_UNREADABLE` | The migration status could not be read; the console names the failure instead of offering setup or migrations | Check the console reaches its database |
| `DANN-62002` | `SETUP_STATE_UNREADABLE` | Whether first setup is done could not be read; setup creates nothing | Check the console reaches its database |
| `DANN-62003` | `WORKER_TASK_RUN_UNREADABLE` | A worker task's last run could not be read; that task shows `DOWN` with this code | Check the console reaches its database |
| `DANN-62004` | `SIGN_IN_UNDECIDED` | A console admin's sign-in could not be decided; answered `503`, never as a wrong password | Check the database; the admin signs in again once it answers |
| `DANN-62005` | `BREAK_GLASS_START_NOT_AUDITED` | The console started with break glass armed and could not audit it; the start goes on | Check the database and the audit configuration |
| `DANN-62006` | `FRONTEND_ERROR` | The console's frontend reported an error from the browser | Read the message and stack trace; the fault is in the frontend or what it was answered |
| `DANN-62007` | `MIGRATIONS_FAILED` | Pending migrations failed to run (during first setup the request is answered `500`) | Fix the cause, e.g. the database account's right to change the schema, and run them again |
| `DANN-62008` | `ANCHORED_USER_NOT_REMOVED` | A user anchored to a door being removed could not be removed | The log has the cause and the realm; remove the user once fixed |
| `DANN-62009` | `DATABASE_UNAVAILABLE` | No database connection was obtained; logged only, the caller gets a bare `500` | Check the database and `spring.r2dbc.pool.max-size` |

## Connector: `DANN-640xx` (dann-bankid-authentication, dann-ldap-authentication)

| Code | Constant | Meaning | Operator action |
| :--- | :--- | :--- | :--- |
| `DANN-64001` | `BANKID_UNREACHABLE` | BankID could not be reached in time; answered `503` with `Retry-After`, the door shows unavailable for that attempt | Check `DANN_BANKID_API_URL`, the relying-party and CA certificates for that environment, and BankID's status |
| `DANN-64002` | `BANKID_REFUSED` | BankID answered with an error or an incomplete answer; the ceremony ends, `FAILED` for most | The log names BankID's status and `errorCode`; refusals of every start usually mean the certificate does not match the API address |
| `DANN-64003` | `BANKID_CANCEL_FAILED` | Cancelling an order failed; the ceremony goes on as if it had not | Nothing unless it repeats |
| `DANN-64004` | `BANKID_COMPLETION_WITHOUT_NUMBER` | BankID completed without the national identity number; the ceremony ends `FAILED` | Report it to BankID with the time |
| `DANN-64005` | `ENVELOPE_DID_NOT_OPEN` | A sealed envelope did not open for its realm; the ceremony ends `FAILED` | Expected for ceremonies in flight when `DANN_BANKID_SEALING_KEY` changes; otherwise give every replica the same sealing key |
| `DANN-64006` | `CALLER_KEYS_UNREACHABLE` | A trusted realm's published keys could not be fetched, so no caller from it can be verified | Check `DANN_BANKID_CALLERS_REALMS_n_JWKSURI` / `DANN_LDAP_CALLERS_REALMS_n_JWKSURI` is reachable |
| `DANN-64007` | `LDAP_UNAVAILABLE` | The directory could not be reached or failed a bind or search; answered `503` with `Retry-After` | Check the directory server and that the bind account still binds |

## Events: `DANN-650xx` (dann-events)

None of these is a delivery outcome; a receiver never sees them.

| Code | Constant | Meaning | Operator action |
| :--- | :--- | :--- | :--- |
| `DANN-65001` | `PASS_FAILED` | A drain, delivery or retention pass failed as a whole; the next pass starts again | Check dann-events reaches its database |
| `DANN-65002` | `EVENT_NOT_DRAINED` | One event could not be turned into deliveries; it waits, the ones behind it drain | Correct or remove the subscription the cause names |
| `DANN-65003` | `DELIVERY_NOT_ATTEMPTED` | One delivery could not be attempted or recorded; it stays unsettled | A database fault clears with the database; a missing message is a defect to report |
| `DANN-65004` | `ADDRESS_NEVER_SENT_TO` | A delivery address is one DANN never sends to; settled unsent | Correct the subscription's or system's address in the console |

## Access: `DANN-660xx` (dann-access)

The caller receives a `500` and never the cause; a refusal of the caller's request is not one of these.

| Code | Constant | Meaning | Operator action |
| :--- | :--- | :--- | :--- |
| `DANN-66001` | `REQUEST_FAILED` | A request failed with an exception no refusal answered | The line carries the exception; if it names `DANN-90004`/`90005` see below, otherwise report it |
| `DANN-66002` | `DATABASE_UNAVAILABLE` | No database connection within `spring.r2dbc.pool.max-acquire-time`, or the database unreachable | Check the database and `spring.r2dbc.pool.max-size` |

## Gateway: `DANN-670xx` (dann-gateway)

| Code | Constant | Meaning | Operator action |
| :--- | :--- | :--- | :--- |
| `DANN-67001` | `DATABASE_UNAVAILABLE` | A request failed before it was proxied: no database connection; the caller gets `500` | Check the database and `spring.r2dbc.pool.max-size` |
| `DANN-67002` | `ROUTE_SYSTEM_NOT_IN_REALM` | A route names a system its realm does not hold, so every token presented at it is refused | Correct the route's system, or add the system to the realm |

## Licence: `DANN-700xx` (every service)

Most `70001`–`70006` codes end the same way: the **Free tier** applies (`client_credentials` + RS256
only). `/actuator/license` then shows `source: FILE` or `ENV` with Free flags. See the `dann-licensing` skill.

| Code | Constant | Meaning | Operator action |
| :--- | :--- | :--- | :--- |
| `DANN-70001` | `DECODE_STREAM_READ` | The licence could not be read | Re-install the licence as issued; the Free tier applies until then |
| `DANN-70002` | `DECODE_DATABIND` | The licence is not valid Base64, or its content does not fit this release | Re-copy it whole, unwrapped, on one line; if it still fails, ask DANN for a licence for this release |
| `DANN-70003` | `DECODE_IOEXCEPTION` | Reserved; not logged in this release | — |
| `DANN-70004` | `NO_LICENSE` | The licence decoded to nothing | Check the file or variable holds the whole licence |
| `DANN-70005` | `NO_LICENSE_KEY` | Reserved; not logged in this release | — |
| `DANN-70006` | `PROCESS_FAILURE` | Unexpected error reading the licence | Capture the log line; re-install, and contact DANN if it persists |
| `DANN-70007` | `FEATURE_NOT_LICENSED` | A licensed act was attempted without its flag. dann-access answers `403` with it in the body; dann-bankid-authentication refuses to start with it | Check `/actuator/license`; name the tier or add-on that adds it (table above) |
| `DANN-70008` | `BUILD_NEWER_THAN_LICENSE` | A valid licence covers an earlier release year than this build; the service refuses to start | Install this release year's licence, then move the image; or keep the previous year's image |
| `DANN-70009` | `SIGNATURE_REVERIFICATION_FAILED` | The licence is not valid; it is marked `TAMPERED` and the Free tier applies | Re-install the licence as issued and restart |

## Crypto: `DANN-800xx` (every service)

In this release only the licence-loading codes are logged. The token codes are carried internally; a rejected token is
diagnosed from the response and the audit trail's `denial_reason` (`SKILL.md`).

| Code | Constant | Meaning | Operator action |
| :--- | :--- | :--- | :--- |
| `DANN-80001`–`80008` | `NO_SUCH_ALGORITHM`, `INVALID_KEY_SPEC_EXCEPTION`, `NO_SUCH_PADDING`, `ILLEGAL_BLOCK_SIZE`, `BAD_PADDING`, `INVALID_KEY`, `INVALID_ALGORITHM_PARAMETER`, `SIGNATURE_EXCEPTION` | Reserved; not logged in this release | — |
| `DANN-80009` | `CRYPTO_INITIALIZATION_ERROR` | The licence could not be read | The licence is damaged, truncated, or not a DANN licence: re-install it as issued. the Free tier applies until then |
| `DANN-80010`–`80014`, `80017` | `JWT_EXPIRED`, `JWT_INVALID_SIGNATURE`, `JWT_MALFORMED`, `JWT_UNSUPPORTED`, `JWT_GENERIC_ERROR`, `JWT_INVALID` | Token validation reasons; not logged in this release | Read the audit trail's `denial_reason` instead |
| `DANN-80015` | `INVALID_KEY_ERROR` | The licence could not be read | Re-install the licence as issued |
| `DANN-80016` | `ALGORITHM_NOT_FOUND` | The licence could not be read on this image | Should not happen on a published image; report it |

## Sign-in: `DANN-84xxx` (shown to a person in a browser)

The sign-in error page shows a plain sentence, one of these codes and a request reference. The person cannot fix them;
find the detail in the logs and the audit trail by that reference.

| Code | Constant | Meaning | Operator action |
| :--- | :--- | :--- | :--- |
| `DANN-84001` | `INVALID_AUTHORIZATION_REQUEST` | The authorization request was malformed or unusable (missing or unsupported `response_type`, bad PKCE, …) | The application must send a valid request |
| `DANN-84002` | `UNKNOWN_CLIENT_OR_REDIRECT_URI` | The client, or its `redirect_uri`, is not registered | Register the client and its exact `redirect_uri`, or correct the request |
| `DANN-84003` | `NOT_LICENSED` | The flow or algorithm asked for is not licensed, **or the realm does not permit that flow** | Check `/actuator/license` (authorization code = Basic; hybrid, implicit = Business). If licensed, check the realm's permitted flows |
| `DANN-84004` | `REQUEST_OBJECT_NOT_SUPPORTED` | A request object (`request`/`request_uri`) was sent; DANN does not support them | Send plain parameters |
| `DANN-84005` | `UNKNOWN_REALM` | The realm in the URL does not exist | Correct the application's configured address |
| `DANN-84006` | `LOGIN_SESSION_EXPIRED` | The sign-in form was stale when it was submitted | The person starts again; nothing to do unless it recurs |
| `DANN-84007` | `UPSTREAM_IDP_UNAVAILABLE` | The upstream door is unknown, misconfigured or unreachable | Check the door's configuration and the provider's reachability. An upstream door also needs `openIdProxy` (Basic): without it the sign-in page does not offer the door |
| `DANN-84008` | `UPSTREAM_IDP_REJECTED` | The upstream provider's id_token is missing or failed validation | Check the door's issuer, keys and client credentials |
| `DANN-84010` | `LOGOUT_NOT_PERMITTED` | An application asked to end a presence without the `logout` permission, or without taking part in it | Grant `logout` if it should; otherwise the refusal is correct |
| `DANN-84011` | `AUTHENTICATION_NOT_COMPLETED` | The person agreed to authenticate and it did not complete | The person tries again |
| `DANN-84012` | `UNKNOWN_DOOR_ADDRESS` | A door address names no door of the realm, or a system with no start address | Correct the address, or give the system a start address |
| `DANN-84013` | `CONSENT_SCREEN_UNRENDERABLE` | A consent screen cannot be shown truthfully; the application is answered `server_error` | Give the application its system, or the capability its words and an enabled system |
| `DANN-84999` | `UNEXPECTED` | Anything unexpected on an interactive surface | Find the request by its reference; the cause is logged |

## Configuration: `DANN-900xx` (every service)

| Code | Constant | Meaning | Operator action |
| :--- | :--- | :--- | :--- |
| `DANN-90001` | `MISSING_ENCRYPTION_KEY` | Field-level encryption was switched on and there is no write key; or (WARN, running) the key file could not be re-read and the previous set is kept | Configure `DANN_ENCRYPT_KEY` or the key file. `STRICT` refuses to start; `LENIENT` writes plain text |
| `DANN-90002` | `UNLICENSED_FEATURE_CONFIGURED` | Field-level encryption was switched on and the licence lacks it | Business Advanced adds it; or set `DANN_ENCRYPT_MODE=DISABLED`. `STRICT` refuses to start; `LENIENT` writes plain text |
| `DANN-90003` | `UNKNOWN_ENCRYPTION_KEY` | A stored personal-data value was written under a key that is not loaded; the read is refused, never answered as clear text | **Ambiguous**: transient during a key promotion (wait for the reload), a **security alert** otherwise. Restore the key whose fingerprint is logged |
| `DANN-90004` | `REALM_HAS_NO_ISSUER` | A realm has no stored issuer, so nothing can be signed, advertised or verified for it | Set the realm's issuer in the console |
| `DANN-90005` | `REALM_HAS_NO_SIGNING_KEY` | A realm holds no signing key (removed, or the realm was made outside the console) | Create a signing key for the realm in the console |

## Audit: `DANN-910xx` (every service)

| Code | Constant | Meaning | Operator action |
| :--- | :--- | :--- | :--- |
| `DANN-91001` | `HOST_INFO_UNAVAILABLE` | The host's network addresses could not be read; entries are marked host unavailable | Check the container's network interfaces; the entries are otherwise complete |
| `DANN-91002` | `READ_NOT_AUDITED` | A read was delivered and its audit entry could not be written | Check the audit store's connection and that the schema is current |
| `DANN-91003` | `MASTER_KEY_FILE_UNREADABLE` | The audit master key file exists and could not be read; treated as absent | Check the file's permissions and the mount |
