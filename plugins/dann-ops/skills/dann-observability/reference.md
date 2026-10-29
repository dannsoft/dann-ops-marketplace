# DANN observability: reference (`2026.0.x`)

The switches that work, the ones that look right but don't, the actuator surface, signals worth watching, and the
logging appenders. See `SKILL.md` for the licence, the traps and the procedure.

## The switches that work at runtime

Export is **off by default**. In the published native images only these values, read at startup, turn emission on:

| To emit… | Set | Default | Also point at a collector |
| :--- | :--- | :--- | :--- |
| **Metrics** (OTLP push) | `DANN_OBSERVABILITY_OTLP_METRICS_ENABLED=true` | `false` | `MANAGEMENT_OTLP_METRICS_EXPORT_URL` |
| **Traces** | `MANAGEMENT_TRACING_SAMPLING_PROBABILITY` > `0.0` (e.g. `0.1`) | `0.0` | `MANAGEMENT_OPENTELEMETRY_TRACING_EXPORT_OTLP_ENDPOINT` |
| **Logs** (OTLP) | `otel` in an appender list (e.g. `DANN_LOGGING_APP_APPENDERS=console-plain,otel`) | not named | `MANAGEMENT_OPENTELEMETRY_LOGGING_EXPORT_OTLP_ENDPOINT` |

## The switches that look right but do nothing (in native)

| Looks like the switch | Reality |
| :--- | :--- |
| `MANAGEMENT_OTLP_METRICS_EXPORT_ENABLED` | Build-time only, left on so the exporter is built in; ignored at runtime. Use `DANN_OBSERVABILITY_OTLP_METRICS_ENABLED` |
| `MANAGEMENT_TRACING_EXPORT_ENABLED` | Build-time only; ignored at runtime. Use `MANAGEMENT_TRACING_SAMPLING_PROBABILITY` |
| `MANAGEMENT_OTLP_ENABLED` | **Does not exist.** No effect at all |
| A blank endpoint | Not an off switch. Leave the endpoints set; switch the signal off instead |

## Full export settings

| Env var | Property | Default | Meaning |
| :--- | :--- | :--- | :--- |
| `DANN_OBSERVABILITY_OTLP_METRICS_ENABLED` | `dann.observability.otlp.metrics.enabled` | `false` | **Runtime** metrics push on/off |
| `MANAGEMENT_OTLP_METRICS_EXPORT_URL` | `management.otlp.metrics.export.url` | `http://localhost:4318/v1/metrics` | Metrics collector endpoint |
| `MANAGEMENT_OTLP_METRICS_EXPORT_STEP` | `management.otlp.metrics.export.step` | `1m` | Push interval |
| — | `management.otlp.metrics.export.base-time-unit` | `seconds` | Durations in seconds, as OpenTelemetry's conventions measure them |
| `MANAGEMENT_TRACING_SAMPLING_PROBABILITY` | `management.tracing.sampling.probability` | `0.0` | Fraction of traces sampled (**runtime** trace on/off) |
| `MANAGEMENT_OPENTELEMETRY_TRACING_EXPORT_OTLP_ENDPOINT` | `management.opentelemetry.tracing.export.otlp.endpoint` | `http://localhost:4318/v1/traces` | Traces collector endpoint |
| `MANAGEMENT_OPENTELEMETRY_TRACING_EXPORT_OTLP_TRANSPORT` | `management.opentelemetry.tracing.export.otlp.transport` | `http` | `http` or `grpc`; both exporters are built in and the value is read at startup |
| `MANAGEMENT_OPENTELEMETRY_LOGGING_EXPORT_OTLP_ENDPOINT` | `management.opentelemetry.logging.export.otlp.endpoint` | `http://localhost:4318/v1/logs` | Logs collector endpoint, where the `otel` appender ships |

Every other `management.otlp.metrics.export.*` property (headers, compression, aggregation temporality, histograms)
applies as Spring Boot defines it, and so do the resource attributes: `service.name` comes from the service's own name,
and `management.opentelemetry.resource-attributes.*` adds more.

The console's own screens can export browser spans too: `DANN_FRONTEND_OTLP_TRACES_ENDPOINT` (an OTLP/HTTP trace
endpoint that accepts the console's origin cross-origin). Unset, the browser records and sends nothing.

## Actuator surface

Every service serves its actuator on `8080` (the worker only as the `schedule` daemon). Only the two probes are open;
every other endpoint needs `Authorization: Bearer <DANN_SECURITY_MONITORING_TOKEN>`.

| Endpoint | Served by | Use |
| :--- | :--- | :--- |
| `/actuator/health/liveness`, `/actuator/health/readiness` | every service | Orchestrator probes (no token) |
| `/actuator/health` | every service | Aggregate health; details on the console only |
| `/actuator/health/installation` | console | The installation status (below) |
| `/actuator/prometheus` | every service | Prometheus **scrape** target |
| `/actuator/metrics`, `/actuator/info` | every service | Ad-hoc metric / `build.version` |
| `/actuator/license` | access, console, gateway | The effective licence (see `dann-licensing`) |
| `/actuator/encryptionkeys` | every service | The encryption keys the service holds (see `dann-field-encryption`) |

Prometheus scrape config must send the token:

```yaml
scrape_configs:
  - job_name: dann
    authorization: { credentials: "<DANN_SECURITY_MONITORING_TOKEN>" }
    metrics_path: /actuator/prometheus
    static_configs: [{ targets: ["access:8080", "console:8080", "worker:8080", "events:8080", "gateway:8080"] }]
```

## Signals worth watching

| Signal | What it says |
| :--- | :--- |
| `/actuator/health/installation` (console) | `schema` `OUT_OF_SERVICE`: migrations pending or no schema; `license` `DOWN`: a licence present and not valid, so the Free default applies; `breakGlass` `DOWN`: armed; `workerTasks.<task>` `DOWN`: its last run failed (`UNKNOWN`: never run) |
| `dann.console.break_glass.armed` (Prometheus `dann_console_break_glass_armed`) | `1` while break glass is armed |
| `db.client.connection.wait_time` (`db_client_connection_wait_time_seconds`) | Time waiting for a pooled database connection; rising waits are the signal to add capacity before requests fail |
| `dann.overload.active`, `dann.overload.refused` (access) | Requests in progress, and requests answered busy (`503`) |
| `dann.logging.dropped` (tag `dann.logging.category=app`) | Application log lines dropped because their queue was full |
| `http.server.requests` | Every request, traced when sampled |

## Logging appenders (app / access / audit)

| Stream | Property | Env var | Queue (`…queue-size`) | When full |
| :--- | :--- | :--- | :--- | :--- |
| Application | `dann.logging.app.appenders` | `DANN_LOGGING_APP_APPENDERS` | `1024` | Lines dropped, counted |
| Access | `dann.logging.access.appenders` | `DANN_LOGGING_ACCESS_APPENDERS` | `2048` | Never dropped: the request waits |
| Audit | `dann.logging.audit.appenders` | `DANN_LOGGING_AUDIT_APPENDERS` | `2048` | Never dropped: the request waits. Written only under the Audit add-on |

Each list defaults to `console-plain`, written as a YAML list or comma-separated
(`DANN_LOGGING_AUDIT_APPENDERS=console-otel,file-otel`). These lists decide where a logger writes, not Spring Boot's
logging settings, though `logging.pattern.*` still shapes the plain appenders.

| Appender | Writes | Fields |
| :--- | :--- | :--- |
| `console-plain` (default) | stdout, plain text | Message only |
| `console-otel` | stdout, OpenTelemetry-structured JSON | All |
| `file-plain` | `dann.logging.file.path` (default `logs/dann.log`), rolled by `dann.logging.file.pattern` (`logs/dann-%d{yyyy-MM-dd}.log.gz`) | Message only |
| `file-otel` | `dann.logging.file.otel.path` (default `logs/dann-otel.json`), rolled by `dann.logging.file.otel.pattern` (`logs/dann-otel-%d{yyyy-MM-dd}.json.gz`) | All |
| `otel` | OTLP to `MANAGEMENT_OPENTELEMETRY_LOGGING_EXPORT_OTLP_ENDPOINT` | All |

A file appender writes inside the container: mount a volume at its path, or prefer stdout or `otel`, since every DANN
service is otherwise stateless.

Audit entries use ECS field names and carry an integrity chain (`event.chain.id`, `event.chain.seq`, …); verify
per chain. Mount the same
audit master key (`/run/secrets/dann-audit-master-key`) on every service and give it to the collector, so it can accept
only chains from your installation.
