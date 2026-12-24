# DANN Events and the webhook e-mail relay: reference (`2027.1.x`)

The relay's answers, the error codes and the symptom tables are in
[reference-troubleshooting.md](./reference-troubleshooting.md).

## `dann-events`: environment

A duration is ISO-8601 (`PT10S`) or the short form (`10s`). A name under `DANN_EVENTS_` that the service does not read
stops its start.

| Variable | Default | Meaning |
| :--- | :--- | :--- |
| `DANN_EVENTS_DRAIN_INTERVAL` | `PT1S` | Wait between passes that turn waiting events into deliveries. Positive |
| `DANN_EVENTS_SEND_INTERVAL` | `PT1S` | Wait between delivery passes. Positive |
| `DANN_EVENTS_SEND_ATTEMPTS` | `5` | Attempts a delivery gets while its receiver does not answer. At least 1 |
| `DANN_EVENTS_SEND_RESPONSE_TIMEOUT` | `PT10S` | How long a receiver has to answer, and to send the next part of its answer. Positive |
| `DANN_EVENTS_SEND_CONNECT_TIMEOUT` | `PT5S` | How long a receiver has to accept the connection. Positive |
| `DANN_EVENTS_RETENTION_INTERVAL` | `PT1H` | Wait between retention sweeps. Positive |
| `DANN_EVENTS_RETENTION_MAXIMUM` | `P90D` | The instance maximum a realm's event retention narrows within. The same value on the console and `dann-worker` |

It also needs the common settings:

- the database: `DANN_DATABASE_URL` (`postgresql://host:5432/dann`, `mariadb://…`, `mysql://…` or
  `oracle://host:1521/SERVICE`), `DANN_DATABASE_USERNAME`, `DANN_DATABASE_PASSWORD`, and the other `DANN_DATABASE_*`
  settings. Its defaults: `DANN_DATABASE_CONNECTIONS` `5`, `DANN_DATABASE_CONNECTIONS_AT_START` `2`,
  `DANN_DATABASE_STATEMENT_TIMEOUT` `30s`;
- the same encryption settings as every other service: `DANN_ENCRYPT_KEY` or `DANN_ENCRYPT_KEY_FILE`, and
  `DANN_ENCRYPT_MODE`;
- `DANN_SECURITY_MONITORING_TOKEN`, the licence file at `/run/secrets/dann-license-key` (or `DANN_LICENSE_KEY_FILE`
  / `DANN_LICENSE_KEY`), and the audit master key (`DANN_AUDIT_MASTER_KEY_FILE` / `DANN_AUDIT_MASTER_KEY`);
- optionally `DANN_OUTBOUND_TLS_CA_CERTIFICATES` (a PEM file of the certificates a receiver's TLS is verified against,
  in place of the image's CA bundle), TLS on its port (`DANN_SERVER_TLS_CERTIFICATE`, `DANN_SERVER_TLS_PRIVATE_KEY`),
  `DANN_SERVER_IDLE_TIMEOUT` (`75s`), `DANN_PROCESSORS`, `DANN_MEMORY_LIMIT`, logging (`DANN_LOGGING_*`) and OpenTelemetry
  (`DANN_OBSERVABILITY_OTLP_METRICS_ENABLED`, `DANN_TRACING_SAMPLING_PROBABILITY`, `DANN_OTLP_*`).

A receiver's TLS is verified against the image's CA bundle unless `DANN_OUTBOUND_TLS_CA_CERTIFICATES` names another.

```bash
docker run \
  -e DANN_DATABASE_URL=postgresql://db-host:5432/dann \
  -e DANN_DATABASE_USERNAME=dann -e DANN_DATABASE_PASSWORD=password \
  -e DANN_ENCRYPT_KEY="$DANN_ENCRYPT_KEY" \
  -e DANN_SECURITY_MONITORING_TOKEN="$DANN_SECURITY_MONITORING_TOKEN" \
  -v "$PWD/secrets/dann-license-key:/run/secrets/dann-license-key:ro" \
  dannsoft/dann-events:2027.1.0
```

## The relay: environment

A list is comma-separated. A duration is `5s` or `PT5S`. A name under `DANN_RELAY_` that the relay does not read stops its start.

| Variable | Default | Meaning |
| :--- | :--- | :--- |
| `DANN_RELAY_ADDRESSES` | none: the relay does not start | Every address DANN answers on: `http` or `https`, a host, an optional port and path; no user info, query or fragment. Include the address each realm's issuer lies under and the console's `DANN_INSTANCE_ISSUER` value |
| `DANN_RELAY_MAIL_HOST` | none: the relay does not start | The mail server's host name or address, the name its certificate is checked against |
| `DANN_RELAY_MAIL_PORT` | `465` for `tls`, `587` for `starttls`, `25` for `none` | The mail server's port |
| `DANN_RELAY_MAIL_SECURITY` | `tls` | `tls` (TLS from the first octet), `starttls`, or `none` (only to a loopback address or a host in `DANN_RELAY_MAIL_CLEAR_TEXT_HOSTS`, with no username or password) |
| `DANN_RELAY_MAIL_USERNAME` | none: no authentication | The username, set together with the password. From the environment or a secret, never in an image |
| `DANN_RELAY_MAIL_PASSWORD` | none | The password, sent only over TLS |
| `DANN_RELAY_MAIL_SENDER` | none: the relay does not start | The plain address mail is sent from, and bounces go to, such as `no-reply@example.com` |
| `DANN_RELAY_MAIL_CLEAR_TEXT_HOSTS` | none | Hosts besides a loopback address that `none` may be used for |
| `DANN_RELAY_MAIL_CONNECT_TIMEOUT` | `PT2S` | How long the mail server has to accept a connection |
| `DANN_RELAY_MAIL_RESPONSE_TIMEOUT` | `PT5S` | How long the mail server has to answer each command, the end of the mail included |
| `DANN_RELAY_MAIL_ATTEMPTS` | `20` | The most tries of one mail, about an hour with the default pause. At least 1. Deprecated name: `DANN_RELAY_MAIL_TRIES` |
| `DANN_RELAY_MAIL_PAUSE_BETWEEN_ATTEMPTS` | `PT0.25S` | The first wait before a mail is tried again; it doubles each time, at most five minutes. Deprecated name: `DANN_RELAY_MAIL_PAUSE_BETWEEN_TRIES` |
| `DANN_RELAY_RESPONSE_TIMEOUT` | `PT8S` | How long the relay has to check a delivery and write its mail before it answers. Keep it below `DANN_EVENTS_SEND_RESPONSE_TIMEOUT` |
| `DANN_RELAY_MAX_WAITING_MAILS` | `10000` | The most mails the relay holds; a full relay answers `503`. At least 1 |
| `DANN_RELAY_MAIL_LIFETIME` | `PT1H` | How long a mail without an expiry is tried |
| `DANN_RELAY_MAIL_MAX_CONNECTIONS` | `4` | How many mails are handed over at once. At least 1 |

The relay answers `202` once it holds the mail, then tries it until the code or link expires, or for `DANN_RELAY_MAIL_LIFETIME`. What happens after shows in the relay's metrics and log, not in the delivery log.

It also reads `DANN_SECURITY_MONITORING_TOKEN`, TLS on its port (`DANN_SERVER_TLS_CERTIFICATE`,
`DANN_SERVER_TLS_PRIVATE_KEY`: a file, `file:` and a path, or the PEM text; the key unencrypted), the audit master key,
`DANN_SERVER_IDLE_TIMEOUT`, `DANN_PROCESSORS`, logging and OpenTelemetry. It needs no database, no
encryption key and no licence.

```bash
docker run \
  -e DANN_RELAY_ADDRESSES=https://id.example.com,https://console.id.example.com \
  -e DANN_RELAY_MAIL_HOST=smtp.example.com \
  -e DANN_RELAY_MAIL_SENDER=no-reply@example.com \
  -e DANN_RELAY_MAIL_USERNAME=dann-relay -e DANN_RELAY_MAIL_PASSWORD="$SMTP_PASSWORD" \
  -e DANN_SERVER_TLS_CERTIFICATE=file:/run/secrets/relay.crt \
  -e DANN_SERVER_TLS_PRIVATE_KEY=file:/run/secrets/relay.key \
  -e DANN_SECURITY_MONITORING_TOKEN="$DANN_SECURITY_MONITORING_TOKEN" \
  dannsoft/dann-webhook-email-relay:2027.1.0
```

## Health and the actuator

| Path | `dann-events` | The relay | Token |
| :--- | :--- | :--- | :--- |
| `/actuator/health/liveness`, `/actuator/health/readiness` | yes | yes | open, for the platform's probes |
| `/actuator/health`, `/actuator/info`, `/actuator/metrics`, `/actuator/prometheus`, `/actuator/license` | yes | yes | monitoring token |
| `/actuator/encryptionkeys` | yes | yes, an empty list: it holds no encryption key | monitoring token |
| `POST /webhook` | no | yes | none: the message's signature is its proof |

Both serve on `8080`. `dann-events` has no API: any path outside the actuator is refused. The relay answers `401` to
any path but `/webhook` and the actuator. A request `dann-events` refuses at its actuator is audited, under the Audit
add-on. `/actuator/license` on either shows the licence that service was given; the relay runs without one.

## The event kinds

A subscription's `selection` names these. "Flag" is what the act that writes the event needs; "none" means every
tier.

| Kind | What it says | Flag | The relay writes mail |
| :--- | :--- | :--- | :--- |
| `PRESENCE_ENDED` | A presence has ended | none (its back-channel logout needs `openId`) | no |
| `USER_BLOCKED` | A person is blocked | none | no |
| `USER_REMOVED` | A person has been removed; the subject is never reused | none | no |
| `GRANT_REVOKED` | A delegation no longer exists | none | no |
| `GRANT_NARROWED` | A delegation covers less than it did | none | no |
| `ACCESS_TOKEN_REVOKED` | One access token no longer authorises anything | `tokenRevocation` | no |
| `SIGN_IN_CODE_REQUESTED` | A person asked to sign in by code; the code | `authorizationCodeFlow` | yes |
| `SIGN_IN_LINK_REQUESTED` | A person asked to sign in by link; the link | `authorizationCodeFlow` | yes |
| `SIGN_IN_LINK_AND_CODE_REQUESTED` | The same where the identity source offers both; the link and the code | `authorizationCodeFlow` | yes |
| `PASSWORD_RESET_REQUESTED` | A person asked to reset their password; the code | `passwordReset` | yes |
| `USER_INVITED` | An operator invited a person; where to begin, and the code | `selfService` | yes |
| `USER_INVITED_TO_SIGN_IN` | An operator invited a person to an identity source without password | `selfService` | yes |
| `PASSWORD_REPLACEMENT_CODE_ISSUED` | A person or console admin must set a new password; the code | none for a console admin | yes |

The instance's own events are one kind: a console admin's `PASSWORD_REPLACEMENT_CODE_ISSUED`. It is written only
when the console has `DANN_INSTANCE_ISSUER`. Every other kind comes from a realm; an instance subscription hears every
realm's.

⚠️ The kinds that carry a code or a link carry a secret and the person's address. Anyone who may read the delivery
log can read them until the event is purged.

## What a receiver gets

| | A subscriber | A back-channel logout participant |
| :--- | :--- | :--- |
| Where | The subscription's `receives_at`, or the Instance Application's, as configured at each attempt | The system's `backchannel_logout_uri` |
| Request | `POST`, `Content-Type: application/secevent+jwt`, the security event token as the body | `POST`, form-encoded `logout_token` |
| Headers | `DANN-Event-Id`, `DANN-Event-Sequence` | the same |
| Credential | none: no `Authorization` header | none |
| Proof | the signature, against the keys the issuer publishes | the logout token's signature |
| Answer | any `2xx` (RFC 8935 says `202`) | any `2xx` |

- Every subscriber of an event gets the same bytes. A realm's event is signed by that realm; the instance's by the
  instance, whose keys are at `/.well-known/jwks.json` below `DANN_INSTANCE_ISSUER`.
- `DANN-Event-Id` is the same in every retry and redelivery of one event: it is how a receiver tells a repeat. A
  receiver seeing an id again answers as it did the first time and skips the work.
- `DANN-Event-Sequence` orders events within one realm, or within the instance: of two events where one happened after
  the other, the later has the higher number. Gaps mean nothing, and deliveries arrive in any order.
- Neither header is signed. Use them to identify and order, never to authorise.
- `event_timestamp` in a body is in seconds.

## Delivery states

| State | Means | Sent again by itself |
| :--- | :--- | :--- |
| `DELIVERED` | The receiver answered `2xx` | no |
| `NOT_DELIVERED` | Any other status, a redirect included | no: fix the receiver, then redeliver |
| `UNKNOWN` | No connection, or no status within `DANN_EVENTS_SEND_RESPONSE_TIMEOUT` | yes, the same message, up to `DANN_EVENTS_SEND_ATTEMPTS` attempts |
| settled unsent, no attempt | The subscription or system is gone, the system has no back-channel logout address, the address is not `https` (`DANN-65005`), or the address is one deliveries are not sent to (`DANN-65004`) | no |

The receiver's answer body is kept as the attempt's detail, up to 2,000 characters. A `dann-events` replica that stops
while sending a delivery delays it by up to 50 seconds with the default timeouts; another replica then sends the same
message.

## Redelivery and the delivery log

| Act | Console | Admin API | Permission |
| :--- | :--- | :--- | :--- |
| Read a realm's log | the realm's **Deliveries** | `GET /api/authentication/realms/{realm_id}/event-deliveries` | `view-event-delivery` |
| Redeliver a realm's event | **Deliveries** | `POST /api/authentication/realms/{realm_id}/event-deliveries/{delivery_id}/redeliver` | `redeliver-event` |
| Read the instance's log | **Instance deliveries** | `GET /api/instance/event-deliveries` | `view-instance-event-delivery` |
| Redeliver an instance event | **Instance deliveries** | `POST /api/instance/event-deliveries/{deliveryId}/redeliver` | `redeliver-instance-event` |

- The logs take `status` (`DELIVERED`, `NOT_DELIVERED` or `UNKNOWN`), `delivered_to` (an exact address), `limit` (1 to
  200, default 50) and `after` (the `next` cursor). A search is an exact match.
- A realm's event delivered to an instance subscription, the relay's mail among them, is in that realm's log. Only a
  console admin's code is in the instance's log.
- A redelivery takes no body and answers `{"delivery_id": …}`, the new delivery. It sends the same message, with the
  same `jti` and event id, to the receiver's address as it is now.
- It answers `409` when the event is no longer kept, or when `dann-events` has not finished trying that receiver.

## Event retention

- The instance sets the maximum with `DANN_EVENTS_RETENTION_MAXIMUM` (`P90D`), the same on the console,
  `dann-events` and `dann-worker`.
- A realm may ask for less on its settings (`eventRetentionMs`). Asking for more is stored and buys nothing. Zero or
  less is refused with `400`.
- `GET /api/authentication/realms` shows what each realm asked for (`event_retention_ms`) and what it gets
  (`effective_event_retention_ms`).
- An event older than its retention is purged with its deliveries and attempts once every delivery is settled. One
  still being tried is kept.

## Subscriptions in the admin API

| Act | Call | Permission |
| :--- | :--- | :--- |
| List a realm's | `GET /api/authentication/realms/{realm_id}/subscriptions` | `view-subscription` |
| Create or change a realm's | `POST /api/authentication/realms/{realm_id}/subscriptions`: `receiver` (system id), `receives_at`, `selection`; `id` to change one | `create-subscription` / `configure-subscription` |
| Remove a realm's | `DELETE /api/authentication/realms/{realm_id}/subscriptions/{subscriptionId}` | `remove-subscription` |
| Register a receiving Instance Application | `POST /api/instance/applications`: `label`, `receives_at` | `create-instance-application` |
| List the instance's | `GET /api/instance/subscriptions` | `view-instance-subscription` |
| Create or change the instance's | `POST /api/instance/subscriptions`: `application_id` (`client_id`), `selection`; `id` to change one | `create-instance-subscription` / `configure-instance-subscription` |
| Remove the instance's | `DELETE /api/instance/subscriptions/{subscriptionId}` | `remove-instance-subscription` |

Refusals worth knowing:

- `400`: an address that is not `https`, not absolute or carries a fragment; an empty `selection`; an unknown kind; a
  receiver the realm does not register; no `application_id`, or one no Instance Application has.
- `409` on a realm's: the realm already delivers to that address, or the receiver is one of DANN's own systems.
- `409` on the instance's: the Instance Application holds no address to receive at.
- `409` on an Instance Application: another one already receives at that address.

An address is never normalised: a trailing slash makes a different address.
