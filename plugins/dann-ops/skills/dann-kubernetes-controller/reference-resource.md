# DANN controller: install and resource reference (`2027.1.x`)

The install manifest and its Role, the Secrets, every field of the `Dann` resource (with the `ldap`, `bankid`, `relay`
and worker task settings), what the controller creates, the rollout order, and the controller's own environment. See
`SKILL.md` for the traps and procedures, and [reference-status.md](./reference-status.md) for conditions, codes and
symptoms.

## The install manifest

`install.yaml`, in the `controller` folder of the recipes, is released with the images: its controller image is the
release it belongs to. Its objects:

| Object | Name | Essentials |
| :--- | :--- | :--- |
| CustomResourceDefinition | `danns.dann.se` | Group `dann.se`, version `v1alpha1`, kind `Dann`, namespaced, with a `status` subresource. Cluster-wide: applying it needs the right to create one. |
| ServiceAccount | `dann-controller` | In namespace `dann`. |
| Role | `dann-controller` | The verbs in [the Role](#the-role), in namespace `dann` only. |
| RoleBinding | `dann-controller` | Binds the Role to the ServiceAccount `dann-controller` in namespace `dann`. |
| Deployment | `dann-controller` | `replicas: 1`, strategy `Recreate`, `serviceAccountName: dann-controller`, image `dannsoft/dann-controller:<release>`; runs as non-root user and group `65532`, read-only root filesystem, every capability dropped, an `emptyDir` at `/tmp`; requests `50m` CPU and `32Mi`, limit `64Mi` memory. No ports, no probes. |

To install into another namespace, replace every `namespace: dann` in the manifest: a RoleBinding names its
ServiceAccount's namespace.

### The Role

| Resources | Verbs | Why |
| :--- | :--- | :--- |
| `danns` | `get`, `list`, `watch` | The resources it keeps |
| `danns/status` | `patch` | The status it writes |
| `danns/finalizers` | `update` | An owner reference that holds the resource until its objects are gone |
| `deployments`, `cronjobs`, `services` | `get`, `create`, `patch`, `delete` | Applied, read for their rollout, removed when no longer named |
| `configmaps`, `serviceaccounts` | `get`, `create`, `patch` | Applied; removed only with the resource |
| `jobs` | `create`, `get` | The one `refresh-keys` run after first setup |
| `secrets` | `get`, `create` | Reads the Secrets the resource references; creates its own once. Never lists, replaces or deletes one |

A refusal from the API server on any of these shows as `ObjectNotApplied` (`DANN-61009`), `DANN-61001` (watch) or
`DANN-61014` (status).

## The Secrets

Every key is named as the setting it becomes. Generate the values.

```bash
kubectl -n dann create secret generic dann-database \
  --from-literal=DANN_DATABASE_URL=postgresql://db.example.internal:5432/dann \
  --from-literal=DANN_DATABASE_USERNAME=dann \
  --from-literal=DANN_DATABASE_PASSWORD="$(openssl rand -hex 24)"
  # optionally, to migrate the schema as another user:
  # --from-literal=DANN_DATABASE_MIGRATION_USERNAME=... --from-literal=DANN_DATABASE_MIGRATION_PASSWORD=...

kubectl -n dann create secret generic dann-secrets \
  --from-literal=DANN_CONSOLE_SETUP_KEY="$(openssl rand -hex 32)" \
  --from-literal=DANN_SECURITY_JWT_SECRET="$(openssl rand -hex 32)" \
  --from-literal=DANN_ENCRYPT_KEY="$(openssl rand -base64 32)" \
  --from-literal=DANN_SECURITY_MONITORING_TOKEN="$(openssl rand -hex 32)"

kubectl -n dann create secret generic dann-license --from-file=dann-license-key=./license.key
```

Back up `DANN_ENCRYPT_KEY` with the database: without it the data cannot be read. The database URL has no user, password or
options.

## The Dann resource

An example with a purchased licence. Every object it creates is named `<resource name>-<part>`.

```yaml
apiVersion: dann.se/v1alpha1
kind: Dann
metadata:
  name: dann                       # objects are named <resource name>-<part>: dann-console, dann-access, …
spec:
  version: "2027.1.0"
  instanceIssuer: https://dann-console.example.com
  defaultIssuer: https://auth.example.com
  database: {name: dann-database}
  encryptionKey: {name: dann-secrets, key: DANN_ENCRYPT_KEY}
  setupKey: {name: dann-secrets, key: DANN_CONSOLE_SETUP_KEY}
  jwtSecret: {name: dann-secrets, key: DANN_SECURITY_JWT_SECRET}
  monitoringToken: {name: dann-secrets, key: DANN_SECURITY_MONITORING_TOKEN}
  license: {name: dann-license, key: dann-license-key}
  components: []
  migrations: manual
```

`kubectl explain dann.spec` describes every field on the cluster. The resource's name is an RFC 1035 label of at most
34 characters, so that every object named from it fits. `database` and `instanceApplication` name a whole
Secret, `{name}`; every other secret field names one key of a Secret, `{name, key}`, in the resource's namespace.

| Field | Required | What it holds | Becomes |
| :--- | :--- | :--- | :--- |
| `version` | yes | The one release every service runs, as the image tag `dannsoft/<module>:<version>` | the image tags |
| `instanceIssuer` | yes | The installation's own issuer, the console's public address | `DANN_INSTANCE_ISSUER` |
| `defaultIssuer` | yes | The public address of `dann-access`, under which a new realm's issuer is proposed | `DANN_OIDC_DEFAULT_ISSUER` |
| `database` | yes | `{name}` of the Secret with `DANN_DATABASE_URL`, `DANN_DATABASE_USERNAME`, `DANN_DATABASE_PASSWORD`, and optionally `DANN_DATABASE_MIGRATION_USERNAME`, `DANN_DATABASE_MIGRATION_PASSWORD` | the same names, on every service that reaches the database |
| `encryptionKey` | yes | `{name, key}` | `DANN_ENCRYPT_KEY` |
| `secondaryEncryptionKeys` | no | A list of `{name, key}`: every earlier encryption key still in use, for decryption only | `DANN_ENCRYPT_SECONDARY_KEYS_<n>_SECRET` |
| `license` | no | `{name, key}` of the purchased licence; absent, the Free tier | a file at `/run/secrets/dann-license-key` on every service and worker task |
| `setupKey` | yes | `{name, key}` | `DANN_CONSOLE_SETUP_KEY` (console) |
| `jwtSecret` | yes | `{name, key}` | `DANN_SECURITY_JWT_SECRET` (console) |
| `monitoringToken` | yes | `{name, key}` | `DANN_SECURITY_MONITORING_TOKEN`, on every service that serves HTTP |
| `instanceApplication` | no | `{name}` of a Secret with keys `client_id` and `client_secret`, for an installation already set up | the controller's identity |
| `auditMasterKey` | no | `{name, key}` of the audit master key | a file at `/run/secrets/dann-audit-master-key` |
| `breakGlassKey` | no | `{name, key}`; referencing one arms break glass. Absent by default | `DANN_CONSOLE_BREAK_GLASS_KEY` (console) |
| `components` | no | The optional services, each off unless named: `events`, `gateway`, `rules`, `ldap`, `bankid`, `relay`. `dann-events` also runs unnamed while events are on ([below](#when-dann-events-runs)) | one Deployment each |
| `gateway` | no | `mode`: `MULTI_REALM` (default), `SINGLE_REALM` or `TRANSPARENT`; `singleRealmId`, required unless the mode is `MULTI_REALM` | `DANN_GATEWAY_MODE`, `DANN_GATEWAY_SINGLE_REALM_ID` |
| `ldap` | when `components` names `ldap` | [The LDAP connector's settings](#ldap) | `DANN_LDAP_*` |
| `bankid` | when `components` names `bankid` | [The BankID connector's settings](#bankid) | `DANN_BANKID_*` |
| `relay` | when `components` names `relay` | [The relay's settings](#relay) | `DANN_RELAY_*` |
| `worker.tasks` | no | One entry per worker task: `enabled` and a cron `schedule`, at [the published defaults](#worker-tasks) | one CronJob per enabled task |
| `sizes` | no | The replicas, resources and limits of each service: `sizes.<service>` (`console`, `access`, or the name `components` gives it) with `replicas`, `cpuRequest`, `cpuLimit`, `memoryLimit`, `processors`, `maxConnections`, `databaseConnections`, `passwordHashingConcurrency` and `requestGateConcurrency` (`dann-sizing` skill, reference) | the Deployments' replicas, resources and `DANN_*` limits |
| `migrations` | no | `manual` (default): pending migrations wait for an operator. `automatic`: the controller runs them before the other services roll | |

The definition refuses a resource that names `ldap`, `bankid` or `relay` in `components` without its settings, and a
gateway mode other than `MULTI_REALM` without `singleRealmId`.

### `ldap`

All required: `urls`, `base`, `username`, `password` (`{name, key}`), `userSearchBase`, `userSearchFilter`,
`groupSearchBase`, `groupSearchFilter`, and `callers` with `audience`, `realmId`, `issuer` and `jwksUri`. Optional:
`activeDirectory` (default `false`) and `activeDirectoryDomain`. Each is the `DANN_LDAP_*` setting of the same meaning
(the `dann-external-identity` skill).

```yaml
ldap:
  urls: ldaps://ldap.example.internal:636
  base: dc=example,dc=internal
  username: cn=dann,ou=service,dc=example,dc=internal
  password: {name: dann-ldap, key: DANN_LDAP_PASSWORD}
  userSearchBase: ou=people
  userSearchFilter: (uid={0})
  groupSearchBase: ou=groups
  groupSearchFilter: (member={0})
  callers:
    audience: http://dann-ldap-authentication:8080
    realmId: demo
    issuer: https://auth.example.com/realms/demo
    jwksUri: https://auth.example.com/realms/demo/.well-known/jwks.json
```

### `bankid`

All required: `apiUrl`; `tls` with `certificate`, `privateKey` and `caCertificates` (each `{name, key}`, a PEM file);
`sealingKey` and `anchorKey` (each `{name, key}`); and `callers` as for `ldap`.

```yaml
bankid:
  apiUrl: https://appapi2.test.bankid.com/rp/v6.0
  tls:
    certificate: {name: dann-bankid-certificates, key: bankid-tls-certificate.pem}
    privateKey: {name: dann-bankid-certificates, key: bankid-tls-private-key.pem}
    caCertificates: {name: dann-bankid-certificates, key: bankid-tls-ca-certificates.pem}
  sealingKey: {name: dann-bankid, key: DANN_BANKID_SEALING_KEY}
  anchorKey: {name: dann-bankid, key: DANN_BANKID_ANCHOR_KEY}
  callers:
    audience: http://dann-bankid-authentication:8080
    realmId: demo
    issuer: https://auth.example.com/realms/demo
    jwksUri: https://auth.example.com/realms/demo/.well-known/jwks.json
```

### `relay`

The shipped mail relay (`dann-webhook-email-relay`). A setting left out is the relay's own default.

| Field | Required | Default | Setting |
| :--- | :--- | :--- | :--- |
| `addresses` | no | `defaultIssuer` and `instanceIssuer` | `DANN_RELAY_ADDRESSES` |
| `mail.host` | yes | | `DANN_RELAY_MAIL_HOST` |
| `mail.sender` | yes | | `DANN_RELAY_MAIL_SENDER` |
| `mail.port` | no | `465` for `tls`, `587` for `starttls`, `25` for `none` | `DANN_RELAY_MAIL_PORT` |
| `mail.security` | no | `tls` (`tls`, `starttls` or `none`) | `DANN_RELAY_MAIL_SECURITY` |
| `mail.clearTextHosts` | no | none | `DANN_RELAY_MAIL_CLEAR_TEXT_HOSTS` |
| `mail.username`, `mail.password` | no, set together | no authentication | `DANN_RELAY_MAIL_USERNAME`, `DANN_RELAY_MAIL_PASSWORD` (`{name, key}`) |
| `mail.connectTimeout` | no | `PT2S` | `DANN_RELAY_MAIL_CONNECT_TIMEOUT` |
| `mail.responseTimeout` | no | `PT5S` | `DANN_RELAY_MAIL_RESPONSE_TIMEOUT` |
| `mail.tries` | no | `20` | `DANN_RELAY_MAIL_ATTEMPTS` |
| `mail.pauseBetweenTries` | no | `PT0.25S` | `DANN_RELAY_MAIL_PAUSE_BETWEEN_ATTEMPTS` |
| `responseTimeout` | no | `PT8S` | `DANN_RELAY_RESPONSE_TIMEOUT` |
| `maxWaitingMails` | no | `10000`, at least 1 | `DANN_RELAY_MAX_WAITING_MAILS` |
| `mail.lifetime` | no | `PT1H` | `DANN_RELAY_MAIL_LIFETIME` |
| `mail.maxConnections` | no | `4`, at least 1 | `DANN_RELAY_MAIL_MAX_CONNECTIONS` |

The relay's Service is reachable inside the cluster only. Registering it as an Instance Application and subscribing it
are still the operator's steps.

### Worker tasks

One CronJob per enabled task, named `<resource name>-<short name>` and labelled `dann.se/task` with the task's own
name, never overlapping its own previous run. Change the
minute and hour freely. An enabled task with an empty schedule gets no CronJob and is reported as
`TaskWithoutSchedule`.

| Task | CronJob short name | Enabled | Schedule |
| :--- | :--- | :--- | :--- |
| `refresh-keys` | `refresh-keys` | yes | `0 3 1 * *` |
| `remove-expired-refresh-tokens` | `expire-refresh` | yes | `0 * * * *` |
| `remove-expired-authorization-codes` | `expire-codes` | yes | `*/10 * * * *` |
| `remove-expired-client-assertion-uses` | `expire-assertions` | yes | `*/10 * * * *` |
| `remove-expired-password-reset-codes` | `expire-resets` | yes | `*/10 * * * *` |
| `remove-expired-challenges` | `expire-challenges` | yes | `*/10 * * * *` |
| `remove-inactive-users` | `inactive-users` | no | `0 4 * * *` |
| `finish-identity-source-removals` | `source-removals` | yes | `0 4 * * *` |
| `carry-out-erasure-requests` | `erasures` | yes | `0 * * * *` |
| `remove-revoked-credentials-and-grants` | `revoked-grants` | yes | `0 4 * * *` |
| `remove-expired-login-records` | `expire-logins` | yes | `0 * * * *` |
| `remove-ungranted-national-identity-numbers` | `ungranted-nins` | yes | `0 4 * * *` |
| `check-system-drift` | `system-drift` | no | `0 */6 * * *` |
| `migrate-field-encryption` | `field-encryption` | no | (empty: give it a schedule when you enable it) |

What each task does is the `dann-worker-tasks` skill's.

```yaml
worker:
  tasks:
    remove-inactive-users: {enabled: true, schedule: "30 4 * * *"}
```

## What it creates

For a resource named `dann`, each object owned by the resource and named `<resource name>-<part>`:

| Object | Name | Notes |
| :--- | :--- | :--- |
| ConfigMap | `dann-config` | |
| ServiceAccount | `dann` | Mounts no token |
| Deployment and Service | `dann-console`, `dann-access` | Always; probed on liveness and readiness, port `8080` |
| Deployment and Service | `dann-gateway`, `dann-rules`, `dann-ldap-authentication`, `dann-bankid-authentication`, `dann-webhook-email-relay` | When named in `components` |
| Deployment | `dann-events` | [While it is needed](#when-dann-events-runs); it does not listen, so it has no Service |
| CronJob | `dann-<short name>` | Per enabled worker task |
| Job | `dann-refresh-keys-first` | Once, after first setup |

Every container runs as a non-root user with a read-only root filesystem and every capability dropped. Nothing
migrates at startup. No Ingress and no database are created.

Removing the resource removes every object it owns. The database, your Secrets and `<resource name>-instance-application`
stay. A component or task the resource stops naming is removed when the resource owns it; an object of the same name
it does not own is left alone.

### When `dann-events` runs

At each pass, when any of these holds; otherwise its Deployment is removed:

- `components` names `events`;
- the instance has events on;
- events are off and an event still waits for delivery;
- the controller cannot read the state (`GET /api/instance/events`, which takes `view-instance-settings`).

Turning events on in the console starts `dann-events` at the next pass, with no change to the resource.

### The rollout order

On every change to the resource, and again on a cadence, it goes as far as it can:

1. The ConfigMap, the ServiceAccount and `dann-console` at `spec.version`; it waits for the console to roll out.
2. Its identity: on an empty installation, first setup, which creates the schema.
3. `refresh-keys` once, as the Job `<resource name>-refresh-keys-first`; it waits for the Job to succeed.
4. The schema, from the console's installation status: `manual` waits for an operator, `automatic` runs the pending
   migrations.
5. Every other service and the worker's CronJobs at `spec.version`; then what the resource no longer names is removed.

A step that cannot complete yet ends the pass, and the next pass starts from the top. Nothing past step 2 runs without
the resource's own identity. When `spec.version` changes, only the console moves until the schema is current.

## The controller's own environment

Inside a cluster nothing needs setting: the API server's address, the namespace, the token and the CA certificate come
from the pod and its ServiceAccount. A rotated ServiceAccount token is used without a restart.

| Variable | Default | What it sets |
| :--- | :--- | :--- |
| `DANN_CONTROLLER_API_SERVER` | the in-cluster address | The API server, outside a cluster |
| `DANN_CONTROLLER_NAMESPACE` | the ServiceAccount's | The one namespace it acts in |
| `DANN_CONTROLLER_SERVICE_ACCOUNT` | `/var/run/secrets/kubernetes.io/serviceaccount` | The directory holding the `token`, the `namespace` and, for `https`, the `ca.crt` |
| `DANN_CONTROLLER_CONSOLE_URL` | `http://<resource name>-console:8080` | Where `dann-console` is, for every resource |
| `DANN_CONTROLLER_CONSOLE_ATTEMPTS` | `11` | How many times a call to the console, or a write of its own Secret, is tried in all, the first try among them; at least `1` |
| `DANN_CONTROLLER_CONSOLE_MIN_BACKOFF` | `PT1S` | The first pause before trying again |
| `DANN_CONTROLLER_CONSOLE_MAX_BACKOFF` | `PT30S` | The longest pause before trying again |
| `DANN_CONTROLLER_CONSOLE_CONNECT_TIMEOUT` | `PT5S` | How long a call to the console waits for its connection |
| `DANN_CONTROLLER_CONSOLE_RESPONSE_TIMEOUT` | `PT30S` | How long a call to the console waits for its whole answer; running the pending migrations and first setup wait up to five minutes |
| `DANN_CONTROLLER_WATCH_TIMEOUT` | `PT5M` | How long the API server keeps one watch open |
| `DANN_CONTROLLER_WATCH_MIN_BACKOFF` | `PT1S` | The first pause after a failed watch |
| `DANN_CONTROLLER_WATCH_MAX_BACKOFF` | `PT30S` | The longest pause after failed watches in a row |
| `DANN_CONTROLLER_RECONCILE_UNSETTLED` | `PT15S` | The next pass after one that waited, failed or left a core Deployment unavailable |
| `DANN_CONTROLLER_RECONCILE_SETTLED` | `PT5M` | The next pass after one that found everything in place and available |

- A name under `DANN_CONTROLLER_` it does not read stops its start.
- A `DANN_SERVER_TLS_*` name stops its start: it serves no HTTP, so it cannot honour one.
- It reads none of the settings the services share: no licence, no audit master key, no `DANN_SECURITY_*`, no
  `DANN_ENCRYPT_*`.
- `DANN_PROCESSORS` sizes it, as every service. Give it a CPU request and no CPU limit, and a memory limit.
- Its metrics, traces and logs leave it only by OpenTelemetry export, off by default, switched as for every service
  (`DANN_OBSERVABILITY_OTLP_METRICS_ENABLED`, `DANN_TRACING_SAMPLING_PROBABILITY`, the `otel` log appender; the
  `dann-observability` skill).
