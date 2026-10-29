---
name: dann-external-identity
description: 'Connect an outside identity source to a DANN realm as a connector door: implement the Identity Connector REST contract (POST /v1/declaration, /v1/authenticate, /v1/userinfo, and the /v1/ceremony/* calls for an eID), or deploy the packaged LDAP/Active Directory or BankID connector. Use when connecting DANN to a directory, HR system or eID, implementing or debugging the connector endpoints, verifying DANN''s caller JWT, or diagnosing a connector door that is unavailable, refuses good passwords, or makes UserInfo answer 401. Triggers on: "identity connector", "connector door", "/v1/authenticate", "/v1/userinfo", "/v1/declaration", "connect LDAP to DANN", "Active Directory", "dann-ldap-authentication", "BankID", "dann-bankid-authentication", "eID ceremony", "caller JWT", "401 invalid_token userinfo".'
---

# DANN external identity: connector doors

Applies to DANN `2026.0.x`. A realm signs people in only through its **doors**. A **connector door** is a base URL
DANN calls over a small REST contract, the Identity Connector contract, in front of a source you own: a directory, an
HR system, a custom user store, or an eID that does not speak OpenID Connect. You either implement the contract or
deploy a connector DANN ships (`dann-ldap-authentication` for LDAP and Active Directory, `dann-bankid-authentication`
for Swedish BankID). An eID or identity provider that **does** speak OpenID Connect (Entra ID, Google, Freja, BankID
Norge, MitID) is an upstream OpenID Provider door instead, configured in the console with no connector (the
`dann-realm-provisioning` skill). Confirm the access service's version first, and stop if it is outside `2026.0.x`:

```bash
curl -H "Authorization: Bearer $DANN_SECURITY_MONITORING_TOKEN" http://access:8080/actuator/info   # build.version
```

## Licence

| What | Needs |
| :--- | :--- |
| A connector checking a username and password (`/v1/authenticate`), and answering claims (`/v1/userinfo`) | Basic (the Identity Connector). `dann-ldap-authentication` refuses to start without it |
| A connector running a ceremony (`/v1/ceremony/*`, e.g. BankID) | The eID add-on (on Basic or Business), or Business Advanced. `dann-bankid-authentication` refuses to start without it |
| UserInfo and id_tokens for the people who sign in | Basic (OpenID) |
| An eID that speaks OpenID Connect | Basic, as an upstream door: not the eID add-on |

Check with `GET /actuator/license` (the `dann-licensing` skill): `basicAuthIdP` is the Identity Connector, `eidProvider`
the eID add-on. The console saves a connector door under any licence; `dann-access` refuses to use it without the
licence, so an unlicensed door looks like a sign-in that never works. If the licence lacks it, say so first and name
the smallest tier or add-on; prices are at <https://www.dann.se/pricing>.

## Read this first: the traps

1. **Register the base URL only; DANN appends `/v1/…`.** The door's `base_url` is also the `aud` of every caller JWT
   DANN sends, so the connector must expect exactly that string.
2. **`/v1/declaration` is required.** DANN asks it once per sign-in attempt, caches nothing, and shows the door as
   unavailable when it fails. A connector that implements only `/v1/authenticate` never works.
3. **A wrong password is `400`, never `401`.** On `/v1/authenticate`, `400` is "credentials refused" (answer unknown
   user and wrong password alike). `401` means *you* refused *DANN's caller JWT*, and DANN treats it, like `503`, a
   timeout or any other status, as **connector unavailable**: the person sees an outage, not "wrong password".
4. **There is no shared secret: trust is the realm's signing key.** Each call carries a five-minute
   `Authorization: Bearer` JWT signed with the realm's current key (`kid` in the header), `iss` and `sub` the realm's
   issuer, `aud` the registered base URL. Verify it against the realm's JWKS
   (`https://<access>/realms/<realm>/.well-known/jwks.json`). DANN's own connectors do not support EdDSA:
   a realm signing with EdDSA cannot call them.
5. **Your `subject` is the person's anchor, not their token `sub`.** DANN anchors the person to the door plus the
   `subject` you return, generates its own subject for tokens, and never shows yours. Return something the source
   never changes for that account (an `entryUUID`, `objectGUID`, a database key); a different value is a **new
   person**. Never a login name, an e-mail address or a national identity number.
6. **A `404` from `/v1/userinfo` means "this person is gone".** DANN answers the relying party `401 invalid_token`,
   with no fallback. Return `404` only when the subject truly no longer exists; a lookup glitch must be `503`.

## The contract in short

Full JSON and statuses are in [reference.md](./reference.md).

- `POST /v1/declaration` `{ realm_id }` → `{ capabilities: ["SYNCHRONOUS_CHECK"|"CEREMONY"], launch_schemes, lapses_ms? }`.
- `POST /v1/authenticate` `{ realm_id, username, password }` → `{ subject, username?, domain?, roles?, amr?,
  national_identity_number? }`; `400` refused; `503` unavailable.
- `POST /v1/userinfo` `{ realm_id, subject }` → OIDC claims, only `sub` required; `404` gone.
- `POST /v1/ceremony/start` · `/poll` · `/cancel`: the start-and-poll ceremony for an eID, the person's browser staying
  on DANN's page throughout.

## Default action

For "the door shows unavailable": check the licence, then that `dann-access` reaches the base URL, that
`/v1/declaration` answers `200`, and that the connector accepts DANN's caller JWT (its `aud`, the realm's issuer and
JWKS URL). For "good passwords are refused" or "bad passwords look like outages": check `/v1/authenticate` answers
`400` for a refused credential and `503` only for a real failure, and that `401` never means a wrong password. For
"UserInfo answers `401 invalid_token`": check whether `/v1/userinfo` answered `404` for a person who exists. For
"everyone became a new person": the `subject` changed (trap 5). These are diagnostics; changing the connector or the
door is the operator's change, so confirm first.

## Invariants (these survive releases)

- A connector door is a base URL; DANN appends `/v1/declaration`, `/v1/authenticate`, `/v1/userinfo` and
  `/v1/ceremony/*`.
- Trust is the realm's signing key, verified through its JWKS; never a shared secret.
- `/v1/authenticate`: `400` is a refused credential; anything else that is not `200` is the connector unavailable.
- `/v1/userinfo` `404` means the person is gone and the relying party gets `401 invalid_token`.
- The returned `subject` is the person's permanent anchor at that door; changing it makes a new person.
- The synchronous check needs Basic; a ceremony needs the eID add-on or Business Advanced.
