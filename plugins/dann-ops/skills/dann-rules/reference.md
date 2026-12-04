# DANN Rules: reference (`2027.0.x`)

Symptoms and codes are in [reference-symptoms.md](./reference-symptoms.md).

## Ports

| Port | Serves |
| :--- | :--- |
| `8080` (`DANN_SERVER_PORT`) | The two questions, the AuthZEN window, `/openapi.yaml` and Actuator. HTTPS when `DANN_SERVER_TLS_*` is set, plain HTTP otherwise. |
| `9090` (`DANN_RULES_ENVOY_PORT`) | The Envoy check, gRPC. Opened only when the licence the service started with grants `ENVOY_CHECK`. Its own TLS from `DANN_RULES_ENVOY_TLS_*`, plain HTTP/2 otherwise. |

## Environment variables

Every setting is one `DANN_*` environment variable. A `DANN_RULES_*` name it does not read stops the start with `DANN-90007`,
naming the variable. Durations are ISO-8601 (`PT10S`) or the short form (`10s`).

### Its own

| Env var | Default | Meaning |
| :--- | :--- | :--- |
| `DANN_RULES_ENVOY_PORT` | `9090` | The port the Envoy check's gRPC listener binds |
| `DANN_RULES_ENVOY_TLS_CERTIFICATE` | unset: plain HTTP/2 | The certificate chain the listener presents: a file, `file:` and a path, or the PEM text itself |
| `DANN_RULES_ENVOY_TLS_PRIVATE_KEY` | unset | Its unencrypted private key, in the same forms; both or neither |
| `DANN_RULES_LOOKUP_CONNECT_TIMEOUT` | `5s` | How long a connection to the connector on a person's identity source may take |
| `DANN_RULES_LOOKUP_RESPONSE_TIMEOUT` | `5s` | How long that connector's answer may take |

A connector that cannot be reached, or does not answer, within the lookup timeouts counts as a directory that is
down (`directory_down`).

### The server and its monitoring

| Env var | Default | Meaning |
| :--- | :--- | :--- |
| `DANN_SERVER_PORT`, `DANN_SERVER_ADDRESS` | `8080`, every address | Where the HTTP server listens; the address is an IP address |
| `DANN_SERVER_TLS_CERTIFICATE` | unset: plain HTTP | The certificate chain port `8080` presents: a file, `file:` and a path, or the PEM text itself |
| `DANN_SERVER_TLS_PRIVATE_KEY` | unset | Its unencrypted private key, in the same forms. One without the other, an encrypted key, a key that is not the certificate's, or a keystore stops the start, naming the setting |
| `DANN_SERVER_IDLE_TIMEOUT` | `75s` | How long a client connection may stay open with no request before the service closes it; keep it above the load balancer's idle timeout |
| `DANN_SECURITY_MONITORING_TOKEN` | unset: only the probes answer | The bearer token every actuator endpoint but the two probes answers to |
| `TZ` | `UTC` | The zone the logs' times are written in |

A keystore converts to PEM once: `keytool -importkeystore` to PKCS#12, then `openssl pkcs12` to PEM.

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
| `DANN_PROCESSORS` | every processor the container gives | The processor count it sizes itself by; set it to the CPU request |
| `DANN_VM_OPTIONS` | none | Options for the binary's virtual machine |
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

## Who may ask

| Asker | Asks | Presents |
| :--- | :--- | :--- |
| An application, before an act | "May X?" | Its own token, addressed to the realm's `dann-rules`, whose grant covers the ruleset |
| An application, for its frontend | "What may X?" | The same; the answer covers every ruleset its grant covers, and no other |
| A policy enforcement point | The AuthZEN evaluation | The same |
| Envoy | The Envoy check | The person's own token, forwarded from the request, addressed to the system the route fronts |

The asking system's token is an RFC 9068 JWT from the realm, with the audience `{issuer}/rules` (the realm's issuer
followed by `/rules`) and a scope naming each ruleset it asks about, or `ask` for every ruleset its grant covers. An
admin grants the asker its rulesets in the console; a grant needs `AUTHORIZE`.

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
| `200` | `{"decision":"no","field":"amount"}` / AuthZEN `{"decision":false}` | No, naming the field that did not hold |
| `200` | `{"rulesets": …}` | "What may X?": the subject's values under every rule of every ruleset the grant covers |
| `400` | `malformed_question` | Not a question: a field missing or of the wrong kind; through AuthZEN also a body not sent as `application/json` |
| `400` | `no_such_ruleset`, `no_such_rule` | The realm holds no ruleset or rule by that name |
| `400` | `unknown_subject` | The realm holds no user with that subject |
| `401` with `WWW-Authenticate: Bearer` | none | The token was refused |
| `403` with `insufficient_scope` | empty | The token's grant does not cover the ruleset named ("what may X?": covers none) |
| `403` | `not_licensed` | The licence does not let the connector on the subject's identity source be asked |
| `503` (AuthZEN: `500`) | `directory_down` | The connector on the subject's identity source did not answer |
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
them; never what the client wrote in headers, query or body. A path no rule can read safely
is a failed question, `malformed_question`.

| Outcome | Envoy sees |
| :--- | :--- |
| Allowed | OK, adding `dann-subject` and `dann-realm` request headers, replacing any of those names the client sent |
| Token refused | Denied `401` with the `WWW-Authenticate` challenge |
| A rule says no | Denied `403`, body `{"decision":"no","field":…}` |
| The person never granted the fronted system the ruleset at sign-in | Denied `403`, no body |
| `directory_down` | gRPC `UNAVAILABLE`: an error, answered with Envoy's `status_on_error` |
| Every other failed question | gRPC `FAILED_PRECONDITION`, the failure's name as the message: an error |
| Licence stopped granting `ENVOY_CHECK` while running | gRPC `UNIMPLEMENTED`: an error |

Groups and e-mail never travel as headers; an application reads a person's e-mail from userinfo with the token Envoy
forwards. Remove headers you do not want with Envoy's own header mutation. Envoy's `normalize_path`, `merge_slashes`
and `path_with_escaped_slashes_action` may be set so the application is handed the path the rule read.

A full working configuration is in [reference-envoy.md](./reference-envoy.md).
