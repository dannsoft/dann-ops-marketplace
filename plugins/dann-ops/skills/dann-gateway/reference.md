# DANN Gateway: reference (`2026.0.x`)

Routing modes, environment, the route model, what the gateway does to a proxied request, and WebSocket connection
examples. See `SKILL.md` for the licence, the traps and the procedure.

## Routing modes: `DANN_GATEWAY_MODE`

| Mode | Inbound path | Realm is… | `DANN_GATEWAY_SINGLE_REALM_ID` |
| :--- | :--- | :--- | :--- |
| `MULTI_REALM` (default) | `/gateway/{realmId}/{*path}` | taken from the path | ignored |
| `SINGLE_REALM` | `/gateway/{*path}` | the fixed realm | **required** |
| `TRANSPARENT` | `/{*path}` (except `/actuator/**`, `/favicon.ico`, `/openapi.yaml`) | the fixed realm | **required** |

Both values are read at startup by the running service, so they switch at container launch without a rebuild. The
gateway refuses to start in `SINGLE_REALM`/`TRANSPARENT` when the realm id is unset or blank.

## Environment variables

| Env var | Property | Default | Meaning |
| :--- | :--- | :--- | :--- |
| `DANN_GATEWAY_MODE` | `dann.gateway.mode` | `MULTI_REALM` | Routing mode (above) |
| `DANN_GATEWAY_SINGLE_REALM_ID` | `dann.gateway.single-realm-id` | — | The fixed realm outside multi-realm |
| `DANN_GATEWAY_RESILIENCE_CIRCUITBREAKER_FAILURERATETHRESHOLD` | `dann.gateway.resilience.circuit-breaker.failure-rate-threshold` | `50` | % failures in the window that opens the breaker |
| `DANN_GATEWAY_RESILIENCE_CIRCUITBREAKER_SLIDINGWINDOWSIZE` | `…circuit-breaker.sliding-window-size` | `10` | Calls in the rolling window |
| `DANN_GATEWAY_RESILIENCE_CIRCUITBREAKER_MINIMUMNUMBEROFCALLS` | `…circuit-breaker.minimum-number-of-calls` | `5` | Calls before the rate is evaluated |
| `DANN_GATEWAY_RESILIENCE_CIRCUITBREAKER_WAITDURATIONINOPENSTATE` | `…circuit-breaker.wait-duration-in-open-state` | `30s` | How long the breaker stays open before half-open |
| `DANN_GATEWAY_RESILIENCE_RATELIMITER_LIMITFORPERIOD` | `…rate-limiter.limit-for-period` | `500` | Permits per refresh period |
| `DANN_GATEWAY_RESILIENCE_RATELIMITER_LIMITREFRESHPERIOD` | `…rate-limiter.limit-refresh-period` | `1s` | Refresh period |
| `DANN_GATEWAY_RESILIENCE_RATELIMITER_TIMEOUTDURATION` | `…rate-limiter.timeout-duration` | `0ms` | How long a call waits for a permit (`0ms` = refuse at once) |

The gateway also needs the common settings: `SPRING_R2DBC_URL` / `_USERNAME` / `_PASSWORD`, the same
`DANN_ENCRYPT_KEY` (and field-level encryption settings) as the other services, `DANN_SECURITY_MONITORING_TOKEN`, and a
Business Advanced licence mounted at `/run/secrets/dann-license-key` (see `dann-deployment` and `dann-licensing`).

## Responses the gateway answers itself

| Status | Means |
| :--- | :--- |
| `401` | The token is missing or not accepted for this route |
| `404` `realm <id> not found` | No route for that realm, or a path that names no realm |
| `429` | The rate limiter refused the call |
| `502` | The downstream failed, or answered an error while the route does not pass errors through |
| `503` | The circuit breaker is open |
| An error with `DANN-70007` (`FEATURE_NOT_LICENSED`) in the log | The licence stopped granting the gateway while it ran; every proxied request is refused until a valid licence is installed and the gateway restarted |

## Routes: stored per realm, set through the console

There is **no routes file or routes env var**. A realm's route is stored in the database and set through the console
(Gateway screen) or `POST /api/gateway/realms`; `GET /api/gateway/realms` lists every realm the admin may see, with or
without a route. Saving needs `configure-gateway-route` and `configure-gateway-header` in the realm.

| Field | Meaning |
| :--- | :--- |
| `realm_id` | The realm the route belongs to; the `{realmId}` of a multi-realm path |
| `url` | The downstream base URL; the rest of the inbound path and the query are appended unchanged |
| `system_id` | The system the route fronts. A token passes only when its `aud` names that system's resource indicator. **Empty means no audience check** |
| `propagate_errors` | `true`: downstream status, headers and body pass through. `false` (default): a downstream error is answered `502` |

## What the gateway does to a proxied request

- Sets `X-Forwarded-For` to the address it received the request from, and `X-Forwarded-Proto` / `X-Forwarded-Host` to
  the scheme and host the request arrived on, **replacing** what the client sent; removes a client's `Forwarded`
  header.
- Strips hop-by-hop and handshake headers in both directions.
- Applies the realm's request-header rules after that (add, replace or remove a header, per realm and per subject),
  so a rule may still replace or remove the forwarding headers. The 2026.0.x console has no screen or API call for
  these rules; a realm without rules forwards the request's own headers.

## WebSocket clients

Browsers cannot set an `Authorization` header on the WebSocket API, so the access token rides the handshake in one of
two channels (the query parameter wins if both are present; a handshake that already carries `Authorization` is left
as it is):

```js
// 1) query parameter
new WebSocket("wss://gw.example.com/gateway/acme/socket?access_token=" + jwt);

// 2) Sec-WebSocket-Protocol: "access_token", then the token (or one value "access_token.<jwt>")
new WebSocket("wss://gw.example.com/gateway/acme/socket", ["access_token", jwt]);
```

The gateway promotes the token to `Authorization: Bearer <jwt>` and strips the
token-carrying `Sec-WebSocket-Protocol` header. A missing or invalid token means the **handshake is rejected** (a
non-`101` response), never a connected-then-closed socket. Use a short-lived token: a query parameter can end up in
logs on the way.
