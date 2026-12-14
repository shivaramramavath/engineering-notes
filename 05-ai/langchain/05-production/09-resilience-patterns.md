# Resilience Patterns: Timeouts, Retries, Circuit Breakers & Fallbacks (Dual-Language Framework Note)

> Protecting LLM applications from provider rate limits (429), transient 5xx outages, and tail-latency spikes using bounded retries, timeouts, circuit breakers, and model fallbacks.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangChain (`langchain-core` / `@langchain/core`) |
| **Level** | Intermediate |
| **Prerequisites** | [04-provider-interface-and-fake-model.md](../00-setup/04-provider-interface-and-fake-model.md), [06-serving.md](./06-serving.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete |
| **Python Baseline** | `langchain-core >= 1.9.4`, Python `3.12+` |
| **TypeScript Baseline** | `@langchain/core >= 1.5.4`, Node `22 LTS`, TS `5.x+` |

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
- **What It Is:** Layering four defensive controls around every LLM/tool call: **strict timeouts** (bound tail latency), **bounded retries with jitter** (recover from transient 429/503s), **circuit breakers** (fail fast during sustained outages), and **model fallbacks** (route to a secondary `FALLBACK_MODEL_NAME` or deterministic response).
- **Why It Exists:** LLM APIs exhibit high tail latency and periodic rate-limit/5xx bursts; naive infinite retries amplify outages ("retry storms") and exhaust request budgets.
- **Setup Reference:** Provider interfaces (`ChatProvider`) and `MODEL_NAME` config live in [04-provider-interface-and-fake-model.md](../00-setup/04-provider-interface-and-fake-model.md).

---

## 3. Architecture & Flow

```mermaid
flowchart TD
    Req["Incoming Request (with Timeout Budget)"] --> CB{"Circuit Breaker Open?"}
    CB -- Yes --> FB["Fallback Runnable (Secondary Provider / Cached Response)"]
    CB -- No --> Retry["Primary Runnable.with_retry (Bounded, Transient Errors Only)"]
    Retry -- Success --> Close["Reset Circuit Failures"]
    Retry -- Exhausted / Timeout --> Trip["Increment Failures / Trip Circuit"] --> FB
```

---

## 3. Python Implementation
> **Setup:** Uses `RunnableLambda.with_retry()`, `.with_fallbacks()`, and `FakeListChatModel` per [04-provider-interface-and-fake-model.md](../00-setup/04-provider-interface-and-fake-model.md).

```python
import asyncio
import time
from dataclasses import dataclass, field

from langchain_core.language_models.fake_chat_models import FakeListChatModel
from langchain_core.runnables import RunnableLambda


@dataclass
class CircuitBreaker:
    failure_threshold: int = 2
    recovery_timeout_s: float = 5.0
    failures: int = 0
    opened_at: float | None = field(default=None)

    def allow_request(self) -> bool:
        if self.opened_at is None:
            return True
        return (time.monotonic() - self.opened_at) >= self.recovery_timeout_s

    def record_failure(self) -> None:
        self.failures += 1
        if self.failures >= self.failure_threshold:
            self.opened_at = time.monotonic()


async def main() -> None:
    attempts = 0

    def flaky_primary(_: str) -> str:
        nonlocal attempts
        attempts += 1
        raise TimeoutError("429/timeout from primary provider")

    primary = RunnableLambda(flaky_primary).with_retry(
        retry_if_exception_type=(TimeoutError,),
        stop_after_attempt=2,
    )
    fallback = FakeListChatModel(responses=["[fallback] Cached/degraded answer"])
    resilient_chain = primary.with_fallbacks([fallback])

    result = await asyncio.wait_for(resilient_chain.ainvoke("Summarize status"), timeout=2.0)
    print(f"primary_attempts={attempts}, result={result.content}")


asyncio.run(main())
```

**Observed Output (Python, scratch-verified):**
```text
primary_attempts=2, result=[fallback] Cached/degraded answer
```

---

## 4. TypeScript Implementation
> **Setup:** Uses `RunnableLambda.withRetry()`, `.withFallbacks()`, `AbortSignal.timeout()`, and `FakeListChatModel` per [04-provider-interface-and-fake-model.md](../00-setup/04-provider-interface-and-fake-model.md).

```typescript
import { FakeListChatModel } from "@langchain/core/utils/testing";
import { RunnableLambda } from "@langchain/core/runnables";

let attempts = 0;

const primary = RunnableLambda.from(async (_input: string) => {
  attempts += 1;
  throw new Error("429/timeout from primary provider");
}).withRetry({ stopAfterAttempt: 2 });

const fallback = new FakeListChatModel({
  responses: ["[fallback] Cached/degraded answer"],
});

const resilient = primary.withFallbacks({ fallbacks: [fallback] });

const result = await resilient.invoke("Summarize status", {
  signal: AbortSignal.timeout(2000),
});
console.log(`primaryAttempts=${attempts}, result=${result.content}`);
```

**Observed Output (TypeScript, scratch-verified):**
```text
primaryAttempts=2, result=[fallback] Cached/degraded answer
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Retry Method** | `.with_retry(retry_if_exception_type=..., stop_after_attempt=...)` | `.withRetry({ stopAfterAttempt, onFailedAttempt })` | Python filters by exception tuple; TS uses `onFailedAttempt` / retry predicate. |
| **Fallback Method** | `.with_fallbacks([fallback_a, ...])` | `.withFallbacks({ fallbacks: [fallbackA, ...] })` | Both return a `RunnableWithFallbacks` preserving `.astream()`/`.stream()`. |
| **Timeout Primitive** | `asyncio.wait_for(..., timeout=...)` | `AbortSignal.timeout(ms)` in `RunnableConfig.signal` | Ensure total timeout > `(attempt_timeout * max_attempts)`. |
| **Feature Parity** | Full | Full | Identical composition semantics on any `Runnable`. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Wrap `ChatProvider` in a `ResilientChatProvider` decorator that reads `MODEL_NAME` and `FALLBACK_MODEL_NAME` from env, applies `.with_retry()` + `.with_fallbacks()`, and exposes a standard `BaseChatModel`.
- **Caching & Queues:** Store distributed circuit-breaker state (`failures`, `opened_at`) and response caches in Redis so all API replicas trip together during a provider outage and serve cached answers when degraded.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Retrying `400 Bad Request` / `ValidationError` | Both | Wastes latency and quota on deterministic failures | Retry *only* transient errors (`429`, `502`, `503`, `TimeoutError`). |
| Double-retrying (SDK + LangChain) | Both | 3 SDK retries × 3 LangChain retries = 9 calls | Set `max_retries=0` on the underlying provider client if using `.with_retry()`. |
| Fallback model has smaller context window | Both | Fallback fails immediately with context-length error | Ensure fallback `FALLBACK_MODEL_NAME` supports the same prompt budget or summarize first. |
| No jitter on exponential backoff | Both | Thundering herd hits rate limit again at the exact same ms | Use exponential backoff with jitter (`wait_exponential_jitter` / `tenacity`). |

---

## 8. When to Use (and When NOT to Use)
- **Use When:** Serving user-facing SLAs where a secondary model or cached response is strictly better than a `500` error.
- **Avoid / Simplify When:** Running offline evaluation benchmarks—fail loudly on errors rather than silently falling back to a different model that skews eval scores.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why must you disable or coordinate SDK-level retries when using LangChain's `.with_retry()`?</summary>

- **Concise Answer:** Provider SDKs (like OpenAI/Anthropic) default to 2–3 internal retries; stacking LangChain's `stop_after_attempt=3` multiplies total attempts (3 × 3 = 9) and blows past HTTP timeouts.
- **Go Deeper:** Pick one layer for retries (usually LangChain's `.with_retry()` so OTel spans and fallbacks see each attempt cleanly) and configure `max_retries=0` on the provider constructor.
- **Common Trap:** Leaving default SDK retries enabled and wondering why a "2-retry" chain takes 90 seconds to fail.
</details>

<details>
<summary>2. [Intermediate] What is the difference between a retry and a circuit breaker?</summary>

- **Concise Answer:** Retries handle isolated, transient blips on a single request; a circuit breaker tracks failures across requests and fails fast (routing directly to fallback) when a provider is in a sustained outage.
- **Go Deeper:** A circuit breaker has three states—`Closed` (normal), `Open` (fast-fail to fallback for `recovery_timeout_s`), and `Half-Open` (allow a single probe request to test recovery).
- **Common Trap:** Using retries without a circuit breaker during a 10-minute provider outage, which queues up thousands of hanging connections and exhausts worker threads.
</details>

<details>
<summary>3. [Advanced] How do fallbacks interact with SSE streaming?</summary>

- **Concise Answer:** `.with_fallbacks()` can only switch to the fallback model if the primary fails *before* emitting the first streamed chunk; mid-stream failures require client-visible error recovery or restarting the turn.
- **Go Deeper:** Buffer only until the first valid token or metadata event if you need pre-stream fallback guarantees, or emit a structured SSE `retry`/`error` frame if a stream drops mid-generation.
- **Common Trap:** Assuming `.with_fallbacks()` seamlessly stitches a second model's tokens onto a half-streamed first model response.
</details>

---

## 10. Further Reading
- [LangChain Python Docs — Fallbacks & Retries](https://python.langchain.com/docs/introduction/)
- [LangChain TypeScript Docs — Fallbacks & Retries](https://js.langchain.com/docs/introduction/)

---

**Navigation:** [Prev: Deployment Options](./08-deployment-options.md) | [Module Index](./README.md) | [Next: Upgrades & Version Pinning](./10-upgrades-and-version-pinning.md)
