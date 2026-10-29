---
name: dann-observability
description: 'Turn on and wire DANN telemetry: OTLP metrics, traces and logs export, Prometheus scraping, the installation status, and the app/access/audit log appenders. Use when metrics, traces or logs are not reaching a collector, when a Spring Boot export switch "does nothing", when setting up Prometheus scraping or alerting, or when routing audit logs to a collector. Triggers on: "enable metrics", "enable tracing", "OTLP export", "no metrics in the collector", "DANN_OBSERVABILITY_OTLP_METRICS_ENABLED", "sampling probability", "management.otlp.enabled does nothing", "prometheus scrape DANN", "audit log appender", "audit fields missing", "traces not exported", "installation status alert".'
---

# DANN observability

Applies to DANN `2026.0.x`. DANN emits OpenTelemetry **metrics**, **traces** and **logs** over OTLP and serves a
Prometheus scrape endpoint, but OTLP export is **off by default** and, because the images are GraalVM native, the
runtime switches are **not** the ones the Spring Boot documentation points to. That mismatch is most of this skill.

Confirm the version of the service you are configuring first:

```bash
curl -H "Authorization: Bearer $DANN_SECURITY_MONITORING_TOKEN" http://<service>:8080/actuator/info   # build.version
```

## Licence

Metrics, traces, logs, Prometheus and the installation status are **not licence-gated** on any tier. One stream is:

- **Audit entries need the Audit add-on** (or Business Advanced, which includes it). Without it no service writes an
  audit entry, whatever the audit appenders say, so an empty audit stream on Free, Basic or Business without the add-on
  is the licence, not the wiring. The audit master key, which lets a collector check a chain's origin, is never gated.

Check with `GET /actuator/license` (monitoring token) on `dann-access`, `dann-console` or `dann-gateway`: `effective:
true` and `writeAudit: true`. If the operator wants an audit trail and `writeAudit` is `false`, say so first and name
the smallest thing that adds it: the **Audit add-on**, on Free, Basic or Business (pricing at
<https://www.dann.se/pricing>). The appender wiring below can be prepared now; entries appear once the licence is
installed and the services restarted.

## Read this first: the traps

1. **The runtime export switches are DANN's, not Spring Boot's.** **Metrics**: `DANN_OBSERVABILITY_OTLP_METRICS_ENABLED=true`.
   **Traces**: `MANAGEMENT_TRACING_SAMPLING_PROBABILITY` above `0.0`. **Logs**: name `otel` in an appender list. These
   are the only switches that work at runtime, and each is read at startup: a change needs a restart.
2. **The Spring Boot switches you will reach for are frozen in the native image.**
   `management.otlp.metrics.export.enabled` and `management.tracing.export.enabled` are build-time inclusion switches,
   left on so the exporters are built in; their value at container launch is ignored. `management.otlp.enabled` does not
   exist. Never blank an endpoint to turn export off.
3. **Export is off by default.** An empty collector on a fresh installation is expected, not a fault. The endpoints
   default to `localhost:4318`, which inside a container is nothing: point each at a reachable collector.
4. **Metrics, traces and logs are independent**: separate switches, separate endpoints. Prometheus pull is independent
   of OTLP push.
5. **Every actuator endpoint except the two probes needs the monitoring token.** A Prometheus scrape of
   `/actuator/prometheus` without `DANN_SECURITY_MONITORING_TOKEN` is refused (`401`), and, under the Audit add-on,
   each refusal is an audit entry.
6. **The plain appenders print the message only.** `console-plain` and `file-plain` drop every structured field. For
   audit that means the realm, the subject, what an act was about and the integrity chain are written **only** by
   `console-otel`, `file-otel` or `otel`. A collector that verifies the audit chain needs one of those.

## Enabling metrics (OTLP push)

```bash
DANN_OBSERVABILITY_OTLP_METRICS_ENABLED=true
MANAGEMENT_OTLP_METRICS_EXPORT_URL=http://otel-collector:4318/v1/metrics
# optional, Spring Boot's own: MANAGEMENT_OTLP_METRICS_EXPORT_STEP=30s (push interval, default 1m),
# management.otlp.metrics.export.headers.* for a collector that wants credentials
```

## Enabling traces

```bash
MANAGEMENT_TRACING_SAMPLING_PROBABILITY=0.1          # 10% of traces; 0.0 (default) does no tracing work at all
MANAGEMENT_OPENTELEMETRY_TRACING_EXPORT_OTLP_ENDPOINT=http://otel-collector:4318/v1/traces
# optional: MANAGEMENT_OPENTELEMETRY_TRACING_EXPORT_OTLP_TRANSPORT=grpc   (default http; both are built in)
```

At `0.0` a service registers no tracing at all: no spans, no trace ids in log lines, no `traceparent` on its calls.
Above `0.0`, a request whose caller sampled it is sampled too, and any other at the probability. Start low
(`0.05`–`0.1`) in production and raise it to investigate.

## Exporting logs (OTLP)

```bash
DANN_LOGGING_APP_APPENDERS=console-plain,otel      # logs leave over OTLP only where a list names otel
DANN_LOGGING_AUDIT_APPENDERS=otel                  # audit: a structured appender (trap 6)
MANAGEMENT_OPENTELEMETRY_LOGGING_EXPORT_OTLP_ENDPOINT=http://otel-collector:4318/v1/logs
```

## Scraping Prometheus (pull)

`/actuator/prometheus` works without OTLP push. Point Prometheus at each service on `8080` with the monitoring token
(scrape config in [reference.md](./reference.md)). The worker serves it only as the `schedule` daemon; a one-shot
worker run serves nothing, so its metrics, traces and logs leave only by OTLP export.

## Watching the installation

`GET /actuator/health/installation` on the console (monitoring token) is the one status to alert on: `schema` (pending
migrations), `license` (a licence present and not valid), `breakGlass` (armed), and `workerTasks` (one child per
worker task, `DOWN` when its last run failed). Signals worth a dashboard are listed in [reference.md](./reference.md).

## Routing logs (app / access / audit)

Three independent streams, `DANN_LOGGING_APP_APPENDERS`, `DANN_LOGGING_ACCESS_APPENDERS` and
`DANN_LOGGING_AUDIT_APPENDERS`, each a comma-separated list defaulting to `console-plain`. Appenders: `console-plain`,
`console-otel`, `file-plain`, `file-otel`, `otel` (details in [reference.md](./reference.md)).

- **Keep audit on its own structured stream** (`file-otel` or `otel`) so security events are never lost in
  application noise, and keep it where only people with a job-related need can read it: audit entries carry personal
  data on purpose. Application logs carry none.
- **Access and audit lines are never dropped**: a slow appender slows the requests instead. Application lines are
  dropped only when their queue is full, counted by `dann.logging.dropped`.
- **Do not run application logs at `DEBUG` in production.**

## Default action

For "no telemetry in my collector", check in order: (1) is the trap-1 switch set for that signal? (2) is its endpoint
set and reachable from the container (not `localhost`)? (3) was only a Spring Boot `…export.enabled` switch set, which
does nothing here? For "Prometheus scrape 401s": the scrape needs the monitoring token. For "audit entries missing":
`writeAudit` in `/actuator/license` first, then the audit appender list. For "audit fields missing": a plain appender
(trap 6). These are read-only diagnostics; changing an environment variable needs a **restart**.

## Invariants (these survive releases)

- Export is **off by default**; the runtime switches are `DANN_OBSERVABILITY_OTLP_METRICS_ENABLED` (metrics),
  `MANAGEMENT_TRACING_SAMPLING_PROBABILITY` (traces) and the `otel` appender (logs). There is no master switch.
- `management.*.export.enabled` is **build-time only** in native, and `management.otlp.enabled` **does not exist**.
- Metrics, traces and logs are **independent**; Prometheus pull is independent of OTLP push.
- Every actuator endpoint except the health **probes** requires the monitoring token.
- Audit entries are written only under the **Audit** add-on (or Business Advanced), and their fields only by a
  structured appender.
