# Cache Stampede & Thundering Herd

> When a hot key expires or a cache node restarts, thousands of concurrent requests miss simultaneously and stampede the origin database—unless you coalesce misses with single-flight, XFetch, or leases.

| Metadata | Value |
| :--- | :--- |
| **Category** | Caching |
| **Level** | Intermediate |
| **Prerequisites** | [Cache Patterns](./01-cache-patterns.md), [Invalidation Strategies](./03-invalidation-strategies.md) |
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
- **Plain-English Definition:** A **cache stampede** (or **thundering herd**) happens when a popular cached item expires (or is evicted/missing) and hundreds or thousands of concurrent requests all see a cache miss at the exact same millisecond and stampede the origin database to recompute the exact same value.
- **Formal Precision:** For a hot key $k$ receiving arrival rate $\lambda$ requests/sec with origin recomputation latency $T_{\text{origin}}$, an uncoordinated miss triggers $N \approx \lambda \cdot T_{\text{origin}}$ redundant origin executions in parallel, multiplying origin CPU and connection usage by $N\times$.
- **Why It Exists:** Standard Cache-Aside treats every miss independently. Under high concurrency or slow DB queries, those redundant misses exhaust DB connection pools and trigger cascading timeouts.

---

## 2. Intuition & Mental Model
- **Without Coalescing (The Stampede):** 1,000 fans walk up to an empty bulletin board at the same second. All 1,000 run into the principal's office simultaneously to ask the exact same question.
- **Single-Flight Coalescing:** The first fan goes into the office; the other 999 wait in the hallway. When the first fan comes out with the answer, all 999 get a copy and leave.
- **Probabilistic Early Expiration (XFetch):** Every time someone reads the bulletin board near the end of its valid time, they roll a weighted die. One lucky reader notices it's *almost* expired and quietly fetches a fresh copy *before* the old one disappears—so the board is never empty.
- **Leases:** The cache hands a temporary "token" (lease) to the *first* caller on a miss, telling everyone else to wait `50 ms` or use stale data instead of slamming the DB.

---

## 3. How It Works Inside

### Three Core Defenses

```mermaid
flowchart LR
    R1[1000 Concurrent Misses for Key k] --> SF{Single-Flight / Lease Gate}
    SF -->|1 Winner| DB[(Origin DB: 1 Query)]
    SF -->|999 Waiters| WAIT[Wait on Shared Future / Short Backoff]
    DB -->|Populate Cache + Broadcast| WAIT
    WAIT --> RESP[1000 Responses Returned]
```

*Legend: Request coalescing (single-flight) collapses N concurrent misses for the same key into 1 origin call and fans the result out to all waiting callers.*

1. **Single-Flight Coalescing (Per-Process or Edge):**
   - An in-process map tracks `in_flight[key] -> Future`. Concurrent callers on the *same* app pod (or CDN PoP with Request Collapsing) await the single shared `Future`.
   - *Limitation:* If you have `100` app pods and no distributed lock/lease, single-flight still allows up to `100` origin calls (1 per pod)—still a massive improvement over `10,000`, and often combined with L2 leases.
2. **Distributed Mutex / Leases:**
   - On a cache miss, the cache returns a `lease` token to the first client; subsequent clients within a short window (`e.g. 50 ms`) receive a `retry-after` / `hold` signal or stale value.
3. **Probabilistic Early Expiration (XFetch):**
   - Each reader checks:
     $$\text{now} - \Delta \cdot \beta \cdot \ln(\text{rand}(0, 1)) \ge \text{expiry}$$
     where $\Delta$ is the last recomputation time and $\beta > 0$ tunes aggressiveness (typically `1.0`). As `now` approaches `expiry`, the probability that *one* reader refreshes early approaches 1, while others still get the valid cached value.

---

## 4. Worked Math / Estimation / Simulation

### Thundering Herd Simulation: Uncoalesced vs. Single-Flight
Consider a single hot key receiving **1,000 concurrent requests** during the `50 ms` window while it is expired and recomputed at the origin (`T_origin = 50 ms`).

From `E:\Learning\SD-scratch\sim_results.json` (`thundering_herd`, `"simulation, illustrative"`):

| Strategy | Concurrent Misses | Origin Calls (`"simulation, illustrative"`) | Total Origin CPU Time (`"simulation, illustrative"`) | Speedup / Load Saved |
| :--- | :---: | :---: | :---: | :---: |
| **No Coalescing** | `1,000` | `1,000` | `50,000 ms` (`50 s` CPU) | `1x` (baseline melt) |
| **Single-Flight Coalescing** | `1,000` | `1` | `50 ms` (`0.05 s` CPU) | **1,000x** reduction |

### Synchronized TTL Jitter Math
If `10,000` keys are warmed at `t = 0` with identical `TTL = 3600s`, all `10,000` expire at `t = 3600s` (a **batch stampede**).
- Adding `±15%` uniform jitter (`TTL = 3060s` to `4140s`) spreads those `10,000` expirations over `1,080` seconds (`~9.2` expirations/sec instead of `10,000` in 1 second).

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)
- **1x Load:** TTL jitter + per-process single-flight keeps origin CPU flat.
- **10x Load:**
  - **What saturates first:** If you have 50 app pods, per-pod single-flight still sends up to 50 concurrent queries per expired hot key.
  - **Adaptation:** Add **XFetch** (probabilistic early refresh) or **distributed leases** at L2, and enable **CDN Origin Shield / Request Collapsing** for public endpoints.
- **100x Load:**
  - **What saturates first:** Waiters in single-flight pile up in app memory (`10,000` goroutines/promises waiting on 1 slow DB call), or the 1st-winner pod crashes/times out, causing all 10,000 waiters to retry simultaneously (**retry stampede**).
  - **Adaptation:** Serve **stale-while-revalidate** (return slightly expired value immediately while 1 background worker refreshes), cap max waiters per key, and use bounded timeouts + circuit breakers.

---

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Hot-Key Expiry Stampede** | Sudden 1-second DB CPU spike to 100% | Popular key TTL hits 0 under high concurrency | Use **XFetch**, **leases**, or **stale-while-revalidate** |
| **Synchronized Batch Expiry** | Periodic spikes every `N` minutes | Cron job or deploy warms thousands of keys with identical TTL | Add **TTL jitter** (`±10–20%`) on every `SET` |
| **Single-Flight Leader Failure** | All coalesced callers fail together, then retry in lockstep | The 1 leader query hits a transient error or timeout | Add **hedged/timeout fallback** (release wait lock after short timeout), return stale value if available, jitter client retries |
| **Stuck Distributed Lock** | Key stays uncached for 30s+ while callers block | Pod holding Redis `SET NX` lock crashes before releasing it | Always set a **short lease TTL** (`e.g. 2–5s`) on the lock and never block readers indefinitely |

---

## 7. Trade-Offs & Alternatives

| Option | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **TTL Jitter** | Trivial (1 line of code); prevents synchronized batch expiry | Does not protect a single ultra-hot key | Always—baseline hygiene for every cache |
| **Single-Flight (In-Process)** | Zero extra infra; collapses per-pod concurrency `1000:1` | Only coalesces within 1 pod; leader failure affects waiters | Expensive DB/API calls inside each app instance |
| **XFetch (Probabilistic Early Refresh)** | Zero waiting on hot keys; no distributed locks needed | Needs recompute duration $\Delta$ metadata; ineffective for cold/warm keys | Ultra-hot keys where `TTL` expiry would hurt p99 latency |
| **Distributed Leases (L2)** | Protects origin across *all* pods (`N` pods -> `1` DB call) | Extra coordination round-trip; must handle dead lease holders | Large fleets (`> 50` pods) hitting expensive origin queries |
| **Stale-While-Revalidate** | Zero user-facing latency spike; immune to slow origin | Serves slightly stale data during refresh window | Feeds, catalogs, CDN/Edge responses where brief staleness is fine |

---

## 8. When to Use (and When NOT to Use)
- **Always** use TTL jitter.
- **Use Single-Flight + Stale-While-Revalidate** for hot keys where a `50–500 ms` recomputation pause would violate p99 SLOs.
- **Do NOT use Single-Flight across different authorization contexts** (e.g., keying only by `endpoint` instead of `endpoint + user_id` or `tenant_id`—otherwise User B gets User A's coalesced response!).

---

## 9. Interview Questions

<details>
<summary>1. [Basic] What is the difference between TTL jitter and single-flight coalescing?</summary>

- **Concise Answer:** **TTL jitter** spreads out when *different* keys expire so they don't all miss together; **single-flight** collapses concurrent misses for the *same* key into one origin call.
- **Go Deeper:** You need both. If 10,000 users' caches expire at 12:00:00, TTL jitter fixes that. If 10,000 users all request the *same* celebrity profile at 12:00:00 when it expires, TTL jitter does nothing—you need single-flight, XFetch, or a lease.
- **Common Trap:** Thinking TTL jitter alone stops a stampede on a single hot key.
</details>

<details>
<summary>2. [Intermediate] How does XFetch (probabilistic early expiration) avoid using distributed locks?</summary>

- **Concise Answer:** Each reader independently runs a randomized check weighted by remaining TTL and recomputation cost ($\Delta$); as expiry nears, one reader triggers an early refresh while the cached value is still valid for everyone else.
- **Go Deeper:** Because the old value is still in cache during the early refresh, other concurrent readers continue getting instant cache hits instead of blocking on a lock or hitting the DB.
- **Common Trap:** Using XFetch on low-QPS keys—if nobody reads the key in the final seconds before TTL, it expires normally and falls back to a standard miss (which is fine, since low-QPS keys don't stampede anyway).
</details>

<details>
<summary>3. [Intermediate] You added Go `singleflight` (or Java `CompletableFuture` coalescing) in your app pods, but during a flash crowd the DB still gets 200 simultaneous queries for one expired key. Why?</summary>

- **Concise Answer:** In-process single-flight only coalesces requests landing on the *same* app pod; with 200 pods behind a round-robin load balancer, each pod still sends 1 origin query.
- **Go Deeper:** To collapse 200 pods down to 1 origin query, you need **L2 distributed leases** (e.g., Memcache/Redis lease), **consistent hashing at the LB** so the same key routes to the same pod, or **CDN/Origin Shield** coalescing in front of the fleet.
- **Common Trap:** Forgetting that in-process single-flight is per-JVM/per-process, not cluster-wide.
</details>

<details>
<summary>4. [Advanced] What happens if the single-flight leader request hangs for 10 seconds on a slow DB query?</summary>

- **Concise Answer:** All coalesced callers block for 10 seconds, exhausting app worker threads/connections and potentially timing out together.
- **Go Deeper:** Always pass a **context timeout** independent of the first caller's cancellation (if Caller 1 disconnects after `100 ms`, don't cancel the shared DB fetch for Callers 2–999 unless all callers cancel!), and cap the wait time or fall back to stale data.
- **Common Trap:** Canceling the shared single-flight work when the *first* client disconnects, causing every waiting client to fail and retry.
</details>

<details>
<summary>5. [Advanced / Spike] A negative cache entry (`key -> NOT_FOUND`) expires during a DDoS/bot spike targeting non-existent IDs. How do you prevent a stampede on the DB?</summary>

- **Concise Answer:** Combine **single-flight coalescing** with a **Bloom filter** in front of the cache/DB so non-existent IDs are rejected in RAM before ever touching the DB.
- **Go Deeper:** Negative caching with a short TTL (`30–60s`) stops repeated lookups for a single bogus ID, while single-flight stops concurrent misses on expiry. For millions of random bogus IDs (cache penetration), see [08-caching-pitfalls.md](./08-caching-pitfalls.md).
- **Common Trap:** Caching `NOT_FOUND` with a multi-hour TTL, which breaks legitimate newly created items unless you invalidate on create.
</details>

---

## 10. Further Reading
- [Optimal Probabilistic Cache Stampede Prevention (Vattani, Chierichetti, Lowenstein — VLDB 2015, XFetch)](https://cseweb.ucsd.edu/~avattani/papers/cache_stampede.pdf)
- [Go `golang.org/x/sync/singleflight` Package](https://pkg.go.dev/golang.org/x/sync/singleflight)

---

**Navigation:** [Prev: 03 Invalidation Strategies](./03-invalidation-strategies.md) | [Module Index](./README.md) | [Next: 05 Hot Keys & Hot Partitions](./05-hot-keys-and-hot-partitions.md)
