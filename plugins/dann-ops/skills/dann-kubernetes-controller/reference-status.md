# DANN controller: status and diagnosis reference (`2027.1.x`)

Every condition and reason with what to do, `status.backupSet`, and symptoms with their causes.
See `SKILL.md` for the procedures, and [reference-resource.md](./reference-resource.md) for the resource and the Role.

## Conditions and reasons

`kubectl get dann` shows `VERSION` (`spec.version`), `RUNNING` (`status.version`, the console's version), and
`AVAILABLE`, `PROGRESSING`, `DEGRADED`; `-o wide` adds `REASON`, the reason `Degraded` gives.

### `Progressing`

| Status | Reason | Meaning | Do |
| :--- | :--- | :--- | :--- |
| `True` | `ConsoleRollingOut` | The console is rolling out at `spec.version` | Wait; if it lasts, read the console pod's events and log |
| `True` | `KeySweepRunning` | The first `refresh-keys` Job is running | Wait |
| `True` | `MigrationsPending` | `manual`: pending migrations wait for an operator | Run them from the console |
| `False` | `Reconciled` | Every object is as the resource describes | Nothing |
| `False` | `SetupFailed` | `DANN-61004` | The code's entry on the page |
| `False` | `NoIdentity` | `DANN-61005` | The code's entry on the page |
| `False` | `CredentialsNotKept` | `DANN-61006` | The code's entry on the page |
| `False` | `CredentialsNotAnswered` | `DANN-61017` | The code's entry on the page |
| `False` | `SecretUnreadable` | `DANN-61007` | The code's entry on the page |
| `False` | `TokenRefused` | `DANN-61008` | The code's entry on the page |
| `False` | `ObjectNotApplied` | `DANN-61009` | The code's entry on the page |
| `False` | `TaskWithoutSchedule` | `DANN-61010` | The code's entry on the page |
| `False` | `KeySweepFailed` | `DANN-61011` | The code's entry on the page; then delete the Job `<resource name>-refresh-keys-first` to run it again |
| `False` | `InstallationStatusUnreadable` | `DANN-61012` | The code's entry on the page |
| `False` | `MigrationsNotRun` | `DANN-61016` | The code's entry on the page |
| `False` | `MigrationsFailed` | `DANN-61013` | The code's entry on the page |

### `Available`

| Status | Reason | Meaning |
| :--- | :--- | :--- |
| `True` | `DeploymentsAvailable` | `dann-console` and `dann-access` are available |
| `False` | `DeploymentsUnavailable` | The message names each one that is not |
| `Unknown` | `DeploymentsUnreadable` | The API server could not say |

### `Degraded`

The console's installation status (`/actuator/health/installation`), as the console reports it.

| Status | Reason | Meaning | Do |
| :--- | :--- | :--- | :--- |
| `False` | `InstallationUp` | Every contributor is `UP` | Nothing |
| `True` | `SchemaOutOfService` | Migrations are pending, or no schema exists yet | Run the pending migrations from the console |
| `True` | `LicenseDown` | A licence is present and not valid, so the Free default applies | The `dann-licensing` skill |
| `True` | `WorkerTasksDown` | A worker task's last run failed; the message names it | Read that CronJob's last Job log; the `dann-worker-tasks` skill |
| `True` | `BreakGlassDown` | Break glass is armed | Remove `breakGlassKey` from the resource once it has served |
| `Unknown` | `InstallationStatusUnreadable` | The status could not be read | Check the console runs; `DANN-61012` |
| `Unknown` | `InstallationStatusNotRead` | The pass stopped before it could read it | Fix the `Progressing` reason first |

The reason names the first contributor that is not up; the message names every one.

### `backupSet`

`status.backupSet` has one entry per Secret of the backup set the resource references: `field` (the spec field),
`secret`, `key`, and `present` (whether the Secret exists holding the key). The controller backs none of them up. Add
`<resource name>-instance-application` to your own backup set.

## Error codes (`DANN-610xx`)

Logged by the controller; the ones that stop a pass are also the `Progressing` reason. Every code, with its meaning
and what to do: <https://dann.se/docs/error-codes#dann-controller>; one code at
`https://dann.se/docs/error-codes#dann-<number>`. A code a created service logs (for example `DANN-70007` for a
component without its licence, `DANN-70008` for a build newer than the licence's year) is on the same page; symptoms
are in the `dann-troubleshooting` skill.

## Symptoms and causes

| Symptom | Likely cause | Check |
| :--- | :--- | :--- |
| `kubectl get dann` shows no status at all | The controller is not running, or cannot watch | `kubectl -n dann get pods`; the controller's log for `DANN-61001`; the resource is in the controller's namespace |
| The resource is ignored | It is not admitted (`DANN-61002`), or in another namespace | `kubectl explain dann.spec`; `DANN_CONTROLLER_NAMESPACE` |
| Stuck at `ConsoleRollingOut` | The console pod does not become ready | Console pod events and log: a missing setting, a database it cannot reach, `DANN-70008` |
| Stuck at `KeySweepRunning` | The first `refresh-keys` Job has not finished | `kubectl -n dann logs job/dann-refresh-keys-first` |
| `KeySweepFailed` | The first `refresh-keys` run failed | Fix the cause in the Job's log, then delete the Job |
| Stuck at `MigrationsPending` | `migrations: manual` | Run the pending migrations from the console |
| Upgrade halted at `MigrationsNotRun` | The Instance Application lacks `run-migration`, or the console is unreachable | Grant `run-migration`, or run them yourself and leave `manual` |
| Upgrade halted at `MigrationsFailed` | A migration failed | The console's log and the database; restore from backup if needed |
| `RUNNING` behind `VERSION` | The upgrade has not passed the schema step yet | The `Progressing` reason |
| `NoIdentity` on a set-up installation | No `spec.instanceApplication` and no `<resource name>-instance-application` | Register an Instance Application and reference it |
| `TokenRefused` | The credentials in the Secret are not the application's current ones, or the console is not running | Issue a new secret in the console and update the Secret |
| A component is not created | Not named in `components`, or the pass stops before step 5 | `spec.components`; the `Progressing` reason |
| A component's pod crash-loops | Its licence (`DANN-70007`), or missing settings | `/actuator/license` on the console; the pod's log |
| A worker task has no CronJob | Disabled, or enabled with an empty schedule (`TaskWithoutSchedule`) | `spec.worker.tasks` |
| A hand change keeps reverting | The controller sets back what it owns | Change the `Dann` resource instead |
| `ObjectNotApplied`, `forbidden` in the log | The Role lacks a verb, or the namespace in `install.yaml` was not replaced everywhere | Re-apply the release's `install.yaml`; compare with [the Role](./reference-resource.md#the-role) |
| `STATUS_NOT_WRITTEN` | No `patch` on `danns/status` | The Role |
| `Degraded` `True` | A contributor of the installation status is not up | [The `Degraded` reasons](#degraded) |
| `Available` `False` | `dann-console` or `dann-access` unavailable | `kubectl -n dann describe deployment <name>` |
