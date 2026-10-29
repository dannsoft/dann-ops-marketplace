# DANN deployment: reference (`2026.0.x`)

Required environment, health endpoints, a minimal compose sketch, and the upgrade runbook. See `SKILL.md` for the
traps and the procedure.

## Environment, per service

Every service reads the database over **R2DBC**; only the console also migrates it, over **JDBC** (a different URL
scheme against the same database).

| Variable | console | access | worker | events | gateway | Notes |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `SPRING_R2DBC_URL` | ✅ | ✅ | ✅ | ✅ | ✅ | `r2dbc:postgresql://host:5432/dann` (forms per database below) |
| `SPRING_R2DBC_USERNAME` / `SPRING_R2DBC_PASSWORD` | ✅ | ✅ | ✅ | ✅ | ✅ | |
| `SPRING_LIQUIBASE_URL` | ✅ | — | — | — | — | **JDBC**, e.g. `jdbc:postgresql://host:5432/dann`. Used by first setup and by running migrations from the console |
| `SPRING_LIQUIBASE_USER` / `SPRING_LIQUIBASE_PASSWORD` | ✅ | — | — | — | — | Note `USER`, not `USERNAME`. Needs the right to change the schema |
| `SPRING_LIQUIBASE_ENABLED` | `false` | — | — | — | — | Migrate at console startup. Default `false`; turning it on is the operator's choice |
| `DANN_CONSOLE_SETUP_KEY` | ✅ | — | — | — | — | One-time key first setup requires, at least 32 characters |
| `DANN_SECURITY_JWT_SECRET` | ✅ | — | — | — | — | Secret protecting console sessions; required, at least 32 bytes, no built-in value |
| `DANN_OIDC_DEFAULT_ISSUER` | ✅ | — | — | — | — | Base a **new** realm's issuer is proposed under (`{base}/realms/{realmId}`). Default `http://localhost:8080`; set it to the public address of `dann-access` before creating realms |
| `DANN_INSTANCE_ISSUER` | ✅ | — | — | ✅ | — | The installation's own issuer, the same value on both. Unset, nothing instance-level is signed and no Instance Application can be created |
| `DANN_ENCRYPT_KEY` | ✅ | ✅ | ✅ | ✅ | ✅ | At-rest key (Base64, 32 bytes), **the same everywhere** |
| `DANN_SECURITY_MONITORING_TOKEN` | ✅ | ✅ | daemon | ✅ | ✅ | Bearer token for every actuator endpoint beyond the probes. A one-shot worker run serves nothing |
| Licence: file at `/run/secrets/dann-license-key` (or `DANN_LICENSE_KEY_FILE` / `DANN_LICENSE_KEY`) | ✅ | ✅ | ✅ | ✅ | ✅ | The same licence on every service; none means the Free tier. See `dann-licensing` |
| Audit master key: file at `/run/secrets/dann-audit-master-key` (or `DANN_AUDIT_MASTER_KEY_FILE`) | ✅ | ✅ | ✅ | ✅ | ✅ | Optional, never licence-gated; lets a collector check that an audit chain came from this installation. Same value everywhere |
| `DANN_ENCRYPT_MODE`, key file, secondary keys | as needed | as needed | as needed | as needed | as needed | Field-level encryption; see `dann-field-encryption` |
| `SERVER_FORWARD_HEADERS_STRATEGY=native` | — | behind a proxy | — | — | — | How access reads the person's address behind a proxy. Spring Boot sets it itself on Kubernetes; elsewhere set it. The proxy must overwrite the forwarding headers and be the only way in |
| `DANN_GATEWAY_MODE`, `DANN_GATEWAY_SINGLE_REALM_ID` | — | — | — | — | ✅ | See `dann-gateway` |

Database URL forms (the R2DBC and JDBC URLs name the same database):

| Database | `SPRING_R2DBC_URL` | `SPRING_LIQUIBASE_URL` |
| :--- | :--- | :--- |
| PostgreSQL 14+ | `r2dbc:postgresql://db:5432/dann` | `jdbc:postgresql://db:5432/dann` |
| MariaDB / MySQL 8+ | `r2dbc:mariadb://db:3306/dann` | `jdbc:mariadb://db:3306/dann` |
| Oracle 19, 21, 23 | `r2dbc:oracle://db:1521/FREEPDB1` | `jdbc:oracle:thin:@db:1521/FREEPDB1` |

`dann-worker` runs either **one-shot** (one task per container run, driven by an external scheduler; safe with any
number of runs) or as the **`schedule` daemon** (exactly one instance; there is no distributed lock, so two
double-fire every task, also during a deployment: use a Recreate strategy). Don't schedule the same task both ways.
See the `dann-worker-tasks` skill.

## Health, the installation status and shutdown

- **Probes**: `GET /actuator/health/liveness` and `/actuator/health/readiness`, unauthenticated, on every service's
  `8080` (the worker only as the `schedule` daemon). Readiness means the process serves; it does not include the
  schema.
- **Installation status**: `GET /actuator/health/installation` on the **console**, with the monitoring token. Every
  status is a standard one, so any monitoring system can alert on not `UP`:

  | Contributor | Not `UP` means |
  | :--- | :--- |
  | `schema` | `OUT_OF_SERVICE`: changesets are pending, or no schema exists yet (`state`: `EMPTY`, `CURRENT`, `PENDING`, `AHEAD`) |
  | `license` | `DOWN`: a licence is present and not valid, so the Free default applies (no licence at all is `UP`) |
  | `breakGlass` | `DOWN`: break glass is armed until its key is unset |
  | `workerTasks` | One child per worker task: `DOWN` when its last run failed; `UNKNOWN` when it has never run |

- Every other actuator endpoint needs the monitoring token. The console's `/actuator/health` shows details only to it.
- Services shut down **gracefully**: in-flight requests drain; give the orchestrator a termination grace period.

## Minimal compose sketch

```yaml
x-database: &database
  SPRING_R2DBC_URL: r2dbc:postgresql://db:5432/dann
  SPRING_R2DBC_USERNAME: dann
  SPRING_R2DBC_PASSWORD: ${DB_PASSWORD}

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
    image: dannsoft/dann-console:2026.0.4
    depends_on: { db: { condition: service_healthy } }
    ports: ["127.0.0.1:8081:8080"]
    environment:
      <<: *database
      SPRING_LIQUIBASE_URL: jdbc:postgresql://db:5432/dann   # JDBC, not R2DBC
      SPRING_LIQUIBASE_USER: dann
      SPRING_LIQUIBASE_PASSWORD: ${DB_PASSWORD}
      DANN_CONSOLE_SETUP_KEY: ${DANN_CONSOLE_SETUP_KEY}       # at least 32 characters
      DANN_SECURITY_JWT_SECRET: ${DANN_SECURITY_JWT_SECRET}   # at least 32 bytes
      DANN_OIDC_DEFAULT_ISSUER: https://id.example.com        # where clients reach dann-access
      DANN_INSTANCE_ISSUER: https://console.example.com
      DANN_ENCRYPT_KEY: ${DANN_ENCRYPT_KEY}
      DANN_SECURITY_MONITORING_TOKEN: ${DANN_SECURITY_MONITORING_TOKEN}
    secrets: [dann-license-key, dann-audit-master-key]

  access:
    image: dannsoft/dann-access:2026.0.4
    depends_on: { db: { condition: service_healthy } }       # the images have no shell: nothing can wait on a DANN healthcheck
    ports: ["127.0.0.1:8080:8080"]
    environment:
      <<: *database
      DANN_ENCRYPT_KEY: ${DANN_ENCRYPT_KEY}
      DANN_SECURITY_MONITORING_TOKEN: ${DANN_SECURITY_MONITORING_TOKEN}
    secrets: [dann-license-key, dann-audit-master-key]

  worker:
    image: dannsoft/dann-worker:2026.0.4
    command: ["schedule"]                    # exactly one; see dann-worker-tasks for the task switches
    depends_on: { db: { condition: service_healthy } }
    environment:
      <<: *database
      DANN_ENCRYPT_KEY: ${DANN_ENCRYPT_KEY}
      DANN_SECURITY_MONITORING_TOKEN: ${DANN_SECURITY_MONITORING_TOKEN}
      DANN_SCHEDULER_ENABLED: "true"
      DANN_SCHEDULER_REFRESHKEYS_ENABLED: "true"
      # ... one DANN_SCHEDULER_<TASK>_ENABLED per task
    secrets: [dann-license-key, dann-audit-master-key]

secrets:
  dann-license-key: { file: ./secrets/dann-license-key }        # blank file = Free tier
  dann-audit-master-key: { file: ./secrets/dann-audit-master-key }

volumes:
  dann-db:
```

Then first setup (`POST http://localhost:8081/api/setup`), and one `docker compose run --rm --no-deps worker
refresh-keys`. `dann-gateway` takes the database settings, `DANN_ENCRYPT_KEY`, the monitoring token, the licence and its
own mode; `dann-events` the same plus `DANN_INSTANCE_ISSUER`. In production, every secret comes from the platform's
secret store and every published service sits behind TLS.

**Backup set**: the database; `DANN_ENCRYPT_KEY` and every field-level encryption key still in use, retired ones
included; the licence file; the audit master key. The JWT secret, monitoring token and setup key are not needed to
restore. Removing DANN's services removes no data.

## Upgrade runbook (rolling)

1. **Back up** the database and confirm the backup set.
2. **New release year?** Mount that year's licence on every service and restart them on their current images first;
   a build newer than its licence's year refuses to start (`DANN-70008`) and leaves the old instances serving.
3. **Change `dann-console`'s image** to the new version; wait for readiness.
4. **Run the pending migrations from the console**: the console shows them after sign-in with a button to run them;
   by automation, `GET /api/admin/system/migrations/pending`, then `POST /api/admin/system/migrations/execute`
   (admin session or Instance Application token holding `run-migration`).
5. **Verify**: `/actuator/health/installation` → `schema` `UP`; `/actuator/info` → the new `build.version`; no
   `DANN-62007` (migrations failed) in the console log.
6. **Then change access, worker, events and gateway** to the same version.
7. Within a release year any build can be upgraded straight to any later one and rolled back to an earlier one; across
   a new year, rolling back is not supported.
