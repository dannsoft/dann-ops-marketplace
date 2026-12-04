---
name: dann-rules
description: 'Run dann-rules, which answers what a user may do: "may X?", "what may X?", AuthZEN evaluation, and the Envoy ext_authz check on 9090. Covers licence, environment, TLS, how callers ask, refusals. Use for: deploying dann-rules, wiring Envoy or AuthZEN, 9090 not listening, insufficient_scope, directory_down.'
---

# DANN Rules

`dann-rules` (image `dannsoft/dann-rules`) answers what somebody may do. It holds a realm's rulesets, each rule with a
value per user (people and workloads), and answers yes or no. Admins write rulesets, rules and values in the console;
`dann-rules` only answers. It serves:

- **The two questions** on its HTTP port (`8080`): "may X?", which enforces before an act, and "what may X?", which a
  system hands to its frontend to show what someone may do.
- **The AuthZEN window** on the same port: "may X?" as an AuthZEN Authorization API 1.0 evaluation request.
- **The Envoy check**, gRPC on `DANN_RULES_ENVOY_PORT` (`9090`): Envoy's ext_authz `Check`.

This skill covers DANN `2027.0.x`; stop and say so if `build.version` is outside it:

```bash
curl -H "Authorization: Bearer $DANN_SECURITY_MONITORING_TOKEN" http://rules:8080/actuator/info   # build.version
```

- [reference.md](./reference.md): ports, every environment variable, health, who may ask, the questions and every
  answer, the AuthZEN field mapping, the Envoy `context_extensions` and outcomes.
- [reference-envoy.md](./reference-envoy.md): a full working Envoy configuration.
- [reference-symptoms.md](./reference-symptoms.md): symptom → cause → fix, and the service's start-up codes.

## Licence

Everything is sold in **Business Advanced** (no add-on carries it):

| What | Flag | `/actuator/license` field |
| :--- | :--- | :--- |
| The two questions and AuthZEN; writing rulesets and granting one to an asker | `AUTHORIZE` | `authorize` |
| The Envoy check, token check only | `ENVOY_CHECK` | `envoyCheck` |
| The Envoy check asking a rule | both | both |

`dann-rules` **starts on any licence**. Without `ENVOY_CHECK` at start it does not open the Envoy port and logs why.
Without `AUTHORIZE` no asker can be granted a ruleset, so every question is refused as an unaccepted token; a grant
already held keeps answering.

```bash
curl -H "Authorization: Bearer $DANN_SECURITY_MONITORING_TOKEN" http://rules:8080/actuator/license
# effective: true, authorize: true, envoyCheck: true
```

If a flag or `effective` is `false`, tell the operator first what will not work; Business Advanced adds it
(<https://www.dann.se/pricing>). The licence is read at start: restart after installing one (`dann-licensing`).

## Traps

1. **Nothing on `9090` is a licensing question first.** The port opens only when the start-up licence grants
   `ENVOY_CHECK`. A licence that stops granting it while running leaves every `Check` answered gRPC `UNIMPLEMENTED`.
2. **An asker needs an admin's grant of the ruleset.** Grant each asker only the rulesets it exists for (`ask` grants
   every ruleset of the realm). A ruleset outside the grant is refused `403` `insufficient_scope`.
3. **The token is the asking system's own**, from the realm with its own credential: an RFC 9068 JWT whose audience is
   the realm's issuer followed by `/rules` (`https://id.example.com/realms/acme/rules`), its scope naming the
   rulesets. A person's token never reaches `dann-rules`: a browser never asks, and no answer carries CORS headers.
4. **A failed question is not a no, and never a permission.** No such ruleset or rule, an unknown subject, a malformed
   question, a licence that does not reach the person's directory, or a directory down: the application must not go
   ahead.
5. **Group names are asked of the connector on each person's identity source.** `dann-rules` needs network reach to
   every such connector; one unreachable or slower than the lookup timeouts fails questions with `directory_down`
   (`503`; `500` through AuthZEN; gRPC `UNAVAILABLE` to Envoy).
6. **Leave Envoy's `failure_mode_allow` off**, or Envoy lets requests through whenever `dann-rules` cannot answer.
7. **A setting it does not read stops its start** with `DANN-90007`, naming it: an unknown `DANN_RULES_*` name.
8. **Same `DANN_ENCRYPT_*` values, licence and release as every other service.** The console migrates the schema:
   move `dann-rules` to a new release only after the console's migrations have run.

## Running it

```bash
docker run \
  -v /path/to/license.key:/run/secrets/dann-license-key:ro \
  -e DANN_DATABASE_URL=postgresql://db-host:5432/dann \
  -e DANN_DATABASE_USERNAME=dann \
  -e DANN_DATABASE_PASSWORD=password \
  -e DANN_ENCRYPT_KEY=<the key the console uses> \
  -e DANN_SECURITY_MONITORING_TOKEN=<a long random token> \
  -e DANN_SERVER_TLS_CERTIFICATE=file:/certs/chain.pem \
  -e DANN_SERVER_TLS_PRIVATE_KEY=file:/certs/key.pem \
  -v /path/to/certs:/certs:ro \
  dannsoft/dann-rules:2027.0.0
```

- **HTTPS on `8080`:** `DANN_SERVER_TLS_CERTIFICATE` and `DANN_SERVER_TLS_PRIVATE_KEY` (PEM, both or neither, key
  unencrypted), or TLS terminated in front. AuthZEN requires a secured connection from the enforcement point.
- **TLS on `9090`:** `DANN_RULES_ENVOY_TLS_CERTIFICATE` and `DANN_RULES_ENVOY_TLS_PRIVATE_KEY`, same forms; unset, plain
  HTTP/2. An unusable value stops the start under any licence.

## How a caller asks

Every question is a `POST` under the realm with the asking system's token as `Authorization: Bearer`. The OpenAPI
description is at `/openapi.yaml`.

1. **An application enforcing an act** asks "may X?":

   ```bash
   curl -X POST https://rules.example.com/realms/acme/rules/may \
     -H "Authorization: Bearer $SYSTEM_TOKEN" -H "Content-Type: application/json" \
     -d '{"subject":"6f1e0c1a-2b3c-4d5e-8f90-1a2b3c4d5e6f","ruleset":"invoices","rule":"credit","fields":{"amount":40000,"type":"A"}}'
   # {"decision":"yes"}  or  {"decision":"no","field":"amount"}
   ```

2. **An application showing what someone may do** posts `{"subject": …}` to `/realms/{realm_id}/rules/what-may` and
   serves the answer to its frontend, where the `@dann/rules` JavaScript library (npmjs.com) reads it. A backend never
   decides from it.
3. **An AuthZEN policy enforcement point** posts to `/realms/{realm_id}/access/v1/evaluation`: `subject.id` is the
   `sub`, `resource.type` the ruleset, `action.name` the rule; other members become fields (mapping in
   [reference.md](./reference.md#the-authzen-windows-fields)). Only evaluation is offered.
4. **Envoy** calls the gRPC check on `9090`. Each route's `context_extensions` name `dann_realm`, `dann_system` (the
   fronted system's identity) and optionally `dann_ruleset` and `dann_rule`; allowed requests reach the application
   with `dann-subject` and `dann-realm` headers.

## Default action

- **Envoy cannot reach the check, or blocks everything:** (1) `/actuator/license` → `envoyCheck`, `effective`; restart
  after a licence change; (2) the start-up log says the Envoy check listens, with its port; (3) Envoy's cluster speaks
  HTTP/2 to that port, with TLS exactly when `DANN_RULES_ENVOY_TLS_*` is set; (4) `dann_realm` and `dann_system` name
  a realm and a system it holds.
- **A question is refused:** `401` → the token is missing or not accepted (trap 3); `403` `insufficient_scope` → the grant lacks the ruleset;
  `403` `not_licensed` → the licence does not let the person's directory be asked. The reason is in the audit trail
  and operator log, never the response.
- **A question fails:** read `failure` in the body and use [reference-symptoms.md](./reference-symptoms.md).

Granting a ruleset, changing a rule or its values, and changing Envoy's routes change what is allowed: confirm with
the operator.
