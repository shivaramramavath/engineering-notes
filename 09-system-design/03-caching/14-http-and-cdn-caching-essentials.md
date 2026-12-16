# HTTP and CDN Caching Essentials

> How browsers, reverse proxies, and global CDNs cache responses using RFC 9111 and RFC 5861—and how to absorb 100x edge traffic without poisoning or stampeding your origin.

| Metadata | Value |
| :--- | :--- |
| **Category** | Caching & Edge Networking |
| **Level** | Intermediate |
| **Prerequisites** | [Why, Where & What to Cache](./00-why-where-and-what-to-cache.md), [CDN in Depth](../01-networking-and-edge/03-cdn-in-depth.md) |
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

Before a request ever reaches your application server or Redis cluster, it traverses **client caches** (browser/mobile) and **shared edge caches** (CDN PoPs, reverse proxies like Varnish/Nginx/Cloudflare/CloudFront). Standardized by **RFC 9111** (HTTP Caching, which obsoleted RFC 7234 in 2022) and **RFC 5861** (`stale-while-revalidate` and `stale-if-error`), HTTP caching is the highest-leverage layer for absorbing flash crowds at near-zero origin cost.

For deeper CDN topology (Anycast, Origin Shield, PoP hierarchy), see [CDN in Depth](../01-networking-and-edge/03-cdn-in-depth.md).

---

## 2. Intuition & Mental Model

Think of HTTP caching as **two nested mailboxes**:
1. **Private mailbox (Browser):** Only one user reads it (`Cache-Control: private`).
2. **Public bulletin board (CDN / Shared Proxy):** Millions of users read it (`Cache-Control: public, s-maxage=60`).

Instead of guessing whether a response is still fresh, HTTP attaches explicit **freshness lifetimes** (`max-age`, `s-maxage`), **validators** (`ETag`, `Last-Modified`), and **grace directives** (`stale-while-revalidate`, `stale-if-error`).

---

## 3. How It Works Inside

```mermaid
flowchart LR
    B[Browser Cache] -->|Miss| E[CDN Edge PoP]
    E -->|Hit| B
    E -->|Miss / Revalidate| S[Origin Shield]
    S -->|Coalesced Miss / 304| O[Origin Server]
```

*Legend: Requests terminate as close to the user as possible. Origin Shield coalesces misses from multiple global PoPs before hitting the Origin.*

### 3.1 RFC 9111 `Cache-Control` Directives

| Directive | Scope | Meaning |
| :--- | :--- | :--- |
| `public` | Shared + Private | Response may be stored by any cache (CDN, proxy, browser), even if normally uncacheable. |
| `private` | Private only | **Never** store in a shared CDN/proxy; browser only (use for per-user responses). |
| `no-store` | None | Do not write to any cache disk/memory (use for secrets, tokens, PII, banking). |
| `no-cache` | Shared + Private | **May store**, but MUST revalidate with origin (`ETag` / `If-None-Match`) before serving. |
| `max-age=N` | Shared + Private | Fresh for `N` seconds from `Date` (unless overridden by `s-maxage` on shared caches). |
| `s-maxage=N` | Shared only | Overrides `max-age` for CDNs/proxies (e.g., `max-age=0, s-maxage=300` forces browser revalidation while CDN caches for 5 min). |
| `must-revalidate` | Shared + Private | Once stale, cache MUST NOT serve stale copy even if origin is unreachable. |
| `immutable` | Private / Shared | Tells browser the response body will never change during its freshness lifetime (prevents `F5` reload revalidation on content-hashed assets like `app.a8f3c.js`). |

### 3.2 Conditional Requests & Validators (`ETag` & `304`)
- **Strong `ETag` (`"abc123"`):** Byte-for-byte identical representation. Required for range requests.
- **Weak `ETag` (`W/"abc123"`):** Semantically equivalent (e.g., different gzip timestamp or minor formatting).
- **Flow:** Client/CDN sends `If-None-Match: "abc123"`. If unchanged, Origin returns **`304 Not Modified`** with empty body—saving bandwidth, though the origin still spends a round-trip and CPU to check freshness.

### 3.3 `Vary` Header & Cache Key Fragmentation
`Vary` tells shared caches which request headers change the response:
- `Vary: Accept-Encoding` -> Safe (`gzip`, `br`, `identity` = 2–3 variants).
- `Vary: User-Agent` -> **Catastrophic** at scale (thousands of browser versions = near-0% CDN hit ratio). Normalize into coarse buckets (`is-mobile: true/false`) at the edge instead.
- `Vary: Authorization` or `Cookie` -> Usually disables shared caching unless the edge explicitly strips/partitions keys.

### 3.4 RFC 5861: `stale-while-revalidate` & `stale-if-error`
- `Cache-Control: public, max-age=60, stale-while-revalidate=300`:
  - `0–60 s`: Fresh hit.
  - `61–360 s`: Cache immediately serves the **stale** response (`< 5 ms`) and triggers an **asynchronous background revalidation** to the origin. Users never wait for origin latency!
- `stale-if-error=86400`:
  - If the origin returns `500/502/503/504` or times out, the CDN keeps serving the cached copy for up to 24 hours instead of showing an error page.

---

## 4. Worked Math / Estimation / Simulation

Consider a viral news article (`500 KB` HTML + JSON payload, `2 KB` headers) hit by a **100x flash crowd** (`100,000 RPS`):
- **No CDN Caching:**
  - Origin egress = `100,000 * 500 KB = 50 GB/s` (`400 Gbps`) -> instant origin network saturation.
- **With `max-age=60, stale-while-revalidate=300` + 50 CDN PoPs + Origin Shield:**
  - Each PoP revalidates once per `60 s` (coalesced via Origin Shield to `~1 req / 60 s` = `0.017 RPS` at origin!).
  - Even with `304 Not Modified` (`2 KB` headers vs `500 KB` body), conditional revalidation saves **99.6% bandwidth** (`(500 - 2) / 500`), while full CDN hit offload saves **> 99.999% origin requests**.

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)

- **1x (Baseline):** Edge PoPs handle static assets (`immutable`, `max-age=31536000`) and cacheable API `GET`s.
- **10x Load:** `no-cache` or `ETag`-only endpoints still send `10x` conditional requests to the origin. Switching to `s-maxage=30, stale-while-revalidate=120` eliminates the `304` storm on the origin.
- **100x Load (Global Flash Crowd):** Without **Request Collapsing / Origin Shield**, 100 PoPs expiring simultaneously send 100x origin misses on cold keys. Enabling Origin Shield + `stale-if-error=3600` absorbs the spike at the edge even if origin instances restart.

---

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Web Cache Poisoning** | All users receive attacker's redirect/XSS | Origin reflects unkeyed header (`X-Forwarded-Host`) into a `public` cached response | Never reflect unkeyed headers; include or strip at edge; use `private` for dynamic host logic |
| **Per-user data leak at CDN** | User B sees User A's dashboard | `public` or missing `private` / `Vary` on authenticated endpoint | Default authenticated responses to `Cache-Control: private, no-store` |
| **`Vary: User-Agent` collapse** | CDN hit ratio drops below 5% | Thousands of distinct `User-Agent` strings fragment cache keys | Normalize device class at edge or use `Vary: Accept-Encoding` only |
| **Thundering `304` storm** | Origin CPU spikes despite CDN | `max-age=0, must-revalidate` forces origin check on every request | Use `s-maxage` + `stale-while-revalidate` |
| **Stale broken deploy** | Users stuck on old JS/HTML after release | `max-age=31536000` on unhashed `index.html` | Content-hash JS/CSS (`immutable`, 1 yr) and keep `index.html` at `no-cache` or short `s-maxage` + purge |

---

## 7. Trade-Offs & Alternatives

| Option | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **Content-hashed URLs + `immutable`** | Infinite edge/browser caching; instant rollbacks via HTML pointer | Requires build pipeline & asset manifest | Static JS, CSS, images, fonts |
| **`s-maxage` + `stale-while-revalidate`** | Zero-latency reads; absorbs 100x spikes | Bounded staleness (`s-maxage` + SWR window) | Public APIs, product pages, news feeds |
| **`no-cache` + `ETag`** | Always fresh; saves body bandwidth (`304`) | Every request still hits origin for validation | Semi-dynamic data needing immediate freshness |
| **`private, no-store`** | Zero risk of shared-cache leakage | Zero CDN offload | Auth tokens, PII, checkout, banking |

---

## 8. When to Use (and When NOT to Use)

- **Use HTTP/CDN caching** for all static assets, public catalog/content endpoints, and read-heavy unauthenticated (or role-bucketed) APIs.
- **Do NOT use shared CDN caching (`public` / `s-maxage`)** on endpoints that return user-specific PII, CSRF tokens, or `Set-Cookie` headers unless explicitly stripped/isolated.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] What is the difference between `Cache-Control: no-cache` and `Cache-Control: no-store`?</summary>

- **Concise Answer:** `no-cache` allows the cache to store the response but requires revalidating with the origin (`ETag` / `If-None-Match`) before serving it. `no-store` forbids storing the response in any cache at all.
- **Go Deeper:** `no-cache` is great for `index.html` (fast `304` when unchanged, immediate update on deploy), while `no-store` is mandatory for secrets, tokens, and sensitive PII.
- **Common Trap:** Thinking `no-cache` means "do not cache"—that is `no-store`.
</details>

<details>
<summary>2. [Intermediate] How do `max-age` and `s-maxage` interact, and why use both?</summary>

- **Concise Answer:** `s-maxage` overrides `max-age` for shared caches (CDNs/proxies) while browsers continue to obey `max-age`.
- **Go Deeper:** Setting `Cache-Control: public, max-age=0, s-maxage=300` forces browsers to revalidate with the CDN (giving instant purge propagation when you purge the CDN) while still shielding your origin for 5 minutes.
- **Common Trap:** Setting `max-age=300` everywhere and wondering why a CDN purge doesn't update users' browsers for 5 minutes.
</details>

<details>
<summary>3. [Intermediate] How does `stale-while-revalidate` prevent tail-latency spikes?</summary>

- **Concise Answer:** When a cached entry expires within the SWR window, the cache immediately returns the stale response to the user and refreshes the entry asynchronously in the background.
- **Go Deeper:** Pairing it with `stale-if-error` ensures that if the origin is down during a traffic spike, the CDN keeps serving the last good response instead of cascading `502/503` errors.
- **Common Trap:** Using `must-revalidate` alongside `stale-if-error`—`must-revalidate` forbids serving stale responses on origin failure.
</details>

<details>
<summary>4. [Advanced] How does Web Cache Poisoning happen, and how do you prevent it?</summary>

- **Concise Answer:** An attacker sends a request with an unkeyed header (like `X-Forwarded-Host: evil.com`) that the origin reflects into a cacheable `200 OK` response, causing the CDN to serve `evil.com` to all subsequent users.
- **Go Deeper:** Prevention requires normalizing/stripping untrusted forwarding headers at the edge, never reflecting unkeyed headers into responses, or adding them to the cache key (`Vary`) if genuinely needed.
- **Common Trap:** Assuming cache keys include all HTTP headers—by default, CDNs key primarily on scheme, host, and path (+ query string).
</details>

<details>
<summary>5. [Intermediate] Why is `Vary: User-Agent` dangerous at a CDN?</summary>

- **Concise Answer:** There are thousands of distinct `User-Agent` strings, which fragments the cache into thousands of copies of the same object and collapses the CDN hit ratio.
- **Go Deeper:** Instead, normalize device capabilities at the edge into 2–3 buckets (`mobile`, `desktop`) or handle responsive layout in CSS/JS.
- **Common Trap:** Adding `Vary: *` or `Vary: Cookie` on public pages without realizing it disables shared caching.
</details>

---

## 10. Further Reading
- [RFC 9111: HTTP Caching](https://www.rfc-editor.org/rfc/rfc9111)
- [RFC 5861: HTTP Cache-Control Extensions for Stale Content](https://www.rfc-editor.org/rfc/rfc5861)
- [CDN in Depth](../01-networking-and-edge/03-cdn-in-depth.md)

---

**Navigation:** [Prev: Cache Consistency and Correctness](./13-consistency-and-correctness.md) | [Module Index](./README.md) | [Next: Caching Operations & Observability](./15-operations-and-observability.md)
