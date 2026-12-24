---
name: dann-kubernetes-controller
description: 'Run DANN on Kubernetes with dann-controller: install it, describe the installation in one `Dann` resource, upgrade by changing `spec.version`, read its conditions, and diagnose a stuck resource or a `DANN-610xx` code. Triggers: "dann-controller", "kind: Dann", "kubectl get dann", "MigrationsPending", "NoIdentity".'
---

# DANN controller

Covers DANN `2027.1.x`. `dann-controller` (image `dannsoft/dann-controller`) runs DANN on Kubernetes from one
`Dann` resource: it creates and keeps every service in that resource's namespace, sets the installation up, runs the
upgrade order, and reports in the resource's `status`. It is one of three ways to run DANN on Kubernetes, beside the
Helm chart and plain manifests: never combine them. What every installation needs (issuers, keys, first setup,
migrations) is the `dann-deployment` skill's.

It **serves nothing** (no port, Actuator or probe; its health is the process and its conditions), needs the Kubernetes
API server through its namespaced Role, and acts on `dann-console` as an Instance Application.

Reference files:

- [reference-resource.md](./reference-resource.md): the install manifest and its Role, the Secrets commands, every
  `Dann` field (`ldap`, `bankid`, `relay`, worker task schedules), what it creates, the rollout order, and its own
  `DANN_CONTROLLER_*` environment.
- [reference-status.md](./reference-status.md): every `Progressing`, `Available` and `Degraded` reason with what to
  do, `status.backupSet`, the `DANN-610xx` codes, and symptoms with causes.

## Version check

The controller has no Actuator; its version is its image tag. Stop if it or the console is outside `2027.1.x`; for a `2027.0.x` service use this plugin's release `2027.0.0`:

```bash
kubectl -n dann get deployment dann-controller -o jsonpath='{.spec.template.spec.containers[0].image}'
kubectl -n dann get dann            # VERSION = spec.version, RUNNING = the console's version
kubectl -n dann port-forward svc/dann-console 8080:8080 &
curl -H "Authorization: Bearer $DANN_SECURITY_MONITORING_TOKEN" http://localhost:8080/actuator/info   # build.version
```

During an upgrade the console runs ahead of the rest for a while: the prescribed order, not a fault.

## Licence

The controller needs and checks no licence. Without `spec.license` the installation is Free. Each component checks its
own: `gateway` and `rules` need Business Advanced, `ldap` Basic, `bankid` the eID add-on (each refuses to start without
it); back-channel logout through `dann-events` needs Basic. Check `/actuator/license` on
the console (`effective: true`, the flags, `releaseYear` against `spec.version`). The `dann-licensing` skill covers
the flags and what to tell the operator when one is off.

## Traps

1. **Exactly one replica, `Recreate` strategy.** Never scale it.
2. **The resource definition is cluster-wide**: applying `install.yaml` needs the right to create a
   CustomResourceDefinition. Everything else lives in one namespace.
3. **Every secret value is a Secret reference in the same namespace**; a missing one stops the pass
   (`SecretUnreadable`, `DANN-61007`).
4. **Keep the Secret `<resource name>-instance-application`.** First setup creates an Instance Application labelled
   `dann-controller` and keeps its credentials there. It survives removal of the resource, and setup cannot run
   twice. Put it in the backup set.
5. **An installation already set up needs `spec.instanceApplication`**, else `NoIdentity` (`DANN-61005`) and nothing
   past the console rolls.
6. **`migrations: manual` is the default**: an upgrade stops at `MigrationsPending` until someone runs them from the
   console. `automatic` runs them itself.
7. **A hand edit is set back** (field manager `dann-controller`). Change the `Dann` resource.
8. **It creates no Ingress and no database.**
9. **`defaultIssuer` must be right before the first realm is created**: the public address of `dann-access`, never
   the console.

## Installing

1. `kubectl create namespace dann`. For another name, replace every `namespace: dann` in `install.yaml` (a
   RoleBinding names its ServiceAccount's namespace).
2. Apply `install.yaml` from the `controller` folder of the recipes for your release, then
   `kubectl -n dann rollout status deployment/dann-controller`.
3. Create the Secrets the resource names (commands in reference-resource.md): `dann-database` (`DANN_DATABASE_URL`,
   `DANN_DATABASE_USERNAME`, `DANN_DATABASE_PASSWORD`, optionally the migration user), `dann-secrets`
   (`DANN_CONSOLE_SETUP_KEY`, `DANN_SECURITY_JWT_SECRET`, `DANN_ENCRYPT_KEY`, `DANN_SECURITY_MONITORING_TOKEN`), and
   `dann-license` (key `dann-license-key`) when there is a purchased licence.
4. Apply a `Dann` resource (example in reference-resource.md; `kubectl explain dann.spec` lists every field):
   `kubectl -n dann apply -f dann.yaml`, then `kubectl -n dann get dann -w`.
5. Wait for `Progressing` `False` `Reconciled`, `Available` `True`, `Degraded` `False` (`InstallationUp`). On an
   empty installation the controller runs first setup, creating only its own Instance Application, and `refresh-keys`
   once. **No console admin exists yet**: with the credentials in `<resource name>-instance-application`, take a token
   at `POST /api/instance/token` and create the first admin with `POST /api/admin/users` and
   `POST /api/admin/users/permissions` (`dann-realm-provisioning` skill). Its generated password is replaced by a
   code, so this takes a relay, and events on; with neither, use break glass (`spec.breakGlassKey`),
   which needs no code. Give `dann` those credentials in its environment (`dann-command-line` skill),
   then:

   ```bash
   dann instance-setting change --name events --value on      # the controller then starts dann-events
   dann console-admin create --username admin --email admin@example.com --secret-file generated-password
   dann operation list --json | jq -r '.[] | select(.scope == "INSTANCE") | "--operation", .identifier' \
     | xargs dann console-admin-permission grant --username admin --dann-wide
   ```
6. Back up `<resource name>-instance-application`, and route traffic to the Services `dann-access` and `dann-console`
   (port `8080`) with your own Ingress or gateway.

**On an installation already set up**: register an Instance Application in the console, issue it a secret, grant it
`view-installation-status` and `view-instance-settings` (and `run-migration` for `automatic`), store `client_id` and `client_secret` in a Secret,
and name it in `spec.instanceApplication: {name: <secret>}`.

## Reading status

```bash
kubectl -n dann get dann -o wide        # VERSION, RUNNING, AVAILABLE, PROGRESSING, DEGRADED, REASON
kubectl -n dann get dann dann -o yaml   # status.conditions, status.backupSet
kubectl -n dann logs deployment/dann-controller   # the DANN-610xx code behind a failure
```

`Progressing` is `True` while waiting (`ConsoleRollingOut`, `KeySweepRunning`, `MigrationsPending`) and `False`
`Reconciled` when done; `Available` covers `dann-console` and `dann-access`; `Degraded` mirrors the console's
installation status.

`status.backupSet` lists each referenced backup-set Secret and whether it holds its key. **The controller backs none
of them up.**

## Upgrading

1. **Back up the database**; confirm `status.backupSet` and `<resource name>-instance-application`.
2. **New release year?** Put that year's licence in the licence Secret first, then
   `kubectl -n dann rollout restart deployment/<each>` and check `/actuator/license` shows the new `releaseYear`.
   A build newer than its licence's year refuses to start (`DANN-70008`).
3. **Update the controller**: apply that release's `install.yaml`.
4. **Change `spec.version`** and apply. Only the console moves until the schema is current (`ConsoleRollingOut`,
   then with `manual`, `MigrationsPending`).
5. **With `manual`, run the pending migrations from the console** (its screen, or
   `POST /api/admin/system/migrations/execute` with `run-migration`, or `dann migration run`).
6. **Watch it finish**: `RUNNING` at the new version, `Reconciled`, `InstallationUp`.

Rolling back across a release year is not supported.

## Default action

For "the resource is not settling", read `kubectl -n dann get dann -o wide` and the `Progressing` reason, then the
log's `DANN-610xx` code, and match it in reference-status.md. Most often:

- **`MigrationsPending`**: run the migrations from the console, or grant `run-migration` and use `automatic`.
- **`NoIdentity` / `TokenRefused`**: reference a current Instance Application in `spec.instanceApplication`.
- **`dann-events` runs though events are off**: an event still waits, `components` names `events`, or the Instance
  Application lacks `view-instance-settings`.
- **`SecretUnreadable`**: create the Secret and key the resource names, in its namespace.
- **`ObjectNotApplied`, `DANN-61001`, `DANN-61014`**: the Role lacks a verb or is not the release's; re-apply
  `install.yaml`.
- **A component missing**: named in `spec.components` with its settings? Pod crash-looping on its licence?
- **`KeySweepFailed`**: fix the cause in the Job's log, then delete `<resource name>-refresh-keys-first`.

Applying the resource, deleting a Job, running migrations and removing the resource change state: confirm each with
the operator, and back up before migrating. Removing the resource keeps the database, your Secrets and
`<resource name>-instance-application`.
