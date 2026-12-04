---
name: dann-events
description: 'Run dann-events (webhooks, back-channel logout delivery) and dann-webhook-email-relay (mail for sign-in codes, links, invitations, password codes). Covers settings, subscriptions, receivers, redelivery, retention, DANN-650xx/680xx. Use for: webhook not delivered, back-channel logout not sent, no mail arrives, redeliver, duplicate webhook.'
---

# DANN Events and the webhook e-mail relay

Two services, images under `dannsoft/`, both on port `8080`:

- **`dann-events`** sends each event's message, already written and signed, to every receiver: a back-channel logout
  token to each system that took part in a presence that ended, and the event's security event token to every
  receiver a subscription names. It serves only its actuator.
- **`dann-webhook-email-relay`** turns the events delivered to it (sign-in codes, sign-in links, invitations, password
  codes) into mail for the operator's mail server. No database; serves `POST /webhook` and its actuator.

This skill covers DANN `2027.0.x`; stop and say so if either `build.version` is outside it:

```bash
curl -H "Authorization: Bearer $DANN_SECURITY_MONITORING_TOKEN" http://events:8080/actuator/info   # build.version
curl -H "Authorization: Bearer $DANN_SECURITY_MONITORING_TOKEN" http://relay:8080/actuator/info    # build.version
```

- [reference.md](./reference.md): both services' environment tables and `docker run` examples, health endpoints, the
  event kinds with their licence flags, what a receiver gets, delivery states, the delivery log and redelivery API,
  event retention, and the subscription admin API with its refusals.
- [reference-troubleshooting.md](./reference-troubleshooting.md): the relay's answers, every `DANN-650xx`/`DANN-680xx`
  code, and the symptom tables for undelivered events and missing mail.

## When to run them

- **`dann-events`** when there is a subscription or back-channel logout. Without it events wait; the acts are
  unaffected. Replicas can share one database.
- **The relay** when people get codes, links or invitations by mail and no receiver of your own writes it.
- Run every service at the same release.

## Licence

Neither service is licence-gated. A licence gates the **act**: an act the licence refuses writes no event, so nothing
is delivered. Check on `dann-access` or the console (these two serve no `/actuator/license`):

```bash
curl -H "Authorization: Bearer $DANN_SECURITY_MONITORING_TOKEN" http://access:8080/actuator/license
```

Each kind's flag is in [reference.md](./reference.md#the-event-kinds). Back-channel logout (`openId`), sign-in codes
and links and a realm person's password replacement code (`authorizationCodeFlow`) need **Basic**; password resets
(`passwordReset`), invitations (`selfService`) and token revocation (`tokenRevocation`) need **Business**; the other
kinds, and a console admin's code, every tier.

If the flag or `effective` is off, tell the operator first: the act is refused, so no event exists; name the tier
(<https://www.dann.se/pricing>; installing: `dann-licensing`). Give `dann-events` the same licence file as the other
services; its own audit entries need the Audit add-on.

## Traps

1. **A subscriber's address is `https`.** The console and admin API refuse any other with `400`. A system's
   back-channel logout address may be `http` or `https`.
2. **The relay is a subscriber, so it needs TLS** (`DANN_SERVER_TLS_CERTIFICATE`, `DANN_SERVER_TLS_PRIVATE_KEY`) with a
   certificate the `dann-events` image trusts for its address's host; there is no setting for an extra CA. Untrusted
   shows as `UNKNOWN` in the delivery log.
3. **A selection names its kinds; empty is not "everything".** A kind added in a later release is never delivered until
   a subscription names it.
4. **A receiver spots a repeat by `DANN-Event-Id`, not the `jti`.** The id is the same in a retry and a redelivery; a
   receiver that has seen it answers as before and skips the work. The headers are not signed: verify the message's
   signature for proof.
5. **Only no answer is retried.** `2xx` is `DELIVERED`; any other status, a redirect included, is `NOT_DELIVERED` and
   never resent by itself. Only `UNKNOWN` is retried, up to `DANN_EVENTS_SEND_ATTEMPTS`. Fix a receiver that answers
   `500`, then redeliver.
6. **Same `DANN_ENCRYPT_*` settings as every other service**, or `dann-events` cannot send what they wrote.
7. **Same `DANN_EVENTS_RETENTION_MAXIMUM` on the console, `dann-events` and `dann-worker`.** A purged event cannot be
   redelivered (`409`).
8. **The relay must trust the issuer of every message.** `DANN_RELAY_ADDRESSES` lists the address each realm's issuer
   lies under and the console's `DANN_INSTANCE_ISSUER` value, or messages are refused (`400 invalid_issuer`,
   `DANN-68002`). The relay must reach those addresses.
9. **A refused mail is not retried.** A relay answer other than `2xx` (mail server down, wrong credential) is
   `NOT_DELIVERED`: fix the cause, then redeliver. An expired code is refused (`DANN-68005`); the person asks for a
   new one.

## Set up a subscription

Saving a subscription or an Instance Application changes state: confirm the address and selection with the operator.

**A realm's subscription** names a realm system as receiver, its `https` address and the kinds: the realm's
**Subscriptions** screen, or the admin API (session and anti-CSRF pair: `dann-realm-provisioning`):

```bash
session -X POST "$CONSOLE/api/authentication/realms/acme/subscriptions" -H 'Content-Type: application/json' \
  -d '{"receiver":"<system id>","receives_at":"https://hr.example.com/dann-events",
       "selection":["USER_REMOVED","GRANT_REVOKED"]}'          # 200 → the saved subscription, with its id
```

Send `id` to change one; `DELETE …/subscriptions/{id}` removes it. Permissions and refusals: [reference.md](./reference.md#subscriptions-in-the-admin-api).

**An instance subscription** hears every realm, later ones included:

1. Register the receiver under **Instance Applications** (`POST /api/instance/applications`
   `{"label":"…","receives_at":"https://…"}`); no secret needed. Note its `client_id`.
2. Subscribe it under **Instance subscriptions** (`POST /api/instance/subscriptions`
   `{"application_id":"<client_id>","selection":[…]}`).

**Back-channel logout** needs no subscription: set the system's `backchannel_logout_uri`.

## Set up the relay

1. Run it with `DANN_RELAY_ADDRESSES`, `DANN_RELAY_MAIL_HOST`, `DANN_RELAY_MAIL_SENDER` (it does not start without
   them) and, unless the mail server trusts the relay's address, `DANN_RELAY_MAIL_USERNAME` and
   `DANN_RELAY_MAIL_PASSWORD`. Give it TLS on its port (trap 2) and a monitoring token.
2. Publish its port to `dann-events`, the platform's probes and monitoring, and nothing else.
3. Register it as an Instance Application receiving at its `/webhook` route, such as
   `https://relay.internal.example.com:8080/webhook`; no secret.
4. Subscribe it at the instance to the seven kinds: `SIGN_IN_CODE_REQUESTED`, `SIGN_IN_LINK_REQUESTED`,
   `SIGN_IN_LINK_AND_CODE_REQUESTED`, `USER_INVITED`, `USER_INVITED_TO_SIGN_IN`, `PASSWORD_REPLACEMENT_CODE_ISSUED`,
   `PASSWORD_RESET_REQUESTED`. One instance subscription covers every realm.
5. Use a mail server taking submission with a password over TLS (`DANN_RELAY_MAIL_SECURITY` `tls`, the default, or
   `starttls`). `none` is allowed only to loopback or `DANN_RELAY_MAIL_CLEAR_TEXT_HOSTS`, with no credential, and
   sends every code in clear on that hop.
6. Set up SPF, DKIM and DMARC for the sender's domain, or large mailbox providers refuse or junk the mail.

Once the mail server accepts a mail, its queue, retries and bounces (to the sender address) are the server's.

## Default action

- **Events are not delivered:** read the delivery log (the realm's **Deliveries**, or
  `GET /api/authentication/realms/{realm_id}/event-deliveries?status=NOT_DELIVERED`; a console admin's code is under
  **Instance deliveries**). No row: check `dann-events` runs, a subscription selects the kind, the act's licence flag
  is on, and its log for `DANN-650xx`. A row shows the status, the receiver's answer and body.
- **No mail arrives:** find the delivery in the realm's log, read its status and detail, then the relay's log line
  `A delivery was answered` with its `DANN-680xx` code.

Then the symptom tables in [reference-troubleshooting.md](./reference-troubleshooting.md). Redelivering changes
state: confirm with the operator.
