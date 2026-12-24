# DANN deployment: reference (`2027.1.x`)

The per-service environment, database URL forms, the worker's run modes, health and the installation status, a
compose sketch, and the backup set. See `SKILL.md` for the traps and the procedures.

## Services

| Service | Needed | Database | What it is | Skill |
| :--- | :--- | :---: | :--- | :--- |
| `dann-console` | always | ✅ | Admin interface and API, first setup, the **only schema migrator** | this one |
| `dann-access` | always | ✅ | Every realm's OAuth 2.1 / OpenID Connect endpoints and sign-in pages | this one |
| `dann-worker` | always | ✅ | Key rotation and sweeps, one-shot or as the single-instance `schedule` daemon | `dann-worker-tasks` |
| `dann-events` | while events are on or an event still waits | ✅ | Delivers webhooks and back-channel logout, and purges events after retention | `dann-events` |
| `dann-webhook-email-relay` | mail for codes, links, invitations | — | Turns delivered events into mail | `dann-events` |
| `dann-rules` | DANN Rules or the Envoy check | ✅ | Answers what somebody may do; Envoy check on gRPC `9090` | `dann-rules` |
| `dann-gateway` | optional | ✅ | Security proxy in front of protected systems | `dann-gateway` |
| `dann-oidc-proxy` | optional | — | Signs a browser in through a realm before one web application | `dann-oidc-proxy` |
| `dann-ldap-authentication`, `dann-bankid-authentication` | when a realm uses them | — | Identity connectors | `dann-external-identity` |
| `dann-controller` | optional, Kubernetes | — | Runs the installation from one `Dann` resource | `dann-kubernetes-controller` |

## Environment, per service

Every service reads only `DANN_*` names: a name it does not read under a prefix it governs, such as an
old name, stops its start with one line naming it. Every service that reaches the database reads it from
the same `DANN_DATABASE_*` variables; only the console also migrates it.

CPU, memory, replicas and their settings (`DANN_PROCESSORS`, `DANN_MEMORY_LIMIT`, connections, the limits on requests
and password hashes): the `dann-sizing` skill. `DANN_LOGGING_FILE_PATTERN` and
`DANN_LOGGING_FILE_OTEL_PATTERN` stop any service's start.

| Variable | console | access | worker | events | rules | gateway | Notes |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| `DANN_DATABASE_URL` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `postgresql://host:5432/dann`: no user, password or options (forms per database below) |
| `DANN_DATABASE_USERNAME` / `DANN_DATABASE_PASSWORD` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | |
| `DANN_DATABASE_MIGRATION_USERNAME` / `DANN_DATABASE_MIGRATION_PASSWORD` | optional | — | — | — | — | — | A user with the right to change the schema, for first setup and the migrations. Unset, the connection's own user |
| `DANN_DATABASE_MIGRATE_AT_START` | `false` | — | — | — | — | — | Migrate at console startup. Default `false`; turning it on is the operator's choice |
| `DANN_CONSOLE_SETUP_KEY` | ✅ | — | — | — | — | — | One-time key first setup requires, at least 32 characters |
| `DANN_SECURITY_JWT_SECRET` | ✅ | — | — | — | — | — | Secret protecting console sessions; required, at least 32 bytes, no built-in value |
| `DANN_OIDC_DEFAULT_ISSUER` | ✅ | — | — | — | — | — | Base a **new** realm's issuer is proposed under (`{base}/realms/{realmId}`). Default `http://localhost:8080`; set it to the public address of `dann-access` before creating realms |
| `DANN_INSTANCE_ISSUER` | ✅ | — | — | — | — | — | The installation's own issuer. Unset, nothing instance-level is signed and no Instance Application holding a secret can be created. The relay names the same address in `DANN_RELAY_ADDRESSES` |
| `DANN_ENCRYPT_KEY` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | At-rest key (Base64, 32 bytes), **the same everywhere**. Unset, realm keys and client secrets are stored in plain text |
| `DANN_SECURITY_MONITORING_TOKEN` | ✅ | ✅ | daemon | ✅ | ✅ | ✅ | Bearer token for every actuator endpoint beyond the probes, on every service that serves HTTP. A one-shot worker run serves nothing |
| Licence: file at `/run/secrets/dann-license-key` (or `DANN_LICENSE_KEY_FILE` / `DANN_LICENSE_KEY`) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | The same licence on every service but the controller and the OIDC proxy, which take none; none means the Free tier. See `dann-licensing` |
| Audit master key: file at `/run/secrets/dann-audit-master-key` (or `DANN_AUDIT_MASTER_KEY_FILE`) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Optional, never licence-gated; lets a collector check that an audit chain came from this installation. Same value on every service but the controller |
| `DANN_ENCRYPT_MODE`, key file, secondary keys | as needed | as needed | as needed | as needed | as needed | as needed | Field-level encryption; see `dann-field-encryption` |
| `DANN_GATEWAY_MODE`, `DANN_GATEWAY_SINGLE_REALM_ID` | — | — | — | — | — | ✅ | See `dann-gateway` |
| `DANN_RULES_ENVOY_PORT` (`9090`), `DANN_RULES_ENVOY_TLS_*` | — | — | — | — | ✅ | — | The Envoy check's gRPC listener; see `dann-rules` |
| `DANN_SERVER_TLS_CERTIFICATE` / `DANN_SERVER_TLS_PRIVATE_KEY` | ✅ | ✅ | daemon | ✅ | ✅ | ✅ | Optional TLS on the port: PEM chain and unencrypted PEM key, both or neither. The relay and the connectors read them too; the OIDC proxy refuses them |

The services without a database take their own settings: `dann-webhook-email-relay` its `DANN_RELAY_*` names (at
least `DANN_RELAY_ADDRESSES`, `DANN_RELAY_MAIL_HOST` and `DANN_RELAY_MAIL_SENDER`; see `dann-events`),
`dann-oidc-proxy` its `DANN_OIDC_PROXY_*` names (see `dann-oidc-proxy`), the connectors theirs (see
`dann-external-identity`), and `dann-controller` its `Dann` resource (see `dann-kubernetes-controller`).

`DANN_DATABASE_URL` forms:

| Database | `DANN_DATABASE_URL` |
| :--- | :--- |
| PostgreSQL 14+ | `postgresql://db:5432/dann` |
| MariaDB | `mariadb://db:3306/dann` |
| MySQL 8+ | `mysql://db:3306/dann` |
| Oracle 19, 21, 23 | `oracle://db:1521/FREEPDB1` (the service's name) |

For TLS to the database, every service takes `DANN_DATABASE_TLS=on` and, for a private CA,
`DANN_DATABASE_TLS_CA_CERTIFICATES` (a PEM file path); an Oracle database is reached without TLS. The other
`DANN_DATABASE_*` settings (connections, timeouts) are the same on every service.

`dann-worker` runs either **one-shot** (one task per container run, driven by an external scheduler; safe with any
number of runs) or as the **`schedule` daemon** (exactly one instance; there is no distributed lock, so two
double-fire every task, also during a deployment: use a Recreate strategy). Don't schedule the same task both ways.
See the `dann-worker-tasks` skill.

## Health, the installation status and shutdown

- **Probes**: `GET /actuator/health/liveness` and `/actuator/health/readiness`, unauthenticated, on every service's
  `8080` (the worker only as the `schedule` daemon; `dann-oidc-proxy` at `/.dann-oidc-proxy/health/liveness` and
  `/.dann-oidc-proxy/health/readiness`; `dann-controller` serves no port and has no probe: its health is
  the process running and the conditions on its resource).
  Readiness means the process serves; it does not include the schema. From the moment a stop begins, readiness
  answers `503`. Where a platform probes by command, every service but the controller answers
  `/<service> probe liveness` and `/<service> probe readiness`, which exit `0` when the probe answers; every image
  but the worker's and the controller's declares the readiness command as its health check. Kubernetes uses `httpGet` probes (or the probe
  command as an `exec` probe).
- **What to publish**: `dann-events` and the worker daemon serve only their actuator, and the relay serves
  `dann-events` alone: publish their ports to the platform's probes and the monitoring system (and, for the relay,
  `dann-events`), nothing else.
- **Installation status**: `GET /actuator/health/installation` on the **console**, with the monitoring token. Every
  status is a standard one, so any monitoring system can alert on not `UP`:

  | Contributor | Not `UP` means |
  | :--- | :--- |
  | `schema` | `OUT_OF_SERVICE`: migrations are pending, or no schema exists yet (`state`: `EMPTY`, `CURRENT`, `PENDING`, `AHEAD`) |
  | `license` | `DOWN`: a licence is present and not valid, so the Free default applies (no licence at all is `UP`) |
  | `breakGlass` | `DOWN`: break glass is armed until its key is unset |
  | `workerTasks` | One child per worker task: `DOWN` when its last run failed; `UNKNOWN` when it has never run |

- Every other actuator endpoint needs the monitoring token. The console's `/actuator/health` shows details only to it.
- Services shut down **gracefully**: in-flight requests drain; give the orchestrator a termination grace period.

## Minimal compose sketch

```yaml
x-database: &database
  DANN_DATABASE_URL: postgresql://db:5432/dann
  DANN_DATABASE_USERNAME: dann
  DANN_DATABASE_PASSWORD: ${DB_PASSWORD}

services:
  db:
    image: postgres:17-alpine
    environment: { POSTGRES_DB: dann, POSTGRES_USER: dann, POSTGRES_PASSWORD: "${DB_PASSWORD}" }
    volumes: [dann-db:/var/lib/postgresql/data]
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U dann -d dann"]
      interval: 5s
      retries: 20

  console:                                   # the only migrator; first setup creates the schema
    image: dannsoft/dann-console:2027.1.0
    depends_on: { db: { condition: service_healthy } }
    ports: ["127.0.0.1:8081:8080"]
    environment:
      <<: *database
      DANN_CONSOLE_SETUP_KEY: ${DANN_CONSOLE_SETUP_KEY}       # at least 32 characters
      DANN_SECURITY_JWT_SECRET: ${DANN_SECURITY_JWT_SECRET}   # at least 32 bytes
      DANN_OIDC_DEFAULT_ISSUER: https://id.example.com        # where clients reach dann-access
      DANN_INSTANCE_ISSUER: https://console.example.com
      DANN_ENCRYPT_KEY: ${DANN_ENCRYPT_KEY}
      DANN_SECURITY_MONITORING_TOKEN: ${DANN_SECURITY_MONITORING_TOKEN}
    secrets: [dann-license-key, dann-audit-master-key]

  access:
    image: dannsoft/dann-access:2027.1.0
    depends_on: { console: { condition: service_healthy } }  # the console image's health check is its readiness probe
    ports: ["127.0.0.1:8080:8080"]
    environment:
      <<: *database
      DANN_ENCRYPT_KEY: ${DANN_ENCRYPT_KEY}
      DANN_SECURITY_MONITORING_TOKEN: ${DANN_SECURITY_MONITORING_TOKEN}
    secrets: [dann-license-key, dann-audit-master-key]

  worker:
    image: dannsoft/dann-worker:2027.1.0
    command: ["schedule"]                    # exactly one; see dann-worker-tasks for the task switches
    depends_on: { db: { condition: service_healthy } }
    environment:
      <<: *database
      DANN_ENCRYPT_KEY: ${DANN_ENCRYPT_KEY}
      DANN_SECURITY_MONITORING_TOKEN: ${DANN_SECURITY_MONITORING_TOKEN}
      DANN_SCHEDULER_ENABLED: "true"
      DANN_SCHEDULER_REFRESH_KEYS_ENABLED: "true"
      # ... one DANN_SCHEDULER_<TASK>_ENABLED per task
    secrets: [dann-license-key, dann-audit-master-key]

secrets:
  dann-license-key: { file: ./secrets/dann-license-key }        # blank file = Free tier
  dann-audit-master-key: { file: ./secrets/dann-audit-master-key }

volumes:
  dann-db:
```

`dann-webhook-email-relay` is served over TLS with a certificate `dann-events` trusts (a receiver's address is
`https`), registered as an Instance Application whose address is its `/webhook` route, and subscribed at the instance
to the kinds it writes mail for (`dann-events` skill).

Then first setup (`POST http://localhost:8081/api/setup`), and one `docker compose run --rm --no-deps worker
refresh-keys`. `dann-gateway` takes the `*database` settings, `DANN_ENCRYPT_KEY`, the monitoring token, the licence and its own
mode; `dann-events` and `dann-rules` the `*database` settings, `DANN_ENCRYPT_KEY`, the monitoring token and the
licence; `dann-webhook-email-relay` its `DANN_RELAY_*` settings, server TLS and the monitoring token. In production, every secret comes from the platform's
secret store and every published service sits behind TLS.

**Backup set**: the database; `DANN_ENCRYPT_KEY` and every field-level encryption key still in use, retired ones
included; the licence file; the audit master key. The JWT secret, monitoring token and setup key are not needed to
restore. Removing DANN's services removes no data.
