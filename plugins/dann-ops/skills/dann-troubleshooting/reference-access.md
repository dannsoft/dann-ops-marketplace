# DANN error codes: dann-access (`2027.0.x`)

`DANN-660xx`, `720xx` (some also logged by dann-gateway and the connectors) and the sign-in page's `84xxx`. Symptom-first guidance and the log-format trap are in `SKILL.md`.

## Access: `DANN-660xx` (dann-access)

`66001` and `66002` answer the caller `500` and never the cause; a refusal of the caller's request is not one of these.

| Code | Constant | Meaning | Operator action |
| :--- | :--- | :--- | :--- |
| `DANN-66001` | `REQUEST_FAILED` | A request failed for a fault no refusal answered | The line carries the cause; it is a defect to report |
| `DANN-66002` | `DATABASE_UNAVAILABLE` | No database connection within `DANN_DATABASE_WAIT_FOR_CONNECTION`, or the database unreachable | Check the database and `DANN_DATABASE_CONNECTIONS` |
| `DANN-66003` | `FORWARDED_ADDRESS_UNUSABLE` | A `Forwarded` or `X-Forwarded-For` header names no usable address; a ceremony is given the proxy's address. Not a `500`: the request goes on | Make the proxy in front of dann-access overwrite the header with the address it received the request from |
| `DANN-66005` | `AUDIT_DISABLED` | `DANN_AUDIT_ENABLED` is `false` while the licence grants the audit trail; a warning at start, logged by every service | Set `DANN_AUDIT_ENABLED=true` unless this deployment is meant to keep no audit trail |

## Access service: `DANN-720xx` (dann-access; some also dann-gateway and the connectors)

Conditions with no other published code. A configuration error is printed once at start, naming the variable but never
its value, and the service does not start.

| Code | Constant | Meaning | Operator action |
| :--- | :--- | :--- | :--- |
| `DANN-72001` | `CONFIGURATION_MISSING` | A setting the service cannot start without is not set | Set the variable the line names |
| `DANN-72002` | `CONFIGURATION_INVALID` | A value the service cannot use, or a variable it does not read | Correct it to the form the line names, or unset it |
| `DANN-72003` | `LISTEN_FAILED` | `DANN_SERVER_PORT` or `DANN_MANAGEMENT_PORT` could not be listened at, or a connection not accepted | Check the port is free and the process may open files |
| `DANN-72004` | `PROBE_FAILED` | `probe liveness` / `probe readiness` did not get `200`; the command exits 1 | Read the service's log: at start, the database not yet answering or the audit trail not yet running |
| `DANN-72005` | `METHOD_NOT_ALLOWED` | A probe or the metrics asked for with a method other than `GET`/`HEAD`; `405` | Use `GET` |
| `DANN-72006` | `PATH_UNKNOWN` | A path the service does not serve, a realm segment that cannot be a realm id among them; `404` | Check the address and its realm id. A feature the licence lacks is answered the same way (see `SKILL.md` § Licence) |
| `DANN-72007` | `MONITORING_TOKEN_REFUSED` | `/actuator/prometheus` without the monitoring token; `401` | Send `DANN_SECURITY_MONITORING_TOKEN` as the bearer token |
| `DANN-72008` | `REQUEST_BODY_TOO_LARGE` | A request body over the most the service reads; `413` | Send the form alone |
| `DANN-72009` | `REQUEST_BODY_TIMED_OUT` | A request body did not arrive in time; `408` | Check the client and the network |
| `DANN-72010` | `DATABASE_TLS_UNAVAILABLE` | `DANN_DATABASE_TLS=on` and no certificate to trust, or an `oracle://` URL | Point `DANN_DATABASE_TLS_CA_CERTIFICATES` at the database's CA; for Oracle set `DANN_DATABASE_TLS=off` |
| `DANN-72011` | `SIGN_IN_NOT_SERVED` | A sign-in step or page this service does not draw; `501` | Route `/realms/{realm}/authorize` and its sub-paths to dann-access |
| `DANN-72020` | `AUDIT_KEY_UNAVAILABLE` | The audit trail could not be started; the service does not start | Check the host's random source |
| `DANN-72021` | `AUDIT_NOT_WRITTEN` | An audit appender could not start or write | Check the directory of `DANN_LOGGING_FILE_PATH` / `DANN_LOGGING_FILE_OTEL_PATH`, or the OTLP logs endpoint |
| `DANN-72022` | `AUDIT_HOST_UNAVAILABLE` | The host's addresses could not be read; entries are marked host unavailable | Check the container's network interfaces |
| `DANN-72023` | `AUDIT_MASTER_KEY_FILE_UNREADABLE` | The audit master key file exists and could not be read | Check the file's permissions |
| `DANN-72024` | `AUDIT_MASTER_KEY_ABSENT` | The audit trail is on and no audit master key is configured; the trail's origin cannot be proven | Mount it at `/run/secrets/dann-audit-master-key` or set `DANN_AUDIT_MASTER_KEY`, the same value in every service |
| `DANN-72025` | `AUDIT_EXPORT_FAILED` | The `otel` audit appender could not export a batch | Check the collector; keep a console or file appender beside `otel` |
| `DANN-72026` | `AUDIT_STOPPED` | The audit trail stopped; a request whose answer depends on its entry is answered `503` | Restart the service; read the `72021` line before it |
| `DANN-72030` | `ENCRYPTION_KEY_INVALID` | `DANN_ENCRYPT_KEY` or a `DANN_ENCRYPT_*_SECRET` is not base64 of 32 bytes; the service does not start | Set the key exactly as the other services are given it |
| `DANN-72031` | `ENCRYPTION_KEY_FILE_REJECTED` | The `DANN_ENCRYPT_KEY_FILE` is not valid; the keys already loaded stay | Correct the file; it is picked up without a restart |
| `DANN-72050`–`72054`, `72081` | `TRACE_EXPORT_FAILED`, `LOG_EXPORT_FAILED`, `LOG_NOT_WRITTEN`, `ACCESS_NOT_WRITTEN`, `ACCESS_EXPORT_FAILED`, `METRICS_EXPORT_FAILED` | Spans, log lines, access entries or metrics could not be exported or written | Check `DANN_OTLP_TRACES_ENDPOINT`, `DANN_OTLP_LOGS_ENDPOINT`, `DANN_OTLP_METRICS_ENDPOINT`, or the log directory |
| `DANN-72060` | `READ_CACHE_FULL` | The read cache is full for one kind of answer | Raise `DANN_AUTHENTICATION_READ_CACHE_MAX_ENTRIES` if it repeats |
| `DANN-72063` | `GATE_SHUT` | A system demands a strength the realm's acr policy has no rule for; refused `invalid_grant` | Add a rule for the strength to the realm's acr policy, or change the system's least strength |
| `DANN-72064` | `REALMS_NOT_READ` | The realms' ids could not be read again; a realm made since answers not found until a read succeeds | Check the database |
| `DANN-72065` | `FAILURE_NOT_COUNTED` | A failed sign-in could not be counted; the refusal stands | Check the database |
| `DANN-72066` | `CODE_REPLAYED` | An authorization code already spent was presented again; refused `invalid_grant`, its chain ended and its access tokens revoked | Read the audit trail for the client; a stolen code is the likely cause |
| `DANN-72067` | `REFRESH_TOKEN_OTHER_CLIENT` | A refresh token presented by another client than its own; refused `invalid_grant` | Read the audit trail; a refresh token that left its client is the likely cause |
| `DANN-72072` | `LOGOUT_HINT_UNATTRIBUTED` | An `id_token_hint` at logout did not attribute the request; the person is asked to confirm | None for the person; an application that keeps sending such hints sends a wrong or old token |
| `DANN-72078` | `FEDERATED_LOGIN_STOPPED` | An upstream identity source's callback was refused: a system demands a strength the realm or the identity source's mapping does not meet | Give the realm a rule for the strength, map the provider's level to one that meets it, or change the system's least strength |
| `DANN-72080` | `CEREMONY_CANCELLATION_FAILED` | A connector did not take a ceremony's cancellation; the sign-in goes on | Check the connector answers `/v1/ceremony/cancel` |
| `DANN-72071`, `72073`, `72075`–`72077`, `72079` | `UPSTREAM_BREAKER_CLOSED`, `PRESENCE_ENDED_BY_PERSON`, `UPSTREAM_LOGIN_BEGUN`, `UPSTREAM_PERSON_VOUCHED`, `UPSTREAM_SIGN_IN_RESUMED`, `UPSTREAM_TRIAL_BEGUN` | Information lines | Nothing |

## Sign-in: `DANN-84xxx` (shown to a person in a browser)

The sign-in error page shows a plain sentence, one of these codes and a request reference. The person cannot fix them;
find the detail in the logs and the audit trail by that reference. `84015`, `84016` and `84018` are logged only.

| Code | Constant | Meaning | Operator action |
| :--- | :--- | :--- | :--- |
| `DANN-84001` | `INVALID_AUTHORIZATION_REQUEST` | The authorization request was malformed or unusable (missing or unsupported `response_type`, bad PKCE, …) | The application must send a valid request |
| `DANN-84002` | `UNKNOWN_CLIENT_OR_REDIRECT_URI` | The client, or its `redirect_uri`, is not registered | Register the client and its exact `redirect_uri`, or correct the request |
| `DANN-84003` | `NOT_LICENSED` | The flow or algorithm asked for is not licensed, **or the realm does not permit that flow** | Check `/actuator/license` (authorization code = Basic; hybrid, implicit = Business). If licensed, check the realm's permitted flows |
| `DANN-84005` | `UNKNOWN_REALM` | The realm in the URL does not exist | Correct the application's configured address |
| `DANN-84006` | `LOGIN_SESSION_EXPIRED` | The sign-in form was stale when it was submitted | The person starts again; nothing to do unless it recurs |
| `DANN-84007` | `UPSTREAM_IDP_UNAVAILABLE` | The upstream identity source is unknown, misconfigured or unreachable | Check the identity source's configuration and the provider's reachability. An upstream identity source also needs `openIdProxy` (Basic): without it the sign-in page does not offer the identity source |
| `DANN-84008` | `UPSTREAM_IDP_REJECTED` | The upstream provider's id_token is missing or failed validation | Check the identity source's issuer, keys and client credentials |
| `DANN-84010` | `LOGOUT_NOT_PERMITTED` | An application asked to end a presence without the `logout` permission, or without taking part in it | Grant `logout` if it should; otherwise the refusal is correct |
| `DANN-84011` | `AUTHENTICATION_NOT_COMPLETED` | The person agreed to authenticate and it did not complete | The person tries again |
| `DANN-84012` | `UNKNOWN_IDENTITY_SOURCE_ADDRESS` | An identity source address names no identity source of the realm, or a system with no start address | Correct the address, or give the system a start address |
| `DANN-84013` | `CONSENT_SCREEN_UNRENDERABLE` | A consent screen cannot be shown truthfully; the application is answered `server_error` | Give the application its system, or the capability its words and an enabled system |
| `DANN-84014` | `PASSKEY_REFUSED` | A passkey ceremony failed one of WebAuthn's relying-party steps; the sign-in is refused | The audit entry's `event.reason` names the step. A signature counter that did not increase means a cloned authenticator or a synced passkey with a stale count: the person registers the passkey again |
| `DANN-84015` | `PASSWORD_NOT_STORED_ANEW` | A person's password in an older hash format could not be stored in the current one; logged only, the sign-in goes on | Check dann-access may write `credential`; the next sign-in tries again |
| `DANN-84016` | `UPSTREAM_BREAKER_OPEN` | An upstream a realm depends on (a connector, an upstream identity source's provider) went unanswered five times in a row (`DANN_UPSTREAM_CIRCUIT_BREAKER_FAILURES`) and its breaker opened: requests that need it are answered unavailable at once for the open time (`DANN_UPSTREAM_CIRCUIT_BREAKER_OPEN_FOR`, 30 s). Logged once; its closing is `DANN-72071` | Check that the upstream named in the line is up and reachable from dann-access; the line carries the realm and the last failure's cause |
| `DANN-84018` | `CLIENT_SECRET_NOT_STORED_ANEW` | A client secret in an older format could not be stored in the current one; logged only, the request goes on | Check dann-access may write `credential` |
| `DANN-84999` | `UNEXPECTED` | Anything unexpected on an interactive surface | Find the request by its reference; the cause is logged |
