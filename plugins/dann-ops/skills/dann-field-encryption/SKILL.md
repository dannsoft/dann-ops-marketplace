---
name: dann-field-encryption
description: 'Run DANN at-rest encryption: the free core tier (signing keys, client and identity source secrets) and licensed field-level encryption of personal data, key files, zero-restart rotation, re-encryption and a compromised key. Use for "DANN_ENCRYPT_KEY", "rotate encryption key", "migrate-field-encryption", "encryption key compromised", "DANN-90003".'
---

# DANN field-level encryption (FLE)

Applies to DANN `2027.1.x`. Covers the encryption key, encrypting personal data, zero-restart rotation, re-encryption
with dann-worker, and a compromised key. Follow the runbook for every rotation: a key removed too early leaves its
values unreadable, and a migration rewrites production data.

Confirm the version of the service you are about to touch; stop if it is outside `2027.1.x`; for a `2027.0.x` service
use this plugin's release `2027.0.0`:

```bash
curl -H "Authorization: Bearer $DANN_SECURITY_MONITORING_TOKEN" http://<service>:8080/actuator/info   # build.version
```

**reference.md**: `DANN_ENCRYPT_MODE` table and start-up messages, the full settings table (inline keys, migration
batch/throttle), the key-file schema and write-key rule, `GET /actuator/encryptionkeys` output and states, rotation
runbooks A (scheduled) and B (observed two-stage), runbook C (the worker invocation, result line, `schedule` daemon
settings) and runbook D (breach, as commands).

## One key, two tiers

`DANN_ENCRYPT_KEY` (or the key file) feeds one key registry protecting two tiers:

| Tier | Protects | Licence | `DANN_ENCRYPT_MODE` |
| :--- | :--- | :--- | :--- |
| Core | realm and installation private signing keys, client secrets, identity source secrets | none | not consulted |
| Field-level encryption | profiles and custom attributes, a realm's default attributes, handles (usernames, e-mail addresses, phone numbers), events, erasure-request identifiers | Business Advanced | `DISABLED` / `LENIENT` / `STRICT` |

Key configured ⇒ encrypted; no key ⇒ plain text. `DISABLED` (the default) still encrypts the core tier.

```bash
curl -H "Authorization: Bearer $DANN_SECURITY_MONITORING_TOKEN" http://access:8080/actuator/license
# "effective": true and "fieldLevelEncryption": true → licensed
```

If `fieldLevelEncryption` is `false`, say so first and name Business Advanced (never quote a price;
<https://www.dann.se/pricing>); then set a key (core tier) and leave `DANN_ENCRYPT_MODE=DISABLED`. Unlicensed, `STRICT`
refuses to start. Reading encrypted values, and migrating them back to plain text, never needs the licence.

**Every deployment sets a key.** Without one, signing keys and secrets are stored unencrypted ("No encryption key is
configured…" at start-up). Give the same
key to every service (dann-access, dann-console, dann-gateway, dann-rules, dann-events, dann-worker):

```bash
DANN_ENCRYPT_KEY=$(openssl rand -base64 32)
```

Verify with `GET /actuator/encryptionkeys`. Existing plain values stay readable (trap 2); the migration encrypts them.

## Traps

1. **Licence ≠ activation.** A licence never turns encryption on; `DANN_ENCRYPT_MODE` does.
2. **Encrypted and plain values sit side by side.** Each value stays readable while its key is configured. Turning
   the mode off or losing the licence never breaks reads.
3. **A key removed too early is data you cannot read.** Never remove a key until everything written under it has been
   rewritten and a `--reset` re-scan is clean.
4. **`DANN-90003`** (a stored value cannot be read with any configured key; it is refused): during a promotion, a
   lagging instance (clears within ~30 s); otherwise a key removed too early or tampering, a security alert. See
   `dann-troubleshooting`.
5. **A bad key file silently does nothing.** A file that cannot be used changes nothing and logs a warning. Confirm every change with `GET /actuator/encryptionkeys`.
6. **`migrate-field-encryption` rewrites every value under the shared key**: both tiers, event bodies and erasure
   requests. Core secrets are only re-keyed, never decrypted to plain, whatever the mode or licence.
7. **A passed `activate_at` beats `primary: true`.** A file whose old key has a passed `activate_at` cannot be
   promoted by setting `primary: true` on the new key.

## Turning encryption on

1. Put a key (`openssl rand -base64 32`) in a mounted key file as `primary: true`; only the file rotates without a
   restart. Mount the same file on every service and the worker, readable by uid `65532`, which the images run as.
2. Confirm the licence: `fieldLevelEncryption: true`, `effective: true`.
3. Choose the mode: `LENIENT` first (never fails to start, warns `DANN-90001`/`90002`), `STRICT` once required.
4. New writes are encrypted; existing rows stay plain text until the migration runs.

## Rotating a key (zero restart)

- **Scheduled**: add the new key with a future `activate_at`; the fleet promotes at that instant.
- **Observed two-stage**: add the new key decrypt-only, confirm its fingerprint on **every** instance with
  `GET /actuator/encryptionkeys`, then set `primary: true`.

Every instance must decrypt with a key before any writes with it. A one-shot dann-worker opens no port: give it the same file and run it only after the services confirm. Never remove a
key in the same change that introduces its replacement.

## Hygiene or breach: decide first

- **Hygiene** (nothing known wrong): no urgency, the old key stays decrypt-only. Re-encrypt with the worker's
  `schedule` daemon or a bounded job.
- **Breach** (a key **is** compromised): removing the key ends the exposure and needs re-encryption first. Use
  `--urgent` (below). Never use the breach path when nothing is known to be wrong.

## Migrating existing data

`dann-worker migrate-field-encryption` rewrites every value to what a fresh write would be under the **worker's own**
key settings and licence: that is how direction (enable / disable / rotate) is chosen. Idempotent and resumable.

Before running it:

- Back up the database, or confirm a recent backup.
- Keep every old key in the worker's key set for the whole pass.
- Confirm with the operator first: state the direction, what it rewrites and the backup precondition; get an explicit
  go-ahead.
- Verify afterwards with `--reset` (a full re-scan): the line `DANN-60005` "Field-encryption migration finished" must
  show `migrated: 0, failed: 0`. A plain run exits 0 even with failures; read the line.

**Key soak.** The daemon re-encrypts nothing for `PT24H` after a key activates through `activate_at`. A rotation
can be rolled back only until the first row is rewritten onto the new key; after that, removing the new key destroys
data. Do not lower the soak for a breach; use `--urgent`.

## Breach response

The goal is to reach the point where the compromised key can be removed.

1. Add the new key with an `activate_at` **in the past** and later than any `activate_at` on the compromised key.
   **Leave the compromised key in the file.** Confirm `ACTIVE` everywhere.
2. Set `DANN_SCHEDULER_MIGRATE_FIELD_ENCRYPTION_ENABLED=false` on the daemon; the CLI owns the pass.
3. `dann-worker migrate-field-encryption --urgent`: drains every table; exits non-zero if any value failed.
4. `dann-worker migrate-field-encryption --urgent --reset`: must report `migrated: 0, failed: 0`. A non-zero exit:
   stop, do not remove the key.
5. Replace the core secrets: rotate every realm's signing keys, issue new client secrets, save every identity source's
   secret again.
6. Only now remove the compromised key.

## Default action

A read failure: hand the code to `dann-troubleshooting`. A rotation or migration: establish hygiene or breach, walk the
runbook, and stop at the confirmation step until `/actuator/encryptionkeys` shows the new key on every instance.
