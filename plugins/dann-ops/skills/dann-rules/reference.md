# DANN Rules: reference (`2027.1.x`)

Symptoms and codes are in [reference-symptoms.md](./reference-symptoms.md).

## Ports

| Port | Serves |
| :--- | :--- |
| `8080` (`DANN_SERVER_PORT`) | The two questions, the AuthZEN window, writing a ruleset, `/openapi.yaml` and Actuator. HTTPS when `DANN_SERVER_TLS_*` is set, plain HTTP otherwise. |
| `9090` (`DANN_RULES_ENVOY_PORT`) | The Envoy check, gRPC. Opened only when the licence the service started with grants `envoyCheck` (Business Advanced). Its own TLS from `DANN_RULES_ENVOY_TLS_*`, plain HTTP/2 otherwise. |

## Environment variables

Every setting is one `DANN_*` environment variable.
`SSL_CERT_FILE`, `SSL_CERT_DIR`, or a `DANN_RULES_*` name it does not read stops the start with
`DANN-72002`, naming the variable. A deprecated name that is set is read while its setting is unset, and the start logs
`DANN-72012` naming both. Durations are ISO-8601 (`PT10S`) or the short form (`10s`).

### Its own

| Env var | Default | Meaning |
| :--- | :--- | :--- |
| `DANN_RULES_ENVOY_PORT` | `9090` | The port the Envoy check's gRPC listener binds |
| `DANN_RULES_ENVOY_MAX_CONNECTIONS` | `1024` | The most connections the Envoy check's listener holds open at once, at least `1` |
| `DANN_RULES_ENVOY_IDLE_TIMEOUT` | `75s` | How long a connection to the listener may stay open with no `Check` before it is closed; `0` is read as the default |
| `DANN_RULES_ENVOY_TLS_CERTIFICATE` | unset: plain HTTP/2 | The certificate chain the listener presents: a file, `file:` and a path, or the PEM text itself |
| `DANN_RULES_ENVOY_TLS_PRIVATE_KEY` | unset | Its unencrypted private key, in the same forms; both or neither |
| `DANN_CONNECTOR_CONNECT_TIMEOUT` | `5s` | How long a connection to the connector on a person's identity source may take. Deprecated name: `DANN_RULES_LOOKUP_CONNECT_TIMEOUT` |
| `DANN_CONNECTOR_RESPONSE_TIMEOUT` | `5s` | How long that connector's answer may take. Deprecated name: `DANN_RULES_LOOKUP_RESPONSE_TIMEOUT` |
| `DANN_CONNECTOR_DECLARATION_TIMEOUT` | `3s` | How long its answer to `/v1/declaration` may take; never longer than the response timeout |
| `DANN_UPSTREAM_CIRCUIT_BREAKER_FAILURES`, `DANN_UPSTREAM_CIRCUIT_BREAKER_OPEN_FOR` | `5`, `30s` | How many failures in a row open a connector's breaker, one for each realm and address, and how long it makes no call |
| `DANN_UPSTREAM_CONNECTIONS` | `512`, half of `DANN_SERVER_MAX_CONNECTIONS` | The most connections in use to one connector address, for each replica |
| `DANN_OUTBOUND_TLS_CA_CERTIFICATES` | unset: the image's CA bundle | A PEM file of the certificates calls to connectors are verified against, for a connector whose certificate a private CA signed |

A connector that cannot be reached, or does not answer, within the lookup timeouts counts as a directory that is
down (`directory_down`). So does one whose breaker is open (`DANN-84016`, closed again `DANN-72071`) or whose connections
are all in use (`DANN-84019`), each logged once.

### The server and its monitoring

| Env var | Default | Meaning |
| :--- | :--- | :--- |
| `DANN_SERVER_PORT`, `DANN_SERVER_ADDRESS` | `8080`, every address | Where the HTTP server listens; the address is an IP address |
| `DANN_SERVER_TLS_CERTIFICATE` | unset: plain HTTP | The certificate chain port `8080` presents: a file, `file:` and a path, or the PEM text itself |
| `DANN_SERVER_TLS_PRIVATE_KEY` | unset | Its unencrypted private key, in the same forms. One without the other, an encrypted key or a key that is not the certificate's stops the start, naming the setting |
| `DANN_SERVER_MAX_CONNECTIONS` | `1024`, fewer under a memory limit | The most client connections open at once |
| `DANN_MANAGEMENT_PORT`, `DANN_MANAGEMENT_ADDRESS` | unset: the server's port | A port and address of its own for Actuator; the server's port then answers `404` for Actuator paths |
| `DANN_SERVER_IDLE_TIMEOUT` | `75s` | How long a client connection may stay open with no request before the service closes it; keep it above the load balancer's idle timeout |
| `DANN_SECURITY_MONITORING_TOKEN` | unset: only the probes answer | The bearer token every actuator endpoint but the two probes answers to |
| `TZ` | `UTC` | The zone the logs' times are written in |

### Database

| Env var | Default | Meaning |
| :--- | :--- | :--- |
| `DANN_DATABASE_URL` | `postgresql://localhost/dann` | `postgresql://`, `mariadb://`, `mysql://` or `oracle://`, then `host[:port]/database`; no user, password or options in it |
| `DANN_DATABASE_USERNAME`, `DANN_DATABASE_PASSWORD` | `dann`, `dann` | Who connects |
| `DANN_DATABASE_TLS`, `DANN_DATABASE_TLS_CA_CERTIFICATES` | `off`, the system's trusted certificates | TLS to the database, and the PEM file it is verified against |
| `DANN_DATABASE_CONNECTIONS` | `10` | The most connections one replica's pool holds; the sum over every replica of every service must fit the database's limit |
| `DANN_DATABASE_CONNECTIONS_AT_START` | `10` | Connections opened at start |
| `DANN_DATABASE_WAIT_FOR_CONNECTION` | `5s` | How long a wait for a free pooled connection lasts before the request fails |
| `DANN_DATABASE_CONNECT_TIMEOUT` | `5s` | How long opening one connection may take |
| `DANN_DATABASE_CONNECTION_MAX_IDLE` | `30m` | How long an unused connection is kept; `0` for ever |
| `DANN_DATABASE_CONNECTION_MAX_AGE` | unset: no limit | Set a little below the age at which something between the service and the database ends connections |
| `DANN_DATABASE_STATEMENT_TIMEOUT` | `5s` | How long one SQL statement may run before the database ends it |

It runs on PostgreSQL 14+, Oracle 19/21/23, MySQL 8+ and MariaDB. The console migrates the schema; `dann-rules` never
does, so move it to a new release only after the console's migrations have run.

### Encryption, licence and audit

Give it exactly the values every other service has:

- encryption: `DANN_ENCRYPT_KEY` or the structured `DANN_ENCRYPT_PRIMARY_KEY_*` / `DANN_ENCRYPT_SECONDARY_KEYS_<n>_*`,
  or `DANN_ENCRYPT_KEY_FILE`; `DANN_ENCRYPT_MODE` (`DISABLED` default); the migration pace settings. See
  `dann-field-encryption`;
- the licence at `DANN_LICENSE_KEY_FILE` (`/run/secrets/dann-license-key`), or `DANN_LICENSE_KEY`;
- the audit master key at `DANN_AUDIT_MASTER_KEY_FILE` (`/run/secrets/dann-audit-master-key`), or
  `DANN_AUDIT_MASTER_KEY` (Base64 of at least 32 random bytes); `DANN_AUDIT_ENABLED` (`true`).

### Processors, logging and OpenTelemetry

| Env var | Default | Meaning |
| :--- | :--- | :--- |
| `DANN_PROCESSORS` | every processor the container gives | The processor count it sizes itself by. Without a CPU limit, set it to the CPU request, rounded up (`dann-sizing` skill) |
| `DANN_MEMORY_LIMIT` | the container's memory limit | Memory the service keeps within: `256MB`, `1GB` or a number of bytes (`256Mi` is not accepted). Set it where the platform does not show the container its limit |
| `DANN_LOGGING_APP_APPENDERS`, `_ACCESS_APPENDERS`, `_AUDIT_APPENDERS` | `console-plain` | `console-plain`, `console-otel`, `file-plain`, `file-otel`, `otel`, comma-separated; the audit trail's fields are written only by the `otel` forms |
| `DANN_LOGGING_APP_QUEUE_SIZE`, `_ACCESS_QUEUE_SIZE`, `_AUDIT_QUEUE_SIZE` | `1024`, `2048`, `2048` | Lines each appender's queue holds |
| `DANN_OBSERVABILITY_OTLP_METRICS_ENABLED` | `false` | Pushes metrics over OTLP |
| `DANN_TRACING_SAMPLING_PROBABILITY` | `0.0` | Share of traces exported |
| `DANN_OTLP_METRICS_ENDPOINT`, `DANN_OTLP_TRACES_ENDPOINT`, `DANN_OTLP_LOGS_ENDPOINT` | `http://localhost:4318/v1/…` | Where each signal goes; never blank one to turn export off |

See `dann-observability` for the rest of the OTLP settings.

## Health and actuator

| Path | Who may read it |
| :--- | :--- |
| `/actuator/health/liveness`, `/actuator/health/readiness` | Anyone: the platform's probes |
| `/actuator/info` | The monitoring token: `build.version` |
| `/actuator/license` | The monitoring token: `effective`, `authorize`, `envoyCheck` |
| `/actuator/health`, `/actuator/metrics`, `/actuator/prometheus`, `/actuator/encryptionkeys` | The monitoring token |

The probes are served on `8080`, over HTTPS when the port serves TLS. A refused actuator request is audited.

## Who may ask and write

| Asker | Asks | Presents |
| :--- | :--- | :--- |
| An application, before an act | "May X?" | Its own token, addressed to the realm's `dann-rules`, whose grant covers the ruleset |
| An application, for its frontend | "What may X?" | The same; the answer covers every ruleset its grant covers, and no other |
| A policy enforcement point | The AuthZEN evaluation | The same |
| Envoy | The Envoy check | The person's own token, forwarded from the request, addressed to the system the route fronts |
| A workload | To read and write a ruleset | Its own token, addressed to the realm's `dann-rules`, whose grant covers writing the ruleset |

The asking system's token is an RFC 9068 JWT from the realm, with the audience `{issuer}/rules` (the realm's issuer
followed by `/rules`) and a scope naming each ruleset. An admin grants the rulesets in the console; a grant needs
Business Advanced (`authorize`).

| Scope | Allows |
| :--- | :--- |
| `read:invoices` | Asking about the ruleset `invoices` |
| `invoices` | The same. Deprecated, working until a major release removes it |
| `ask` | Asking about every ruleset the grant covers. A scope only, never granted itself, and it never writes |
| `write:invoices` | Reading the whole ruleset and writing its rules and values; not asking. Held by a workload alone |

Asking for a scope that was not granted is `400` `invalid_scope` at the token endpoint, with no token.

## The questions and their answers

| Question | Path | Body |
| :--- | :--- | :--- |
| May X? | `POST /realms/{realm_id}/rules/may` | `subject`, `ruleset`, `rule`, `fields` (each a text, a number, or `true`/`false`) |
| What may X? | `POST /realms/{realm_id}/rules/what-may` | `subject` |
| AuthZEN evaluation | `POST /realms/{realm_id}/access/v1/evaluation` | `subject` (`type`, `id`), `resource` (`type`, `id`), `action` (`name`), optional `properties` and `context` |

`subject` is the user's subject: the `sub` the realm gave them, a person or a workload. A field the question does not
send holds only where the value says any.

| Status | Body | Means |
| :--- | :--- | :--- |
| `200` | `{"decision":"yes"}` / AuthZEN `{"decision":true}` | Yes |
| `200` | `{"decision":"no","field":"amount"}` / AuthZEN `{"decision":false}` with `"context":{"field":"amount"}` | No, naming the field that did not hold |
| `200` | `{"rulesets": …}` | "What may X?": the subject's values under every rule of every ruleset the grant covers |
| `400` | `malformed_question` | Not a question: a field missing or of the wrong kind; through AuthZEN also a body not sent as `application/json` |
| `400` | `no_such_ruleset`, `no_such_rule` | The realm holds no ruleset or rule by that name |
| `400` | `unknown_subject` | The realm holds no user with that subject |
| `401` with `WWW-Authenticate: Bearer` | none | The token was refused |
| `403` with `insufficient_scope` | empty | The token's grant does not cover the ruleset named ("what may X?": covers none) |
| `403` | `not_licensed` | The licence does not let the connector on the subject's identity source be asked |
| `503` (AuthZEN: `500`) | `directory_down` | The connector on the subject's identity source did not answer |
| `404` | no `failure` | No such path, or the licence stopped granting `authorize` while the service ran |
| `405` with `Allow: POST` | none | AuthZEN: any method but `POST` |

A failed question carries `failure` and `message`; the message names neither the subject nor a group name. A failed
question gives no permission to go ahead. Through AuthZEN, a request carrying `X-Request-ID` is answered with the same,
a refusal included.

### The AuthZEN window's fields

| Request member | Reaches the rule as |
| :--- | :--- |
| `subject.id` | The subject asked about |
| `resource.type` | The ruleset's name |
| `action.name` | The rule's name |
| `subject.type`, `resource.id` | Fields named `subject.type` and `resource.id` |
| `subject.properties.role`, `resource.properties.status`, `action.properties.soft`, `context.time` | Fields named `subject.role`, `resource.status`, `action.soft`, `context.time` |

A member whose value is not text, a number or a boolean is not sent. Batch evaluation, the searches and the metadata
endpoint are not offered; an absent endpoint means not offered.

```bash
curl -X POST https://rules.example.com/realms/acme/access/v1/evaluation \
  -H "Authorization: Bearer $SYSTEM_TOKEN" -H "Content-Type: application/json" -H "X-Request-ID: 42" \
  -d '{"subject":{"type":"user","id":"6f1e0c1a-2b3c-4d5e-8f90-1a2b3c4d5e6f","properties":{"role":"admin"}},
       "action":{"name":"write"},
       "resource":{"type":"record","id":"record-2","properties":{"status":"archived"}}}'
```

## Writing a ruleset

Each path is under `/realms/{realm_id}/rules/` and names the ruleset once in the query,
`?name=invoices`, with the workload's token as `Authorization: Bearer`. Bodies are JSON, at most 256 KiB, the same as the
admin API's. Every success is `200`.

| Request | What it does | Answers |
| :--- | :--- | :--- |
| `GET ruleset` | Reads the description, the rules with their fields, and everyone's values | The ruleset, each rule with its `id` |
| `POST ruleset/rules` | Defines a rule; everyone's value starts at no | The rule, with its `id` |
| `PUT ruleset/rules/{rule_id}` | Replaces a rule's name and fields by those sent | The rule |
| `DELETE ruleset/rules/{rule_id}` | Removes a rule with its values | Nothing |
| `GET ruleset/rules/{rule_id}/values` | Reads every value under the rule | Everyone's first, then each group name's and each user's |
| `PUT ruleset/rules/{rule_id}/values` | Replaces one holder's value; one with no entries removes it | The value |

```bash
RULESET=https://rules.example.com/realms/acme/rules/ruleset
curl -X POST "$RULESET/rules?name=invoices" -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"name":"credit","fields":[{"name":"amount","kind":"NUMBER_AT_MOST_AT_LEAST_OR_BETWEEN"},
                                 {"name":"type","kind":"ALLOWED_VALUES"}]}'          # the answer's id is $RULE
curl -X PUT "$RULESET/rules/$RULE/values?name=invoices" -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"holder":{"kind":"GROUP_NAME","name":"Finance"},
       "entries":{"amount":{"form":"range","at_most":50000},"type":{"form":"allowed_values","values":["A","B"]}}}'
```

A `holder` is `{"kind":"EVERYONE"}`, `{"kind":"GROUP_NAME","name":…}` or `{"kind":"USER","name":<the sub>}`. A group name
is taken as written: a misspelt one is stored and matches nobody. A value holds one entry per field, `{"form":"any"}` or
the form its kind takes:

| Field `kind` | Entry |
| :--- | :--- |
| `ALLOWED_VALUES` | `{"form":"allowed_values","values":["A"]}` |
| `NUMBER_AT_MOST_AT_LEAST_OR_BETWEEN` | `{"form":"range","at_least":5,"at_most":20}`, one bound or both, whole numbers, each included |
| `STARTS_WITH` | `{"form":"prefix","prefix":"/finance/"}` |
| `SAME_AS_ANOTHER_FIELD`, `DIFFERENT_FROM_ANOTHER_FIELD` (the field also names `other_field`) | `{"form":"holds"}` |

A refused write stores nothing. A body with `failure` also carries `message`:

| Status | `failure` | Means | Fix |
| :--- | :--- | :--- | :--- |
| `400` | `malformed_rule` | Not a rule: no name or fields, a field named twice, an unknown kind, or a member the request does not have | Correct the body |
| `400` | `malformed_value` | Not a value, not one the rule's fields take, or a member the request does not have | Send one entry per field, in its kind's form |
| `401` | none | The token is missing, expired, of another realm, not addressed to `dann-rules` or revoked, or its workload is blocked or removed | Take a new token |
| `403` with `insufficient_scope` | none, empty body | Writing the ruleset is not granted or not in the scope, the token is not the workload's own, the realm holds no such ruleset, or `name` is missing or repeated | Check the scope, the grant and the ruleset's name |
| `404` | `no_such_rule` | The ruleset holds no rule with that id | Read the ruleset for its rules' ids |
| `404` | `unknown_subject` | The holder is no user of the realm | Send the `sub` the realm gave |
| `404` | none | No such path, or the licence stopped granting `authorize` | Check the path, then `authorize` in `/actuator/license` |
| `405` with `Allow` | none | The path does not take that method | Use one `Allow` names |
| `409` | `name_taken` | Another rule of the ruleset has the name | Change that rule, or choose another name |
| `409` | `values_do_not_fit` | Values already set do not fit the fields sent; `unfitting_values` says how many | Read the rule's values and change or remove those first, or define a new rule |
| `413` | none | The body is over 256 KiB | Send less |
| `503` with `error_code` `DANN-72026` | none | The audit trail takes no entry, so the write was not made | Restart the service and read the `DANN-72021` line before it, then repeat the write |

Any other `503` comes from something in front and does not say whether the write was made: read the ruleset again.
Every write and every refused one is in the audit trail, naming the workload; what it read is not.

## The Envoy check

Envoy's ext_authz `envoy.service.auth.v3.Authorization/Check` over gRPC. Each route names what it fronts in its own
`context_extensions`; `dann-rules` stores nothing about routes.

| `context_extensions` key | Carries |
| :--- | :--- |
| `dann_realm` | The realm's id; a token is checked for this realm alone |
| `dann_system` | The identity of the system the route fronts; the token must be addressed to that system's resource indicator. A system the realm does not hold denies every token |
| `dann_ruleset`, `dann_rule` | The ruleset and rule "may X?" is asked about. Neither: the token check alone. One without the other: a failed question, `malformed_question` |
| Any other key | A field of the question under that key, for a route naming a rule |

The question's fields also carry `method`, `path` (the query cut, the path normalised) and `host`, as Envoy reports
them; never what the client wrote in headers, query or body. A path that cannot be read safely is a failed question,
`malformed_question`.

| Outcome | Envoy sees |
| :--- | :--- |
| Allowed | OK, adding `dann-subject` and `dann-realm` request headers, replacing any of those names the client sent |
| Token refused | Denied `401` with the `WWW-Authenticate` challenge |
| A rule says no | Denied `403`, body `{"decision":"no","field":…}` |
| The person never granted the fronted system the ruleset at sign-in | Denied `403`, no body |
| `directory_down` | gRPC `UNAVAILABLE`: an error, answered with Envoy's `status_on_error` |
| Every other failed question | gRPC `FAILED_PRECONDITION`, the failure's name as the message: an error |
| Licence stopped granting `envoyCheck` while running | gRPC `UNIMPLEMENTED`: an error |

Groups and e-mail never travel as headers; an application reads a person's e-mail from userinfo with the token Envoy
forwards. Remove headers you do not want with Envoy's own header mutation. Envoy's `normalize_path`, `merge_slashes`
and `path_with_escaped_slashes_action` may be set so the application is handed the path the rule read.

A full working configuration is in [reference-envoy.md](./reference-envoy.md).
