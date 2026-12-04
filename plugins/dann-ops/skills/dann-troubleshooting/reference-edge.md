# DANN error codes: connectors, gateway, OIDC proxy (`2027.0.x`)

`DANN-640xx`, `670xx`, `690xx`. Symptom-first guidance and the log-format trap are in `SKILL.md`.

## Connector: `DANN-640xx` (dann-bankid-authentication, dann-ldap-authentication)

| Code | Constant | Meaning | Operator action |
| :--- | :--- | :--- | :--- |
| `DANN-64001` | `BANKID_UNREACHABLE` | BankID could not be reached in time; answered `503` with `Retry-After`, the identity source shows unavailable for that attempt | Check `DANN_BANKID_API_URL`, the relying-party and CA certificates for that environment, and BankID's status |
| `DANN-64002` | `BANKID_REFUSED` | BankID answered with an error or an incomplete answer; the ceremony ends, `FAILED` for most | The log names BankID's status and `errorCode`; refusals of every start usually mean the certificate does not match the API address |
| `DANN-64003` | `BANKID_CANCEL_FAILED` | Cancelling an order failed; the ceremony goes on as if it had not | Nothing unless it repeats |
| `DANN-64004` | `BANKID_COMPLETION_WITHOUT_NUMBER` | BankID completed without the national identity number; the ceremony ends `FAILED` | Report it to BankID with the time |
| `DANN-64005` | `ENVELOPE_DID_NOT_OPEN` | A sealed envelope did not open for its realm; the ceremony ends `FAILED` | Expected for ceremonies in flight when `DANN_BANKID_SEALING_KEY` changes; otherwise give every replica the same sealing key |
| `DANN-64006` | `CALLER_KEYS_UNREACHABLE` | A trusted realm's published keys could not be fetched, so no caller from it can be verified | Check `DANN_BANKID_CALLERS_REALMS_n_JWKS_URI` / `DANN_LDAP_CALLERS_REALMS_n_JWKS_URI` is reachable |
| `DANN-64007` | `LDAP_UNAVAILABLE` | The directory could not be reached or failed a bind or search; answered `503` with `Retry-After` | Check the directory server and that the bind account still binds |
| `DANN-64008` | `END_USER_ADDRESS_NOT_PUBLIC` | dann-bankid-authentication was given a person's address that cannot be one on the internet; the ceremony goes on with it | The forwarding headers are not reaching dann-access: make the proxy in front of it overwrite `Forwarded` / `X-Forwarded-For` with the address it received the request from |

## Gateway: `DANN-670xx` (dann-gateway)

| Code | Constant | Meaning | Operator action |
| :--- | :--- | :--- | :--- |
| `DANN-67001` | `DATABASE_UNAVAILABLE` | A request failed before it was proxied: no database connection; the caller gets `500` | Check the database and `DANN_DATABASE_CONNECTIONS` |
| `DANN-67002` | `ROUTE_SYSTEM_NOT_IN_REALM` | A route names no system, or one its realm does not hold, so every token presented at it is refused | Choose the system this route fronts |
| `DANN-67003` | `DOWNSTREAM_BREAKER_OPEN` | Calls to the downstream services went unanswered five times in a row (`DANN_GATEWAY_RESILIENCE_CIRCUIT_BREAKER_FAILURES`); requests are answered `503` at once for the open time (`…_OPEN_FOR`, 30 s). Logged once | Check the downstream services are up and reachable from the gateway |
| `DANN-67004` | `DOWNSTREAM_BREAKER_CLOSED` | The breaker closed again; information | Nothing |
| `DANN-67005` | `REQUEST_FAILED` | A request failed for a fault of DANN's own; the caller gets `500` with this code | The line carries the cause; a defect to report, or the database to check |
| `DANN-67006` | `ACCESS_TOKEN_REFUSED` | No access token, not `Bearer`, or one the token check refused; answered `401` with its challenge | Send an access token of the route's realm, addressed to the route's system; the audit trail's `event.reason` says why |
| `DANN-67007` | `BAD_GATEWAY` | The request was not relayed from the downstream service; answered `502` | Check the route's address and that the downstream answers |
| `DANN-67008` | `RATE_LIMITED` | The gateway's rate limiter refused the downstream call; answered `429` | Retry later, or raise `DANN_GATEWAY_RESILIENCE_RATE_LIMITER_LIMIT_FOR_PERIOD` |

## OIDC proxy: `DANN-690xx` (dann-oidc-proxy)

A configuration error is printed once at start, naming the variable but never its value, and the proxy does not start.

| Code | Constant | Meaning | Operator action |
| :--- | :--- | :--- | :--- |
| `DANN-69001` | `CONFIGURATION_MISSING` | `DANN_OIDC_PROXY_ISSUER`, `_CLIENT_ID`, `_UPSTREAM` or `_PUBLIC_URL` is not set | Set the variable the line names |
| `DANN-69002` | `CONFIGURATION_INVALID` | A value the proxy cannot use, or a variable it does not read | Correct it to the form the line names, or unset it |
| `DANN-69003` | `COOKIE_KEY_GENERATED` | `DANN_OIDC_PROXY_COOKIE_KEY` unset: sessions do not survive a restart nor span replicas | Set it to 32 bytes in base64, the same on every replica |
| `DANN-69004` | `LISTEN_FAILED` | The proxy could not listen at its address and port | Check the address is the host's and the port is free |
| `DANN-69005` | `PROBE_FAILED` | `probe liveness` / `probe readiness` did not get `200` | Check the probe reads the same `DANN_SERVER_*` / `DANN_MANAGEMENT_*` as the proxy; a readiness `503` while not stopping means the audit trail stopped (`69026`) |
| `DANN-69010` | `PROVIDER_UNAVAILABLE` | The realm's discovery document or keys could not be fetched; at start the proxy does not start, at a sign-in `503` | Check the issuer is reachable and trusted, and dann-access runs |
| `DANN-69011` | `PROVIDER_DOCUMENT_INVALID` | The issuer's discovery document or keys are not usable, or name another issuer | Write `DANN_OIDC_PROXY_ISSUER` exactly as the realm's issuer, letter case and trailing slash included |
| `DANN-69012` | `ID_TOKEN_REFUSED` | An ID token failed verification at sign-in | Check the proxy's clock, `DANN_OIDC_PROXY_CLIENT_ID` and `DANN_OIDC_PROXY_ISSUER` |
| `DANN-69013` | `COOKIE_NOT_WRITTEN` | The session would need more cookies than the proxy writes | Forward fewer claims, ask fewer scopes, or turn off `DANN_OIDC_PROXY_FORWARD_ACCESS_TOKEN` |
| `DANN-69014` | `RANDOM_UNAVAILABLE` | The operating system's random source failed | Check the host's entropy source; restart |
| `DANN-69015` | `SIGN_IN_STATE_INVALID` | A callback named no sign-in in flight in this browser; `400` | The person opens the application again |
| `DANN-69016` | `CODE_EXCHANGE_REFUSED` | The realm did not exchange the sign-in's code; `403` | Check the client id and secret, and that the redirect URI is the public URL + `/.dann-oidc-proxy/callback` |
| `DANN-69017` | `SIGN_IN_DENIED` | The realm answered the sign-in with an error, such as `access_denied`; `403` | Read the realm's audit trail; grant the person the system if they should reach it |
| `DANN-69020`–`69026` | `AUDIT_KEY_UNAVAILABLE`, `AUDIT_NOT_WRITTEN`, `AUDIT_HOST_UNAVAILABLE`, `AUDIT_MASTER_KEY_FILE_UNREADABLE`, `AUDIT_MASTER_KEY_ABSENT`, `AUDIT_EXPORT_FAILED`, `AUDIT_STOPPED` | The proxy's audit trail: it could not be started (the proxy does not start); an appender could not start or write; the host's addresses unreadable; the master key file unreadable; no audit master key configured; the `otel` appender could not export; the trail stopped (`69026`, requests it would audit answered `503`) | In order: the host's random source; the directory of `DANN_LOGGING_FILE_PATH` / `DANN_LOGGING_FILE_OTEL_PATH` or the OTLP logs endpoint; the container's network interfaces; the file's permissions; mount it at `/run/secrets/dann-audit-master-key` or set `DANN_AUDIT_MASTER_KEY`, the same in every service; the collector, keeping a console or file appender beside `otel`; restart, reading the `69021` line before it |
| `DANN-69030` | `NO_SESSION` | A request without a session that is not a browser navigation; `401` | Sign in by opening the application in the browser first |
| `DANN-69031` | `IDENTITY_CLAIM_ABSENT` | The session lacks the claim sent as the identity; `403` | Check the person has the claim and the grant and `DANN_OIDC_PROXY_SCOPES` cover it |
| `DANN-69032` | `IDENTITY_EMAIL_UNVERIFIED` | The identity claim is `email` and it is not verified; `403` | The person verifies their address; or send `sub` |
| `DANN-69033` | `UPSTREAM_UNREACHABLE` | The application did not answer; `502` | Check the application at `DANN_OIDC_PROXY_UPSTREAM` |
| `DANN-69034` / `69035` | `UPSTREAM_BREAKER_OPEN` / `_CLOSED` | The application went unanswered five times in a row; `503` with `Retry-After` for the open time / it answers again | Check the application |
| `DANN-69036` | `RATE_LIMITED` | Over the proxy's rate limit; `429` | Raise `DANN_OIDC_PROXY_RESILIENCE_RATE_LIMITER_LIMIT_FOR_PERIOD` if the load is expected |
| `DANN-69037` | `FRONT_CHANNEL_LOGOUT_REFUSED` | A front-channel logout lacked or mismatched `iss` / `sid`; `400` | Register the system with `frontchannel_logout_session_required` |
| `DANN-69038` / `69039` / `69041` | `RESERVED_PATH_UNKNOWN`, `METHOD_NOT_ALLOWED`, `MANAGEMENT_PATH_UNKNOWN` | A path or method the proxy does not serve; `404` / `405` | Use the proxy's own paths and methods |
| `DANN-69040` | `BEARER_TOKEN_REFUSED` | A bearer token that is not an access token for the system, or `DANN_OIDC_PROXY_AUDIENCE` unset; `401` | Ask the realm for a token with the system's `resource_indicator` as `resource`; set `DANN_OIDC_PROXY_AUDIENCE` to it |
| `DANN-69042` | `MONITORING_TOKEN_REFUSED` | `/actuator/prometheus` without the monitoring token; `401` | Set `DANN_SECURITY_MONITORING_TOKEN` and send it as a bearer token |
| `DANN-69043` | `SESSION_STORE_UNAVAILABLE` | Redis did not answer while a request needed a session; `503` | Check Redis, `DANN_OIDC_PROXY_REDIS_URL` and its password and certificate |
| `DANN-69044` | `LOGOUT_TOKEN_REFUSED` | A back-channel logout token failed its checks; `400` | Check the system's back-channel logout URI, the proxy's clock, issuer and client id |
| `DANN-69045` | `BACK_CHANNEL_LOGOUT_UNSUPPORTED` | A back-channel logout reached a proxy keeping sessions in the cookie; `400` | Set `DANN_OIDC_PROXY_SESSION_STORE=redis`, or remove the back-channel logout URI |
| `DANN-69046` | `LOGOUT_FROM_ANOTHER_ORIGIN` | A logout POST from another origin; `403` | Post logout from the application's own pages |
| `DANN-69047` | `FORWARDING_LOOP` | The request already passed through this proxy; `502` | Point the upstream at the application, never back at the proxy |
| `DANN-69048` | `METHOD_NOT_FORWARDED` | A `TRACE` request; `501` | Nothing |
| `DANN-69050`–`69054` | `TRACE_EXPORT_FAILED`, `LOG_EXPORT_FAILED`, `LOG_NOT_WRITTEN`, `ACCESS_NOT_WRITTEN`, `ACCESS_EXPORT_FAILED` | Spans, log lines or access entries could not be exported or written | Check `DANN_OTLP_TRACES_ENDPOINT` / `DANN_OTLP_LOGS_ENDPOINT`, or the log directory's room and rights |
