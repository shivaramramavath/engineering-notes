# Distributed Rate Limiter (Classic System Design Problem)

> Design a low-latency (`<= 2 ms` p99) distributed rate limiter for an API gateway handling `~463K QPS` peak and `46M QPS` under 100x DDoS/retry storms, using atomic Redis Lua scripts, local token-bucket batching, and fail-open protection.

| Metadata | Value |
| :--- | :--- |
| **Type** | Classic Design Problem |
| **Level** | Intermediate |
| **Prerequisites** | [API Gateway & Rate Limiting](../01-networking-and-edge/README.md), [Caching & Redis](../03-caching/README.md), [Load Shedding](../07-reliability-and-unexpected-traffic/README.md) |
| **Time to Read** | 25–30 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [Requirements & Clarifying Questions](#1-requirements--clarifying-questions)
2. [Capacity Estimation (Worked Math)](#2-capacity-estimation-worked-math)
3. [API Design](#3-api-design)
4. [Data Model & Storage Choices](#4-data-model--storage-choices)
5. [High-Level Architecture & Request Flows](#5-high-level-architecture--request-flows)
6. [Deep Dives (Hardest Parts)](#6-deep-dives-hardest-parts)
7. [The Scaling Path (1x -> 10x -> 100x -> Multi-Region)](#7-the-scaling-path-1x---10x---100x---multi-region)
8. [Bottlenecks & Hot Spots](#8-bottlenecks--hot-spots)
9. [Handling Unexpected Traffic (Spikes, Storms & Degradation)](#9-handling-unexpected-traffic-spikes-storms--degradation)
10. [Failure Scenarios Table](#10-failure-scenarios-table)
11. [Consistency & Correctness Choices](#11-consistency--correctness-choices)
12. [Security & Abuse Prevention](#12-security--abuse-prevention)
13. [Observability & SLOs](#13-observability--slos)
14. [Cost & Efficiency](#14-cost--efficiency)
15. [Trade-Offs & Alternatives](#15-trade-offs--alternatives)
16. [Curveball Follow-Up Questions](#16-curveball-follow-up-questions)
17. [Strong vs Weak Interview Answer](#17-strong-vs-weak-interview-answer)
18. [Further Reading](#18-further-reading)

---

## 1. Requirements & Clarifying Questions

### Functional Requirements
1. **Multi-Dimensional Rules:** Limit by `user_id`, `api_key`, `ip_address`, `tenant_id`, or `endpoint` (e.g., `100 req/min` on `/v1/login`, `10,000 req/sec` on `/v1/events`).
2. **Standard HTTP Feedback:** Return `429 Too Many Requests` with `X-RateLimit-Limit`, `X-RateLimit-Remaining`, and `Retry-After` headers.
3. **Dynamic Rule Updates:** Operators can update limits without restarting API gateways (propagated within `< 10 s`).
4. **Modes:** Enforce mode (block with `429`) and Shadow/Dry-Run mode (log only, for safely testing new rules).

### Non-Functional Requirements
- **Ultra-Low Latency:** Added overhead `p99 <= 2 ms` per API call.
- **Availability:** `99.999%` — the rate limiter must **never** become a single point of failure that takes down the API.
- **Scale:** `50M` DAU, `200` API requests/user/day (`~10B req/day`).
- **Accuracy:** Exactness is secondary to latency at extreme scale; `< 1–5%` drift under distributed bursts is acceptable for general APIs (except billing/auth).

### Key Clarifying Questions to Ask
- *Fail-open or fail-closed if the rate-limit store is unreachable?* **Fail-open** for general APIs (availability over strict limiting), **fail-closed** (or fall back to strict local per-node limit) for `/login`, `/otp`, or payment endpoints.
- *Client-side vs Gateway-side?* **API Gateway middleware** (Envoy/Nginx/Kong) or sidecar, never inside each microservice independently.

---

## 2. Capacity Estimation (Worked Math)

Assumptions: `50M` DAU, `200` req/user/day, `4x` peak-to-average factor, `5M` concurrently active rate-limit keys in a 1-minute window, `128 B` per key in Redis (including dictionary/TTL metadata), single Redis shard capacity `~100,000 ops/sec`.

| Metric | Formula | Value |
| :--- | :--- | :--- |
| **Avg QPS** | `(50,000,000 * 200) / 86,400 s` | **`115,741 QPS`** (~116K/s) |
| **Peak QPS (4x)** | `115,741 * 4` | **`462,963 QPS`** (~463K/s) |
| **10x Spike QPS** | `462,963 * 10` | **`4,629,630 QPS`** (~4.63M/s) |
| **100x Spike QPS** | `462,963 * 100` | **`46,296,296 QPS`** (~46.3M/s) |
| **Active Redis RAM (5M keys)** | `5,000,000 * 128 B` | **`640 MB`** |
| **Redis Shards @ Peak (100K/shard)** | `ceil(462,963 / 100,000)` | **`5 shards`** (provision 8–12 for headroom) |
| **Redis Shards @ 10x (sync)** | `ceil(4,629,630 / 100,000)` | **`47 shards`** (or **< 5** with local token batching!) |

---

## 3. API Design

### Internal Check RPC (Gateway -> Rate Limiter Service, or Gateway -> Redis Lua directly)
```json
// gRPC CheckRateLimit(descriptors)
{
  "domain": "public_api",
  "descriptors": [
    { "key": "tenant_id", "value": "acme_corp" },
    { "key": "endpoint", "value": "POST:/v1/orders" }
  ],
  "hits": 1
}
// Response:
{
  "allowed": true,
  "remaining": 42,
  "reset_after_ms": 18400
}
```

### HTTP Response Headers (Gateway -> Client)
- Allowed: `200 OK` + `X-RateLimit-Limit: 100`, `X-RateLimit-Remaining: 42`, `X-RateLimit-Reset: 1734278460`
- Throttled: `429 Too Many Requests` + `Retry-After: 19`

---

## 4. Data Model & Storage Choices

### Rules Config Store (etcd / ZooKeeper / PostgreSQL + CDN)
- Stores rule definitions: `(domain, key_pattern, limit, window_sec, burst, mode)`.
- Watched by gateways via long-poll / gRPC stream; cached in gateway RAM (`0 ms` lookup).

### Counter Store (Redis Cluster / Valkey)
- **Why Redis?** Sub-millisecond in-memory latency, native `TTL` expiration, and **Lua scripting** for atomic read-modify-write without distributed locks.
- **Key Structure:** `rl:{domain}:{rule_id}:{subject_id}` -> Hash `{ tokens, last_refill_ms }` or String counter.

---

## 5. High-Level Architecture & Request Flows

```mermaid
flowchart LR
    C["Client"] --> GW["API Gateway / Envoy"]
    GW --> L1["Local L1 Token Cache"]
    L1 -->|Quota Available| Svc["Backend Service"]
    L1 -->|Refill / Strict| RL["Rate Limiter / Redis Cluster"]
    RL -->|Lua Script| R1[("Redis Shard 1..N")]
    Cfg[("Rules Config DB")] -.->|Watch / Stream| GW
    GW -->|Over Limit| R429["429 Too Many Requests"]
```

*Legend: Solid arrows = synchronous request path; dashed arrow = async rule-config propagation.*

### Request Flow
1. Request arrives at **API Gateway**; gateway extracts `(ip, user_id, endpoint)` and matches local **Rules Config**.
2. **Fast Path (Local L1 Cache / Batching):** If the gateway has pre-fetched tokens for this key (or key is already known-blocked in a local deny-cache), it decides in **`< 0.05 ms`** without touching Redis.
3. **Distributed Path:** Otherwise, gateway (or Envoy RLS sidecar) executes an **atomic Lua script** on the target **Redis Cluster** shard.
4. If `allowed == false`, gateway immediately returns `429` with `Retry-After` and never forwards to backend services.

---

## 6. Deep Dives (Hardest Parts)

### A. Rate Limiting Algorithms Compared

| Algorithm | Memory / Key | Burst Handling | Boundary Spike? | Best For |
| :--- | :--- | :--- | :--- | :--- |
| **Token Bucket** | 16 B (`tokens, ts`) | Allows controlled burst up to `capacity` | No | **General APIs (Default)** |
| **Leaky Bucket (GCRA)** | 8 B (`TAT` timestamp) | Smooths output to constant rate | No | Downstream protection / webhooks |
| **Fixed Window Counter** | 8 B (`count`) | 2x burst at window edges (`00:59` + `01:01`) | **Yes (2x)** | Coarse DDoS / cheap limits |
| **Sliding Window Log** | `O(N)` timestamps | Exact | No | Low-volume strict limits only |
| **Sliding Window Counter** | 16 B (`prev, curr`) | Weighted avg of prev + curr window | Negligible (`< 0.1%`) | Memory-efficient smooth limits |

**Why GCRA (Generic Cell Rate Algorithm) / Token Bucket wins:** Only **1–2 integers** per key in Redis, zero boundary-spike bug, and trivial to execute atomically in a 15-line Redis Lua script.

### B. Atomicity Without Race Conditions
- A naive `GET` -> check -> `INCR` in application code has a **TOCTOU race condition** under concurrent requests.
- **Fix:** Run a single **Redis Lua script** (or `EVALSHA`). Because Redis executes Lua scripts atomically on the single-threaded event loop, two concurrent requests never read stale token counts.

### C. Local Token Batching & Deny-Caching (Cutting Redis QPS by 90%+)
- At `4.63M QPS` (10x), hitting Redis on every request needs `47+` shards and adds network RTT.
- **Token Batching:** Each gateway node requests a batch of `K` tokens (e.g., `K = 10` or `50`) from Redis in one `EVALSHA` call and serves the next `K-1` requests from local RAM.
- **Local Deny-Cache:** Once Redis returns `allowed = false` with `retry_after_ms = 5000`, the gateway caches `blocked` locally for `min(retry_after_ms, 1000 ms)`, dropping abusive retries at the edge with **zero Redis calls**.

---

## 7. The Scaling Path (1x -> 10x -> 100x -> Multi-Region)

| Stage | QPS | Architecture Changes |
| :--- | :--- | :--- |
| **1x (Baseline)** | `463K/s` | 5–8 Redis shards; direct Lua `EVALSHA` per request from API Gateways. |
| **10x** | `4.63M/s` | Enable **local token batching** (`K=20`) + **local deny-cache** on gateways; cuts Redis load by 10x–20x. |
| **100x** | `46.3M/s` | Push IP/coarse rate limits to **CDN / L4 XDP/eBPF** at network edge; gateways fall back to **local per-node rate limiting** if Redis saturates. |
| **Multi-Region** | Global | **Per-region independent quotas** (divide global limit by active regions, or use GeoDNS stickiness). *Never* do synchronous cross-region Redis calls (`+150 ms` RTT violates `2 ms` SLO). |

---

## 8. Bottlenecks & Hot Spots

1. **Hot Key (Single Abusive Tenant / IP):** One attacker sends `2M QPS` with the same `api_key`, hammering **one Redis shard**.
   - *Mitigation:* **Local deny-cache** on every gateway stops repeated Redis calls once the key is throttled; **CDN/WAF** blocks the IP at L4/L7 before it reaches the gateway.
2. **Redis Connection Exhaustion:** `500` gateway pods × `100` connections = `50,000` TCP connections per Redis shard.
   - *Mitigation:* Use Envoy's local **Rate Limit Service (RLS)** sidecar or connection-pooled gRPC proxies with HTTP/2 multiplexing and Redis pipelining.

---

## 9. Handling Unexpected Traffic (Spikes, Storms & Degradation)

| Scenario | What Breaks First | Mitigation & Graceful Degradation |
| :--- | :--- | :--- |
| **10x Flash Crowd (Legitimate)** | Redis CPU approaches 80% | Gateways dynamically switch from `batch=1` to `batch=20` tokens; non-critical endpoints use local-only limits. |
| **100x DDoS / Retry Storm** | Gateway-to-Redis network & Redis event loop | **1) Local deny-cache** drops throttled callers in `< 0.05 ms`; **2) Fail-open circuit breaker** (if Redis RTT > `5 ms`, bypass Redis and enforce **local per-pod emergency cap**). |
| **Thundering Herd at `:00` (Fixed Window)** | Clients all retry simultaneously when `Retry-After` expires | Add **random jitter** (`Retry-After: 19 + rand(0, 5)`) and use **Token Bucket / GCRA** instead of Fixed Window. |

---

## 10. Failure Scenarios Table

| Failure | Blast Radius | Detection | Automated Recovery |
| :--- | :--- | :--- | :--- |
| **Redis Shard Down** | `1/N` keys lose distributed state | Timeout `> 3 ms` / connection refused | Circuit breaker opens in `100 ms`; gateways **fail-open** (or use local per-pod fallback limit for auth); Redis Sentinel/Cluster promotes replica. |
| **Bad Rule Push (Limit = `0`)** | 100% of API traffic gets `429` | Sudden `429` spike `> 50%` | Automated canary rule rollout (1% -> 10% -> 100%) + instant rollback on `429` anomaly; Shadow mode validation first. |
| **Clock Skew Across Gateways** | Inconsistent refill timestamps | NTP drift alert `> 50 ms` | Compute `NOW()` **inside Redis** (`redis.call('TIME')`), never trust client/gateway wall clocks! |

---

## 11. Consistency & Correctness Choices

- **Single-Region:** **Atomic per-key consistency** via Redis Lua (`TIME` + read + write in one single-threaded step).
- **Multi-Region:** **Eventual / partitioned consistency.** Syncing every request across continents is impossible at `<= 2 ms`. Either split quota per region (`limit / R`) or asynchronously gossip usage counters every `1–5 s` (accepting brief `~5%` overshoot during cross-region failover).

---

## 12. Security & Abuse Prevention

1. **Spoofed `X-Forwarded-For`:** Only trust the rightmost IP added by your own L7 Load Balancer/CDN; otherwise attackers spoof headers to bypass IP limits.
2. **Key Cardinality Bomb (OOM):** Attackers send random `User-Agent` or random query params as rate-limit keys to OOM Redis.
   - *Mitigation:* Only rate-limit on authenticated `user_id`, validated `api_key`, or source IP; set `maxmemory-policy allkeys-lru` on Redis so Redis never crashes with OOM.

---

## 13. Observability & SLOs

| SLI | SLO Target | Alert Threshold |
| :--- | :--- | :--- |
| Rate Limiter Check Latency (`p99`) | `<= 2 ms` | `> 4 ms` for 2 min |
| Fail-Open / Fallback Rate | `< 0.01%` | `> 0.5%` (indicates Redis degradation) |
| `429` Ratio per Endpoint | Baseline `< 1%` | `> 10%` sudden jump (attack or bad rule) |

---

## 14. Cost & Efficiency

- **Memory:** `640 MB` for `5M` active keys is tiny; **CPU & network PPS** dominate Redis cost.
- **Optimization:** Using **Redis pipelining** (batching multiple checks from one gateway worker) and **local token batching** reduces Redis cluster size from ~50 shards to ~5 shards at 10x scale—a **90% infrastructure cost reduction**.

---

## 15. Trade-Offs & Alternatives

| Decision | Chosen Option | Alternative | Why Chosen |
| :--- | :--- | :--- | :--- |
| **Algorithm** | Token Bucket / GCRA | Sliding Window Log | `O(1)` memory (16 B vs storing every request timestamp). |
| **Store** | Redis Cluster + Lua | Relational DB / Cassandra | Sub-millisecond latency + atomic Lua without distributed locks. |
| **Failure Mode** | Fail-open + local fallback | Fail-closed | A Redis hiccup must never cause a 100% API outage. |

---

## 16. Curveball Follow-Up Questions

<details>
<summary>1. What happens if Redis is unreachable? Should you fail-open or fail-closed?</summary>

- **Fail-open** for general read/write APIs so a rate-limiter outage doesn't take down the entire platform, paired with a **local per-gateway fallback cap** (e.g., each pod enforces `2x * (limit / num_pods)` in local RAM).
- **Fail-closed** (or strict local cap) only for high-risk endpoints like `/login`, `/reset-password`, or `/payments`.
</details>

<details>
<summary>2. How do you avoid clock skew bugs across 500 API gateway servers?</summary>

- Never pass the gateway's local timestamp into the token bucket calculation. Call `redis.call('TIME')` inside the Redis Lua script so the single authoritative shard clock governs all refills for a given key.
</details>

<details>
<summary>3. A client complains they got `429` even though their average QPS is below the limit. Why?</summary>

- **Micro-bursts:** If the limit is `60 req/min` (`1 req/sec`) with `burst = 5`, sending `10` requests in `100 ms` triggers `429` even though the 1-minute average is `< 60`. Fix by tuning `burst` capacity to match legitimate client concurrency.
</details>

<details>
<summary>4. How do you rate-limit by *both* per-user (`100/min`) and global tenant (`10,000/min`) atomically without wasting tokens if the second check fails?</summary>

- Execute a **two-phase or Lua multi-key check** (if co-located via hash tags `{tenant}`), or check the **most restrictive / cheapest** local limit first. If the tenant limit fails after user token deduction, either accept the 1-token drift or issue a compensating refund.
</details>

<details>
<summary>5. Why not use a gossip protocol between gateways instead of Redis?</summary>

- Gossip has `O(100ms–2s)` convergence lag and `O(N * M)` message overhead for millions of keys. It works well for **coarse, low-cardinality** global limits (e.g., 1,000 tenants), but fails for `5M+` fine-grained IP/user keys.
</details>

<details>
<summary>6. How do you safely roll out a stricter rate limit in production?</summary>

- Deploy in **Shadow / Dry-Run mode** first (log `would_throttle=true` metrics without returning `429`), verify false-positive rate against legitimate customers, then canary `1% -> 10% -> 100%`.
</details>

---

## 17. Strong vs Weak Interview Answer

| Dimension | Weak Answer | Strong Answer |
| :--- | :--- | :--- |
| **Algorithm & Atomicity** | "Use Fixed Window in Redis with `INCR`." | Explains 2x boundary spike, uses Token Bucket / GCRA in an atomic **Redis Lua** script with `redis.call('TIME')`. |
| **Resilience** | "If Redis dies, return 500 or 429." | Explains **fail-open** + **local per-pod fallback**, circuit breaker (`> 5 ms`), and **local deny-cache** for retry storms. |
| **10x / 100x Scale** | "Just scale Redis." | Uses **local token batching** (`K=20`), L4/CDN edge filtering, and jittered `Retry-After` to prevent thundering herds. |

---

## 18. Further Reading
- [Stripe Engineering — Scaling Your API with Rate Limiters](https://stripe.com/blog/rate-limiters)
- [Cloudflare — How We Built Rate Limiting Capable of Scaling to Millions of Domains](https://blog.cloudflare.com/counting-things-a-lot-of-different-things/)
- [Envoy Proxy — Global Rate Limiting Architecture](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/other_features/global_rate_limiting)

---

**Navigation:** [Prev: 00 URL Shortener](./00-url-shortener-and-link-analytics.md) | [Module Index](./README.md) | [Next: 02 Unique ID Generator](./02-unique-id-generator-snowflake-uuidv7.md)
