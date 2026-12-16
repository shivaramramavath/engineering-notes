# Distributed Cache Architecture

> Scaling a cache beyond a single machine's RAM and NIC requires partitioning keys across shards, surviving node loss without triggering database rebuild storms, and warming cold clusters safely.

| Metadata | Value |
| :--- | :--- |
| **Category** | Caching |
| **Level** | Advanced |
| **Prerequisites** | [01 — Cache Fundamentals](./00-why-where-and-what-to-cache.md), [11 — Local, Distributed & Multi-Level Caches](./11-local-distributed-and-multi-level-caches.md) |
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

A single Redis or Memcached node hits hard ceilings on **RAM** (typically 64–256 GiB practical limit per node before fork/snapshot pauses hurt), **CPU** (Redis's command execution is single-threaded), and **network bandwidth**.

A **distributed cache architecture** partitions the keyspace across $N$ independent shards and adds replication, routing, and operational guardrails so that losing a node or adding capacity does not collapse the backing database.

---

## 2. Intuition & Mental Model

If you shard keys using `hash(key) % N`, adding or removing a single node changes `N`, scrambling ~75–90% of all keys simultaneously—causing a catastrophic **rebuild storm** against the database.

**Consistent hashing** arranges nodes on a $0 \dots 2^{32}-1$ ring so each node owns only its segment of the ring; losing 1 of $N$ nodes moves only $\approx 1/N$ of the keys. **Redis Cluster** achieves the same bounded movement using **16,384 fixed hash slots** assigned to shards.

---

## 3. How It Works Inside

```mermaid
flowchart LR
    C["App Client\n(Slot/Ring Aware)"] -->|CRC16 mod 16384| S1["Shard 1 Primary\n(Slots 0..5460)"]
    C --> S2["Shard 2 Primary\n(Slots 5461..10922)"]
    C --> S3["Shard 3 Primary\n(Slots 10923..16383)"]
    S1 -.->|Async Repl| R1["Shard 1 Replica"]
    S2 -.->|Async Repl| R2["Shard 2 Replica"]
    S3 -.->|Async Repl| R3["Shard 3 Replica"]
```

*Legend: Sharded Redis Cluster with 16,384 hash slots and asynchronous per-shard replication.*

### 3.1 Consistent Hashing & Virtual Nodes (Vnodes)

- **Ring placement:** Hash each server's ID onto a 32-bit ring (`0` to `2^32 - 1`). To route `key`, hash `key` and walk clockwise to the first server.
- **Why Vnodes are mandatory:** With only 1 point per physical server on a ring, random hashing creates uneven key distribution (one node might own 45% of the ring) and losing one node dumps 100% of its traffic onto a single clockwise neighbor. Assigning **100–200 virtual nodes (vnodes)** per physical server spreads keys uniformly and distributes a failed node's load evenly across *all* surviving nodes.
- **Used by:** Memcached clients (`ketama`), Cassandra, Dynamo-style systems.

### 3.2 Redis Cluster: 16,384 Hash Slots

Instead of a continuous ring, Redis Cluster partitions the keyspace into **16,384 hash slots**:
- `slot = CRC16(key) % 16384`.
- **Hash Tags (`{...}`):** If a key contains `{user:42}:profile` and `{user:42}:prefs`, Redis hashes only `user:42`, guaranteeing both keys land on the same shard for multi-key operations (`MGET`, Lua scripts).
- **Routing:** Clients cache the `slot -> node` map. If a topology change occurs mid-flight, the node returns `-MOVED <slot> <host:port>` (update map) or `-ASK <slot> <host:port>` (temporary redirect during live slot migration).

### 3.3 Replication & Failover

- **Asynchronous Replication:** Every Redis/Valkey primary streams writes asynchronously to 1+ replicas.
  - *Trade-off:* High write throughput, **but** if a primary crashes before streaming recent writes, those writes are lost on failover.
- **Failover:** In Redis Cluster, primaries gossip via a cluster bus. When a majority of primaries mark Shard 1's primary `FAIL`, Shard 1's replica promotes itself to primary and takes over its hash slots within seconds.

### 3.4 Operational Hazards: Node Loss, Rebuild Storms, Rolling Restarts & Cold Start

- **Cache-Aside Under Node Loss (without replicas):** Losing 1 of 10 shards immediately drops 10% of the keyspace to misses, sending a 10% miss wave to the DB.
  - *Facebook Memcache Gutter Pool (DOCUMENTED — Nishtala et al., NSDI 2013):* Rather than letting missed keys hammer the DB or rehashing the whole ring, failed requests fall back to a small standby **gutter pool** of servers with short TTLs until the primary shard recovers.
- **Rolling Restarts:** Restarting all shards at once wipes the entire cache (**avalanche**). Always restart **one shard/replica at a time**, waiting for replica sync (`rdb`/`aof` + replication offset catch-up) before moving to the next.
- **Cold Start & Cache Warming:** A brand-new cluster has a 0% hit rate. Under live traffic, 100% of requests hit the DB.
  - *Mitigations:* Pre-warm top keys from an offline snapshot/log before shifting DNS/traffic, shift traffic gradually via **canary weights** (`1% -> 5% -> 25% -> 100%`), and pair with **single-flight** + **circuit breakers**.

### 3.5 Multi-Region Caches

- **Independent Regional Caches (most common):** Each region (`us-east`, `eu-west`) runs its own L2 cache in front of regional read replicas. Cross-region writes invalidate remote caches asynchronously via a global event bus (Kafka / SNS+SQS / DynamoDB Streams).
- **Active-Active / Global Datastore:** Managed offerings (e.g., ElastiCache Global Datastore, Redis Enterprise CRDTs) replicate cache writes across regions, trading higher cost and eventual consistency for warm standby during regional failover.

---

## 4. Worked Math / Estimation / Simulation

Verified on **Node.js `v24.11.1`** in `E:\Learning\sdc-scratch\verify_batch3.mjs` (**simulation, illustrative**):
- **Experiment:** Place `10,000` keys across `4` nodes (`n1..n4`), then remove `n4` (`4 -> 3` nodes).
  - **Modulo hashing (`hash(k) % N`):** **`75.23%`** of keys moved (`7,523` keys invalidated).
  - **Consistent hashing (`150` vnodes/node):** **`24.46%`** of keys moved (`2,446` keys invalidated, matching theoretical $1/4 = 25\%$).
- **Rebuild-storm impact:** At `100,000 QPS` with a `99%` steady-state hit rate (`1,000 QPS` to DB):
  - Losing 1 of 4 nodes under modulo hashing spikes DB load to `~75,230 QPS` (**75x DB spike**).
  - Under consistent hashing (or Redis Cluster slots without replicas), DB load spikes to `~25,000 QPS` (**25x DB spike**).
  - With **replicas + automatic failover** (or gutter pools), steady-state DB impact stays near `1,000 QPS` once failover completes in a few seconds.

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)

| Load Tier | Cluster Behaviour | Adaptation |
| :--- | :--- | :--- |
| **1x (Baseline)** | 3 shards + 3 replicas handle memory & QPS comfortably. | Standard Redis Cluster (`CRC16 % 16384`). |
| **10x (Working set or QPS grows 10x)** | Memory or single-shard CPU hits `70–80%`. | Online resharding: add shards and migrate hash slots incrementally (`ASK` redirects). |
| **100x (Flash crowd on skewed keys)** | Adding shards does **not** help if 100x traffic hits 1 hot key (all traffic still hits 1 shard!). | Combine sharding with **L1 local caches**, **read replicas** (for read-heavy keys), or **key salting/splitting**. |

---

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Rebuild Storm on Shard Loss** | DB CPU spikes 10x–50x after cache node crash | No replica or naive `hash % N` remapping invalidates massive keyspace | Use replicas + auto-failover, consistent hashing, or gutter pools |
| **Split-Brain Primary** | Stale writes accepted on partitioned old primary | Network partition isolates old primary before lease/quorum timeout | `min-replicas-to-write 1` + `min-replicas-max-lag 10` (trades availability for consistency) |
| **Hot Shard Despite Clustering** | 1 of 10 shards at 100% CPU, others at 5% | Single hot key or poor hash-tag `{tenant}` skew | Split hot keys, add L1 near cache, or remove overly broad `{hash_tags}` |
| **Cold Cluster Avalanche** | New region/cluster melts DB immediately on cutover | 0% hit ratio under 100% production traffic | Canary traffic ramp (`1% -> 10% -> 100%`) + pre-warming + single-flight |
| **Cross-Region Invalidation Lag** | Users in EU see stale writes from US for seconds | Async cross-region replication/event bus delay | Route user's writes & immediate reads to home region, or short TTLs |

---

## 7. Trade-Offs & Alternatives

| Option | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **Consistent Hashing (Client-Side)** | Simple servers (Memcached); zero cluster gossip | No built-in replication/failover; clients must agree on node list | Pure ephemeral cache where misses are cheap |
| **Redis Cluster (16,384 Slots)** | Built-in replication, failover, online resharding | Multi-key ops limited to same `{hash_tag}`; operational complexity | Production L2 caches needing HA and elastic scaling |
| **Managed Cache + Replicas** | Zero cluster ops; automated failover & patching | Higher cost; vendor limits | Teams optimizing for reliability over raw infra cost |

---

## 8. When to Use (and When NOT to Use)

- **Use Redis Cluster / Sharded Cache** when your dataset exceeds a single node's RAM (~64–128 GiB) or your QPS exceeds a single primary's CPU/NIC.
- **Use Hash Tags (`{...}`)** *only* when you genuinely need atomic multi-key Lua/transactions on related keys; overusing them creates hot shards.
- **Do NOT shard prematurely** if a single primary + read replicas comfortably holds your working set (`< 50%` RAM/CPU)—clustering complicates multi-key operations and client routing.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why does consistent hashing use virtual nodes (vnodes) instead of placing each physical server once on the ring?</summary>

- **Concise Answer:** With only one point per server, random hashing causes severe load imbalance and dumps 100% of a failed node's traffic onto a single neighbor. Vnodes (e.g., 150 per server) smooth out key distribution and spread a failed node's load evenly across all surviving servers.
- **Go Deeper:** Vnodes also make heterogeneous hardware easy to support—a machine with 2x RAM can simply be assigned 2x as many vnodes.
- **Common Trap:** Thinking vnodes reduce the fraction of keys that move on node loss—the fraction is still $\approx 1/N$, but the *load* of those keys is spread across $N-1$ nodes instead of 1.
</details>

<details>
<summary>2. [Intermediate] Why does Redis Cluster use 16,384 hash slots instead of 2^32 ring positions?</summary>

- **Concise Answer:** Every Redis Cluster node periodically gossips its slot ownership bitmap in heartbeat packets. A 16,384-bit bitmap is only `2 KB` (`16384 / 8`), keeping cluster gossip lightweight while still allowing fine-grained resharding across up to ~1,000 nodes.
- **Go Deeper:** A 65,536-slot bitmap would be 8 KB per heartbeat; 16,384 was chosen as the sweet spot between gossip bandwidth and shard granularity.
- **Common Trap:** Assuming Redis Cluster can scale to 100,000 nodes—above ~1,000 nodes, gossip overhead and slot-per-node granularity degrade.
</details>

<details>
<summary>3. [Intermediate] You added 3 new shards to your Redis Cluster during a 100x traffic spike, yet latency didn't improve. Why?</summary>

- **Concise Answer:** Either your traffic is concentrated on a single hot key (or `{hash_tag}`), which always maps to a single shard regardless of cluster size, or you haven't rebalanced hash slots onto the new shards yet.
- **Go Deeper:** Adding shards scales *total* keyspace capacity and aggregate QPS across *many* keys, never single-key throughput. Single-key spikes require L1 caching, read replicas (if read-only), or key splitting.
- **Common Trap:** Assuming horizontal sharding fixes hot-key bottlenecks.
</details>

<details>
<summary>4. [Advanced] Explain Facebook's "Gutter Pool" pattern from Scaling Memcache at Facebook (NSDI 2013).</summary>

- **Concise Answer:** When a Memcache server fails, instead of rehashing keys onto other active servers (which could trigger cascading overloads) or hammering the database, missed requests are temporarily routed to a small standby "gutter" pool of servers with short TTLs.
- **Go Deeper:** Gutter entries expire quickly so stale data doesn't linger after the primary server returns, and keeping the gutter pool separate prevents a failed node's working set from evicting hot keys on healthy shards.
- **Common Trap:** Confusing gutter pools with synchronous replication—gutter starts empty and warms on demand only for keys requested during the outage.
</details>

<details>
<summary>5. [Advanced] How do you safely warm up and cut over to a brand-new 20-shard cache cluster during peak hours without melting the database?</summary>

- **Concise Answer:** Never flip 100% of traffic to a cold cluster. Pre-warm the top Zipf keys offline (or via shadow/dual-writes), then shift live read traffic gradually (`1% -> 5% -> 25% -> 100%`) while enforcing single-flight coalescing and DB rate-limiting/circuit-breaking.
- **Go Deeper:** In a multi-region failover, you can also mirror asynchronous write/invalidation streams to the standby region's cache or accept a brief read-through ramp with stale-if-error fallbacks.
- **Common Trap:** Running a naive `SELECT *` batch warmer against the production primary DB—the warming script itself can DDoS the database.
</details>

---

## 10. Further Reading
- [Redis Cluster Specification](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/)
- [Scaling Memcache at Facebook (Nishtala et al., NSDI 2013)](https://www.usenix.org/conference/nsdi13/technical-sessions/presentation/nishtala)
- [13 — Consistency & Correctness](./13-consistency-and-correctness.md)

---

**Navigation:** [Prev: Local, Distributed & Multi-Level Caches](./11-local-distributed-and-multi-level-caches.md) | [Module Index](./README.md) | [Next: Consistency & Correctness](./13-consistency-and-correctness.md)
