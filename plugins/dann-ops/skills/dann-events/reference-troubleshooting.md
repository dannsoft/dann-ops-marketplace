# DANN Events and the webhook e-mail relay: troubleshooting (`2027.0.x`)

## What the relay answers

`dann-events` records the status and keeps the body as the attempt's detail. The relay's log line
`A delivery was answered` carries the event id and sequence, the status, the reason and, where there is something to
do, the error code. No log line carries the message, an address, a code or a link.

| Status | Body | Code | When |
| :--- | :--- | :--- | :--- |
| `202` | empty | | The mail was written and the mail server accepted it |
| `400` | `invalid_request` | | Not a signed security event token |
| `400` | `invalid_issuer` | `DANN-68002` | The issuer is under none of `DANN_RELAY_ADDRESSES` |
| `400` | `invalid_key` | `DANN-68003` | The signature does not verify against the issuer's keys |
| `415` | plain text | | Not sent as `application/secevent+jwt` |
| `422` | description | `DANN-68004` | A kind the relay writes no mail for |
| `422` | description | `DANN-68005` | The code has expired; the code is for a channel that is not e-mail; no e-mail address; a missing code, link or page; an address a mail cannot carry |
| `500` | description | `DANN-68006` | `DANN_RELAY_MAIL_SENDER` is not a plain address; every delivery fails until it is fixed |
| `500` | description | `DANN-68009` | The written mail cannot be sent; report it as a defect, with the event id |
| `502` | description | `DANN-68008` | The mail server refused the greeting, the sender, a recipient or the mail; no STARTTLS; no authentication the relay speaks; a wrong credential; an address outside ASCII without SMTPUTF8 |
| `503` | `invalid_key` | `DANN-68001` | The issuer's metadata or keys could not be read |
| `503` | description | `DANN-68007` | The mail server could not be reached, its TLS could not be verified, or a reply did not come in time |

## Error codes

| Code | Service | Means | Do |
| :--- | :--- | :--- | :--- |
| `DANN-65001` | events | A whole pass failed, usually its database read; the next pass starts again | Check that `dann-events` reaches its database |
| `DANN-65002` | events | One event could not be turned into deliveries; it waits and is tried every pass | Correct or remove the subscription the cause names |
| `DANN-65003` | events | One delivery could not be attempted or recorded; it waits and is tried every pass | A database fault clears with the database; a missing message is a defect to report |
| `DANN-65004` | events | The address is one DANN never sends to; settled unsent | Correct the subscription's or system's address, or the deployment's DNS |
| `DANN-65005` | events | A subscriber's address is `http`; settled unsent | Serve the receiver over TLS, change the address to `https`, redeliver what was missed |
| `DANN-68001` | relay | An issuer's keys could not be read | Check that the relay reaches the addresses it is configured with |
| `DANN-68002` | relay | The issuer is not trusted | Add the address the realm's issuer lies under, or `DANN_INSTANCE_ISSUER`; otherwise something else posts to the relay |
| `DANN-68003` | relay | The signature does not verify | Treat it as a forgery; find what can reach the relay's port |
| `DANN-68004` | relay | A kind with no mail | Select only the seven kinds |
| `DANN-68005` | relay | No mail can be written from the message | An expired code: the person asks for a new one. No e-mail address: give the person one |
| `DANN-68006` | relay | The sender is not a plain address | Fix `DANN_RELAY_MAIL_SENDER`, then redeliver |
| `DANN-68007` | relay | The mail server is unreachable | Check `DANN_RELAY_MAIL_HOST`, the port, the network and the server's certificate |
| `DANN-68008` | relay | The mail server refused | Read the line before it (command, reply code, text); fix the credential, the security mode, or the sender's domain at the server |
| `DANN-68009` | relay | The written mail cannot be sent | Report it as a defect, with the event id |

Once the cause of a `DANN-680xx` is gone, redeliver from the console: the relay writes the mail again.

## Symptom → cause

### Events are not delivered

| Symptom | Likely cause | Fix |
| :--- | :--- | :--- |
| No row in the delivery log | `dann-events` is not running | Run it |
| No row in the delivery log | No subscription selects the kind | Add the kind to a subscription's `selection` |
| No row in the delivery log | The act was refused for want of its licence flag, so no event exists | Check `/actuator/license` on `dann-access`; see the flags in [reference.md](./reference.md#the-event-kinds) |
| No row, and `DANN-65001` in the log | `dann-events` cannot read its database | Fix the database settings or the network |
| No row, and `DANN-65002` | A subscription cannot be read | Correct or remove it in the console |
| Nothing sent, and `DANN-65004` | The address is one DANN never sends to | Correct the address or the DNS |
| `UNKNOWN`, detail names a TLS or certificate error | The receiver's certificate is not one `dann-events` trusts, or not for that host | Use a certificate the image trusts, for the host the address names |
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
| `UNKNOWN`, TLS error in the detail | `dann-events` does not trust the relay's certificate | Use a certificate the `dann-events` image trusts, for the host in the address |
| `UNKNOWN`, connection refused or timed out | The relay is down, or its port is not published to `dann-events` | Start it; publish its port to `dann-events` |
| `400 invalid_issuer` (`DANN-68002`) | `DANN_RELAY_ADDRESSES` lacks the address the issuer lies under | Add it; add `DANN_INSTANCE_ISSUER`'s value for a console admin's code |
| `503 invalid_key` (`DANN-68001`) | The relay cannot reach DANN's addresses | Fix the network or the addresses |
| `422` "the code has expired" (`DANN-68005`) | The delivery came late: the relay was down, or an old event was redelivered | The person asks for a new code |
| `422` naming no e-mail address (`DANN-68005`) | The person holds no e-mail address, or the code is for SMS | Give the person an e-mail address |
| `500` (`DANN-68006`) on every delivery | `DANN_RELAY_MAIL_SENDER` is not a plain address | Set a plain address, then redeliver |
| `503` (`DANN-68007`) | The mail server is unreachable, or its certificate is not for `DANN_RELAY_MAIL_HOST` | Check the host, port, security mode and network |
| `502` (`DANN-68008`) | The mail server refused the credential, the sender or a recipient, or offers no STARTTLS | Read the line before it; fix the credential, mode or sender domain |
| `202`, and still no mail | The mail server accepted it: the mail is the server's | Check the server's queue and bounces; SPF, DKIM and DMARC for the sender's domain |
| The relay does not start | `DANN_RELAY_ADDRESSES`, `DANN_RELAY_MAIL_HOST` or `DANN_RELAY_MAIL_SENDER` is missing; an unknown `DANN_RELAY_*` name; `none` to a host not allowed in clear | Set what the start names |
| No invitation or reset mail at all | `selfService` or `passwordReset` is off, so the act is refused | Business |
