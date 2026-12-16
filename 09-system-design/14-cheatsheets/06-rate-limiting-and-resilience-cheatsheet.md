# 06 — Rate Limiting & Resilience Cheatsheet

> Rate-limiting algorithms, circuit breakers, bulkheads, hedged requests, and adaptive concurrency control.

---

## 1. Rate-Limiting Algorithms Comparison

| Algorithm | How It Works | Burst Handling | Memory / State | Best For |
| :--- | :--- | :--- | :--- | :--- |
| **Token Bucket** | Tokens added at rate `r`, bucket holds `b` max | Allows controlled bursts up to `b` | `O(1)` (`tokens, last_ts`) | API gateways, user quotas (Stripe, AWS) |
| **Leaky Bucket** | FIFO queue drained at constant rate `r` | Smooths bursts into steady outflow | `O(queue_size)` | Protecting fragile downstream DBs |
| **Fixed Window Counter** | Counter per `[t, t+W)` | **2x boundary spike** at window edge | `O(1)` (`count`) | Simple coarse protection |
| **Sliding Window Log** | Store timestamp of every request in `[now-W, now]` | Exact; zero boundary spike | `O(max_req)` | Strict security/auth limits (low QPS) |
| **Sliding Window Counter** | Weighted sum of prev + current fixed window | Smooths boundary spike (`~0.003%` err) | `O(1)` (`2 counters`) | Distributed high-QPS Redis rate limiting |

- **Token Bucket Burst Math:** Max requests in duration `T`: `N_max = b + r * T`. Return `429 Too Many Requests` with `Retry-After` and `X-RateLimit-Remaining` headers.

---

## 2. Resilience Patterns Matrix

| Pattern | Mechanism | Protects Against | Key Tuning Knob |
| :--- | :--- | :--- | :--- |
| **Circuit Breaker** | `Closed` -> `Open` (fail fast on error threshold) -> `Half-Open` (probe) | Cascading failure & wasted threads on dead downstream | Failure rate (`50%` over `20` reqs), open sleep (`30 s`) |
| **Bulkhead** | Isolate thread/connection pools per downstream dependency | 1 slow dependency starving all other endpoints | Max concurrent calls / pool size per tenant or route |
| **Adaptive Concurrency** | Dynamically adjusts in-flight limit via RTT gradient (AIMD / Vegas) | Static limits that break when downstream latency shifts | Target min RTT, `min_limit`, `max_limit` |
| **Hedged Requests** | Fire backup request to 2nd replica if 1st hasn't replied by `p95` | Tail latency spikes (`p99`) on read-only idempotent calls | Hedge delay = `p95` (adds `<= 5%` extra load) |
| **Timeout + Retry + Jitter** | Strict per-hop deadline + exponential backoff + full jitter | Hanging sockets & synchronized retry storms | `sleep = rand(0, min(cap, base * 2^attempt))` |

---

## 3. Resilience Decision Tree

```mermaid
flowchart TD
    A["Incoming Request at Edge / Service"] --> B{"Rate Limit Exceeded?"}
    B -->|Yes| R429["429 Too Many Requests + Retry-After"]
    B -->|No| C{"Load Shed / Priority Check?"}
    C -->|Shed| R503["503 Service Unavailable (Fail Fast)"]
    C -->|Admit| D{"Circuit Breaker Open?"}
    D -->|Yes| FB["Return Cached / Degraded Fallback"]
    D -->|No| E["Bulkhead Pool -> Downstream (Strict Timeout)"]
```
*Legend: Reject cheap at the edge (rate limit -> load shed -> circuit breaker) before consuming expensive worker threads or DB connections.*

---

## 4. Behavior Under 10x and 100x Unexpected Traffic

| Load / Failure | What Breaks | Defense |
| :--- | :--- | :--- |
| **10x Legitimate Burst** | Token bucket drains; Redis rate-limiter becomes hot bottleneck | Local in-memory token batching (sync to Redis every `100 ms` or `N` tokens) |
| **100x Retry Storm** | Every client retries 3x -> `400x` total load at origin | **Retry budget** (cap retries at `<= 10%` of requests), **fail-open/fail-fast** without retry on `429`/`503` |
| **100x Hedge Amplification** | If all replicas are slow simultaneously, hedging doubles traffic (`2x` overload) | Disable hedging automatically when concurrency/CPU `> 70%` |
| **Redis Rate-Limiter Down** | Blocking on Redis timeout crashes API gateway | **Fail-open** with local fallback limiter (`50 ms` Redis timeout) |

---

## 5. Quick Failure-Mode Checklist
- **Retrying non-idempotent `POST /charge`?** Always require an `Idempotency-Key` header before enabling retries.
- **Retrying at every microservice layer?** 3 retries across 3 hops = `4^3 = 64x` amplification! Retry only at the outermost client or edge.
- **No timeouts on outbound HTTP/gRPC?** Default infinite timeouts leak sockets until the pod OOMs.

---

**Navigation:** [Previous: 05 Messaging & Streaming Cheatsheet](./05-messaging-and-streaming-cheatsheet.md) | [Module Index](./README.md) | [Next: 07 Unexpected Traffic & Incident Cheatsheet](./07-unexpected-traffic-and-incident-cheatsheet.md)
