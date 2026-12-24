# DANN OIDC proxy: reference (`2027.1.x`)

The codes are on <https://dann.se/docs/error-codes#dann-oidc-proxy>.

## Environment

Every value is an environment variable; an empty or blank value counts as unset. A missing required value stops the
start with `DANN-69001`, and a value the proxy cannot use with `DANN-69002`. The line names the variable and the form it
takes, never its value. A duration is `500ms`, `30s`, a bare number of milliseconds, or ISO-8601 such as `PT30S`.

### Required

| Variable | Form |
| :--- | :--- |
| `DANN_OIDC_PROXY_ISSUER` | The realm's issuer, an `https` URL with no query or fragment, such as `https://id.example.com/realms/acme`; compared exactly as written |
| `DANN_OIDC_PROXY_CLIENT_ID` | The `client_id` of the proxy's application user |
| `DANN_OIDC_PROXY_UPSTREAM` | The application's address, `http` or `https` with no path, query or fragment, such as `http://localhost:3000` |
| `DANN_OIDC_PROXY_PUBLIC_URL` | Where browsers reach the proxy, in the same form; the redirect URI is this followed by `/.dann-oidc-proxy/callback` |

### The proxy's own settings

| Variable | Default | Meaning |
| :--- | :--- | :--- |
| `DANN_OIDC_PROXY_CLIENT_SECRET` | none: a public client, PKCE only | The application user's secret |
| `DANN_OIDC_PROXY_COOKIE_KEY` | a new key at every start, with `DANN-69003` | 32 bytes in base64 (`openssl rand -base64 32`), the same on every replica |
| `DANN_OIDC_PROXY_SCOPES` | `openid profile email` | Space-separated, `openid` among them; `offline_access` is never sent |
| `DANN_OIDC_PROXY_IDENTITY` | `header` | `header`, `basic`, `bearer` or `none`, any letter case |
| `DANN_OIDC_PROXY_IDENTITY_HEADER` | `X-Dann-Subject` | The header in `header` mode, such as `Remote-User` |
| `DANN_OIDC_PROXY_IDENTITY_CLAIM` | `sub` | `sub`, or `email` (sent only while verified); no other claim |
| `DANN_OIDC_PROXY_BASIC_PASSWORD` | empty | The password in `basic` mode |
| `DANN_OIDC_PROXY_CLAIM_HEADERS` | none | Extra claims as headers, `email=X-Dann-Email,name=X-Dann-Name` |
| `DANN_OIDC_PROXY_FORWARD_ACCESS_TOKEN` | `false` | `true` also sends `Authorization: Bearer` with the access token; refused beside `basic` |
| `DANN_OIDC_PROXY_AUDIENCE` | none: every bearer token is refused | The system's `resource_indicator`, to admit API callers; never the issuer |
| `DANN_OIDC_PROXY_ISSUER_TLS_CA_CERTIFICATES` | `DANN_OUTBOUND_TLS_CA_CERTIFICATES`, else the image's bundle | A PEM file of CA certificates for the issuer alone |
| `DANN_OIDC_PROXY_UPSTREAM_TLS_CA_CERTIFICATES` | the same | For an `https` application alone; beside an `http` upstream it stops the start |

A header named in `DANN_OIDC_PROXY_IDENTITY_HEADER` or `DANN_OIDC_PROXY_CLAIM_HEADERS` may not be one the proxy sets or
strips itself: `Host`, hop-by-hop headers, `Sec-WebSocket-*`, `X-Forwarded-*`, `Forwarded`, `Cookie`,
`Content-Length`, and `Authorization` when the proxy sends it. Two claims never share a header, and no claim header
repeats the identity header.

### Sessions in Redis

Read only with `DANN_OIDC_PROXY_SESSION_STORE=redis`. A Redis variable set beside `cookie` stops the start with
`DANN-69002`.

| Variable | Default | Meaning |
| :--- | :--- | :--- |
| `DANN_OIDC_PROXY_SESSION_STORE` | `cookie` | `cookie` or `redis`; back-channel logout needs `redis` |
| `DANN_OIDC_PROXY_REDIS_URL` | none (required for `redis`, `DANN-69001`) | `redis://` or `rediss://` (TLS), host, optional port and database number, such as `rediss://redis.internal:6379/0`; no credentials. Redis 7.0 or later |
| `DANN_OIDC_PROXY_REDIS_PASSWORD` | none | The `requirepass` or ACL user's password |
| `DANN_OIDC_PROXY_REDIS_USERNAME` | none | The ACL user; only beside a password |
| `DANN_OIDC_PROXY_REDIS_KEY_PREFIX` | `dann-oidc-proxy:` | Lets several proxies share one Redis; at most 64 printable characters, no spaces |
| `DANN_OIDC_PROXY_REDIS_TLS_CA_CERTIFICATES` | `DANN_OUTBOUND_TLS_CA_CERTIFICATES`, else the image's bundle | For a `rediss://` Redis alone; beside `redis://` it stops the start |

The ACL user needs only these commands on its own keys:

```text
user dann-oidc-proxy on >your-password ~dann-oidc-proxy:* -@all +get +set +del +sadd +srem +smembers +pexpire +multi +exec +ping +select
```

The proxy starts while Redis is still starting. Redis not answering makes requests that need a session `503` with
`DANN-69043`; the proxy stays ready.

### Resilience

A breaker guards calls to the application, another those to `dann-access`, and a rate limiter every proxied request,
one of each per replica. The breaker settings hold for both breakers.

| Variable | Default | Meaning |
| :--- | :--- | :--- |
| `DANN_OIDC_PROXY_UPSTREAM_CIRCUIT_BREAKER_FAILURES` | `5` | Calls in a row that get no answer and open the breaker; an error the application answers does not count, a `5xx` from `dann-access` does. Deprecated name: `DANN_OIDC_PROXY_RESILIENCE_CIRCUIT_BREAKER_FAILURES` |
| `DANN_OIDC_PROXY_UPSTREAM_CIRCUIT_BREAKER_OPEN_FOR` | `30s` | How long an open breaker answers `503`, the application's with `Retry-After`. Deprecated name: `DANN_OIDC_PROXY_RESILIENCE_CIRCUIT_BREAKER_OPEN_FOR` |
| `DANN_UPSTREAM_CONNECTIONS` | `921`, all but a tenth of `DANN_SERVER_MAX_CONNECTIONS` | The most connections in use to the application, and to `dann-access`; open WebSocket streams are not counted. A request beyond it is answered `503`, and `DANN-69057` is logged once |
| `DANN_OIDC_PROXY_UPSTREAM_CONNECT_TIMEOUT` | `5s` | How long a connection to the application may take to open |
| `DANN_OIDC_PROXY_UPSTREAM_RESPONSE_TIMEOUT` | `60s` | How long the head of the application's answer may take once the request is sent; one not in time is `502` with `DANN-69033`, a failure the breaker counts |
| `DANN_OIDC_PROXY_UPSTREAM_BODY_TIMEOUT` | `60s` | How long a body, the client's or the application's answer, may stall; a stalled client is answered `408` with `DANN-69049` |
| `DANN_OIDC_PROXY_UPSTREAM_RATE_LIMIT` | `500` | Requests admitted each period. Deprecated name: `DANN_OIDC_PROXY_RESILIENCE_RATE_LIMITER_LIMIT_FOR_PERIOD` |
| `DANN_OIDC_PROXY_UPSTREAM_RATE_LIMIT_PERIOD` | `1s` | The period. Deprecated name: `DANN_OIDC_PROXY_RESILIENCE_RATE_LIMITER_LIMIT_REFRESH_PERIOD` |
| `DANN_OIDC_PROXY_UPSTREAM_RATE_LIMIT_WAIT` | `0ms` | How long a request over the limit waits; `0ms` refuses at once with `429`. Deprecated name: `DANN_OIDC_PROXY_RESILIENCE_RATE_LIMITER_TIMEOUT_DURATION` |

Every value but `DANN_OIDC_PROXY_UPSTREAM_RATE_LIMIT_WAIT` must be greater than zero. A deprecated name that is set is
read while its setting is unset, and the start logs `DANN-69056` naming both.

### Shared names

| Variable | Default | Meaning |
| :--- | :--- | :--- |
| `DANN_SERVER_ADDRESS` | `0.0.0.0` | The main listener's IP address |
| `DANN_SERVER_PORT` | `8080` | The main listener's port |
| `DANN_SERVER_MAX_CONNECTIONS` | `1024`, fewer under a memory limit | Most connections held open at once |
| `DANN_SERVER_IDLE_TIMEOUT` | `75s` | How long a connection waits for its next request |
| `DANN_MANAGEMENT_PORT` | none: probes on the main port only, no metrics | The management listener's port, such as `8081` |
| `DANN_MANAGEMENT_ADDRESS` | `DANN_SERVER_ADDRESS` | Its IP address; read only with the port |
| `DANN_PROCESSORS` | every processor the container gives | Processors the proxy sizes itself by, at least `1` |
| `DANN_MEMORY_LIMIT` | the container's memory limit | Memory the proxy keeps within: `256MB`, `1GB` or a number of bytes (`256Mi` is not accepted). Set it where the platform does not show the container its limit |
| `DANN_OUTBOUND_TLS_CA_CERTIFICATES` | the image's CA bundle | A PEM file of CA certificates for every connection that names none of its own |
| `DANN_SECURITY_MONITORING_TOKEN` | none: metrics answered to no one | The bearer token a scraper sends |

Accepted and not read, since the proxy pushes no metrics, takes no licence and serves no OpenAPI description:
`DANN_OBSERVABILITY_OTLP_METRICS_ENABLED`, every `DANN_OTLP_METRICS_*`, `DANN_LICENSE_KEY`, `DANN_LICENSE_KEY_FILE`,
`DANN_OPENAPI_CORS_ENABLED`, `DANN_OPENAPI_CORS_ALLOWED_ORIGINS`, and `TZ` (its logs are in UTC).

Stop the start with `DANN-69002`: any `DANN_OIDC_PROXY_*` name not on this page, and
`DANN_SERVER_TLS_CERTIFICATE` or `DANN_SERVER_TLS_PRIVATE_KEY`.

### Audit, logs and traces

| Variable | Default | Meaning |
| :--- | :--- | :--- |
| `DANN_AUDIT_ENABLED` | `true` | Whether the proxy keeps an audit trail |
| `DANN_LOGGING_AUDIT_APPENDERS` | `console-plain` | Where the trail goes |
| `DANN_LOGGING_APP_APPENDERS` | `console-plain` | Where application lines go |
| `DANN_LOGGING_ACCESS_APPENDERS` | none: no access log | Where the access log goes |
| `DANN_LOGGING_AUDIT_QUEUE_SIZE`, `DANN_LOGGING_APP_QUEUE_SIZE`, `DANN_LOGGING_ACCESS_QUEUE_SIZE` | `2048`, `1024`, `2048` | Lines each queue holds |
| `DANN_LOGGING_FILE_PATH` | `logs/dann.log` | The file `file-plain` writes |
| `DANN_LOGGING_FILE_OTEL_PATH` | `logs/dann-otel.json` | The file `file-otel` writes |
| `DANN_AUDIT_MASTER_KEY_FILE` | `/run/secrets/dann-audit-master-key` | The audit master key, the same as the other services' |
| `DANN_AUDIT_MASTER_KEY` | none | The key, if no file is mounted |
| `DANN_TRACING_SAMPLING_PROBABILITY` | `0.0` | Share of requests traced, `0.0` to `1.0` |
| `DANN_OTLP_TRACES_ENDPOINT` | `http://localhost:4318/v1/traces` | OTLP/HTTP traces endpoint |
| `DANN_OTLP_TRACES_TRANSPORT` | `http` | Only `http`; `grpc` stops the start while tracing is on |
| `DANN_OTLP_LOGS_ENDPOINT` | `http://localhost:4318/v1/logs` | Where the `otel` appender sends |

Appenders are `console-plain`, `console-otel`, `file-plain`, `file-otel` and `otel`, comma-separated; an unknown name
stops the start. Audit and access entries are never dropped. To write files, mount a directory writable by user
`65532` and point the path at it. The trail on with no audit master key logs `DANN-69024`.

## Registration in the realm

The proxy is the application user of one system in the realm its issuer names.

| Where | Field | Value |
| :--- | :--- | :--- |
| System | `resource_indicator` | The application's resource indicator, such as `https://app.example.com/api`; set it as `DANN_OIDC_PROXY_AUDIENCE` to admit API callers |
| System | `redirect_uris` | `<public URL>/.dann-oidc-proxy/callback` |
| System | `response_types` | `["code"]` |
| System | `post_logout_redirect_uris` | `<public URL>/`, the root with its slash |
| System | `frontchannel_logout_uri` | `<public URL>/.dann-oidc-proxy/frontchannel-logout` |
| System | `frontchannel_logout_session_required` | `true`, so that the realm sends `iss` and `sid` |
| System | `backchannel_logout_uri` | `<public URL>/.dann-oidc-proxy/backchannel-logout`, only with sessions in Redis |
| Application user | `client_id` | Generated; set it as `DANN_OIDC_PROXY_CLIENT_ID` |
| Application user | secret | Generated, answered once; set it as `DANN_OIDC_PROXY_CLIENT_SECRET`, or use a public credential and no secret |
| Application user | `logout` | `true` (`PUT …/protected-systems/application-users/logout`) |

The realm's grants decide who reaches the system; the proxy adds no rule of its own. Back-channel logout is delivered
by `dann-events`, which must be running with events on, to an `http` or `https` address the delivery can reach.

## The proxy's own paths

Everything under `/.dann-oidc-proxy/` is the proxy's and is never forwarded.

| Path | Methods | Use |
| :--- | :--- | :--- |
| `/.dann-oidc-proxy/callback` | `GET`, `HEAD` | The redirect URI |
| `/.dann-oidc-proxy/logout` | `GET`, `HEAD`, `POST` | Where a logout link points |
| `/.dann-oidc-proxy/frontchannel-logout` | `GET`, `HEAD` | The front-channel logout URI |
| `/.dann-oidc-proxy/backchannel-logout` | `POST`, with sessions in Redis | The back-channel logout URI |
| `/.dann-oidc-proxy/health/liveness`, `/.dann-oidc-proxy/health/readiness` | `GET`, `HEAD` | Probes on the main port |

Another path under `/.dann-oidc-proxy/` is `404` with `DANN-69038`; a method a path does not take is `405` with
`DANN-69039` and `Allow`.

## What the application receives

| `DANN_OIDC_PROXY_IDENTITY` | The application receives |
| :--- | :--- |
| `header` | The identity in the identity header (`X-Dann-Subject`) |
| `basic` | `Authorization: Basic` of the identity and `DANN_OIDC_PROXY_BASIC_PASSWORD` |
| `bearer` | Only `Authorization: Bearer` with the access token |
| `none` | No identity |

- Claim headers from `DANN_OIDC_PROXY_CLAIM_HEADERS` are sent in every mode; a claim that is not a string is sent as its
  JSON text, and an absent one sends no header.
- A client's own copy of the identity header, a claim header or `X-Forwarded-*`/`Forwarded` never reaches the
  application.
- The proxy sets `X-Forwarded-For` (the hop that connected), `X-Forwarded-Host` (the public URL's host) and
  `X-Forwarded-Proto` (the public URL's scheme), and appends `Via`.
- The application receives its own address in `Host`, and never the proxy's cookies.
- WebSocket upgrades pass through once the application answers `101`.
- A bearer caller's own `Authorization` header is removed; in `bearer` mode, or with
  `DANN_OIDC_PROXY_FORWARD_ACCESS_TOKEN=true`, the application receives that caller's token.

## Probes and metrics

| Listener | Path | Answer |
| :--- | :--- | :--- |
| Main | `/.dann-oidc-proxy/health/liveness` | `200` while running |
| Main | `/.dann-oidc-proxy/health/readiness` | `200` when ready; `503` while stopping, or while the audit trail is not available |
| Management | `/actuator/health/liveness`, `/actuator/health/readiness` | The same |
| Management | `/actuator/prometheus` | Metrics, to `Authorization: Bearer $DANN_SECURITY_MONITORING_TOKEN`; otherwise `401` with `DANN-69042` |
| Management | anything else | `404` with `DANN-69041` |

Without `DANN_MANAGEMENT_PORT`, `/actuator/prometheus` on the main port is the application's path like any other.

```yaml
# Kubernetes, HTTP probes on the management listener
env:
  - name: DANN_MANAGEMENT_PORT
    value: "8081"
ports:
  - name: management
    containerPort: 8081
livenessProbe:
  httpGet: { path: /actuator/health/liveness, port: management }
readinessProbe:
  httpGet: { path: /actuator/health/readiness, port: management }
---
# Kubernetes, the command (the image has no shell)
livenessProbe:
  exec: { command: ["/dann-oidc-proxy", "probe", "liveness"] }
readinessProbe:
  exec: { command: ["/dann-oidc-proxy", "probe", "readiness"] }
---
# Prometheus
scrape_configs:
  - job_name: dann-oidc-proxy
    metrics_path: /actuator/prometheus
    authorization: { type: Bearer, credentials_file: /etc/prometheus/dann-monitoring-token }
    static_configs:
      - targets: ["app-proxy.internal:8081"]
```

Docker's health check: `HEALTHCHECK --interval=10s --timeout=3s CMD ["/dann-oidc-proxy", "probe", "readiness"]`. The
probe command exits `0` on `200` within two seconds, else `1` with `DANN-69005`.

| Metric | Counts |
| :--- | :--- |
| `http_server_request_duration_seconds` | Every request on the main listener, labelled by `dann_oidc_proxy_route` (`proxied`, `sign_in`, `callback`, `logout`, `frontchannel_logout`, `backchannel_logout`, `api_bearer`, `probe`, `unknown_reserved`) |
| `http_client_request_duration_seconds` | Every call to the application |
| `dann_oidc_proxy_refusals_total` | Audited refusals, by `denial_reason` |
| `dann_oidc_proxy_sign_ins_total` | Completed sign-ins |
| `dann_oidc_proxy_logouts_total` | Sessions ended through logout or front-channel logout |
| `dann_oidc_proxy_rate_limiter_refused_total` | Requests answered `429` |
| `dann_oidc_proxy_circuit_breaker_state` | `1` for the state of the application's breaker (`closed`, `open`, `half_open`) |
| `dann_oidc_proxy_circuit_breaker_opened_total` | Times the application's breaker opened |
| `dann_oidc_proxy_connections_active` | Open connections on the main listener |
| `dann_oidc_proxy_audit_queued` | Audit entries waiting to be written |
| `process_*` | CPU time, start time, uptime, open files, resident memory |
