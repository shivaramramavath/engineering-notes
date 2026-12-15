# Priority Queues & Delayed/Scheduled Jobs (System Design Pattern)

> Separate urgent traffic from bulk backlogs using multi-tier queues with Weighted Fair Queuing (preventing starvation) and execute future-dated jobs at scale via time-bucketed queues or hierarchical timing wheels.

| Metadata | Value |
| :--- | :--- |
| **Category** | Messaging & Traffic Management |
| **Level** | Intermediate |
| **Prerequisites** | [01. Message Queues vs. Event Logs](./01-message-queues-vs-event-logs.md), [06. Dead-Letter Queues & Poison Pills](./06-dead-letter-queues-and-poison-pills.md) |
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
In a single FIFO queue, all jobs share the same fate:
1. **Priority inversion / Head-of-line blocking:** A customer triggers a bulk CSV export of 500,000 emails (`P2` low priority), and suddenly 2FA password-reset OTPs (`P0` critical) sit behind 500,000 emails for 20 minutes.
2. **Delayed / future execution:** Systems need to run jobs *in the future*—payment retries in 15 minutes, trial expiration in 14 days, or webhook exponential backoff. Naive `SELECT * FROM jobs WHERE run_at <= NOW()` polling hammers DB indexes at high QPS, while Kafka topics have no native arbitrary-delay index.

## 2. Forces & Constraints
- **Starvation under strict priority:** If workers *always* drain `P0` before touching `P1`/`P2`, a 10x spike in `P0` (or a noisy tenant abusing `P0`) causes **100% starvation** of `P1` and `P2`.
- **Memory vs. Disk for delayed jobs:** Holding 50 million future jobs in an in-memory Redis `ZSET` risks OOM; holding them on disk requires efficient time-bucketed scanning so due jobs move to ready queues on time.
- **Noisy-neighbor fairness:** One tenant flooding `P1` should not starve other tenants' `P1` jobs (**fair queuing / tenant sharding**).

## 3. The Pattern & Diagram
Combine **Multi-Tier Priority Queues with Weighted Fair Queuing (WFQ)** and a **Delay Scheduler (Time-Bucketed Store / Redis ZSET / Timing Wheel)** that promotes due jobs into the appropriate priority ready-queue.

```mermaid
flowchart LR
    P["Producers"] -->|"Immediate (P0/P1/P2)"| PQ["Priority Ready Queues"]
    P -->|"Delayed (run_at > now)"| DS["Delay Store (ZSET / Timing Wheel / DB)"]
    DS -->|"Timer Poll / Promote Due"| PQ
    PQ -->|"P0 (70%)"| WFQ["WFQ / Reserved Worker Pool"]
    PQ -->|"P1 (20%)"| WFQ
    PQ -->|"P2 (10%)"| WFQ
    WFQ --> WK["Stateless Workers"]
```
*Legend: Delayed jobs sit in a time-indexed Delay Store until `run_at <= now`, then move into priority-tiered ready queues; workers pull using Weighted Fair Queuing (70/20/10) to prevent starvation.*

## 4. Step-by-Step Flow
1. **Enqueue:**
   - Immediate jobs push directly to `queue:p0` (OTP/checkout), `queue:p1` (standard notifications), or `queue:p2` (bulk exports/analytics).
   - Delayed jobs write to a time-indexed Delay Store (`ZADD delayed_jobs <execute_at_ts> <job_id>` in Redis, or time-partitioned DB/Kafka delay topics).
2. **Promotion (Delay -> Ready):** A lightweight scheduler (using Redis `ZRANGEBYSCORE` / Lua atomic pop, or a **Hierarchical Timing Wheel** in memory) moves due jobs (`score <= now`) into `queue:p0`/`p1`/`p2`.
3. **Weighted Fair Dispatch (WFQ):** Workers either:
   - Run **weighted randomized/round-robin polling** (e.g., 70% `P0`, 20% `P1`, 10% `P2`, **work-conserving** so unused `P0` slots immediately serve `P1`/`P2`), or
   - Maintain **dedicated worker pools** per tier with autoscaling (KEDA scaling `P0` pods aggressively, `P2` pods on spot instances).

## 5. Worked Simulation / Numbers & Behaviour Under Traffic Spikes
**Scenario (simulation, illustrative):** Total worker pool capacity $= \mathbf{10{,}000\text{ jobs/s}}$. Steady-state arrival rates: `P0` $= 2{,}000/s$, `P1` $= 3{,}000/s$, `P2` $= 5{,}000/s$ ($100\%$ balanced at 1x). Now suppose `P0` spikes **6x** to **$12{,}000\text{ jobs/s}$ for $60\text{ s}$** (total arrival $= 20{,}000\text{ jobs/s}$, $2\times$ capacity):

| Scheduling Policy | `P0` Served / Lag (60s) | `P1` Served / Lag (60s) | `P2` Served / Lag (60s) | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| **Strict Priority** (`P0 > P1 > P2`) | $10{,}000/\text{s}$ / $120{,}000$ lag | **$0/\text{s}$** / $180{,}000$ lag | **$0/\text{s}$** / $300{,}000$ lag | **100% starvation** of `P1` & `P2` |
| **WFQ (70% / 20% / 10%)** | $7{,}000/\text{s}$ / $300{,}000$ lag | **$2{,}000/\text{s}$** / $60{,}000$ lag | **$1{,}000/\text{s}$** / $240{,}000$ lag | Graceful degradation; zero starvation |

**Delayed Job Memory Sizing (simulation, illustrative):**
- Storing **$10{,}000{,}000$** delayed jobs at $128\text{ B}$ payload/ID each:
  - Raw payload size: $10{,}000{,}000 \times 128\text{ B} = \mathbf{1.19\text{ GiB}}$.
  - Redis `ZSET` (skiplist + hash table overhead $\approx 200\text{ B/entry}$): $10{,}000{,}000 \times 200\text{ B} \approx \mathbf{1.86\text{ GiB}}$ RAM (fits on one node, but **100M** jobs = $18.6\text{ GiB}$, requiring sharding across Redis Cluster or offloading long-horizon jobs $>1\text{ hr}$ to DB/S3).

**Behaviour across 1x -> 10x -> 100x:**
- **1x ($10\text{k jobs/s}$):** Single Redis `ZSET` + WFQ worker pool delivers sub-10ms `P0` latency.
- **10x ($100\text{k jobs/s}$):** Single Redis `ZSET` (`O(log N)` per `ZADD`/`ZREM` on a single thread) saturates ~100k–150k ops/s. **Mitigation:** Shard delay queues across $N$ Redis keys (`delayed:{0..31}`) or use **fixed-bucket delay topics** in Kafka (e.g., `delay-1m`, `delay-5m`, `delay-1h`) which stream sequentially at millions of msg/s with $O(1)$ append!
- **100x ($1\text{M jobs/s}$):** In-memory delay stores cannot hold 100M+ jobs economically. Architecture adapts to **Two-Tier Delay Storage**: short-term ($<15\text{ min}$) in sharded **Timing Wheels / Redis Cluster**, long-term ($>15\text{ min}$) in **time-partitioned DB/object storage** promoted in 5-minute lookahead batches.

## 6. Where It Breaks
- **Single-queue priority trap (Kafka):** Kafka partitions are strictly FIFO—you *cannot* have a single Kafka partition act as a priority queue! Implementing priority in Kafka requires **separate topics** (`jobs-p0`, `jobs-p1`, `jobs-p2`), not message headers.
- **Timestamp thundering herd:** Millions of delayed jobs scheduled for the exact same second (`00:00:00`) overwhelm the promotion loop and workers. **Fix:** Add random jitter + cap max promoted jobs per tick.
- **Clock skew in distributed schedulers:** Multiple scheduler nodes with drifted clocks promote jobs early or contend on the same `ZSET`. **Fix:** Use Redis server `TIME` inside Lua scripts or lease-based partition ownership.

## 7. Variants & Combining with Other Patterns
- **Kafka Fixed-Bucket Delay Topics:** Instead of arbitrary-second delays, support discrete tiers (`delay-10s`, `delay-1m`, `delay-10m`, `delay-1h`). Consumers pause/sleep until `msg.timestamp + delay <= now`, preserving sequential disk I/O at massive scale.
- **Aging / Priority Boost:** Prevent indefinite `P2` starvation by automatically promoting jobs that have waited $> T_{\max}$ into `P1`.
- **Per-Tenant Fair Queuing (Shuffle Sharding):** Route each tenant to a virtual queue or hash `tenant_id` across sub-queues so one tenant's 100x spike cannot degrade other tenants in the same priority tier.

## 8. Real-World Examples (DOCUMENTED / INFERRED)
- **DOCUMENTED — Kafka / Uber / LinkedIn Retry & Delay Topics:** Large-scale Kafka deployments avoid per-message priority inside a topic and instead use tiered retry/delay topics (e.g., `retry-1m`, `retry-10m`, `dlq`) so consumers read sequentially without random seeks ([Uber Engineering Blog — Reliable Reprocessing](https://www.uber.com/blog/)).
- **DOCUMENTED — BullMQ / Sidekiq / Celery (Redis-backed Job Queues):** Widely used job queues implement priority queues via multiple Redis lists (`BLPOP p0 p1 p2` or weighted polling) and delayed jobs via Redis `ZSET`s (`ZADD` scored by Unix timestamp) promoted atomically via Lua scripts ([Redis Documentation](https://redis.io/docs/)).

## 9. Interview Questions

<details>
<summary>1. [Basic] Why can't you implement a priority queue inside a single Apache Kafka partition?</summary>

- **Concise Answer:** A Kafka partition is a strictly append-only FIFO log where consumers read sequentially by offset; there is no way to jump ahead to a `P0` message appended after 100,000 `P2` messages.
- **Go Deeper:** Instead, create separate topics per priority (`events-p0`, `events-p1`, `events-p2`) and have consumers poll with weighted fair allocation or run dedicated consumer groups per tier.
- **Common Trap:** Trying to sort messages in consumer memory—which only works *after* reading through the 100,000 `P2` backlog first!
</details>

<details>
<summary>2. [Intermediate] How do you prevent `P2` (low-priority) jobs from starving completely during a sustained `P0` spike?</summary>

- **Concise Answer:** Replace strict priority (`always P0 first`) with **Weighted Fair Queuing (WFQ)** (e.g., 70% `P0`, 20% `P1`, 10% `P2` work-conserving) or **priority aging** (promoting `P2` jobs that wait longer than a threshold).
- **Go Deeper:** Dedicated worker pools per tier with min/max replica bounds (e.g., KEDA) also guarantee `P1`/`P2` always retain baseline capacity while `P0` scales elastically.
- **Common Trap:** Using `BLPOP queue:p0 queue:p1 queue:p2` in Redis—which is *strict* priority and will starve `p1`/`p2` to zero whenever `p0` is non-empty.
</details>

<details>
<summary>3. [Intermediate] Compare Redis `ZSET` vs. a PostgreSQL table vs. Kafka delay topics for scheduling 50 million delayed jobs.</summary>

- **Concise Answer:** Redis `ZSET` gives millisecond precision in $O(\log N)$ but costs ~$10\text{ GiB}$ RAM for 50M entries and hits single-thread limits if unsharded; Postgres handles 50M rows cheaply on disk (with `SKIP LOCKED` + partial index) up to ~10k jobs/s; Kafka fixed-bucket delay topics scale to millions/s on disk but only support discrete delay tiers (1m, 5m, 1h).
- **Go Deeper:** Hybrid two-tier design: keep jobs due $>15\text{ min}$ in Postgres/S3 (cheap disk), and a cron loader pre-loads the next 15 minutes into sharded Redis `ZSET`s or Timing Wheels (fast, accurate trigger).
- **Common Trap:** Putting 500M jobs due next year into an unsharded Redis `ZSET` and OOM-crashing Redis.
</details>

<details>
<summary>4. [Advanced] How does a Hierarchical Timing Wheel schedule millions of timers in $O(1)$ per tick instead of $O(\log N)$?</summary>

- **Concise Answer:** A Timing Wheel uses circular arrays of time buckets (like clock hands: seconds, minutes, hours). Inserting a timer hashes it into a bucket in $O(1)$, and advancing the clock pointer processes only the current bucket's linked list—avoiding heap/skiplist $O(\log N)$ rebalancing.
- **Go Deeper:** Apache Kafka's internal purgatory (for `acks` and delayed fetches) uses a Hierarchical Timing Wheel backed by `DelayQueue` so empty buckets are skipped without busy-polling.
- **Common Trap:** Using a flat 1-level timing wheel for 30-day delays (which would require $2.59\text{ million}$ buckets).
</details>

<details>
<summary>5. [Scenario] One enterprise tenant accidentally enqueues 2 million `P0` jobs in 10 seconds, blocking OTP logins for all other tenants. How do you isolate them?</summary>

- **Concise Answer:** Enforce **per-tenant rate limits / quotas** at ingestion (downgrading excess `P0` jobs to `P1`/`P2` or rejecting with `429`), and use **per-tenant fair queuing / shuffle sharding** so one tenant's backlog cannot monopolize shared `P0` workers.
- **Go Deeper:** Never let external clients directly set `P0` without server-side validation and token-bucket enforcement.
- **Common Trap:** Having a single global `P0` queue with no per-tenant admission control.
</details>

## 10. Further Reading
- [Redis Documentation — Sorted Sets (`ZSET`)](https://redis.io/docs/latest/develop/data-types/sorted-sets/)
- [Confluent — Hierarchical Timing Wheels in Kafka](https://www.confluent.io/blog/apache-kafka-purgatory-hierarchical-timing-wheels/)
- [Google SRE Book — Handling Overload & Prioritized Load Shedding](https://sre.google/sre-book/handling-overload/)

---

**Navigation:** [Prev: 12. Long-Running Workflows (Temporal)](./12-long-running-workflows-temporal.md) | [Module Index](./README.md) | [Next: 06. Scalability & Patterns](../06-scalability-and-patterns/README.md)
