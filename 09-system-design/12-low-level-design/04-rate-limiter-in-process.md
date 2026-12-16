# In-Process Rate Limiter (Low-Level Design)

> Thread-safe, per-key rate limiter supporting Token Bucket, Leaky Bucket, and Sliding Window algorithms with lock-free CAS and bounded memory eviction.

| Metadata | Value |
| :--- | :--- |
| **Type** | Low-Level Design (LLD) |
| **Primary Sketch Language** | Java (interfaces, records, atomics) |
| **Prerequisites** | [`08-solid-design-patterns`](../../08-solid-design-patterns/README.md) |
| **Time to Read** | 25 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [Requirements (Functional & Non-Functional)](#1-requirements-functional--non-functional)
2. [Class Diagram (Mermaid)](#2-class-diagram-mermaid)
3. [Interfaces & Relationships (Java Sketches)](#3-interfaces--relationships-java-sketches)
4. [Design Patterns Used & Why](#4-design-patterns-used--why)
5. [Key Flows (Sequence Diagram)](#5-key-flows-sequence-diagram)
6. [Core Algorithms (Pseudocode / Java)](#6-core-algorithms-pseudocode--java)
7. [Extension Points](#7-extension-points)
8. [Concurrency & Thread-Safety Considerations](#8-concurrency--thread-safety-considerations)
9. [Test Cases](#9-test-cases)
10. [Interview Follow-Ups](#10-interview-follow-ups)

---

## 1. Requirements (Functional & Non-Functional)

### Functional Requirements
1. **Per-Key Limiting:** Enforce configurable limits keyed by `userId`, `apiKey`, `ipAddress`, or `route` (`allowRequest(String key, int permits)`).
2. **Multiple Algorithms:** Support **Token Bucket** (burst-friendly), **Fixed/Sliding Window Counter** (memory-efficient), and **Sliding Window Log** (exact).
3. **Rich Decision Metadata:** Return `RateLimitDecision(boolean allowed, long remaining, long retryAfterMs)` so HTTP callers can set `X-RateLimit-Remaining` and `Retry-After` headers.
4. **Dynamic Config:** Support different `RateLimitConfig` tiers (e.g., `FREE: 10 req/s`, `PRO: 1000 req/s`) per key or route.

### Non-Functional & Unexpected-Traffic Requirements
1. **Sub-Microsecond Overhead:** `allowRequest()` must run in $O(1)$ time with zero blocking I/O on the hot path.
2. **Bounded Memory:** Idle keys (e.g., 10M one-off IPs during a botnet scan) must be evicted via TTL/LRU so the process never OOMs.
3. **10x / 100x Burst & Botnet/Retry Storms:**
   - **High-Cardinality Key Attack:** A DDoS using random `X-Forwarded-For` IPs can flood `ConcurrentHashMap`. Use a **bounded cache** (e.g., W-TinyLFU / LRU with max capacity) or **Count-Min Sketch** fallback.
   - **Thundering Herd on Window Reset:** Fixed windows allow `2x` burst across boundary; Sliding Window Counter or Token Bucket smooths boundary spikes.

---

## 2. Class Diagram (Mermaid)

```mermaid
classDiagram
    class RateLimiterService {
        -Map~String, RateLimiter~ limiters
        -RateLimiterFactory factory
        -Clock clock
        +checkLimit(String key, RateLimitConfig) RateLimitDecision
    }
    class RateLimiter {
        <<interface>>
        +tryAcquire(int permits) RateLimitDecision
    }
    class TokenBucketLimiter {
        -long capacity
        -double refillPerNano
        -AtomicReference~BucketState~ state
        +tryAcquire(int permits) RateLimitDecision
    }
    class SlidingWindowCounterLimiter {
        -long windowMs
        -long maxRequests
        -ReentrantLock lock
        +tryAcquire(int permits) RateLimitDecision
    }
    class RateLimiterFactory {
        +create(RateLimitConfig, Clock) RateLimiter
    }
    class RateLimitConfig {
        <<record>>
        +AlgorithmType type
        +long capacity
        +long refillRatePerSec
    }
    class Clock {
        <<interface>>
        +nanoTime() long
    }

    RateLimiterService --> RateLimiterFactory
    RateLimiterService o-- RateLimiter : bounded cache
    RateLimiter <|.. TokenBucketLimiter
    RateLimiter <|.. SlidingWindowCounterLimiter
    RateLimiterFactory ..> RateLimiter : creates
    RateLimiterFactory --> RateLimitConfig
    TokenBucketLimiter --> Clock
```

*Legend:* `RateLimiterService` manages a bounded per-key map of `RateLimiter` instances created by `RateLimiterFactory` using an injectable `Clock` for deterministic testing.

---

## 3. Interfaces & Relationships (Java Sketches)

```java
public enum AlgorithmType { TOKEN_BUCKET, SLIDING_WINDOW_COUNTER, SLIDING_WINDOW_LOG }

public record RateLimitConfig(AlgorithmType type, long capacity, long windowMs) {}

public record RateLimitDecision(boolean allowed, long remaining, long retryAfterMs) {}

public interface Clock {
    long nanoTime(); // wrap System::nanoTime in prod; FakeClock in tests
}

public interface RateLimiter {
    RateLimitDecision tryAcquire(int permits);
}

public interface RateLimiterRegistry {
    RateLimitDecision check(String key, RateLimitConfig config, int permits);
}
```

---

## 4. Design Patterns Used & Why

| Pattern | Where Applied | Why It Fits |
| :--- | :--- | :--- |
| **Strategy** | `RateLimiter` (`TokenBucketLimiter`, `SlidingWindowCounterLimiter`) | Allows swapping rate-limiting semantics per route/tier without changing caller code. |
| **Factory** | `RateLimiterFactory` | Centralizes algorithm instantiation and validation (`capacity > 0`, `windowMs > 0`). |
| **Proxy / Interceptor** | `RateLimitFilter` wrapping service endpoints | Decouples traffic policing from business logic. |
| **Dependency Injection** | `Clock` interface | Eliminates flaky `Thread.sleep()` in unit tests; allows exact nanosecond time travel. |

---

## 5. Key Flows (Sequence Diagram)

```mermaid
sequenceDiagram
    actor Caller
    participant Svc as RateLimiterService
    participant Factory as RateLimiterFactory
    participant Bucket as TokenBucketLimiter
    participant Clock as Clock

    Caller->>Svc: check("user:42", config, 1)
    Svc->>Svc: cache.getIfPresent("user:42")
    alt cache miss
        Svc->>Factory: create(config, clock)
        Factory-->>Svc: new TokenBucketLimiter
        Svc->>Svc: cache.putIfAbsent("user:42", limiter)
    end
    Svc->>Bucket: tryAcquire(1)
    loop CAS retry
        Bucket->>Clock: nanoTime()
        Bucket->>Bucket: compute refilled tokens
        Bucket->>Bucket: compareAndSet(oldState, newState)
    end
    Bucket-->>Caller: RateLimitDecision(allowed, remaining, retryAfterMs)
```

---

## 6. Core Algorithms (Pseudocode / Java)

### Lock-Free CAS Token Bucket
Using an immutable `BucketState(double tokens, long lastRefillNanos)` inside `AtomicReference` avoids per-key locks and computes refill lazily (no background timer threads needed):

```java
private record BucketState(double tokens, long lastRefillNanos) {}

public RateLimitDecision tryAcquire(int permits) {
    while (true) {
        BucketState curr = stateRef.get();
        long now = clock.nanoTime();
        long elapsed = Math.max(0L, now - curr.lastRefillNanos());
        double replenished = Math.min(capacity, curr.tokens() + elapsed * refillPerNano);

        if (replenished < permits) {
            long waitNanos = (long) Math.ceil((permits - replenished) / refillPerNano);
            return new RateLimitDecision(false, (long) replenished, waitNanos / 1_000_000L);
        }
        BucketState next = new BucketState(replenished - permits, now);
        if (stateRef.compareAndSet(curr, next)) {
            return new RateLimitDecision(true, (long) next.tokens(), 0L);
        }
    }
}
```

### Sliding Window Counter (Memory-Efficient Approximation)
Tracks only `prevCount`, `currCount`, and `currWindowStart`:
```java
double overlapRatio = 1.0 - ((double) (nowMs - currWindowStart) / windowMs);
double estimatedCount = prevCount * overlapRatio + currCount;
if (estimatedCount + permits <= maxRequests) {
    currCount += permits;
    return new RateLimitDecision(true, (long) (maxRequests - estimatedCount - permits), 0L);
}
```
*Memory:* $O(1)$ per key (~32 bytes) vs $O(\text{maxRequests})$ for Sliding Window Log.

---

## 7. Extension Points

1. **Hierarchical / Multi-Tier Limits:** Compose `CompositeRateLimiter` that checks both `perUser` (10 req/s) and `globalService` (50,000 req/s) before allowing a request.
2. **Weighted Costs:** Pass `permits = queryComplexity` (e.g., GraphQL cost or LLM token estimate) instead of `1`.
3. **Adaptive Concurrency / Backpressure:** Adjust `refillRate` dynamically based on downstream p99 latency or error rate.

---

## 8. Concurrency & Thread-Safety Considerations

- **Lock-Free Hot Path:** `TokenBucketLimiter` uses `AtomicReference.compareAndSet`, avoiding mutex contention across threads for distinct keys.
- **Map Contention & Memory Cap:** Never use an unbounded `ConcurrentHashMap` for user/IP keys. Back `RateLimiterService` with a bounded concurrent cache (max entries e.g. `1_000_000` + `expireAfterAccess(10m)`).
- **Behavior Under 10x / 100x Load & Unexpected Traffic:**
  - **Hot-Key CAS Spin (100x burst on 1 API key):** Under extreme contention on a *single* key, CAS retries can burn CPU. Mitigate by striping the hot key across $S$ sub-buckets (`capacity / S`) or falling back to a `ReentrantLock` / `synchronized` fast-path for single-key bursts.
  - **High-Cardinality IP Flood (100x unique keys):** Bounded cache evicts cold keys in $O(1)$; rejected requests return `429` with `Retry-After` + jitter so legitimate clients do not synchronize their retries into a second wave.

---

## 9. Test Cases

1. **Burst & Refill:** Bucket `capacity=5, refill=1/s`; 5 immediate requests succeed, 6th fails with `retryAfterMs ~ 1000`, advancing `FakeClock` by `1s` allows 1 more request.
2. **Boundary Smoothing (Sliding Window Counter):** Send 80% of limit at `t = 0.9s` and 80% at `t = 1.1s` (`window = 1s`) -> second batch is rejected because weighted overlap exceeds 100%.
3. **Concurrent Contention:** 32 threads call `tryAcquire(1)` 1,000 times on a bucket with `capacity=100, refill=0` -> exactly 100 `allowed=true` decisions.
4. **Memory Bound:** Insert 100,000 unique keys into a registry capped at 10,000 entries -> size stays `<= 10,000`.

---

## 10. Interview Follow-Ups

<details>
<summary>1. Token Bucket vs. Leaky Bucket vs. Sliding Window Counter — when do you pick each?</summary>

- **Token Bucket:** Best default for APIs; allows controlled short bursts up to `capacity` while enforcing average rate.
- **Leaky Bucket:** Enforces a strict constant outflow rate (smooths downstream DB writes), queuing or dropping bursts.
- **Sliding Window Counter:** Best when you want strict per-minute/per-hour quotas with $O(1)$ memory and no 2x boundary spike.

</details>

<details>
<summary>2. Why not spawn a background thread to refill token buckets every second?</summary>

With 1M active keys, a background refiller wastes CPU scanning idle buckets and creates lock contention. **Lazy refill** (`elapsed * refillPerNano` on `tryAcquire`) uses zero background threads and $O(1)$ work only for active keys.

</details>

<details>
<summary>3. What happens if `System.currentTimeMillis()` jumps backward due to NTP?</summary>

Always use `System.nanoTime()` (monotonic clock) for elapsed-time math, and guard with `Math.max(0L, now - lastRefillNanos)` so a clock anomaly never yields negative tokens.

</details>

<details>
<summary>4. How would you evolve this in-process limiter into a distributed rate limiter?</summary>

Keep this in-process limiter as an **L1 local guard** (sheds 100x botnet traffic before hitting Redis), and use Redis Lua scripts (or `EVALSHA`) for **L2 global quota** across app nodes, batching token leases (e.g., fetching 50 tokens at a time) to cut Redis RTTs.

</details>

<details>
<summary>5. How do you handle `permits > capacity`?</summary>

Fail fast in `tryAcquire(permits)` if `permits > capacity` (either throw `IllegalArgumentException` or return `allowed = false` immediately) so a single oversized request doesn't starve or spin forever.

</details>

---

**Navigation:** [Prev: 03 Vending Machine (State Pattern)](./03-vending-machine-state-pattern.md) | [Module Index](./README.md) | [Next: 05 LRU and LFU Cache Implementation](./05-lru-and-lfu-cache-implementation.md)
