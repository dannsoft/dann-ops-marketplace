# Field-level encryption: reference (`2026.0.x`)

Settings, the key-file schema, and the rotation runbooks. See `SKILL.md` for the licence, the traps and the procedure.

## Activation modes: `DANN_ENCRYPT_MODE`

The mode governs personal data only; the core tier (realm signing keys, client secrets, door secrets) is encrypted
whenever a key is configured, whatever the mode and the licence. Activation is **separate from the licence**: the
licence (Business Advanced) grants the *entitlement*, the mode is the *activation*. In **every** mode, values already
encrypted still decrypt on read.

| Mode | New writes of personal data | Key missing, or the licence lacks field-level encryption | Use |
| :--- | :--- | :--- | :--- |
| `DISABLED` (default) | Plain text | Nothing is required; never fails | The safe default |
| `LENIENT` | Encrypted when licensed **and** a write key exists | **Starts**, logs a warning (`DANN-90001`/`90002`), writes plain text | Roll-out and roll-back windows; never risks an outage |
| `STRICT` | Encrypted | **Refuses to start** (`DANN-90001`/`90002` at ERROR) | Guarantees no silent plain text once encryption is required |

The start-up line names the missing prerequisite in words: "Encryption mode is STRICT but field-level encryption is
not licensed; refusing to start." or "… but no encryption key is configured …". When both are missing the code is
`DANN-90001` while the words say "not licensed": read the words.

## Settings

Give **every** service that reads the database (dann-access, dann-console, dann-gateway, dann-events, dann-worker)
the same key settings.

| Env var | Property | Meaning |
| :--- | :--- | :--- |
| `DANN_ENCRYPT_MODE` | `dann.encrypt.mode` | `DISABLED` / `LENIENT` / `STRICT`. Default `DISABLED` |
| `DANN_ENCRYPT_KEY_FILE` | `dann.encrypt.key-file` | Path to the mounted JSON key file **(recommended)**. Rotates without a restart |
| `DANN_ENCRYPT_KEY` | `dann.encrypt.key` | A single Base64 key, treated as the write key. A change needs a **restart** |
| `DANN_ENCRYPT_PRIMARY_KEY_SECRET` | `dann.encrypt.primary-key.secret` | Structured write key; wins over `DANN_ENCRYPT_KEY`. Restart to change |
| `DANN_ENCRYPT_SECONDARYKEYS_0_SECRET` (`_1_`, …) | `dann.encrypt.secondary-keys[0].secret` | Decrypt-only keys for the inline form. Restart to change |
| `DANN_ENCRYPT_MIGRATION_BATCHSIZE` | `dann.encrypt.migration.batch-size` | Rows re-encrypted per commit (worker). Default `200` |
| `DANN_ENCRYPT_MIGRATION_THROTTLEMS` | `dann.encrypt.migration.throttle-ms` | Pause between batches, ms (worker). Default `100` |
| `DANN_ENCRYPT_MIGRATION_ADAPTIVE` | `dann.encrypt.migration.adaptive` | Widen the pause when a batch runs slow. Default `true` |
| `DANN_ENCRYPT_MIGRATION_MAXBATCHES` | `dann.encrypt.migration.max-batches` | Bound one invocation to N batches; `0` = unbounded, resume next run. Default `0` |

The inline keys are also the key file's start-up fallback: if the file is absent or invalid when a service starts, it
uses them. With the inline form a rolling restart briefly leaves restarted instances writing under a key the others
cannot read yet; the mounted file avoids that, which is why it is the production shape.

## Key file (`DANN_ENCRYPT_KEY_FILE`)

Mounted JSON, delivered through the same trusted secret channel as any mounted secret. A change is picked up without a restart. An absent,
unreadable or invalid file, or **any** single bad entry, is **ignored** and the last good set is kept, so a bad edit
never takes a service down, and never takes effect either.

```json
{
  "keys": [
    { "id": "key-2026-v1", "secret": "<base64-32-bytes>", "algorithm": "AES-256-GCM", "version": 1, "primary": true },
    { "id": "key-2026-v2", "secret": "<base64-32-bytes>", "algorithm": "AES-256-GCM", "version": 1, "activate_at": 1751990400000 }
  ]
}
```

- `secret`: Base64 of a 32-byte AES-256 key (`openssl rand -base64 32`). **Required.**
- `algorithm`: optional; if given it must be `AES-256-GCM`, the only one implemented.
- `id`: your label, shown by the actuator.
- `primary: true`: the write key when no key has a passed `activate_at`.
- `activate_at`: epoch milliseconds. A key with a **future** `activate_at` is `PENDING`: **decrypt-only** until that
  instant, when it becomes the write key fleet-wide (every instance holding the byte-identical file computes the same
  write key at the same instant).
- The **write key** is a pure function of the keys and the time: the key whose `activate_at` is the latest one already
  passed, else the `primary: true` key. A passed `activate_at` therefore beats `primary: true`. Every loaded key is
  always usable for **decryption**.

## Confirming what an instance holds: `GET /actuator/encryptionkeys`

Read-only, in memory, behind the monitoring token. It cannot change a key and reads nothing from the database.
dann-access, dann-console, dann-gateway, dann-events and dann-worker's `schedule` daemon answer it; a one-shot worker
run opens no port.

```bash
curl -H "Authorization: Bearer $DANN_SECURITY_MONITORING_TOKEN" http://<service>:8080/actuator/encryptionkeys
# [ { "id": "key-2026-v1", "fingerprint": "9f…", "state": "ACTIVE",  "activate_at": null },
#   { "id": "key-2026-v2", "fingerprint": "1c…", "state": "PENDING", "activate_at": 1751990400000 } ]
```

`state`: `ACTIVE` = the current write key · `PENDING` = decrypt-capable, becomes the write key at `activate_at` ·
`SECONDARY` = decrypt-only. `fingerprint` identifies the key and is not secret. An empty list means no key is configured.

## Rotation runbook A: scheduled (`activate_at`)

The fleet promotes together at a chosen instant. Best when clocks are trustworthy.

1. Add the new key to the file with a **future** `activate_at` (a safe margin, e.g. an hour), later than any
   `activate_at` already in the file. Leave the old key as it is. Roll the file to every instance.
2. Confirm on **every** instance that the new fingerprint shows `state: PENDING`. If any instance lacks it, do not let
   the instant pass: move `activate_at` further out. That instance would emit `DANN-90003` after the switch.
3. At `activate_at`, every instance switches the write key at once; nothing else to do.
4. Re-encrypt the existing data (runbook C); on a `2026.0.4` or earlier worker also replace the core secrets still
   under the old key (`SKILL.md` trap 6); then remove the old key.

## Rotation runbook B: observed two-stage

No reliance on synchronised clocks; promotion is gated on observation.

1. Add the new key with **no** `activate_at` and **not** `primary` (it loads as `SECONDARY`, decrypt-capable). Roll the
   file out.
2. Confirm the new fingerprint appears (`SECONDARY`) on **every** instance. **This is the guard; skipping it is the
   mistake.**
3. Edit the file: set the new key `primary: true` and drop `primary` from the old one. If the old key carries a passed
   `activate_at`, remove that too, or the old key stays the write key. Roll it out; instances pick it up without a restart.
4. Confirm the new fingerprint shows `ACTIVE` everywhere. Re-encrypt the existing data (runbook C), replace the core
   secrets (`SKILL.md` trap 6), then remove the old key.

## Runbook C: re-encrypt existing data (`dann-worker`)

Adding or rotating a key only changes **new** writes. Existing personal data (people's stored profiles in
`realm_user`, and handles in `credential`) is rewritten by the worker, whose direction
(enable / disable / rotate) is chosen **entirely by the worker's own `dann.encrypt.*` settings and licence**: it
rewrites every value to the shape a fresh write would have now. It does not touch the core tier.

```bash
docker run --rm \
  -e SPRING_R2DBC_URL=r2dbc:postgresql://db-host:5432/dann \
  -e SPRING_R2DBC_USERNAME=dann -e SPRING_R2DBC_PASSWORD=… \
  -e DANN_ENCRYPT_MODE=STRICT \
  -e DANN_ENCRYPT_KEY_FILE=/run/secrets/dann-encrypt-keys \
  -e DANN_LICENSE_KEY_FILE=/run/secrets/dann-license-key \
  -v ./encrypt-keys.json:/run/secrets/dann-encrypt-keys:ro \
  -v ./license.key:/run/secrets/dann-license-key:ro \
  dannsoft/dann-worker:2026.0.4 migrate-field-encryption
```

- Use the release every other service runs, never `latest`. Give the worker **the same** key file and licence the
  services use. Its settings *are* the target: write key = the new key → **rotate**; `DISABLED`, or a licence without
  field-level encryption → **decrypt to plain text** (the key must still be configured to read the old values).
- **Idempotent and resumable.** A bounded (`max-batches`) or interrupted run resumes from the last committed checkpoint.
  `--reset` discards the checkpoints and re-scans from the start (e.g. to re-verify a completed pass). Changing the
  target resets a table's checkpoint by itself.
- The result is one log line, "Completed field-encryption migration", with `dann.migration.scanned`, `migrated`,
  `skipped`, `failed` and `contended`. A value whose key is not configured is skipped, never corrupted, and counted in
  `failed`. Only `--urgent` turns failures into a non-zero exit; a plain run exits 0 regardless, so read the line.
  The fields are only printed by a structured appender (`DANN_LOGGING_APP_APPENDERS=console-otel`); the default plain
  appender prints the message alone.

### Running it continuously (the `schedule` daemon)

Instead of a one-shot pass, `dann-worker schedule` can run the migration as a **drain**: back-to-back until every table
is complete, then a cheap idle poll (which is also what picks up the work a hot-reloaded rotation creates, with no
restart). See the `dann-worker-tasks` skill. Run exactly one daemon.

| Setting | Default | Meaning |
| :--- | :--- | :--- |
| `DANN_SCHEDULER_MIGRATEFIELDENCRYPTION_ENABLED` | `false` | Opt-in: this rewrites every field-encrypted row (the daemon also needs `DANN_SCHEDULER_ENABLED=true`) |
| `DANN_SCHEDULER_MIGRATEFIELDENCRYPTION_KEYMINAGE` | `PT24H` | **Key soak.** The daemon re-encrypts **nothing** onto a write key that became the write key through `activate_at` less than this long ago; the pass is *held*, not throttled. A key promoted by `primary: true` or set inline is not soaked. `PT0S` disables |

## Runbook D: breach (a compromised key)

**Only when a key is known to be compromised.** In the routine case use runbook C: its caution is free, because the
rotated-out key still decrypts and nobody is waiting. Here nothing is free: every row still under the compromised key is
exposed until it is rewritten, and rewriting is the prerequisite for **removing that key**, the only thing that ends
the exposure.

`--urgent` runs with no pause, adaptive back-off off and `max-batches` unbounded, so **one invocation drains every
table**. It **exits non-zero if any value could not be migrated**: script against that.

```bash
# 1. Add the new key with an activate_at IN THE PAST, and later than any activate_at the compromised key has. Leave the
#    compromised key in place (rows still need it to be readable). Every service promotes without a restart; confirm ACTIVE.

# 2. Drain at full speed. Exit 0 == no failures.
docker run --rm … dannsoft/dann-worker:2026.0.4 migrate-field-encryption --urgent

# 3. Verification re-scan. --reset is what makes this a real scan rather than a checkpoint read.
#    It MUST report  migrated: 0, failed: 0
docker run --rm … dannsoft/dann-worker:2026.0.4 migrate-field-encryption --urgent --reset

# 4. Replace the core secrets: rotate every realm's signing keys, issue new client secrets, save every door's secret
#    again. A leaked key puts them at risk. On 2026.0.4 or earlier the migration does not
#    re-key them either (SKILL.md trap 6).

# 5. ONLY NOW remove the compromised key from the file.
```

- A **non-zero exit** from step 2 or 3 means a value could not be decrypted (its key is not configured) and was
  **skipped, not corrupted**, so rows may still hold data under the old key. **Stop. Do not remove the key.**
- Disable the daemon's migration task for the duration (`DANN_SCHEDULER_MIGRATEFIELDENCRYPTION_ENABLED=false`) and let
  the CLI own the pass. Running both is safe (idempotent) but wasteful, and the daemon would sit in
  its soak anyway.
- The soak is a **daemon** guard and is **never** applied by the CLI: an operator at the keyboard has already made the
  call.
