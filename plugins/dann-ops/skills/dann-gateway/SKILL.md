---
name: dann-gateway
description: 'Run dann-gateway, the proxy for callers that already carry an access token, routes per realm in the database (browser sign-in for one app: dann-oidc-proxy). Covers licence, routing modes, routes, header rules, WebSocket, resilience. Use for: gateway will not start, route 404, token refused, WebSocket rejected, gateway 429/503.'
---

# DANN Gateway

`dann-gateway` (image `dannsoft/dann-gateway`, port `8080`) is the security proxy in front of protected systems: every
proxied request, HTTP and WebSocket, must carry a valid access token before anything downstream is called. This skill
covers DANN `2027.1.x`; stop and say so if `build.version` is outside `2027.1.x`; for a `2027.0.x` service use this
plugin's release `2027.0.0`:

```bash
curl -H "Authorization: Bearer $DANN_SECURITY_MONITORING_TOKEN" http://gateway:8080/actuator/info   # build.version
```

[reference.md](./reference.md) holds the routing-mode table, every environment variable, the responses the gateway
answers itself, the route fields, what it does to a proxied request, header rules and WebSocket client examples.

## Licence

The gateway needs **Business Advanced** (no add-on carries it). Without it, it **refuses to start** with `DANN-70007`
(`FEATURE_NOT_LICENSED`), naming the gateway. Check on the gateway while it is up, or on `dann-access`:

```bash
curl -H "Authorization: Bearer $DANN_SECURITY_MONITORING_TOKEN" http://access:8080/actuator/license
# effective: true, gateway: true
```

If `gateway` or `effective` is `false`, tell the operator first: the gateway cannot run on their licence; Business
Advanced adds it (<https://www.dann.se/pricing>). Routes can still be saved through the API in advance; the console's
Gateway screen shows a not-licensed notice, and nothing is proxied until the licence is installed and the gateway
restarted. Installing a licence: `dann-licensing`.

## Traps

1. **A gateway that will not boot is a licensing question first.** Check `/actuator/license`, then trap 3.
2. **Routes live in the database, set through the console or admin API, never in environment variables.** There is no
   routes file and no `DANN_GATEWAY_ROUTES`. A `404` with `DANN-72006` means no route for that realm, or a path that
   does not match the mode.
3. **`DANN_GATEWAY_SINGLE_REALM_ID` is required outside `MULTI_REALM`**, or the gateway refuses to start. It reads only
   `DANN_*` names: an unlisted `DANN_GATEWAY_*`
   name stops its start, naming the variable.
4. **A route accepts only tokens issued for the system it fronts.** The token's `aud` must hold the route's system's
   resource indicator; callers ask with `resource=<that resource indicator>`. A route whose system its realm does not
   hold refuses every token (log: `DANN-67002`).
5. **WebSocket: the token rides the handshake in `Sec-WebSocket-Protocol`** (`access_token, <jwt>` or
   `access_token.<jwt>`), since a browser cannot set `Authorization`. A `?access_token=` query is never read and is
   removed. A rejected upgrade with a token that works over HTTP usually means the token was in the query.
6. **Resilience is global, per replica.** One circuit breaker and one rate limiter guard every route. A `503` is often
   an open breaker protecting a failing downstream; a `429` is the rate limiter. Neither is a gateway fault.

## Routing modes

`DANN_GATEWAY_MODE`, read at startup (default `MULTI_REALM`):

- **`MULTI_REALM`**: `/gateway/{realmId}/{*path}`; one gateway fronts many realms.
- **`SINGLE_REALM`**: `/gateway/{*path}`; the realm is `DANN_GATEWAY_SINGLE_REALM_ID`.
- **`TRANSPARENT`**: `/{*path}`, no prefix; `/actuator/**`, `/favicon.ico` and `/openapi.yaml` are never proxied.

## Adding or fixing a route

1. Console **Gateway** (under system): choose the realm, set the **target URL**, choose the **system (audience)** from
   the realm's registered systems, and decide `propagate_errors` (off: a downstream error is answered `502`). By API:
   `POST /api/gateway/realms` with `{"realm_id", "url", "system_id", "propagate_errors"}`, needing
   `configure-gateway-route` and `configure-gateway-header` in the realm. With `dann`:
   `dann gateway-route create --realm acme --resource-indicator <system> --target <url>` (`dann-command-line` skill),
   and `dann gateway-header-rule` for header rules. Confirm with the operator before saving.
2. It takes effect on the next request; no restart.
3. Verify with a token the realm issued for that system, on the URL shape of the mode.

Headers the downstream needs (a fixed credential, a header to drop) are the realm's **header rules**, on each realm's
row of the Gateway screen; they need `configure-gateway-header`, reads included.

A route `404`s: check a route exists for the realm, the URL shape matches `DANN_GATEWAY_MODE`, and (outside
multi-realm) `DANN_GATEWAY_SINGLE_REALM_ID` names that realm. A `401`: the token is missing or not accepted
for this route.

## Tuning resilience

Defaults: the breaker opens after 5 downstream calls in a row fail (time out, refused, or closed before answering) and
stays open 30 s; the rate limiter admits 500 calls a second and refuses beyond that at once. Check the downstream's
health before raising the breaker threshold; loosen the rate limiter only deliberately, it protects the backend. A slow
downstream is bounded by the downstream timeouts. WebSocket handshakes are guarded; an established stream is not.

## Default action

- **Won't start:** `/actuator/license` → `gateway`; outside multi-realm, `DANN_GATEWAY_SINGLE_REALM_ID`; a variable
  the start line names as refused.
- **Route doesn't work:** the route for that realm in the console, and the URL shape against `DANN_GATEWAY_MODE`.
- **Token refused:** compare the token's `aud` with the route's system.
- **WebSocket rejected:** the token on the handshake, not the query.

Reading `/actuator/*` and the console changes nothing; saving a route is the mutating step.
