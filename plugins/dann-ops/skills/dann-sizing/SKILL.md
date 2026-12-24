---
name: dann-sizing
description: 'Use when choosing or changing the CPU, memory, replicas, autoscaling or database connections of a DANN service, or when one is slow, answers busy or runs out of memory under load. Triggers: "size dann-access", "tune DANN", "CPU limit", "memory limit", "OOMKilled", "HPA", "Fargate task size", "reduce cost", "503 under load", "DANN is busy", "DANN_PROCESSORS", "DANN_MEMORY_LIMIT", "DANN-72013".'
---

# DANN sizing and tuning

Applies to DANN `2027.1.x`. Confirm the version of the service you size and stop if it is outside `2027.1.x`; nothing
here applies to a `2027.0.x` service:

```bash
curl -H "Authorization: Bearer $DANN_SECURITY_MONITORING_TOKEN" http://<service>:8080/actuator/info   # build.version
```

Sizing is not licence-gated. [reference.md](./reference.md) holds the capacity and memory tables, every setting with its
default, the signals, and settings for Helm, plain manifests, the controller and Fargate.

## Find out first

1. **Platform**: CPU paid by node (Kubernetes) or by replica size (Fargate)? Helm, plain manifests, `dann-controller`
   or Terraform?
2. **Resources now**: CPU request and limit, memory limit, replicas, and every `DANN_*` setting listed in the
   reference.
3. **Load**: token requests a second and password sign-ins a second, at the peak. They cost very differently.
4. **Database**: its connection limit, and the round trip from the replica.
5. **Signals** under load (below). Change the setting the signal points to, one cause at a time, and measure again.

## Rules

1. **Processors.** Without a CPU limit, set `DANN_PROCESSORS` to the CPU request rounded up, at least `1`: unset, the
   service counts every CPU of the node. With a CPU limit the container shows, leave it unset and use whole CPUs. On
   Fargate, set it to the task's whole vCPUs.
2. **At least one CPU** for dann-access and dann-console where there is a CPU limit. Half a CPU serves a quarter of what
   one does, with a slowest 1% around 300 ms. Prefer no limit where the cluster allows it.
3. **Always a memory limit.** The service fits its connections and password hashes to it. 48 MiB is the least; above
   512 MiB a service gains nothing. dann-console needs 112 MiB for lists of people of up to 10 MB.
4. **Leave `DANN_SERVER_MAX_CONNECTIONS` and `DANN_PASSWORD_HASHING_CONCURRENCY` unset**, so that they follow the
   limit. Set by hand, they need `MiB = 16 + connections / 8 + hashes × 7`. Below that the service logs `DANN-72013` at
   start and can be killed under load.
5. **Password hashing is bound by CPU.** More hashes at once than processors serve no more sign-ins. Add replicas or
   processors.
6. **Database connections add up.** Replicas × `DANN_DATABASE_CONNECTIONS`, over every service and at the autoscaler's
   maximum, must stay below the database's limit, with room for a rolling update, the migrations, the operator's tools
   and the database's reserved connections.
7. **Requests at once and the pool go together.** dann-access works on `DANN_REQUEST_GATE_CONCURRENCY` requests at once,
   4 for each processor unless set, and each normally uses one connection at a time. A pool larger than that is not
   used in full. With the defaults, 1 or 2 processors work on 4 or 8 requests, below the pool of 10: raising the pool
   alone changes nothing. From 3 processors (12 or more) the pool is the smaller. For a far database, work out both from
   the round trip (reference, Database connections).
8. **Scale dann-access, not the console.** One console serves the load; a second is for availability. Never run two
   `dann-worker schedule` daemons.
9. **Autoscale on an amount of CPU** for each replica (`AverageValue`), never on a percentage of a small request.
10. **Put a firewall or WAF in front** that limits requests per source. dann-access limits no caller's rate, so its busy
   answers turn away clients and attackers alike.

## From signal to change

| Signal | Cause | Change |
| :--- | :--- | :--- |
| `dann.password.hashing.queued` stays above zero, `.refused` rises | Too many password sign-ins for the processors | Add replicas, or processors up to 2 for each replica. Not a higher concurrency or a longer queue. For a peak at a known time, raise the autoscaler's minimum on a schedule before it |
| `dann.request-gate.queued` stays above zero, `.refused` rises, CPU high | The replica is at capacity | Add replicas or processors |
| `dann.request-gate.active` at its bound, CPU low | Requests wait for a far or slow database | Raise `DANN_REQUEST_GATE_CONCURRENCY`, and the pool with it where the new value is above the pool (rule 7) |
| `db.client.connection.wait_time` above 10 ms, CPU low, the database not busy | The pool is too small for the round trip | Work out both settings of rule 7 for the load and the round trip, within rule 6; or move the replica nearer the database |
| The same, the database busy | The database is the bottleneck | Fix the database. More connections only move the wait into it |
| The same, the replica's CPU at its limit | The replica's CPU is short | CPU or replicas, not connections |
| Latency high at low load, with a CPU limit | The limit pauses the replica | Rules 1 and 2 |
| Out of memory, or `DANN-72013` | A value set by hand is too high for the limit | Unset it, or raise the limit to what the line names |
| `413` from dann-console for a list of people | The preview needs more memory than the limit allows | 112 MiB for the default `DANN_UPLOADS_MAX_SIZE` of 10 MB; for a larger one, 16 + 9 × its MB |
| Restarts of a busy replica whose probes fail | The probes wait behind clients | `DANN_MANAGEMENT_PORT=8081`, and the probes on that port |

## Starting points for dann-access

| Goal | Replica | Settings |
| :--- | :--- | :--- |
| Kubernetes, ordinary | CPU request `1`, no CPU limit; memory limit 256 MiB; 2 replicas | `DANN_PROCESSORS=1` |
| Kubernetes, least cost on shared nodes | CPU request `100m`, no CPU limit; memory request and limit 48 MiB; autoscaled from 2 at 500m of CPU each | `DANN_PROCESSORS=1`, `DANN_DATABASE_CONNECTIONS=2`, `DANN_MANAGEMENT_PORT=8081` |
| Kubernetes, CPU limit required | CPU limit `1` or another whole number; memory limit 256 MiB | none |
| AWS Fargate | Tasks of 1 vCPU and 2 GB, more tasks rather than larger ones | `DANN_PROCESSORS=1`, `DANN_MEMORY_LIMIT=2048MB` |

Number of replicas: the peak divided by what one replica serves (reference), rounded up, plus one for availability.
For many password sign-ins use replicas of 2 processors rather than 1, on Fargate too (reference, Capacity). The
least-cost replica suits a database beside it: with a far one its pool of 2 is the limit before its CPU is, and an
autoscaler that follows CPU does not see that.
The rates were measured with the database beside the service: load-test before relying on them.

`DANN_MEMORY_LIMIT` is for platforms that do not show the container its limit. It is a whole number directly followed by
`KB`, `MB` or `GB` (`256MB`), or a number of bytes; Kubernetes' `256Mi` stops the start.

## Default action

State the cause, the signal that shows it, the one change, and the check afterwards. Say which numbers are measured for
DANN (the reference) and which are your estimate. A change of resources or settings restarts replicas, and a higher
connection sum can exhaust a database other systems share: confirm both with the operator first.
