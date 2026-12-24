# DANN Rules: symptoms (`2027.1.x`)

## Symptoms

| Symptom | Likely cause | Fix |
| :--- | :--- | :--- |
| Nothing listens on `9090` | The licence the service started with lacks `envoyCheck`; the log says the port is not opened | Install Business Advanced and restart |
| Envoy counts every check as an error, `UNIMPLEMENTED` | The licence stopped granting `envoyCheck` while the service ran | Install a valid licence and restart |
| Envoy's checks fail to connect | The cluster is not HTTP/2, the port differs from `DANN_RULES_ENVOY_PORT`, or TLS on one side only | Match the cluster to the listener |
| Every Envoy request denied `401` | The token is missing, expired, of another realm, revoked, or not addressed to the system `dann_system` names; or `dann_system` names a system the realm does not hold | Check the route's `dann_realm` and `dann_system`; the reason is in the audit trail |
| Envoy denies `403` with no body | The person's grant to the fronted system, made at sign-in through one of its applications, does not cover the ruleset | Check the person's grant to that system in the console |
| Envoy error with `FAILED_PRECONDITION`, `malformed_question` | The route names a ruleset without a rule, or the reverse; or the path is one no rule can read safely | Name both; reject such paths in front |
| Every question and write `404` | The licence stopped granting `authorize` while the service ran | Install a valid licence and restart |
| Every question `401` | The token: expired, of another realm, not addressed to `{issuer}/rules`, revoked, or its asker blocked or removed | Check the asker's token request |
| `403` with `insufficient_scope` | The asker's grant does not cover the ruleset (or covers none, for "what may X?") | Grant the asker the ruleset in the console, and ask for it in the token's scope |
| `403` with `insufficient_scope` on a write | The scope lacks `write:` and the ruleset's name (`read:` and `ask` never write), the token is not the workload's own, or the name in the query is no ruleset of the realm | Grant a workload `write:` the ruleset and name that scope in its token request |
| A workload that writes is refused `403` when it asks | `write:` does not include asking | Grant it `read:` the ruleset too, and ask for both scopes |
| `400` `invalid_scope` at the token endpoint, asking for `read:` or `write:` a ruleset | It was not granted | Check the workload's grant |
| The console refuses `write:` in a system's ceiling, `400` | Only a workload may be granted writing | Grant it to a workload |
| A write answers `409` `values_do_not_fit` | Values already set do not fit the fields sent | Change or remove those values first, or define a new rule |
| A value set for a group name changes nothing | The name is not one the connector gives, or the rule's other fields do not hold | Compare the name with the directory's, letter for letter |
| A rule is not as the workload left it | An admin or another workload saved it later: the last save stands | Read the audit trail for who wrote it |
| `403` with `not_licensed` | The licence does not let the connector on the subject's identity source be asked | Check `basicAuthIdP` in `/actuator/license` |
| `400` with `no_such_ruleset` or `no_such_rule` | The name differs from the console's, or the ruleset was removed | Use the names the console shows |
| `400` with `unknown_subject` | The subject is not a user of that realm, or the asker sent an e-mail or username instead of the `sub` | Send the `sub` the realm gave |
| `503`, or `500` through AuthZEN, with `directory_down` | The connector on the subject's identity source is unreachable or slower than the lookup timeouts; the log has `DANN-84016` or `DANN-84019` | Check network reach from `dann-rules` to the connector, then `DANN_CONNECTOR_CONNECT_TIMEOUT` and `DANN_CONNECTOR_RESPONSE_TIMEOUT` |
| A yes where a no was meant | Every rule takes the asker's word for the values it sends; a value sent in the wrong unit is answered as sent | Check what the application sends |
| A browser call fails with a CORS error | No answer carries a CORS header: a browser never asks `dann-rules` | Ask from the system's backend; serve "what may X?" to the frontend |
| The service will not start | A variable it does not read, a TLS pair that is half set or unusable, a licence older than the build, or one without Business Advanced (`authorize`) | Read the one start-up line; look its code up (below) |

## Error codes

The service logs the codes every service shares: `DANN-72002` for a variable it cannot use or does not read (it does
not start), `DANN-70007` without Business Advanced, `DANN-72026` when the audit trail has stopped (a write is answered
`503` and not made; restart the service). Every code, with its meaning and what to do, is at
`https://dann.se/docs/error-codes#dann-<number>`; symptoms across services are in `dann-troubleshooting`.
