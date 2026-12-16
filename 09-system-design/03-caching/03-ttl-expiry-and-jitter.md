# TTL, Expiry Mechanics, and Jitter `[code]`

> How Time-To-Live (TTL) bounds staleness, how cache engines reclaim expired memory, and why jitter plus soft/hard TTLs prevent synchronized expiration avalanches.

| Metadata | Value |
| :--- | :--- |
| **Category** | Caching |
| **Level** | Intermediate |
| **Prerequisites** | [Write Patterns](./02-write-patterns.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [What It Is & Why It Exists](#1-what-it-is--why-it-exists)
2. [Intuition & Mental Model](#2-intuition--mental-model)
3. [How It Works Inside: Expiry Mechanics & Soft/Hard TTL](#3-how-it-works-inside-expiry-mechanics--softhard-ttl)
4. [Choosing TTLs, Absolute vs. Sliding, and Jitter](#4-choosing-ttls-absolute-vs-sliding-and-jitter)
5. [Worked Simulation: Synchronized Expiry vs. Jitter](#5-worked-simulation-synchronized-expiry-vs-jitter)
6. [Implementation Sketch (Node.js)](#6-implementation-sketch-nodejs)
7. [Scaling Behaviour (1x -> 10x -> 100x)](#7-scaling-behaviour-1x---10x---100x)
8. [Failure Modes & Traffic Spike Behaviour](#8-failure-modes--traffic-spike-behaviour)
9. [Trade-Offs & Alternatives](#9-trade-offs--alternatives)
10. [When to Use (and When NOT to Use)](#10-when-to-use-and-when-not-to-use)
11. [Interview Questions](#11-interview-questions)
12. [Further Reading](#12-further-reading)

---

## 1. What It Is & Why It Exists

A **Time-To-Live (TTL)** is an expiration deadline attached to a cached entry. Even when you have explicit invalidation on writes, TTL serves two critical safety roles:
1. **Bounded staleness:** Guarantees that missed invalidation events (network blips, dropped Pub/Sub messages, manual DB hotfixes) self-heal within `TTL` seconds.
2. **Bounded memory:** Automatically ages out cold/one-time keys so memory isn't permanently occupied by stale long-tail entries.

---

## 2. Intuition & Mental Model

Think of **milk carton expiration dates** in a grocery store:
- **Absolute TTL:** "Expires 7 days after bottling," regardless of how many people look at it.
- **Sliding TTL:** "Expires 7 days after the last time someone opened the fridge" (great for user sessions, dangerous if a key is read every 6 days and never refreshes its underlying data).
- **Jitter:** If every carton on the shelf expires at `00:00:00` on Friday, `10,000` customers all demand fresh milk at the exact same second. Staggering expiration dates by `±20%` spreads the restocking load smoothly across time.

---

## 3. How It Works Inside: Expiry Mechanics & Soft/Hard TTL

### 3.1 Passive vs. Active Expiry (Redis / Valkey)
Cache engines do **not** run a separate `O(N)` timer thread for every key (that would burn CPU). Instead, Redis/Valkey combines two mechanisms:
- **Passive (Lazy) Expiry:** When a client calls `GET key`, Redis checks the key's expire timestamp. If `now >= expiresAt`, it deletes the key synchronously and returns `nil`.
- **Active (Probabilistic) Expiry:** Periodically (`10` times per second by default), Redis samples a small random batch of keys with TTLs, deletes any that are expired, and if `> 25%` of the sample was expired, repeats immediately until expired ratio drops below `25%`.
- **Memory lag caveat:** If you write `10M` keys with a `1`-hour TTL and never read them again, passive expiry never triggers and active sampling takes time to sweep them—so memory usage remains elevated until active sampling catches up or `maxmemory` eviction kicks in.

### 3.2 Soft TTL vs. Hard TTL

```mermaid
flowchart LR
    R["Read Request"] --> C{"now < softExp?"}
    C -->|"Yes"| F["Return Fresh Value"]
    C -->|"No"| H{"now < hardExp?"}
    H -->|"Yes"| S["Return Stale + Async Refresh"]
    H -->|"No (Expired/Deleted)"| M["Sync Origin Load"]
```

*Legend: `softExp` is a logical timestamp inside the cached payload; `hardExp` is the actual Redis/Valkey `EX` key TTL (`hardExp > softExp`).*

- **Why separate Soft and Hard TTL?** If you only set a Redis `EX 300`, at `t = 300s` Redis **deletes** the key—meaning the cache has *nothing* to serve during a DB slowness or SWR window.
- By storing `{ value, softExp: now + 300s }` with Redis `EX 3600` (`hardExp`), the value stays available in RAM for `SWR` and `Stale-If-Error` while refreshing cleanly at `300s`.

---

## 4. Choosing TTLs, Absolute vs. Sliding, and Jitter

### 4.1 Choosing the Right TTL
Balance three constraints:
- **Staleness SLA:** Can the business show a `5`-minute-old product rating? (`TTL = 300s`). A `5`-minute-old stock price? (No—`TTL = 1–5s` or pub/sub).
- **Origin capacity:** Smaller TTLs increase miss QPS (`miss_qps ≈ hot_keys / TTL` for cold-ish keys, or `1/TTL` refresh rate per hot key under coalescing).
- **Compliance / Privacy:** Session tokens, revoked permissions, and PII deletions often mandate strict upper bounds on TTL.

### 4.2 Absolute vs. Sliding Expiry

| Expiry Mode | Mechanism | Pros | Cons | Best For |
| :--- | :--- | :--- | :--- | :--- |
| **Absolute TTL** | Fixed `expiresAt = createdAt + ttl` | Predictable max staleness; simple | Hot keys still expire and must reload | Catalogs, API responses, configs |
| **Sliding TTL** | Reset `expiresAt = now + ttl` on every hit (`GETEX`) | Active sessions stay warm indefinitely | **Starvation of freshness:** hot keys never refresh from DB; memory held forever | User auth sessions, shopping carts (with a **max absolute cap**, e.g., 7 days) |

### 4.3 TTL Jitter
Never set identical fixed TTLs (e.g., `EX 300`) during a cache warm-up, deploy, or batch job. Add **proportional random jitter** (commonly `±10%` to `±20%`):

$$\text{ttl}_{\text{jittered}} = \text{baseTTL} + \text{random}(-\alpha \cdot \text{baseTTL},\; +\alpha \cdot \text{baseTTL})$$

---

## 5. Worked Simulation: Synchronized Expiry vs. Jitter

In our Node.js `v24.11.1` avalanche simulation (`sdc_results.json`, `"simulation, illustrative"`), `10,000` keys are warmed at `t = 0` with a base TTL of `300s`:

| Strategy | Expiry Window | Peak Expirations / Second | Peak Reduction |
| :--- | :--- | :--- | :--- |
| **Fixed TTL (`300s`)** | `[300s, 300s]` (`1s` spike) | **`10,000 keys/sec`** | `1x` (baseline) |
| **Jittered TTL (`300s ± 20%`)** | `[240s, 359s]` (`120s` spread) | **`109 keys/sec`** | **`91.7x` lower peak** |

*Takeaway:* A single line of jitter math cuts peak expiration-driven origin load by nearly two orders of magnitude.

---

## 6. Implementation Sketch (Node.js)

> Per `SDC-ADR-001` & `SDC-ADR-003`: verified pure-logic Node.js `v24.11.1` patterns.

```js
// 1. Proportional TTL Jitter (e.g., 300s +/- 20% => [240, 360])
function jitteredTtl(baseTtlSec, jitterRatio = 0.2) {
  const delta = baseTtlSec * jitterRatio;
  const offset = (Math.random() * 2 - 1) * delta;
  return Math.max(1, Math.round(baseTtlSec + offset));
}

// 2. Soft + Hard TTL Writer
async function setWithSoftHardTtl(redis, key, value, softTtlSec, hardTtlSec) {
  const softTtlJit = jitteredTtl(softTtlSec, 0.2);
  const envelope = {
    value,
    softExp: Date.now() + softTtlJit * 1000,
  };
  await redis.set(key, JSON.stringify(envelope), 'EX', hardTtlSec);
}

// 3. Sliding TTL with Hard Absolute Cap (for sessions)
async function getSlidingWithCap(redis, key, slidingSec) {
  const raw = await redis.get(key);
  if (!raw) return null;
  const session = JSON.parse(raw);
  const remainingCapSec = Math.floor((session.maxExpiresAt - Date.now()) / 1000);
  if (remainingCapSec <= 0) {
    await redis.del(key);
    return null;
  }
  const nextTtl = Math.min(slidingSec, remainingCapSec);
  await redis.expire(key, nextTtl); // Refresh sliding window without exceeding max cap
  return session;
}
```

---

## 7. Scaling Behaviour (1x -> 10x -> 100x)

| Load Tier | Fixed TTL Behaviour | Jitter + Soft/Hard TTL Behaviour |
| :--- | :--- | :--- |
| **1x** | Occasional small spikes if a batch job warmed keys together. | Flat origin QPS. |
| **10x** | Warm-up cohorts expire together, causing periodic `10x` DB CPU saws. | Smooth background refreshes (`~1/120th` per second with `±20%` jitter). |
| **100x (Flash Crowd)** | **Cache Avalanche:** synchronized expiry of `10,000+` hot keys triggers `100x` miss storm, crashing DB. | Soft TTL triggers coalesced async refreshes; Hard TTL ensures stale fallback stays in RAM. |

---

## 8. Failure Modes & Traffic Spike Behaviour

See [Cache Failure Modes Taxonomy](./07-cache-failure-modes-taxonomy.md) for canonical definitions.

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Cache Avalanche (Sync Expiry)** | Periodic DB CPU spikes every `N` minutes. | Bulk warm-up or deploy set identical fixed TTLs on all keys. | Add `±20%` TTL jitter; stagger warm-up jobs. |
| **Memory Bloat from Unread TTLs** | Redis hits `maxmemory` even though most keys are logically expired. | Millions of keys expired without being read (lazy expiry didn't run) faster than active sampling. | Set `maxmemory-policy volatile-lru` / `allkeys-lfu`; use shorter TTLs for one-time keys. |
| **Clock Skew Across App Nodes** | Soft TTL evaluated inconsistently between producers and readers. | App servers have drifted wall clocks (`Date.now()`) when embedding `softExp`. | Sync NTP across nodes, or use Redis server `TIME` / relative TTLs (`TTL key`). |
| **Sliding Expiry Never Refreshes Data** | Hot user sees stale permissions forever. | Every read resets `EXPIRE`, so key never expires. | Use sliding TTL **only** for session state (with a max cap), or pair with explicit invalidation. |

---

## 9. Trade-Offs & Alternatives

| Option | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **Short Fixed TTL (`5–30s`) + Jitter** | Simple, zero invalidation infra | Lower hit ratio on medium-traffic keys | Rapidly changing feeds, dashboards |
| **Long TTL (`1h`) + Explicit Invalidation** | High hit ratio (`> 95%`), low origin load | Requires reliable `DEL` / CDC pipeline | User profiles, product catalogs |
| **Soft TTL + Hard TTL (SWR)** | Flat `p99`, resilient to origin outages | Extra payload bytes (`softExp`), stale reads during refresh | High-traffic read APIs prioritizing latency & availability |

---

## 10. When to Use (and When NOT to Use)

- **Always use TTLs** on derived/cached data as a safety net—even when you have event-driven invalidation.
- **Always add jitter** (`±10%–20%`) when caching batches or warming caches.
- **Do NOT rely on TTL alone** for security-critical revocations (e.g., compromised API keys, banned users)—use explicit invalidation or short-lived tokens + revocation lists.

---

## 11. Interview Questions

<details>
<summary>1. [Basic] Why shouldn't you set `EX 3600` on 50,000 keys during a startup cache-warming script?</summary>

- **Concise Answer:** All `50,000` keys will expire at the exact same second 1 hour later, creating a synchronized **Cache Avalanche** against your database.
- **Go Deeper:** Adding `±20%` jitter (`2880s–4320s`) spreads those `50,000` expirations over `24` minutes (`~35/s` instead of `50,000/s`—a `~90x+` peak reduction, matching our `91.7x` simulation result).
- **Common Trap:** Thinking "the cache is warm now, so we're safe," ignoring what happens one TTL period later.
</details>

<details>
<summary>2. [Intermediate] How does Redis expire keys without scanning the entire keyspace every millisecond?</summary>

- **Concise Answer:** It uses **passive expiry** (delete on `GET` if expired) plus **active probabilistic sampling** (sample a small random set of TTL keys `10` times/sec, deleting expired ones and repeating if `> 25%` were expired).
- **Go Deeper:** Because active expiry is probabilistic, expired keys that are never read again can linger in RAM temporarily. If `> 25%` of keys expire simultaneously, Redis's active loop can also consume extra CPU cycles cleaning them up.
- **Common Trap:** Assuming Redis guarantees immediate memory reclamation at the exact millisecond a key's TTL hits `0`.
</details>

<details>
<summary>3. [Intermediate] What is the difference between Soft TTL and Hard TTL, and why do you need both?</summary>

- **Concise Answer:** **Soft TTL** is a logical timestamp inside the cached value that triggers an async refresh; **Hard TTL** is the store's actual eviction/deletion deadline (`Hard > Soft`).
- **Go Deeper:** If you only had a Hard TTL, the cache engine would delete the key upon expiry, forcing callers to wait synchronously on the DB (and leaving nothing to serve if the DB is down). Keeping the value until Hard TTL enables `SWR` and `Stale-If-Error`.
- **Common Trap:** Putting `softExp` in the payload while setting Redis `EX` equal to `softTtl`—which deletes the key right when you needed it for stale serving.
</details>

<details>
<summary>4. [Advanced] You use a sliding TTL of 30 minutes for user sessions. How could an attacker or bug keep a revoked session alive forever?</summary>

- **Concise Answer:** Any automated script or polling client that hits the API every `29` minutes resets the `30`-minute sliding TTL indefinitely.
- **Go Deeper:** Always pair sliding TTLs with an **absolute maximum lifetime** (`maxExpiresAt`, e.g., `7` days) and explicit `DEL` on logout/password reset/ban.
- **Common Trap:** Treating sliding TTL as equivalent to "expires in 30 minutes" without bounding total session lifetime.
</details>

<details>
<summary>5. [Curveball] You set `Soft TTL = 60s`, `Hard TTL = 3600s` on a Redis cluster, and your app pods have 90 seconds of NTP clock skew. What breaks?</summary>

- **Concise Answer:** Nodes with clocks `90s` ahead see freshly written entries (`softExp = now + 60s`) as *already stale* and immediately trigger redundant background refreshes on every read.
- **Go Deeper:** Conversely, nodes `90s` behind serve stale data for `150s` before refreshing. Fix by either keeping NTP tightly synced (`< 100 ms` skew), or querying Redis `TTL key` (server-side monotonic clock) rather than comparing `Date.now()` across app nodes.
- **Common Trap:** Embedding wall-clock timestamps across distributed app servers without considering clock drift.
</details>

---

## 12. Further Reading
- [Redis `EXPIRE` Documentation](https://redis.io/docs/latest/commands/expire/)
- [Cache Failure Modes Taxonomy](./07-cache-failure-modes-taxonomy.md)

---

**Navigation:** [Prev: Write Patterns](./02-write-patterns.md) | [Module Index](./README.md) | [Next: Invalidation Strategies](./04-invalidation-strategies.md)
