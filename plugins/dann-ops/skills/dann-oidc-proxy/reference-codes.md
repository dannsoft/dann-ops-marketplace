# DANN OIDC proxy: codes (`2027.0.x`)

A refusal to a browser is a small page naming its code; any other is `application/problem+json` with the code in
`error_code`.

| Code | Status | Means | Do |
| :--- | :--- | :--- | :--- |
| `DANN-69001` | start stops | A required variable is unset | Set the variable the line names |
| `DANN-69002` | start stops | A value it cannot use, or a variable it does not read | Correct or unset the variable the line names |
| `DANN-69003` | warning at start | No cookie key; one was generated | Set `DANN_OIDC_PROXY_COOKIE_KEY`, the same on every replica |
| `DANN-69004` | start stops | Could not listen | Check the address is the host's and the port is free |
| `DANN-69005` | probe exits `1` | The probe got no `200` in two seconds | Check the probe runs in the proxy's container with the same `DANN_SERVER_*`/`DANN_MANAGEMENT_*`; a `503` while not stopping means the audit trail stopped |
| `DANN-69010` | start stops, or `503` | The issuer's discovery document, keys or token endpoint did not answer | Check the issuer is reachable, its certificate trusted, and `dann-access` running |
| `DANN-69011` | start stops | The issuer's document or keys are not usable | Write `DANN_OIDC_PROXY_ISSUER` exactly as the realm's issuer |
| `DANN-69012` | `403` | The ID token did not verify | Check the proxy's clock, the client id and the issuer |
| `DANN-69013` | sign-in refused | The session is too large for the cookies | Forward fewer claims, ask for fewer scopes, or stop forwarding the access token |
| `DANN-69014` | — | The random source failed | Check the container's entropy source; restart |
| `DANN-69015` | `400` | The callback names no sign-in in this browser, or the sign-in took too long | Open the application again |
| `DANN-69016` | `403` | The code exchange was refused | Check client id, secret, and the redirect URI `<public URL>/.dann-oidc-proxy/callback` |
| `DANN-69017` | `403` | The realm refused the sign-in, such as `access_denied` | Read the realm's audit trail; grant the person the system if they should reach it |
| `DANN-69020` | start stops | The audit trail could not be started | Check the entropy source; start again |
| `DANN-69021` | logged | An audit entry could not be written | Check the log directory exists, is writable by `65532` and has room; restart |
| `DANN-69022` | logged | Host addresses unavailable to the audit trail | Nothing lost but addresses |
| `DANN-69023` | logged | The audit master key file is unreadable | Make it readable, or set `DANN_AUDIT_MASTER_KEY` |
| `DANN-69024` | logged | Audit trail on, no audit master key | Mount the deployment's audit master key |
| `DANN-69025` | logged | The `otel` audit appender could not export | Check `DANN_OTLP_LOGS_ENDPOINT`; keep `console-otel` or `file-otel` beside it |
| `DANN-69026` | `503` | The audit trail stopped | Read the lines before it; restart |
| `DANN-69030` | `401` | No session, and not a page load | Sign in in the browser; an API caller sends a bearer token |
| `DANN-69031` | `403` | The identity claim (or the access token to forward) is missing | Check the person has the claim and the grant and scopes cover it; bearer callers carry no `email` |
| `DANN-69032` | `403` | `email` identity, but the email is not verified | The person verifies their email, or use `sub` |
| `DANN-69033` | `502` | The application did not answer | Check it runs and is reachable at `DANN_OIDC_PROXY_UPSTREAM` |
| `DANN-69034` | `503` | The breaker is open | Check the application |
| `DANN-69035` | logged | The breaker closed | Nothing |
| `DANN-69036` | `429` | Over the rate limit | Raise the limit, or let a request wait, if the load is expected |
| `DANN-69037` | `400` | Front-channel logout without `iss`/`sid`, or not matching | Register the system with `frontchannel_logout_session_required` |
| `DANN-69038` | `404` | Unknown path under `/.dann-oidc-proxy/` | Use one of the proxy's paths |
| `DANN-69039` | `405` | Method not taken by that path | Use a method the `Allow` header names |
| `DANN-69040` | `401` | A bearer token was refused, or no audience is set | Get a token with `resource=<resource_indicator>`; set `DANN_OIDC_PROXY_AUDIENCE` to it |
| `DANN-69041` | `404` | Unknown path on the management listener | Probe the health paths or scrape the metrics |
| `DANN-69042` | `401` | Metrics without the monitoring token | Set `DANN_SECURITY_MONITORING_TOKEN` and send it from the scraper |
| `DANN-69043` | `503`, or `400` to a back-channel logout | Redis did not answer | Check Redis, its URL, password and CA |
| `DANN-69044` | `400` | A logout token was refused | Check the back-channel URI is this proxy's, its clock, issuer and client id |
| `DANN-69045` | `400` | Back-channel logout with sessions in the cookie | Set `DANN_OIDC_PROXY_SESSION_STORE=redis`, or remove the system's back-channel logout URI |
| `DANN-69046` | `403` | A logout posted from another origin | Link or post to the logout path from the application's own pages |
| `DANN-69047` | `502` | The request looped back through this proxy | Point the upstream at the application, never at the proxy |
| `DANN-69048` | `501` | `TRACE` is never forwarded | None |
| `DANN-69050` | logged | Spans could not be exported | Check `DANN_OTLP_TRACES_ENDPOINT`, or trace nothing |
| `DANN-69051` | logged | Application lines could not be exported | Check `DANN_OTLP_LOGS_ENDPOINT` |
| `DANN-69052` | logged | An application line could not be written | Check the log directory |
| `DANN-69053` | logged | An access entry could not be written | Check the log directory; restart |
| `DANN-69054` | logged | Access entries could not be exported | Check `DANN_OTLP_LOGS_ENDPOINT` |
