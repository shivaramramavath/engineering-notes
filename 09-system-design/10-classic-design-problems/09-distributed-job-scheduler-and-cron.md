# Distributed Job Scheduler & Cron (Classic System Design Problem)

> Reliable, partitioned time-wheel and lease-based execution engine that survives top-of-minute thundering herds (`:00` cron spikes) and worker crashes without duplicate or lost runs.

| Metadata | Value |
| :--- | :--- |
| **Type** | Classic Design Problem |
| **Level** | Advanced |
| **Prerequisites** | [Distributed Consensus & Leases](../../07-cs-fundamentals/system-design-fundamentals/README.md), [Idempotency & Queues](../../06-project-patterns/README.md) |
| **Time to Read** | 25–35 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [Requirements & Clarifying Questions](#1-requirements--clarifying-questions)
2. [Capacity Estimation (Worked Math)](#2-capacity-estimation-worked-math)
3. [API Design](#3-api-design)
4. [Data Model & Storage Choices](#4-data-model--storage-choices)
5. [High-Level Architecture & Request Flows](#5-high-level-architecture--request-flows)
6. [Deep Dives (Hardest Parts)](#6-deep-dives-hardest-parts)
7. [The Scaling Path (1x -> 10x -> 100x -> Multi-Region)](#7-the-scaling-path-1x---10x---100x---multi-region)
8. [Bottlenecks & Hot Spots](#8-bottlenecks--hot-spots)
9. [Handling Unexpected Traffic (Spikes, Storms & Degradation)](#9-handling-unexpected-traffic-spikes-storms--degradation)
10. [Failure Scenarios Table](#10-failure-scenarios-table)
11. [Consistency & Correctness Choices](#11-consistency--correctness-choices)
12. [Security & Abuse Prevention](#12-security--abuse-prevention)
13. [Observability & SLOs](#13-observability--slos)
14. [Cost & Efficiency](#14-cost--efficiency)
15. [Trade-Offs & Alternatives](#15-trade-offs--alternatives)
16. [Curveball Follow-Up Questions](#16-curveball-follow-up-questions)
17. [Strong vs Weak Interview Answer](#17-strong-vs-weak-interview-answer)
18. [Further Reading](#18-further-reading)

---

## 1. Requirements & Clarifying Questions

### Functional Requirements
- **Schedule types:** Support both **one-time delayed jobs** (`run_at = T`) and **recurring cron jobs** (`0 * * * *`, with timezone support).
- **CRUD & Lifecycle:** Create, pause, resume, cancel, and inspect execution history/status of jobs.
- **Retries & DLQ:** Configurable exponential backoff retries on failure and Dead-Letter Queue (DLQ) for exhausted jobs.
- **Execution semantics:** At-least-once dispatch with **idempotency keys** (`job_id + scheduled_epoch`) so workers/targets can deduplicate.

### Non-Functional Requirements
- **Precision:** Trigger within $\le 1\text{–}5\text{ seconds}$ of scheduled time under normal load.
- **High availability & durability:** Zero lost scheduled jobs even if scheduler nodes or AZs fail.
- **Isolation:** One tenant's slow or failing job must not starve other tenants' scheduled runs.

### Clarifying Questions to Ask
1. *Are jobs short HTTP webhooks, or long-running compute tasks?* (Assume scheduler dispatches lightweight payloads/HTTP callbacks or enqueues to worker pools; workers handle execution.)
2. *Do we need DAG/workflow dependencies?* (Out of scope for core cron; mention DAG state machines as an extension.)
3. *At-least-once vs exactly-once?* (True exactly-once execution over a network is impossible; guarantee **at-least-once dispatch** + **idempotency token** + **fencing token**.)

---

## 2. Capacity Estimation (Worked Math)

**Assumptions (illustrative):**
- **Active scheduled jobs:** 10,000,000 (10M)
- **Total job executions per day:** 50,000,000 (50M)
- **Top-of-minute burst (`:00`):** 500,000 jobs scheduled at the exact same second (e.g., midnight or `:00` of every hour), needing dispatch within a 5-second SLA window.
- **Job metadata size:** 1 KB; **Execution log entry size:** 512 B

**Worked Calculations:**
- **Average Execution QPS:**
  $$\frac{50{,}000{,}000}{86{,}400\text{ s}} \approx 579\text{ executions/s}$$
- **Top-of-Minute Burst QPS (within 5 s window):**
  $$\frac{500{,}000}{5\text{ s}} = 100{,}000\text{ dispatches/s}$$
  *(Notice the ~173x burst ratio compared to average QPS!)*
- **10x / 100x Spike:**
  - **10x:** 1,000,000 dispatches/s at `:00`
  - **100x:** 10,000,000 dispatches/s (requires jittered cron, tenant quotas, and sharded queues)
- **Storage:**
  - **Active Jobs DB:** $10{,}000{,}000 \times 1\text{ KB} \div 1024^3 \approx 9.54\text{ GB}$
  - **Execution History Logs:** $50{,}000{,}000 \times 512\text{ B} \div 1024^3 \approx 23.84\text{ GB/day}$ (~715 GB/month before TTL/archival)

---

## 3. API Design

```http
POST /v1/jobs
Idempotency-Key: client-req-9821
Content-Type: application/json
```
```json
{
  "tenant_id": "acme-corp",
  "schedule_type": "CRON",
  "cron_expr": "0 * * * *",
  "timezone": "America/New_York",
  "jitter_max_sec": 30,
  "target": { "type": "HTTP", "url": "https://api.acme.com/billing/run" },
  "retry_policy": { "max_attempts": 5, "backoff": "exponential" }
}
```
- **Response (`201 Created`):** Returns `job_id` and `next_run_at`.
- **Execution Callback Header:** Scheduler attaches `X-Idempotency-Key: {job_id}:{scheduled_epoch}` and `X-Fencing-Token: {monotonic_lease_epoch}` to every dispatch.

---

## 4. Data Model & Storage Choices

1. **Job Definitions DB (PostgreSQL 18 / Vitess sharded by `tenant_id` or `job_id`):**
   - Stores `job_id`, `tenant_id`, `cron_expr`, `status`, `retry_policy`, `next_run_at`.
   - Why SQL? Strong ACID guarantees when creating/pausing jobs and updating `next_run_at`.
2. **Time-Bucketed Dispatch Index (Partitioned by `bucket_minute` + `shard_id`):**
   - Instead of polling `WHERE next_run_at <= NOW()` across 10M rows every second (which causes index thrashing), partition upcoming runs into **1-minute time buckets** (e.g., `2026-12-15T15:00`) further sub-sharded by `shard_id` (`0..N-1`).
   - Only the **next 2–5 minutes** of buckets are loaded into the in-memory **Timing Wheel** of the owning Scheduler Partition.
3. **Execution Queue (Apache Kafka 4.0 KRaft / Partitioned Queue):**
   - Decouples *when* a job is due (Scheduler) from *running* it (Workers).
4. **Execution History (Cassandra / ScyllaDB or Time-Partitioned Postgres + S3):**
   - Append-heavy write pattern (`(job_id, scheduled_epoch) -> status, attempt, latency`).

---

## 5. High-Level Architecture & Request Flows

```mermaid
flowchart LR
    API["Job API"] -->|"Write Job"| JDB["Sharded Job DB (Postgres)"]
    JDB -->|"CDC / Outbox"| TB["Time-Bucket Index (Sharded by Minute+Shard)"]
    COORD["Lease Coordinator (etcd / Raft)"] -->|"Assign Shard Leases"| SCH["Scheduler Partitions (In-Memory Timing Wheel)"]
    TB -->|"Pre-fetch Next 2m"| SCH
    SCH -->|"Due Jobs"| K["Kafka 4.0 (Execution Topics)"]
    K --> W["Worker Pool (Tenant-Isolated)"]
    W -->|"Callback + Idempotency Key"| EXT["Target Service / Webhook"]
    W -->|"Update Status"| HDB["Execution History Store"]
```

*Legend: Jobs are persisted in SQL, indexed into time-buckets, and pre-fetched into partitioned in-memory timing wheels owned via distributed leases. Due jobs are pushed to Kafka for isolated worker execution.*

### Request & Execution Flow
1. **Schedule Creation:** API writes job + initial `next_run_at` to Job DB and inserts the first occurrence into the Time-Bucket Index (using transactional outbox or same-shard transaction).
2. **Pre-fetch:** Each Scheduler Partition holds a lease on a subset of `shard_id`s (coordinated via etcd/Raft). Every 30 seconds, it pre-fetches the next 2 minutes of due jobs into its in-memory **Hierarchical Timing Wheel**.
3. **Dispatch:** When the timing wheel tick reaches `T`, the scheduler pushes `{job_id, scheduled_epoch, fencing_token}` to Kafka and (for cron jobs) computes and writes the **next** occurrence `T_next` to the Time-Bucket Index.
4. **Execution:** Workers consume from Kafka, execute the HTTP/RPC target with `X-Idempotency-Key`, and record the result in History Store. On failure, the worker schedules a retry into a delayed bucket.

---

## 6. Deep Dives (Hardest Parts)

### 6.1 Avoiding Duplicate Dispatch on Scheduler Crash (Leases & Fencing)
- If Scheduler Node A holds a lease for `shard_3`, pauses due to GC, and Node B acquires the lease, both might try to dispatch `job_99` at `15:00:00`.
- **Solution:**
  1. **Distributed Lease + Fencing Token:** Lease coordinator issues a monotonically increasing `fencing_token` per shard acquisition. Downstream dispatch state / DB conditional update (`UPDATE executions SET status='DISPATCHED', token=? WHERE job_id=? AND epoch=? AND status='PENDING'`) rejects stale tokens.
  2. **Idempotent Enqueue:** Workers/targets deduplicate on `(job_id, scheduled_epoch)`.

### 6.2 Handling `:00` Top-of-Minute Cron Storms
- Most users write `0 * * * *` (hourly) or `0 0 * * *` (midnight), creating 100x spikes at `:00`.
- **Solution:**
  1. **Automatic Cron Jitter:** Add deterministic or random jitter (`0..30s`) unless the user explicitly sets `strict_timing=true` (similar to systemd `RandomizedDelaySec`).
  2. **Pre-fetching & Pipelining:** Pre-fetch `15:00` bucket at `14:58`, pre-serialize payloads, and pace Kafka writes smoothly across the 5-second SLA window.

### 6.3 Hierarchical Timing Wheel vs. DB Polling
- **DB Polling (`SELECT ... FOR UPDATE SKIP LOCKED`)** breaks down above ~5k–10k QPS due to lock contention and B-tree index churn.
- **In-Memory Timing Wheel:** $O(1)$ insert and $O(1)$ tick advancement. Backed by durable Time-Bucket storage so a crashed scheduler rebuilds its 2-minute wheel in < 2 seconds on failover.

---

## 7. The Scaling Path (1x -> 10x -> 100x -> Multi-Region)

| Scale | Burst QPS | Architecture Changes |
| :--- | :--- | :--- |
| **1x** | ~100k/5s | 4–8 Scheduler Partitions, single Postgres + read replica, Kafka 3-node cluster, shared worker pool. |
| **10x** | ~1M/5s | Shard Job DB & Time-Bucket Index by `(bucket_minute, shard_id)` across 32–64 shards. Separate Kafka topics by priority/tenant tier. |
| **100x** | ~10M/5s | Cell-based architecture (independent scheduler cells per 1M tenants); enforce mandatory jitter on free/standard tiers; push batching into Kafka. |
| **Multi-Region** | Global | **Active-Passive per Tenant/Job** (never active-active on the same job, or both regions will fire it!). Route tenant's jobs to home region; failover via DNS/lease handoff with RPO < 5 s via synchronous/semi-sync DB replication. |

---

## 8. Bottlenecks & Hot Spots

1. **Time-Bucket Hot Partition:** If all 500k midnight jobs share one partition key `2026-12-16T00:00`, one DB shard melts.
   - **Fix:** Always compound-shard the bucket key: `(bucket_minute, job_id % N)` where $N \ge 64$.
2. **Noisy Neighbor / Slow Webhook Workers:** One tenant's target endpoint hangs for 30s, exhausting all worker threads.
   - **Fix:** **Bulkhead isolation**—per-tenant concurrency caps, short connect/read timeouts, and separate worker pools for fast vs. slow/flaky tenants.

---

## 9. Handling Unexpected Traffic (Spikes, Storms & Degradation)

- **Midnight / DST Transition Storm:** Daylight Saving Time (DST) spring-forward skips an hour (`02:00` -> `03:00`), and fall-back repeats an hour (`01:00` twice).
  - **Defense:** Store all internal `next_run_at` timestamps in **UTC epoch**; evaluate cron expressions using IANA `tzdata` rules (skip non-existent local times or run once on repeated local times per documented policy).
- **Retry Storm:** A major downstream webhook provider goes down for 10 minutes; 500k failed jobs all schedule retries for `T + 60s`, creating a self-inflicted DDoS.
  - **Defense:** Exponential backoff + **full jitter** (`sleep = rand(0, min(cap, base * 2^attempt))`), plus a **circuit breaker per target domain** that pauses dispatching to a dead domain and parks jobs in a delayed backoff queue.
- **Degradation Ladder under 10x/100x Load:**
  1. Shed low-priority/free-tier cron jobs to delayed execution (+30–60s jitter).
  2. Enforce per-tenant rate limits at worker dispatch.
  3. Pause history-log writes to non-critical analytics while preserving core dispatch.

---

## 10. Failure Scenarios Table

| Failure | Impact | Detection | Automated Mitigation |
| :--- | :--- | :--- | :--- |
| **Scheduler partition crashes** | Jobs in its shards delayed | Lease TTL expires (e.g., 10s) | Peer acquires lease, loads 2-min bucket from DB, resumes within 10–15s. |
| **Worker crashes mid-execution** | Job status stays `RUNNING` | Visibility timeout / heartbeat expiry | Kafka consumer offset not committed (or visibility lease expires); another worker retries with same idempotency key. |
| **Clock skew on scheduler node** | Jobs fire early or late | NTP/Chrony drift > 100 ms alert | Fence node out of lease pool if clock drift exceeds threshold. |
| **Downstream target 503 storm** | Worker threads exhausted | Target error rate > 50% | Per-domain circuit breaker trips; jobs diverted to exponential backoff queue. |

---

## 11. Consistency & Correctness Choices

- **At-Least-Once Dispatch:** Guaranteed by persisting `next_run_at` *before* or *atomically with* acknowledging dispatch, and using Kafka `acks=all`.
- **Single-Run Cron Invariant:** When a cron job triggers at $T_1$, we compute $T_2$ and update `next_run_at = T_2` using an optimistic compare-and-swap (`WHERE next_run_at = T_1`) so a concurrent failover cannot schedule $T_2$ twice.

---

## 12. Security & Abuse Prevention

- **SSRF (Server-Side Request Forgery):** Users register webhook URLs like `http://169.254.169.254/latest/meta-data/`.
  - **Mitigation:** Resolve DNS at dispatch time, block RFC 1918 / link-local / loopback IPs, and route outbound webhooks through an isolated **egress proxy** with zero internal VPC access.
- **Tenant Quotas:** Cap max jobs per tenant, max cron frequency (e.g., no sub-second crons on shared tier), and max concurrent in-flight executions.

---

## 13. Observability & SLOs

- **SLOs:**
  - **Dispatch Delay (Schedule Lag):** `actual_dispatch_time - scheduled_time` p99 < 5 s.
  - **Durability:** 0 lost jobs (0% unexecuted non-cancelled jobs).
- **Key Alerts:** Schedule lag > 10 s, DLQ depth spike, lease-churn rate (indicates GC/network instability).

---

## 14. Cost & Efficiency

- **Idle Worker Waste:** Traffic is spiky (`:00` bursts vs quiet `:37`). Use **KEDA** on Kubernetes to autoscale worker pods based on Kafka consumer lag.
- **History Retention:** Move execution logs > 7 days from expensive SSD DBs to compressed Parquet in S3.

---

## 15. Trade-Offs & Alternatives

| Choice | Alternative | Why Chosen / Trade-Off |
| :--- | :--- | :--- |
| **Time-Bucketed DB + Timing Wheel** | Pure DB polling (`SELECT ...`) | Eliminates DB lock contention at 100k+ burst QPS; adds lease-management complexity. |
| **At-Least-Once + Idempotency Key** | Distributed 2PC across target | 2PC over arbitrary external HTTP webhooks is impossible; idempotency keys scale cleanly. |
| **Kafka + Workers** | Scheduler calls webhooks directly | Decouples time-keeping from slow network I/O; prevents slow targets from blocking the timing wheel. |

---

## 16. Curveball Follow-Up Questions

<details>
<summary>1. What happens if a recurring cron job takes longer to run than its interval (e.g., runs every 1m, takes 3m)?</summary>

- **Answer:** Support configurable **Overlap Policies** per job: (1) `SKIP` (default: do not start $T_2$ if $T_1$ is still `RUNNING`), (2) `QUEUE` (buffer $T_2$ up to `max_queued=1`), or (3) `ALLOW` (run concurrently). Check active execution state before dispatching.
</details>

<details>
<summary>2. How do you handle a scheduler outage that lasts 2 hours—do you fire 120 missed hourly/minute runs all at once?</summary>

- **Answer:** Define a **Misfire Policy** (`misfire_grace_seconds`). For catch-up critical jobs (e.g., daily billing), replay missed runs paced via a rate limiter. For heartbeats/polling, use `COLLAPSE_LATEST` (fire once for the latest missed slot and skip the other 119) to avoid a recovery thundering herd.
</details>

<details>
<summary>3. How do you cancel a job that was already pre-fetched into a scheduler's in-memory timing wheel?</summary>

- **Answer:** Maintain a lightweight **cancellation tombstone cache** (pushed via pub/sub or checked at dispatch) and verify `job.status == ACTIVE` before worker execution. Even if the timing wheel fires, the worker drops it in $O(1)$.
</details>

<details>
<summary>4. How do you support millions of dynamic one-off delayed jobs (e.g., "send reminder in 14 days")?</summary>

- **Answer:** Do **not** load 14-day-ahead jobs into RAM. Write them to the Time-Bucket Index (partitioned by day/hour/minute). The scheduler only pre-fetches the next 2–5 minutes into its in-memory timing wheel.
</details>

<details>
<summary>5. Why not just use Redis ZSET (`ZRANGEBYSCORE`) as the entire scheduler?</summary>

- **Answer:** Redis ZSET works well up to ~50k ops/s per shard, but lacks ACID durability if `AOF` isn't `fsync=always` (which kills throughput), and 10M jobs + metadata in RAM is costly. Using sharded SQL/KV for durable buckets + in-memory timing wheel for the next 2 minutes gives both durability and speed.
</details>

---

## 17. Strong vs Weak Interview Answer

| Aspect | Weak Answer | Strong Answer |
| :--- | :--- | :--- |
| **Scheduling Mechanism** | "A cron thread queries `SELECT * FROM jobs WHERE next_run <= NOW()`." | Partitioned time-bucket index + distributed leases with fencing tokens + in-memory hierarchical timing wheel. |
| **`:00` Cron Spike** | "Scale up more servers at midnight." | Deterministic/random cron jitter, pre-fetching, compound bucket sharding `(minute, job_id % N)`, and KEDA worker autoscaling. |
| **Correctness** | "Use distributed locks so it runs once." | Locks expire on GC pauses—pair **fencing tokens** with **at-least-once + idempotency keys**. |

---

## 18. Further Reading
- [Google SRE Book — Addressing Cascading Failures (Ch. 22)](https://sre.google/sre-book/addressing-cascading-failures/)
- [Kubernetes KEDA (Event-Driven Autoscaling)](https://keda.sh/)
- [PostgreSQL 18 Documentation](https://www.postgresql.org/)

---

**Navigation:** [Prev: Search Autocomplete & Typeahead](./08-search-autocomplete-and-typeahead.md) | [Module Index](./README.md) | [Next: Metrics Monitoring & Alerting (TSDB)](./10-metrics-monitoring-and-alerting-tsdb.md)
