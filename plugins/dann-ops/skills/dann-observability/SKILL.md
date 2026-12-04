---
name: dann-observability
description: 'Turn on and wire DANN telemetry: OTLP metrics, traces and logs export, Prometheus scraping, alerting on the installation status, and the app/access/audit log appenders. Use when telemetry or audit entries do not reach a collector. Triggers: "enable metrics", "OTLP export", "prometheus scrape DANN", "audit log appender", "DANN_AUDIT_ENABLED".'
---

# DANN observability

Applies to DANN `2027.0.x`. Every service emits OpenTelemetry metrics, traces and logs over OTLP and serves a
Prometheus scrape endpoint. OTLP export is **off by default**. Confirm the version of the service you configure:

```bash
curl -H "Authorization: Bearer $DANN_SECURITY_MONITORING_TOKEN" http://<service>:8080/actuator/info   # build.version
```

[reference.md](./reference.md) holds every export setting with its default, the switches that look right but do
nothing, the actuator endpoints per service, a Prometheus scrape config, metrics worth a dashboard, and the appender
and log file settings.

## Licence

Metrics, traces, logs, Prometheus and the installation status are not gated on any tier. **Audit entries need the
Audit add-on** (or Business Advanced): without it no service writes one, whatever the appenders say. Check
`/actuator/license` for `writeAudit: true`; if it is `false` and the operator wants an audit trail, say so and name the
Audit add-on (the `dann-licensing` skill). The wiring can be prepared now; entries appear once the licence is installed
and the services restarted. The audit master key is never gated.

## Traps

1. **The switches**: metrics `DANN_OBSERVABILITY_OTLP_METRICS_ENABLED=true`; traces
   `DANN_TRACING_SAMPLING_PROBABILITY` above `0.0`; logs `otel` in an appender list. There is no master switch. Every
   service reads the same names at startup: a change needs a restart.
2. **A name a service does not read stops its start**, naming it. Never blank an endpoint to turn export off.
3. **An empty collector on a fresh installation is expected.** Endpoints default to `localhost:4318`, which inside a
   container is nothing: point each at a reachable collector.
4. **Metrics, traces and logs are independent** (separate switches and endpoints); Prometheus pull is independent of
   OTLP push.
5. **Every actuator endpoint but the two probes needs the monitoring token.** A scrape without it gets `401` (and an
   audit entry under the Audit add-on).
6. **The plain appenders print the message only.** `console-plain` and `file-plain` drop every structured field: the
   realm, the subject and the audit integrity chain are written only by `console-otel`, `file-otel` or `otel`. Run a
   structured one in a deployment; an error page's reference is found there as `http.request.id`.
7. **`DANN_AUDIT_ENABLED=false` audits nothing** (default `true`); a service whose licence has the Audit add-on then
   logs `DANN-66005` once at start.

## Enabling export

```bash
# metrics
DANN_OBSERVABILITY_OTLP_METRICS_ENABLED=true
DANN_OTLP_METRICS_ENDPOINT=http://otel-collector:4318/v1/metrics
# traces: 0.0 (default) does no tracing work at all; start at 0.05–0.1 in production
DANN_TRACING_SAMPLING_PROBABILITY=0.1
DANN_OTLP_TRACES_ENDPOINT=http://otel-collector:4318/v1/traces
# logs
DANN_LOGGING_APP_APPENDERS=console-plain,otel
DANN_LOGGING_AUDIT_APPENDERS=otel
DANN_OTLP_LOGS_ENDPOINT=http://otel-collector:4318/v1/logs
```

At `0.0` a service registers no tracing: no spans, no trace ids in log lines, no `traceparent` on its calls. Above it,
a request whose caller sampled it is sampled too.

## Prometheus and the installation status

Scrape `/actuator/prometheus` on each service's `8080` with the monitoring token. The worker serves it only as the
`schedule` daemon; a one-shot worker run and `dann-controller` serve nothing, so their telemetry leaves only by OTLP.
`dann-oidc-proxy` pushes no metrics: scrape it.

Alert on `GET /actuator/health/installation` on the console (monitoring token): `schema` (pending migrations),
`license` (a licence present and not valid), `breakGlass` (armed), `workerTasks` (one child per task, `DOWN` when its
last run failed).

## Routing logs (app / access / audit)

`DANN_LOGGING_APP_APPENDERS`, `DANN_LOGGING_ACCESS_APPENDERS` and `DANN_LOGGING_AUDIT_APPENDERS`, each a
comma-separated list of `console-plain` (default), `console-otel`, `file-plain`, `file-otel`, `otel`.

- **Keep audit on its own structured stream** (`file-otel` or `otel`), readable only by people with a job-related
  need: audit entries carry personal data on purpose; application logs carry none.
- **Access and audit lines are never dropped**: a slow appender slows requests. Application lines are dropped only
  when their queue is full, counted by `dann.logging.dropped`.
- Do not run application logs at `DEBUG` in production.

## Default action

- **No telemetry in the collector**: (1) the trap-1 switch for that signal set? (2) its endpoint set and reachable from
  the container? (3) does the service start, or does its log name a refused variable?
- **Prometheus scrape `401`**: the scrape needs the monitoring token.
- **Audit entries missing**: `writeAudit` in `/actuator/license`, then `DANN_AUDIT_ENABLED`, then the audit appender
  list.
- **Audit fields missing**: a plain appender (trap 6).

These checks are read-only; changing a variable needs a restart.
