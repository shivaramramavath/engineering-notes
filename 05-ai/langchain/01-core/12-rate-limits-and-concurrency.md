# Rate Limits & Concurrency (Dual-Language Framework Note)

> Smooth bursty LLM traffic and stay under provider RPM/TPM quotas using token-bucket rate limiters and bounded `.batch()` concurrency.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangChain (`langchain-core` / `@langchain/core`) |
| **Level** | Intermediate |
| **Prerequisites** | [Python Setup](../00-setup/02-setup-python.md), [TypeScript Setup](../00-setup/03-setup-typescript.md), [Provider Interface & Fake Model](../00-setup/04-provider-interface-and-fake-model.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete (verified offline in `LC-scratch` with fake models) |
| **Python Baseline** | `langchain-core >= 1.9.4`, Python 3.12+ |
| **TypeScript Baseline** | `@langchain/core >= 1.5.4`, Node 22 LTS, TS 5.x |

---

## Table of Contents
1. [Concept & Mental Model](#1-concept--mental-model)
2. [Architecture & Flow](#2-architecture--flow)
3. [Python Implementation](#3-python-implementation)
4. [TypeScript Implementation](#4-typescript-implementation)
5. [Python vs TypeScript Differences & Parity](#5-python-vs-typescript-differences--parity)
6. [Interfaces, Swappability & Caching](#6-interfaces-swappability--caching)
7. [Pitfalls & Best Practices](#7-pitfalls--best-practices)
8. [When to Use (and When NOT to Use)](#8-when-to-use-and-when-not-to-use)
9. [Interview Questions](#9-interview-questions)
10. [Further Reading](#10-further-reading)

---

## 1. Concept & Mental Model
- **Token-Bucket vs RPM/TPM:**
  - Providers enforce **RPM** (requests per minute) and **TPM** (tokens per minute).
  - A **token bucket** refills at a steady rate (`requests_per_second`) up to `max_bucket_size` (burst capacity). Each request consumes 1 token before hitting the provider, smoothing spikes into a predictable stream.
- **Concurrency vs Rate Limiting:**
  - `max_concurrency` (Python) / `maxConcurrency` (TypeScript) caps **in-flight parallel requests** (e.g., at most 2 at once).
  - Rate limiting caps **requests over time** (e.g., 10 requests/second). You need both: high concurrency without rate limiting triggers `429 Too Many Requests`; rate limiting without bounded concurrency can still queue thousands of coroutines/promises.
- **Setup Reference:** Provider interfaces and fake models live once in [`00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

---

## 2. Architecture & Flow

```mermaid
flowchart LR
    Batch["batch(inputs, maxConcurrency=2)"] --> Gate["Concurrency Gate (max 2 in-flight)"]
    Gate --> Bucket["Token Bucket (requests_per_second, max_bucket_size)"]
    Bucket -->|Token available| Provider["LLM Provider API"]
    Bucket -->|Empty| Wait["Async sleep / poll"]
    Wait --> Bucket
```

---

## 3. Python Implementation
> **Setup:** Uses the shared fake chat model from [`00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

```python
import time
from langchain_core.language_models.fake_chat_models import FakeListChatModel
from langchain_core.rate_limiters import InMemoryRateLimiter

limiter = InMemoryRateLimiter(
    requests_per_second=10.0,
    check_every_n_seconds=0.01,
    max_bucket_size=2.0,
)

model = FakeListChatModel(
    responses=["r1", "r2", "r3", "r4"],
    rate_limiter=limiter,
)

t0 = time.perf_counter()
results = model.batch(
    ["q1", "q2", "q3", "q4"],
    config={"max_concurrency": 2},
)
elapsed = time.perf_counter() - t0

print(f"Batch results: {[r.content for r in results]}")
print(f"Elapsed with rate_limiter + max_concurrency=2: {elapsed:.3f}s")
```

**Observed Output (Python, scratch-verified):**
```text
Batch results: ['r1', 'r2', 'r3', 'r4']
Elapsed with rate_limiter + max_concurrency=2: 0.416s
```

---

## 4. TypeScript Implementation
> **Setup:** Uses the shared fake chat model from [`00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md). Note that `@langchain/core` does not export a built-in `InMemoryRateLimiter`, so we pair `maxConcurrency` on `.batch()` with a small `RateLimiter` interface.

```typescript
import { RunnableLambda } from "@langchain/core/runnables";
import { FakeListChatModel } from "@langchain/core/utils/testing";

interface RateLimiter {
  acquire(): Promise<void>;
}

class TokenBucketRateLimiter implements RateLimiter {
  private tokens: number;
  private lastRefill = Date.now();
  constructor(private requestsPerSecond: number, private maxBucketSize: number) {
    this.tokens = maxBucketSize;
  }
  async acquire(): Promise<void> {
    while (true) {
      const now = Date.now();
      const elapsed = (now - this.lastRefill) / 1000;
      this.tokens = Math.min(this.maxBucketSize, this.tokens + elapsed * this.requestsPerSecond);
      this.lastRefill = now;
      if (this.tokens >= 1) {
        this.tokens -= 1;
        return;
      }
      await new Promise((r) => setTimeout(r, 10));
    }
  }
}

const limiter = new TokenBucketRateLimiter(10, 2);
const model = new FakeListChatModel({ responses: ["r1", "r2", "r3", "r4"] });
const rateLimited = RunnableLambda.from(async (prompt: string) => {
  await limiter.acquire();
  return model.invoke(prompt);
});

const t0 = performance.now();
const results = await rateLimited.batch(["q1", "q2", "q3", "q4"], { maxConcurrency: 2 });
const elapsed = (performance.now() - t0) / 1000;

console.log("Batch results:", results.map((r) => r.content));
console.log(`Elapsed with TokenBucketRateLimiter + maxConcurrency=2: ${elapsed.toFixed(3)}s`);
```

**Observed Output (TypeScript, scratch-verified):**
```text
Batch results: [ 'r1', 'r2', 'r3', 'r4' ]
Elapsed with TokenBucketRateLimiter + maxConcurrency=2: 0.223s
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Built-in Rate Limiter** | `langchain_core.rate_limiters.InMemoryRateLimiter` | Not exported in `@langchain/core` (`1.5.4`) | In TS, wrap calls with a `RateLimiter` interface or `p-queue` (which `@langchain/core` uses internally). |
| **Batch Concurrency Key** | `config={"max_concurrency": 2}` | `{ maxConcurrency: 2 }` | Snake_case in Python vs camelCase in TypeScript. |
| **Model-Level Wiring** | `rate_limiter=limiter` on `BaseChatModel` | `maxConcurrency` on `BaseChatModel` or `RunnableLambda` wrapper | Python enforces `rate_limiter` inside every `invoke`/`ainvoke` automatically. |
| **Feature Parity** | Full (concurrency + built-in token bucket) | Partial (concurrency built-in; token bucket user-supplied) | Keep rate limiting behind a `RateLimiter` port for parity. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Define a `RateLimiter` `Protocol` (Python) / `interface` (TypeScript) so single-process `InMemoryRateLimiter` / `TokenBucketRateLimiter` can be swapped for a **Redis-backed distributed rate limiter** (e.g., Redis Lua token-bucket or sliding-window counter) when running multiple worker replicas.
- **Caching & Queues:** Combine Redis response caching (cache hits consume zero provider quota) with a Redis-backed job queue for large batch backfills so workers pull at a controlled RPM/TPM budget.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Relying on `InMemoryRateLimiter` across 10 worker pods | Both | Aggregate traffic is 10x the configured limit, causing `429` bursts | Divide per-pod budget by replica count or use a Redis-backed distributed limiter. |
| Limiting RPM only while ignoring TPM | Both | Large-context prompts still trigger `429` token-per-minute limits | Estimate input + `max_tokens` per request and budget tokens alongside requests. |
| Unbounded `.batch(large_list)` without `max_concurrency` | Both | Connection pool exhaustion and immediate provider throttling | Always pass `max_concurrency` / `maxConcurrency` on `.batch()`. |
| Setting `check_every_n_seconds` too high (e.g., `1.0s`) | Python | Artificial 1-second stalls even when tokens refill quickly | Use `0.01`–`0.1` seconds for interactive or high-throughput workloads. |

---

## 8. When to Use (and When NOT to Use)
- **Use When:** Running batch document processing, evaluation suites, or multi-step agents that fan out parallel tool/LLM calls.
- **Avoid / Simplify When:** Handling single-turn, low-QPS interactive requests where provider-side quotas are nowhere near saturation.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] What is the difference between `max_concurrency` and a rate limiter?</summary>

- **Concise Answer:** `max_concurrency` limits how many requests are in flight simultaneously, while a rate limiter bounds how many requests start per unit of time.
- **Go Deeper:** If each LLM call takes 100ms, `max_concurrency=5` can still fire 50 requests/second (3,000 RPM), which will blow past a 500 RPM quota without a rate limiter.
- **Common Trap:** Setting `max_concurrency=5` and assuming RPM limits are automatically respected.
</details>

<details>
<summary>2. [Intermediate] Why does a token bucket use `max_bucket_size` in addition to `requests_per_second`?</summary>

- **Concise Answer:** `max_bucket_size` controls burst allowance—how many back-to-back requests can fire immediately before throttling kicks in.
- **Go Deeper:** Setting `max_bucket_size=1` enforces strict pacing; a larger bucket absorbs short user bursts without unnecessary queuing.
- **Common Trap:** Setting `max_bucket_size` equal to the full per-minute quota, which lets a burst exhaust the entire minute's allowance in 1 second.
</details>

<details>
<summary>3. [Advanced] How do you coordinate rate limits across horizontally scaled API servers?</summary>

- **Concise Answer:** Move the token bucket state from in-memory to a centralized Redis Lua script (atomic check-and-decrement) or route batch workloads through a rate-limited Redis queue.
- **Go Deeper:** Atomic Lua execution in Redis avoids race conditions between `GET` and `DECR` across pods.
- **Common Trap:** Using `InMemoryRateLimiter` per container in Kubernetes without dividing the quota by the maximum autoscaled replica count.
</details>

---

## 10. Further Reading
- [Python LangChain Docs](https://python.langchain.com/docs/introduction/)
- [TypeScript LangChain Docs](https://js.langchain.com/docs/introduction/)
- [LangChain v1 Docs](https://docs.langchain.com/)

---

**Navigation:** [Prev: Caching LLM Calls](./11-caching-llm-calls.md) | [Module Index](./README.md) | [Next: Callbacks & Tracing Hooks](./13-callbacks-and-tracing-hooks.md)
