# DANN Worker tasks: reference (`2026.0.x`)

The tasks, their environment, and the two ways to schedule them (an external scheduler running one-shot tasks, or the
built-in `schedule` daemon). See `SKILL.md` for the licence and the traps.

## The tasks

The command is the container's **first argument**. "Audits" means an audit entry per removal, written only under the
Audit add-on (or Business Advanced); the task runs and removes either way.

| Command | Args | What it does | Audits | In the published recipes |
| :--- | :--- | :--- | :--- | :--- |
| `refresh-keys` | `[expiration=P60D] [rotation-threshold=P28D]` | Rotates keys within `rotation-threshold` of expiry, minting new ones valid for `expiration`: every realm's signing keys (of the realm's algorithm) and encryption key, and the installation's own signing key. Old keys stay valid until they expire | yes | on |
| `remove-expired-refresh-tokens` | — | Deletes expired refresh tokens and expired access-token revocation records | yes | on |
| `remove-expired-authorization-codes` | — | Deletes expired authorization codes | yes | on |
| `remove-expired-password-reset-codes` | — | Deletes expired password-reset codes | yes | on |
| `remove-expired-client-assertion-uses` | — | Deletes expired records of `private_key_jwt` assertions | no | on |
| `remove-expired-challenges` | — | Deletes expired sign-in-code challenges and password replacement codes | yes | on |
| `remove-expired-login-records` | — | Deletes login records that are over: presences past their absolute lifetime and pending records never redeemed (the console's own sign-in included) | no | on |
| `remove-inactive-users` | — | Removes people anchored to a door other than DANN's own store who have not signed in through it for the realm's effective inactivity period (`USER_REMOVED`). A realm with no period loses nobody | yes | **off** |
| `finish-identity-source-removals` | — | Finishes a door removal that stopped part-way: its remaining people (`USER_REMOVED`), then the door. Fails the run while any stays incomplete | yes | on |
| `carry-out-erasure-requests` | — | Removes every person each pending erasure request names (`USER_REMOVED`), then deletes the request; one with a failed removal stays pending and the run fails. The trail records the kind of identifier and the subjects removed, never the identifier | yes | on |
| `remove-revoked-credentials-and-grants` | — | Deletes revoked credentials and revoked grants older than the realm's effective event retention, and console admins' revoked credentials older than the instance maximum. An application's credentials are left in place | yes | on |
| `remove-ungranted-national-identity-numbers` | — | Deletes stored national identity numbers of a kind no system in the realm is granted. The person stays; only the number goes. Logs a count per realm, never the person or the number | no | on |
| `check-system-drift` | — | Reads what every enabled protected system publishes about itself and **records** whether it still agrees with what DANN holds. Never applies a change; the console's realm overview reports the finding. Calls out to services DANN does not own; an unreachable one is left as it was | no | **off** |
| `migrate-field-encryption` | `[--reset] [--urgent]` | Rewrites field-encrypted personal data to what the worker's own licence and `dann.encrypt.*` settings would write (encrypt / decrypt / rotate). Idempotent and resumable. A build after `2026.0.4` also re-keys core secrets, event bodies and erasure requests (trap 6 of the `dann-field-encryption` skill) | — | **off** |
| `schedule` | — | **Daemon.** Runs the enabled tasks above on their schedules, in-process, until stopped. Configured under `dann.scheduler.*` (below) | — | the Compose default |

`refresh-keys` arguments are ISO-8601 durations (`P60D` = 60 days). `rotation-threshold` also accepts a plain number of
days (`14`); an unparseable threshold falls back to `P28D` with a warning, so a typo silently uses the default. An
unparseable `expiration` fails the run.

`migrate-field-encryption` flags:

- `--reset`: discard the checkpoints and re-scan every table from the start (e.g. to re-verify a completed pass).
- `--urgent`: **breach response**. The throttle, the adaptive back-off and the batch limit are off, so a *single*
  invocation drains every table to completion. **Exits non-zero if any value could not be migrated**, which is the gate
  on removing a compromised key. Not for routine rotation.

## Environment

| Variable | Tasks | Notes |
| :--- | :--- | :--- |
| `SPRING_R2DBC_URL` / `SPRING_R2DBC_USERNAME` / `SPRING_R2DBC_PASSWORD` | all | The already-migrated schema, over R2DBC. The worker carries no migrations |
| `DANN_ENCRYPT_KEY` (or the key file) | all, above all `refresh-keys` | The **same** at-rest key the services use |
| `DANN_ENCRYPT_MODE` and the field-encryption keys | `migrate-field-encryption` | The same settings the services use; see `dann-field-encryption` |
| Licence file at `/run/secrets/dann-license-key` (or `DANN_LICENSE_KEY_FILE` / `DANN_LICENSE_KEY`) | all | The same licence as the services: audit entries need Audit, the field-encryption migration needs Business Advanced |
| Audit master key at `/run/secrets/dann-audit-master-key` | all | Optional, the same as the services |
| `DANN_SECURITY_MONITORING_TOKEN` | `schedule` | Its actuator on `8080`. A one-shot run serves nothing |
| `DANN_USERS_INACTIVITY_MAXIMUM` | `remove-inactive-users` | Instance maximum a realm's inactivity period is narrowed to; set the same on the console. Unset: no maximum |
| `DANN_EVENTS_RETENTION_MAXIMUM` | `remove-revoked-credentials-and-grants` | Instance maximum of event retention (default `P90D`); set the same on the console and `dann-events` |
| `DANN_LOGOUTTOKEN_LIFETIME` | sweeps that end a presence | Back-channel logout token lifetime (default `PT60S`, at most two minutes); the same as access and console |
| `DANN_SCHEDULER_*` | `schedule` only | Ignored by the one-shot tasks; see below |

## Option A: an external scheduler (one-shot runs)

Multi-instance-safe: the external scheduler alone decides when a task runs. A run exits non-zero when its task failed.

**Kubernetes `CronJob`** (one per task):

```yaml
apiVersion: batch/v1
kind: CronJob
metadata: { name: dann-remove-expired-refresh-tokens }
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
              image: dannsoft/dann-worker:2026.0.4
              args: ["remove-expired-refresh-tokens"]
              envFrom: [{ secretRef: { name: dann-worker } }]   # SPRING_R2DBC_*, DANN_ENCRYPT_KEY
              volumeMounts: [{ name: licence, mountPath: /run/secrets/dann-license-key, subPath: dann-license-key, readOnly: true }]
          volumes: [{ name: licence, secret: { secretName: dann-license-key } }]
```

The published cadences, written as five-field cron for an external scheduler (minute and hour are yours to move):

| Cadence | Tasks |
| :--- | :--- |
| `*/10 * * * *` | `remove-expired-authorization-codes`, `remove-expired-client-assertion-uses`, `remove-expired-password-reset-codes`, `remove-expired-challenges` |
| `0 * * * *` | `remove-expired-refresh-tokens`, `remove-expired-login-records`, `carry-out-erasure-requests` |
| `0 4 * * *` | `remove-inactive-users`, `finish-identity-source-removals`, `remove-revoked-credentials-and-grants`, `remove-ungranted-national-identity-numbers` |
| `0 3 1 * *` | `refresh-keys` (running it more often is cheap: it only rotates keys nearing expiry) |
| every 6 hours | `check-system-drift` |
| on demand | `migrate-field-encryption`, during a field-encryption change. It resumes from its checkpoint, so repeated bounded runs (`DANN_ENCRYPT_MIGRATION_MAXBATCHES`) also drive a long pass |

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
  - { name: DANN_SCHEDULER_REFRESHKEYS_ENABLED, value: "true" }
  - { name: DANN_SCHEDULER_REMOVEEXPIREDREFRESHTOKENS_ENABLED, value: "true" }
  - { name: DANN_SCHEDULER_REMOVEEXPIREDAUTHORIZATIONCODES_ENABLED, value: "true" }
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
| `refresh-keys` | **cron** | `0 0 3 1 * *`: 03:00 on the 1st, monthly. With `rotation-threshold` `P28D`, a monthly pass rotates each key once per cycle, and `expiration` `P60D` keeps the previous key verifiable past the changeover |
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

Env-var form = the property upper-cased with `.` replaced by `_` and `-` removed
(`dann.scheduler.refresh-keys.enabled` → `DANN_SCHEDULER_REFRESHKEYS_ENABLED`).

| Property | Type | Default | Meaning |
| :--- | :--- | :--- | :--- |
| `dann.scheduler.enabled` | boolean | `false` | Master switch. Off ⇒ start, warn, idle |
| `dann.scheduler.<task>.enabled` | boolean | `false` | Opt-in, per task |
| `dann.scheduler.<task>.interval` | Duration | see table | Fixed delay (end of one run → start of the next). **Mutually exclusive with `cron`** |
| `dann.scheduler.<task>.cron` | String | `0 0 3 1 * *` (`refresh-keys`) | **Spring six-field cron** or a macro (`@daily`). **Mutually exclusive with `interval`** |
| `dann.scheduler.<task>.zone` | ZoneId | UTC, or `TZ` | Timezone the cron is evaluated in. Ignored without `cron` |
| `dann.scheduler.<task>.initial-delay` | Duration | see table | Delay before the first run. Ignored with `cron` |
| `dann.scheduler.refresh-keys.expiration` | Duration | `P60D` | As the one-shot argument |
| `dann.scheduler.refresh-keys.rotation-threshold` | Duration | `P28D` | As the one-shot argument |
| `dann.scheduler.migrate-field-encryption.pass-interval` | Duration | `PT10S` | Delay between passes **while work remains** |
| `dann.scheduler.migrate-field-encryption.idle-interval` | Duration | `PT5M` | Re-check cadence once complete: this is what re-arms the drain after a hot-reloaded key rotation, with no restart |
| `dann.scheduler.migrate-field-encryption.key-min-age` | Duration | `PT24H` | **Key soak**: the daemon re-encrypts nothing onto a write key younger than this. `PT0S` disables. Never applied by the one-shot command |
| `dann.scheduler.migrate-field-encryption.reset` | boolean | `false` | Discard checkpoints **once at startup**, then drain |
| `spring.task.scheduling.pool.size` | int | `2` | Scheduler threads. Not 1: the drain can hold a thread for a long time and would stall the cleanups |
| `spring.task.scheduling.shutdown.await-termination-period` | Duration | `30s` | In-flight window on `SIGTERM` |

### Cron syntax: six fields, not five

`second minute hour day-of-month month day-of-week`. `0 0 3 * * SUN` = 03:00 every Sunday. Macros `@hourly`,
`@daily`, `@weekly`, `@monthly`, `@yearly` work; there is no year field. **A five-field crontab expression is rejected
at startup**, deliberately: the alternative is a daemon that starts happily and never fires.

`zone` defaults to UTC (or the `TZ` override). Set it when the window is a *local* wall-clock time that must survive
daylight saving: `zone: Europe/Stockholm` with `cron: "0 0 3 * * SUN"` fires at 03:00 Stockholm time year-round.

### Failure behaviour

| Code | Means |
| :--- | :--- |
| `DANN-60001` | A task failed. In the daemon the schedule survives: it runs again at its next time, and a failing task never stops the others. A one-shot run exits non-zero |
| `DANN-60002` | An invalid schedule (bad cron, unknown zone, both `cron` and `interval`, a non-positive drain interval): the daemon refuses to start |
| `DANN-60003` | A run could not be recorded for the console's installation status; the task itself ran |
| `DANN-60004` | The `TZ` variable names no known zone; the worker falls back to UTC |

The console's `workerTasks` status shows each task's `started_at`, `finished_at`, `outcome` and, on failure,
`error_code`. A start with no finish is a run in progress, or one that died.
