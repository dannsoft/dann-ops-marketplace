---
name: dann-worker-tasks
description: 'Run and schedule the DANN Worker maintenance tasks: refresh-keys (key rotation), the expiry cleanups (refresh tokens, authorization codes, password-reset codes, client assertions, sign-in challenges, login records), the retention and erasure sweeps (inactive users, unfinished door removals, erasure requests, revoked credentials and grants, ungranted national identity numbers), check-system-drift, and migrate-field-encryption, either one-shot (CronJob) or with the built-in single-instance `schedule` daemon. Use when setting up DANN housekeeping, running the worker as a scheduler, rotating realm signing keys, or debugging a worker run that did nothing, failed, or produced keys the services cannot read. Triggers on: "refresh-keys", "rotate signing keys", "remove expired refresh tokens", "worker cron job", "schedule DANN worker", "dann-worker schedule", "dann.scheduler", "dann-worker task", "worker did nothing", "workerTasks DOWN", "erasure request not carried out", "check-system-drift", "key rotation task".'
---

# DANN Worker tasks

Applies to DANN `2026.0.x`. `dann-worker` (image `dannsoft/dann-worker`) runs the maintenance the other services leave
to it. Its version is its **image tag**: a one-shot run serves nothing, and the `schedule` daemon serves only its
actuator (`/actuator/info` with the monitoring token).

It runs in one of **two modes**, chosen by the container's first argument:

- **One-shot**: `dann-worker <task>` runs one task, then exits, **non-zero when the task failed**. Driven by an
  external scheduler (Kubernetes `CronJob`, a platform's scheduled job, host cron). No port, no probes. Safe from any
  number of schedulers, because the scheduler decides when a task runs.
- **Daemon**: `dann-worker schedule` stays running and runs the enabled tasks on their schedules, in-process, until
  stopped. It serves its actuator on `8080` (probes open; everything else behind the monitoring token). **Exactly one
  instance** (trap 2).

Every run, either way, is recorded, and the console reports each task's last run in its installation status
(`/actuator/health/installation`, contributor `workerTasks`): that is where a failed or missing run shows.

The tasks, their defaults, the `dann.scheduler.*` configuration and the environment are in
[reference.md](./reference.md).

## Licence

The worker itself runs on **every tier**, and no task refuses to run for want of a licence. Two things the tasks do
depend on it:

- **Audit entries need the Audit add-on** (or Business Advanced). Key rotation and the sweeps that remove people,
  credentials, tokens and codes audit each act (which ones: [reference.md](./reference.md)); without `writeAudit` they
  still run and remove, and write no audit entry.
- **`migrate-field-encryption` needs field-level encryption, which is Business Advanced.** The migration rewrites
  every value to what a fresh write would store **under the worker's own licence and mode**. On a worker without the
  licence, in `LENIENT` or `DISABLED` mode, that target is **plain text**: the pass decrypts personal data. In `STRICT`
  mode the worker refuses to start instead (`DANN-90002`). Give the worker the same licence and the same
  `DANN_ENCRYPT_*` settings as the services, and prefer `STRICT`.

Give the worker the **same licence file** as every other service: a build newer than its licence's year refuses to
start (`DANN-70008`). The worker does not serve `/actuator/license`; check the licence on `dann-access` or
`dann-console` (`effective`, `writeAudit`, `fieldLevelEncryption`). If the operator wants audited sweeps or a
field-encryption migration and the flag is off, say so first and name the smallest thing that adds it: the **Audit
add-on** (on Free, Basic or Business) for audit entries, **Business Advanced** for field-level encryption (pricing at
<https://www.dann.se/pricing>).

## Read this first: the traps

1. **Pick a mode per task, not both.** A `schedule` daemon *and* a `CronJob` for the same task fire it twice. The daemon
   is simpler to deploy; one-shot runs fit Kubernetes and the cloud schedulers.
2. **`schedule` is SINGLE INSTANCE. There is no distributed lock.** Two daemons double-fire *every* task, also during a
   rolling deployment: use `replicas: 1` with a Recreate strategy (or one-shot runs). Nothing in DANN detects a second
   daemon.
3. **The scheduler is entirely off by default.** `schedule` with no configuration starts, logs a warning, and **idles**;
   it does not fail. You need the master switch (`DANN_SCHEDULER_ENABLED=true`) **and** each task's own
   `DANN_SCHEDULER_<TASK>_ENABLED=true` (the task name upper-cased, dashes removed). "The daemon is up but nothing runs"
   is almost always a task left off; the startup log has one `Scheduled task with a …` line per scheduled task.
4. **Give the worker the same `DANN_ENCRYPT_KEY` the services use.** A different key writes keys the services cannot read, which surfaces later as token-signing failures
   far from the worker. The same goes for the `DANN_ENCRYPT_*`
   field-encryption settings for `migrate-field-encryption`.
5. **The worker needs the schema; it never creates it.** The console is the only migrator. Before first setup every
   sweep fails; after an upgrade, move the worker only once the console's migrations have run.
6. **Run `refresh-keys` once right after first setup.** It gives the installation its own signing key (and every realm
   its keys). The daemon's default schedule for it is monthly, on the 1st at 03:00, so a new installation must not wait
   for it.
7. **Some sweeps remove people or personal data, by design.** `remove-inactive-users`, `carry-out-erasure-requests`,
   `remove-revoked-credentials-and-grants` and `remove-ungranted-national-identity-numbers` act on the realm's own
   rules (inactivity period, erasure requests, event retention, which systems are granted a number). A realm that sets
   no inactivity period loses nobody. `remove-inactive-users` and `check-system-drift` are off in the published recipes
   until the operator turns them on. Only `migrate-field-encryption` rewrites bulk data; treat it with the discipline in
   the `dann-field-encryption` skill (back up, keep old keys, verify).

## One-shot: running a task

```bash
docker run --rm \
  -e SPRING_R2DBC_URL=r2dbc:postgresql://db:5432/dann \
  -e SPRING_R2DBC_USERNAME=dann -e SPRING_R2DBC_PASSWORD=secret \
  -e DANN_ENCRYPT_KEY="$DANN_ENCRYPT_KEY" \
  -v "$PWD/secrets/dann-license-key:/run/secrets/dann-license-key:ro" \
  dannsoft/dann-worker:2026.0.4 refresh-keys
```

- `refresh-keys [expiration] [rotation-threshold]`: defaults `P60D` (a new key's validity) and `P28D` (rotate keys
  within 28 days of expiry). ISO-8601 durations; `rotation-threshold` also accepts a plain number of **days**. A
  malformed `rotation-threshold` falls back to `P28D` with a warning; a malformed `expiration` fails the run.
- The cleanups and sweeps take no arguments.
- `migrate-field-encryption [--reset] [--urgent]` *(meaningful only under Business Advanced; see Licence)*: see the
  `dann-field-encryption` skill. **`--urgent` is the breach path**: unthrottled, runs to completion in one invocation,
  and **exits non-zero if any value could not be migrated**. Use it only when a key is known to be compromised.

`dann-worker` with **no arguments**, or an unknown one, prints the usage text listing every command (an unknown one
also logs a warning) and exits.

## Daemon: `dann-worker schedule`

```bash
docker run \
  -e SPRING_R2DBC_URL=r2dbc:postgresql://db:5432/dann \
  -e SPRING_R2DBC_USERNAME=dann -e SPRING_R2DBC_PASSWORD=secret \
  -e DANN_ENCRYPT_KEY="$DANN_ENCRYPT_KEY" \
  -e DANN_SECURITY_MONITORING_TOKEN="$DANN_SECURITY_MONITORING_TOKEN" \
  -e DANN_SCHEDULER_ENABLED=true \
  -e DANN_SCHEDULER_REFRESHKEYS_ENABLED=true \
  -e DANN_SCHEDULER_REMOVEEXPIREDREFRESHTOKENS_ENABLED=true \
  dannsoft/dann-worker:2026.0.4 schedule
```

Each task ships with a **default schedule of the kind that matches its work**, so enabling one is usually one variable
(full table and overrides in [reference.md](./reference.md)):

- `refresh-keys` → **cron**, monthly at 03:00 on the 1st: a maintenance window lands at a known wall-clock time.
- the cleanups and sweeps → **fixed delay** (every 10 minutes to daily): garbage collection, nobody cares *when*.
- `check-system-drift` → fixed delay, every 6 hours: it calls services DANN does not own.
- `migrate-field-encryption` → **drain**: runs back-to-back until the migration is finished, then idles and re-checks.
  It has **no cron or interval setting**, deliberately.

Cron expressions are **Spring's six-field form** (`second minute hour day-of-month month day-of-week`): a five-field
crontab expression is rejected **at startup**, as are an unknown zone and setting both `cron` and `interval`
(`DANN-60002`).

## Default action

For "the worker ran but nothing changed": in one-shot, check the command's spelling (usage text means unknown); in
`schedule`, check the master switch and the task's switch, and the `Scheduled task with a …` lines. For "a task
failed": `/actuator/health/installation` on the console (`workerTasks.<task>`: `outcome`, `error_code`) and the worker
log (`DANN-60001`). For "tokens started failing after a key rotation": verify the worker ran with the same
`DANN_ENCRYPT_KEY` the services use. Running a task **changes state** (mints keys, deletes rows, removes people,
rewrites data): confirm the command, its arguments and the target database with the operator before executing, and for
`migrate-field-encryption` take a backup first.

## Invariants (these survive releases)

- Two modes: **one-shot** (one task, then exit, non-zero on failure) and **`schedule`** (daemon). No command or an
  unknown one prints usage and exits.
- `schedule` has **no distributed lock**: exactly one instance, or one-shot runs from an external scheduler.
- The scheduler is **off by default**, at the master switch and per task; `schedule` with nothing enabled idles.
- The worker **never migrates** the schema; the console does.
- The worker must run with the **same `DANN_ENCRYPT_KEY`, licence and field-encryption settings** as the services.
- No task is refused for want of a licence; audit entries need the Audit add-on, and a field-encryption migration
  without the field-level encryption licence decrypts.
