# DANN Operations plugin (`dann-ops`)

Operator-facing skills for running the [DANN](https://www.dann.se) identity platform in production, from nothing but
the published docker images, a database, environment variables, and the admin and actuator APIs. **No source checkout
is assumed.** Every skill is self-contained: its own environment tables, endpoint lists, and symptom-to-cause mappings.

The skills know DANN's licence tiers. Each one checks `GET /actuator/license` before guiding a licensed feature, says
plainly when the installation's tier does not include it, and names the smallest tier or add-on that does
(see [pricing](https://www.dann.se/pricing)).

## Install

```
/plugin marketplace add dannsoft/dann-ops-marketplace
/plugin install dann-ops@dannsoft
```

The skills are in the open Agent Skills format, so other agents that read skills can use them too.

## Skills

| Skill | What it covers |
| :--- | :--- |
| `dann-licensing` | Installing and verifying a licence, which tier and add-ons an installation is on, what each tier includes, and what to buy for a feature it lacks |
| `dann-deployment` | Standing up and upgrading a stack: the console as sole migrator, per-service environment, start order, health, rolling upgrades |
| `dann-realm-provisioning` | The console admin API: first-run setup, admin sign-in, realms, systems, doors, grants and administrators |
| `dann-external-identity` | The Identity Connector REST contract you implement, realm-key JWT authentication, the LDAP connector |
| `dann-console-sso` | Administrators signing in to the console through your OpenID Connect provider, with role mapping and break-glass |
| `dann-field-encryption` | Field-level encryption modes, the mounted key registry, rotation without a restart, and the path for a compromised key |
| `dann-gateway` | Routing modes, routes and header rules, WebSocket handshake authentication, resilience tuning |
| `dann-worker-tasks` | The maintenance tasks, their environment, and scheduling them by CronJob or the worker's own schedule |
| `dann-observability` | OTLP metrics and traces, the native build-time switch, Prometheus scraping, log appenders |
| `dann-troubleshooting` | The `DANN-xxxxx` error-code registry, symptom first |
| `dann-http-diagnostics` | HTTP failures that carry no error code: `401`, `403`, `429`, `503`, `invalid_grant`, licence refusals |

Most skills keep a `reference.md` beside `SKILL.md` with the full tables.

## Versioning

The plugin version follows the DANN release train (`2026.0.4`). See [COMPATIBILITY.md](./COMPATIBILITY.md). Each
skill checks the running service's version with `GET /actuator/info` before acting, because an installation is
legitimately version-skewed mid-upgrade (the console is upgraded first).
