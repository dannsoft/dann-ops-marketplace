---
name: dann-deployment
description: 'Stand up and upgrade a DANN installation: which services to run, their required environment, first setup (which creates the schema), running migrations from the console, start order, health and the installation status, rolling upgrades. Triggers: "deploy DANN", "first setup", "pending migrations", "upgrade DANN", "service will not start".'
---

# DANN deployment

Applies to DANN `2027.1.x`. Every service is a stateless native image,
`dannsoft/<module>:<version>`, listening on container port `8080` (the controller serves none); those with a database
share one (PostgreSQL, MariaDB, MySQL or Oracle).

Always: `dann-console` (admin, first setup, the **only schema migrator**), `dann-access` (every realm's OAuth 2.1 /
OpenID Connect endpoints), `dann-worker` (`dann-worker-tasks` skill). `dann-events` (`dann-events` skill):
whenever the instance has events on, which a new installation has not. As needed:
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
`dann-gateway` and `dann-rules` (Business Advanced), `dann-ldap-authentication` (Basic), `dann-bankid-authentication`
(eID add-on), and any build newer than the licence's year (`DANN-70008`).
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
5. **`DANN_SECURITY_JWT_SECRET` is required, 32+ bytes, no built-in value.** It protects admin sessions: keep it
   secret. Strong, random, unique per installation.
6. **Two issuers, both on the console, both set before use.**
   - `DANN_OIDC_DEFAULT_ISSUER`: the public `https` address of **`dann-access`** (not the console). A new realm's
     issuer is proposed as `{base}/realms/{realmId}` and stored. Set it **before creating any realm**; changing it
     later moves no existing realm (edit that realm's issuer instead). Moving hosts also invalidates every passkey.
   - `DANN_INSTANCE_ISSUER`: the installation's own issuer. Unset, no instance event is written and no Instance
     Application holding a secret can be created. The relay names the same address in `DANN_RELAY_ADDRESSES`.
7. **`DANN_ENCRYPT_KEY` must be identical on every service that reads the database**, the worker included. Unset,
   realm keys and client secrets are stored in plain text; a different key on one service cannot read the others'
   writes. Generate with `openssl rand -base64 32`; keep it in the backup set.
8. **The images hold no shell**: a healthcheck cannot `curl` inside. Every service but the controller answers a probe
   command (`/dann-gateway probe readiness`, likewise for each), and every image but the worker's and the
   controller's declares it as its health check.
9. **`2026.x` is not upgraded in place**: the installation is set up anew on a new database. `2027.0.x` is upgraded
   in place (Upgrading from `2027.0.x` to `2027.1.0`, below).

## Bringing an installation up

1. Start the **database**; wait until healthy.
2. Start **`dann-console`** with `DANN_DATABASE_*`, `DANN_CONSOLE_SETUP_KEY`, `DANN_SECURITY_JWT_SECRET`, both
   issuers, `DANN_ENCRYPT_KEY` and the monitoring token. Wait for `/actuator/health/readiness` `UP`.
3. Start **`dann-access`**, **`dann-worker`** (and `dann-events`, `dann-rules`, `dann-gateway` if used) with
   `DANN_DATABASE_*`, the same `DANN_ENCRYPT_KEY`, the licence and the monitoring token.
4. **First setup**: the console's setup screen, or `POST /api/setup` with
   `{"setup_key": "...", "admin": {"username": "..."}}` and/or `"instance_application": {"label": "..."}`, or
   `dann setup complete` (`dann-command-line` skill). It runs the
   migrations and creates a first console admin, a first Instance Application, or both, answering each generated
   secret **once**: keep the Instance Application's. The admin's generated password must be replaced before use.
5. **Run the key sweep once**: `dann-worker refresh-keys` as a one-shot run (the daemon's default is monthly).
6. **Verify**: `GET /actuator/health/installation` on the console shows `schema` `UP` (`state: CURRENT`).
7. **If events are used, turn them on**, once `dann-events` runs: **Instance settings** in the
   console, or `dann instance-setting change --name events --value on`. Webhooks, back-channel logout, codes and links,
   invitations, setting a password and a maximum password age are refused with `409` while events are off.
8. **Then, as used**: `dann-webhook-email-relay` (`dann-events` skill), and the connectors and `dann-oidc-proxy`,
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
   Application token with `run-migration`), or `dann migration list`, then `dann migration run`.
5. **Verify**: `schema` `UP`, the new `build.version`, no `DANN-62007` (migrations failed) in the console log.
6. **Then change every other service** to the same version.

Rolling back across a release year is not supported. A skew that persists after the rollout is a finding.

## Upgrading from `2027.0.x` to `2027.1.0`

In place, by the rolling procedure above, the console first. Before changing any image:

1. **A deployment on H2 moves its data** to PostgreSQL, MariaDB, MySQL or Oracle: a `DANN_DATABASE_URL` naming any
   other database stops the start.
2. **Remove `DANN_LOGGING_FILE_PATTERN` and `DANN_LOGGING_FILE_OTEL_PATTERN`** from every service:
   set, they stop the start.
3. **Make each mounted file readable by uid and gid `65532`** (the licence, a key registry, a certificate):
   `dann-console`, `dann-events`, `dann-worker`, `dann-rules`, `dann-webhook-email-relay` and `dann-controller` ran as
   `1000`.
4. **Give those six a private certificate authority as a PEM file**, in `DANN_OUTBOUND_TLS_CA_CERTIFICATES`, where
   `2027.0.x` took a trust store (`openssl pkcs12 -in truststore.p12 -nokeys -out ca.pem`). `SSL_CERT_FILE` and
   `SSL_CERT_DIR` stop the start: remove them.
5. **Keep `dann-events` running**: an upgraded installation has events on. The Compose and Helm recipes start it only
   when told to, so name it.
6. **Helm**: upgrade with `helm upgrade --reset-then-reuse-values` (Helm 3.14); `--reuse-values` fails and changes
   nothing.
7. **`dann-controller`**: grant the Instance Application named in `spec.instanceApplication` `view-instance-settings`
   before upgrading the controller.
8. **Run this upgrade's migrations from the console's screen, or give `dann` an Instance Application**: an admin can
   sign in to `dann` only once the migrations are run.
9. **Install the licence reissued for `2027.1.0`** on every service as it is upgraded: a licence issued for
   `2027.0.x` is refused with `DANN-70010` and the service runs as the Free tier (the `dann-licensing` skill).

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

A migration that waits means another console is migrating, or one stopped while migrating. The next console takes
over a stopped console's run within five minutes: wait, and change nothing in the database.

Migrating, restarting and rotating the JWT secret (it ends every admin session) change state:
confirm them and their order with the operator, and back up before migrating.
