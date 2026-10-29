---
name: dann-deployment
description: 'Stand up and upgrade a DANN installation: the services and their images, the required per-service environment, first setup (which creates the schema), running pending migrations from the console, start order, health probes and the installation status, and rolling upgrades. Use when deploying DANN for the first time, adding a service, planning an upgrade, or debugging a service that will not start or a schema that is not there. Triggers on: "deploy DANN", "docker compose DANN", "first setup", "DANN_CONSOLE_SETUP_KEY", "SPRING_LIQUIBASE_ENABLED", "which service runs migrations", "pending migrations", "start order", "upgrade DANN", "rolling upgrade", "migration lock", "DANN_OIDC_DEFAULT_ISSUER", "DANN_INSTANCE_ISSUER", "DANN_SECURITY_JWT_SECRET", "liquibase URL", "installation status".'
---

# DANN deployment

Applies to DANN `2026.0.x`. Every DANN service is a stateless native image, `dannsoft/<module>:<version>`, listening on
container port `8080`, all against one database (PostgreSQL, MariaDB, MySQL or Oracle):

| Service | Needed | What it is |
| :--- | :--- | :--- |
| `dann-console` | always | The admin interface and API, first setup, and the **only service that migrates the schema** |
| `dann-access` | always | Every realm's OAuth 2.1 / OpenID Connect endpoints: token, JWKS, authorization endpoint, sign-in pages |
| `dann-worker` | always | Key rotation and the maintenance sweeps, one-shot or as the single-instance `schedule` daemon |
| `dann-events` | when a realm or the instance has a subscription | Delivers webhooks and back-channel logout from the event outbox |
| `dann-gateway` | optional | The security proxy in front of protected systems |

Identity connectors (`dann-ldap-authentication`, `dann-bankid-authentication`) are covered by the
`dann-external-identity` skill. Run every service on the **same release**, named by its exact tag, never `latest`.

Because an upgrade moves the console first, an installation is briefly **version-skewed**. Check the service you are
touching, and report skew:

```bash
curl -H "Authorization: Bearer $DANN_SECURITY_MONITORING_TOKEN" http://<service>:8080/actuator/info   # build.version
```

## Licence

The core installation (console, access, worker, events) runs on **every tier**, Free included: with no licence it
serves the `client_credentials` grant with RS256 signing. What the services do beyond that is the licence's (see the
`dann-licensing` skill); for the deployment itself:

- **`dann-gateway` needs Business Advanced.** Without it the gateway refuses to start (see the `dann-gateway` skill).
- **Back-channel logout through `dann-events` needs Basic** (OpenID Connect); webhooks are delivered on every tier.
- **An upgrade into a new release year needs that year's licence.** A build newer than the licence's year refuses to
  start with `DANN-70008`. Install the new licence first, then move the images.

Check with `GET /actuator/license` on `dann-access` or `dann-console` (monitoring token): `effective: true`, and the
flags for what you are deploying (`gateway` for the gateway, `openId` for back-channel logout, `releaseYear` against
the image tag's year). If a needed flag is off, tell the operator first, in plain words, and name the smallest tier
that adds it (pricing at <https://www.dann.se/pricing>); then help with the rest.

## Read this first: the traps

1. **Nothing migrates at startup, and that is the intended setup.** `SPRING_LIQUIBASE_ENABLED` ships `false`, and the
   published recipes leave it so. The schema is created by **first setup**, and after that pending migrations are run
   **from the console**, which reports them in its installation status. Turning startup migration on is the operator's
   own choice; it applies only to the console.
2. **First setup needs a setup key configured before the first start.** `DANN_CONSOLE_SETUP_KEY`, at least 32
   characters. Without it first setup is refused, at the screen and through the API alike. It does nothing once setup
   is done.
3. **The console is the only migrator; the other images carry no Liquibase at all.** Setting `SPRING_LIQUIBASE_*` on
   access, gateway, events or worker does nothing. They need the schema the console creates: until first setup,
   `dann-access` reports **ready** (readiness says the process serves, not that the schema exists) but its token and key
   requests fail, and the worker's sweeps log failures. Both are expected before setup.
4. **The same database has two URLs on the console.** The app talks **R2DBC** (`SPRING_R2DBC_URL=r2dbc:…`); the
   migrations run over **JDBC** (`SPRING_LIQUIBASE_URL=jdbc:…`). Both point at the same database. The Liquibase user
   variable is `SPRING_LIQUIBASE_USER`, not `…USERNAME`, and that user needs the right to change the schema.
5. **`DANN_SECURITY_JWT_SECRET` is required, at least 32 bytes.** It protects console sessions; the console refuses
   to start without one or with a shorter one; the image carries no built-in value. Use a strong random value, unique
   to the installation.
6. **Two issuers, both on the console, both set before they are used.**
   - `DANN_OIDC_DEFAULT_ISSUER` is the base a **new** realm's issuer is proposed under (`{base}/realms/{realmId}`),
     applied once when the realm is created and then stored on the realm. Set it to the public `https` address clients
     reach **`dann-access`** on, not the console, **before creating any realm**: changing it later never moves an
     existing realm's issuer. A realm created with the wrong value is fixed by editing that realm's issuer. Access and
     gateway read the realm and take no issuer configuration. (Moving DANN to another host also invalidates every
     passkey, whose RP ID is the issuer's host.)
   - `DANN_INSTANCE_ISSUER` is the installation's own issuer. Unset, the installation signs nothing: no instance event
     is written and no Instance Application (automation's identity at the console) can be created. Set the same value
     on `dann-events`.
7. **`DANN_ENCRYPT_KEY` must be the same on every service, the worker included.** It protects stored secrets at rest (no licence needed). With a different key on one
   service, that service cannot read what the others wrote. Generate it with `openssl rand -base64 32`, and keep it in
   the backup set.
8. **DANN's images hold no shell.** A Docker `healthcheck` cannot run inside them, so in Compose nothing can wait on a
   DANN service's health: ask `/actuator/health/readiness` from outside. Kubernetes uses `httpGet` probes.

## Bringing an installation up

1. Start the **database**; wait until it is healthy.
2. Start **`dann-console`** with the R2DBC and Liquibase (JDBC) settings, `DANN_CONSOLE_SETUP_KEY`,
   `DANN_SECURITY_JWT_SECRET`, both issuers, `DANN_ENCRYPT_KEY` and the monitoring token. Wait for
   `/actuator/health/readiness` to answer `UP`.
3. Start **`dann-access`**, **`dann-worker`** (and `dann-events`, `dann-gateway` if used) with the database settings,
   the same `DANN_ENCRYPT_KEY`, the licence and the monitoring token.
4. **First setup**: at the console's setup screen, or by automation:
   `POST /api/setup` on the console with `{"setup_key": "...", "admin": {"username": "..."}}` (and/or
   `"instance_application": {"label": "..."}` for automation). It **runs the migrations** and creates a first console
   admin, a first Instance Application, or both, answering each generated secret **once**: keep the Instance
   Application's secret. The admin's generated password must be replaced before it signs anybody in.
5. **Run the key sweep once**, so the installation holds its own signing key: `dann-worker refresh-keys` as a one-shot
   run. The daemon's default for it is monthly, so do not wait for it.
6. **Verify**: `GET /actuator/health/installation` on the console (monitoring token) shows `schema` `UP`
   (`state: CURRENT`).

The full per-service environment, the probes and a compose sketch are in [reference.md](./reference.md). Licensing,
field-level encryption, observability and the worker each have their own skill; this one owns the wiring that makes
the installation come up.

## Upgrading (rolling)

Within a release year a release only **adds** to the schema (expand/contract), so every service of the year runs on a
newer schema, and any build of the year can be upgraded straight to any later build of that year, or rolled back to an
earlier one. The order still matters, because a release's code may need the schema its migrations add:

1. **Back up the database** (and confirm the backup set: database, encryption keys, licence file, audit master key).
2. **Moving to a new release year?** Install that year's licence on every service first (restart), then continue.
3. **Change `dann-console`'s image** to the new version. Wait for readiness.
4. **Run the pending migrations from the console**: signed in, the console shows the pending changesets and a button to
   run them; by automation, `POST /api/admin/system/migrations/execute` with an admin session or an Instance
   Application token holding the instance permission `run-migration`. `GET /api/admin/system/migrations/pending` lists
   them first.
5. **Verify**: `/actuator/health/installation` → `schema` `UP`; `/actuator/info` → the new `build.version`.
6. **Then change every other service** (access, worker, events, gateway) to the same version.

A rollback across a major (a new release year) is not supported. A skew that persists after the rollout (console ahead
of the rest for longer than the window) is itself a finding.

## Default action

For "the installation won't come up", check in this order: (1) `/actuator/health/installation` on the console: is
`schema` `OUT_OF_SERVICE` (`EMPTY`: first setup has not run; `PENDING`: run the migrations from the console)? (2) does
the console have `DANN_CONSOLE_SETUP_KEY`, `DANN_SECURITY_JWT_SECRET` (32+ bytes) and a **JDBC** `SPRING_LIQUIBASE_URL`
distinct from its R2DBC URL? (3) does `/actuator/license` show the licence the operator expects, and does the log show
`DANN-70008` (build newer than the licence's year)? (4) was `DANN_OIDC_DEFAULT_ISSUER` set to the public access address
*before* the realms were created, and does each realm's stored issuer match what clients fetch? (5) does every service
have the same `DANN_ENCRYPT_KEY`?

A migration that hangs on Liquibase's lock almost always follows a console that was killed in the middle of running
migrations: the lock row stays held. Confirm no console is migrating before touching it.

**Deployment changes state**: running migrations, restarting a service, rotating the JWT secret (it ends every admin
session). Confirm the change and its order with the operator before executing, and take and verify a database backup
before migrating.

## Invariants (these survive releases)

- The **console is the only schema migrator**: first setup creates the schema; pending migrations are run from the
  console. Startup migration is off unless the operator turns it on.
- The console reaches the database over **R2DBC** for the app and **JDBC** for migrations: two URLs, one database.
- **Upgrade the console first, run its migrations, then the rest**, all to the same release.
- Within a release year a release only adds to the schema; a new year needs that year's licence installed first.
- `DANN_SECURITY_JWT_SECRET`, `DANN_CONSOLE_SETUP_KEY` and `DANN_ENCRYPT_KEY` have no built-in value;
  `DANN_OIDC_DEFAULT_ISSUER` must be right **before the first realm is created**.
- A realm's **issuer is stored, not derived**: emitted byte-for-byte in `iss` and in discovery.
