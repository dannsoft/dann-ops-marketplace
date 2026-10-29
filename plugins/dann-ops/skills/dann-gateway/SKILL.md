---
name: dann-gateway
description: 'Run the DANN Gateway: its licence (Business Advanced), routing modes (MULTI_REALM / SINGLE_REALM / TRANSPARENT), gateway routes and the system each one fronts, WebSocket handshake authentication, and resilience (circuit breaker / rate limiter). Use when the gateway will not start, a route 404s or proxies to the wrong backend, a token is refused at the gateway, a WebSocket upgrade is rejected, or when tuning the circuit breaker / rate limiter. Triggers on: "gateway won''t start", "Gateway feature is not enabled", "DANN_GATEWAY_MODE", "single realm id", "transparent mode", "gateway route not found", "add a gateway route", "gateway audience", "websocket handshake rejected", "access_token query param", "circuit breaker", "rate limiter", "gateway 502", "gateway 503", "gateway 429".'
---

# DANN Gateway

Applies to DANN `2026.0.x`. `dann-gateway` (image `dannsoft/dann-gateway`, port `8080`) is the security proxy in front
of protected systems: every proxied request, HTTP and WebSocket, must carry a valid access token before anything
downstream is called. Confirm the version you are touching first:

```bash
curl -H "Authorization: Bearer $DANN_SECURITY_MONITORING_TOKEN" http://gateway:8080/actuator/info   # build.version
```

## Licence

**The gateway needs Business Advanced.** Like the two packaged connectors, it **refuses to start** without its
licence, where dann-access and the console start on the Free default and refuse the gated act. It stops at startup with
`Gateway feature is not enabled in the current license.` and issues nothing. Business Advanced also includes the Audit
add-on, so the gateway's refusals reach the audit trail.

Check it on any service that serves the licence endpoint (the gateway itself while it is up, or `dann-access`):

```bash
curl -H "Authorization: Bearer $DANN_SECURITY_MONITORING_TOKEN" http://access:8080/actuator/license
# effective: true, gateway: true
```

If `gateway` is `false` (or `effective` is `false`), tell the operator first, in plain words: the gateway cannot run
on their licence, and the smallest thing that adds it is **Business Advanced** (pricing at
<https://www.dann.se/pricing>; there is no add-on for the gateway). The console accepts a gateway route without the
licence, so routes can be prepared in advance through the API, but the console's Gateway screen shows a not-licensed
notice instead of its form, and nothing is proxied until the licence is installed and the gateway restarted. The
`dann-licensing` skill covers installing and verifying a licence.

## Read this first: the traps

1. **A gateway that will not boot is a licensing question first.** Check `gateway: true` and `effective: true` in
   `/actuator/license` before anything else; then trap 3.
2. **Routes live in the database, administered through the console, never in environment variables.** There is no
   routes file and no `DANN_GATEWAY_ROUTES`. A route belongs to a realm: the realm's id, the **target URL** to proxy
   to, the **system it fronts**, and whether downstream errors pass through. A `404 realm <id> not found` from the
   gateway means no route exists for that realm, not a configuration-file problem.
3. **`DANN_GATEWAY_SINGLE_REALM_ID` is required outside `MULTI_REALM`.** In `SINGLE_REALM` or `TRANSPARENT` the gateway
   refuses to start unless it is set.
4. **A route that names no system checks no audience.** The gateway checks that `aud` names the fronted system **only when the route names one**. Without it, any valid
   token of the realm passes, whatever system it was issued for. Always choose the system on the route; callers then
   ask for their token with `resource=<that system's resource indicator>`.
5. **WebSocket handshakes cannot carry an `Authorization` header from a browser.** The token rides the handshake as
   `?access_token=<jwt>` or in `Sec-WebSocket-Protocol` (`access_token, <jwt>` or `access_token.<jwt>`). A rejected
   upgrade (non-`101`) with a token that works over HTTP usually means the client did not send it on the handshake.
6. **Resilience is global, per replica.** One circuit breaker and one rate limiter guard every route. A `503` is often
   an **open circuit breaker** protecting a failing downstream; a `429` is the rate limiter. Copy the long environment
   names from [reference.md](./reference.md): a typo silently leaves the default in place.

## Routing modes

Set with `DANN_GATEWAY_MODE` (default `MULTI_REALM`), read at startup; full path shapes in
[reference.md](./reference.md):

- **`MULTI_REALM`**: `/gateway/{realmId}/{*path}`; the realm comes from the path. One gateway fronts many realms.
- **`SINGLE_REALM`**: `/gateway/{*path}`; the realm is `DANN_GATEWAY_SINGLE_REALM_ID`.
- **`TRANSPARENT`**: `/{*path}`; DANN sits directly in front of one service with no path prefix. The gateway's own
  `/actuator/**`, `/favicon.ico` and `/openapi.yaml` are never proxied.

## Adding or fixing a route

1. *(Business Advanced; without it the screen shows the not-licensed notice.)* In the console, **Gateway** (under
   system): choose the realm, set the **target URL**, choose the **system (audience)** the route fronts from the
   realm's registered systems, and decide whether downstream errors pass through (`propagate_errors`; off, a
   downstream error is answered `502`). By automation: `POST /api/gateway/realms` with
   `{"realm_id", "url", "system_id", "propagate_errors"}`; it needs `configure-gateway-route` and
   `configure-gateway-header` in the realm.
2. It takes effect on the next request: no gateway restart, no environment change.
3. Verify with a token the realm issued for that system: `/gateway/{realmId}/...` (multi-realm), `/gateway/...`
   (single realm) or `/...` (transparent).

If a route 404s: confirm a route exists for that realm, that `DANN_GATEWAY_MODE` matches the URL shape the client
uses, and (outside multi-realm) that `DANN_GATEWAY_SINGLE_REALM_ID` names the realm that has the route. If it answers
`401`: the token is missing or not accepted for this route.

## Tuning resilience

Defaults: the breaker opens at 50% failures over a 10-call window (after at least 5 calls) and stays open 30 s; the
rate limiter allows 500 requests per second and rejects at once beyond that. Check the downstream's health before
raising the breaker threshold. Loosen the rate limiter only deliberately: it protects the backend. WebSocket
handshakes are guarded at connection time; an established stream is not.

## Default action

For "gateway won't start": (1) `/actuator/license` → is `gateway` effective? (2) outside multi-realm, is
`DANN_GATEWAY_SINGLE_REALM_ID` set? For "route doesn't work": confirm the route for that realm in the console and that
the URL shape matches `DANN_GATEWAY_MODE`. For "token refused": compare the token's `aud` with the route's system. For
"WebSocket rejected": confirm the client sends the token on the handshake. Reading `/actuator/*` and the console changes
nothing; saving a route is the mutating step: confirm it with the operator.

## Invariants (these survive releases)

- The gateway **fails to start** without the gateway feature (Business Advanced), unlike every other service.
- Routes live in the **database**, administered through the console, never in environment variables.
- `DANN_GATEWAY_SINGLE_REALM_ID` is **required** in `SINGLE_REALM` / `TRANSPARENT`.
- A route with no system performs **no audience check**.
- WebSocket authentication is via `?access_token=` or `Sec-WebSocket-Protocol`; an unauthenticated handshake is never
  upgraded.
- A gateway `503` may be an **open circuit breaker**, a `429` the rate limiter; neither is a gateway fault.
