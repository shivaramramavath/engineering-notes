# CDN In-Depth

> A Content Delivery Network (CDN) places programmable, multi-tier HTTP caches at hundreds of global Points of Presence (PoPs) to cut user latency by 5x–10x and absorb 10x–100x viral read spikes before they reach your origin.

| Metadata | Value |
| :--- | :--- |
| **Category** | Networking / Caching |
| **Level** | Intermediate |
| **Prerequisites** | [TCP, TLS, HTTP/1.1, HTTP/2, HTTP/3 & QUIC](./02-tcp-tls-http1-http2-http3-quic.md) |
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

A **Content Delivery Network (CDN)** is a globally distributed network of reverse-proxy caches (**Edge PoPs**) and intermediate **Origin Shield** tiers sitting in front of your origin servers.

CDNs exist to solve three physics and scaling problems:
1. **Latency:** Serving a 1 MB image or API payload from a PoP 15 ms away instead of an origin 150 ms away cuts transfer time dramatically (especially during TCP slow start).
2. **Origin Offload:** A 95% cache hit ratio (CHR) reduces origin compute and database load by **20x**.
3. **Spike & DDoS Absorption:** Viral events, software updates, and L7/L4 floods terminate at hundreds of distributed edge PoPs rather than saturating your origin's NICs.

---

## 2. Intuition & Mental Model

Think of a CDN as a **two-tier franchise distribution network**:
- **Edge PoPs** are neighborhood convenience stores stocking the top-selling items (hot objects) close to customers.
- **Origin Shield** is a regional distribution warehouse: if 50 neighborhood stores all run out of a viral product at 9:00 AM, they ask the *regional warehouse* instead of all 50 trucks slamming the *factory* (origin) simultaneously.
- **Request Collapsing (Coalescing)** is the store manager saying, *"Wait 50 ms—I already sent one person to the back room for that item; I'll hand copies to all 1,000 of you when they return."*

**Core Invariant:** Cache hit ratio depends less on raw disk size than on **cache key normalization** and **tiering (Origin Shield)**—a fragmented cache key turns one viral object into 10,000 uncached misses.

---

## 3. How It Works Inside

```mermaid
flowchart LR
    U1[Users NA] --> E1[Edge PoP NA]
    U2[Users EU] --> E2[Edge PoP EU]
    U3[Users APAC] --> E3[Edge PoP APAC]
    E1 -->|Miss + Coalesce| S[Origin Shield Tier]
    E2 -->|Miss + Coalesce| S
    E3 -->|Miss + Coalesce| S
    S -->|Single Pooled Fetch| O[Origin LB & Servers]
```

**Legend:**
- **Edge PoPs:** Serve hits locally in ~10–20 ms; collapse concurrent misses for the same cache key into 1 upstream request per PoP.
- **Origin Shield:** A designated mid-tier PoP near the origin that consolidates misses across all 50–300 edge PoPs, protecting the origin and increasing global cache hit ratio for long-tail content.

### Core CDN Mechanisms
1. **Cache Keys & Normalization:** By default, a cache key is `(scheme, host, path, query_string)`. Unnormalized query params (`?utm_source=twitter`, `?fbclid=...`) or `Vary: User-Agent` destroy hit rates. **Fix:** Strip marketing query params at the edge and normalize `Vary` headers (e.g., `Accept-Encoding` only).
2. **Cache-Control Directives** (see [HTTP and CDN Caching Essentials](../03-caching/14-http-and-cdn-caching-essentials.md) for RFC 9111 / RFC 5861 details):
   - `s-maxage=3600` (CDN TTL) vs `max-age=60` (browser TTL).
   - `stale-while-revalidate=300`: Serve stale immediately while refreshing asynchronously in the background—eliminating tail-latency spikes on expiry.
   - `stale-if-error=86400`: Serve stale if origin returns `5xx` or times out—turning origin outages into invisible blips for read traffic.
3. **Purge / Invalidation:**
   - **Versioned URLs (Cache Busting):** `/app.a8f31c.js` with `max-age=31536000, immutable` (zero purge needed).
   - **Surrogate-Key (Tag) Purge:** Tag responses (`Surrogate-Key: product-42 category-shoes`) to invalidate thousands of related URLs in <150 ms globally.
   - **Soft Purge:** Marks objects stale rather than deleting them, so `stale-while-revalidate` prevents a purge storm.

---

## 4. Worked Math / Estimation / Simulation

### Origin Shield Offload During a Purge / Viral Miss Storm
Suppose a viral video manifest or breaking-news JSON (`100,000 RPS` globally across **50 Edge PoPs**) expires or is purged, and the origin takes `100 ms` (`0.1 s`) to regenerate it (`E:\Learning\SD-scratch\networking_part1_sim.py`):

- **No Request Collapsing, No Shield:**
  $$100,000\text{ RPS} \times 0.1\text{ s} = \mathbf{10,000\text{ concurrent origin requests}}$$
- **Edge Request Collapsing Only (50 PoPs):**
  Each PoP collapses its local misses into 1 upstream fetch $\implies \mathbf{50\text{ origin requests}}$.
- **Origin Shield (2 Shield PoPs for HA) + Collapsing:**
  All 50 Edge PoPs forward their 1 miss to the Origin Shield, which collapses them into **2 origin requests** (**5,000x reduction** vs no collapsing).

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)

| Load Tier | Bottleneck That Appears | Architectural Adaptation |
| :--- | :--- | :--- |
| **1x (Baseline)** | Origin bandwidth & static asset latency | Single-tier CDN with `Cache-Control` + versioned static assets |
| **10x** | Long-tail cache misses & TTL-expiry thundering herds | Enable **Origin Shield**, request collapsing, and `stale-while-revalidate` |
| **100x** | Single-CDN PoP saturation, cache key fragmentation, purge storms | Multi-CDN routing (for top-tier media/events), aggressive query-param stripping, soft purges, edge compute (Workers) for auth/AB-testing |

---

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Cache Stampede (Thundering Herd)** | Origin CPU 100% every time a hot key expires | Thousands of misses hit origin simultaneously | Request collapsing + Origin Shield + `stale-while-revalidate` + jittered TTLs |
| **Cache Key Fragmentation** | Hit ratio drops from 95% to 5% during viral campaign | Viral links carry unique `?utm_*` or `Cookie` / `Vary` headers | Strip tracking params and unused cookies from cache key at edge |
| **Global Wildcard Purge (`/*`)** | Instant 100x origin traffic spike | Operator purges entire site cache instead of tagged keys | Use `Surrogate-Key` scoped purges + **Soft Purge** |
| **Origin `5xx` Caching Poisoning** | Users see error page for 1 hour | CDN accidentally configured to cache `500`/`502` responses | Never cache `5xx` (or cap negative cache at 1–5s) + enable `stale-if-error` |

---

## 7. Trade-Offs & Alternatives

| Option | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **Single-Tier Edge CDN** | Lowest miss latency when origin is close | `N` PoPs = `N`x origin misses on cold/long-tail keys | Small/medium sites with few PoPs or high hit rates |
| **Tiered CDN (Edge + Origin Shield)** | Dramatically higher CHR, protects origin from purge storms | Adds 1 extra network hop (~10–30 ms) on cache misses | High-traffic APIs, media, e-commerce with 50+ PoPs |
| **Multi-CDN** | Eliminates single-CDN vendor outage, optimizes per-ISP latency | Complex config sync, split cache warmth (halves edge CHR per vendor) | Massive streaming/gaming platforms (e.g., live sports) |

---

## 8. When to Use (and When NOT to Use)
- **Use a CDN** for all static assets, media segments, public APIs, and even personalized pages using edge-side assembly or short-TTL micro-caching (`s-maxage=1..5s`).
- **Do NOT cache authenticated/user-specific responses** in shared CDN caches without `Cache-Control: private` or explicit authorization-scoped keys—cache-poisoning private user data is a severe security incident.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] What is the difference between `max-age` and `s-maxage` in `Cache-Control`?</summary>

- **Concise Answer:** `max-age` applies to both browsers and shared caches (CDNs), whereas `s-maxage` overrides `max-age` *only* for shared caches like CDNs.
- **Go Deeper:** Setting `Cache-Control: public, max-age=60, s-maxage=3600` lets the CDN cache for 1 hour (high offload) while browsers recheck every 60 seconds (fast updates when you purge the CDN).
- **Common Trap:** Setting `max-age=86400` everywhere and wondering why users still see stale content after you purge the CDN—you cannot purge a user's browser cache!
</details>

<details>
<summary>2. [Intermediate] How does an Origin Shield work, and when can it actually hurt performance?</summary>

- **Concise Answer:** An Origin Shield is a mid-tier cache PoP in front of your origin that consolidates misses from all edge PoPs; it hurts latency slightly on true uncacheable misses (`POST`, personalized `GET`) by adding an extra hop.
- **Go Deeper:** For uncacheable dynamic APIs, route directly around the shield to the origin while keeping the shield enabled for cacheable paths.
- **Common Trap:** Assuming Origin Shield helps non-cacheable write traffic.
</details>

<details>
<summary>3. [Intermediate] How do you handle a viral marketing campaign where every shared link has a unique `?fbclid=...` or `?ref=...` query parameter?</summary>

- **Concise Answer:** Configure the CDN edge to normalize the cache key by stripping or ignoring non-content query parameters (`utm_*`, `fbclid`, `gclid`) while still forwarding them on cache misses if analytics need them.
- **Go Deeper:** Better yet, allowlist only the query parameters that actually change the response (e.g., `?page=`, `?sort=`, `?currency=`).
- **Common Trap:** Trying to "increase CDN cache RAM" when the real issue is 100% cache-key fragmentation.
</details>

<details>
<summary>4. [Advanced] Explain `stale-while-revalidate` and `stale-if-error`, and how they interact with a 100x spike.</summary>

- **Concise Answer:** `stale-while-revalidate` serves expired content instantly while 1 background request refreshes it; `stale-if-error` serves expired content if the origin fails. Together they decouple user latency from origin health.
- **Go Deeper:** During a 100x spike, if the origin slows down or crashes, `stale-if-error` prevents cascading `504`s and retry storms for all cacheable reads.
- **Common Trap:** Forgetting that *stale* objects are evicted if CDN storage fills up—ensure hot keys have enough cache capacity or pinned priority.
</details>

<details>
<summary>5. [Advanced] Why does CDN request collapsing fail for uncacheable (`Cache-Control: no-store`) or personalized responses?</summary>

- **Concise Answer:** You cannot coalesce requests if the response differs per user or is marked non-cacheable; doing so would leak User A's response to User B.
- **Go Deeper:** Edge proxies disable collapsing when `Set-Cookie` or `Vary: Authorization` is present, or when `no-store` is returned. Some CDNs require explicit opt-in or short-TTL caching to coalesce.
- **Common Trap:** Turning on request collapsing globally without verifying `Vary` / `Set-Cookie` isolation.
</details>

---

## 10. Further Reading
- [HTTP and CDN Caching Essentials (RFC 9111 / RFC 5861)](../03-caching/14-http-and-cdn-caching-essentials.md)
- [RFC 9111 — HTTP Caching](https://www.rfc-editor.org/rfc/rfc9111)
- [RFC 5861 — HTTP Cache-Control Extensions for Stale Content](https://www.rfc-editor.org/rfc/rfc5861)
- [Cloudflare — Origin Shield & Tiered Caching Concepts](https://developers.cloudflare.com/cache/how-to/tiered-cache/)

---

**Navigation:** [Prev: 02 TCP, TLS, HTTP/1.1, HTTP/2, HTTP/3 & QUIC](./02-tcp-tls-http1-http2-http3-quic.md) | [Module Index](./README.md) | [Next: 04 Anycast & Global Load Balancing](./04-anycast-and-global-load-balancing.md)
