---
name: dann-field-encryption
description: 'Run DANN at-rest encryption in production: the free core tier (realm private signing keys, client secrets, door secrets) and licensed field-level encryption of personal data, plus activation modes, the mounted key registry, zero-restart key rotation, and the breach path for a compromised key. Use when configuring dann.encrypt.key, turning encryption on or off, rotating an encryption key, planning a re-encryption of existing data, responding to a leaked/compromised encryption key, recovering a deployment that ran without a key, or diagnosing DANN-90001/90002/90003. The highest-trap-density operator surface — read before touching any encryption key. Triggers on: "rotate encryption key", "turn on field encryption", "DANN_ENCRYPT_KEY", "DANN_ENCRYPT_MODE", "encryption key file", "migrate-field-encryption", "--urgent", "encryption key compromised", "encryption key leaked", "DANN-90003", "unknown encryption key", "encrypt existing data", "STRICT mode won''t start", "key rotation", "client secrets encrypted", "realm keys plain text", "no encryption key configured".'
---

# DANN field-level encryption (FLE)

Applies to DANN `2026.0.x`. This is the highest-trap surface in DANN operations: a mishandled key rotation can lock a
service out of its own ciphertext, and a migration rewrites production data. Read the traps before doing anything, and
treat every key change as reversible only while the old key is still configured.

Confirm the version of the service you are about to touch first (mid-upgrade the stack is version-skewed):

```bash
curl -H "Authorization: Bearer $DANN_SECURITY_MONITORING_TOKEN" http://<service>:8080/actuator/info   # build.version
```

## Licence

- **Encrypting realm signing keys, client secrets and door secrets (the core tier) needs no licence.** It works on
  every tier, Free included. Every deployment should do it.
- **Field-level encryption of personal data is part of Business Advanced.** No add-on sells it on its own.

Check before configuring anything (dann-access, dann-console and dann-gateway answer it):

```bash
curl -H "Authorization: Bearer $DANN_SECURITY_MONITORING_TOKEN" http://access:8080/actuator/license
# "effective": true and "fieldLevelEncryption": true → licensed
```

If `fieldLevelEncryption` is `false`, **say so first**: "your licence does not include field-level encryption of
personal data; that is part of Business Advanced" (prices: <https://www.dann.se/pricing>; never quote one). Then help
with what works without it: set a key (the core tier), and leave `DANN_ENCRYPT_MODE` at `DISABLED`. Without the
licence, `LENIENT` starts and writes personal data in plain text with a `DANN-90002` warning, and `STRICT` **refuses
to start**. Reading values already encrypted, and migrating them back to plain text, never needs the licence. The
`dann-licensing` skill covers installing a new licence.

## One key, two tiers: know which one you are talking about

`dann.encrypt.key` (or the key file) feeds **one** key registry that protects **two** things. The only difference
between them is the licence:

| Tier | Protects | Licence | `DANN_ENCRYPT_MODE` |
| :--- | :--- | :--- | :--- |
| **Core** | realm private signing keys, client secrets, the secrets a door holds | **none, any tier** | **not consulted** |
| **Field-level encryption** | personal data: people's stored profiles, and their handles (usernames, e-mail addresses, phone numbers) | Business Advanced | `DISABLED` / `LENIENT` / `STRICT` |

Both need a key. `DANN_ENCRYPT_MODE=DISABLED` (the
default) does **not** mean "nothing is encrypted": with a key set, the core tier is encrypted regardless of the mode
and the licence. The mode governs personal data only.

**Every deployment should set a key**, licensed or not. Each service warns at startup when none is configured.
It is one setting, given to **every** service
(dann-access, dann-console, dann-gateway, dann-events, dann-worker):

```bash
DANN_ENCRYPT_KEY=$(openssl rand -base64 32)     # no licence needed
```

Turning it on later needs no migration: existing values stay readable, and new
writes are encrypted (trap 2). Verify with `GET /actuator/encryptionkeys`.

### An installation that ran 2026.0.3 or earlier without a key

Releases up to and including `2026.0.3` did not protect `realm_key` rows when no key was configured. Treat those keys
as **disclosed**:

1. Set a real key (above), on every service.
2. **Delete the `realm_key` rows.** DANN creates new ones.
3. Expect previously issued tokens to stop verifying: their `kid` leaves JWKS and clients authenticate again. That is
   the intended outcome.
4. If the database was ever exposed, treat the old keys as **known compromised** and look in the audit trail for
   tokens DANN did not issue.

Do **not** try to re-encrypt the old rows: re-wrapping a compromised key does not
uncompromise it.

## Read this first: the traps

1. **Entitlement and activation are separate: installing a licence never turns encryption on and never crashes a
   running service.** The licence grants the *right* to encrypt; `DANN_ENCRYPT_MODE` (default **`DISABLED`**) is the
   *activation*. Only an operator choosing `STRICT` without a key or the licence makes a service refuse to start, by
   design.
2. **Reads are decided per value, not by a global flag.** Turning the
   mode off, or losing the licence, **never breaks existing reads**: encrypted values keep decrypting in every mode.
3. **A key removed too early is data you can no longer read.** Remove a key while values written under it still exist and every read of them is **refused**.
   **Never remove a key until everything written under it has been rewritten** (see trap 6).
4. **`DANN-90003` during a promotion is benign; otherwise it is a security alert.** A personal-data value whose
   key is not configured is **refused, never returned as clear text**. If a rotation is in progress it
   is a lagging instance that has not reloaded the key file yet (it clears by itself). If not, a key was removed too
   early or a value was tampered with. See the `dann-troubleshooting` skill.
5. **A change to the mounted key file is picked up without a restart; a bad file is ignored.** An absent, unreadable
   or invalid file, or a file with **any** bad entry (no `secret`, bad Base64, an algorithm other than `AES-256-GCM`),
   keeps the last good key set and logs a warning. A botched edit degrades to "no change", never to an outage, but it
   also means your edit **silently did nothing**. Confirm every change with `GET /actuator/encryptionkeys`.
6. **What `migrate-field-encryption` rewrites depends on the worker's build** (check its image tag).
   - **`2026.0.4` and earlier rewrite the stored user profile and credential handles only.** Core secrets (realm and
     instance signing keys, door keys, client secrets, an upstream door's secret), event bodies and erasure requests
     written under a key stay under it until they are replaced or expire: realm keys by `refresh-keys` once the old
     ones have expired, client secrets by issuing a new secret, a door's secret by saving it again. Remove a key while
     any of them still depends on it and that realm cannot sign, that client cannot authenticate
     (`401 invalid_client`), that door cannot sign anyone in, and those events and requests cannot be read.
   - **A later build rewrites every value under the shared key**: both tiers, event bodies and erasure requests. Core
     secrets are only ever re-keyed, never decrypted to plain, whatever `DANN_ENCRYPT_MODE` or the licence says. A
     clean `--reset` re-scan then proves nothing depends on the old key.
7. **A passed `activate_at` beats `primary: true`.** The write key is the key whose `activate_at` is the latest one
   already passed; `primary: true` counts only when no key has a passed `activate_at`. A file whose old key carries a
   passed `activate_at` cannot be promoted by setting `primary: true` on the new one.

## Turning encryption on

1. Generate a 32-byte AES-256 key, Base64-encode it, and put it in a mounted key file as `primary: true` (schema in
   [reference.md](./reference.md)). Prefer the file over the inline `DANN_ENCRYPT_KEY`: only the file rotates without
   a restart. Mount the **same** file on every service and on the worker.
2. Confirm the licence (above): `fieldLevelEncryption` must be `true` with `effective: true`.
3. Choose the mode deliberately: `LENIENT` first (encrypts when it can, otherwise writes plain text with a
   `DANN-90001`/`90002` warning and never fails to start), or `STRICT` once you require it (refuses to start without
   key and licence).
4. New writes are now encrypted. **Existing rows are still plain text** until you run the migration (below).

## Rotating a key (zero restart)

Two supported shapes, both in [reference.md](./reference.md):

- **Scheduled**: add the new key with a future `activate_at`; the whole fleet promotes at that instant.
- **Observed two-stage**: add the new key as decrypt-only, **confirm its fingerprint on every instance via `GET
  /actuator/encryptionkeys`**, then set `primary: true`.

The confirmation step is the entire safety of a rotation: a key must be able to **decrypt** on every instance before any
instance **writes** with it, or the lagging instances emit `DANN-90003`. Skipping it is the mistake to guard against.
dann-worker run one-shot opens no port, so its key set cannot be confirmed this way: give it the same file and run it
only after the services confirm.

## Hygiene rotation vs. breach response: decide which one you are in

Rotation and re-encryption serve **two purposes with opposite urgency**, and conflating them is how an incident goes
wrong. Establish which column you are in *before* choosing a procedure.

|  | **Hygiene rotation** (the normal case) | **Breach response** (the exception) |
| :--- | :--- | :--- |
| Why | Bound the damage of a key that *might* one day leak. **Nothing is known to be wrong.** | A key **is** compromised. Every row still encrypted under it is exposed **right now**. |
| Urgency of re-encryption | **None.** The rotated-out key stays configured as decrypt-only, so every row is still readable and nobody is waiting. | **Maximal.** Re-encryption is the prerequisite for the only thing that ends the exposure: **removing the compromised key.** |
| Load | A throttled background trickle live traffic never feels. | Full speed. A slow database beats a leaked one. |
| Run it with | The worker's `schedule` daemon (soak, throttle, checkpoints) or a bounded scheduled job. | The CLI: `migrate-field-encryption --urgent`. |

If nothing is known to be wrong, **do not** reach for the breach tooling: the caution of the hygiene path is free
precisely because nobody is waiting.

## Migrating existing data: a separate pass that rewrites production data

Adding or rotating a key changes only *new* writes. Rewriting existing personal data is a separate `dann-worker
migrate-field-encryption` pass whose **direction (enable / disable / rotate) is chosen by how you configure the
worker**: it rewrites every value to the shape a fresh write would have under that configuration. It is idempotent and
resumable. Full invocation in [reference.md](./reference.md).

**This rewrites production data. Before running it:**

- **Back up the database** (at least `realm_user` and `credential`), or confirm a recent backup exists. A migration
  with the wrong key configuration rewrites values you may not be able to read back.
- **Keep every old key present** in the worker's key set for the whole pass, so any value can be decrypted before
  being re-encrypted.
- **Verify before removing anything**: re-run with `--reset` (re-scans from the start) and read the result line
  ("Completed field-encryption migration", fields `dann.migration.migrated` / `dann.migration.failed`); a clean
  re-scan migrates 0 and fails 0. `/actuator/encryptionkeys` lists keys, not what is stored under them. On
  `2026.0.4` or earlier, then check trap 6 for what the pass does not cover.
- **Confirm with the operator before executing**: state the direction (enable/disable/rotate), what it rewrites, and
  the backup precondition, and get an explicit go-ahead. Do not run it and report afterwards.

### The key soak: why the daemon appears to do nothing for 24 h

When the migration runs under the worker's `schedule` daemon it **re-encrypts no row onto a write key that has been
active for less than `key-min-age` (default `PT24H`)**. The pass is held, not throttled, and the log says so ("Holding
the field-encryption migration: the write-key has not soaked long enough yet…").

Rewriting a row onto a new key makes it unreadable to anyone who does not hold that key. So **a rotation can be rolled
back, but only until the first row has been rewritten onto the new key**; after that, pulling the key back out of the
file destroys data. The soak keeps that door open for a day at no cost, because in the hygiene posture the old key
still decrypts everything.

The soak only applies to a key that became the write key **through `activate_at`**. A key promoted with `primary: true`
(the observed two-stage rotation) or set inline has no activation instant, so the daemon starts re-encrypting onto it
at once. Lower the soak (`DANN_SCHEDULER_MIGRATEFIELDENCRYPTION_KEYMINAGE=PT0S`) only deliberately. **A breach is not a
reason to lower it**: the daemon is the wrong tool for a breach; use `--urgent` below.

## Breach response: a compromised key

Only when a key is **known** to be compromised. The goal is not "re-encrypt quickly" but **"reach the point where the
compromised key can be removed"**: until it is out of the key set, the exposure continues.

`migrate-field-encryption --urgent` runs unthrottled and unbounded, so **one invocation drains every table**. It
**exits non-zero if any value could not be migrated**. That exit code is the gate: a failure means the value was
skipped (its key is not configured), so rows may still depend on the old key.

1. Add the new key to the key file with an `activate_at` **in the past, and later than any `activate_at` the
   compromised key carries** (trap 7). Every service picks it up without a restart and new writes use it immediately.
   **Leave the compromised key in the file**: existing rows still need it to be read.
2. `dann-worker migrate-field-encryption --urgent` drains at full speed. **Exit 0 = no failures.**
3. `dann-worker migrate-field-encryption --urgent --reset` is the **verification re-scan** (`--reset` is what makes
   it a real scan rather than a checkpoint read). It must report `migrated: 0, failed: 0`.
4. Replace the core secrets: rotate every realm's signing keys, issue new client secrets, save every door's secret
   again. A leaked encryption key puts those secrets at risk, so they need replacing
   whatever the worker's build. On `2026.0.4` or earlier this is also what moves them off the old key (trap 6).
5. **Only now** remove the compromised key from the file. Steps 3 and 4 are what prove nothing still depends on it.

Disable the daemon's migration task for the duration (`DANN_SCHEDULER_MIGRATEFIELDENCRYPTION_ENABLED=false`) and let
the CLI own the pass.

## Default action

For a read failure, hand the code to the `dann-troubleshooting` skill (`DANN-90003` ⇒ a value's key is not loaded).
For a rotation or migration, first establish **hygiene or breach** (table above), then walk the matching runbook and
**stop at the confirmation step** until `/actuator/encryptionkeys` proves the new key reached every instance. Never
remove a key in the same change that introduces its replacement.

## Invariants (these survive releases)

- **Entitlement (licence) ≠ activation (`DANN_ENCRYPT_MODE`).** A licence alone never encrypts or crashes anything.
- The core tier never consults the licence or the mode: key configured ⇒ encrypted.
- Encrypted values **always** decrypt if their key is present.
- A `PENDING` key (future `activate_at`) is **decrypt-only** until it activates.
- A value whose key is not loaded is **never** returned as clear text.
- Removing a key is safe **only** after nothing, personal data or core secret, is still stored under it.
- A rotation is **reversible until the first row is re-encrypted onto the new key**, and irreversible after: what the
  daemon's key soak defers, and what an `--urgent` run deliberately spends.
