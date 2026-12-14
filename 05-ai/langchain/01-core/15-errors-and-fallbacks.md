# Errors & Fallbacks (Dual-Language Framework Note)

> Build resilient LLM chains with `.with_fallbacks()` / `.withFallbacks()`, distinguishing transient `429`/`5xx` outages from deterministic `4xx` schema errors.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangChain (`langchain-core` / `@langchain/core`) |
| **Level** | Intermediate |
| **Prerequisites** | [Python Setup](../00-setup/02-setup-python.md), [TypeScript Setup](../00-setup/03-setup-typescript.md), [Async Patterns](./14-async-patterns.md) |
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
- **Two Classes of Errors:**
  1. **Transient (`429`, `500`, `502`, `503`, timeouts):** Provider-side throttling or outage. Retrying with backoff or falling back to a secondary `MODEL_NAME` / provider is the right recovery strategy.
  2. **Deterministic (`400`, `401`, `422` schema/validation errors):** Bad API key, malformed prompt, context-length overflow, or invalid structured output schema. Retrying or falling back to another model masks bugs and wastes money—fail fast instead.
- **`.with_fallbacks()` / `.withFallbacks()`:** Wraps a primary `Runnable` with an ordered list of fallback `Runnable`s that execute only if the primary fails.
- **Setup Reference:** Provider interfaces and fake models live once in [`00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

---

## 2. Architecture & Flow

```mermaid
flowchart TD
    Req["invoke(input)"] --> Primary["Primary Runnable (Primary MODEL_NAME)"]
    Primary -->|Success| Out["Return Output"]
    Primary -->|Transient 429 / 5xx| Fallback["Fallback Runnable (Secondary MODEL_NAME)"]
    Primary -->|Deterministic 4xx / Schema Error| FailFast["Propagate Error Immediately"]
    Fallback -->|Success| Out
    Fallback -->|Failure| FailFast
```

---

## 3. Python Implementation
> **Setup:** Uses the shared fake chat model from [`00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

```python
from langchain_core.language_models.fake_chat_models import FakeListChatModel
from langchain_core.runnables import RunnableLambda


class RateLimitError(Exception):
    pass


def flaky_primary(_input):
    raise RateLimitError("429 Too Many Requests")


def bad_schema(_input):
    raise ValueError("400 Invalid JSON schema")


fallback = FakeListChatModel(responses=["fallback-ok"])

# 1. Transient 429 triggers fallback
chain = RunnableLambda(flaky_primary).with_fallbacks(
    [fallback],
    exceptions_to_handle=(RateLimitError,),
)
out = chain.invoke("hello")
print(f"Fallback result on 429: {out.content!r}")

# 2. Deterministic 4xx is NOT in exceptions_to_handle -> fails fast
strict_chain = RunnableLambda(bad_schema).with_fallbacks(
    [fallback],
    exceptions_to_handle=(RateLimitError,),
)
try:
    strict_chain.invoke("hello")
except ValueError as exc:
    print(f"Deterministic 4xx propagated: {exc}")
```

**Observed Output (Python, scratch-verified):**
```text
Fallback result on 429: 'fallback-ok'
Deterministic 4xx propagated: 400 Invalid JSON schema
```

---

## 4. TypeScript Implementation
> **Setup:** Uses the shared fake chat model from [`00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

```typescript
import { RunnableLambda } from "@langchain/core/runnables";
import { FakeListChatModel } from "@langchain/core/utils/testing";

class RateLimitError extends Error {}

const flakyPrimary = RunnableLambda.from(async () => {
  throw new RateLimitError("429 Too Many Requests");
});
const fallback = new FakeListChatModel({ responses: ["fallback-ok"] });

const chain = flakyPrimary.withFallbacks({
  fallbacks: [fallback],
});

const out = await chain.invoke("hello");
console.log("Fallback result on 429:", JSON.stringify(out.content));
```

**Observed Output (TypeScript, scratch-verified):**
```text
Fallback result on 429: "fallback-ok"
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Method Name** | `.with_fallbacks([fb], exceptions_to_handle=(...))` | `.withFallbacks({ fallbacks: [fb] })` | Python supports `exceptions_to_handle` filtering natively. |
| **Error Filtering** | Native `exceptions_to_handle` tuple | Catches **all** errors on primary in `@langchain/core 1.5.4` | In TS, classify and rethrow deterministic `4xx` errors outside `withFallbacks` or in a circuit-breaker wrapper. |
| **Streaming Behavior** | Falls back only if error occurs before first chunk | Falls back only on initial stream creation error | Mid-stream disconnects cannot cleanly switch models without duplicating partial text. |
| **Feature Parity** | Full (with exception filtering + `exception_key`) | Partial (fallback list supported; no `exceptionsToHandle` filter) | Wrap TS calls with explicit error-classification logic for parity. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Define your LLM provider port (`Protocol` in Python, `interface` in TypeScript) so primary and fallback adapters share identical input/output contracts regardless of vendor.
- **Caching & Queues:** Combine Redis caching with fallbacks so a cache hit bypasses both primary and fallback calls. For non-interactive workloads that still fail after fallback exhaustion, push the payload to a **Redis-backed dead-letter queue (DLQ)** for delayed replay.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Falling back on `400`/`401`/`422` schema or auth errors | Both | Silent masking of broken prompts or expired keys; wasted fallback tokens | Use `exceptions_to_handle` in Python (or explicit error classifier in TS) to only fallback on transient `429`/`5xx`/timeouts. |
| Expecting mid-stream fallback to recover seamlessly | Both | Duplicate or stitched partial sentences sent to the client | Buffer or emit a clean stream-reset event; fallbacks only cover initial invocation/stream creation. |
| Chaining 3+ fallbacks without a total timeout budget | Both | Request hangs for 60s+ across sequential retries | Set per-attempt timeouts and an overall deadline (`AbortSignal` / `asyncio.wait_for`). |
| Using a fallback model with a smaller context window | Both | Fallback immediately fails with `context_length_exceeded` | Ensure fallback `MODEL_NAME` supports at least the primary's max prompt size, or trim messages first. |

---

## 8. When to Use (and When NOT to Use)
- **Use When:** Production availability matters and you have a secondary `MODEL_NAME` or provider region to absorb `429`/`5xx` spikes.
- **Avoid / Simplify When:** Debugging prompt/schema errors in local development—fallbacks can hide the real root cause unless restricted to transient errors.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why should you distinguish between `429`/`5xx` errors and `400`/`422` errors when configuring fallbacks?</summary>

- **Concise Answer:** `429` and `5xx` are transient provider failures where a backup model can succeed, whereas `400`/`422` indicate deterministic client bugs (bad schema, invalid key, oversized prompt) that should fail fast.
- **Go Deeper:** In Python, pass `exceptions_to_handle=(RateLimitError, APIStatusError)` to `.with_fallbacks()`; in TS, inspect status codes before routing to fallback.
- **Common Trap:** Catching bare `Exception` / `Error` and silently burning fallback quota on malformed requests.
</details>

<details>
<summary>2. [Intermediate] What happens when a `.with_fallbacks()` chain is called with `.stream()` and fails halfway through generation?</summary>

- **Concise Answer:** Fallbacks only trigger if the failure happens during initial stream creation (before chunks start yielding); mid-stream errors propagate directly.
- **Go Deeper:** Switching models mid-sentence would produce incoherent text because the fallback model has no visibility into the partial tokens already sent to the user.
- **Common Trap:** Assuming `.stream()` automatically replays the prompt on a backup model after partial chunks have been emitted.
</details>

<details>
<summary>3. [Advanced] How do retries, `.with_fallbacks()`, and circuit breakers work together in production?</summary>

- **Concise Answer:** Use 1–2 fast jittered retries for brief `503`/`429` blips, `.with_fallbacks()` to fail over to a secondary model/provider, and a circuit breaker (e.g., Redis-backed failure counter) to skip an unhealthy primary immediately without paying timeout latency on every request.
- **Go Deeper:** Without a circuit breaker, every request still pays the primary's full timeout before hitting the fallback.
- **Common Trap:** Stacking 5 retries on the primary *and* 5 retries on the fallback, causing 30–60s tail-latency amplification.
</details>

---

## 10. Further Reading
- [Python LangChain Docs](https://python.langchain.com/docs/introduction/)
- [TypeScript LangChain Docs](https://js.langchain.com/docs/introduction/)
- [LangChain v1 Docs](https://docs.langchain.com/)

---

**Navigation:** [Prev: Async Patterns](./14-async-patterns.md) | [Module Index](./README.md) | [Next: Retrieval — Document Loaders](../02-retrieval/README.md)
