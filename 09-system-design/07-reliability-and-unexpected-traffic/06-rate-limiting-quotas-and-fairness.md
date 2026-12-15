# Rate Limiting, Quotas & Fairness (System Design Pattern)

> Protect shared infrastructure from noisy neighbors, misbehaving clients, and scrapers by shaping or rejecting per-tenant traffic using Token Bucket, Leaky Bucket, Sliding Window, and Concurrency Limits.

| Metadata | Value |
| :--- | :--- |
| **Category** | Reliability & Unexpected Traffic |
| **Level** | Intermediate |
| **Prerequisites** | [Load Shedding & Admission Control](./04-load-shedding-and-admission-control.md), [Anatomy of a Traffic Spike](./00-anatomy-of-a-traffic-spike.md) |
| **Time to Read** | 25–30 minutes |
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
In multi-tenant platforms and public APIs, a **single misbehaving client** (an infinite retry loop in a customer script, a misconfigured webhook consumer, or an aggressive scraper) can consume `90%` of your cluster capacity and starve thousands of well-behaved users.

Global load shedding alone doesn't guarantee **fairness**: if Tenant A sends `10,000 req/s` and Tenant B sends `10 req/s`, random global shedding drops `90%` of Tenant B's legitimate requests too. You need **per-identity rate limiting and quotas** to isolate noisy neighbors while still allowing legitimate short bursts.

---

## 2. Forces & Constraints
- **Burstiness vs. Smoothness:** Real users click in bursts (loading a page triggers 15 parallel API calls); a strict constant-rate shaper adds latency, while an unlimited burst melts downstream DBs.
- **Distributed Accuracy vs. Latency:** Checking a central Redis cluster on every request adds `~0.5–1 ms` RTT and creates a central bottleneck under `100x` spikes; local in-memory counters are `~50 ns` but allow `N * limit` across `N` gateway nodes unless periodically synced.
- **Request Count vs. Cost:** `1` expensive GraphQL/export query can cost `100x` more CPU than `1` key-value lookup.

---

## 3. The Pattern & Diagram
Enforce rate limits at the **API Gateway / Edge** using an algorithm matched to the workload: **Token Bucket** (allows bounded bursts), **Leaky Bucket / GCRA** (smooths output rate), **Sliding Window Counter** (prevents boundary double-bursts), or **Concurrency Limits** (bounds simultaneous slow requests).

```mermaid
flowchart LR
    Req["Client Request (Key: API_Key / IP / User)"] --> Edge["Edge Rate Limiter"]
    Edge --> Check{"Tokens / Window / Concurrency OK?"}
    Check -->|"Yes (Decrement)"| Backend["Upstream Service"]
    Check -->|"No (Exceeded)"| Reject["HTTP 429 + Retry-After + X-RateLimit-*"]
```

**Legend:** Each tenant identity has its own isolated bucket/counter; exceeding the quota returns `429 Too Many Requests` with standard backoff headers before touching backend services.

---

## 4. Step-by-Step Flow
Choose and configure the right algorithm for the traffic shape:

| Algorithm | How It Works | Allows Burst? | Memory / Key | Best For |
| :--- | :--- | :--- | :--- | :--- |
| **Token Bucket** | Bucket holds max `B` tokens, refills at rate `R/s`. Request consumes 1 token. | **Yes** (up to `B`) | 2 numbers (`tokens`, `last_ts`) | Public APIs, user bursts |
| **Leaky Bucket (Queue / GCRA)** | Requests enter fixed queue and drain at constant rate `R/s`. | **No** (smooths output) | 2 numbers (or queue) | Protecting fragile/legacy DBs |
| **Fixed Window** | Counter per minute bucket (`12:01`, `12:02`). | **2x boundary spike!** | 1 counter | Simple coarse quotas |
| **Sliding Window Counter** | Weighted average of previous + current window counters. | Smooths boundary | 2 counters | Accurate API quotas |
| **Concurrency Limit** | Max `C` simultaneous in-flight requests per tenant. | Bounded by `C` | 1 atomic counter + lease | Expensive/slow endpoints |

1. **Extract Identity Key:** Prefer authenticated `tenant_id` / `api_key` over `IP` (corporate NATs and mobile carriers share one IP across thousands of real users).
2. **Evaluate Atomically:** In Redis, execute a **Lua script** (or atomic `INCR` + `EXPIRE`) so read-check-decrement is race-free. Under extreme QPS, use **local token buckets** synced asynchronously to Redis every `100–500 ms` (or consistent hashing to shard rate-limiter state).
3. **Return Informative Headers:** Always return `HTTP 429 Too Many Requests` with `Retry-After: <seconds>`, `X-RateLimit-Limit`, `X-RateLimit-Remaining`, and `X-RateLimit-Reset`.
4. **Fail-Open vs. Fail-Closed:** If the Redis rate-limiter store goes down, **fail open** (fall back to a generous local per-node safety limit) for normal APIs so a Redis blip doesn't cause a total outage; **fail closed** only for security/billing-critical endpoints (login brute-force, SMS OTP).

---

## 5. Worked Simulation / Numbers & Behaviour Under Traffic Spikes
Exact simulation output from [`E:\Learning\SD-scratch\sim_results.json`](file:///E:/Learning/SD-scratch/sim_results.json) (`burst_t0`, `simulation, illustrative` — steady refill rate `10 req/s`, bucket capacity `50`, sudden burst of `50` requests arriving simultaneously at `t=0`):

| Algorithm | Requests Accepted / Drained at `t=0` | Behaviour |
| :--- | :---: | :--- |
| **Token Bucket** (`cap=50`, `rate=10/s`) | **`50`** | Absorbs the full `50`-request burst immediately using saved tokens, then enforces `10/s`. |
| **Leaky Bucket** (`rate=10/s`) | **`10`** (output rate/s) | Smooths output to a strict `10/s` (excess `40` are queued or dropped), shielding downstream from bursts. |

### Behaviour Under 10x and 100x Load
- **10x Load from One Noisy Tenant (`1,000 req/s` on a `50 req/s` quota):** Token bucket absorbs the first `50` tokens at `t=0` and rejects `95%` (`950 req/s`) with `429`. Other tenants are **100% unaffected**.
- **100x Global Distributed Spike (`100,000` distinct IPs each sending `2 req/s`):** Per-IP rate limiters pass *every* request because each IP is under its quota! This proves why **rate limiting (fairness) is NOT a substitute for global load shedding (capacity protection)**—you need both.
- **100x Single-Key DDoS Against Redis Rate Limiter:** Sending `200,000 req/s` to Redis Lua scripts can saturate the Redis shard holding that key. Fix by caching **"already blocked for the next `1s`"** in-memory at the edge proxy (`L1 negative rate-limit cache`) so repeat `429`s never hit Redis.

---

## 6. Where It Breaks
- **Fixed Window Boundary Double-Burst:** If the limit is `100 req/min`, a client can send `100` requests at `12:00:59` and `100` at `12:01:01`—hitting your backend with `200` requests in `2 seconds`. Use **Sliding Window Counter** or **Token Bucket**.
- **Shared NAT / Mobile Carrier IP Blocking:** Rate-limiting strictly by IPv4 address can block an entire university campus or mobile carrier tower during a normal traffic spike.
- **No Cost Weighting:** Charging `1` token for both `GET /ping` and `POST /export-csv` lets a malicious user exhaust your DB with `10 req/s` of CSV exports. Use **weighted tokens** (cost-based rate limiting).

---

## 7. Variants & Combining with Other Patterns
- **Adaptive / Fair Queuing (Stochastic Fair Queuing):** When capacity is scarce, give each tenant an equal share of *available* capacity rather than a fixed static number.
- **Combine with:** [Load Shedding & Admission Control](./04-load-shedding-and-admission-control.md) (protects global capacity when many well-behaved tenants spike together) and [Virtual Waiting Rooms](./07-virtual-waiting-rooms-and-queueing-users.md) (queues excess humans instead of showing `429` errors).

---

## 8. Real-World Examples (DOCUMENTED / INFERRED)
- **DOCUMENTED (Stripe API Rate Limiting):** Stripe documents using multiple limiters in production—including a **token bucket** for bursty API traffic, **concurrent request limiters** for expensive endpoints, and **fleet usage load shedders** (`https://stripe.com/blog/rate-limiters`).
- **DOCUMENTED (Envoy Global & Local Rate Limiting):** Envoy supports both local token-bucket filters (zero network hop) and gRPC global rate-limit services (backed by Redis) (`https://www.envoyproxy.io/`).
- **INFERRED:** Public LLM APIs enforce **both** Requests-Per-Minute (RPM) and **Tokens-Per-Minute (TPM)** using cost-weighted token buckets because a `100K`-token prompt consumes orders of magnitude more GPU KV-cache and compute than a `50`-token prompt.

---

## 9. Interview Questions
<details>
<summary>1. When should you choose Token Bucket over Leaky Bucket?</summary>

Choose **Token Bucket** when you want to allow legitimate short bursts (e.g., a browser loading 20 API calls on page load) with zero added latency while bounding the long-term average rate. Choose **Leaky Bucket** when a fragile downstream system (e.g., a legacy payment processor or fixed-rate DB) requires a strictly smooth, constant arrival rate with zero bursts.
</details>

<details>
<summary>2. How do you implement a distributed rate limiter across 50 API gateway nodes without Redis becoming the bottleneck at 100x load?</summary>

Use **two-tier rate limiting**:
1. **Local in-memory token bucket** on each gateway node with periodic async sync (e.g., every `100 ms` batch `INCRBY` to Redis) — trades tiny bounded inaccuracy (`~1–2%`) for `0 ms` per-request latency.
2. **Local negative cache:** Once a key hits `429`, cache the block locally in the gateway for `1s` so repeat offender traffic is dropped in-memory without touching Redis.
</details>

<details>
<summary>3. Why do you need BOTH per-tenant rate limiting AND global load shedding?</summary>

Rate limiting only stops individual tenants from exceeding their quota. During a flash crowd or viral event, `100,000` legitimate users each sending `1 req/s` are all *under* their personal rate limit, yet `100,000 req/s` will still melt your backend. Global load shedding protects the server's total capacity.
</details>

<details>
<summary>4. What is the "fixed window boundary problem," and how does Sliding Window Counter fix it?</summary>

A fixed 1-minute window resets at `:00`, allowing `100` requests at `00:59` and `100` at `01:01` (`200` requests in `2s`). **Sliding Window Counter** estimates the current rolling window as `prev_window_count * (1 - elapsed_fraction) + curr_window_count`, using only `2` integers per key while smoothing out boundary spikes.
</details>

<details>
<summary>5. Should a rate limiter fail-open or fail-closed if Redis is unreachable?</summary>

**Fail-open** (with a conservative local per-node fallback cap) for general user traffic so a Redis outage doesn't take down your entire product. **Fail-closed** for security-critical paths like password login, OTP verification, or card-testing endpoints where unlimited requests enable fraud.
</details>

---

## 10. Further Reading
- [Stripe Engineering — Scaling your API with rate limiters](https://stripe.com/blog/rate-limiters)
- [Prev: Priority & Criticality-Based Shedding](./05-priority-and-criticality-based-shedding.md) | [Next: Virtual Waiting Rooms & Queueing Users](./07-virtual-waiting-rooms-and-queueing-users.md)

---

**Navigation:** [Prev: 05 Priority & Criticality-Based Shedding](./05-priority-and-criticality-based-shedding.md) | [Module Index](./README.md) | [Next: 07 Virtual Waiting Rooms & Queueing Users](./07-virtual-waiting-rooms-and-queueing-users.md)
