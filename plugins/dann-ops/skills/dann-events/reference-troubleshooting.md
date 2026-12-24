# DANN Events and the webhook e-mail relay: troubleshooting (`2027.1.x`)

## What the relay answers

The delivery log shows the status, and the body as the attempt's detail. The relay's log line
`A delivery was answered` carries the event id and sequence, the status, the reason and, where there is something to
do, the error code.

| Status | Body | Code | When |
| :--- | :--- | :--- | :--- |
| `202` | empty | | The relay holds the mail and hands it to the mail server separately; what happens then is in the relay's log and metrics, never the delivery log |
| `400` | `invalid_request` | | Not a signed security event token |
| `400` | `invalid_issuer` | `DANN-68002` | The issuer is under none of `DANN_RELAY_ADDRESSES` |
| `400` | `invalid_key` | `DANN-68003` | The signature does not verify against the issuer's keys |
| `415` | plain text | | Not sent as `application/secevent+jwt` |
| `422` | description | `DANN-68004` | A kind the relay writes no mail for |
| `422` | description | `DANN-68005` | The code has expired; the code is for a channel that is not e-mail; no e-mail address; a missing code, link or page; an address a mail cannot carry |
| `500` | description | `DANN-68006` | `DANN_RELAY_MAIL_SENDER` is not a plain address; every delivery fails until it is fixed |
| `500` | description | `DANN-68009` | The written mail cannot be sent; report it as a defect, with the event id |
| `503` | `invalid_key` | `DANN-68001` | The issuer's metadata or keys could not be read |
| `503` | description | `DANN-68015` | The message was not verified, or the realm's look not read, within `DANN_RELAY_RESPONSE_TIMEOUT` |
| `503` | description | `DANN-68016` | The relay holds `DANN_RELAY_MAX_WAITING_MAILS` mails, or is stopping; readiness is false while it is full |

## Error codes

Every `DANN-650xx` and `DANN-680xx` code, with its meaning and what to do:
<https://dann.se/docs/error-codes#dann-events> and <https://dann.se/docs/error-codes#dann-webhook-email-relay>; one code at
`https://dann.se/docs/error-codes#dann-<number>`. `DANN-68010` to `DANN-68012` are information lines.

Once the cause of a `DANN-680xx` is gone, redeliver from the console: the relay writes the mail again. A mail given up
after a `202` shows as `DELIVERED` in the delivery log; redeliver it the same way, or the person asks for a new code.

## Symptom → cause

### Events are not delivered

| Symptom | Likely cause | Fix |
| :--- | :--- | :--- |
| No row in the delivery log | Events are off | Run `dann-events`, then turn events on; what happened while they were off is never sent |
| Adding a subscription, a back-channel logout address, a code or link sign-in or a maximum password age answers `409` | Events are off | The same |
| The sign-in page offers no code, link or password reset | Events are off | The same |
| No row in the delivery log | `dann-events` is not running | Run it |
| No row in the delivery log | No subscription selects the kind | Add the kind to a subscription's `selection` |
| No row in the delivery log | The act was refused for want of its licence flag, so no event exists | Check `/actuator/license` on `dann-access`; see the flags in [reference.md](./reference.md#the-event-kinds) |
| No row, and `DANN-65001` in the log | `dann-events` cannot read its database | Fix the database settings or the network |
| No row, and `DANN-65002` | A subscription cannot be read | Correct or remove it in the console |
| Nothing sent, and `DANN-65004` | The address is one deliveries are not sent to | Correct the address or the DNS |
| `UNKNOWN`, detail names a TLS or certificate error | The receiver's certificate is not one `dann-events` trusts, or not for that host | Use a certificate the image trusts, or name its CA in `DANN_OUTBOUND_TLS_CA_CERTIFICATES` on `dann-events`, for the host the address names |
| `UNKNOWN` until the attempts run out | The receiver is down, slow, or unreachable from `dann-events` | Fix the receiver, then redeliver; raise `DANN_EVENTS_SEND_RESPONSE_TIMEOUT` only for a slow one |
| `NOT_DELIVERED` with a `3xx` | The receiver redirects; redirects are not followed | Point the subscription at the final address |
| `NOT_DELIVERED` with a `4xx` or `5xx` | The receiver refused; the detail holds its body | Fix the receiver, then redeliver |
| No back-channel logout | The system has no `backchannel_logout_uri`, or `openId` is off | Set the address; Basic for `openId` |
| No back-channel logout for one application | The application did not take part in that presence | Nothing to fix: only participants are told |
| A console admin's code is never written | The console has no `DANN_INSTANCE_ISSUER` | Set it on the console |
| `dann-events` sends nothing another service wrote | Its encryption settings differ | Give it the same `DANN_ENCRYPT_*` settings as every other service |
| Redeliver answers `409` | The event is purged, or `dann-events` is still trying that receiver | Wait for the attempts to finish; a purged event cannot be sent |
| A receiver acts twice on one event | It keys on something other than the event id | Recognise a repeat by `DANN-Event-Id` |

### No mail arrives

| Symptom | Likely cause | Fix |
| :--- | :--- | :--- |
| No delivery to the relay in the realm's log | No instance subscription names the relay, or it lacks the kind | Subscribe the relay's Instance Application to the seven kinds |
| `UNKNOWN`, TLS error in the detail | `dann-events` does not trust the relay's certificate | Use a certificate the `dann-events` image trusts, or name its CA in `DANN_OUTBOUND_TLS_CA_CERTIFICATES` on `dann-events`, for the host in the address |
| `UNKNOWN`, connection refused or timed out | The relay is down, or its port is not published to `dann-events` | Start it; publish its port to `dann-events` |
| `400 invalid_issuer` (`DANN-68002`) | `DANN_RELAY_ADDRESSES` lacks the address the issuer lies under | Add it; add `DANN_INSTANCE_ISSUER`'s value for a console admin's code |
| `503 invalid_key` (`DANN-68001`) | The relay cannot reach DANN's addresses | Fix the network or the addresses |
| `422` "the code has expired" (`DANN-68005`) | The delivery came late: the relay was down, or an old event was redelivered | The person asks for a new code |
| `422` naming no e-mail address (`DANN-68005`) | The person holds no e-mail address, or the code is for SMS | Give the person an e-mail address |
| `500` (`DANN-68006`) on every delivery | `DANN_RELAY_MAIL_SENDER` is not a plain address | Set a plain address, then redeliver |
| `503` (`DANN-68015`) | The relay could not verify the message or read the realm's look in time | Check that the relay reaches DANN's addresses, then redeliver |
| `503` (`DANN-68016`) | The relay is full: the mail server takes mails more slowly than they come, or not at all | Check the `DANN-68007` lines; add replicas or raise `DANN_RELAY_MAX_WAITING_MAILS`, then redeliver |
| `202`, and `DANN-68007` or `DANN-68017` in the relay's log | The mail server is unreachable, or its certificate is not for `DANN_RELAY_MAIL_HOST`; the mail was given up | Check the host, port, security mode and network; the person asks for a new code |
| `202`, and `DANN-68008` in the relay's log | The mail server refused the credential, the sender or a recipient, or offers no STARTTLS | Read the line before it; fix the credential, mode or sender domain |
| `202`, `DANN-68012` in the relay's log, and still no mail | The mail server accepted it: the mail is the server's | Check the server's queue and bounces; SPF, DKIM and DMARC for the sender's domain |
| The relay does not start | `DANN_RELAY_ADDRESSES`, `DANN_RELAY_MAIL_HOST` or `DANN_RELAY_MAIL_SENDER` is missing; an unknown `DANN_RELAY_*` name; `none` to a host not allowed in clear | Set what the start names |
| An invitation answers `409` | Events are off | Run `dann-events`, then turn events on |
| No invitation or reset mail at all | `selfService` or `passwordReset` is off, so the act is refused | Business |
