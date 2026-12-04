# DANN controller: status and diagnosis reference (`2027.0.x`)

Every condition and reason with what to do, `status.backupSet`, the `DANN-610xx` codes, and symptoms with their causes.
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
| `False` | `SetupFailed` | `DANN-61004` | See the code |
| `False` | `NoIdentity` | `DANN-61005` | See the code |
| `False` | `CredentialsNotKept` | `DANN-61006` | See the code |
| `False` | `CredentialsNotAnswered` | `DANN-61017` | See the code |
| `False` | `SecretUnreadable` | `DANN-61007` | See the code |
| `False` | `TokenRefused` | `DANN-61008` | See the code |
| `False` | `ObjectNotApplied` | `DANN-61009` | See the code |
| `False` | `TaskWithoutSchedule` | `DANN-61010` | See the code |
| `False` | `KeySweepFailed` | `DANN-61011` | See the code; delete the Job to run it again |
| `False` | `InstallationStatusUnreadable` | `DANN-61012` | See the code |
| `False` | `MigrationsNotRun` | `DANN-61016` | See the code |
| `False` | `MigrationsFailed` | `DANN-61013` | See the code |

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
| `True` | `SchemaOutOfService` | Changesets are pending, or no schema exists yet | Run the pending migrations from the console |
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

Logged by the controller. The ones that stop a pass are also the `Progressing` reason.

| Code | Name | What happened | What to do |
| :--- | :--- | :--- | :--- |
| `DANN-61001` | `WATCH_FAILED` | Listing or watching `Dann` resources failed; it tries again after a pause | Check the Role grants `list` and `watch` on `danns`, and that the API server is reachable |
| `DANN-61002` | `MALFORMED_RESOURCE` | A `Dann` resource could not be read, and was skipped | Correct the resource the log names |
| `DANN-61003` | `CHANGE_NOT_HANDLED` | Handling one change failed; the next is handled | Read the logged cause; the change is handled again on the next pass |
| `DANN-61004` | `SETUP_FAILED` | First setup did not complete; it is tried again | Read the logged cause and fix it; setup resumes by itself |
| `DANN-61005` | `NO_IDENTITY` | The installation is set up and the resource references no Instance Application | Reference one in `spec.instanceApplication` |
| `DANN-61006` | `CREDENTIALS_NOT_KEPT` | First setup created the controller's Instance Application, but its Secret could not be written; the secret is lost | Let the controller create Secrets; issue the application a new secret in the console and store it in `<resource name>-instance-application` |
| `DANN-61007` | `SECRET_UNREADABLE` | A Secret the resource references, or a key in it, is missing | Create the Secret and key the resource names, in its namespace |
| `DANN-61008` | `TOKEN_REFUSED` | The console issued no token for the controller's credentials | Check the Secret holds the Instance Application's current credentials and the console runs |
| `DANN-61009` | `OBJECT_NOT_APPLIED` | The API server refused to create, change or remove an object | Read the refusal in the log; usually a verb missing from the Role, or an invalid object |
| `DANN-61010` | `TASK_WITHOUT_SCHEDULE` | An enabled worker task has an empty schedule; the rest is kept | Give it a schedule, or disable it |
| `DANN-61011` | `KEY_SWEEP_FAILED` | The first `refresh-keys` run failed; nothing after it rolls | Read the Job's log, fix the cause, delete `<resource name>-refresh-keys-first` |
| `DANN-61012` | `INSTALLATION_STATUS_UNREADABLE` | The console's installation status could not be read | Check the console runs and is reachable from the controller |
| `DANN-61013` | `MIGRATIONS_FAILED` | Migrations ran and failed or left the schema not current; the rest is not rolled | Read the migration failure in the console's log and the database state; fix it |
| `DANN-61014` | `STATUS_NOT_WRITTEN` | A resource's status could not be written | Grant `patch` on `danns/status` |
| `DANN-61015` | `VERSION_UNREADABLE` | The console's version could not be read from `/actuator/info`; the last one stays | Check the console runs and `/actuator/info` is reachable from the controller |
| `DANN-61016` | `MIGRATIONS_NOT_RUN` | The console refused to run the migrations, or could not be reached; the rest is not rolled | On `401`/`403`, grant the Instance Application `run-migration`; otherwise check the console runs |
| `DANN-61017` | `CREDENTIALS_NOT_ANSWERED` | First setup completed without a `client_id` or `client_secret`; setup cannot run again | Issue the Instance Application labelled `dann-controller` a new secret, and keep `client_id` and `client_secret` in `<resource name>-instance-application` |

Codes a created service logs (for example `DANN-70007` for a component without its licence, `DANN-70008` for a build
newer than the licence's year) are the `dann-troubleshooting` skill's.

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
| Upgrade halted at `MigrationsFailed` | A changeset failed | The console's log and the database; restore from backup if needed |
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
