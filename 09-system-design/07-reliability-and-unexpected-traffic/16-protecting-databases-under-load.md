# Protecting Databases Under Load (System Design Pattern)

> Databases are the hardest tier to scale horizontally during a sudden spike; protecting them requires bounding connections, shedding expensive queries, buffering writes, and eliminating hot partitions before saturation turns into total collapse.

| Metadata | Value |
| :--- | :--- |
| **Category** | Reliability / Unexpected Traffic |
| **Level** | Advanced |
| **Prerequisites** | [Module Index](./README.md), [SQL Fundamentals](../../01-languages/sql/README.md) |
| **Time to Read** | 25–30 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [The Problem](#1-the-problem)
2. [Forces & Constraints](#2-forces--constraints)
3. [The Pattern & Diagram](#3-the-pattern--diagram)
4. [Step-by-Step Flow](#4-step-by-step-flow)
5. [Worked Simulation / Numbers & Behaviour Under Traffic Spikes](#5-worked-simulation--numbers--behaviour-under-traffic-spikes)
6. [Where It Breaks](#6-where-it-breaks)
7. [Variants & Combining with Other Patterns](#7-variants--combining-with-other-patterns)
8. [Real-World Examples (DOCUMENTED / INFERRED)](#8-real-world-examples-documented--inferred)
9. [Interview Questions](#9-interview-questions)
10. [Further Reading](#10-further-reading)

---

## 1. The Problem

Stateless application pods scale out in seconds or minutes during a **10x** or **100x** traffic spike, but the backing relational or distributed database cannot scale at the same speed. Without explicit protection layers in front of the database, four failure modes occur almost immediately:

1. **Connection Storm:** As Kubernetes HPA scales app pods from 200 to 1,000, each pod opens its local connection pool (e.g., 20 connections), driving 20,000 simultaneous TCP/TLS handshakes and backend processes into PostgreSQL or MySQL. Memory exhaustion and OS context-switching thrashing collapse throughput.
2. **Slow-Query Pileup:** One unindexed `LIKE '%...%'` or lock-contended `UPDATE` holds a worker thread for 10 seconds, starving fast 2 ms queries behind it.
3. **Write Saturation & Replication Lag:** A viral flash sale or event drives 100x `INSERT`/`UPDATE` volume to the primary, saturating IOPS/WAL fsync and pushing read replicas seconds or minutes behind.
4. **Hot Partition (Celebrity Key):** Even in a sharded database, 50,000 writes/sec to a single `post_id` or `merchant_id` melts one shard while the other 15 shards sit at 5% CPU.

---

## 2. Forces & Constraints

| Force | Tension |
| :--- | :--- |
| **Throughput vs. Latency** | Queuing requests in a pool proxy smooths micro-bursts, but unbounded queues inflate tail latency (`p99`) and trigger upstream retry storms. |
| **Freshness vs. Read Scaling** | Offloading reads to replicas relieves the primary, but replication lag (`100 ms`–`10 s` under load) causes read-your-own-writes anomalies. |
| **Durability vs. Write Buffering** | Buffering writes in Kafka or Redis absorbs 100x spikes, but changes synchronous confirmation into eventual consistency. |
| **Shard Locality vs. Hot-Key Spread** | Salting a hot key spreads writes across shards, but turns single-key reads into scatter-gather fan-out queries. |

---

## 3. The Pattern & Diagram

Database protection combines five complementary mechanisms into a defense-in-depth pipeline:
1. **Transaction-Mode Connection Pooling (PgBouncer / Vitess VTTablet / RDS Proxy):** Multiplexes thousands of short-lived app connections onto a fixed, CPU-matched pool of backend database connections.
2. **Query Governance & Killing:** Enforces `statement_timeout`, `lock_timeout`, row-count limits, and automated kill rules for long-running queries.
3. **Read/Write Splitting with Lag-Aware Routing:** Sends read-only traffic to replicas, falling back to primary or stale-cache only for critical read-your-writes paths.
4. **Asynchronous Write Buffering:** Moves non-critical or bursty writes (analytics, view counts, audit logs, order ingestion) onto a durable queue (Kafka / SQS) with controlled consumer concurrency.
5. **Hot Partition Mitigation:** Applies key salting (`key#0..N`), write coalescing, or in-memory aggregation before flushing to the shard.

```mermaid
flowchart LR
    App["App Pods (200 -> 1,000)"] --> Proxy["Pool Proxy (PgBouncer / VTTablet)"]
    Proxy -->|"Bounded Pool (64 conns)"| Primary["Primary DB (Writes + Strong Reads)"]
    Proxy -->|"Lag-Aware Read Split"| Replicas["Read Replicas"]
    App -->|"Bursty / Non-Critical Writes"| Queue["Write Buffer (Kafka 4.0)"]
    Queue -->|"Paced Consumers"| Primary
    Gov["Query Killer / Timeout"] -.->|"Enforce 50ms-2s limit"| Primary
```

**Legend:** Solid arrows show request/data flow; dashed arrows show governance control. The proxy caps active DB connections regardless of how many app pods autoscale.

---

## 4. Step-by-Step Flow

1. **Ingress Admission & Pooling:** App pods connect to a local or sidecar/central pooler (`PgBouncer` in transaction mode or `Vitess VTTablet`). The pooler holds a fixed server pool (e.g., `2 × CPU cores = 64` connections) to the primary.
2. **Queue & Fail-Fast:** If all 64 server connections are busy, incoming queries wait in a bounded proxy queue (e.g., max 500 waiters, max wait `50 ms`). Beyond that, the proxy returns an immediate `503` / `TooBusy` error so the app sheds load instead of hanging.
3. **Query Timeout & Row Limits:** Every connection sets `statement_timeout = 500ms` (or Vitess `queryserver-config-query-timeout`) and `lock_timeout = 100ms`. A background watchdog kills any query exceeding thresholds or scanning excessive rows.
4. **Read Replica Routing:** Read queries tagged `READ_ONLY` route to read replicas. If replica lag exceeds a threshold (e.g., `> 2 s`), non-critical reads continue on stale replicas while critical reads either route to primary or degrade gracefully.
5. **Write Buffering & Coalescing:** High-volume writes (e.g., view counters, likes, telemetry) are pushed to Kafka or batched in Redis and flushed in bulk (`INSERT ... VALUES (...), (...), ...`) at a rate the primary WAL can sustain.
6. **Hot-Key Salting:** Keys identified as hot (via local Top-K / Count-Min Sketch) append a deterministic or random suffix (`key#0` to `key#15`) so writes distribute evenly across 16 shards.

---

## 5. Worked Simulation / Numbers & Behaviour Under Traffic Spikes

*(Simulation, illustrative — verified via Python capacity model in `E:\Learning\SD-scratch\sim_part3.py`)*

**Baseline Assumptions (`1x`):**
- `200` application pods, each configured with a local pool of `20` DB connections.
- Primary database: `32` vCPUs, `500` `max_connections`, optimal active concurrency = `64` connections, average query time = `2 ms`.
- Normal traffic = `2,500 QPS`.

| Load Regime | Without Pool Proxy (Direct Conns) | With Pool Proxy (`64` Server Conns, `32,000 QPS` Cap) | Behaviour & Mitigation |
| :--- | :--- | :--- | :--- |
| **1x (`2,500 QPS`)** | `4,000` connections (`200 pods × 20`) — already exceeds `max_connections=500` unless idle-closed | `64` active server connections, utilization `ρ = 0.0781` (`7.8%`) | Sub-millisecond pool wait; zero contention. |
| **10x (`25,000 QPS`)** | HPA scales to `1,000` pods → `20,000` connections → DB OOM & context-switch collapse | `64` active server connections, utilization `ρ = 0.7812` (`78.1%`) | Pool absorbs `25,000 QPS` cleanly; read replicas offload read-heavy traffic; slow queries killed at `500 ms`. |
| **100x (`250,000 QPS`)** | Total outage within seconds; retry storm multiplies connection attempts | Demand exceeds `32,000 QPS` cap by `7.81x` | Proxy rejects excess at `50 ms` wait (`503`); Redis/CDN serves `90%+` of reads; Kafka buffers writes; hot keys salted `16x` (`50,000 writes/s` → `3,125 writes/s/shard` under a `5,000/shard` limit). |

---

## 6. Where It Breaks

1. **Transaction-Mode Pooling Pitfalls:** `PgBouncer` in transaction mode breaks session-level state (`PREPARE` statements, temporary tables, `SET` variables, advisory locks). Apps must disable session-state features or use protocol-level prepared statement caching.
2. **Pooler Single Point of Failure:** A single central `PgBouncer` becomes a CPU/network bottleneck at `100k+ QPS`. Deploy stateless poolers as per-node DaemonSets or horizontally scaled `VTTablet` / `RDS Proxy` fleets.
3. **Replica Lag Cascading:** If a slow analytical query or schema migration stalls replication, lag-aware routers that automatically fall back to the primary will suddenly dump 100% of read traffic onto the primary, killing it. Never auto-fallback bulk reads to primary on replica lag—serve slightly stale data or shed.
4. **Write Buffer Lag & Poison Pills:** If Kafka consumers fall hours behind during a 100x spike, downstream caches and user expectations diverge, and a single malformed message can stall a partition unless dead-letter queues (DLQs) are configured.

---

## 7. Variants & Combining with Other Patterns

- **Vitess Pattern (MySQL):** `VTGate` (stateless router) + `VTTablet` (sidecar per `mysqld`) provides built-in connection pooling, transaction timeouts, row-count caps, hot-row protection (serializing/throttling concurrent updates to the same primary key), and online resharding.
- **Combine with Stampede & Breakdown Protection:** Use Cache-Aside with per-pod single-flight, token-owned distributed locks, XFetch, or Stale-While-Revalidate (SWR) so concurrent misses on a hot key trigger `1` DB query instead of `1,000` ([Stampede & Breakdown Protection](../03-caching/08-stampede-and-breakdown-protection.md)).
- **Combine with Penetration & Avalanche Defences:** Add **TTL jitter** (`+/-10–20%`) to prevent synchronized expiry avalanches, **Bloom/Cuckoo filters** + **negative caching** (`NULL` sentinel with a short `15–45 s` jittered TTL) to stop non-existent key floods before they touch the DB, and **circuit breakers** (`5–20 ms` cache timeouts + `stale-if-error` / DB concurrency bulkheads) so cache failures don't trigger retry storms ([Penetration & Avalanche Defences](../03-caching/09-penetration-and-avalanche-defences.md)).
- **Combine with Adaptive Load Shedding:** Shed low-priority queries (e.g., background exports, recommendations) at the proxy before checkout/auth queries see queue waits.

---

## 8. Real-World Examples (DOCUMENTED / INFERRED)

- **DOCUMENTED — YouTube / Vitess (`https://vitess.io/docs/`, 2011–2026):** Vitess was built at YouTube to protect MySQL from connection storms, runaway queries, and unsharded bottlenecks. `VTTablet` enforces connection pooling, query timeouts, max result-set row limits, and transaction killer rules automatically.
- **DOCUMENTED — GitHub & Shopify (MySQL / Vitess / ProxySQL, public engineering blogs):** Both organizations documented using proxy-layer connection multiplexing, read-replica routing, and automated query/transaction killers to prevent bad deploys or traffic bursts from exhausting primary DB connections.
- **INFERRED:** Large-scale PostgreSQL deployments on Kubernetes almost universally place `PgBouncer` (often as a sidecar or DaemonSet) in transaction-pooling mode in front of PostgreSQL because PostgreSQL's process-per-connection model degrades steeply beyond a few hundred active connections.
- **OUR DESIGN:** For a greenfield high-spike service, combine `PgBouncer` (or `VTTablet` for MySQL) with `statement_timeout = 500ms`, a bounded `50ms` proxy queue, Kafka write buffering for non-transactional writes, and `16`-way key salting for known celebrity keys.

---

## 9. Interview Questions

<details>
<summary>1. Why does increasing PostgreSQL max_connections from 500 to 5,000 often make a 10x spike worse?</summary>

Each PostgreSQL connection spawns a separate OS backend process (~5–10 MB base RAM plus work_mem). At 5,000 connections, memory pressure triggers swapping/OOM, CPU cores spend most cycles context-switching between runnable processes, and internal lock contention (LWLock, ProcArray) collapses throughput. Keeping active DB connections near `2 × CPU cores` via PgBouncer maximizes throughput.
</details>

<details>
<summary>2. What happens if your read replicas lag by 30 seconds during a flash sale and your router auto-falls back to the primary?</summary>

Auto-fallback creates a classic **retry/fallback storm**: all read traffic (often 10x–50x write volume) suddenly hits the primary, which is already busy handling writes and streaming WAL to replicas. Primary CPU saturates, writes slow down, replication lag worsens further, and the entire database cluster goes down. Instead, keep reads on replicas (or cache) and only route strict read-your-writes checks (e.g., via a short-lived primary-read token/cookie) to the primary.
</details>

<details>
<summary>3. How do you handle a celebrity key receiving 50,000 writes/sec in a sharded database?</summary>

Use **key salting** (e.g., appending `#0`..`#15` to `celebrity_id` to spread writes across 16 shards, reducing load to `3,125 writes/sec/shard`) combined with **write coalescing** (batching increments in Redis or an in-memory aggregator every `100–500 ms` before issuing a single `UPDATE` to the shard). On reads, scatter-gather the 16 salted keys and cache the aggregated result with a short TTL.
</details>

<details>
<summary>4. Why is `statement_timeout` alone insufficient without `lock_timeout`?</summary>

A query waiting to acquire a row or table lock isn't consuming CPU, but it holds an open transaction and blocks behind-it queries (or blocks an `ALTER TABLE` that in turn blocks all subsequent reads/writes). Setting `lock_timeout = 100ms` fails lock-contended transactions fast so they don't pile up behind a single long transaction.
</details>

<details>
<summary>5. How does Vitess protect against "hot row" contention on a single primary key?</summary>

Vitess's `VTTablet` includes a **hot row / transaction consolidator** and concurrency limiter: if many concurrent transactions attempt to `UPDATE` the exact same row (e.g., an inventory counter), `VTTablet` can serialize or cap concurrent in-flight transactions for that row/table rather than letting 500 connections stall on InnoDB row locks simultaneously.
</details>

<details>
<summary>6. When should you use asynchronous write buffering (Kafka) vs. synchronous DB writes?</summary>

Use synchronous DB writes when the user needs immediate, durable confirmation of state that cannot be safely reconciled later (e.g., payment authorization, final inventory decrement). Use Kafka write buffering for high-volume, idempotent, or eventually consistent writes (clickstreams, view counts, notifications, order-event fanout) where absorbing a 100x spike matters more than sub-second persistence.
</details>

---

## 10. Further Reading
- [Stampede & Breakdown Protection](../03-caching/08-stampede-and-breakdown-protection.md)
- [Penetration & Avalanche Defences](../03-caching/09-penetration-and-avalanche-defences.md)
- [Vitess Documentation — Query Serving & Connection Pooling](https://vitess.io/docs/)
- [Google SRE Book — Handling Overload (Ch. 21)](https://sre.google/sre-book/handling-overload/)
- [PostgreSQL 18 Documentation — Server Configuration & Resource Consumption](https://www.postgresql.org/docs/)

---

**Navigation:** [Prev: Cascading Failures and How They Start](./15-cascading-failures-and-how-they-start.md) | [Module Index](./README.md) | [Next: DDoS Mitigation Layers](./17-ddos-mitigation-layers.md)
