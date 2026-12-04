---
name: dann-deployment
description: 'Stand up and upgrade a DANN installation: which services to run, their required environment, first setup (which creates the schema), running migrations from the console, start order, health and the installation status, rolling upgrades. Triggers: "deploy DANN", "first setup", "pending migrations", "upgrade DANN", "service will not start".'
---

# DANN deployment

Applies to DANN `2027.0.x`. Every service is a stateless native image, `dannsoft/<module>:<version>`, listening on
container port `8080` (the controller serves none); those with a database share one (PostgreSQL, MariaDB, MySQL or
Oracle).

Always: `dann-console` (admin, first setup, the **only schema migrator**), `dann-access` (every realm's OAuth 2.1 /
OpenID Connect endpoints), `dann-worker` (`dann-worker-tasks` skill). As needed: `dann-events` and
`dann-webhook-email-relay` (`dann-events`), `dann-rules`, `dann-gateway`, `dann-oidc-proxy` (each its own skill), the
connectors (`dann-external-identity`), `dann-controller` (`dann-kubernetes-controller`).

Run every service on the **same release**, by exact tag, never `latest`. On Kubernetes, never combine the controller,
the Helm chart and plain manifests. Check the version of the service you touch and report skew:

```bash
curl -H "Authorization: Bearer $DANN_SECURITY_MONITORING_TOKEN" http://<service>:8080/actuator/info   # build.version
```

[reference.md](./reference.md) holds the service table (when each is needed, which use the database), the full
per-service environment table, database URL forms, database TLS, the
worker's two run modes, probes and the installation status contributors, a compose sketch, and the backup set.

## Licence

The core (console, access, worker, events, relay) runs on every tier. These refuse to start without their licence:
`dann-gateway` (Business Advanced), `dann-ldap-authentication` (Basic), `dann-bankid-authentication` (eID add-on), and
any build newer than the licence's year (`DANN-70008`). `dann-rules` is of use only on Business Advanced;
`dann-oidc-proxy` and back-channel logout need Basic. Reading `/actuator/license` and what to say when a flag is off:
the `dann-licensing` skill.

## Traps

1. **Nothing migrates at startup.** `DANN_DATABASE_MIGRATE_AT_START` ships `false`. First setup creates the schema;
   later migrations are run **from the console**. Turning startup migration on is the operator's choice, console only.
2. **First setup needs `DANN_CONSOLE_SETUP_KEY`** (32+ characters) before the console's first start, else it is
   refused. It does nothing once setup is done.
3. **The console is the only migrator.** Before first setup `dann-access` reports ready but its token and key requests fail, and the
   worker's sweeps log failures: expected.
4. **Every service names the database the same way**: `DANN_DATABASE_URL=postgresql://db:5432/dann` (no `r2dbc:` or
   `jdbc:` prefix, no user, password or options), `DANN_DATABASE_USERNAME`, `DANN_DATABASE_PASSWORD`. The console
   migrates as `DANN_DATABASE_MIGRATION_USERNAME` when set, else as the connection's user, who then needs the right to
   change the schema.
5. **`DANN_SECURITY_JWT_SECRET` is required, 32+ bytes, no built-in value.** It protects console sessions.
   Strong, random, unique per installation.
6. **Two issuers, both on the console, both set before use.**
   - `DANN_OIDC_DEFAULT_ISSUER`: the public `https` address of **`dann-access`** (not the console). A new realm's
     issuer is proposed as `{base}/realms/{realmId}` and stored. Set it **before creating any realm**; changing it
     later moves no existing realm (edit that realm's issuer instead). Moving hosts also invalidates every passkey.
   - `DANN_INSTANCE_ISSUER`: the installation's own issuer. Unset, no instance event is written and no Instance
     Application holding a secret can be created. Set the same value on `dann-rules`, `dann-events`, `dann-worker` and
     `dann-webhook-email-relay`.
7. **`DANN_ENCRYPT_KEY` must be identical on every service that reads the database**, the worker included.
   A different key on one service cannot read the others'
   writes. Generate with `openssl rand -base64 32`; keep it in the backup set.
8. **The images hold no shell**: a healthcheck cannot `curl` inside. `dann-access`, `dann-gateway`, `dann-oidc-proxy`
   and the two connectors carry a probe command (`/dann-gateway probe readiness`, likewise for each); probe the others'
   `/actuator/health/readiness` from outside.
9. **`2026.x` → `2027.0.0` is not an in-place upgrade**: the installation is set up anew on a new database.

## Bringing an installation up

1. Start the **database**; wait until healthy.
2. Start **`dann-console`** with `DANN_DATABASE_*`, `DANN_CONSOLE_SETUP_KEY`, `DANN_SECURITY_JWT_SECRET`, both
   issuers, `DANN_ENCRYPT_KEY` and the monitoring token. Wait for `/actuator/health/readiness` `UP`.
3. Start **`dann-access`**, **`dann-worker`** (and `dann-events`, `dann-rules`, `dann-gateway` if used) with
   `DANN_DATABASE_*`, the same `DANN_ENCRYPT_KEY`, the licence and the monitoring token; the worker, `dann-events` and
   `dann-rules` also take the instance issuer.
4. **First setup**: the console's setup screen, or `POST /api/setup` with
   `{"setup_key": "...", "admin": {"username": "..."}}` and/or `"instance_application": {"label": "..."}`. It runs the
   migrations and creates a first console admin, a first Instance Application, or both, answering each generated
   secret **once**: keep the Instance Application's. The admin's generated password must be replaced before use.
5. **Run the key sweep once**: `dann-worker refresh-keys` as a one-shot run (the daemon's default is monthly).
6. **Verify**: `GET /actuator/health/installation` on the console shows `schema` `UP` (`state: CURRENT`).
7. **Then, as used**: `dann-webhook-email-relay` (`dann-events` skill), and the connectors and `dann-oidc-proxy`,
   which each name a realm and so come after it.

On Kubernetes, `dann-controller` runs this sequence from one `Dann` resource.

## Upgrading (rolling)

Within a release year a release only adds to the schema, so any build can move straight to any later one of that year,
or roll back. Order matters:

1. **Back up** the database and confirm the backup set (database, encryption keys, licence file, audit master key).
2. **New release year?** Install that year's licence on every service and restart them on their current images first.
3. **Change `dann-console`'s image**; wait for readiness.
4. **Run the pending migrations from the console**: its migrations screen, or `GET
   /api/admin/system/migrations/pending` then `POST /api/admin/system/migrations/execute` (admin session, or Instance
   Application token with `run-migration`).
5. **Verify**: `schema` `UP`, the new `build.version`, no `DANN-62007` (migrations failed) in the console log.
6. **Then change every other service** to the same version.

Rolling back across a release year is not supported. A skew that persists after the rollout is a finding.

## Default action

For "the installation won't come up", check in order:

1. `/actuator/health/installation` on the console: `schema` `OUT_OF_SERVICE` with `EMPTY` (run first setup) or
   `PENDING` (run the migrations)?
2. Does the console have `DANN_CONSOLE_SETUP_KEY`, a 32+ byte `DANN_SECURITY_JWT_SECRET`, and a database user (or
   migration user) allowed to change the schema?
3. Does `/actuator/license` show the expected licence; does a log show `DANN-70008`?
4. Was `DANN_OIDC_DEFAULT_ISSUER` the public access address before realms were created; does each realm's stored
   issuer match what clients fetch?
5. Is `DANN_ENCRYPT_KEY` the same everywhere?

A migration hung on Liquibase's lock follows a console killed mid-migration: confirm no console is migrating before
touching the lock row. Migrating, restarting and rotating the JWT secret (it ends every admin session) change state:
confirm them and their order with the operator, and back up before migrating.
