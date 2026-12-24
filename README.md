# DANN Operations plugin (`dann-ops`)

Operator-facing skills for running the [DANN](https://www.dann.se) identity platform in production, from nothing but
the published docker images, a database, environment variables, the admin and actuator APIs, and the
command line `dann`. **No source checkout
is assumed.** Every skill is self-contained: its own environment tables, endpoint lists, and symptom-to-cause mappings.

The skills know the licence tiers. Each one checks `GET /actuator/license` before guiding a licensed feature, says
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
| `dann-realm-provisioning` | The console admin API: first-run setup, admin sign-in, realms, systems, identity sources, grants and administrators |
| `dann-command-line` | The command line `dann`: installing it, signing in, running it unattended, finding a command, exit codes, and what to do when the console refuses |
| `dann-external-identity` | The Identity Connector REST contract you implement, realm-key JWT authentication, the LDAP and BankID connectors and their settings |
| `dann-console-sso` | Administrators signing in to the console through your OpenID Connect provider, with role mapping and break-glass |
| `dann-field-encryption` | Field-level encryption modes, the mounted key registry, rotation without a restart, and the path for a compromised key |
| `dann-gateway` | Routing modes, routes and header rules, WebSocket handshake authentication, resilience and downstream tuning, its `DANN_*` settings |
| `dann-worker-tasks` | The maintenance tasks, their environment, and scheduling them by CronJob or the worker's own schedule |
| `dann-events` | Delivering events: subscriptions, back-channel logout, and the email relay that turns sign-in codes, links and invitations into mail |
| `dann-rules` | The service your applications, API gateway or Envoy ask what someone may do: the two questions, AuthZEN and the Envoy check; and a workload writing a ruleset's rules and values |
| `dann-oidc-proxy` | Putting the OIDC proxy in front of one web application, so a browser signs in first and the application learns who the person is |
| `dann-kubernetes-controller` | Running the stack on Kubernetes from one `Dann` resource: install, set up, upgrade and read its status |
| `dann-sizing` | CPU, memory, replicas, autoscaling and database connections, and which setting a sign of overload points to |
| `dann-observability` | OTLP metrics and traces, Prometheus scraping, log appenders |
| `dann-troubleshooting` | Symptom-first diagnosis of a failure with a `DANN-xxxxx` code; the codes are on <https://dann.se/docs/error-codes> |
| `dann-http-diagnostics` | HTTP failures that carry no error code: `401`, `403`, `429`, `503`, `invalid_grant`, licence refusals |

Most skills keep a `reference.md` beside `SKILL.md` with the full tables.

## Versioning

The plugin version follows the DANN release train (`2027.1.0`). See [COMPATIBILITY.md](./COMPATIBILITY.md). Each
skill checks the running service's version with `GET /actuator/info` before acting, because an installation is
legitimately version-skewed mid-upgrade (the console is upgraded first).
