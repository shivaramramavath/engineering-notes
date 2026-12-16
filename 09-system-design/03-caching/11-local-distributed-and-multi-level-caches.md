# Local, Distributed & Multi-Level Caches

> Combining an in-process L1 cache with a shared distributed L2 cache eliminates network hops for ultra-hot keys while preserving a shared source of cached truth—provided you solve L1 invalidation.

| Metadata | Value |
| :--- | :--- |
| **Category** | Caching |
| **Level** | Intermediate / Advanced |
| **Prerequisites** | [04 — Invalidation Strategies](./04-invalidation-strategies.md), [10 — Hot Keys & Big Keys](./10-hot-keys-and-big-keys.md) |
| **Time to Read** | 25–30 minutes |
| **Status** | Complete (`Node.js v24.11.1` verified) |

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

A **multi-level cache** stacks multiple cache tiers in front of the primary database (L3):
- **L1 (Local / Near Cache):** Lives inside the application process's RAM (e.g., Node.js `Map`, Caffeine, Guava). Sub-millisecond (~`0.05 ms`), zero network serialization, bounded per-instance memory.
- **L2 (Distributed Cache):** Shared across all application instances (e.g., Redis Cluster, Valkey, Memcached). Fast (~`0.5–2 ms`), large capacity, single shared view.
- **L3 (Origin / Database):** Durable source of truth (~`10–100 ms`).

Even a `1 ms` Redis network round-trip becomes a bottleneck when a single viral key receives `500,000 QPS` (saturating a single Redis shard's NIC or CPU) or when an API handler fetches 50 keys per request. L1 absorbs hot reads locally, while L2 shields L3 from cold/warm misses across the fleet.

---

## 2. Intuition & Mental Model

Think of CPU caches:
- **L1/L2 CPU cache** is private to each core—blazingly fast, tiny, and requires **cache coherency** so Core A doesn't read stale data after Core B writes.
- **L3 shared cache** is shared across cores—slightly slower, much larger.
- **Main RAM** is the database.

In web backends, **L1 is private to each app pod** and **L2 is Redis**. The central engineering problem is **coherency**: when Pod A updates a key in L3/L2, how do Pods B, C, and D know to drop their stale L1 copy?

---

## 3. How It Works Inside

```mermaid
flowchart LR
    REQ["App Request"] --> L1{"L1 Local\n(0.05 ms)"}
    L1 -->|Hit| RET["Return Value"]
    L1 -->|Miss| L2{"L2 Redis\n(1 ms)"}
    L2 -->|Hit| POP1["Populate L1"] --> RET
    L2 -->|Miss| L3["L3 Database\n(40 ms)"]
    L3 --> POP2["Write L2 + L1"] --> RET
    W["Write / Mutation"] --> INV["Invalidate L2 +\nPublish L1 Evict"]
    INV -.->|Pub/Sub or CLIENT TRACKING| L1
```

*Legend: Multi-level read path (L1 -> L2 -> L3) and asynchronous L1 invalidation bus.*

### 3.1 L1 Invalidation Mechanisms

1. **Short L1 TTL (Bounded Staleness):** Give L1 a very short TTL (e.g., `5–30s`) while L2 has a longer TTL (`10m`). Simple, zero coordination, but accepts up to `30s` of stale reads across pods.
2. **Redis Pub/Sub Invalidation Bus:** On mutation, the writer deletes the key in L2 and publishes `key` to a Redis Pub/Sub channel (`cache:inv`). All app pods subscribe and `l1.delete(key)`.
   - *Catch:* Standard Redis Pub/Sub is **fire-and-forget**—if a pod momentarily disconnects, it misses invalidation messages until its short L1 safety TTL expires.
3. **Versioned Keys (Pointer Indirection):** Store `user:1:ver -> 42` in L2 (or pass version in JWT/event) and cache `user:1:v42` in L1 forever. Bumping the version makes old L1 keys unreachable without broadcasting deletes.
4. **Redis 6+ `CLIENT TRACKING` (Server-Assisted Client-Side Caching):**
   Per [Redis documentation](https://redis.io/docs/latest/commands/client-tracking/) (documented behavior; not run against a live Redis daemon locally):
   - **Default mode:** `CLIENT TRACKING ON [REDIRECT client-id] [NOLOOP]` — Redis remembers which keys each client read and pushes an invalidation message *only* to clients that cached that key when it is modified or evicted (`NOLOOP` prevents echoing the writer's own invalidation back to itself).
   - **Broadcasting mode (`BCAST`):** `CLIENT TRACKING ON BCAST PREFIX user:` — Redis doesn't track per-client keys; it broadcasts all mutations matching `PREFIX` to subscribed clients (lower Redis memory, slightly more client-side filtering).

### 3.2 Implementation sketch (Node.js)

Verified on **Node.js `v24.11.1`** in `E:\Learning\sdc-scratch\verify_batch3.mjs`:

```javascript
class MultiLevelCache {
  constructor(l1Cap, l2Store, bus) {
    this.l1 = new Map();
    this.l1Cap = l1Cap;
    this.l2 = l2Store; // In production: ioredis client
    this.bus = bus;    // In production: dedicated ioredis subscriber
    this.bus.subscribe('cache:inv', (key) => this.l1.delete(key));
  }
  async get(key, loader) {
    if (this.l1.has(key)) {
      const val = this.l1.get(key);
      this.l1.delete(key);
      this.l1.set(key, val);
      return { source: 'L1', val };
    }
    const l2Val = await this.l2.get(key);
    if (l2Val !== undefined) {
      this.#setL1(key, l2Val);
      return { source: 'L2', val: l2Val };
    }
    const fresh = await loader(key);
    await this.l2.set(key, fresh);
    this.#setL1(key, fresh);
    return { source: 'L3', val: fresh };
  }
  async invalidate(key) {
    await this.l2.delete(key);
    this.bus.publish('cache:inv', key);
  }
  #setL1(key, val) {
    if (this.l1.has(key)) this.l1.delete(key);
    else if (this.l1.size >= this.l1Cap) {
      this.l1.delete(this.l1.keys().next().value);
    }
    this.l1.set(key, val);
  }
}
```

### 3.3 Consistency Trade-Offs per Level

| Level | Typical Staleness | Failure Impact |
| :--- | :--- | :--- |
| **L1 (Local)** | Highest (`TTL` or Pub/Sub lag); pods can temporarily disagree with each other | Only affects one pod's local memory |
| **L2 (Distributed)** | Low (single shared copy; invalidation is immediate on `DEL`) | Fleet-wide miss spike if a shard fails |
| **L3 (Database)** | Authoritative (ACID / MVCC) | Total write/read outage if overloaded |

---

## 4. Worked Math / Estimation / Simulation

Using verified math from `E:\Learning\sdc-scratch\verify_batch3.mjs` (Node.js `v24.11.1`):
- Assume `L1 = 0.05 ms` (60% hit rate), `L2 = 1.0 ms` (35% hit rate), `L3 = 40 ms` (5% miss rate).
  - **Multi-level effective latency:** `0.60 * 0.05 + 0.35 * 1.0 + 0.05 * 40.0 = 2.38 ms`.
  - **L2-only effective latency (95% L2 hit, 5% L3):** `0.95 * 1.0 + 0.05 * 40.0 = 2.95 ms`.
- **Network & Redis CPU savings at 100,000 QPS:**
  - Without L1: `95,000 QPS` hit Redis L2.
  - With L1 (60% local hit): only `40,000 QPS` hit Redis L2 (`58%` reduction in Redis QPS and network bandwidth), and a single `500,000 QPS` hot key across 100 app pods drops to `5,000 QPS` per pod in L1—completely invisible to Redis.

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)

| Load Tier | System Behaviour | Adaptation |
| :--- | :--- | :--- |
| **1x (Baseline)** | L2 handles traffic easily; L1 optional. | Keep architecture simple (L2 only) unless latency/hot-key needs justify L1. |
| **10x (App fleet scales 10 -> 100 pods)** | L2 network & connection count grow 10x; hot keys warm up Redis shard CPU. | Enable L1 near cache for read-heavy keys + short L1 TTL + Pub/Sub invalidation. |
| **100x (Viral hot key / flash crowd)** | L2 shard would melt at 100x; L1 absorbs the viral key locally across pods. | Add **single-flight** per pod on L1 miss + jittered L1 TTLs to prevent synchronized L1->L2 stampedes. |

---

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Pub/Sub Disconnect** | Pods serve stale L1 data until L1 TTL expires | Redis Pub/Sub does not buffer missed messages during reconnects | Always pair Pub/Sub with a bounded L1 safety TTL (e.g., 30s) |
| **Split-Brain / Pod Disagreement** | Refreshing a web page alternates between old and new values | Load balancer routes user between Pod A (fresh L1) and Pod B (stale L1) | Use session stickiness for read-your-writes, or bypass L1 for user's own writes |
| **Heap Bloat / GC Pause** | App pods OOM or suffer 500ms GC stop-the-world pauses | Unbounded L1 cache or caching huge objects in Node/JVM heap | Cap L1 by entry count *and* byte size; keep large blobs in L2 only |
| **Invalidation Storm (100x writes)** | Pub/Sub fan-out saturates Redis & pod event loops | Broadcasting every write on a high-churn key to 500 pods | Do **not** put write-heavy keys in L1; use `CLIENT TRACKING` (targeted) or L2-only |
| **Synchronized L1 Expiry** | Periodic L2 QPS spikes every 30s | All pods populated L1 at deploy time with identical 30s TTL | Add random TTL jitter (`±20%`) per pod |

---

## 7. Trade-Offs & Alternatives

| Option | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **L2 Only (Redis)** | Single cached truth; zero pod disagreement | Every hit pays network + serialization (~1ms) | Moderate QPS, write-heavy, or strict consistency |
| **L1 + Short TTL** | Zero coordination; absorbs hot keys | Bounded staleness (`TTL` window) | Configs, feature flags, public catalog data |
| **L1 + Pub/Sub / `CLIENT TRACKING`** | Sub-second invalidation + L1 speed | Extra connection/protocol complexity; heap pressure | High-QPS read-heavy objects (`10x–100x` hot keys) |

---

## 8. When to Use (and When NOT to Use)

- **Use L1 + L2** when read-to-write ratio is high (`> 20:1`), hot keys threaten L2 shards, or p99 latency budgets cannot afford network hops on every sub-call.
- **Do NOT use L1** for rapidly mutated keys (e.g., inventory counts, rate-limiters, financial balances) or large objects that blow up app-server heap and trigger GC pauses.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why can't we just use an in-process L1 cache on every server and skip Redis L2 entirely?</summary>

- **Concise Answer:** With 100 app pods, L1 caches have 100x lower aggregate capacity (each pod duplicates the same keys), cold starts on deploys hit the database 100x harder, and pods cannot share computed results.
- **Go Deeper:** L2 pools memory across the fleet so warm data survives individual pod restarts/deploys, while L1 is reserved for the hottest subset of keys.
- **Common Trap:** Forgetting that autoscaling new pods during a traffic spike starts every new pod with an empty L1—without L2, that spike hits the database directly.
</details>

<details>
<summary>2. [Intermediate] How does Redis CLIENT TRACKING improve on Pub/Sub for L1 invalidation?</summary>

- **Concise Answer:** Standard Pub/Sub broadcasts every invalidation to *every* subscribed app pod even if that pod never cached the key. Redis `CLIENT TRACKING` (default mode) tracks which client read which key and sends invalidation pushes *only* to clients that actually hold that key.
- **Go Deeper:** For huge fleets where tracking per-client keys consumes too much Redis memory, `CLIENT TRACKING ON BCAST PREFIX ...` trades targeted tracking for prefix-based broadcasting, and `NOLOOP` avoids invalidating the writer's own connection if it just updated the key.
- **Common Trap:** Using `CLIENT TRACKING` over RESP2 without a `REDIRECT` connection—in RESP2, invalidations require a separate connection via `REDIRECT <client-id>`, whereas RESP3 multiplexes push messages on the same connection.
</details>

<details>
<summary>3. [Intermediate] A user updates their profile, refreshes the page, and sees their old bio. Two refreshes later they see the new bio. What happened?</summary>

- **Concise Answer:** L1 pod disagreement: the write hit Pod A (which updated/invalidated its L1 and L2), but the next refresh landed on Pod B before the async Pub/Sub invalidation arrived (or before Pod B's L1 TTL expired).
- **Go Deeper:** Fix this by either bypassing L1 for the user's own session (`read-your-writes` cookie/flag for 5s), routing via sticky sessions, or keeping mutable user-profile data in L2 only.
- **Common Trap:** Blaming Redis L2 replication lag when the actual culprit is uncoordinated L1 caches in the app tier.
</details>

<details>
<summary>4. [Advanced] Under a 100x viral hot-key spike, what happens when a Pod's L1 TTL expires simultaneously across 200 pods?</summary>

- **Concise Answer:** All 200 pods miss L1 at the same instant, sending a synchronized burst to Redis L2 (an L1-to-L2 stampede). If L2 also expired, it cascades to L3.
- **Go Deeper:** Add `±20%` random jitter to L1 TTLs, use per-pod single-flight coalescing, and consider probabilistic early refresh (XFetch) for ultra-hot L1 keys.
- **Common Trap:** Assuming L2 protects L3 from L1 expiry—if L1 TTL is 30s and L2 is healthy, L2 takes a 200x burst; if L2 *also* evicted/expired the key, L3 takes the hit unless L2 uses single-flight/leases.
</details>

<details>
<summary>5. [Advanced] When does adding an L1 cache actually hurt p99 latency?</summary>

- **Concise Answer:** When L1 caches large objects or high-churn keys in garbage-collected runtimes (JVM, Node.js, Go), causing heap bloat and long GC pauses that spike p99 latency worse than a 1ms Redis call.
- **Go Deeper:** Also, if L1 hit ratio is very low (`< 10%`), every request pays L1 lookup + miss + L1 allocation/eviction overhead *plus* the L2 round-trip.
- **Common Trap:** Assuming L1 is always "free latency"—memory allocation and GC pressure in the app process are real costs.
</details>

---

## 10. Further Reading
- [Redis Client-Side Caching (`CLIENT TRACKING`)](https://redis.io/docs/latest/commands/client-tracking/)
- [10 — Hot Keys & Big Keys](./10-hot-keys-and-big-keys.md)
- [12 — Distributed Cache Architecture](./12-distributed-cache-architecture.md)

---

**Navigation:** [Prev: Hot Keys & Big Keys](./10-hot-keys-and-big-keys.md) | [Module Index](./README.md) | [Next: Distributed Cache Architecture](./12-distributed-cache-architecture.md)
