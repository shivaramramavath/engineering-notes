# Circuit Breaker & Retry Policy (Low-Level Design)

> Object-oriented design of a composable client-side resilience library combining a thread-safe Circuit Breaker state machine (sliding window), exponential-backoff-with-jitter Retry Policy, and Bulkhead isolation to prevent cascading failures.

| Metadata | Value |
| :--- | :--- |
| **Type** | Low-Level Design (LLD) |
| **Primary Sketch Language** | Java (interfaces & core algorithms) |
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
1. **Circuit Breaker State Machine:** Transition between `CLOSED` (normal), `OPEN` (fail-fast), and `HALF_OPEN` (limited probe calls) based on a configurable `failureRateThreshold`, `minimumNumberOfCalls`, and `openWaitDuration`.
2. **Sliding Window Metrics:** Support count-based or time-based sliding windows to track success/failure/slow-call rates without stale history bias.
3. **Composable Retry Policy:** Retry transient failures (`503`, `TimeoutException`) up to `maxAttempts` using pluggable `BackoffStrategy` (exponential + full jitter) and `RetryPredicate` (skip non-retryable `400`/`404`).
4. **Retry Budget / Token Bucket:** Cap total retries (e.g., max 10%–20% of normal traffic) to prevent retry storms.
5. **Bulkhead & Fallback:** Bound concurrent in-flight calls per downstream dependency and invoke an optional fallback when the circuit is `OPEN` or bulkhead is full.

### Non-Functional Requirements
- **Ultra-Low Overhead:** Recording a call outcome on the hot path must be `O(1)` and lock-free (or minimal CAS) so resilience wrappers do not become the bottleneck.
- **10x / 100x Load & Spike Behavior:**
  - Under a **10x downstream latency spike**, slow-call tracking trips the circuit breaker before thread pools saturate, returning fast fallbacks in microseconds instead of blocking for 30s timeouts.
  - Under a **100x retry storm / thundering herd** (when a downstream service briefly blips and 10,000 clients retry simultaneously), **full-jitter exponential backoff + a per-client retry budget + `HALF_OPEN` probe cap (`permittedCalls = 3`)** prevent the recovering service from being crushed the instant it comes back online.

---

## 2. Class Diagram (Mermaid)

```mermaid
classDiagram
    class ResilientExecutor {
        -CircuitBreaker circuitBreaker
        -RetryPolicy retryPolicy
        -Bulkhead bulkhead
        +execute(Supplier~T~ call, Function~Throwable, T~ fallback) T
    }
    class CircuitBreaker {
        -AtomicReference~CircuitState~ state
        -SlidingWindow window
        -CircuitConfig config
        +tryAcquirePermission() boolean
        +onSuccess(durationMs) void
        +onFailure(Throwable, durationMs) void
    }
    class CircuitState {
        <<enumeration>>
        CLOSED
        OPEN
        HALF_OPEN
    }
    class SlidingWindow {
        <<interface>>
        +record(boolean success, long durationMs) WindowSnapshot
        +reset() void
    }
    class RetryPolicy {
        -int maxAttempts
        -BackoffStrategy backoff
        -Predicate~Throwable~ retryOn
        -RetryBudget budget
        +executeWithRetry(Supplier~T~ call) T
    }
    class BackoffStrategy {
        <<interface>>
        +nextDelayMs(int attempt) long
    }

    ResilientExecutor --> CircuitBreaker
    ResilientExecutor --> RetryPolicy
    CircuitBreaker --> CircuitState
    CircuitBreaker --> SlidingWindow
    RetryPolicy --> BackoffStrategy
```

**Legend:** `ResilientExecutor` composes `Bulkhead`, `RetryPolicy`, and `CircuitBreaker` as decorators around any remote call.

---

## 3. Interfaces & Relationships (Java Sketches)

```java
public enum CircuitState { CLOSED, OPEN, HALF_OPEN }

public record WindowSnapshot(int totalCalls, int failedCalls, double failureRate) {}

public interface SlidingWindow {
    WindowSnapshot record(boolean success, long durationMs);
    void reset();
}

public interface BackoffStrategy {
    long nextDelayMs(int attempt);
}

public interface CircuitBreaker {
    boolean tryAcquirePermission();
    void onSuccess(long durationMs);
    void onFailure(Throwable t, long durationMs);
    CircuitState getState();
}

public interface RetryPolicy {
    <T> T execute(Supplier<T> action) throws Exception;
}
```

---

## 4. Design Patterns Used & Why

See [`08-solid-design-patterns`](../../08-solid-design-patterns/README.md).

| Pattern | Where Applied | Why |
| :--- | :--- | :--- |
| **State** | `CircuitState` (`CLOSED`, `OPEN`, `HALF_OPEN`) | Encapsulates distinct admission and transition rules per state cleanly. |
| **Decorator** | `ResilientExecutor` wrapping `Supplier<T>` with Retry -> CircuitBreaker -> Bulkhead | Lets teams stack or omit resilience layers in any order without modifying business clients. |
| **Strategy** | `BackoffStrategy` (Fixed, Exponential, Full Jitter) & `SlidingWindow` (Count, Time) | Swaps backoff math and windowing algorithms independently. |
| **Observer** | `CircuitStateChangeListener` | Emits metrics/alerts (`circuit_opened`, `retry_budget_exhausted`) to Prometheus/OpenTelemetry. |

---

## 5. Key Flows (Sequence Diagram)

```mermaid
sequenceDiagram
    participant C as Caller
    participant RP as RetryPolicy
    participant CB as CircuitBreaker
    participant DS as DownstreamService

    C->>RP: execute(call)
    RP->>CB: tryAcquirePermission()
    alt Circuit OPEN
        CB-->>RP: false (fail-fast)
        RP-->>C: CallNotPermittedException / Fallback
    else Circuit CLOSED or HALF_OPEN probe
        CB-->>RP: true
        RP->>DS: invoke()
        alt DS fails (503)
            DS-->>RP: 503 ServiceUnavailable
            RP->>CB: onFailure(503)
            Note over CB: If failureRate >= threshold -> OPEN
            RP->>RP: sleep(fullJitterBackoff(attempt))
            RP->>CB: tryAcquirePermission() (next attempt)
        else DS succeeds
            DS-->>RP: 200 OK
            RP->>CB: onSuccess()
            Note over CB: If HALF_OPEN & probes ok -> CLOSED
            RP-->>C: 200 OK
        end
    end
```

**Legend:** Placing `CircuitBreaker` *inside* `RetryPolicy` ensures that if a failure trips the breaker to `OPEN`, remaining retry attempts fail fast instead of hammering a dead downstream.

---

## 6. Core Algorithms (Pseudocode / Java)

### Lock-Free State Transition & Full-Jitter Backoff
```java
public boolean tryAcquirePermission() {
    CircuitState current = state.get();
    if (current == CircuitState.CLOSED) return true;

    if (current == CircuitState.OPEN) {
        if (clock.instant().isAfter(openedAt.get().plus(config.openWaitDuration()))) {
            if (state.compareAndSet(CircuitState.OPEN, CircuitState.HALF_OPEN)) {
                halfOpenPermits.set(config.permittedCallsInHalfOpen());
                window.reset();
            }
        } else {
            return false;
        }
    }
    // HALF_OPEN: allow only bounded probe requests
    return halfOpenPermits.getAndUpdate(p -> p > 0 ? p - 1 : 0) > 0;
}

// Full Jitter Exponential Backoff: random(0, min(capMs, baseMs * 2^attempt))
public long nextDelayMs(int attempt) {
    long exp = Math.min(maxDelayMs, baseDelayMs * (1L << Math.min(attempt, 20)));
    return ThreadLocalRandom.current().nextLong(0, exp + 1);
}
```

---

## 7. Extension Points

1. **Adaptive Concurrency Limits:** Replace static `Bulkhead` limits with AIMD / Vegas-style dynamic concurrency limits based on observed `RTT` vs `minRTT`.
2. **Hedged Requests:** For idempotent reads, if the primary call exceeds `p95` latency, fire a secondary hedged request to another replica and cancel the slower one.
3. **Time-Based Ring Buffer Window:** Implement `SlidingWindow` with `N` 1-second buckets (`AtomicLongArray`) for `O(1)` lock-free metric recording.

---

## 8. Concurrency & Thread-Safety Considerations

- **Atomic `HALF_OPEN` Probe Gate:** Only *one* thread wins `state.compareAndSet(OPEN, HALF_OPEN)`, and `halfOpenPermits` uses an atomic decrement so `10,000` waiting threads do not all rush the recovering service simultaneously.
- **Decorator Ordering Invariant:** Always wrap `RetryPolicy` around `CircuitBreaker` (not `CircuitBreaker` around `RetryPolicy`), or a single failing request with 3 retries will look like 1 failure to the breaker instead of 3, and retries will continue even after the breaker opens.
- **100x Retry Storm Prevention:** Combine full-jitter backoff with a `RetryBudget` (e.g., token bucket refilled by successful calls: `+1` token per 10 successes, `-1` per retry) so retries automatically throttle to zero during a total outage.

---

## 9. Test Cases

| Category | Test Case | Expected Outcome |
| :--- | :--- | :--- |
| **Trip Threshold** | `minimumCalls=10`, `failureRate=50%`; 6 of 10 calls fail | Breaker transitions `CLOSED -> OPEN`; 11th call fails fast without invoking downstream. |
| **Half-Open Probe** | Wait `openWaitDuration`; 50 threads call `tryAcquirePermission()` | Exactly `permittedCallsInHalfOpen` (e.g., 3) threads proceed; 47 fail fast. |
| **Probe Recovery** | All 3 `HALF_OPEN` probes succeed | Breaker transitions `HALF_OPEN -> CLOSED` and resets window. |
| **Non-Retryable Error** | Downstream returns `400 Bad Request` | `RetryPredicate` returns `false`; no retries attempted, and `400` does *not* trip the breaker. |
| **Jitter Spread** | Compute `nextDelayMs(3)` 1,000 times | Delays are uniformly distributed in `[0, min(cap, base * 8)]`, avoiding synchronized spikes. |

---

## 10. Interview Follow-Ups

<details>
<summary>1. Should `RetryPolicy` wrap `CircuitBreaker`, or should `CircuitBreaker` wrap `RetryPolicy`?</summary>

`RetryPolicy` should wrap `CircuitBreaker` (caller -> Retry -> CircuitBreaker -> network). That way, each retry attempt checks `tryAcquirePermission()`, and if the breaker trips `OPEN` on attempt 1, attempts 2 and 3 fail fast immediately instead of wasting time and quota.
</details>

<details>
<summary>2. Why should client `4xx` errors (like `400` or `404`) NOT count toward tripping a Circuit Breaker?</summary>

`4xx` errors indicate invalid client input, not downstream service health degradation. Counting `404`s would allow bad user requests to trip the circuit breaker and cause a self-inflicted outage for valid traffic.
</details>

<details>
<summary>3. Why is "Full Jitter" (`random(0, exp)`) preferred over plain exponential backoff?</summary>

Plain exponential backoff (`1s, 2s, 4s`) synchronizes clients that failed at the same instant, creating repeated mini-spikes every `2^k` seconds. Full jitter spreads retries uniformly across the entire `[0, exp]` interval, smoothing load on the recovering server.
</details>

<details>
<summary>4. How do you prevent a `HALF_OPEN` breaker from getting stuck if the 3 probe requests hang forever?</summary>

Enforce a per-call timeout *inside* the circuit breaker / client (`TimeLimiter`) and track `halfOpenProbeTimeout`. If a probe times out, `onFailure(TimeoutException)` runs, freeing the probe slot or tripping back to `OPEN`.
</details>

<details>
<summary>5. What is a Retry Budget and why isn't `maxRetries=3` enough under a 100x outage?</summary>

If `maxRetries=3`, a 100% outage multiplies traffic by `4x` (`1 + 3` retries) across every service hop—a `4^N` amplification across `N` microservices! A `RetryBudget` caps total retries to a small fraction (e.g., 10% of requests), bounding amplification to `1.1x` regardless of call depth.
</details>

---

**Navigation:** [Prev: Unix File Search (Specification Pattern)](./18-unix-file-search-specification-pattern.md) | [Module Index](./README.md) | [Next: Interview Playbook](../13-interview/README.md)
