# Redis & Valkey (Component Deep Dive)

> Single-threaded in-memory data-structure store delivering sub-millisecond reads/writes via an `epoll`/`kqueue` event loop, scaling horizontally across 16,384 Cluster hash slots—while requiring careful defense against `fork()` Copy-on-Write memory spikes, `KEYS *` stalls, and 100x hot-key storms.

| Metadata | Value |
| :--- | :--- |
| **Category** | Caching / In-Memory Data Store |
| **Level** | Intermediate |
| **Prerequisites** | [Caching Fundamentals](../03-caching/README.md), [Distributed Systems Theory](../04-distributed-systems-theory/README.md) |
| **Time to Read** | 25–35 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [What It Is & The Problem It Solves](#1-what-it-is--the-problem-it-solves)
2. [How It Works Inside](#2-how-it-works-inside)
3. [Key Configuration & Design Decisions](#3-key-configuration--design-decisions)
4. [Scaling Behaviour (Where It Scales & Where It Stops)](#4-scaling-behaviour-where-it-scales--where-it-stops)
5. [Failure Modes & How to Survive Them](#5-failure-modes--how-to-survive-them)
6. [Behaviour Under Traffic Spikes](#6-behaviour-under-traffic-spikes)
7. [Trade-Offs & Alternatives](#7-trade-offs--alternatives)
8. [When to Use (and When NOT to Use)](#8-when-to-use-and-when-not-to-use)
9. [Typical Technologies, Monitoring Signals & Cost Notes](#9-typical-technologies-monitoring-signals--cost-notes)
10. [Interview Questions](#10-interview-questions)
11. [Further Reading](#11-further-reading)

---

## 1. What It Is & The Problem It Solves

Disk-backed OLTP databases (PostgreSQL, MySQL) hit I/O and lock-contention walls when serving hundreds of thousands of ephemeral reads/sec (sessions, leaderboards, rate limiters, feature flags).

**Redis** and **Valkey** are in-memory, key-value **data-structure stores** that keep the entire working set in RAM and execute commands sequentially on a single main event-loop thread, achieving **sub-millisecond p99 latency** (`< 1 ms` same-DC) and **100k–1M+ ops/sec** per node.

- **Redis 8 (2025/2026):** Tri-licensed under **AGPLv3** (OSI-approved), **SSPLv1**, and **RSALv2**; bundles JSON, Time Series, probabilistic structures, and vector sets directly into core.
- **Valkey:** The **Linux Foundation BSD-3-Clause** open-source fork created after Redis's 2024 license change, maintaining wire-protocol (RESP2/RESP3) compatibility, multi-threaded I/O optimizations, and native `HOTKEYS` tracking in Valkey 9.2+.

---

## 2. How It Works Inside

```mermaid
flowchart LR
    C["Clients (RESP2/RESP3)"] -->|"TCP / Pipelining"| IO["Optional I/O Threads (Read/Write)"]
    IO -->|"Parsed Commands"| EL["Single Main Event Loop (epoll/kqueue)"]
    EL -->|"Atomic Execution"| Mem["In-Memory Dict + Data Structures"]
    EL -->|"Append"| AOF["AOF Buffer -> fsync"]
    Mem -->|"fork() CoW"| RDB["Background RDB Snapshot"]
    Mem -->|"Async Stream"| Rep["Replica Nodes"]
```

**Legend:** Network socket parsing/flushing can be offloaded to I/O threads (`io-threads`), while all command execution against `Mem` stays strictly single-threaded to avoid mutexes. Persistence (`RDB` / `AOF` rewrite) forks a child process that shares memory pages via OS Copy-on-Write (CoW).

### Core Mechanics
1. **Single-Threaded Event Loop:** Eliminates lock contention, race conditions, and context switches on data structures (Hashes, ZSets/skiplists, Lists, HyperLogLog, Streams). Every Lua script (`EVAL`) or `MULTI/EXEC` block runs atomically.
2. **RESP Protocol & Pipelining:** Clients can pipeline $N$ commands in a single TCP write, amortizing network RTT (`~500 us` same-DC) and reaching 500k–1M+ ops/sec on a single core.
3. **Persistence (`RDB` + `AOF`):**
   - **RDB:** Point-in-time binary snapshot via `fork()`. Fast restarts, potential data loss between snapshots.
   - **AOF (Append-Only File):** Logs every write command (`appendfsync everysec` loses at most ~1s of writes; `always` kills throughput via `fsync` per command).
4. **Cluster Sharding (16,384 Hash Slots):** Key space is partitioned via `CRC16(key) mod 16384`. Hash tags (`user:{123}:profile`) force related keys onto the same slot for multi-key operations (`MGET`, Lua). See [Distributed Cache Architecture](../03-caching/12-distributed-cache-architecture.md) for vnode/slot rebalancing trade-offs.

---

## 3. Key Configuration & Design Decisions

| Parameter / Choice | Recommended Production Setting | Why It Matters |
| :--- | :--- | :--- |
| **`maxmemory-policy`** | `allkeys-lru` or `allkeys-lfu` (cache); `noeviction` (durable queues/state) | Prevents OOM killer crashes when RAM fills; Redis 8 `allkeys-lfu` tunes 8-bit Morris counters via `lfu-log-factor` (default `10`) and `lfu-decay-time` (default `1` min) to protect hot keys from scan pollution. See [Eviction Policies](../03-caching/05-eviction-policies.md). |
| **`io-threads`** | `4`–`8` (with `io-threads-do-reads yes`) | Parallelizes socket read/write parsing on multi-core NICs without locking data structures. |
| **`appendfsync`** | `everysec` (or disabled on pure caches) | Balances durability (~1s window) against disk `fsync` stalls. |
| **`client-output-buffer-limit`** | Explicit hard/soft caps on `pubsub` & `replica` | Prevents slow subscribers or lagging replicas from exhausting server RAM. |
| **Sentinel vs. Cluster** | **Sentinel** (`< 50 GB`, simple HA); **Cluster** (`> 50 GB` or write scaling) | Sentinel gives single-shard HA; Cluster shards writes across masters (3+ masters). |

### Sizing & Capacity Math (Worked Example)
Suppose we cache **100M user session objects** (average **200 B** payload + **~100 B** Redis key/dict/jemalloc overhead = **300 B/key**):
- **Raw data:** $100{,}000{,}000 \times 300\text{ B} = 27.9\text{ GiB}$.
- **Fragmentation headroom (1.3x):** $27.9 \times 1.3 \approx 36.3\text{ GiB}$.
- **Fork CoW headroom (2x peak if RDB/AOF rewrite runs under heavy writes):** Target **50% max memory utilization** per node $\rightarrow$ ~**73 GiB** total primary RAM across the cluster.
- **Cluster layout:** 3 primary shards $\times$ 32 GiB RAM (96 GiB total primary RAM, ~38% utilized) + 3 replicas = **6 nodes** (24–32 GiB usable per shard, leaving generous CoW headroom).

---

## 4. Scaling Behaviour (Where It Scales & Where It Stops)

- **Read Scaling:** Scales linearly by adding **read replicas** (with `READONLY` on Cluster) or sharding across **Redis Cluster** masters (up to ~1,000 nodes before gossip bus overhead dominates).
- **Write Scaling:** A single primary caps at ~100k–250k non-pipelined ops/sec (or ~1M pipelined). Sharding via Cluster scales writes linearly across primaries *unless* traffic skews onto one slot.
- **Where It Stops:**
  1. **Single hot key:** One key lives on exactly **one** hash slot on **one** primary; adding 50 shards does not help a viral key.
  2. **Multi-key ops across slots:** `MGET`/`SUNION` across different slots fails in Cluster unless hash-tagged `{...}`, and heavy hash-tagging breaks uniform distribution.
  3. **RAM cost:** Storing multi-terabyte cold datasets in DRAM is 20x–50x more expensive than NVMe-backed stores.

---

## 5. Failure Modes & How to Survive Them

| Failure Mode | Mechanism | Mitigation |
| :--- | :--- | :--- |
| **`fork()` CoW OOM / Latency Spike** | During `BGSAVE` or AOF rewrite, heavy writes dirty memory pages, doubling RAM usage and triggering Linux OOM killer or swap. | Keep RAM utilization $\le 50\%\text{–}60\%$ if persistence is enabled; disable Transparent Huge Pages (THP); run backups on replicas. |
| **Main-Thread Stall (`KEYS *`, huge `DEL`)** | An $O(N)$ command blocks the single event loop for seconds, causing health-check timeouts and false failovers. | Disable `KEYS`/`FLUSHALL` via `rename-command` or ACLs; use `SCAN` and `UNLINK` (async free). |
| **Replication Buffer Overflow** | A slow replica or network blip fills `client-output-buffer-limit replica`, forcing full `PSYNC` resync loops. | Size `repl-backlog-size` (e.g., 512 MB–2 GB) to survive brief partitions without full RDB resync. |
| **Split-Brain / Stale Writes** | Old primary accepts writes during a network partition before realizing it lost quorum. | Set `min-replicas-to-write 1` and `min-replicas-max-lag 10` (trades availability on partition for bounded data loss). |

---

## 6. Behaviour Under Traffic Spikes

- **10x Load (Uniform):** If CPU is `< 50%` and network NIC isn't saturated, latency stays `< 1–2 ms`. Enabling pipelining and `io-threads` absorbs the burst smoothly.
- **100x Hot-Key / Viral Spike:**
  - **Symptom:** One primary shard hits 100% CPU on one core; p99 jumps from `0.5 ms` to `500 ms+`; clients time out and **retry**, creating a **retry storm** that knocks out the shard.
  - **Defense:**
    1. **L1 In-Process Cache:** Cache the top 0.1% hot keys inside application memory for 1–5s (cuts Redis QPS by 100x for viral keys), using `CLIENT TRACKING` (RESP3 server-assisted invalidation or `BCAST` prefix mode) or Pub/Sub to bound staleness.
    2. **Key Salting / Sharding:** Replicate hot keys as `hot:item#0` .. `hot:item#9` across 10 slots and read randomly.
    3. **Cache Stampede (Thundering Herd) Protection:** Use **singleflight** / distributed lock or **probabilistic early expiration** so only 1 request rebuilds an expired key against the DB.
- **Connection Storm:** 10k Lambda/pod cold starts opening TCP+TLS connections simultaneously can exhaust `maxclients` (default 10,000) or burn CPU on TLS handshakes. Mitigate with connection pooling, `tcp-backlog`, and client-side jittered reconnects.

---

## 7. Trade-Offs & Alternatives

| Dimension | Redis / Valkey | Memcached | Dragonfly / KeyDB |
| :--- | :--- | :--- | :--- |
| **Threading** | Single main loop (+ I/O threads) | Multi-threaded slab engine | Shared-nothing multi-threaded |
| **Data Structures** | Rich (Hashes, ZSets, Streams, JSON, Vector) | Strings/bytes only | Redis-compatible |
| **Persistence & HA** | RDB, AOF, Replication, Cluster | None (pure ephemeral cache) | Snapshot + replication |
| **Best At** | Versatility, atomic ops, leaderboards, rate limits | Pure high-core-count KV caching | Multi-core vertical scaling |

---

## 8. When to Use (and When NOT to Use)

- **Use Redis/Valkey when:** You need sub-millisecond reads/writes, atomic counters/rate limiters, sorted-set leaderboards, distributed locks (with fencing tokens), pub/sub, or ephemeral session/cache storage.
- **Do NOT use Redis/Valkey as:**
  - Your **primary system of record** for financial/transactional data requiring strict ACID durability (`everysec` can lose 1s of writes).
  - A multi-terabyte cold store (use NVMe-backed Cassandra/ScyllaDB/DynamoDB or PostgreSQL).
  - A durable long-retention event log (use Apache Kafka).

---

## 9. Typical Technologies, Monitoring Signals & Cost Notes

- **Ecosystem:** Redis 8, Valkey 9.2+, AWS ElastiCache (Redis/Valkey), GCP Memorystore, Upstash (serverless).
- **Golden Monitoring Signals:**
  - `used_memory / maxmemory` (alert `> 75%` if persistence/CoW enabled).
  - `instantaneous_ops_per_sec` & **command latency** (`latency-monitor-threshold 10`).
  - `evicted_keys` & `keyspace_hits / (hits + misses)` (cache hit ratio).
  - **Hot-key detection:** Valkey 9.2+ native `HOTKEYS` / `HOTKEYS GET`, or Redis 8 `OBJECT FREQ` / `redis-cli --hotkeys` under LFU.
  - `connected_clients` & `blocked_clients` (watching for `BLPOP` or connection leaks).
  - `rdb_last_bgsave_status` and `latest_fork_usec` (fork pause duration).
- **Cost Notes:** RAM is the dominant cost (~$5–$10/GB/month in managed cloud). Use `HASH` encoding (`listpack`) for small objects, set TTLs on every cache key, and compress large values (`> 1 KB`) client-side with LZ4/Zstd.

---

## 10. Interview Questions

<details>
<summary>1. Why is Redis single-threaded for command execution, and when does that become a bottleneck?</summary>

Executing commands on a single `epoll` event loop avoids mutexes, lock contention, and cache-line bouncing across CPU cores, keeping simple operations in the tens of microseconds. It becomes a bottleneck when: (a) a single node exceeds ~100k–250k non-pipelined ops/sec or saturates one CPU core, (b) someone runs $O(N)$ commands (`KEYS *`, huge `LRANGE`, `SMEMBERS` on 1M-element sets), or (c) large values (`> 100 KB`) saturate network serialization—though `io-threads` mitigates (c).
</details>

<details>
<summary>2. A Redis primary with 64 GB RAM (50 GB used) suddenly gets OOM-killed during a traffic spike even though maxmemory is 55 GB. Why?</summary>

Likely **Copy-on-Write (CoW) during `BGSAVE` or AOF rewrite**. When Redis calls `fork()`, the child shares pages with the parent. Under a heavy write spike, the parent modifies memory pages, forcing the OS kernel to copy each modified 4 KB page (or 2 MB page if Transparent Huge Pages is enabled!). Total physical RAM can spike toward `2x` (`100 GB`), exceeding host RAM and triggering the Linux OOM killer. Fix: keep `maxmemory <= 50%` of host RAM, disable THP, or run persistence on replicas.
</details>

<details>
<summary>3. How does Redis Cluster handle a 100x hot-key spike on `celebrity:123` if you add 10 more cluster nodes?</summary>

Adding nodes **does not help at all**. `CRC16("celebrity:123") % 16384` maps to one specific hash slot owned by one primary shard. All 100x reads/writes still hit that single core. You must either: (1) add an **L1 in-process cache** on app servers with a short TTL (1–5s), (2) replicate the key across $K$ salted keys (`celebrity:123#0..9`) for reads, or (3) route reads to read replicas (`READONLY`) if eventual consistency is acceptable.
</details>

<details>
<summary>4. How do you prevent a cache stampede (thundering herd) when a popular Redis key expires?</summary>

Combine three techniques: (1) **Request coalescing (singleflight)** in the app tier so only one thread per process queries the DB on a miss; (2) **Probabilistic early expiration (XFetch)** where requests refresh the key slightly *before* TTL expires with probability increasing as TTL approaches 0; (3) **Stale-while-revalidate** (serve slightly stale cached data while an async worker refreshes it).
</details>

<details>
<summary>5. Redis vs. Valkey in 2026: how do you choose between them?</summary>

Both speak RESP2/RESP3 and share the core architecture. **Valkey** (Linux Foundation, BSD-3-Clause) is the default choice for teams and cloud providers requiring permissive OSI open-source licensing without AGPLv3/SSPLv1/RSALv2 obligations. **Redis 8** (tri-licensed AGPLv3/SSPLv1/RSALv2) is attractive if you want bundled first-party modules (JSON, Time Series, vector sets) under AGPLv3 or commercial support from Redis Inc.
</details>

---

## 11. Further Reading
- [Redis Documentation](https://redis.io/docs/)
- [Valkey Documentation](https://valkey.io/docs/)
- [Redis Latency Problems & Diagnostics](https://redis.io/docs/latest/operate/oss_and_stack/management/optimization/latency/)
- [Caching Fundamentals](../03-caching/README.md)
- [Eviction Policies (`maxmemory-policy`, LFU Tuning)](../03-caching/05-eviction-policies.md)
- [Distributed Cache Architecture (Hash Slots & Sharding)](../03-caching/12-distributed-cache-architecture.md)

---

**Navigation:** [Prev: 01 HAProxy & L4 Load Balancing](./01-haproxy-and-l4-load-balancing.md) | [Module Index](./README.md) | [Next: 03 Memcached](./03-memcached.md)
