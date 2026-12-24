# DANN Gateway: reference (`2027.1.x`)

## Routing modes: `DANN_GATEWAY_MODE`

| Mode | Inbound path | Realm is… | `DANN_GATEWAY_SINGLE_REALM_ID` |
| :--- | :--- | :--- | :--- |
| `MULTI_REALM` (default) | `/gateway/{realmId}/{*path}` | taken from the path | ignored |
| `SINGLE_REALM` | `/gateway/{*path}` | the fixed realm | **required** |
| `TRANSPARENT` | `/{*path}` (except `/actuator/**`, `/favicon.ico`, `/openapi.yaml`) | the fixed realm | **required** |

Both are read at startup. The gateway refuses to start in `SINGLE_REALM`/`TRANSPARENT` when the realm id is unset or
blank.

## Environment variables

The gateway reads every setting from its one `DANN_*` environment variable; an empty value counts as unset. A duration
is `500ms`, `30s`, `1m`, a bare number of milliseconds, or ISO-8601 such as `PT5S`. A `DANN_GATEWAY_*` variable not listed here stops the start, naming it.

| Env var | Default | Meaning |
| :--- | :--- | :--- |
| `DANN_GATEWAY_MODE` | `MULTI_REALM` | Routing mode (above) |
| `DANN_GATEWAY_SINGLE_REALM_ID` | — | The fixed realm outside multi-realm |
| `DANN_GATEWAY_DOWNSTREAM_CIRCUIT_BREAKER_FAILURES` | `5` | Downstream calls in a row that fail (time out, are refused, or are closed before their answer) and open the breaker; a downstream `5xx` is an answer. Deprecated name: `DANN_GATEWAY_RESILIENCE_CIRCUIT_BREAKER_FAILURES` |
| `DANN_GATEWAY_DOWNSTREAM_CIRCUIT_BREAKER_OPEN_FOR` | `30s` | How long the breaker answers `503` before it lets one call through. Deprecated name: `DANN_GATEWAY_RESILIENCE_CIRCUIT_BREAKER_OPEN_FOR` |
| `DANN_UPSTREAM_CONNECTIONS` | `921`, all but a tenth of `DANN_SERVER_MAX_CONNECTIONS` | The most connections in use to one downstream service (scheme, host and port), for each replica; open WebSocket streams are not counted |
| `DANN_GATEWAY_DOWNSTREAM_RATE_LIMIT` | `500` | Downstream calls admitted in each period. Deprecated name: `DANN_GATEWAY_RESILIENCE_RATE_LIMITER_LIMIT_FOR_PERIOD` |
| `DANN_GATEWAY_DOWNSTREAM_RATE_LIMIT_PERIOD` | `1s` | The rate limiter's period. Deprecated name: `DANN_GATEWAY_RESILIENCE_RATE_LIMITER_LIMIT_REFRESH_PERIOD` |
| `DANN_GATEWAY_DOWNSTREAM_RATE_LIMIT_WAIT` | `0ms` | How long a call waits for the next turn (`0ms` = refuse at once). Deprecated name: `DANN_GATEWAY_RESILIENCE_RATE_LIMITER_TIMEOUT_DURATION` |
| `DANN_GATEWAY_DOWNSTREAM_CONNECT_TIMEOUT` | `5s` | How long a connection to a downstream service may take to open |
| `DANN_GATEWAY_DOWNSTREAM_RESPONSE_TIMEOUT` | `60s` | How long the answer's head may take once the request is sent |
| `DANN_GATEWAY_DOWNSTREAM_BODY_TIMEOUT` | `60s` | How long a body, the caller's or the answer's, may stall; a stalled caller is answered `408` |
| `DANN_GATEWAY_DOWNSTREAM_IDLE_CONNECTIONS` | `32` | Unused connections kept open to each downstream address; `0` keeps none. Deprecated name: `DANN_GATEWAY_DOWNSTREAM_CONNECTIONS` |
| `DANN_GATEWAY_DOWNSTREAM_CONNECTION_MAX_IDLE` | `90s` | How long an unused downstream connection is kept |
| `DANN_GATEWAY_DOWNSTREAM_TLS_CA_CERTIFICATES` | `DANN_OUTBOUND_TLS_CA_CERTIFICATES`, else the image's CA bundle | A PEM file of the certificates a downstream service's TLS is verified against |

The gateway also needs the common settings:

- the database as `DANN_DATABASE_URL` (`postgresql://host:5432/dann`, `mariadb://…`, `mysql://…` or
  `oracle://host:1521/SERVICE`; no user, password or options), `DANN_DATABASE_USERNAME` and `DANN_DATABASE_PASSWORD`, with the
  other `DANN_DATABASE_*` settings (connections, timeouts, TLS) as on `dann-access`;
- the same `DANN_ENCRYPT_KEY` (and field-level encryption settings) as the other services;
- `DANN_SECURITY_MONITORING_TOKEN`, and a Business Advanced licence mounted at `/run/secrets/dann-license-key`;
- nothing else about authentication: `DANN_SECURITY_ENABLED` is accepted and changes nothing, since every proxied
  request is authenticated whatever its value;
- optionally TLS on its port (`DANN_SERVER_TLS_CERTIFICATE`, `DANN_SERVER_TLS_PRIVATE_KEY`, both PEM, the key
  unencrypted), a management port (`DANN_MANAGEMENT_PORT`), logging (`DANN_LOGGING_*`) and OpenTelemetry
  (`DANN_TRACING_SAMPLING_PROBABILITY`, `DANN_OTLP_*`, `DANN_OBSERVABILITY_OTLP_METRICS_ENABLED`);
- optionally `DANN_OUTBOUND_TLS_CA_CERTIFICATES` (a PEM file of the certificates outbound calls are verified against,
  in place of the image's CA bundle), `DANN_SERVER_MAX_CONNECTIONS` (`1024`, fewer under a memory limit),
  `DANN_SERVER_IDLE_TIMEOUT` (`75s`; keep it above the load balancer's idle timeout) and `DANN_MEMORY_LIMIT` (the
  container's memory limit; `256MB`, `1GB` or a number of bytes, set where the platform does not show the container
  its limit).

See `dann-deployment`, `dann-observability` and `dann-licensing`. The image has no shell: a command probe runs
`/dann-gateway probe liveness` or `/dann-gateway probe readiness`.

## Responses the gateway answers itself

| Status | Means |
| :--- | :--- |
| `401` | The token is missing or not accepted for this route |
| `404` with `DANN-72006` | No route for that realm, or a path that names no realm |
| `408` with `DANN-72009` | The caller's body stalled longer than `DANN_GATEWAY_DOWNSTREAM_BODY_TIMEOUT` |
| `429` with `DANN-67008` | The rate limiter refused the call |
| `502` with `DANN-67007` | The downstream failed, or answered an error while the route does not pass errors through |
| `503` with `Retry-After` | The circuit breaker is open; its opening is logged once with `DANN-67003` (`DOWNSTREAM_BREAKER_OPEN`) |
| `503` with `Retry-After: 1` | Every connection to the downstream service is in use, logged once with `DANN-67009` (`DOWNSTREAM_CONNECTIONS_IN_USE`); the body carries `DANN-67003` |
| An error with `DANN-70007` (`FEATURE_NOT_LICENSED`) in the log | The licence does not cover the gateway; every proxied request is refused until a valid licence is installed and the gateway restarted |

## Routes: stored per realm, set through the console

There is **no routes file or routes env var**. A realm's route is stored in the database and set through the console
(Gateway screen) or `POST /api/gateway/realms`; `GET /api/gateway/realms` lists every realm the admin may see, with or
without a route. Saving needs `configure-gateway-route` and `configure-gateway-header` in the realm.

| Field | Meaning |
| :--- | :--- |
| `realm_id` | The realm the route belongs to; the `{realmId}` of a multi-realm path |
| `url` | The downstream base URL; the rest of the inbound path and the query are appended unchanged |
| `system_id` | The system the route fronts; required. A token passes only when its `aud` holds that system's resource indicator; a route whose system the realm does not hold refuses every token |
| `propagate_errors` | `true`: downstream status, headers and body pass through. `false` (default): a downstream error is answered `502` |

## What the gateway does to a proxied request

- Sets `X-Forwarded-For` to the address it received the request from, and `X-Forwarded-Proto` / `X-Forwarded-Host` to
  the scheme and host the request arrived on, **replacing** what the client sent; removes a client's `Forwarded`
  header. Where it does not know a value, it removes that header. It appends its own entry to `Via`.
- Strips hop-by-hop headers in both directions. A WebSocket handshake keeps its own headers, less the token-carrying
  `Sec-WebSocket-Protocol` values and the `access_token` query parameter.
- Applies the realm's header rules after that, so a rule may still replace or remove the forwarding headers. A realm
  without rules forwards the request's own headers.

## Header rules

A realm's header rules change the request headers sent downstream, on every proxied HTTP request and WebSocket
handshake. They are set on the console's Gateway screen (each realm's row) or through
`/api/gateway/realms/{realm_id}/headers` and `/api/gateway/realms/{realm_id}/subject-headers`, with
`configure-gateway-header` in the realm, reads included.

- **Realm-wide** rules apply to every request in the realm; **subject** rules only to requests whose token's `sub`
  names that subject, after the realm-wide ones. Rules of one kind apply in no defined order among themselves.
- Each rule names a header and one mode: `REPLACE` (set the value in place of the request's), `ADD` (add the value
  beside the request's) or `REMOVE` (no value).
- Refused names, in any letter case: `Host`, the hop-by-hop headers (`Connection`, `Keep-Alive`,
  `Proxy-Authenticate`, `Proxy-Authorization`, `TE`, `Trailer`, `Transfer-Encoding`, `Upgrade`) and every
  `Sec-WebSocket-*` header. `Authorization` and the `X-Forwarded-*` headers may be named.
- A value is at most 255 characters, with no control character but a tab and no whitespace at either end.
- A subject rule names a person the realm holds; removing that person removes their rules.
- No audit entry or log line carries a rule's value.

## WebSocket clients

Browsers cannot set an `Authorization` header on the WebSocket API, so the access token rides the handshake in
`Sec-WebSocket-Protocol`, read where the handshake carries no `Authorization`:

```js
// Sec-WebSocket-Protocol: "access_token", then the token (or one value "access_token.<jwt>")
new WebSocket("wss://gw.example.com/gateway/acme/socket", ["access_token", jwt]);
```

A token in the query (`?access_token=`) is **never read** (OAuth 2.1 forbids it) and is removed before the handshake
is forwarded. The gateway strips the token-carrying `Sec-WebSocket-Protocol` values; where the downstream's `101`
selects no subprotocol, the gateway's `101` selects `access_token`, which the client offered. A missing or invalid
token means the **handshake is rejected** (a non-`101` response), never a connected-then-closed socket. Once
upgraded, the stream is passed through byte for byte and an idle stream is never closed. Use a short-lived token.
