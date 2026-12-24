# Compatibility

DANN versions are `YYYY.MINOR.PATCH`. These skills describe the operator-visible behaviour of a specific DANN release
train.

## Support matrix

| Plugin release | Supports DANN trains | Status |
| :--- | :--- | :--- |
| `2027.1.x` | `2027.1.x` | current |
| `2027.0.x` | `2027.0.x` | superseded |
| `2026.0.4` | `2026.0.x` | end-of-life |

A plugin release covers one release train: the `2027.1.x` plugin covers `2027.1.x` alone, and a `2027.0.x` service is
covered by plugin release `2027.0.0`. An installation on `2027.0.x` upgrades to `2027.1.0` in place (the
`dann-deployment` skill). `2027.0.0` cannot be reached in place from `2026.0.x`: such an installation is set up anew.

## Patch differences are assumed non-breaking

A skill written for `2027.1.0` applies to all `2027.1.x`. If a patch release changes an operator-visible surface — an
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
