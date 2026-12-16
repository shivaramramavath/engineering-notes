# Hot Keys & Hot Partitions

> Even in a 100-node distributed cache cluster, a single viral celebrity post or flash-sale SKU hashes to one shard—melting that shard's CPU and NIC unless you absorb traffic with L1 in-process caches, key salting, or read replicas.

| Metadata | Value |
| :--- | :--- |
| **Category** | Caching |
| **Level** | Advanced |
| **Prerequisites** | [Why & Where to Cache](./00-why-and-where-to-cache.md), [Distributed Caches & Consistent Hashing](./07-distributed-caches-and-consistent-hashing.md) |
| **Time to Read** | 25 minutes |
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
- **Plain-English Definition:** A **hot key** (or **hot partition**) occurs when a disproportionately huge fraction of requests targets one specific cache key (or all keys sharing one shard), overloading a single cache node while the rest of the cluster sits mostly idle.
- **Formal Precision:** Under extreme Zipfian skew ($\alpha > 1.2$) or sudden viral events, a single key $k^*$ receives arrival rate $\lambda_{k^*} > C_{\text{shard}}$, exceeding either the single-threaded CPU ops/sec ceiling or the NIC egress bandwidth of the single shard owning $\text{hash}(k^*)$.
- **Why It Exists:** Consistent hashing distributes *keys* evenly across shards, **not traffic**. Adding 50 more Redis shards does nothing to relieve a single hot key because `hash(k*)` still maps to exactly one shard.

---

## 2. Intuition & Mental Model
- **The Single Checkout Lane:** Imagine a supermarket with 50 cashiers, but 90% of shoppers all want to buy a limited-edition item that only Cashier #7 is allowed to ring up. Cashiers #1–#6 and #8–#50 sit idle while Cashier #7's line stretches out the door.
- **Three Ways to Fix Cashier #7:**
  1. **L1 In-Process Cache (Local Vending Machines):** Put a small stack of the hot item at every entrance (each app server's RAM) for 5 seconds so most customers don't walk to Cashier #7 at all.
  2. **Key Salting / Sharding (Duplicate Registers):** Copy the item to `item#0`, `item#1`, ..., `item#9` across 10 cashiers; readers pick a random suffix `0..9`.
  3. **Read Replicas:** Clone Cashier #7's state to 5 read-only assistants who answer read queries in parallel.

---

## 3. How It Works Inside

```mermaid
flowchart LR
    APP[100 App Pods] -->|Reads: L1 Hit 99%| L1[L1 In-Process Cache: 2s TTL]
    L1 -->|L1 Miss 1%| SALT{Salted Key: hot_k:rand_0_9}
    SALT --> S1[Shard A]
    SALT --> S2[Shard B]
    SALT --> S3[Shard C]
```

*Legend: Combining a short-TTL L1 in-process cache with salted L2 keys spreads viral read traffic across all app pods and multiple L2 shards.*

### The Three Mitigation Patterns
1. **L1 In-Process Cache (Short TTL + Jitter):**
   - Each app pod caches hot keys in local RAM (e.g., Caffeine/Ristretto) for `1–5 seconds`.
   - Even if `1,000,000` QPS hits a single key across `100` pods, L2 sees at most `100 pods / 2s = 50 QPS`!
   - *Dynamic Hot-Key Detection:* Rather than caching *everything* in L1, track top-K keys per pod with a Count-Min Sketch (or Redis `HOTKEYS` / proxy telemetry) and promote only keys exceeding a QPS threshold (e.g., `> 500 QPS`) into L1.
2. **Key Salting (Write-Fanout / Read-Random):**
   - Append a random shard suffix `0..(K-1)` to hot keys: `celeb:42:0` through `celeb:42:9`.
   - **Reads** pick `rand(0, K-1)` and distribute across `K` shards.
   - **Writes/Invalidations** must update or delete *all* `K` copies (fan-out factor `K`).
3. **Read Replicas + Client-Side Read Routing:**
   - Attach read replicas to each Redis/Valkey primary and route `GET`s across replicas.
   - *Limitation:* Replicas help *read* hot keys, but **write** hot keys (`INCR` on a viral counter) still hit the single primary unless sharded/salted (`counter:42:0..9` summed on read).

---

## 4. Worked Math / Estimation / Simulation

### NIC Bandwidth & Ops/Sec Saturation Math
Suppose a single Redis shard sustains `100,000` ops/sec and has a `10 Gbps` (`1.25 GB/s`) NIC. A viral JSON object is `50 KB` (`51,200 bytes`).
- **NIC limit:** `1.25 GB/s / 50 KB = 25,000` reads/sec! Even though Redis CPU can do `100K` ops/sec on small keys, a `50 KB` payload saturates the `10 Gbps` NIC at just **25,000 QPS**.
- **With L1 In-Process Cache (`2s` TTL) across `100` app pods:**
  - Suppose viral traffic spikes **10x** to `250,000` QPS on that one `50 KB` key.
  - L2 Redis sees only `100 pods / 2s = 50 QPS` (`2.5 MB/s` = `0.2%` of NIC).
  - Each app pod serves `2,500` QPS locally from its own RAM (`125 MB/s` egress to clients), completely bypassing the L2 bottleneck.

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)
- **1x Load:** Standard consistent-hashed L2 cluster handles traffic evenly; no salting needed.
- **10x Load:**
  - **What saturates first:** A single Redis shard hosting a viral key hits 100% single-core CPU or NIC saturation, spiking p99 latency for *every other unrelated key* co-located on that shard!
  - **Adaptation:** Enable **dynamic L1 caching** (`1–5s` TTL) on app pods and/or **read replicas** for read-heavy keys.
- **100x Load:**
  - **What saturates first:** Write-hot keys (e.g., live-stream `INCR` counters, flash-sale inventory) cannot be served from read replicas; L1 caches miss during rapid updates.
  - **Adaptation:** Use **salted write counters** (`k:0..99`) summed on read, or **local in-memory write aggregation** (flush increments every `100–500 ms` to L2), and move static/public viral objects up to **CDN/Edge** (`1–5s` micro-caching).

---

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Collateral Shard Meltdown** | Unrelated user sessions time out during a viral event | Hot key shares a Redis shard with normal keys; single-threaded event loop blocks | Promote hot keys to **L1** or **CDN**, or isolate hot tenants/keys onto dedicated shards |
| **L1 Stale Window Confusion** | Users see inconsistent values across page refreshes | Pod A's L1 has `v1` (`2s` left) while Pod B's L1 has `v2` | Keep L1 TTL short (`1–5s`) for hot keys; use sticky sessions or versioned keys if monotonic reads are required |
| **Salted Key Partial Invalidation** | Some users see old data after an update | Writer updated `k:0..4` and failed before `k:5..9` | Keep `K` small (`4–16`), pipeline `DEL`/`SET`, or pair with short TTL |
| **Hot-Key Write Contention** | `INCR` latency spikes on 1 shard | 100,000 writes/sec hitting 1 counter key | Shard counter into `K` sub-keys (`k:0..K-1`) and aggregate periodically, or batch increments in app memory |

---

## 7. Trade-Offs & Alternatives

| Option | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **L1 In-Process Cache** | Sub-microsecond; absorbs 99.9%+ of L2 traffic; zero L2 salting complexity | Bounded staleness (`1–5s`); RAM duplicated per pod | Viral read-heavy keys in stateless app fleets |
| **Key Salting (`k:0..K-1`)** | Spreads both reads *and* writes across `K` L2 shards | `K`x write/invalidation amplification; `K`x memory for hot key | Write-hot counters (`INCR`) or reads when L1 isn't feasible |
| **L2 Read Replicas** | Zero app-code key salting; scales read throughput linearly with replicas | Asynchronous replication lag (`ms`); doesn't help write-hot keys; costs extra nodes | Read-heavy clusters where app-level L1 is undesirable |
| **CDN Micro-Caching (`1–5s`)** | Absorbs 100x spikes *outside* your data center | Public/shared responses only; hard to personalize | Public viral pages, live scoreboards, breaking news |

---

## 8. When to Use (and When NOT to Use)
- **Use L1 In-Process Cache** as your first line of defense for viral read-hot keys—keep TTLs short (`1–5s`) and cap L1 size (`e.g., 10,000` hot keys) so pod RAM stays bounded.
- **Use Key Salting** for **write-hot** keys (like viral view counters) where L1 cannot absorb writes.
- **Do NOT salt every key in your system**—it multiplies memory and invalidation cost by `K`; only salt keys flagged as hot (or known hot entities like celebrity IDs).

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why doesn't adding more Redis shards fix a hot-key problem?</summary>

- **Concise Answer:** Consistent hashing maps each key to *one* shard; adding 100 more shards still sends 100% of traffic for `celeb:42` to the single shard that owns `hash("celeb:42")`.
- **Go Deeper:** Adding shards only reduces the *collateral damage* to other keys (fewer unrelated keys share that unlucky shard). To scale `celeb:42` itself, you must replicate it across nodes via **L1 in-process caching**, **key salting**, or **read replicas**.
- **Common Trap:** Confusing "uneven key distribution" (solved by virtual nodes) with "uneven traffic distribution" (hot keys, *not* solved by virtual nodes).
</details>

<details>
<summary>2. [Intermediate] How do you detect a hot key in real time before it melts a Redis shard?</summary>

- **Concise Answer:** Use lightweight probabilistic tracking—either client-side/proxy **Count-Min Sketch** (top-K heavy hitters) or Redis's built-in `redis-cli --hotkeys` (LFU sampling) / `MONITOR` sampling.
- **Go Deeper:** Never run `MONITOR` in production under heavy load (it cuts Redis throughput in half). Instead, have app pods or sidecar proxies maintain a tiny `100 KB` Count-Min Sketch over recent cache `GET`s; any key crossing `> 500` hits/sec is automatically promoted into the pod's L1 cache for `5s`.
- **Common Trap:** Suggesting `redis-cli MONITOR` in production during a 100x spike—`MONITOR` can crash an already stressed Redis instance.
</details>

<details>
<summary>3. [Intermediate] Explain how you would scale a viral "like counter" receiving 200,000 increments/sec in Redis.</summary>

- **Concise Answer:** Shard the counter into `K` salted sub-keys (`likes:post123:0` through `likes:post123:19`) across 20 shards, route each `INCR` to a random sub-key, and sum them (`MGET`/pipeline) when reading.
- **Go Deeper:** Even better, combine with **app-side local batching**: each app pod buffers increments in an atomic integer for `200 ms` and flushes `INCRBY post123:shard delta` once every `200 ms`, cutting L2 write QPS by 100x–1,000x.
- **Common Trap:** Using read replicas to scale `INCR`—writes only go to the primary shard.
</details>

<details>
<summary>4. [Advanced] Why can a 50 KB hot key crash Redis at 25,000 QPS even when CPU utilization is only 30%?</summary>

- **Concise Answer:** Network Interface Card (NIC) egress bandwidth saturates (`25,000 * 50 KB = 1.25 GB/s = 10 Gbps`), causing TCP send-buffer bloat and timeouts across all connections on that node.
- **Go Deeper:** Cache engineers often benchmark Redis at `100K+` ops/sec using tiny `64-byte` keys, forgetting that `throughput = min(CPU_limit, NIC_bandwidth / payload_size)`. Compressing values (`zstd`/`lz4`), trimming unused JSON fields, and caching hot objects in L1 prevents NIC saturation.
- **Common Trap:** Only monitoring Redis CPU% and ignoring NIC Mbps/packet-drop metrics.
</details>

<details>
<summary>5. [Advanced / Spike] A celebrity posts a breaking announcement. Within 10 seconds, your L1 cache misses on 200 app pods still overwhelm L2. Why?</summary>

- **Concise Answer:** First, all 200 pods had an empty L1 for that brand-new post; second, if L1 TTLs are synchronized or L1 has no single-flight, bursts of misses hit L2 together; third, `50 KB` payload * `200` pods * high refresh rate still spikes L2.
- **Go Deeper:** Pair L1 with **in-process single-flight** (so 1,000 concurrent threads on Pod A only make 1 L2 call) and **TTL jitter** on L1 (`2s ± 0.5s`). For public posts, put a **CDN with Request Collapsing** in front so 99% of traffic never reaches the app fleet.
- **Common Trap:** Forgetting that L1 without single-flight still sends `N` concurrent threads per pod to L2 on a cold key.
</details>

---

## 10. Further Reading
- [Redis — Keyspace & Hotkeys](https://redis.io/docs/latest/develop/use/patterns/)
- [Scaling Memcache at Facebook (Nishtala et al., NSDI 2013)](https://www.usenix.org/conference/nsdi13/technical-sessions/presentation/nishtala)

---

**Navigation:** [Prev: 04 Cache Stampede & Thundering Herd](./04-cache-stampede-and-thundering-herd.md) | [Module Index](./README.md) | [Next: 06 Cache Consistency & Versioned Keys](./06-cache-consistency-and-versioned-keys.md)
