# Anatomy of a Traffic Spike (System Design Pattern)

> Every traffic spike has a distinct arrival shape, predictability, and amplification mechanism; matching the wrong defense (e.g., autoscaling for a 5-second thundering herd) guarantees an outage.

| Metadata | Value |
| :--- | :--- |
| **Category** | Reliability & Unexpected Traffic |
| **Level** | Beginner |
| **Prerequisites** | [Back-of-the-Envelope Estimation](../00-foundations/03-back-of-the-envelope-estimation.md), [Little's Law](../00-foundations/05-latency-throughput-bandwidth-and-littles-law.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [The Problem](#1-the-problem)
2. [Forces & Constraints](#2-forces--constraints)
3. [The Pattern & Diagram](#3-the-pattern--diagram)
4. [Step-by-Step Flow](#4-step-by-step-flow)
5. [Worked Simulation / Numbers & Behaviour Under Traffic Spikes](#5-worked-simulation--numbers--behaviour-under-traffic-spikes)
6. [Where It Breaks](#6-where-it-breaks)
7. [Variants & Combining with Other Patterns](#7-variants--combining-with-other-patterns)
8. [Real-World Examples (DOCUMENTED / INFERRED)](#8-real-world-examples-documented--inferred)
9. [Interview Questions](#9-interview-questions)
10. [Further Reading](#10-further-reading)

---

## 1. The Problem
Most systems are sized for a predictable diurnal curve (e.g., `3x` peak-to-average). When traffic jumps `10x` to `100x` in seconds or minutes, engineers often reach for a single hammer—usually "add autoscaling"—only to watch the system collapse before a single new instance passes health checks.

The root issue is that **not all spikes are alike**. A 100x spike caused by a **scheduled concert ticket drop** has completely different properties from a 100x spike caused by a **self-inflicted retry storm** or a **cache-expiration thundering herd**:
- **Flash crowds** arrive in seconds from real humans clicking a breaking-news link.
- **Viral content** concentrates 90%+ of reads onto a single hot key or partition.
- **Scheduled live events & premieres/sales** create a vertical wall of concurrent connections at `T=0`.
- **Thundering herds & retry storms** are *amplified* spikes where a small hiccup multiplies backend QPS by `3x–81x`.
- **DDoS, misbehaving clients, and internal batch jobs** exhaust shared pools without delivering user value.

Without a taxonomy that maps each spike type to its **time-to-peak**, **key skew**, **predictability**, and **primary defense layer**, teams build expensive defenses that fail at the exact moment they are needed.

---

## 2. Forces & Constraints
- **Autoscaling Lag vs. Spike Rise Time:** Provisioning new containers/VMs, pulling images, warming JIT/caches, and passing readiness checks takes **60–300 seconds**. Flash crowds, thundering herds, and ticket drops peak in **0.5–10 seconds**.
- **Read-Heavy vs. Write-Heavy Amplification:** Cacheable read spikes (viral video/article) can be absorbed 99%+ at the CDN/cache edge; write spikes (checkout, likes, bids, telemetry) hit origin databases and locks directly.
- **External vs. Self-Inflicted Load:** Blocking external users hurts revenue; blocking self-inflicted load (unbounded retries, unthrottled batch backfills, polling loops) is pure reliability gain.
- **Uniform vs. Skewed Key Distribution:** A `10x` global QPS spike spread evenly across 100 shards is `10x` per shard; a `10x` spike aimed at *one celebrity's profile* is `1,000x` on a single shard.

---

## 3. The Pattern & Diagram
Classify every incoming spike along two axes—**Origin (External vs. Internal/Amplified)** and **Rise Time (Instant `< 10s` vs. Gradual `> 2m`)**—and route it to the earliest layer capable of absorbing or shaping it.

```mermaid
flowchart TD
    S["Traffic Spike Event"] --> E{"External or Internal?"}
    E -->|External| EXT["External Spike"]
    E -->|Internal / Amplified| INT["Internal / Amplified"]

    EXT --> DDoS["DDoS / Bot Flood -> Edge WAF + Rate Limit"]
    EXT --> Flash["Flash Crowd / Viral -> CDN + Single-Flight + L1 Cache"]
    EXT --> Drop["Premiere / Ticket Drop -> Virtual Waiting Room + Pre-Warm"]
    EXT --> Live["Scheduled Live Event -> Pre-Scale + Edge HLS/DASH"]

    INT --> Herd["Thundering Herd -> Request Coalescing + Jittered TTL"]
    INT --> Retry["Retry Storm -> Exp Backoff + Full Jitter + Retry Budget"]
    INT --> Client["Misbehaving Client -> Per-Tenant Quota + 429"]
    INT --> Batch["Internal Batch Job -> Low-Priority Shedding + Off-Peak"]
```

**Legend:** Solid arrows trace spike classification from trigger to primary mitigation layer; edge defenses absorb external floods while coalescing, jitter, and priority shedding contain internal amplification.

---

## 4. Step-by-Step Flow
The nine canonical spike archetypes behave differently across the request lifecycle:

| Archetype | Rise Time | Predictable? | Skew | Primary Defense |
| :--- | :--- | :--- | :--- | :--- |
| **1. Flash Crowd** | Seconds–Minutes | No | Medium–High | CDN, edge cache, load shedding |
| **2. Viral Content** | Minutes–Hours | No | Extreme (1 hot key) | CDN, L1 local cache, key salting |
| **3. Scheduled Live Event** | Minutes before start | Yes | High (shared stream) | Pre-warming, CDN broadcast, cell isolation |
| **4. Premieres / Flash Sales** | `< 1 second` at `T=0` | Yes | Extreme (inventory row) | Virtual waiting room, admission control |
| **5. Thundering Herd** | Milliseconds | Semi (TTL expiry) | Extreme (1 expired key) | Single-flight coalescing, jittered TTL |
| **6. Retry Storm** | Seconds | No (triggered by blip) | Uniform or per-dep | Full jitter, retry budgets, circuit breakers |
| **7. DDoS (L3/L4/L7)** | Seconds | No | Random or targeted | Anycast scrubbing, WAF, PoW/challenge |
| **8. Misbehaving Clients** | Seconds–Minutes | No | Single tenant/IP | Per-key rate limit, `429 Retry-After` |
| **9. Internal Batch Jobs** | Instant (cron start) | Yes | Broad table scans | Priority tiering (`NON_CRITICAL`), rate cap |

1. **Identify the shape early:** Check whether the surge is **global** (all endpoints), **key-skewed** (one item/user), **client-skewed** (one ASN/API key), or **error-correlated** (rising `5xx` + rising QPS = retry storm).
2. **Stop self-inflicted amplification first:** Shed `NON_CRITICAL` internal batch traffic and trip circuit breakers / retry budgets before dropping paying external users.
3. **Absorb cacheable reads at the perimeter:** Serve stale-while-revalidate or coalesce concurrent misses (`singleflight`) so 1,000 identical misses become 1 origin call.
4. **Shape or shed uncacheable writes:** Use token-bucket rate limits for fairness, bounded queues for short bursts, and virtual waiting rooms when demand exceeds write capacity by `10x–100x`.

---

## 5. Worked Simulation / Numbers & Behaviour Under Traffic Spikes
Using the baseline capacity math from [`E:\Learning\SD-scratch\sim_results.json`](file:///E:/Learning/SD-scratch/sim_results.json) (`10M` DAU, `20` requests/user/day):
- **Steady-State Average:** `(10,000,000 * 20) / 86,400 s = 2,314.8 QPS`
- **Normal Diurnal Peak (`3x`):** `6,944.4 QPS`
- **Unexpected Spike (`10x`):** `23,148.1 QPS`
- **Extreme Flash/Drop Spike (`100x`):** `231,481 QPS`

### Behaviour Under 10x and 100x Load
- **10x Load (`~23,148 QPS`):**
  - By Little's Law (`L = lambda * W`), if service latency stays at `10 ms`, in-flight concurrency is `231.5` requests. If downstream saturation pushes latency to `200 ms`, concurrency jumps `20x` to `4,629.6` requests—exhausting typical `1,000`-connection DB pools.
  - **Cacheable flash crowd:** With a `99%` CDN hit rate, origin sees only `231.5 QPS` (well below steady state!).
  - **Uncacheable write spike / retry storm:** Without load shedding, queues grow unboundedly, tail latency spikes to tens of seconds, and clients time out and retry—turning `10x` into `30x–40x`.
- **100x Load (`~231,481 QPS`):**
  - **Autoscaling alone fails:** Even if HPA triggers at `t=30s` and scales pods `10x` by `t=180s`, the system has already been overwhelmed for 3 minutes, and the database tier still cannot scale `100x` horizontally on demand.
  - **Survival requires multi-layer absorption:** Edge WAF/CDN drops bots and serves cached reads (`~90–99%`), Virtual Waiting Rooms hold excess `T=0` buyers outside the core, and `CRITICAL` priority shedding protects active checkouts/playback while dropping `NON_CRITICAL` telemetry.

---

## 6. Where It Breaks
- **Misdiagnosing a Retry Storm as Organic Growth:** Scaling up app servers during a DB-induced retry storm adds *more* callers hammering the struggling database, accelerating the outage.
- **Cron-Aligned Batch Jobs & TTL Expirations:** Scheduling nightly jobs at `00:00 UTC` or setting uniform `3600s` cache TTLs creates artificial `10x` spikes every hour/midnight.
- **Unbounded Queues:** Buffering a `100x` spike in memory or Kafka without deadlines causes OOM crashes or serves stale responses after the user has already abandoned the page.

---

## 7. Variants & Combining with Other Patterns
- **Flash Crowd / Viral:** Combine [Layers That Absorb Traffic](./02-layers-that-absorb-traffic.md) + [Request Coalescing & Single-Flight](./03-request-coalescing-and-single-flight.md).
- **Premieres / Ticket Drops:** Combine [Virtual Waiting Rooms](./07-virtual-waiting-rooms-and-queueing-users.md) + [Rate Limiting](./06-rate-limiting-quotas-and-fairness.md).
- **Retry Storms & Batch Contention:** Combine [Load Shedding](./04-load-shedding-and-admission-control.md) + [Priority Shedding](./05-priority-and-criticality-based-shedding.md).

---

## 8. Real-World Examples (DOCUMENTED / INFERRED)
- **DOCUMENTED (Google SRE Book, Ch. 21, 2016):** Google documents how overload causes cascading failures when servers spend CPU processing requests that have already timed out at the client, and prescribes early load shedding and client-side throttling (`https://sre.google/sre-book/handling-overload/`).
- **DOCUMENTED (Netflix TechBlog, 2020–2021):** Netflix documents post-outage "recovery waves" where millions of client devices simultaneously reconnect and issue background prefetch calls, requiring prioritized load shedding at Zuul and PlayAPI (`https://netflixtechblog.com/`).
- **INFERRED:** During major concert ticket drops or sneaker releases, `95%+` of `T=0` requests are shed or held at the edge virtual waiting room before touching inventory databases, because relational row-level locks on a single event SKU cannot scale `100x`.

---

## 9. Interview Questions
<details>
<summary>1. Your dashboard shows QPS jumped 8x and 5xx errors jumped 20x in 15 seconds. Should you immediately trigger emergency autoscaling?</summary>

No—first check **if it is a retry storm**. When `5xx` errors rise alongside QPS, clients (or upstream services) are often retrying failed calls without jitter or circuit breaking. Scaling up stateless app servers in that state increases concurrent pressure on the failing dependency (often the database). Stabilize first by shedding non-critical load, tripping circuit breakers, or enforcing retry budgets, then scale if legitimate demand remains high.
</details>

<details>
<summary>2. Why does a 10x traffic spike often cause a 100x latency spike?</summary>

By **Little's Law** (`L = lambda * W`) and queueing theory (M/M/1 utilization `rho`), wait time scales roughly as `1 / (1 - rho)`. As arrival rate `lambda` approaches server capacity (`rho -> 1.0`), queue depth and wait time explode non-linearly toward infinity, and context-switching/GC/lock contention further reduce effective capacity.
</details>

<details>
<summary>3. How do you distinguish a viral flash crowd from an L7 DDoS attack in real time?</summary>

Compare **client diversity, payload entropy, and conversion behavior**:
- **Flash crowd:** Diverse residential/mobile ASNs, valid `Referer` headers (social/news), normal browser TLS fingerprints (JA3/JA4), requests follow normal asset-loading graphs (HTML -> JS/CSS/images).
- **L7 DDoS:** Concentrated ASNs/datacenter IPs, missing/spoofed referrers, uniform or randomized query strings designed to bypass CDN caches (`?cb=12345`), and zero asset/telemetry follow-through.
</details>

<details>
<summary>4. Why is a scheduled live event (like a World Cup goal or TV finale) easier in one way and harder in another than a viral tweet?</summary>

- **Easier:** You know the exact start time weeks in advance, so you can pre-warm autoscaling groups, pre-populate caches, and run game days.
- **Harder:** All viewers arrive simultaneously (`T=0` vertical cliff) and often perform synchronized actions (e.g., millions voting or commenting in the same 10-second window), creating extreme write-hotspots.
</details>

<details>
<summary>5. A batch backfill job runs at 02:00 UTC and takes down your checkout API in another timezone where it's peak evening. How do you prevent this structurally?</summary>

Never rely on "off-peak" wall-clock scheduling for global systems. Isolate batch workloads via **priority tiers** (tag batch requests as `NON_CRITICAL` / `BATCH` so load shedders drop them first), **dedicated read replicas** or throttled queues, and **per-tenant/per-caller rate quotas**.
</details>

---

## 10. Further Reading
- [Google SRE Book — Handling Overload (Ch. 21)](https://sre.google/sre-book/handling-overload/)
- [Google SRE Book — Addressing Cascading Failures (Ch. 22)](https://sre.google/sre-book/addressing-cascading-failures/)
- [Next: Detecting Spikes Early](./01-detecting-spikes-early.md)

---

**Navigation:** [Module Index](./README.md) | [Next: 01 Detecting Spikes Early](./01-detecting-spikes-early.md)
