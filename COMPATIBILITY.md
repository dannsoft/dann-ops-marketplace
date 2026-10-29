# Compatibility

DANN versions are `YYYY.MINOR.PATCH`. These skills describe the operator-visible behaviour of a specific DANN release
train.

## Support matrix

| Plugin release | Supports DANN trains | Status |
| :--- | :--- | :--- |
| `2026.0.x` | `2026.0.x` | current |

`2026.0.4` is DANN's first release. From the next train on, a plugin release supports **the current release train
and the one before it**: two trains cover any sane upgrade window.

## Patch differences are assumed non-breaking

A skill written for `2026.0.4` applies to all `2026.0.x`. If a patch release changes an operator-visible surface — an
environment variable, an actuator/admin endpoint, a license flag's effect, a worker task, or an error code — the
corresponding skill is updated in lockstep.

## There is no single "the version" of a DANN installation

The deployment rule is **upgrade `dann-console` first, verify, then the rest**, which makes expand/contract migrations
safe. During every upgrade there is a window where console is one train ahead of access/gateway/worker. Version skew is
the *prescribed* upgrade procedure, not an edge case — so compatibility is **per service**. Each skill establishes the
version of the specific service it is about to touch (`GET /actuator/info`; `dann-worker` is the image tag) and stops
rather than guesses if it falls outside the declared range.

## End-of-life

When a train goes end-of-life its skills are **not** deleted; a pinned marketplace entry keeps them available so
operators still running old images get guidance that matches their deployment rather than guidance for a version they
are not running.
