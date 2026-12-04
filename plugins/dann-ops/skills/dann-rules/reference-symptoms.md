# DANN Rules: symptoms and codes (`2027.0.x`)

## Symptoms

| Symptom | Likely cause | Fix |
| :--- | :--- | :--- |
| Nothing listens on `9090` | The licence the service started with lacks `ENVOY_CHECK`; the log says the port is not opened | Install Business Advanced and restart |
| Envoy counts every check as an error, `UNIMPLEMENTED` | The licence stopped granting `ENVOY_CHECK` while the service ran | Install a valid licence and restart |
| Envoy's checks fail to connect | The cluster is not HTTP/2, the port differs from `DANN_RULES_ENVOY_PORT`, or TLS on one side only | Match the cluster to the listener |
| Every Envoy request denied `401` | The token is missing or not accepted for the system `dann_system` names; or `dann_system` names a system the realm does not hold | Check the route's `dann_realm` and `dann_system`; the reason is in the audit trail |
| Envoy denies `403` with no body | The person's grant to the fronted system, made at sign-in through one of its applications, does not cover the ruleset | Check the person's grant to that system in the console |
| Envoy error with `FAILED_PRECONDITION`, `malformed_question` | The route names a ruleset without a rule, or the reverse; or the path is one no rule can read safely | Name both; reject such paths in front |
| Every question `401` | Without `AUTHORIZE` no asker can hold a ruleset grant; otherwise the token is not accepted | Check `authorize` in `/actuator/license`, then the asker's token request |
| `403` with `insufficient_scope` | The asker's grant does not cover the ruleset (or covers none, for "what may X?") | Grant the asker the ruleset in the console, and ask for it in the token's scope |
| `403` with `not_licensed` | The licence does not let the connector on the subject's identity source be asked | Check `basicAuthIdP` in `/actuator/license` |
| `400` with `no_such_ruleset` or `no_such_rule` | The name differs from the console's, or the ruleset was removed | Use the names the console shows |
| `400` with `unknown_subject` | The subject is not a user of that realm, or the asker sent an e-mail or username instead of the `sub` | Send the `sub` the realm gave |
| `503`, or `500` through AuthZEN, with `directory_down` | The connector on the subject's identity source is unreachable or slower than the lookup timeouts | Check network reach from `dann-rules` to the connector, then `DANN_RULES_LOOKUP_*` |
| A yes where a no was meant | Every rule takes the asker's word for the values it sends; a value sent in the wrong unit is answered as sent | Check what the application sends |
| A browser call fails with a CORS error | No answer carries a CORS header: a browser never asks `dann-rules` | Ask from the system's backend; serve "what may X?" to the frontend |
| The service will not start | A variable it does not read, a TLS pair that is half set or unusable, or a licence older than the build | Read the one start-up line; see the codes below |

## Error codes

| Code | Means | Fix |
| :--- | :--- | :--- |
| `DANN-90007` `CONFIGURATION_INVALID` | A variable holds a value it cannot use, or one it does not read (an unknown `DANN_RULES_*` name); it does not start | Correct or unset the variable the line names |

Licence (`DANN-700xx`), encryption (`DANN-900xx`) and audit master key (`DANN-910xx`) codes are shared by every
service: see `dann-troubleshooting`.
