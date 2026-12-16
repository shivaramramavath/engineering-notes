# LRU, LFU & Modern Admission Policies

> Classic LRU and LFU each fail under different traffic patterns; modern caches like Caffeine (W-TinyLFU) combine recency windows with compact frequency sketches to achieve near-optimal hit ratios under both Zipf skew and scan floods.

| Metadata | Value |
| :--- | :--- |
| **Category** | Caching |
| **Level** | Advanced |
| **Prerequisites** | [05 — Eviction Policies](./05-eviction-policies.md) |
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

Eviction algorithms decide *what to remove*, while **admission policies** decide *whether an incoming item deserves to enter the main cache at all*.

Pure **LRU (Least Recently Used)** is simple and $O(1)$, but a single sequential scan (e.g., a bot crawling 100,000 cold pages) flushes the entire cache. Pure **LFU (Least Frequently Used)** resists scans, but suffers from **frequency pollution** (old viral items refuse to leave) and **cold-start starvation** (new items get evicted before gaining frequency). Modern algorithms—**CLOCK**, **ARC**, **TinyLFU**, and **W-TinyLFU**—close this gap.

---

## 2. Intuition & Mental Model

Imagine an exclusive nightclub (the **Main Cache**):
- **LRU:** Anyone who walks through the door gets a VIP seat, kicking out whoever has been quietest longest. A busload of tourists (a scan) kicks out all the regulars.
- **LFU:** Only people with the highest lifetime visit count get seats. Regulars from last year keep seats even if they haven't visited in months.
- **W-TinyLFU (Caffeine):** Guests first enter a small **1% waiting lounge (Window LRU)**. When the lounge fills, the bouncer checks a **tiny frequency tally (Count-Min Sketch)** comparing the lounge's evicted guest against the main club's least-popular guest. Only if the newcomer is *more* frequent does it enter the **99% Main Space (Segmented LRU)**.

---

## 3. How It Works Inside

### 3.1 LRU: HashMap + Doubly Linked List (and JS `Map` O(1))

To get $O(1)$ `get` and `put`:
- **HashMap:** Maps `key -> Node` for $O(1)$ lookup.
- **Doubly Linked List (DLL):** Maintains recency order (head = most recent, tail = least recent). On `get`, unlink the node and move it to the head ($O(1)$). On eviction, drop the tail ($O(1)$).
- **JavaScript `Map` trick:** JS `Map` preserves insertion order in $O(1)$ time. Calling `map.delete(key); map.set(key, val);` moves `key` to the most-recent end, and `map.keys().next().value` reads the least-recently-used key in $O(1)$.

### 3.2 LFU: $O(1)$ Frequency Buckets

A naive LFU uses a min-heap ($O(\log N)$). $O(1)$ LFU uses three maps:
1. `vals`: `key -> value`
2. `freqs`: `key -> frequency`
3. `buckets`: `frequency -> LinkedHashSet / JS Set of keys` (preserving insertion order for LRU tie-breaking), plus a `minFreq` integer.
When `key` is accessed, move it from `buckets[f]` to `buckets[f + 1]`. If `buckets[minFreq]` becomes empty, `minFreq++`. Eviction always pops the oldest key from `buckets[minFreq]` in $O(1)$.

### 3.3 Implementation sketch (Node.js)

Verified on **Node.js `v24.11.1`** in `E:\Learning\sdc-scratch\verify_caching.mjs`:

```javascript
class LRUCache {
  constructor(cap) {
    this.cap = cap;
    this.map = new Map();
  }
  get(k) {
    if (!this.map.has(k)) return undefined;
    const v = this.map.get(k);
    this.map.delete(k); // O(1) delete + reinsert moves k to MRU tail
    this.map.set(k, v);
    return v;
  }
  put(k, v) {
    if (this.map.has(k)) this.map.delete(k);
    else if (this.map.size >= this.cap) {
      const oldest = this.map.keys().next().value;
      this.map.delete(oldest);
    }
    this.map.set(k, v);
  }
}

class LFUCache {
  constructor(cap) {
    this.cap = cap;
    this.vals = new Map();
    this.freqs = new Map();
    this.buckets = new Map();
    this.minFreq = 0;
  }
  get(k) {
    if (!this.vals.has(k)) return undefined;
    this.#touch(k);
    return this.vals.get(k);
  }
  put(k, v) {
    if (this.cap <= 0) return;
    if (this.vals.has(k)) {
      this.vals.set(k, v);
      this.#touch(k);
      return;
    }
    if (this.vals.size >= this.cap) {
      const set = this.buckets.get(this.minFreq);
      const victim = set.values().next().value;
      set.delete(victim);
      if (set.size === 0) this.buckets.delete(this.minFreq);
      this.vals.delete(victim);
      this.freqs.delete(victim);
    }
    this.vals.set(k, v);
    this.freqs.set(k, 1);
    if (!this.buckets.has(1)) this.buckets.set(1, new Set());
    this.buckets.get(1).add(k);
    this.minFreq = 1;
  }
  #touch(k) {
    const f = this.freqs.get(k);
    const set = this.buckets.get(f);
    set.delete(k);
    if (set.size === 0) {
      this.buckets.delete(f);
      if (this.minFreq === f) this.minFreq = f + 1;
    }
    const nf = f + 1;
    this.freqs.set(k, nf);
    if (!this.buckets.has(nf)) this.buckets.set(nf, new Set());
    this.buckets.get(nf).add(k);
  }
}
```

### 3.4 CLOCK, ARC, TinyLFU & W-TinyLFU

- **CLOCK (Second-Chance):** Uses a circular buffer and a 1-bit `referenced` flag per slot instead of DLL pointer mutations. On eviction, the clock hand sweeps: if `ref == 1`, clear to `0` and advance; if `ref == 0`, evict. Great for concurrent OS page caches because reads only set a single bit (no lock on a global list).
- **ARC (Adaptive Replacement Cache):** Maintains two LRU lists—$T_1$ (seen once recently) and $T_2$ (seen at least twice)—plus ghost lists $B_1$ and $B_2$ of recently evicted keys. On a miss that hits $B_1$ or $B_2$, ARC dynamically shifts the target size $p$ between recency ($T_1$) and frequency ($T_2$). *(Note: historically IBM-patented; expired in recent years, though many systems use CLOCK-Pro or W-TinyLFU instead.)*
- **TinyLFU & W-TinyLFU (Caffeine):**
  - Uses a **4-bit Count-Min Sketch** (periodic halving for aging/decay) to estimate frequency in ~8 bytes per cache entry instead of storing full counters for evicted keys.
  - **W-TinyLFU** places a **1% Window LRU** in front of a **99% Segmented LRU (SLRU)** main space (20% probationary, 80% protected).

```mermaid
flowchart LR
    IN["Incoming Key"] --> W["Window LRU\n(1% capacity)"]
    W -->|Evicted candidate| F{"TinyLFU Filter\nfreq(cand) > freq(victim)?"}
    M["Main SLRU\n(99%: 20% Prob / 80% Prot)"] -->|Probation victim| F
    F -->|Yes: Admit| M
    F -->|No: Reject| DROP["Discard Candidate"]
```

*Legend: W-TinyLFU admission pipeline as used by Caffeine (Java).*

---

## 4. Worked Math / Estimation / Simulation

Simulation run on **Node.js `v24.11.1`** (`E:\Learning\sdc-scratch\verify_caching.mjs`, `E:\Learning\sdc-scratch\sdc_results.json`, **simulation, illustrative**):
- **Setup:** 10,000 requests over a universe of 1,000 keys following a Zipf distribution ($\alpha = 0.99$), cache capacity = `100` keys (`10%` of universe).
- **Scan scenario:** Requests `4000..4499` inject a 500-key sequential scan (`keys 500..999`).

| Workload (simulation, illustrative) | `LRUCache` Hit Ratio | `LFUCache` Hit Ratio | Takeaway |
| :--- | :---: | :---: | :--- |
| **`zipf_alpha099_noScan`** | **`0.5637`** (56.37%) | **`0.642`** (64.20%) | LFU beats LRU by +7.83% under Zipf skew |
| **`zipf_alpha099_withScan`** | **`0.5342`** (53.42%) | **`0.6091`** (60.91%) | Sequential scan drops LRU more sharply while LFU retains hot items |

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)

| Load Tier | Algorithmic Bottleneck | Adaptation |
| :--- | :--- | :--- |
| **1x (Single-thread / Low QPS)** | Negligible overhead; JS `Map` or DLL handles >1M ops/sec on one core. | Standard LRU or LFU. |
| **10x (Multi-core concurrency)** | Global LRU/LFU lock contention on `get()` (every read mutates the DLL!). | Switch to **CLOCK** (1-bit flag) or **striped/batched ring buffers** (Caffeine buffers reads in lock-free ring buffers and drains asynchronously). |
| **100x (Flash crowd + bot scan)** | Bot/crawler traffic pollutes LRU; unguarded LFU locks up old keys. | **W-TinyLFU** rejects one-hit wonders at the TinyLFU gate while Window LRU absorbs bursty new viral items. |

---

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Read Lock Contention** | CPU spins on cache `get()` under multi-core load | True LRU mutates shared DLL pointers on every cache hit | Use CLOCK, sharded cache segments, or Caffeine's async read buffer |
| **Scan / Crawler Flood** | Hit ratio plunges during batch job or scraper attack | LRU admits every one-hit key and evicts hot working set | Use W-TinyLFU admission filter or SLRU |
| **LFU Aging Stall** | New viral key keeps getting evicted immediately | Old keys have huge un-decayed frequencies | Halve Count-Min Sketch counters periodically (TinyLFU aging) |
| **Count-Min Sketch Hash Collisions** | Cold keys occasionally admitted over warm keys | Sketch width too narrow for cardinality | Size sketch width proportional to `cache_capacity` (e.g., 4x–10x entries) |

---

## 7. Trade-Offs & Alternatives

| Policy | Memory Overhead / Key | Concurrency | Scan Resistance | Adaptation Speed |
| :--- | :--- | :--- | :--- | :--- |
| **LRU (DLL)** | High (2 pointers) | Poor (mutates on read) | Poor | Fast |
| **CLOCK** | Very Low (1 bit) | Good (CAS bit set) | Moderate | Fast |
| **LFU ($O(1)$ buckets)** | High (freq + bucket set) | Poor | High | Slow without decay |
| **W-TinyLFU (Caffeine)** | Low (~8 bytes CMS) | Excellent (async drain) | Excellent | Fast (Window + aging) |

---

## 8. When to Use (and When NOT to Use)

- **Use JS `Map` LRU** for small, single-threaded Node.js in-process caches (`< 100k` keys) with recency-heavy traffic.
- **Use W-TinyLFU (e.g., Caffeine in JVM, or TinyLFU libraries)** for high-throughput in-process caches facing mixed Zipf + scan workloads.
- **Use CLOCK** when building low-level buffer pools or OS/DB page caches where read-path lock contention is fatal.
- **Do NOT use naive LFU without decay** if your popularity distribution shifts over hours or days.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] How do you implement an O(1) LRU cache in JavaScript without writing a doubly linked list?</summary>

- **Concise Answer:** Use a native `Map`, which maintains insertion order in $O(1)$ time. On `get(k)`, call `map.delete(k)` then `map.set(k, v)` to move it to the most-recent end; on eviction, delete `map.keys().next().value`.
- **Go Deeper:** Under the hood, V8 implements `Map` with deterministic hash tables using a compact array + index table, making `delete` + `set` fast without manual node allocations.
- **Common Trap:** Forgetting to delete before `set` on `get`—calling `map.set(k, v)` on an existing key updates its value *in place* without moving it to the end!
</details>

<details>
<summary>2. [Intermediate] Why does a standard LRU cache suffer from read-path lock contention in multi-threaded servers, and how does Caffeine fix it?</summary>

- **Concise Answer:** Every `get()` is a cache hit that must move the node to the head of the doubly linked list, turning read-heavy workloads into write-lock bottlenecks. Caffeine buffers reads in lock-free per-thread/striped ring buffers and drains them asynchronously under a single eviction lock.
- **Go Deeper:** Even if a ring buffer drops an occasional read event under extreme contention, hit-ratio impact is negligible while throughput scales linearly across CPU cores.
- **Common Trap:** Assuming `get()` is read-only in LRU—in LRU, every `get()` is a structural write to the eviction order.
</details>

<details>
<summary>3. [Intermediate] How does TinyLFU track frequencies of evicted keys without storing every key ever seen?</summary>

- **Concise Answer:** It uses a **Count-Min Sketch** (a compact 2D array of 4-bit counters indexed by $k$ independent hashes) plus periodic halving (right-shifting all counters by 1) when total increments reach a sample threshold.
- **Go Deeper:** Because a Count-Min Sketch only ever *overestimates* frequency (never underestimates), a hot key is never falsely starved, and periodic halving bounds memory to 4 bits per counter while aging out stale popularity.
- **Common Trap:** Thinking TinyLFU stores a hash map of all historical keys—doing so would leak unbounded memory.
</details>

<details>
<summary>4. [Advanced] Why does W-TinyLFU keep a 1% Window LRU in front of the 99% Main Space instead of feeding everything directly to TinyLFU?</summary>

- **Concise Answer:** Pure TinyLFU can starve bursty/new items that arrive in a short spike before their sketch count exceeds entrenched items. The 1% Window LRU gives newcomers a brief grace period to accumulate hits before competing for Main Space admission.
- **Go Deeper:** In workloads with strong recency bursts (like streaming or news), Caffeine even adapts the Window vs. Main split dynamically using hill climbing.
- **Common Trap:** Thinking the Window LRU is just a FIFO queue; it is a full LRU so repeated hits in the window keep the item alive until admission.
</details>

<details>
<summary>5. [Advanced] Compare CLOCK vs. ARC vs. W-TinyLFU for a database buffer pool vs. an application-level key-value cache.</summary>

- **Concise Answer:** Database buffer pools (like PostgreSQL) favor **CLOCK / CLOCK-Sweep** because fixed-size 8 KB pages need near-zero per-page metadata and lock-free read-bit setting. Application caches favor **W-TinyLFU** because object payloads are larger and scan resistance + skewed hit ratios matter most.
- **Go Deeper:** ARC adapts well between recency and frequency without tuning, but requires maintaining two ghost lists ($B_1, B_2$), whereas W-TinyLFU's Count-Min Sketch uses far less memory than ghost key references.
- **Common Trap:** Claiming ARC is always better than W-TinyLFU; benchmarks in the Caffeine paper show W-TinyLFU matches or beats ARC with significantly lower metadata overhead.
</details>

---

## 10. Further Reading
- [Caffeine Efficiency & W-TinyLFU Design](https://github.com/ben-manes/caffeine/wiki/Efficiency)
- [TinyLFU: A Highly Efficient Cache Admission Policy (Einziger, Friedman, Manes)](https://arxiv.org/abs/1512.00727)
- [07 — Cache Failure Modes Taxonomy](./07-cache-failure-modes-taxonomy.md)

---

**Navigation:** [Prev: Eviction Policies](./05-eviction-policies.md) | [Module Index](./README.md) | [Next: Cache Failure Modes Taxonomy](./07-cache-failure-modes-taxonomy.md)
