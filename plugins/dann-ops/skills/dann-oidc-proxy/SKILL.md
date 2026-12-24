---
name: dann-oidc-proxy
description: 'Run dann-oidc-proxy, which signs people in through DANN in the browser in front of one web app with no sign-in of its own (token-carrying callers: dann-gateway). Covers registration, environment, identity headers, sessions, logout, first steps for a DANN-69xxx code. Use for: sign-in in front of my app, proxy will not start, sign-in fails, no X-Dann-Subject.'
---

# DANN OIDC proxy

`dann-oidc-proxy` (image `dannsoft/dann-oidc-proxy`, port `8080`) is a reverse proxy in front of **one** web
application. A browser reaching the application through it is signed in through the realm first, and the application
receives who the person is on every request. This skill covers DANN `2027.1.x`. The proxy serves no `/actuator/info`;
its version is its image tag. Stop and say so if the tag is outside `2027.1.x`; for a `2027.0.x` service use this
plugin's release `2027.0.0`:

```bash
kubectl get pod <proxy pod> -o jsonpath='{.spec.containers[*].image}'   # dannsoft/dann-oidc-proxy:2027.1.x
docker inspect --format '{{.Config.Image}}' <container>
```

- [reference.md](./reference.md): every environment variable with its default, the registration fields, the proxy's
  own paths, what the application receives, probe and Prometheus examples, and the metrics.
- Every `DANN-69xxx` code, with its meaning and what to do: <https://dann.se/docs/error-codes#dann-oidc-proxy>; one
  code at `https://dann.se/docs/error-codes#dann-<number>`.

## The proxy or the gateway

The proxy signs people in at the browser and fronts **one** application (one proxy per application, no path routing),
with no licence and no database. `dann-gateway` admits callers that already carry an access token, routes per realm
from its database, and needs Business Advanced.

## Licence

The proxy takes and reads **no licence**. Signing in through the realm does: the authorization code flow with OpenID
Connect, and back-channel logout, need **Basic**. Check on the console or `dann-access`:

```bash
curl -H "Authorization: Bearer $DANN_SECURITY_MONITORING_TOKEN" https://console.example.com/actuator/license
# effective: true, authorizationCodeFlow: true, openId: true
```

If any is `false`, tell the operator first: the realm cannot sign people in for the proxy on this licence; Basic adds
it (<https://www.dann.se/pricing>). Installing a licence: `dann-licensing`.

## Traps

1. **The application must be reachable only through the proxy** (a private network, or `localhost` beside it). Anyone
   reaching it directly can send their own identity header.
2. **The proxy speaks plain HTTP.** Terminate TLS in front of it. `DANN_SERVER_TLS_CERTIFICATE` or
   `DANN_SERVER_TLS_PRIVATE_KEY` on the proxy stops its start with `DANN-69002`.
3. **Set `DANN_OIDC_PROXY_COOKIE_KEY`, the same on every replica.** Without it each start makes a new key
   (`DANN-69003`): everyone signs in again after a restart, and replicas share no sessions.
4. **An unread variable stops the start** with `DANN-69002`, naming it: a `DANN_OIDC_PROXY_*` name it does not read. `DANN_OIDC_PROXY_CONNECT_TIMEOUT` and
   `DANN_OIDC_PROXY_RESPONSE_TIMEOUT` are the deprecated names of `dann-access`'s
   `DANN_UPSTREAM_PROVIDER_CONNECT_TIMEOUT` and `DANN_UPSTREAM_PROVIDER_RESPONSE_TIMEOUT`, never the proxy's.
5. **The issuer is compared exactly.** `DANN_OIDC_PROXY_ISSUER` is the realm's issuer as the realm states it, letter
   case and trailing slash included, `https`. A mismatch stops the start with `DANN-69011`.
6. **Back-channel logout needs:** `DANN_OIDC_PROXY_SESSION_STORE=redis`, `dann-events` running, events on
   (`dann-events` skill), and the system's back-channel logout URI pointing at the proxy. With sessions in the cookie, leave that URI off: a logout
   sent there is answered `400` with `DANN-69045`.
7. **Turn on the application user's logout permission**, or the realm asks the person which presence to end instead
   of ending theirs at once.

## Register the proxy in a realm

Through the console, or the admin API with an admin session (sign-in and anti-CSRF pair: `dann-realm-provisioning`).
`PUBLIC` is where people open the application. Saving a system and minting a secret change state: confirm with the
operator.

```bash
R="$CONSOLE/api/authentication/realms/acme"
PUBLIC=https://app.example.com

# 1. The system the application is, with its sign-in and logout addresses
SYSTEM=$(session -X POST "$R/protected-systems" -H 'Content-Type: application/json' -d "{
  \"resource_indicator\":\"$PUBLIC/api\", \"name\":\"App\",
  \"redirect_uris\":[\"$PUBLIC/.dann-oidc-proxy/callback\"], \"response_types\":[\"code\"], \"require_pkce\":true,
  \"post_logout_redirect_uris\":[\"$PUBLIC/\"],
  \"frontchannel_logout_uri\":\"$PUBLIC/.dann-oidc-proxy/frontchannel-logout\",
  \"frontchannel_logout_session_required\":true }" | jq -r .id)
# With sessions in Redis, add: "backchannel_logout_uri":"$PUBLIC/.dann-oidc-proxy/backchannel-logout"

# 2. The proxy as the system's application user, and its secret (answered once)
CLIENT=$(session -X POST "$R/protected-systems/application-users?systemId=$SYSTEM" | jq -r .client_id)
session -X POST "$R/users/credentials?subject=$CLIENT" -H 'Content-Type: application/json' -d '{"label":"app proxy"}'

# 3. Let it ask the realm to end a presence at logout
session -X PUT "$R/protected-systems/application-users/logout?systemId=$SYSTEM&clientId=$CLIENT" \
  -H 'Content-Type: application/json' -d '{"logout":true}'
```

The same with `dann` (`dann-command-line` skill):

```bash
S=(--realm acme --resource-indicator "$PUBLIC/api")
dann system create "${S[@]}" --name App --redirect-uri "$PUBLIC/.dann-oidc-proxy/callback" \
  --response-type code --require-pkce on --post-logout-redirect-uri "$PUBLIC/" \
  --front-channel-logout-uri "$PUBLIC/.dann-oidc-proxy/frontchannel-logout" --front-channel-logout-session on
# With sessions in Redis, add: --back-channel-logout-uri "$PUBLIC/.dann-oidc-proxy/backchannel-logout"
CLIENT=$(dann application-user create "${S[@]}" --json | jq -r .client_id)
dann credential create-secret --realm acme --subject "$CLIENT" --label "app proxy" --secret-file app-proxy-secret
dann application-user change "${S[@]}" --client-id "$CLIENT" --may-end-session on
```

The realm needs an enabled identity source, and the people who should reach the application need a grant to the
system; without one the realm refuses them and the proxy shows `403` with `DANN-69017`. A `THIRD_PARTY` system (the
default) may show a consent screen; `"party":"FIRST_PARTY"` never does.

## Run it

```bash
docker run -p 8080:8080 \
  -e DANN_OIDC_PROXY_ISSUER=https://id.example.com/realms/acme \
  -e DANN_OIDC_PROXY_CLIENT_ID=<client_id> \
  -e DANN_OIDC_PROXY_CLIENT_SECRET=<secret> \
  -e DANN_OIDC_PROXY_UPSTREAM=http://app.internal:3000 \
  -e DANN_OIDC_PROXY_PUBLIC_URL=https://app.example.com \
  -e DANN_OIDC_PROXY_COOKIE_KEY=<output of: openssl rand -base64 32> \
  -e DANN_MANAGEMENT_PORT=8081 \
  dannsoft/dann-oidc-proxy:2027.1.0
```

Open the public URL and sign in; the application receives `X-Dann-Subject`. If the realm's discovery document or keys
cannot be loaded, it stops with `DANN-69010` (not reachable) or `DANN-69011` (not usable).

## What the application receives

`DANN_OIDC_PROXY_IDENTITY` (default `header`): `header` puts the identity in `X-Dann-Subject` (or the header
`DANN_OIDC_PROXY_IDENTITY_HEADER` names, such as `Remote-User`); `basic`, `bearer` and `none` are in
[reference.md](./reference.md#what-the-application-receives). The identity is `sub`, or with
`DANN_OIDC_PROXY_IDENTITY_CLAIM=email` the email while verified; no other claim. `DANN_OIDC_PROXY_CLAIM_HEADERS` passes
more claims. The proxy removes any such header a client sent.

## API callers, sessions and logout

- **Scripts** send a realm access token asked for with `resource=<the system's resource_indicator>`; set
  `DANN_OIDC_PROXY_AUDIENCE` to it, or every bearer token is refused `401` with `DANN-69040`.
- **Sessions** live in the cookie by default (any number of replicas, nothing kept), or in Redis with
  `DANN_OIDC_PROXY_SESSION_STORE=redis` and `DANN_OIDC_PROXY_REDIS_URL` (Redis 7+, password in
  `DANN_OIDC_PROXY_REDIS_PASSWORD`, never the URL); Redis down answers `503` with `DANN-69043`.
- **Logout link:** `/.dann-oidc-proxy/logout`; from the application's own pages it logs out at once, elsewhere it asks
  the person to confirm. **Front-channel logout** is reliable only when the public URL and the issuer are the same site
  (`app.example.com`, `id.example.com`); **back-channel logout** always reaches the proxy (trap 6).

## Probes, metrics and trust

- Set `DANN_MANAGEMENT_PORT` (such as `8081`) for `/actuator/health/*` probes and `/actuator/prometheus`. Without it
  there are no metrics, the main port answers `/.dann-oidc-proxy/health/*`, and a stop closes connections at once (give
  Kubernetes a short `preStop` sleep). Examples: [reference.md](./reference.md#probes-and-metrics).
- A private CA: name its mounted certificate in `DANN_OUTBOUND_TLS_CA_CERTIFICATES`, or per connection in
  `DANN_OIDC_PROXY_{ISSUER,UPSTREAM,REDIS}_TLS_CA_CERTIFICATES`. An untrusted issuer stops the start with `DANN-69010`.

## Default action

- **Won't start:** read the one start line; it names the code and the variable, never the value (`DANN-69001`
  missing, `DANN-69002` unusable or unread, `DANN-69010`/`DANN-69011` issuer, `DANN-69004` port taken).
- **`403` at the callback:** `DANN-69016` is almost always the client id, secret or redirect URI; `DANN-69017` the
  realm's refusal (read its audit trail, and grant the person the system); `DANN-69031` or `DANN-69032` the identity
  claim absent or the email not verified.
- **`401` for an API caller:** `DANN-69040`: the token is not one for the system, or `DANN_OIDC_PROXY_AUDIENCE` is
  unset; `DANN-69030`: no session and not a browser navigation, so sign in in the browser first.
- **`502` or `503`:** `DANN-69033` the application did not answer, `DANN-69034` it went unanswered repeatedly,
  `DANN-69010` the realm's `dann-access` is not reachable, `DANN-69043` Redis, `DANN-69026` the audit trail stopped.
- **Any other code** on the page or in the log: open `https://dann.se/docs/error-codes#dann-<number>` and do the
  action it gives.
- **The application sees nobody:** `DANN_OIDC_PROXY_IDENTITY` and the header name the application reads.
- **Logout does not reach the application:** trap 6 and the front-channel same-site rule.

Reading the image tag, probes, metrics and licence changes nothing; restarting the proxy does.
