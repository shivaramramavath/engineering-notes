# Memcached (Component Deep Dive)

> Multi-threaded, pure in-memory key-value cache using a slab-based memory allocator and segmented LRU—built for raw multi-core horizontal throughput and predictable tail latency, as popularized by Facebook's `mcrouter` architecture.

| Metadata | Value |
| :--- | :--- |
| **Category** | Caching |
| **Level** | Intermediate |
| **Prerequisites** | [Caching Fundamentals](../03-caching/README.md), [Redis & Valkey](./02-redis-and-valkey.md) |
| **Time to Read** | 20–30 minutes |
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

When your only goal is **Look-Aside Key-Value Caching** (`GET`/`SET`/`DELETE` of opaque byte blobs) across large multi-core servers, a single-threaded cache leaves 15–63 CPU cores idle, and general-purpose allocators (`malloc`) suffer heap fragmentation over months of churn.

**Memcached** is an open-source, multi-threaded, volatile in-memory key-value cache designed for:
- **Multi-core vertical scaling:** Worker threads (`-t N`) process requests concurrently using `libevent`.
- **Zero heap fragmentation:** A custom **slab allocator** pre-allocates 1 MB pages into fixed-size chunk classes, keeping memory predictable forever.
- **Simple, stateless horizontal scaling:** Nodes know nothing about each other; clients or proxies (`mcrouter`) route keys via **consistent hashing**.

---

## 2. How It Works Inside

```mermaid
flowchart LR
    App["App + Consistent Hash / mcrouter"] -->|"TCP / Binary or ASCII"| Lib["libevent Worker Threads (1..N)"]
    Lib -->|"Hash Lookup"| HT["Global Hash Table (Chained)"]
    HT -->|"Pointer"| Slab["Slab Classes (1 MB Pages -> Chunks)"]
    Slab -->|"Eviction"| LRU["Segmented LRU (HOT / WARM / COLD)"]
```

**Legend:** `libevent` dispatches socket I/O across `N` worker threads. Items live in fixed-size chunks inside 1 MB slab pages; each slab class maintains its own segmented LRU (`HOT`, `WARM`, `COLD`) to evict cold items without scanning the entire cache.

### Core Internals
1. **Slab Allocator:**
   - Memory is divided into **1 MB pages**, assigned on demand to **slab classes** (chunk sizes starting around 96 B and growing by factor `-f 1.25`, up to 1 MB max item size by default).
   - **Why it matters:** Allocating and freeing millions of items per second never fragments the OS heap (`O(1)` free-list pop/push).
2. **Segmented LRU (Modern Memcached):**
   - Splits each slab's LRU into **HOT**, **WARM**, and **COLD** sub-lists (plus **TEMP** for short-TTL items). One-hit-wonder scans enter `COLD` and are evicted without displacing frequently accessed `HOT` items.
3. **`cas` (Compare-And-Swap):**
   - Every item carries a 64-bit version token. `gets` returns the token; `cas` updates the key *only* if the token hasn't changed—enabling optimistic concurrency without locks.
4. **Client-Side Routing & `mcrouter` (Facebook NSDI 2013):**
   - Memcached servers are independent islands. Routing, replication, and **lease-based thundering-herd protection** live in the client or a local proxy like `mcrouter`.

---

## 3. Key Configuration & Design Decisions

| Parameter | Default / Recommended | Impact |
| :--- | :--- | :--- |
| **`-m` (Max Memory)** | ~75–85% of host RAM | Caps cache memory; leave headroom for OS/connections. |
| **`-t` (Threads)** | Number of vCPUs (e.g., `8`–`32`) | Scales socket/hash-table throughput vertically across cores. |
| **`-f` (Growth Factor)** | `1.25` (tune `1.08–1.25`) | Smaller factor reduces internal chunk waste; larger factor reduces slab count. |
| **`-I` (Max Item Size)** | `1 MB` (configurable up to `128 MB`) | Large items (> 1 MB) waste slab pages and hurt network tail latency; compress or chunk instead. |
| **`-o slab_automove`** | `1` (enabled, modern default) | Automatically rebalances 1 MB pages between slab classes to prevent **slab calcification** (see [Eviction Policies](../03-caching/05-eviction-policies.md)). |

### Sizing & Capacity Math (Worked Example)
Suppose a **64 GiB** Memcached node (`-m 57344`, i.e., **56 GiB** = `57,344` 1-MB slab pages) caches **100-byte items** (key + value + ~56 B item header = 156 B, fitting into the **192 B** or **128 B** slab class; let's assume **128 B** chunks for 70 B payloads):
- **Items per 1 MB page (128 B class):** $\lfloor 1{,}048{,}576 / 128 \rfloor = 8{,}192\text{ items/page}$.
- **Total capacity (if 100% in 128 B class):** $57{,}344 \times 8{,}192 \approx 469.7\text{ million items}$.
- **Cluster throughput:** A single 16-vCPU Memcached node typically sustains **500k–1.5M+ QPS** for small `GET`s before NIC/PPS limits dominate.

---

## 4. Scaling Behaviour (Where It Scales & Where It Stops)

- **Vertical Scaling:** Scales across cores far better than a single-threaded store for pure KV workloads. At 32+ cores, hash-table lock contention and NIC IRQ balancing become the main tuning focus.
- **Horizontal Scaling:** Adding nodes with **consistent hashing** (e.g., Ketama) redistributes only $1/N$ of keys. Zero cluster-bus gossip overhead, so clusters can grow to **thousands of nodes** (as at Meta/Facebook).
- **Where It Stops:**
  1. **Hot Key:** Consistent hashing maps a key to one node; a viral key still overwhelms one node's NIC/CPU.
  2. **Cold Cluster / Node Loss:** Because Memcached has no built-in persistence or replication, losing a node or spinning up an empty cluster sends **100% of misses** straight to the backing database.

---

## 5. Failure Modes & How to Survive Them

| Failure Mode | Mechanism | Mitigation |
| :--- | :--- | :--- |
| **Slab Calcification** | Payload sizes shift (e.g., 100 B $\rightarrow$ 400 B), leaving 1 MB pages stuck in the old 128 B slab class while the 512 B class thrash-evicts. | Enable `slab_automove=1` (enabled by default in modern Memcached) so idle pages migrate between slab classes. |
| **Node Failure -> DB Meltdown** | A dead Memcached node causes consistent hashing to remap its keys—or worse, clients fall back directly to Postgres/MySQL. | Use a **Gutter Pool** (Facebook `mcrouter` pattern): route failed-node requests to a small reserve pool with short TTLs instead of hammering the DB. |
| **Stale Set Race** | Client A reads stale DB value, pauses, and writes to cache *after* Client B updated DB and invalidated cache. | Use **Memcached Leases** (`lease-get` / `lease-set` in `mcrouter`) or versioned keys (`key:v2`) so stale writes are rejected (see [Consistency & Correctness](../03-caching/13-consistency-and-correctness.md)). |
| **Large-Item Network Saturation** | Storing 500 KB–1 MB blobs saturates 10 Gbps NICs at just ~1,200–2,500 GETs/sec. | Compress values > 1 KB client-side (LZ4/Zstd) and keep cached objects small. |

---

## 6. Behaviour Under Traffic Spikes

- **10x Load (Uniform):** Multi-threaded `libevent` workers absorb 10x read spikes cleanly until NIC bandwidth or Packet-Per-Second (PPS) limits are reached.
- **100x Thundering Herd (Cache Miss Stampede):**
  - **Symptom:** A hot key expires or is invalidated; 50,000 concurrent requests miss simultaneously and stampede the database.
  - **Defense:**
    1. **Leases (`lease-get`):** The first miss receives a lease token to query the DB; the other 49,999 requests get a `hot_miss` retry signal (wait 10–50 ms) or stale value, cutting DB load from 50,000 queries to **1**.
    2. **L1 In-Process Cache:** Cache the hottest keys in app memory for 1–2 seconds.
    3. **Gutter Pool + Warmup:** During cold-cluster bring-up, `mcrouter` **cold-cluster warmup** reads from the warm cluster and lazily populates the cold cluster, avoiding a 100x DB spike.

---

## 7. Trade-Offs & Alternatives

| Dimension | Memcached | Redis / Valkey | Local In-Process (Caffeine/Ristretto) |
| :--- | :--- | :--- | :--- |
| **Multi-core Utilization** | Native multi-threaded (`-t`) | Single main loop (+ I/O threads) | Native multi-threaded (zero network) |
| **Data Model** | Flat `key -> bytes` | Rich structures (ZSet, Hash, Stream) | Arbitrary language objects |
| **Memory Efficiency** | Very low per-item overhead (~56 B) | Higher overhead + CoW fork headroom | Shares JVM/Go heap (GC pressure) |
| **Persistence / Replication** | None (client/proxy handles) | Built-in RDB/AOF + Cluster | None |

---

## 8. When to Use (and When NOT to Use)

- **Use Memcached when:** You need a pure, ultra-fast, multi-threaded look-aside cache for opaque blobs/HTML/JSON fragments, want zero-effort horizontal scaling to hundreds of nodes via consistent hashing, and do not need persistence or server-side data structures.
- **Do NOT use Memcached when:** You need persistence, replication/HA without a proxy layer, atomic data structures (sorted sets, lists, hyperloglog), pub/sub, or values `> 1 MB`.

---

## 9. Typical Technologies, Monitoring Signals & Cost Notes

- **Ecosystem:** Memcached 1.6+, Facebook `mcrouter`, AWS ElastiCache for Memcached, Twemproxy (nutcracker).
- **Golden Monitoring Signals:**
  - `get_hits / (get_hits + get_misses)` (cache hit ratio).
  - `evictions` & `evicted_unfetched` (items evicted before ever being read—indicates wasted cache).
  - `curr_connections` & `listen_disabled_num` (connection limit saturation).
  - `bytes_written / bytes_read` (NIC saturation check).
  - `reclaimed` vs `slab_reassign_running` (slab pressure).
- **Cost Notes:** Lower memory overhead than Redis for simple KV blobs and no `fork()` CoW 2x RAM headroom required—making Memcached ~30–40% more RAM-dense for pure caching.

---

## 10. Interview Questions

<details>
<summary>1. Why does Memcached use a slab allocator instead of standard `malloc`/`free`?</summary>

Under high churn (millions of `SET`/`DELETE` ops/sec across varying object sizes), `malloc`/`free` fragments virtual memory, inflating RSS and causing unpredictable latency spikes. Memcached pre-allocates 1 MB pages and slices them into fixed-size chunk classes (e.g., 96 B, 120 B, 152 B...), giving `O(1)` allocation/eviction with zero external fragmentation.
</details>

<details>
<summary>2. What is "slab calcification" and how does modern Memcached solve it?</summary>

If your workload shifts from 100 B items to 400 B items, all 1 MB pages may already be locked in the 128 B slab class, causing the 512 B slab class to thrash-evict even though the 128 B class is mostly idle. Modern Memcached solves this with `slab_automove`, which detects slab pressure imbalances and reassigns 1 MB pages across classes.
</details>

<details>
<summary>3. How did Facebook's `mcrouter` paper solve the "thundering herd" and "stale set" problems in Memcached?</summary>

Using **Leases**: when a key misses, Memcached issues a 64-bit lease token to the first client to fetch from the DB. Concurrent callers receive a backoff signal (or stale value) rather than hitting the DB. If another client invalidates the key while the first client is slow, Memcached invalidates the lease token so the stale `lease-set` is rejected.
</details>

<details>
<summary>4. A Memcached node dies in a 20-node cluster. Why might your database still crash even though only 5% of keys were lost?</summary>

First, if that 5% includes hot keys, 5% of cache misses can equal **5x–20x normal DB QPS** if your cache hit rate was 99%. Second, if clients experience timeouts before marking the node dead, retry storms amplify load. Third, remapping keys across the remaining 19 nodes causes a brief wave of misses. A **Gutter Pool** absorbs failed-node traffic without touching the DB.
</details>

<details>
<summary>5. When would you pick Memcached over Redis/Valkey in 2026?</summary>

When you have a **pure look-aside KV cache** workload running on high-core-count VMs (16–64 cores) where you want to maximize RAM density (no CoW fork headroom needed), saturate multi-core CPUs without running multiple Redis shards per host, and handle routing/failover in a stateless client/proxy tier.
</details>

---

## 11. Further Reading
- [Scaling Memcache at Facebook (Nishtala et al., NSDI 2013)](https://research.facebook.com/publications/scaling-memcache-at-facebook/)
- [Memcached Official Wiki & Slab Allocator Docs](https://github.com/memcached/memcached/wiki)
- [mcrouter GitHub & Architecture](https://github.com/facebook/mcrouter)
- [Caching Fundamentals](../03-caching/README.md)
- [Eviction Policies (Slab Allocator & Segmented LRU)](../03-caching/05-eviction-policies.md)
- [Consistency and Correctness (Facebook Memcache Leases)](../03-caching/13-consistency-and-correctness.md)

---

**Navigation:** [Prev: 02 Redis & Valkey](./02-redis-and-valkey.md) | [Module Index](./README.md) | [Next: 04 PostgreSQL Internals & Scaling](./04-postgresql-internals-and-scaling.md)
