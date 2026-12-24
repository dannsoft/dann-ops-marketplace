---
name: dann-worker-tasks
description: 'Run and schedule dann-worker maintenance: refresh-keys, expiry cleanups, retention and erasure sweeps, check-system-drift, migrate-field-encryption, as one-shot runs or the single-instance schedule daemon. Use when a worker run did nothing or failed. Triggers: "refresh-keys", "DANN_SCHEDULER", "worker cron job", "workerTasks DOWN".'
---

# DANN Worker tasks

Applies to DANN `2027.1.x`. `dann-worker` (image `dannsoft/dann-worker`) runs the maintenance the other services leave
to it. Its version is its image tag; stop if it is outside `2027.1.x`; for a `2027.0.x` service use this
plugin's release `2027.0.0`. A one-shot run serves nothing; the `schedule`
daemon serves only its actuator.

Two modes, chosen by the container's first argument:

- **One-shot**: `dann-worker <task>` runs one task and exits, non-zero when it failed. Driven by an external scheduler
  (Kubernetes `CronJob`, host cron). Safe from any number of schedulers.
- **Daemon**: `dann-worker schedule` runs the enabled tasks on their schedules until stopped, actuator on `8080`.
  **Exactly one instance** (trap 2).

Every run is recorded; the console's installation status (`/actuator/health/installation`, contributor `workerTasks`)
shows each task's last run, and that is where a failed or missing run shows.

## Licence

The worker runs on every tier and no task is refused for want of a licence. But:

- **Audit entries need the Audit add-on** (or Business Advanced). Without it the sweeps still run and remove,
  and write no audit entry.
- **`migrate-field-encryption` rewrites values to what the worker's own licence and mode would write.** Without
  field-level encryption (Business Advanced), in `LENIENT` or `DISABLED`, that is **plain text**: the pass decrypts
  personal data. In `STRICT` the worker refuses to start (`DANN-90002`). Prefer `STRICT`.

Give the worker the same licence as every other service (a build newer than its licence's year refuses to start,
`DANN-70008`). Only the `schedule` daemon serves `/actuator/license`; with one-shot runs, check on
dann-access or dann-console. For what adds a missing
flag, follow `dann-licensing`.

## The traps

1. **Pick a mode per task, not both.** A daemon and a `CronJob` for the same task fire it twice.
2. **`schedule` is single instance; there is no distributed lock.** Two daemons double-fire every task, also during a
   rolling deployment: `replicas: 1` with a Recreate strategy, or one-shot runs. Nothing detects a second daemon.
3. **The scheduler is off by default.** `schedule` with no configuration starts, warns and idles. It needs
   `DANN_SCHEDULER_ENABLED=true` **and** each task's `DANN_SCHEDULER_<TASK>_ENABLED=true` (name upper-cased, `-` as
   `_`). The startup log has one `Scheduled task with a …` line per scheduled task.
4. **Give the worker the same `DANN_ENCRYPT_KEY` as the services.** A different key, or none, makes
   keys the services cannot use (token-signing failures far from the worker). Same for the `DANN_ENCRYPT_*` field-encryption settings.
5. **The worker never creates the schema.** The console migrates. Before first setup every sweep fails; on an upgrade,
   move the worker only after the console's migrations have run.
6. **Run `refresh-keys` once right after first setup.** It gives the installation its own signing key and every realm
   its keys; the daemon's default is monthly (1st, 03:00).
7. **Some sweeps remove people or personal data, by design**, on the realm's own rules: `remove-inactive-users`,
   `carry-out-erasure-requests`, `remove-revoked-credentials-and-grants`,
   `remove-ungranted-national-identity-numbers`. A realm with no inactivity period loses nobody.
   `remove-inactive-users` and `check-system-drift` are off in the published recipes until turned on.
   `migrate-field-encryption` rewrites bulk data: follow `dann-field-encryption` (back up, keep old keys, verify).

## One-shot

```bash
docker run --rm \
  -e DANN_DATABASE_URL=postgresql://db:5432/dann \
  -e DANN_DATABASE_USERNAME=dann -e DANN_DATABASE_PASSWORD=secret \
  -e DANN_ENCRYPT_KEY="$DANN_ENCRYPT_KEY" \
  -v "$PWD/secrets/dann-license-key:/run/secrets/dann-license-key:ro" \
  dannsoft/dann-worker:2027.1.0 refresh-keys
```

- `refresh-keys [rotation-period]`: each kind of key whose newest key is older than the period (default `P28D`) gets a
  successor. ISO-8601 duration or whole days. Keys have no expiry: a second argument (`refresh-keys P60D P28D`) is
  refused.
- The cleanups and sweeps take no arguments.
- `migrate-field-encryption [--reset] [--urgent]`: see `dann-field-encryption`. **`--urgent` is the breach path**:
  unthrottled, runs to completion, **exits non-zero if any value could not be migrated**. Only for a compromised key.
- No argument, or an unknown one, prints the usage text and exits.

## Daemon

```bash
docker run \
  -e DANN_DATABASE_URL=postgresql://db:5432/dann \
  -e DANN_DATABASE_USERNAME=dann -e DANN_DATABASE_PASSWORD=secret \
  -e DANN_ENCRYPT_KEY="$DANN_ENCRYPT_KEY" \
  -e DANN_SECURITY_MONITORING_TOKEN="$DANN_SECURITY_MONITORING_TOKEN" \
  -e DANN_SCHEDULER_ENABLED=true \
  -e DANN_SCHEDULER_REFRESH_KEYS_ENABLED=true \
  -e DANN_SCHEDULER_REMOVE_EXPIRED_REFRESH_TOKENS_ENABLED=true \
  dannsoft/dann-worker:2027.1.0 schedule
```

Each task has a default schedule, so enabling one is usually one variable: `refresh-keys` cron monthly; cleanups and
sweeps fixed delay (10 minutes to daily); `check-system-drift` every 6 hours; `migrate-field-encryption` a drain with
no cron or interval setting.

Daemon cron is **six fields** (`second minute hour day-of-month month day-of-week`). A five-field crontab line, an
unknown zone, both `_CRON` and `_INTERVAL`, or the removed `DANN_SCHEDULER_REFRESH_KEYS_EXPIRATION` /
`…_ROTATION_THRESHOLD` stop the start (`DANN-60002`).

## Reference

[reference.md](./reference.md) holds: the task table (what each removes, whether it audits, on or off in the recipes);
the environment; `CronJob` and Deployment examples with the published cadences; default schedules; every
`DANN_SCHEDULER_*` variable; cron syntax and zones; the `DANN-600xx` failure codes.

## Default action

- **Ran but nothing changed**: one-shot, check the command's spelling (usage text means unknown); daemon, check both
  switches and the `Scheduled task with a …` lines.
- **A task failed**: `/actuator/health/installation` on the console (`workerTasks.<task>`: `outcome`, `error_code`)
  and the worker log (`DANN-60001`; `DANN-60006` for a run past `DANN_SCHEDULER_RUN_TIMEOUT`).
- **Tokens fail after a key rotation**: check the worker ran with the services' `DANN_ENCRYPT_KEY`.

Running a task changes state (mints keys, deletes rows, removes people, rewrites data): confirm the command, its
arguments and the target database with the operator first; for `migrate-field-encryption` take a backup first.
