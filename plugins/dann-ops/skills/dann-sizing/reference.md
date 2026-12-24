# DANN sizing: reference (`2027.1.x`)

Capacity, memory, settings, signals and the settings for each way of deploying. The rules and the procedure are in
`SKILL.md`. Every figure is approximate and measured on x86-64 with PostgreSQL beside the service.

## Capacity

One dann-access replica:

| CPU limit | `DANN_PROCESSORS` | Token requests a second, at most | Slowest 1% at 200 a second |
| :--- | :--- | :--- | :--- |
| none | `2` | 2,400 | 5 ms |
| 2 | unset | 1,900 | 5 ms |
| 2 | `8` (wrong) | 520 | 5 ms |
| 1 | unset | 970 | 5 ms |
| 0.5 | unset | 240 | 300 ms |

Password sign-ins are far fewer, tens a second for each processor. With 8 clients signing in to the console without
pause:

| CPU limit | Sign-ins a second |
| :--- | :--- |
| 2 | 93 |
| 1 | 9, the rest answered busy |
| 0.5 | 5, the rest answered busy |

By default one processor takes 5 password sign-ins at once (1 hashed, 4 waiting) and two take 10, so a burst overruns a
replica of 1 CPU early. There is no figure for dann-access with password sign-ins by CPU limit: load-test it.

The 48 MiB replica at a `100m` request has no figure either. It serves what the node has free, and on a full node no more
than its request. Count on its request alone when you decide how many must run through a node's busiest hour.

One dann-console replica on 2 CPUs, 50,000 people in one realm:

| Request | A second |
| :--- | :--- |
| A page of 50 people | 1,500 |
| A password sign-in | 90 |
| A realm's overview | 290, or 70 with 50,000 open sessions |
| The list of realms | 30 |

An upload of 50,000 new people in the background takes about 20 seconds.

## Memory

What a service allows by its memory limit, unless set by hand:

| Memory limit | Connections, at most | Password hashes at once, at most (never more than processors) |
| :--- | :--- | :--- |
| 48 MiB | 128 | 1 |
| 64 MiB | 192 | 1 |
| 128 MiB | 448 | 4 |
| 256 MiB | 960 | 8 |
| 512 MiB | 1,024 | 17 |

Set by hand, the least limit is `MiB = 16 + connections / 8 + hashes × 7`. Example: 448 connections and 32 hashes need
296 MiB.

Memory in use, without a limit:

| Service | Idle | 64 requests at once | 1,000 requests at once |
| :--- | :--- | :--- | :--- |
| `dann-access` | 11 MB | 25 MB | 120 MB |
| `dann-console` | 17 MB | 40 MB | 120 MB |
| `dann-rules` | 9 MB | 15 MB | 90 MB |
| `dann-gateway` | 8 MB | 15 MB | 80 MB |
| `dann-worker`, `dann-events` | 8–9 MB | under 10 MB through a backlog | — |
| `dann-ldap-authentication` | 6 MB | — | — |

dann-access and dann-console use 7 MiB more for each password being hashed.

**Lists of people on the console.** The preview, and an upload through the admin API without `Prefer: respond-async`,
need memory for the file: at 64 MiB a list above 5 MB is answered `413`; 112 MiB allows 10 MB. An upload in the
background is not bound by this. For a larger `DANN_UPLOADS_MAX_SIZE` the least limit is about 16 + 9 × the size in MB, in
MiB. A `413` with no trace in the console's access log comes from the proxy in front of it.

## Settings

| Variable | Service | Default | Change it when |
| :--- | :--- | :--- | :--- |
| `DANN_PROCESSORS` | every service | every CPU the container gives: its limit rounded down, at least 1, or the whole node | there is no CPU limit, or the platform does not show it |
| `DANN_MEMORY_LIMIT` | every service but the controller | the container's memory limit | the platform does not show it |
| `DANN_SERVER_MAX_CONNECTIONS` | every service but the controller | `1024`, fewer under a small limit | rarely; at the cap a new client waits |
| `DANN_SERVER_IDLE_TIMEOUT` | every service but the controller | `75s` | a load balancer keeps idle connections longer: set it above that |
| `DANN_MANAGEMENT_PORT` | every service but the controller | unset | the probes must be answered while the service is full. The server's port then answers `/actuator` `404`: move the probes and the scrape |
| `DANN_DATABASE_CONNECTIONS` | services with a database | `10` on access, gateway and rules; `5` on console, events and worker | the pool is the bottleneck, or the sum exceeds the database's limit |
| `DANN_DATABASE_CONNECTIONS_AT_START` | the same | `10`; `2` on console, events and worker; never above the pool | rarely |
| `DANN_DATABASE_WAIT_FOR_CONNECTION` | the same | `5s` | rarely; a longer wait fails the request |
| `DANN_PASSWORD_HASHING_CONCURRENCY` | access, console | the processor count, fewer under a small memory limit | the node has hyperthreads: the physical cores the replica is meant to use |
| `DANN_PASSWORD_HASHING_QUEUE` | access, console | 4 × concurrency | a shorter queue answers busy sooner; a longer one makes people wait longer |
| `DANN_REQUEST_GATE_CONCURRENCY` | access | 4 × processors | the bound is reached while the CPU is low (a far database) |
| `DANN_REQUEST_GATE_QUEUE`, `DANN_REQUEST_GATE_WAIT` | access | 4 × concurrency, `1s` | short bursts are refused; neither serves more requests a second |
| `DANN_UPLOADS_MAX_SIZE` | console | `10MB` | larger lists of people |

`0` as either concurrency turns that limit off. Do so only where something in front already bounds the requests a replica
receives. A busy answer is `503` with `Retry-After` (`DANN_REQUEST_GATE_RETRY_AFTER`,
`DANN_PASSWORD_HASHING_RETRY_AFTER`, `1s`).

## Database connections

**The most one replica needs** is the peak request rate × the time a request holds a connection. A client-credentials
token request runs two to three statements: at a 5 ms round trip it holds a connection for about 12 ms, so ten
connections serve about 800 a second. At 8 ms count on about 20 ms, or 500 a second.

That holds only where dann-access works on as many requests at once. The same time bounds the requests at once: with the
default of 4 at one processor and 20 ms each, at most about 200 a second, however large the pool. For a far database set
both to the same number: `rate × time`, and half as much again. Take the time as 2.5 round trips:

```bash
# 500 token requests a second, 8 ms round trip, so 20 ms each: 10 at once, and half as much again
DANN_REQUEST_GATE_CONCURRENCY=15
DANN_DATABASE_CONNECTIONS=15        # within the sum below
```

**The sum.** Example for PostgreSQL's default of 100 with 2 consoles (10), 1 worker (5) and 1 dann-events (5), and 10 kept
for reserved connections, migrations and tools: 70 remain for dann-access.

| `DANN_DATABASE_CONNECTIONS` | dann-access replicas, at most | Autoscaler's maximum, with a rolling update's 25% extra |
| :--- | :--- | :--- |
| 10 | 7 | 5 |
| 2 | 35 | 28 |

## Signals

Served on `/actuator/prometheus` with the monitoring token (`dann-observability` skill). In overload they appear in this
order:

1. `http.server.request.duration`: the upper percentiles climb while the median barely moves.
2. `db.client.connection.wait_time`: the share of waits above 10 ms grows; `db.client.connection.pending_requests`
   counts the queue.
3. `dann.request-gate.queued` and `dann.password.hashing.queued` stay above zero: the time to add a replica.
4. `dann.request-gate.refused` and `dann.password.hashing.refused` rise: people and clients are answered busy.
5. Requests fail after `DANN_DATABASE_WAIT_FOR_CONNECTION`.

Compare CPU with the replica's own request or limit, never with the node. Access and audit lines are never dropped, so a
slow log output shows as slow requests.

## Helm

The chart requests `100m` and `64Mi` for each service, without a CPU limit. Memory limits are `256Mi` for dann-access and
dann-console and `128Mi` for the others. It does not set `DANN_PROCESSORS`: set it through `extraEnv`. Many small
replicas:

```yaml
access:
  autoscaling: { enabled: true, minReplicas: 2, maxReplicas: 10, targetCPU: 500m }   # an amount of CPU per replica
  resources:
    requests: { cpu: 100m, memory: 48Mi }
    limits: { memory: 48Mi }
  extraEnv:                                   # replaces an earlier list: include your own variables
    - { name: DANN_PROCESSORS, value: "1" }
    - { name: DANN_DATABASE_CONNECTIONS, value: "2" }
    - { name: DANN_MANAGEMENT_PORT, value: "8081" }   # probes and metrics move to this port
```

## Plain manifests

The same values, with `livenessProbe`, `readinessProbe` and the scrape on port `8081`, and:

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata: { name: dann-access }
spec:
  scaleTargetRef: { apiVersion: apps/v1, kind: Deployment, name: dann-access }
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource: { name: cpu, target: { type: AverageValue, averageValue: 500m } }
```

Keep the target below the CPU limit, if there is one, and below one CPU for each processor.

## `dann-controller`

Size each service in `spec.sizes`; a change made by hand to a Deployment is reverted. What is left out keeps its
default: one replica and the Helm chart's requests and limits.

```yaml
spec:
  sizes:
    access: { replicas: 3, cpuRequest: "1", memoryLimit: 256Mi }   # DANN_PROCESSORS follows the request: 1
    rules: { replicas: 2, cpuLimit: "1" }                          # the request is then the limit
```

| Field | Sets |
| :--- | :--- |
| `replicas` | the number of replicas |
| `cpuRequest`, `cpuLimit`, `memoryLimit` | the resources: `500m` or `"2"`; `256Mi` or `1Gi` |
| `processors` | `DANN_PROCESSORS`. Unset beside a `cpuRequest` without a `cpuLimit`, the request rounded up |
| `maxConnections` | `DANN_SERVER_MAX_CONNECTIONS` |
| `databaseConnections` | `DANN_DATABASE_CONNECTIONS` (console, access, events, gateway, rules) |
| `passwordHashingConcurrency` | `DANN_PASSWORD_HASHING_CONCURRENCY` (console, access) |
| `requestGateConcurrency` | `DANN_REQUEST_GATE_CONCURRENCY` (access) |

Without `cpuRequest` and `processors`, a service counts every CPU of the node: set one of them on large nodes. The
controller does not autoscale, and it sets back the replicas an autoscaler of your own changes. An installation that
needs autoscaling uses the Helm chart or plain manifests, never beside the controller. `sizes` needs the resource
definition of `2027.1.0`: apply that release's `install.yaml` first.

## AWS Fargate

The task's size is billed busy or idle and is the most it can use. One task of 1 vCPU serves about 970 token requests a
second; 0.5 vCPU costs half and serves a quarter. Use more tasks of 1 vCPU, not larger ones, unless
password sign-ins are most of the load: then 2 vCPU. Example: 1,500 a second
needs 2 tasks, and a third for availability.

Set `DANN_PROCESSORS` to the task's whole vCPUs, at least `1`, and `DANN_MEMORY_LIMIT` to its memory (`2048MB`). The
published Terraform module sets both from `sizes`. Its default for dann-access is 2 tasks of 1 vCPU and 2 GB;
this example is `access = { cpu = 1024, memory = 2048, count = 3 }`. Its `autoscaling` adds tasks by average CPU,
60% by default.
