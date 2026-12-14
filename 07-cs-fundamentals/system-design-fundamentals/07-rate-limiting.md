# Rate Limiting

> **Summary:** Rate limiting controls the rate of incoming requests to protect services from abuse, cascading overload, and noisy neighbors using algorithms like Token Bucket, Leaky Bucket, and Sliding Window.

| Attribute | Details |
| :--- | :--- |
| **Subject** | System Design |
| **Level** | Intermediate |
| **Prerequisites** | [Load Balancing](./01-load-balancing.md), [Caching](./02-caching.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 25–30 min |
| **Status** | Complete |

---

## Table of Contents
- [1. What It Is](#1-what-it-is)
- [2. Why It Exists](#2-why-it-exists)
- [3. Intuition & Analogy](#3-intuition--analogy)
- [4. How It Works](#4-how-it-works)
- [5. Key Terms](#5-key-terms)
- [6. Worked Example / Numerical](#6-worked-example--numerical)
- [7. Advantages, Disadvantages & Trade-Offs](#7-advantages-disadvantages--trade-offs)
- [8. Comparison Table](#8-comparison-table)
- [9. Real-World Usage](#9-real-world-usage)
- [10. Common Misconceptions](#10-common-misconceptions)
- [11. Quick Revision](#11-quick-revision)
- [12. Interview Questions with Answers](#12-interview-questions-with-answers)
- [13. Practice Problems with Solutions](#13-practice-problems-with-solutions)
- [14. Further Reading](#14-further-reading)

---

## 1. What It Is
A **rate limiter** restricts how many requests a client (by IP, user ID, or API key) can make within a time window. Requests within quota are forwarded; excess requests are rejected (typically HTTP `429 Too Many Requests` with `Retry-After` and `X-RateLimit-*` headers) or queued.

---

## 2. Why It Exists
1. **DoS & Brute-Force Protection:** Stops scrapers, credential stuffers, and accidental infinite retry loops from exhausting servers.
2. **Prevent Cascading Overload:** Sheds excess traffic at the API Gateway before it hits expensive databases or downstream paid APIs.
3. **Fairness (Noisy Neighbor Prevention):** Ensures one heavy tenant cannot starve other tenants on a shared multi-tenant platform.
4. **Tiered Monetization:** Enforces plan quotas (e.g., Free = 100 req/min, Pro = 10,000 req/min).

---

## 3. Intuition & Analogy
Imagine a nightclub with a bouncer and a coat-check counter:
- **Token Bucket:** A bucket holds up to 10 tokens, and someone drops 2 new tokens in every second. If a group of 8 arrives, they grab 8 tokens and walk right in (**burst allowed**), then future arrivals are limited to 2/sec.
- **Leaky Bucket:** People wait in a narrow hallway (FIFO queue) and a turnstile lets exactly 2 people through every second (**smooth constant outflow**). If the hallway is full, newcomers are turned away.
- **Fixed Window:** The bouncer clicks a tally counter and resets it to zero at the top of every minute—meaning 100 people could sneak in at `:59` and another 100 at `:01` (**boundary spike**).

---

## 4. How It Works

```mermaid
flowchart LR
    C["Client Request"] --> GW["API Gateway / Rate Limiter"]
    GW -->|"Atomic Lua Script"| Redis[("Redis Cluster")]
    Redis -->|"Allowed (tokens >= 1)"| App["Backend Service"]
    Redis -->|"Denied (tokens == 0)"| R429["HTTP 429 + Retry-After"]
```

### Core Algorithms
1. **Token Bucket:**
   - Bucket has capacity $B$ (max burst) and refills at rate $r$ tokens/sec.
   - Each request consumes 1 token. If tokens $< 1$, reject.
   - Allows controlled bursts up to $B$ while enforcing long-term average rate $r$.
2. **Leaky Bucket:**
   - Requests enter a fixed-size FIFO queue (capacity $B$) and drain at a constant rate $r$.
   - Smooths bursty traffic into a steady stream; drops requests if the queue is full.
3. **Fixed Window Counter:**
   - Key = `user_id:current_minute`. Increment atomically; reject if $> \text{limit}$.
   - *Flaw:* Allows up to $2\times$ limit across a window boundary (e.g., 100 at `12:00:59` + 100 at `12:01:01`).
4. **Sliding Window Log:**
   - Store timestamp of every request in a Redis Sorted Set (`ZSET`). Count entries in `[now - window, now]`.
   - Exact, no boundary spike, but high memory ($O(\text{limit})$ per user).
5. **Sliding Window Counter (Hybrid):**
   - Weighted average of current and previous fixed windows:
     $$\text{count} = \text{prev\_count} \times \left(1 - \frac{\text{elapsed}}{\text{window}}\right) + \text{curr\_count}$$
   - $O(1)$ memory per user, eliminates boundary spikes with minimal approximation error.

---

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Token Bucket** | Algorithm allowing bursts up to bucket capacity while refilling at a steady rate. |
| **Leaky Bucket** | Queue-based algorithm smoothing traffic into a constant output rate. |
| **Sliding Window Counter** | $O(1)$ memory approximation combining current and previous fixed-window counts. |
| **HTTP 429** | Standard status code ("Too Many Requests") returned when a limit is exceeded. |
| **Fail-Open vs. Fail-Closed** | Allowing traffic vs. blocking traffic if the rate-limiter store (Redis) becomes unreachable. |
| **Race Condition (TOCTOU)** | Time-of-check-to-time-of-use bug solved by executing check-and-decrement atomically in Redis Lua. |

---

## 6. Worked Example / Numerical
**Scenario 1: Token Bucket**
- Bucket capacity $B = 10$ tokens, refill rate $r = 2\text{ tokens/sec}$.
- At $t = 0\text{s}$, bucket is full (10 tokens).
- A burst of 8 requests arrives at $t = 0\text{s}$ -> all 8 succeed, 2 tokens remain.
- At $t = 2.5\text{s}$, $2.5 \times 2 = 5$ tokens have refilled -> bucket now has $\min(10, 2 + 5) = 7$ tokens.

**Scenario 2: Sliding Window Counter**
- Limit = 100 requests/minute.
- Previous minute (`12:00`) had **80** requests.
- Current minute (`12:01`) is **15 seconds** in ($\text{elapsed}/\text{window} = 15/60 = 0.25$) and has **30** requests so far.
- Estimated requests in last 60s:
  $$\text{count} = 80 \times (1 - 0.25) + 30 = 80 \times 0.75 + 30 = 60 + 30 = 90 < 100 \implies \text{Allowed!}$$

---

## 7. Advantages, Disadvantages & Trade-Offs
| Algorithm | Advantages | Disadvantages |
| :--- | :--- | :--- |
| **Token Bucket** | Memory-efficient ($O(1)$ per user); allows legitimate bursts; easy to tune. | Two parameters ($B, r$) to tune; requires atomic update in distributed setup. |
| **Leaky Bucket** | Guarantees smooth, predictable downstream rate. | Bursty legitimate traffic gets delayed or dropped; queue adds latency. |
| **Fixed Window** | Dead simple (`INCR` + `EXPIRE`). | 2x boundary spike vulnerability. |
| **Sliding Window Log** | 100% accurate, zero boundary spikes. | High memory cost (stores every request timestamp). |
| **Sliding Window Counter** | $O(1)$ memory, smooths boundary spikes (~99.99% accurate). | Slight approximation assuming uniform distribution in previous window. |

---

## 8. Comparison Table
| Criterion | Token Bucket | Leaky Bucket | Fixed Window | Sliding Window Log | Sliding Window Counter |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Memory per Key** | $O(1)$ (2 numbers) | $O(B)$ (queue) | $O(1)$ (1 counter) | $O(\text{Limit})$ | $O(1)$ (2 counters) |
| **Handles Bursts?** | Yes (up to $B$) | Smooths them | Yes (2x at edge!) | Yes | Yes |
| **Accuracy** | Exact | Exact | Boundary spike | Exact | Approximate (~0.003% err) |
| **Common Users** | AWS API GW, Stripe | NGINX `limit_req` | Simple Redis apps | Strict security rules | Cloudflare, high-scale APIs |

---

## 9. Real-World Usage
- **API Gateways:** Kong, Envoy, AWS API Gateway, and Cloudflare enforce rate limits at the edge before requests ever reach application servers.
- **Distributed Redis + Lua:** Store token bucket state (`tokens`, `last_refill_ts`) in Redis and execute refill + decrement inside a single atomic **Lua script** to prevent race conditions across stateless gateway nodes.
- **Response Headers:** Return `X-RateLimit-Limit`, `X-RateLimit-Remaining`, and `Retry-After` so well-behaved SDKs back off automatically.

---

## 10. Common Misconceptions
1. **"Rate limiting inside each app server's local RAM works fine."**
   - *Reality:* With 20 app servers behind a Round Robin LB, a user gets 20x the limit—and worse, one user can exhaust a single node if routed unevenly. Distributed rate limiting needs shared state (Redis) or consistent hashing.
2. **"Always fail closed if Redis goes down."**
   - *Reality:* For most consumer APIs, failing **open** (allowing traffic through while alerting ops) is safer than taking down 100% of your product because the rate-limiter Redis blipped.
3. **"Rate limiting and load shedding are the same thing."**
   - *Reality:* Rate limiting protects against *per-client* quotas; **load shedding** protects the *server itself* based on global CPU/queue depth regardless of who sent the requests.

---

## 11. Quick Revision
- **Token Bucket:** $O(1)$ memory, allows bursts up to $B$, refills at $r$/sec.
- **Leaky Bucket:** FIFO queue draining at constant rate $r$ (smooths bursts).
- **Fixed Window:** Simple, but allows 2x burst across window boundaries.
- **Sliding Window Counter:** $O(1)$ memory, weighted sum of previous + current window, stops boundary spikes.
- **Distributed Race Condition:** Solve with atomic **Redis Lua scripts**, not `GET` then `SET`.
- **1-Minute Spoken Interview Answer:** "A rate limiter protects APIs from abuse, noisy neighbors, and cascading overload by capping requests per client. In distributed systems, we typically run it at the API Gateway backed by Redis using atomic Lua scripts to avoid race conditions. Token Bucket is the most popular algorithm because it uses $O(1)$ memory per user and allows short bursts while enforcing a steady average rate, whereas Sliding Window Counter is great when we want strict per-window accuracy without storing every timestamp."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Compare Token Bucket and Leaky Bucket. When would you use each?</summary>

- **Concise Answer (2–5 sentences):** Token Bucket refills tokens at a steady rate up to a max capacity, allowing clients to spend saved tokens in a burst. Leaky Bucket places requests in a FIFO queue and drains them at a fixed constant rate, smoothing all bursts into steady output. Use Token Bucket for general APIs where occasional user bursts are normal; use Leaky Bucket when protecting a fragile downstream system that needs a strictly constant rate.
- **Go Deeper:** In Token Bucket, you don't actually need a background timer refilling buckets every second—you lazily compute `new_tokens = (now - last_ts) * rate` whenever a request arrives!
- **Likely Follow-Up:** *How much memory does a lazy Token Bucket take per user?* Answer: Just two numbers (`tokens` and `last_refill_timestamp`), ~16–32 bytes plus Redis key overhead.
- **Common Trap:** Thinking you need a cron job or background thread to refill millions of user token buckets every second.
</details>

<details>
<summary>2. [Basic] What is the "boundary spike" problem in Fixed Window rate limiting?</summary>

- **Concise Answer (2–5 sentences):** In a Fixed Window counter (e.g., 100 req/min), counters reset at the top of each minute. A client can send 100 requests at `12:00:59` and another 100 requests at `12:01:01`—sending 200 requests in 2 seconds (2x the intended limit). Sliding Window Log or Sliding Window Counter eliminates this spike.
- **Go Deeper:** While 2x for one user might be tolerable, if thousands of automated clients synchronize on top-of-the-minute retries, the combined 2x spike can overload backends.
- **Likely Follow-Up:** *Why is Sliding Window Counter preferred over Sliding Window Log at scale?* Answer: Sliding Window Log stores every timestamp ($O(\text{limit})$ RAM), whereas Sliding Window Counter only stores 2 integer counters per key ($O(1)$ RAM).
- **Common Trap:** Assuming Fixed Window is "good enough" for strict security endpoints like login/OTP verification.
</details>

<details>
<summary>3. [Intermediate] How do you avoid race conditions in a distributed Redis rate limiter?</summary>

- **Concise Answer (2–5 sentences):** If two gateway nodes simultaneously read `tokens = 1`, both see `tokens >= 1` and both allow the request before writing `0` back (a TOCTOU race condition). You prevent this by executing the read-calculate-write logic inside a single atomic **Redis Lua script** (or Redis `INCR` for simple counters), since Redis executes Lua scripts single-threadedly without interleaving.
- **Go Deeper:** Optimistic locking (`WATCH`/`MULTI`/`EXEC`) also works, but under high contention on a hot key, retries hurt latency—Lua scripts complete in one network round-trip.
- **Likely Follow-Up:** *What if a single Redis node can't handle 500,000 rate-limit checks/sec?* Answer: Shard Redis by client key (`user_id` or `IP`), or keep a tiny local in-memory quota cache on each gateway and sync batches to Redis periodically.
- **Common Trap:** Suggesting distributed locks (`Redlock`) around every API request—that adds 3+ round-trips per request and destroys API latency.
</details>

<details>
<summary>4. [Intermediate] Should a rate limiter "fail open" or "fail closed" if Redis goes down?</summary>

- **Concise Answer (2–5 sentences):** For most user-facing APIs, a rate limiter should **fail open** (let traffic pass while firing a high-priority alert) so a Redis outage doesn't cause a total site outage. However, for high-risk endpoints (like password reset, OTP, or expensive paid AI/SMS APIs), you may **fail closed** or fall back to a coarse local in-memory rate limiter on each gateway node.
- **Go Deeper:** A hybrid "local fallback" is best: if Redis times out (e.g., >5 ms), each gateway enforces a local per-node emergency limit until Redis recovers.
- **Likely Follow-Up:** *Why set a super-short timeout (e.g., 5 ms) on Redis rate-limit calls?* Answer: Rate limiting sits on the critical path of *every* API request; a hanging Redis call would stall all user traffic.
- **Common Trap:** Blindly saying "always fail closed" without considering availability impact on paying customers.
</details>

<details>
<summary>5. [Intermediate] What identifier should you rate limit by: IP address, User ID, or API Key?</summary>

- **Concise Answer (2–5 sentences):** For unauthenticated endpoints (login, signup, public pages), rate limit by **IP address** (plus device fingerprint/subnet if needed). For authenticated endpoints, rate limit by **User ID or API Key**, because thousands of users behind a corporate NAT, university, or mobile carrier share a single public IP.
- **Go Deeper:** In practice, you layer both: a generous global/IP limit at the CDN/WAF edge to stop DDoS bots, and a finer per-user/per-tenant limit at the API Gateway.
- **Likely Follow-Up:** *What if an attacker rotates IPs (botnet)?* Answer: Combine IP limits with endpoint-specific rules, CAPTCHAs/proof-of-work challenges, and WAF behavioral rules.
- **Common Trap:** Rate limiting an authenticated B2B API strictly by IP—a single office building's NAT IP will block an entire customer company!
</details>

<details>
<summary>6. [Intermediate] How do you implement rate limiting for *different* request costs (e.g., `GET /ping` vs. `POST /export-csv`)?</summary>

- **Concise Answer (2–5 sentences):** Use **weighted Token Bucket** (or cost-based quotas) where cheap endpoints consume 1 token, medium queries consume 5 tokens, and heavy exports consume 50 tokens. Alternatively, apply separate rate-limit buckets per route group (e.g., 1,000 req/min for reads, 10 req/min for exports).
- **Go Deeper:** GraphQL APIs use query-complexity scoring to calculate the token cost dynamically before executing the query.
- **Likely Follow-Up:** *What if you don't know the exact cost until the query finishes (e.g., variable DB scan)?* Answer: Deduct an estimated cost upfront and refund/adjust the difference after execution.
- **Common Trap:** Counting a 10-second analytics export and a 1 ms health check as equal "1 request" units.
</details>

<details>
<summary>7. [Advanced] How can you scale a distributed rate limiter to millions of RPS without making Redis a bottleneck?</summary>

- **Concise Answer (2–5 sentences):** Combine **local in-memory caching** on gateway nodes with asynchronous Redis synchronization: each gateway buffers increments locally for 100–500 ms and flushes batches to Redis, or caches "already blocked" keys locally until their `Retry-After` expires. You can also shard Redis by client ID across a cluster.
- **Go Deeper:** Caching blocked clients locally in-memory means an abusive bot hammering 50,000 RPS gets rejected in nanoseconds at the gateway without touching Redis at all!
- **Likely Follow-Up:** *What is the trade-off of local buffering + async sync?* Answer: Slight over-admission (a client might exceed the limit by a few percent across nodes during the 200 ms sync window), which is acceptable for most APIs.
- **Common Trap:** Sending a synchronous Redis network call for every single packet of a DDoS flood.
</details>

<details>
<summary>8. [Advanced] How do you design a *client-side* rate limiter when calling a third-party API with strict quotas?</summary>

- **Concise Answer (2–5 sentences):** Place a shared outbound proxy or distributed token bucket in front of all worker nodes calling the third party, configured slightly below the vendor's limit. If a `429` still occurs, honor `Retry-After` or apply exponential backoff with full jitter, and use a queue to smooth bursts.
- **Go Deeper:** Adding **jitter** to retries prevents synchronized retry storms where 100 workers all wake up at the exact same millisecond after `Retry-After` expires.
- **Likely Follow-Up:** *Why use a centralized outbound proxy/limiter instead of dividing the quota by $N$ workers?* Answer: If you have 50 workers and the limit is 100 RPS, 2 RPS/worker wastes capacity whenever some workers are idle; a shared limiter pools the quota.
- **Common Trap:** Retrying `429` responses immediately in a tight loop, which extends the vendor's ban window.
</details>

---

## 13. Practice Problems with Solutions

1. **Problem:** A Sliding Window Counter rate limiter allows 600 requests/hour. In the previous hour (`14:00–15:00`), a user made 480 requests. At `15:20:00` (20 minutes into the current hour), they have made 250 requests. Will their next request be allowed?
   - **Solution:**
     - Weight of previous window = $1 - \frac{20}{60} = \frac{2}{3}$.
     - Weighted count = $480 \times \frac{2}{3} + 250 = 320 + 250 = 570$.
     - Since $570 < 600$, the request is **allowed** (new count = 571).

2. **Problem:** Estimate Redis RAM needed to rate-limit 50 million daily active users using a Token Bucket storing `user_id` (16B), `tokens` (8B), `last_ts` (8B), plus ~48B Redis hash/key overhead per entry.
   - **Solution:**
     - Per user = $16 + 8 + 8 + 48 = 80\text{ bytes}$.
     - Total RAM = $50{,}000{,}000 \times 80\text{ B} = 4{,}000{,}000{,}000\text{ B} \approx 4\text{ GB}$ (easily fits on a single 16 GB Redis node!).

---

## 14. Further Reading
- [Cloudflare Blog — How We Built Rate Limiting Capable of Scaling to Millions of Domains](https://blog.cloudflare.com/counting-things-a-lot-of-different-things/)
- [Stripe Engineering — Scaling Your API with Rate Limiters](https://stripe.com/blog/rate-limiters)
- [Redis — Rate Limiting Pattern](https://redis.io/glossary/rate-limiting/)

---
**Navigation:** [Previous: API Design Basics](./06-api-design-basics.md) | [Module Index](./README.md) | [Next: Back-of-the-Envelope Estimation](./08-back-of-the-envelope-estimation.md)
