# Distributed Cache Service (Classic System Design Problem)

> Design a multi-tenant, horizontally scalable, in-memory distributed cache service (like Redis Cluster / Memcached) supporting sub-millisecond reads, consistent-hash sharding, hot-key mitigation, and thundering-herd protection.

| Metadata | Value |
| :--- | :--- |
| **Type** | Classic Design Problem |
| **Level** | Advanced |
| **Prerequisites** | [System Design Fundamentals](../../07-cs-fundamentals/system-design-fundamentals/README.md), [Project Patterns](../../06-project-patterns/README.md) |
| **Time to Read** | 30–35 minutes |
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
- **Core Operations:** `GET(key)`, `SET(key, value, ttl_s)`, `DELETE(key)`, plus optional `MGET(keys[])` and atomic `INCR(key)`.
- **Eviction:** Support LRU / LFU (e.g., W-TinyLFU) when memory reaches capacity, plus active + lazy TTL expiration.
- **Horizontal Scaling:** Add/remove cache nodes online with minimal key movement (`Consistent Hashing` / Hash Slots).
- **High Availability:** Automatic failover on node crash without dropping the cluster.

### Non-Functional Requirements
- **Latency:** p99 `< 1–2 ms` within the same datacenter/AZ.
- **Throughput:** 10M+ read QPS, 1M+ write QPS.
- **Availability:** `99.99%` (cache misses fall back to origin DB, so cache must *never* become a blocking SPOF).

---

## 2. Capacity Estimation (Worked Math)

### Assumptions (Illustrative)
- **Hot Working Set:** 20 TB total across tenants.
- **Average Item Size:** 1 KB (key + value + metadata) $\rightarrow$ **20B items**.
- **Read QPS:** 10M QPS; **Write QPS:** 1M QPS (10:1 read:write).
- **Hardware per Shard:** 128 GB RAM server (100 GB usable after OS + fragmentation headroom).

### Worked Math
- **Shard Count:**
  $$\frac{20\text{ TB}}{100\text{ GB/shard}} = 200\text{ primary shards}\text{ (400 nodes with 1x replication)}$$
- **Read Network Bandwidth:**
  $$10 \times 10^6\text{ req/s} \times 1\text{ KB} \times 8 = 80\text{ Gbps}\text{ (}\approx 81.9\text{ Gbps binary)}$$
  Across 200 shards, that is `50,000 QPS` and `~410 Mbps` per shard—well within a single modern NIC and event-loop core.
- **Consistent Hashing Simulation (illustrative):** Distributing 100,000 keys across 20 nodes:
  - **1 virtual node/server:** Coefficient of Variation ($\sigma / \mu$) = **115.3%** (terrible imbalance; one node gets 3x+ load).
  - **200 virtual nodes/server:** Coefficient of Variation = **5.0%** (near-uniform load distribution).

---

## 3. API Design

```text
# Binary / gRPC / RESP3 Protocol (Conceptual)
GET(key: bytes) -> (value: bytes | NOT_FOUND, version: u64)
SET(key: bytes, value: bytes, ttl_sec: u32) -> OK
DELETE(key: bytes) -> OK
MGET(keys: bytes[]) -> Map<bytes, bytes>
```

---

## 4. Data Model & Storage Choices

- **In-Memory Slab / Arena Allocator (Memcached-style) or Jemalloc (Redis-style):** Avoids OS `malloc` fragmentation over months of variable-sized keys.
- **Eviction Policy:** **W-TinyLFU** (Windowed TinyLFU) or **Sampled LFU** (Redis 8): tracks frequency in a compact 4-bit Count-Min Sketch so a single sequential scan doesn't evict genuinely hot keys (unlike naive LRU).
- **TTL Expiration:**
  1. **Lazy:** Check `now > expires_at` on `GET` and delete if expired.
  2. **Active:** Background timer samples 20 random keys per 100ms and evicts expired ones, preventing dead keys from leaking RAM.

---

## 5. High-Level Architecture & Request Flows

```mermaid
flowchart LR
    APP["App Servers (Smart Client + L1 Near-Cache)"] -->|"1. Hash(key) -> Shard"| PROXY["Optional Envoy / Twemproxy"]
    PROXY -->|"2. Route"| S1["Shard 1 Primary"]
    PROXY -->|"2. Route"| S2["Shard 2 Primary"]
    S1 -.->|"Async Repl"| R1["Shard 1 Replica"]
    S2 -.->|"Async Repl"| R2["Shard 2 Replica"]
    CTRL["Cluster Coordinator (Raft / Gossip)"] -->|"Topology / Slot Map"| APP
    CTRL -->|"Health & Failover"| S1
```

**Legend:**
- **Smart Client (or Proxy):** Maps `hash(key)` to the exact shard using a cached **Consistent Hash Ring** (200 vnodes/shard) or **16,384 Hash Slots** (Redis Cluster style), achieving 1-hop O(1) routing.
- **L1 Near-Cache:** Tiny in-process LRU (e.g., 5s TTL) on app servers absorbs ultra-hot keys before they ever hit the network.

---

## 6. Deep Dives (Hardest Parts)

### 6.1 Sharding: Consistent Hashing vs. Fixed Hash Slots
- **Consistent Hashing (with 200 vnodes):** Adding/removing a node only moves $1/N$ of keys. Great for stateless lookaside caches.
- **Fixed Hash Slots (e.g., 16,384 slots):** Each node owns a range of slots; slot-to-node map is tiny (2 KB) and synced via gossip/Raft. Easier to rebalance deterministically and migrate slot-by-slot without recomputing ring intervals. (See [Distributed Cache Architecture](../03-caching/12-distributed-cache-architecture.md).)

### 6.2 Cache Stampede & Breakdown Protection
Per [Cache Failure Modes Taxonomy](../03-caching/07-cache-failure-modes-taxonomy.md) and [Stampede and Breakdown Protection](../03-caching/08-stampede-and-breakdown-protection.md):
- **Stampede (Dogpile):** Many concurrent requests miss on the **same key** (after expiry or cold start) and query the origin simultaneously.
- **Breakdown:** A **single ultra-hot key** (`homepage_feed`) hits TTL `0` or is evicted under heavy traffic, causing instantaneous origin saturation.
- **Mitigation 1 — Request Coalescing (`singleflight`):** App servers (or cache proxy) coalesce concurrent in-flight misses for the same key into **1** origin DB query and fan out the result to all 50,000 waiters.
- **Mitigation 2 — Probabilistic Early Expiration (XFetch):** Recompute the key *before* TTL expires with probability proportional to remaining TTL and recompute time.
- **Mitigation 3 — Stale-While-Revalidate + Logical/Soft TTL:** Serve the slightly stale value immediately while 1 background worker refreshes it (or use lease/token locks).

### 6.3 Hot-Key Mitigation (1 Key = 1M QPS)
Consistent hashing spreads *different* keys evenly, but if **1 single key** (`celebrity_profile`) gets 1M QPS, it melts Shard 42's NIC/CPU.
- **Mitigation 1 — App-Side L1 Near-Cache:** Cache top hot keys in app RAM for 1–5 seconds (cuts Shard 42 QPS by 100x).
- **Mitigation 2 — Read Replicas + Key Salting:** Replicate hot keys across $K$ read replicas, or duplicate the key as `key#0 .. key#9` across 10 shards and have clients read a random salt.

---

## 7. The Scaling Path (1x -> 10x -> 100x -> Multi-Region)

- **1x (10M QPS, 20 TB):** 200 primary shards + 200 replicas; smart clients with 1-hop routing.
- **10x (100M QPS):** Enable **L1 Near-Cache** on app servers for hot keys + add read replicas per shard (`2–4` replicas/primary).
- **100x (1B QPS):** Regionalize caches completely. Each region/cell runs its own independent 200-shard cluster; cross-region cache reads are forbidden.
- **Multi-Region:** Use **Lookaside Cache per Region** + **CDC Invalidations** (Debezium/Kafka) broadcasting `DELETE(key)` to all regions when the primary DB mutates, rather than replicating 20 TB of cache writes over WAN.

---

## 8. Bottlenecks & Hot Spots

1. **Large Values ("Big Keys"):** A single 5 MB JSON blob in a 1 KB average cache causes NIC saturation and event-loop stalls (head-of-line blocking in single-threaded Redis). **Fix:** Enforce max value size (`1 MB`), compress values `> 2 KB` (LZ4/Zstd), or chunk large objects.
2. **Connection Fan-Out:** 5,000 app pods $\times$ 200 shards = 1,000,000 TCP connections. **Fix:** Use a lightweight **L7 cache proxy** (Envoy / Mcrouter / Twemproxy) per host/AZ to multiplex connections.

---

## 9. Handling Unexpected Traffic (Spikes, Storms & Degradation)

- **Cache Avalanche (Synchronized Expiry / Cold-Start / Cluster Outage):** When many distinct keys expire simultaneously (fixed TTLs) or a cache tier restarts empty, 10M QPS hits the origin DB and causes a cascading outage (see [Penetration and Avalanche Defences](../03-caching/09-penetration-and-avalanche-defences.md)).
  - **Defense:** Pre-warm new shards from a **replica snapshot** before shifting traffic; enforce **origin-DB circuit breakers + concurrency limits** on cache misses; use **jittered TTLs** (`base_ttl + random(0, 15%)`) so keys seeded together don't expire together.
- **Retry Storms:** Clients must use **very short timeouts (`5–10 ms`)** and **0–1 retries** on cache `GET`—if the cache is slow, failing fast to fallback/degraded mode is better than piling up retries.

---

## 10. Failure Scenarios Table

| Failure Scenario | Blast Radius | Detection | Automated Mitigation |
| :--- | :--- | :--- | :--- |
| **Primary Shard Crash** | 1/200 of keys (`0.5%`) | Coordinator heartbeat | Promote Replica to Primary in `< 2s`; clients refresh slot map; brief `0.5%` miss spike. |
| **Network Partition (Split-Brain)** | Stale writes on minority side | Quorum / Raft lease | Minority primary steps down (refuses writes) once lease expires; majority continues. |
| **Cache Penetration (Non-Existent Keys)** | 100% miss -> DB DDoS | High miss rate | Cache **negative results** (`NULL` sentinel with 30s TTL) + **Bloom Filter** in front of DB ([Penetration & Avalanche Defences](../03-caching/09-penetration-and-avalanche-defences.md)). |

---

## 11. Consistency & Correctness Choices

- **Lookaside Pattern (Cache-Aside):** App reads cache $\rightarrow$ on miss, reads DB $\rightarrow$ writes cache. On DB write: **update DB first, then `DELETE` cache key** (never `SET` after DB write in concurrent flows, as two concurrent writers can leave stale data).
- **Lease Tokens (Memcache `gets`/`cas` or `lease`):** Prevents stale `SET` from a slow miss-handler overwriting a newer `DELETE` invalidation.

---

## 12. Security & Abuse Prevention

- **Multi-Tenant Isolation:** Prefix keys by `tenant_id`, enforce per-tenant memory quotas / LFU namespaces so one tenant's bloat doesn't evict another's hot keys, and use TLS + mTLS/ACL auth between proxies and cache nodes.

---

## 13. Observability & SLOs

- **SLOs:** `GET` p99 `< 2 ms`, Hit Rate `> 95%`, Availability `99.99%`.
- **Key Metrics:** Hit/miss ratio per tenant, eviction rate, `curr_connections`, slab/memory fragmentation ratio, hot-key top-10 monitor, origin fallback QPS.

---

## 14. Cost & Efficiency

- **RAM is Expensive:** 20 TB RAM across 400 nodes is the primary cost.
- **Optimizations:** LZ4/Zstd compression on values `> 1 KB` saves 40–60% RAM; tiered **NVMe-backed cache** (SSD for warm tail, RAM for hot head) cuts memory cost by 3x–5x at `< 500 us` p99 NVMe latency.

---

## 15. Trade-Offs & Alternatives

| Decision | Chosen | Alternative | Trade-Off |
| :--- | :--- | :--- | :--- |
| **Invalidation** | `DELETE` on DB write + CDC | `SET` on DB write | Eliminates race-condition stale cache vs. 1 extra cache miss on next read. |
| **Hot Keys** | App L1 Near-Cache (5s TTL) | Scale primary shard vertically | Infinite read scaling & protects NIC vs. 5s staleness window for hot keys. |

---

## 16. Curveball Follow-Up Questions

<details>
<summary>1. Why does "Update DB, then SET cache" cause stale data under concurrency?</summary>

Thread A updates DB (`v1`), pauses. Thread B updates DB (`v2`) and sets cache (`v2`). Thread A wakes up and sets cache (`v1`). Cache now permanently holds `v1` while DB has `v2`! Using **DB update -> `DELETE(key)`** (plus Memcache-style **leases** or delayed double-delete) prevents this.

</details>

<details>
<summary>2. How do you defend against a "Cache Penetration" attack (querying millions of random non-existent user IDs)?</summary>

1. Cache **negative lookups** (`user_999999 -> __NULL__`, TTL `30–60s`).
2. Put a **Bloom Filter** (or Cuckoo Filter) of all valid IDs in memory at the API/cache layer—non-existent IDs are rejected in nanoseconds without touching the DB.

</details>

<details>
<summary>3. What happens during a rolling restart or node addition when 1/200th of the ring moves?</summary>

With Consistent Hashing, `1/201` of keys map to the new node and initially miss. To avoid a DB spike, use **warm-up / shadow-read**: route reads to the old owner while double-writing or asynchronously backfilling the new node for 5 minutes before cutting over.

</details>

<details>
<summary>4. Single-threaded event loop (Redis) vs. Multi-threaded (Memcached / Dragonfly / Valkey 8 I/O threads)?</summary>

Single-threaded Redis avoids mutex contention (`17–25 ns`) and makes complex data structures (`ZSET`, Lua) atomic, but saturates 1 CPU core at ~100k–150k ops/s. Multi-threaded I/O (Valkey 8 / Memcached) scales linearly across 32–64 cores for simple `GET/SET` workloads.

</details>

<details>
<summary>5. How do you detect a hot key in real time without adding overhead to every `GET`?</summary>

Sample 1% of requests into a lightweight **Space-Saving / Count-Min Sketch** inside the cache node or proxy (`redis-cli --hotkeys` style), emitting alerts when any single key exceeds 5% of a shard's QPS.

</details>

---

## 17. Strong vs Weak Interview Answer

- **Weak Answer:** *"Spin up a few Redis nodes, hash keys with `hash(key) % N`, and set a 1-hour TTL."* (Rehashing breaks on node change, no stampede/hot-key/penetration defense, no stale-write race handling.)
- **Strong Answer:** Proves **200-vnode Consistent Hashing** (`CV = 5.0%` vs `115.3%`), designs **L1 Near-Cache + Key Salting** for hot keys, **Singleflight + XFetch + Jittered TTL** for stampedes, **Bloom Filter + Negative Caching** for penetration, and **DB-first + `DELETE` + Leases** for consistency.

---

## 18. Further Reading
- Nishtala et al., *Scaling Memcache at Facebook* (NSDI 2013).
- [Cache Failure Modes Taxonomy](../03-caching/07-cache-failure-modes-taxonomy.md)
- [Stampede and Breakdown Protection](../03-caching/08-stampede-and-breakdown-protection.md)
- [Penetration and Avalanche Defences](../03-caching/09-penetration-and-avalanche-defences.md)
- [Distributed Cache Architecture](../03-caching/12-distributed-cache-architecture.md)
- [Google SRE Book — Handling Overload](https://sre.google/sre-book/handling-overload/)

---

**Navigation:** [Prev: Webhook Delivery & Retry System](./27-webhook-delivery-and-retry-system.md) | [Module Index](./README.md) | [Next: Multi-Tenant RAG & LLM Gateway](./29-multi-tenant-rag-and-llm-gateway.md)
