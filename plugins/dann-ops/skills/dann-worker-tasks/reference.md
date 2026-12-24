# DANN Worker tasks: reference (`2027.1.x`)

The tasks, their environment, and the two ways to schedule them (an external scheduler running one-shot tasks, or the
built-in `schedule` daemon). See `SKILL.md` for the licence and the traps.

## The tasks

The command is the container's **first argument**. "Audits" means an audit entry per removal, written only under the
Audit add-on (or Business Advanced); the task runs and removes either way.

| Command | Args | What it does | Audits | In the published recipes |
| :--- | :--- | :--- | :--- | :--- |
| `refresh-keys` | `[rotation-period=P28D]` | Gives each kind of key whose newest key is older than the rotation period a successor: every realm's encryption key and signing keys per algorithm, and the installation's own signing key. Keys have no expiry: as it rotates, it removes each replaced key once nothing can still need it | yes | on |
| `remove-expired-refresh-tokens` | — | Deletes expired refresh tokens and expired access-token revocation records | yes | on |
| `remove-expired-authorization-codes` | — | Deletes expired authorization codes | yes | on |
| `remove-expired-password-reset-codes` | — | Deletes expired password-reset codes | yes | on |
| `remove-expired-client-assertion-uses` | — | Deletes records of used `private_key_jwt` assertions that are no longer needed | no | on |
| `remove-expired-challenges` | — | Deletes expired sign-in-code challenges and password replacement codes, and records of sent codes that are no longer needed | yes | on |
| `remove-expired-login-records` | — | Deletes login records that are over: presences past their absolute lifetime, pending records never redeemed, and sign-in records no longer needed (the console's own sign-in included) | no | on |
| `remove-inactive-users` | — | Removes people anchored to an identity source other than DANN's own store who have not signed in through it for the realm's effective inactivity period (`USER_REMOVED`). A realm with no period loses nobody | yes | **off** |
| `finish-identity-source-removals` | — | Finishes an identity source removal that stopped part-way: its remaining people (`USER_REMOVED`), then the identity source. Fails the run while any stays incomplete | yes | on |
| `carry-out-erasure-requests` | — | Removes every person each pending erasure request names (`USER_REMOVED`), then deletes the request; one with a failed removal stays pending and the run fails. The trail records the kind of identifier and the subjects removed, never the identifier | yes | on |
| `remove-revoked-credentials-and-grants` | — | Deletes revoked credentials and revoked grants older than the realm's effective event retention, an application user's credentials included, and Instance Applications' revoked credentials older than the instance maximum. A failed deletion fails the run after the rest are done | yes | on |
| `remove-ungranted-national-identity-numbers` | — | Deletes stored national identity numbers of a kind no system in the realm is granted. The person stays; only the number goes. Logs a count per realm, never the person or the number | no | on |
| `check-system-drift` | — | Reads what every enabled protected system publishes about itself and **records** whether it still agrees with what DANN holds. Never applies a change; the console's realm overview reports the finding. Calls out to services DANN does not own; an unreachable one is left as it was | no | **off** |
| `migrate-field-encryption` | `[--reset] [--urgent]` | Rewrites field-encrypted personal data to what the worker's own licence and `DANN_ENCRYPT_*` settings would write (encrypt / decrypt / rotate). Idempotent and resumable. It also re-keys core secrets, event bodies and erasure requests (trap 6 of the `dann-field-encryption` skill) | — | **off** |
| `schedule` | — | **Daemon.** Runs the enabled tasks above on their schedules, in-process, until stopped. Configured by the `DANN_SCHEDULER_*` variables (below) | — | the Compose default |

`refresh-keys` takes one argument, the rotation period: an ISO-8601 duration (`P28D` = 28 days) or a whole number of
days (`28`). An unparseable or non-positive period fails the run, and so does a second argument (`refresh-keys P60D
P28D` is refused; write `refresh-keys P28D`).

The usage text also lists `revoke-client-brought-keys`. It serves only an installation carried over from an earlier
release; an installation set up on `2027.0.0` or later has no use for it. Never schedule it.

`migrate-field-encryption` flags:

- `--reset`: discard the checkpoints and re-scan every table from the start (e.g. to re-verify a completed pass).
- `--urgent`: **breach response**. Unthrottled and unbounded, so a *single* invocation finishes every
  table. **Exits non-zero if any value could not be migrated**, which is the gate
  on removing a compromised key. Not for routine rotation.

## Environment

| Variable | Tasks | Notes |
| :--- | :--- | :--- |
| `DANN_DATABASE_URL` / `DANN_DATABASE_USERNAME` / `DANN_DATABASE_PASSWORD` | all | The already-migrated schema (`postgresql://db:5432/dann`). The worker carries no migrations |
| `DANN_ENCRYPT_KEY` (or the key file) | all, above all `refresh-keys` | The **same** key the services use: the services cannot use realm keys made under another |
| `DANN_ENCRYPT_MODE` and the field-encryption keys | `migrate-field-encryption` | The same settings the services use; see `dann-field-encryption` |
| Licence file at `/run/secrets/dann-license-key` (or `DANN_LICENSE_KEY_FILE` / `DANN_LICENSE_KEY`) | all | The same licence as the services: audit entries need Audit, the field-encryption migration needs Business Advanced |
| Audit master key at `/run/secrets/dann-audit-master-key` | all | Optional, the same as the services |
| `DANN_SECURITY_MONITORING_TOKEN` | `schedule` | Its actuator on `8080`. A one-shot run serves nothing |
| `DANN_USERS_INACTIVITY_MAXIMUM` | `remove-inactive-users` | Instance maximum a realm's inactivity period is narrowed to; set the same on the console. Unset: no maximum |
| `DANN_EVENTS_RETENTION_MAXIMUM` | `remove-revoked-credentials-and-grants` | Instance maximum of event retention (default `P90D`); set the same on the console and `dann-events` |
| `DANN_LOGOUT_TOKEN_LIFETIME` | sweeps that end a presence | Back-channel logout token lifetime (default `PT60S`, at most two minutes); the same as access and console |
| `DANN_SCHEDULER_*` | `schedule` only | Ignored by the one-shot tasks; see below |

## Option A: an external scheduler (one-shot runs)

Multi-instance-safe: the external scheduler alone decides when a task runs. A run exits non-zero when its task failed.

**Kubernetes `CronJob`** (one per task):

```yaml
apiVersion: batch/v1
kind: CronJob
metadata: { name: dann-expire-refresh, labels: { dann.se/task: remove-expired-refresh-tokens } }
spec:
  schedule: "0 * * * *"                     # five-field crontab here: this is Kubernetes, not the daemon
  concurrencyPolicy: Forbid                 # never overlap a run with itself
  jobTemplate:
    spec:
      template:
        spec:
          restartPolicy: Never
          containers:
            - name: worker
              image: dannsoft/dann-worker:2027.1.0
              args: ["remove-expired-refresh-tokens"]
              envFrom: [{ secretRef: { name: dann-worker } }]   # DANN_DATABASE_*, DANN_ENCRYPT_KEY
              volumeMounts: [{ name: licence, mountPath: /run/secrets/dann-license-key, subPath: dann-license-key, readOnly: true }]
          volumes: [{ name: licence, secret: { secretName: dann-license-key } }]
```

The published cadences, written as five-field cron for an external scheduler (minute and hour are yours to move):

| Cadence | Tasks |
| :--- | :--- |
| `*/10 * * * *` | `remove-expired-authorization-codes`, `remove-expired-client-assertion-uses`, `remove-expired-password-reset-codes`, `remove-expired-challenges` |
| `0 * * * *` | `remove-expired-refresh-tokens`, `remove-expired-login-records`, `carry-out-erasure-requests` |
| `0 4 * * *` | `remove-inactive-users`, `finish-identity-source-removals`, `remove-revoked-credentials-and-grants`, `remove-ungranted-national-identity-numbers` |
| `0 3 1 * *` | `refresh-keys` (running it more often is cheap: it only rotates a kind of key whose newest key is older than the rotation period) |
| every 6 hours | `check-system-drift` |
| on demand | `migrate-field-encryption`, during a field-encryption change. It resumes from its checkpoint, so repeated bounded runs (`DANN_ENCRYPT_MIGRATION_MAX_BATCHES`) also drive a long pass |

Use `concurrencyPolicy: Forbid` (or the equivalent) so a task never overlaps **itself**. Different tasks may run at the
same time, and every task runs alongside live traffic.

## Option B: the built-in `schedule` daemon

```yaml
# A Deployment, NOT a CronJob. Exactly one replica, Recreate strategy: there is no distributed lock.
replicas: 1
strategy: { type: Recreate }
args: ["schedule"]
env:
  - { name: DANN_SCHEDULER_ENABLED, value: "true" }
  - { name: DANN_SCHEDULER_REFRESH_KEYS_ENABLED, value: "true" }
  - { name: DANN_SCHEDULER_REMOVE_EXPIRED_REFRESH_TOKENS_ENABLED, value: "true" }
  - { name: DANN_SCHEDULER_REMOVE_EXPIRED_AUTHORIZATION_CODES_ENABLED, value: "true" }
  # ... one per task
ports: [{ containerPort: 8080 }]          # actuator only: probes, and Prometheus with the monitoring token
livenessProbe:  { httpGet: { path: /actuator/health/liveness,  port: 8080 } }
readinessProbe: { httpGet: { path: /actuator/health/readiness, port: 8080 } }
```

Everything is **off by default** at both levels. `schedule` with nothing enabled starts, warns, and idles (exiting
would crash-loop a Deployment). The startup log prints one `Scheduled task with a …` line per scheduled task. On
`SIGTERM` the daemon stops starting runs, waits for the in-flight ones (30 s by default), and exits; a drain stopped
mid-pass resumes from its checkpoint on the next start.

### Default schedules

| Task | Kind | Default |
| :--- | :--- | :--- |
| `refresh-keys` | **cron** | `0 0 3 1 * *`: 03:00 on the 1st, monthly. With `rotation-period` `P28D`, a monthly pass rotates each key once per cycle. Tokens signed before a rotation keep verifying until they expire |
| `remove-expired-refresh-tokens` | fixed delay | `PT1H`, initial delay `PT30S` |
| `remove-expired-authorization-codes` | fixed delay | `PT10M`, initial delay `PT1M` |
| `remove-expired-password-reset-codes` | fixed delay | `PT10M`, initial delay `PT1M` |
| `remove-expired-client-assertion-uses` | fixed delay | `PT10M`, initial delay `PT1M` |
| `remove-expired-challenges` | fixed delay | `PT10M`, initial delay `PT1M` |
| `remove-expired-login-records` | fixed delay | `PT1H`, initial delay `PT5M` |
| `carry-out-erasure-requests` | fixed delay | `PT1H`, initial delay `PT5M` |
| `remove-inactive-users` | fixed delay | `P1D`, initial delay `PT5M` |
| `finish-identity-source-removals` | fixed delay | `P1D`, initial delay `PT5M` |
| `remove-revoked-credentials-and-grants` | fixed delay | `P1D`, initial delay `PT5M` |
| `remove-ungranted-national-identity-numbers` | fixed delay | `P1D`, initial delay `PT5M` |
| `check-system-drift` | fixed delay | `PT6H`, initial delay `PT5M` |
| `migrate-field-encryption` | **drain** | pass `PT10S`, idle `PT5M`, key soak `PT24H`. Runs until finished, then idles. **No cron or interval exists for it** |

### Configuration

A task's variable is `DANN_SCHEDULER_<TASK>_<FIELD>`, the task's name upper-cased with `_` for `-`
(`refresh-keys` → `DANN_SCHEDULER_REFRESH_KEYS_ENABLED`). A name under `DANN_SCHEDULER_` the worker does not read stops
its start.

| Variable | Type | Default | Meaning |
| :--- | :--- | :--- | :--- |
| `DANN_SCHEDULER_ENABLED` | boolean | `false` | Master switch. Off ⇒ start, warn, idle |
| `DANN_SCHEDULER_<TASK>_ENABLED` | boolean | `false` | Opt-in, per task |
| `DANN_SCHEDULER_<TASK>_INTERVAL` | Duration | see table | Fixed delay (end of one run → start of the next). **Mutually exclusive with `_CRON`** |
| `DANN_SCHEDULER_<TASK>_CRON` | String | `0 0 3 1 * *` (`refresh-keys`) | **Six-field cron**, seconds first, or a macro (`@daily`). **Mutually exclusive with `_INTERVAL`** |
| `DANN_SCHEDULER_<TASK>_ZONE` | zone | UTC, or `TZ` | Timezone the cron is evaluated in. Ignored without `_CRON` |
| `DANN_SCHEDULER_<TASK>_INITIAL_DELAY` | Duration | see table | Delay before the first run. Ignored with `_CRON` |
| `DANN_SCHEDULER_REFRESH_KEYS_ROTATION_PERIOD` | Duration | `P28D` | A kind of key gets a successor once its newest key is older than this. `DANN_SCHEDULER_REFRESH_KEYS_EXPIRATION` and `…_ROTATION_THRESHOLD` stop the start |
| `DANN_SCHEDULER_MIGRATE_FIELD_ENCRYPTION_PASS_INTERVAL` | Duration | `PT10S` | Delay between passes **while work remains** |
| `DANN_SCHEDULER_MIGRATE_FIELD_ENCRYPTION_IDLE_INTERVAL` | Duration | `PT5M` | Re-check cadence once complete: this is what re-arms the drain after a hot-reloaded key rotation, with no restart |
| `DANN_SCHEDULER_MIGRATE_FIELD_ENCRYPTION_KEY_MIN_AGE` | Duration | `PT24H` | **Key soak**: the daemon re-encrypts nothing onto a write key younger than this. `PT0S` disables. Never applied by the one-shot command |
| `DANN_SCHEDULER_MIGRATE_FIELD_ENCRYPTION_RESET` | boolean | `false` | Discard checkpoints **once at startup**, then drain |
| `DANN_SCHEDULER_THREADS` | int | `2` | Scheduler threads. Not 1: the drain can hold a thread for a long time and would stall the cleanups |
| `DANN_SCHEDULER_SHUTDOWN_TIMEOUT` | Duration | `30s` | In-flight window on `SIGTERM` |
| `DANN_SCHEDULER_RUN_TIMEOUT` | Duration | `PT30M` | The longest one run of a task may take. A run past it is cancelled and recorded as failed (`DANN-60006`); the task runs again at its next time |

### Cron syntax: six fields, not five

`second minute hour day-of-month month day-of-week`. `0 0 3 * * SUN` = 03:00 every Sunday. Macros `@hourly`,
`@daily`, `@weekly`, `@monthly`, `@yearly` work; there is no year field. **A five-field crontab expression is rejected
at startup**, deliberately: the alternative is a daemon that starts happily and never fires.

`_ZONE` defaults to UTC (or the `TZ` override). Set it when the window is a *local* wall-clock time that must survive
daylight saving: `DANN_SCHEDULER_REFRESH_KEYS_ZONE=Europe/Stockholm` with
`DANN_SCHEDULER_REFRESH_KEYS_CRON=0 0 3 * * SUN` fires at 03:00 Stockholm time year-round.

### Failure behaviour

A failed task (`DANN-60001`) runs again at its next time and never stops the others; a one-shot run exits non-zero.
An invalid schedule (`DANN-60002`) stops the daemon's start. A run past `DANN_SCHEDULER_RUN_TIMEOUT` (`DANN-60006`)
is cancelled and recorded as failed. Every `DANN-600xx` code, with its meaning and what to do:
<https://dann.se/docs/error-codes#dann-worker>.

A `TZ` that names no zone stops the start, as on every service.

The console's `workerTasks` status shows each task's `started_at`, `finished_at`, `outcome` and, on failure,
`error_code`. A start with no finish is a run in progress, or one that died.
