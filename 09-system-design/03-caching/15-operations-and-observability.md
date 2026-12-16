# Caching Operations and Observability

> What metrics to watch, how to detect hot keys and fragmentation before an outage, how to size cache clusters, and how to survive a cold cache under 10x–100x load.

| Metadata | Value |
| :--- | :--- |
| **Category** | Caching & Reliability |
| **Level** | Intermediate -> Advanced |
| **Prerequisites** | [Hot Keys & Big Keys](./10-hot-keys-and-big-keys.md), [Distributed Cache Architecture](./12-distributed-cache-architecture.md) |
| **Time to Read** | 25–30 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [What It Is & Why It Exists](#1-what-it-is--why-it-exists)
2. [Intuition & Mental Model](#2-intuition--mental-model)
3. [How It Works Inside](#3-how-it-works-inside)
4. [Worked Math / Estimation / Simulation](#4-worked-math--estimation--simulation)
5. [Scaling Behaviour (1x -> 10x -> 100x)](#5-scaling-behaviour-1x---10x---100x)
6. [Failure Modes & Traffic Spike Behaviour](#6-failure-modes--traffic-spike-behaviour)
7. [Trade-Offs & Alternatives](#7-trade-offs--alternatives)
8. [When to Use (and When NOT to Use)](#8-when-to-use-and-when-not-to-use)
9. [Interview Questions](#9-interview-questions)
10. [Further Reading](#10-further-reading)

---

## 1. What It Is & Why It Exists

A cache fails silently long before it crashes. A hit-ratio drop from `99%` to `90%` looks like a modest 9-point dip on a dashboard—yet it multiplies database load by **10x**. **Caching observability** tracks the health of both the cache tier (memory, evictions, latency, hot keys) and the downstream protection boundary (miss rate, origin QPS, circuit-breaker state).

---

## 2. Intuition & Mental Model

Always monitor **miss rate (`1 - hit_ratio`)**, not hit ratio:
- `99%` hit = `1%` miss.
- `98%` hit = `2%` miss (**2x** database load!).
- `90%` hit = `10%` miss (**10x** database load!).

If your database is sized for `1%` misses, a "healthy-looking" `90%` hit ratio is already an outage.

---

## 3. How It Works Inside

```mermaid
flowchart LR
    App[App Pods] -->|Metrics + Traces| Prom[Metrics / Alerts]
    App -->|CB + Timeout| Redis[Cache Cluster]
    Redis -->|INFO / HOTKEYS| Prom
    App -->|Fail-Open + Rate Limit| DB[(Database)]
```

*Legend: Observe both client-side (CB state, miss latency, per-prefix hit ratio) and server-side (evictions, RSS fragmentation, hot keys) signals.*

### 3.1 Core Metrics & Alerting Thresholds

| Metric | What It Measures | Warning / Page Threshold |
| :--- | :--- | :--- |
| **Miss Ratio (per key-prefix)** | `misses / (hits + misses)` | Page if miss ratio doubles baseline or approaches DB saturation |
| **Evictions (`evicted_keys/s`)** | Keys dropped due to `maxmemory` | Alert on any sustained `> 0` for `allkeys-*` if working set should fit |
| **Cache Latency (`p99` / `p999`)** | Network + single-thread queue + slow commands | Warn `> 2 ms`, Page `> 5–10 ms` (check `SLOWLOG` for `KEYS`/`SMEMBERS`/big keys) |
| **Memory & Fragmentation** | `used_memory / maxmemory` & `mem_fragmentation_ratio` | Warn `used_memory > 75%` (leave COW headroom); Page if frag `> 1.5` or `< 1.0` (swap!) |
| **Connections & Rejections** | `connected_clients`, `rejected_connections` | Alert on `rejected_connections > 0` or sudden connection churn |
| **Key-Count & TTL Distribution** | Keys with `TTL = -1` (no expiry) or clustered expiries | Alert if `no-TTL` keys grow unexpectedly or TTLs align on `:00` |

### 3.2 Hot-Key Detection
- **Valkey 9.2+:** Native `HOTKEYS` / `HOTKEYS GET` command identifies top-accessed keys with minimal overhead (`valkey.io`).
- **Redis:** `redis-cli --hotkeys` (when using LFU `maxmemory-policy`) or `MONITOR` sampling in short bursts (never leave `MONITOR` running in prod—it cuts throughput significantly).
- **Client-Side:** Maintain a lightweight Count-Min Sketch or sampled top-K counter inside the app/proxy to catch hot keys *before* they hit Redis.

### 3.3 Fail-Open vs Fail-Closed & Circuit Breakers
- **Circuit Breaker Around Cache:** Wrap Redis calls in tight timeouts (`5–20 ms` for `GET`, never seconds) and a circuit breaker (e.g., open for `10 s` if `> 50%` errors/timeouts in `5 s`). This prevents slow/hung cache sockets from exhausting app thread pools or event-loop callbacks.
- **Fail-Open (Most Read Caches):** Bypass cache and query DB—**only safe if paired with a DB rate limiter / concurrency bulkhead**, otherwise the DB collapses immediately.
- **Fail-Closed (Rate Limiters / Auth / L2-Only Protections):** Return `429`/`503` or fall back to a strict local token bucket rather than letting unthrottled traffic hit the DB.

### 3.4 Cold-Cache Load-Test & Game-Day Plan
1. **Pre-test:** Measure steady-state DB QPS and headroom (`dbCapacity - steadyDbQps`).
2. **Game-day drill:** Flush a staging/canary shard (or simulate `0%` hit rate via dark-launch key prefix) under `1x` and `2x` synthetic traffic.
3. **Verify:** Single-flight coalescing caps per-key DB calls to `1` per pod; DB connection pool + bulkhead sheds excess load with `503` rather than timing out; cache warms smoothly without OOM or `BGSAVE` COW spikes.

---

## 4. Worked Math / Estimation / Simulation

Verified in `E:\Learning\sdc-scratch\verify_batch4.mjs` on **Node.js `v24.11.1`**:

### 4.1 Hit-Ratio Drop & Spike DB Load
Assume steady-state total traffic = **`100,000 RPS`**, DB max sustainable capacity = **`5,000 QPS`**:
- **Baseline (`99%` hit ratio):** DB receives `100,000 * 0.01 = 1,000 QPS` (20% of DB capacity — healthy).
- **Hit ratio drops `99% -> 90%` (1x traffic):** DB receives `100,000 * 0.10 = 10,000 QPS` (**2x DB capacity -> outage**).
- **10x traffic spike (`1,000,000 RPS`) at `99%` hit:** DB receives `10,000 QPS` (2x DB capacity; requires single-flight + read replicas or stale-while-revalidate).
- **10x traffic spike at `95%` hit:** DB receives `50,000 QPS` (**10x DB capacity**).
- **100x traffic spike (`10,000,000 RPS`) at `99%` hit:** DB receives `100,000 QPS` (**20x DB capacity** -> must absorb at L1/CDN).
- **Cold cache at 1x (`0%` hit):** DB receives `100,000 QPS` (**20x DB capacity** -> instant cascading failure without gradual warm-up / shedding).

### 4.2 Redis Memory Capacity Planning
For **`10,000,000` keys** (`24 B` key, `512 B` value, `~64 B` dict/jemalloc overhead = **`600 B/entry`**):
- **Raw dataset:** `10,000,000 * 600 B = 5.59 GiB`.
- **With 25% fragmentation/growth headroom + `2.0 GiB` replication/COW buffer:** **`8.98 GiB`** (`~9–10 GiB` usable RAM per shard/cluster, keeping `used_memory < 75%` of host RAM if RDB/AOF `fork()` is enabled).

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)

- **1x (Baseline):** Single-digit shard cluster; `p99 < 1 ms`; `used_memory` steady at `50–60%`.
- **10x Load:** Network bandwidth or single-shard CPU saturates first on hot keys. Read replicas + client L1 caching + sharding keep `p99 < 2 ms`.
- **100x Load:** Even Redis cluster bandwidth saturates on hot keys; **CDN + in-process L1** must absorb `90–99%` of reads before they ever reach Redis, while circuit breakers and load shedding protect the DB from miss amplification.

---

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Silent hit-ratio decay** | DB CPU climbs slowly until sudden collapse | New uncached feature or low `maxmemory` evicting hot keys | Alert on **miss QPS** and `evicted_keys/s`, not just hit % |
| **RDB/AOF `fork()` OOM** | Cache node killed by OOM killer during backup/resync | `used_memory > 60%` + heavy writes cause Linux COW to double RAM | Cap `maxmemory` at `50–70%` of RAM on persistence/replicated nodes |
| **Retry storm on cache timeout** | App threads blocked; DB + Redis both down | `2 s` Redis timeout + 3 retries = `6 s` stall per request | Set `10–20 ms` cache timeout, zero/jittered retries, fail-open + CB |
| **Cold-cache boot loop** | Newly scaled pods or flushed shard crash DB | 100% miss rate hits DB with full 1x/10x traffic | Pre-warm from snapshot/L2, enable single-flight, shed excess DB load |

---

## 7. Trade-Offs & Alternatives

| Option | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **Fail-Open + DB Bulkhead** | Preserves availability for cacheable reads during Redis outage | Requires strict DB load shedding to prevent DB collapse | Standard read-aside caches |
| **Fail-Closed + Degraded Default** | Guarantees DB never melts down | Returns partial/degraded responses or `503` on cache outage | Rate limiters, non-critical widgets, extreme spikes |
| **Client-Side L1 + CB** | Survives total L2 outage for hot keys | Brief staleness across pods | High-QPS read-heavy services |

---

## 8. When to Use (and When NOT to Use)

- **Always** deploy per-prefix hit/miss metrics, eviction alerts, `p99` latency tracking, and tight cache timeouts (`<= 20 ms`) in production.
- **Never** size a cache at `95%` RAM utilization if you rely on replication resyncs or `BGSAVE`, and never fail-open directly to an unprotected database.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why is monitoring "hit ratio" alone misleading?</summary>

- **Concise Answer:** Because DB load scales with the **miss ratio** (`1 - hit_ratio`). Dropping from `99%` to `95%` looks small, but it multiplies DB load by **5x**.
- **Go Deeper:** Aggregate hit ratio also hides a broken feature: a `99.9%` hit rate on static config can mask a `0%` hit rate on a new search endpoint. Always slice by key prefix.
- **Common Trap:** Setting a single global alert at `hit_ratio < 80%`.
</details>

<details>
<summary>2. [Intermediate] What happens if you fail-open around a failed Redis cluster under 10x traffic?</summary>

- **Concise Answer:** All `10x` traffic slams the database simultaneously, exhausting DB connections and causing a cascading outage.
- **Go Deeper:** Safe fail-open requires a **circuit breaker** on Redis (so app threads don't block waiting on dead sockets) paired with **single-flight**, **L1 stale fallback**, and a **DB concurrency bulkhead / load shedder**.
- **Common Trap:** Assuming "the DB is the source of truth, so falling back to it is always safe."
</details>

<details>
<summary>3. [Intermediate] Why should `maxmemory` leave 25–40% headroom on a Redis node?</summary>

- **Concise Answer:** For memory allocator fragmentation (`mem_fragmentation_ratio`), replication output buffers, and Linux Copy-on-Write (COW) memory during `BGSAVE` / `BGREWRITEAOF` / full resync forks.
- **Go Deeper:** Under heavy write load during a `fork()`, dirty memory pages are duplicated, potentially doubling RAM usage and triggering the Linux OOM killer.
- **Common Trap:** Setting `maxmemory` equal to 95% of physical host RAM.
</details>

<details>
<summary>4. [Advanced] How do you run a cold-cache game day safely in production?</summary>

- **Concise Answer:** Test first in staging with synthetic load, then in production use a **dark-launch key prefix** or **single-shard canary** with automated DB CPU/latency abort triggers.
- **Go Deeper:** Never run `FLUSHALL` in production. Instead, route 1% -> 5% -> 25% of traffic to a cold prefix while verifying single-flight coalescing, DB bulkhead rejection rates, and warm-up curves.
- **Common Trap:** Waiting for a real Redis failover to discover that your DB cannot survive a cold cache.
</details>

---

## 10. Further Reading
- [Redis Memory Optimization & `INFO` Metrics](https://redis.io/docs/latest/operate/oss_and_stack/management/optimization/memory-optimization/)
- [Valkey 9.2 Hot-Key Detection (`HOTKEYS`)](https://valkey.io/)
- [Google SRE Book — Handling Overload](https://sre.google/sre-book/handling-overload/)

---

**Navigation:** [Prev: HTTP & CDN Caching Essentials](./14-http-and-cdn-caching-essentials.md) | [Module Index](./README.md) | [Next: Caching Pitfalls & Anti-Patterns](./16-caching-pitfalls-and-anti-patterns.md)
