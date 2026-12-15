# Graceful Degradation (System Design Pattern)

> Intentionally shed expensive, non-critical features and serve stale, lower-quality, or static fallbacks under extreme load so core user journeys stay available.

| Metadata | Value |
| :--- | :--- |
| **Category** | Reliability / Unexpected Traffic |
| **Level** | Intermediate |
| **Prerequisites** | [Capacity Planning & Headroom](./11-capacity-planning-and-headroom.md), [Backpressure End-to-End](./08-backpressure-end-to-end.md) |
| **Time to Read** | 20 minutes |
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

When traffic spikes **10x–100x** or a major downstream dependency (like an ML recommendation engine or analytics service) slows down, treating every feature as equally mandatory causes a **total site outage**:
- A slow "People Also Bought" ML call holds open threads on the product page, starving the "Add to Cart" and "Checkout" paths.
- Serving 4K video or personalized uncacheable feeds during a surge burns 100% of origin CPU/bandwidth, even though users would happily accept 720p video or a cached trending feed over a `504 Gateway Timeout`.

Graceful degradation **decouples core revenue/safety paths from optional enrichment** and trades freshness or richness for survival.

---

## 2. Forces & Constraints

| Force | Tension |
| :--- | :--- |
| **Freshness vs. Availability** | Serving stale cached data (`stale-while-revalidate` / `stale-if-error`) keeps the site up, but risks slightly outdated inventory counts or prices. |
| **Personalization vs. Cacheability** | Personalized responses (`user_id` in cache key) have ~0% CDN hit rate; generic/trending fallbacks achieve `99%+` CDN hit rate. |
| **Automatic vs. Manual Triggers** | Automatic degradation (via circuit breakers/load thresholds) reacts in seconds, but can flap; manual kill-switches are predictable but too slow for 100x spikes. |
| **Fallback Maintenance** | Untested fallbacks rot—if the static fallback JSON or degraded UI path is never exercised, it often crashes when first triggered in an outage. |

---

## 3. The Pattern & Diagram

```mermaid
flowchart TD
    R["Incoming Request"] --> G{"System Load / Dependency Health"}
    G -->|"Normal (1x–2x)"| FULL["Full Experience: Auth + DB + ML Recs + High-Res"]
    G -->|"Elevated (3x–10x)"| DEG1["Degrade Tier 1: Disable ML Recs, Lower Bitrate, Serve Stale Cache"]
    G -->|"Extreme (10x–100x)"| DEG2["Degrade Tier 2: Static / CDN-Only Catalog + Core Checkout Only"]
```
*Legend: As load or dependency latency crosses defined thresholds, the system steps down from full personalization to stale/cached responses, then to static/core-only mode.*

---

## 4. Step-by-Step Flow

Classify every feature and endpoint into **Degradation Tiers** before an incident:
1. **Tier 0 (Core / Never Shed Voluntarily):** Authentication, Checkout/Payment, Health Checks.
2. **Tier 1 (Degrade Quality / Serve Stale):**
   - **Serve Stale:** Return expired Redis/CDN cache entries (`Cache-Control: stale-if-error=3600`) when origin/DB is overloaded.
   - **Lower Quality:** Drop video streaming from 4K to 720p/480p, or serve compressed thumbnails instead of full-res images.
   - **Coarser Consistency:** Show `"In Stock"` (cached) instead of exact `"3 left"` (live DB row lock).
3. **Tier 2 (Disable Non-Critical Features):**
   - Shed ML recommendations, "who viewed your profile," live typing indicators, read receipts, or real-time view counters.
   - Return empty lists `[]` or precomputed "Top 50 Global Trending" from CDN/local memory.
4. **Tier 3 (Static Fallback):**
   - Serve a pre-rendered static HTML/JSON shell from S3/CDN if the entire dynamic origin tier is overwhelmed.

---

## 5. Worked Simulation / Numbers & Behaviour Under Traffic Spikes

### CPU & Fan-Out Reduction Math (Illustrative)

Consider a product page request that normally triggers `5` backend calls:
1. Core Product Info (DB/Cache): `5 ms` CPU, `1` call
2. Live Inventory Count (DB): `10 ms` CPU, `1` call
3. ML Recommendations (GPU/RPC): `60 ms` CPU/RPC, `1` call
4. User Reviews Summary (Search): `25 ms` CPU, `1` call
5. Analytics / Clickstream Log: `5 ms` CPU, `1` call

- **Normal (`1x = 1,000 RPS`):** Total backend work = `105 ms` CPU-equivalent per request, `5,000` downstream RPCs/s.
- **10x Spike (`10,000 RPS`):**
  - **Without degradation:** `50,000` downstream RPCs/s; ML Recommendations and Search saturate, blocking page renders.
  - **With Tier 1/2 degradation:** Disable ML Recs, Search Reviews, and Analytics; serve Product Info + Inventory from `stale-if-error` Redis/CDN cache (`2 ms` CPU). Backend work drops by **`> 95%`**, allowing the existing fleet to survive `10x` traffic on core pages.
- **100x Spike (`100,000 RPS`):**
  - Even `2 ms` of origin work × `100,000 RPS` = `200` CPU cores saturated.
  - **Tier 3 Static/CDN Fallback:** Switch product catalog/landing pages to **100% CDN-cached generic responses** (`Cache-Control: public, max-age=60, stale-if-error=86400`). CDN absorbs `99%+` (`99,000+ RPS`), leaving only `< 1,000 RPS` of actual checkout writes hitting the origin!

---

## 6. Where It Breaks

1. **Untested Fallbacks ("Fallback of Death"):** A fallback path that queries a different DB table or uncached endpoint can overload *that* endpoint during a spike.
2. **Stale Data Causing Business Corruption:** Serving stale *prices* or stale *authorization permissions* during checkout can cause financial loss or security bugs. Never serve stale data for **mutations, authz, or final price/inventory lock**.
3. **Hidden Coupling in UI:** If the frontend crashes with `NullPointerException` when `recommendations` is `null` instead of `[]`, disabling the backend feature breaks the whole page.
4. **Thundering Herd on Recovery:** When degradation turns off at `t = recovery`, millions of clients simultaneously re-fetch uncached personalized data unless re-enabled gradually (canary percentage `1% -> 10% -> 100%`).

---

## 7. Variants & Combining with Other Patterns

- **Prioritized Load Shedding:** Shed low-priority *requests* (bots, analytics); graceful degradation sheds low-priority *sub-features inside* a request.
- **Circuit Breakers:** Automatically trigger the fallback when a non-critical dependency's error rate or latency trips.
- **Feature Flags / Dynamic Config:** Instant kill-switches (`enable_ml_recs = false`) pushed via edge config in `< 5 s`.
- **Stale-While-Revalidate (SWR):** Serve stale cache immediately while asynchronously refreshing in the background (with `singleflight` coalescing).

---

## 8. Real-World Examples (DOCUMENTED / INFERRED)

- **DOCUMENTED — Netflix Graceful Degradation & Fallback Architecture (Netflix Tech Blog):** Netflix isolates non-critical UI rows (e.g., personalized genre rows) behind Hystrix/circuit-breaker fallbacks; if the personalization service degrades, Netflix serves pre-computed generic "Popular on Netflix" lists so users can still browse and press Play (https://netflixtechblog.com/).
- **DOCUMENTED — RFC 5861 (`stale-while-revalidate` and `stale-if-error`):** Standardized HTTP Cache-Control extensions explicitly allow CDNs and browsers to serve stale cached responses when the origin returns `5xx` errors or is slow to revalidate (https://datatracker.ietf.org/doc/html/rfc5861).
- **INFERRED — Live Video Platforms During Major Events:** When regional CDN/origin capacity is strained during a massive live stream, players step down ABR (Adaptive Bitrate) ladders (e.g., capping maximum resolution at `720p` instead of `4K`), cutting bandwidth demand by `4x–6x` while keeping playback uninterrupted.

---

## 9. Interview Questions

<details>
<summary>1. What is the difference between Load Shedding and Graceful Degradation?</summary>

**Load shedding** rejects entire requests (usually lower-priority ones) with `429`/`503` so the remaining requests succeed. **Graceful degradation** still serves the user's request, but strips out expensive optional work (recommendations, live counts, 4K quality) or serves stale cached data to cut per-request cost.
</details>

<details>
<summary>2. Which data is safe to serve stale (`stale-if-error`), and which data must NEVER be served stale?</summary>

**Safe to serve stale:** Product descriptions, user profiles, trending feeds, comments, static assets, read-only dashboards. **Never serve stale:** Account balances, final checkout prices, inventory locks during payment, authentication/revoked permissions, and medical/safety-critical state.
</details>

<details>
<summary>3. Why do fallbacks sometimes cause a second outage right when they activate?</summary>

Two classic reasons: (1) **Cold/untested fallback path**—the fallback queries an unindexed DB table or uncached service that immediately melts under `10x` traffic; (2) **Heavier fallback**—for example, falling back from a fast cache to a slower DB query. Fallbacks must always be **cheaper, simpler, and have fewer dependencies** than the primary path (ideally in-memory or static).
</details>

<details>
<summary>4. How do you ensure graceful degradation paths actually work when an outage happens 6 months later?</summary>

Test them continuously in **Game Days** and **canary Chaos experiments** (e.g., blackholing the Recommendations service for `1%` of traffic weekly) to verify the UI renders cleanly, latency drops, and no exceptions occur.
</details>

<details>
<summary>5. How do you safely turn OFF graceful degradation after a 10x spike subsides?</summary>

Do **not** flip the switch from `0%` to `100%` all at once—cold caches and pent-up demand will re-trigger the spike. Ramp features back on gradually (`5% -> 25% -> 50% -> 100%`) using dynamic feature flags while watching downstream latency and error budgets.
</details>

---

## 10. Further Reading

- [RFC 5861 — HTTP Cache-Control Extensions for Stale Content](https://datatracker.ietf.org/doc/html/rfc5861)
- [Circuit Breakers, Bulkheads & Timeouts](./13-circuit-breakers-bulkheads-and-timeouts.md)
- [Cascading Failures and How They Start](./15-cascading-failures-and-how-they-start.md)

---

**Navigation:** [Prev: Capacity Planning & Headroom](./11-capacity-planning-and-headroom.md) | [Module Index](./README.md) | [Next: Circuit Breakers, Bulkheads & Timeouts](./13-circuit-breakers-bulkheads-and-timeouts.md)
