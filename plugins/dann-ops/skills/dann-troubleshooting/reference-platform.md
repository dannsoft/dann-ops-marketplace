# DANN error codes: worker, controller, console, events, relay (`2027.0.x`)

`DANN-600xx`, `610xx`, `620xx`, `650xx`, `680xx`: the Java services. With the default `console-plain` appender their code is a field the line does not print; search the message text or set `DANN_LOGGING_APP_APPENDERS=console-otel`. Symptom-first guidance and the log-format trap are in `SKILL.md`.

## Scheduler: `DANN-600xx` (dann-worker)

| Code | Constant | Meaning | Operator action |
| :--- | :--- | :--- | :--- |
| `DANN-60001` | `TASK_FAILED` | A worker task failed. Under the `schedule` daemon the schedule survives and the task runs again at its next time; a one-shot run exits non-zero | Read the logged cause (the task is in `dann.scheduler.task`). A task that fails every run is usually the database or configuration: run it one-shot to see it directly |
| `DANN-60002` | `INVALID_SCHEDULE` | A `DANN_SCHEDULER_*` schedule cannot be used; the daemon refuses to start its scheduler | The log names the task and the reason: both `_CRON` and `_INTERVAL` set, a non-positive interval, an unknown zone, or an unparseable cron. DANN cron has **six** fields (`second minute hour day-of-month month day-of-week`); a five-field crontab line is refused. `DANN_SCHEDULER_REFRESH_KEYS_EXPIRATION` or `DANN_SCHEDULER_REFRESH_KEYS_ROTATION_THRESHOLD` set is refused too: a key has no expiry; set `DANN_SCHEDULER_REFRESH_KEYS_ROTATION_PERIOD` instead |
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
| `DANN-62008` | `ANCHORED_USER_NOT_REMOVED` | A user anchored to an identity source being removed could not be removed | The log has the cause and the realm; remove the user once fixed |
| `DANN-62009` | `DATABASE_UNAVAILABLE` | No database connection was obtained; logged only, the caller gets a bare `500` | Check the database and `DANN_DATABASE_CONNECTIONS` |
| `DANN-62010` | `PASSWORD_NOT_STORED_ANEW` | A console admin's password in an older hash format could not be stored in the current one; the sign-in goes on | Check the console may write `console_admin`; the next sign-in tries again |
| `DANN-62011` | `CLIENT_SECRET_NOT_STORED_ANEW` | An Instance Application's secret in an older format could not be stored in the current one; the token request goes on | Check the console may write `instance_application_secret` |
| `DANN-62012` | `INSTANCE_HAS_NO_ISSUER` | An Instance Application asked for an instance token and `DANN_INSTANCE_ISSUER` is not set; answered `500 server_error` | Set `DANN_INSTANCE_ISSUER` on the console |
| `DANN-62013` | `INSTANCE_HAS_NO_SIGNING_KEY` | An Instance Application asked for an instance token and the instance holds no key that may sign yet; answered `500 server_error` | Give the instance a signing key, or ask again once a new key's propagation window has passed |

## Events: `DANN-650xx` (dann-events)

None of these is a delivery outcome; a receiver never sees them.

| Code | Constant | Meaning | Operator action |
| :--- | :--- | :--- | :--- |
| `DANN-65001` | `PASS_FAILED` | A drain, delivery or retention pass failed as a whole; the next pass starts again | Check dann-events reaches its database |
| `DANN-65002` | `EVENT_NOT_DRAINED` | One event could not be turned into deliveries; it waits, the ones behind it drain | Correct or remove the subscription the cause names |
| `DANN-65003` | `DELIVERY_NOT_ATTEMPTED` | One delivery could not be attempted or recorded; it stays unsettled | A database fault clears with the database; a missing message is a defect to report |
| `DANN-65004` | `ADDRESS_NEVER_SENT_TO` | A delivery address is one DANN never sends to; settled unsent | Correct the subscription's or system's address in the console |
| `DANN-65005` | `ADDRESS_WITHOUT_TLS` | A subscriber address (a subscription's or an Instance Application's) is `http`, saved before such addresses were refused; settled unsent | Serve the receiver over TLS, change the address to `https` in the console, and redeliver what was missed |

## Relay: `DANN-680xx` (dann-webhook-email-relay)

Logged on the line that answers a delivery; the console's delivery log shows the same status and reason. Once the cause
is gone, redeliver the event from the console.

| Code | Constant | Meaning | Operator action |
| :--- | :--- | :--- | :--- |
| `DANN-68001` | `ISSUER_KEYS_UNREADABLE` | A trusted issuer's metadata or keys did not answer; the delivery is answered `503` | Check the relay reaches the address it is configured with |
| `DANN-68002` | `ISSUER_NOT_TRUSTED` | A message names an issuer under none of `DANN_RELAY_ADDRESSES`; answered `400 invalid_issuer` | Add the address the realms' issuers lie under (or `DANN_INSTANCE_ISSUER` for a console admin's mail); otherwise something else posts to the relay: publish its port to dann-events only |
| `DANN-68003` | `SIGNATURE_NOT_VERIFIED` | No key of the issuer verifies the message; answered `400 invalid_key` | Treat it as a forgery and find what can reach the relay's port |
| `DANN-68004` | `KIND_NOT_MAILED` | A verified message of a kind no mail is written for; answered `422` | Select only the kinds the relay writes mail for in its subscription |
| `DANN-68005` | `MESSAGE_NOT_MAILABLE` | The message cannot become a mail (an expired code, a channel that is not e-mail, no address); answered `422` | An expired code: the person asks for a new one. No e-mail address: give the person one |
| `DANN-68006` | `SENDER_NOT_WRITABLE` | `DANN_RELAY_MAIL_SENDER` is not an address a header holds; every delivery `500` | Set it to a plain address, then redeliver |
| `DANN-68007` | `MAIL_SERVER_UNREACHABLE` | No connection, no verified TLS session or no reply in time from the mail server; answered `503` | Check `DANN_RELAY_MAIL_HOST`, the port and the network |
| `DANN-68008` | `MAIL_SERVER_REFUSED` | The mail server refused the relay or the mail; answered `502` | The line before names the command and the server's reply; correct the credential or connection security, or have the server accept the sender's domain |
| `DANN-68009` | `MAIL_NOT_SENDABLE` | The written mail may not be sent; answered `500` | Report it as a defect, with the event's id |
