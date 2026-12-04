# DANN observability: reference (`2027.0.x`)

The switches that work and the ones that look right but don't, every export setting, the actuator surface and a
Prometheus scrape config, signals worth watching, and the logging appenders and file settings. See `SKILL.md` for the
licence, the traps and the procedure.

## The switches that work at runtime

Export is **off by default**. Every service, Java or Rust, reads the same `DANN_*` names, read at startup:

| To emit… | Set | Default | Also point at a collector |
| :--- | :--- | :--- | :--- |
| **Metrics** (OTLP push) | `DANN_OBSERVABILITY_OTLP_METRICS_ENABLED=true` | `false` | `DANN_OTLP_METRICS_ENDPOINT` |
| **Traces** | `DANN_TRACING_SAMPLING_PROBABILITY` > `0.0` (e.g. `0.1`) | `0.0` | `DANN_OTLP_TRACES_ENDPOINT` |
| **Logs** (OTLP) | `otel` in an appender list (e.g. `DANN_LOGGING_APP_APPENDERS=console-plain,otel`) | not named | `DANN_OTLP_LOGS_ENDPOINT` |

## The switches that look right but do nothing

| Looks like the switch | Reality |
| :--- | :--- |
| A blank endpoint | Not an off switch. Leave the endpoints set; switch the signal off instead |

A Java service's exporters are built into its native image whatever these variables say, so the variables switch
export at container launch.

## Full export settings

| Variable | Default | Meaning |
| :--- | :--- | :--- |
| `DANN_OBSERVABILITY_OTLP_METRICS_ENABLED` | `false` | **Runtime** metrics push on/off |
| `DANN_OTLP_METRICS_ENDPOINT` | `http://localhost:4318/v1/metrics` | Metrics collector endpoint |
| `DANN_OTLP_METRICS_STEP` | `1m` | Push interval |
| `DANN_OTLP_METRICS_COMPRESSION`, `DANN_OTLP_METRICS_AGGREGATION_TEMPORALITY` | `none`, `cumulative` | `none` or `gzip`; `cumulative` or `delta` |
| `DANN_OTLP_METRICS_HEADERS_<NAME>` | | A field each push carries |
| `DANN_TRACING_SAMPLING_PROBABILITY` | `0.0` | Fraction of traces sampled (**runtime** trace on/off) |
| `DANN_OTLP_TRACES_ENDPOINT` | `http://localhost:4318/v1/traces` | Traces collector endpoint |
| `DANN_OTLP_TRACES_TRANSPORT` | `http` | `http` or `grpc`; both exporters are built in |
| `DANN_OTLP_LOGS_ENDPOINT` | `http://localhost:4318/v1/logs` | Logs collector endpoint, where the `otel` appender ships |

A value of another form, such as a probability above `1.0`, stops the start naming the variable. The other settings of
the metrics push are fixed, and a service is named by its module: no setting changes its resource attributes. The
application and access logs write at `INFO`; no setting changes a level.

The Rust services (`dann-access`, `dann-gateway`, `dann-ldap-authentication`, `dann-bankid-authentication`) also take
`DANN_MANAGEMENT_PORT` (and `DANN_MANAGEMENT_ADDRESS`) to serve the actuator on a port of its own, plain HTTP; the
server's port then answers the actuator paths `404`.

The console's own screens can export browser spans too: `DANN_FRONTEND_OTLP_TRACES_ENDPOINT` (an OTLP/HTTP trace
endpoint that accepts the console's origin cross-origin). Unset, the browser records and sends nothing.

## Actuator surface

Every service serves its actuator on `8080` (the worker only as the `schedule` daemon; `dann-controller` serves none).
Only the two probes are open; every other endpoint needs `Authorization: Bearer <DANN_SECURITY_MONITORING_TOKEN>`.

| Endpoint | Served by | Use |
| :--- | :--- | :--- |
| `/actuator/health/liveness`, `/actuator/health/readiness` | every service | Orchestrator probes (no token) |
| `/actuator/health` | every service | Aggregate health; details on the console only |
| `/actuator/health/installation` | console | The installation status (below) |
| `/actuator/prometheus` | every service | Prometheus **scrape** target |
| `/actuator/metrics`, `/actuator/info` | every service | Ad-hoc metric / `build.version` |
| `/actuator/license` | access, console, gateway, rules, the two connectors | The effective licence (see `dann-licensing`) |
| `/actuator/encryptionkeys` | every service but the relay and the OIDC proxy | The encryption keys the service holds (see `dann-field-encryption`) |

Prometheus scrape config must send the token:

```yaml
scrape_configs:
  - job_name: dann
    authorization: { credentials: "<DANN_SECURITY_MONITORING_TOKEN>" }
    metrics_path: /actuator/prometheus
    static_configs: [{ targets: ["access:8080", "console:8080", "worker:8080", "events:8080", "rules:8080", "relay:8080", "gateway:8080"] }]
```

## Signals worth watching

| Signal | What it says |
| :--- | :--- |
| `/actuator/health/installation` (console) | `schema` `OUT_OF_SERVICE`: migrations pending or no schema; `license` `DOWN`: a licence present and not valid, so the Free default applies; `breakGlass` `DOWN`: armed; `workerTasks.<task>` `DOWN`: its last run failed (`UNKNOWN`: never run) |
| `dann.console.break_glass.armed` (Prometheus `dann_console_break_glass_armed`) | `1` while break glass is armed |
| `db.client.connection.wait_time` (`db_client_connection_wait_time_seconds`) | Time waiting for a pooled database connection; rising waits are the signal to add capacity before requests fail |
| `dann.request-gate.active`, `dann.request-gate.queued`, `dann.request-gate.refused` (access) | Requests worked on, requests read and waiting their turn, and requests answered busy (`503`); a queue staying above zero means the replica is at what it serves |
| `dann.password.hashing.active`, `dann.password.hashing.queued`, `dann.password.hashing.refused` (access, console, worker) | Password hashes running and waiting, and requests answered busy (`503`) for want of a place |
| `dann.logging.dropped` (tag `dann.logging.category=app`) | Application log lines dropped because their queue was full |
| `db.client.connection.count` (tag `db.client.connection.state`, `idle` or `used`), `db.client.connection.max`, `db.client.connection.pending_requests` | The pool's connections, its bound, and the requests waiting for a connection |
| `http.server.request.duration` (`http_server_request_duration_seconds`, by `http.route`) | Every request by its route's path template, traced when sampled |

## Logging appenders (app / access / audit)

| Stream | Variable | Queue (`…_QUEUE_SIZE`) | When full |
| :--- | :--- | :--- | :--- |
| Application | `DANN_LOGGING_APP_APPENDERS` | `1024` | Lines dropped, counted |
| Access | `DANN_LOGGING_ACCESS_APPENDERS` | `2048` | Never dropped: the request waits |
| Audit | `DANN_LOGGING_AUDIT_APPENDERS` | `2048` | Never dropped: the request waits. Written only under the Audit add-on |

Each list defaults to `console-plain`, comma-separated (`DANN_LOGGING_AUDIT_APPENDERS=console-otel,file-otel`); a name
DANN does not have stops the start. These lists decide where every line goes; no setting changes a level or the plain
pattern.

| Appender | Writes | Fields |
| :--- | :--- | :--- |
| `console-plain` (default) | stdout, plain text | Message only |
| `console-otel` | stdout, OpenTelemetry-structured JSON | All |
| `file-plain` | `DANN_LOGGING_FILE_PATH` (default `logs/dann.log`), rolled daily into `logs/dann-<yyyy-MM-dd>.log.gz`; a Java service names its archives by `DANN_LOGGING_FILE_PATTERN` | Message only |
| `file-otel` | `DANN_LOGGING_FILE_OTEL_PATH` (default `logs/dann-otel.json`), rolled daily into `logs/dann-otel-<yyyy-MM-dd>.json.gz`; a Java service names its archives by `DANN_LOGGING_FILE_OTEL_PATTERN` | All |
| `otel` | OTLP to `DANN_OTLP_LOGS_ENDPOINT` | All |

A file rolls daily at midnight in the logs' zone (`TZ`, default `UTC`, which also sets the zone log times are written
in), and archives older than seven days are removed. A file appender writes inside the container: mount a volume at its path, or prefer stdout or `otel`, since every DANN
service is otherwise stateless.

Audit entries use ECS field names and carry an integrity chain (`event.chain.id`, `event.chain.seq`, …);
verify per chain. Mount the same
audit master key (`/run/secrets/dann-audit-master-key`) on every service and give it to the collector, so it can accept
only chains from your installation.
