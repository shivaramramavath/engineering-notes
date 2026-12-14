# Model Parameters, Retries & Timeouts (Dual-Language Framework Note)

> Controlling determinism (`temperature`), output length (`max_tokens`), request deadlines (`timeout`), and transient-fault resilience (`max_retries`, `.with_retry()` / `.withRetry()`) in Python and TypeScript.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangChain (`langchain` / `langchain-core` & `@langchain/core`) |
| **Level** | Beginner |
| **Prerequisites** | [`../00-setup/README.md`](../00-setup/README.md), [`./01-chat-models-and-providers.md`](./01-chat-models-and-providers.md) |
| **Time to Read** | 15–20 minutes |
| **Status** | Complete |
| **Python Baseline** | `langchain >= 1.6.0`, `langchain-core >= 1.9.4`, Python 3.12+ |
| **TypeScript Baseline** | `langchain >= 1.6.11`, `@langchain/core >= 1.5.4`, Node 22 LTS / 24, TS 5.x+ |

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
- **What It Is:**
  - **Generation Parameters:** `temperature` (sampling randomness, `0` for deterministic extraction/coding) and `max_tokens` / `maxTokens` (upper bound on generated tokens).
  - **Transport Controls:** `timeout` (per-request HTTP deadline in seconds in Python, milliseconds in TypeScript) and `max_retries` / `maxRetries` (SDK-level retry count for transient 429/5xx errors).
  - **Runnable-Level Retries:** `.with_retry()` (Python) / `.withRetry()` (TypeScript) wraps *any* `Runnable` (model, parser, or multi-step chain) with exponential backoff + jitter.
- **Why It Exists:** Production LLM calls hit rate limits (HTTP 429), transient 502/503s, and hung sockets. Without explicit `timeout` and bounded retries, a single slow upstream call can exhaust worker threads or event-loop capacity.
- **Setup Reference:** Shared provider config (`MODEL_NAME`) and fake models live in [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

---

## 2. Architecture & Flow

```mermaid
sequenceDiagram
    participant App as Application
    participant Retry as Runnable.with_retry / withRetry
    participant Model as ChatModel (timeout + max_retries)
    App->>Retry: invoke(input)
    Retry->>Model: Attempt 1 (timeout enforced)
    Model--xRetry: Transient error (429 / ConnectionError)
    Note over Retry: Exponential backoff + jitter
    Retry->>Model: Attempt 2
    Model-->>Retry: AIMessage (within max_tokens)
    Retry-->>App: Validated response
```

---

## 3. Python Implementation
> **Setup:** Uses shared fake/Runnable primitives from [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

```python
import os
from langchain.chat_models import init_chat_model
from langchain_core.runnables import RunnableLambda

# 1) Model-level parameters (unverified without live API key)
def build_configured_model():
    return init_chat_model(
        os.environ["MODEL_NAME"],
        temperature=0.0,
        max_tokens=512,
        timeout=15.0,       # seconds
        max_retries=2,
    )

# 2) Runnable-level retry with exponential jitter (verified offline)
attempts = 0

def flaky_call(prompt: str) -> str:
    global attempts
    attempts += 1
    if attempts == 1:
        raise ConnectionError("Transient 429 rate limit")
    return f"OK on attempt {attempts}: {prompt}"

reliable = RunnableLambda(flaky_call).with_retry(
    retry_if_exception_type=(ConnectionError,),
    stop_after_attempt=3,
)
print("retry result:", reliable.invoke("ping"))
```

**Observed Output (Python, scratch-verified for `.with_retry()`; live `init_chat_model` unverified without API key):**
```text
retry result: OK on attempt 2: ping
```

---

## 4. TypeScript Implementation
> **Setup:** Uses shared fake/Runnable primitives from [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

```typescript
import { initChatModel } from "langchain";
import { RunnableLambda } from "@langchain/core/runnables";

// 1) Model-level parameters (unverified without live API key)
async function buildConfiguredModel() {
  return initChatModel(process.env.MODEL_NAME ?? "", {
    temperature: 0,
    maxTokens: 512,
    timeout: 15_000,   // milliseconds
    maxRetries: 2,
  });
}

// 2) Runnable-level retry (verified offline)
let attempts = 0;
const flakyCall = RunnableLambda.from(async (prompt: string) => {
  attempts += 1;
  if (attempts === 1) {
    throw new Error("Transient 429 rate limit");
  }
  return `OK on attempt ${attempts}: ${prompt}`;
});

const reliable = flakyCall.withRetry({ stopAfterAttempt: 3 });
console.log("retry result:", await reliable.invoke("ping"));
```

**Observed Output (TypeScript, scratch-verified for `.withRetry()`; live `initChatModel` unverified without API key):**
```text
retry result: OK on attempt 2: ping
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Parameter Naming** | `max_tokens`, `max_retries` (`snake_case`) | `maxTokens`, `maxRetries` (`camelCase`) | Passing `max_tokens` in TS may be ignored or fail type-checking. |
| **`timeout` Units** | **Seconds** (`float`, e.g., `15.0`) | **Milliseconds** (`number`, e.g., `15_000`) | Classic cross-language bug: `timeout: 15` in TS means 15ms! |
| **Runnable Retry Method** | `.with_retry(retry_if_exception_type=(...), stop_after_attempt=3)` | `.withRetry({ stopAfterAttempt: 3, onFailedAttempt })` | Python uses `tenacity` exception filtering; TS accepts `stopAfterAttempt` and `onFailedAttempt`. |
| **Feature Parity** | Full | Full | Both support runtime `.bind(temperature=...)` / `.bind({ ... })` or configurable fields. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Expose `temperature`, `max_tokens`, and `timeout_ms` via an application-level `ModelConfig` dataclass / TS `interface` rather than passing raw vendor kwargs across modules.
- **Caching & Queues:** Combine `timeout` + `.with_retry()` with a Redis response cache (so retries never re-bill identical succeeded calls) and a Redis dead-letter queue for jobs that exhaust `stop_after_attempt`.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Confusing `timeout` units (`15` vs `15000`) | TypeScript | Immediate `AbortError` / timeout after 15ms | Always suffix TS timeout variables with `Ms` (e.g., `timeoutMs: 15_000`). |
| Stacking model `max_retries` AND `.with_retry()` blindly | Both | `3 * 3 = 9` total attempts, causing huge tail latency | Set model `max_retries=0` when wrapping a chain in `.with_retry()`, or keep total attempts bounded. |
| Retrying non-transient validation errors (`400`, `401`) | Both | Wasted latency and quota on deterministic failures | In Python, pass `retry_if_exception_type=(...)` for transient network/rate-limit errors only. |
| Omitting `max_tokens` on untrusted user prompts | Both | Runaway generation cost and latency spikes | Always set a sane `max_tokens` / `maxTokens` ceiling per use case. |

---

## 8. When to Use (and When NOT to Use)
- **Use When:** Every production LLM call should set explicit `temperature`, `max_tokens`, `timeout`, and bounded retries.
- **Avoid / Simplify When:** Do not use `.with_retry()` to mask deterministic prompt/schema bugs; use `include_raw=True` + validation error handling or `.with_fallbacks()` instead.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why should temperature=0 be used for extraction and tool calling?</summary>

- **Concise Answer:** `temperature=0` minimizes sampling randomness (greedy/near-greedy decoding), making JSON schemas, tool arguments, and classification labels far more repeatable.
- **Go Deeper:** Even at `temperature=0`, floating-point non-determinism across GPU batches can still occur; pair low temperature with schema validation (Pydantic/Zod).
- **Common Trap:** Using `temperature=0.7`–`1.0` for structured extraction, which increases malformed JSON and hallucinated enum values.
</details>

<details>
<summary>2. [Intermediate] What is the danger of combining provider max_retries with Runnable.with_retry()?</summary>

- **Concise Answer:** Retries multiply: `max_retries=3` inside the HTTP client plus `stop_after_attempt=3` on the `Runnable` can trigger up to `4 * 3 = 12` upstream requests, amplifying rate-limit storms.
- **Go Deeper:** Decide on one retry layer—either SDK-level `max_retries` for single model calls, or `.with_retry()` at the outer `Runnable` boundary with `max_retries=0` on the inner model.
- **Common Trap:** Setting high retry counts without an overall request deadline (`timeout`), causing HTTP handlers to hang past load-balancer timeouts.
</details>

<details>
<summary>3. [Advanced] How does .with_retry() behave with streaming (.stream() / .astream())?</summary>

- **Concise Answer:** `.with_retry()` can retry if an error occurs *before* the stream begins yielding chunks, but once chunks have been yielded to the caller, retrying transparently mid-stream would duplicate partial tokens.
- **Go Deeper:** For resilient streaming in production, buffer or track sequence offsets at the application layer, or fall back to `.invoke()` on retry.
- **Common Trap:** Assuming `.with_retry()` seamlessly recovers from a mid-stream socket drop after 50 tokens have already been sent over SSE.
</details>

---

## 10. Further Reading
- [Official Python LangChain Docs](https://python.langchain.com/docs/introduction/)
- [Official TypeScript LangChain Docs](https://js.langchain.com/docs/introduction/)
- [LangChain v1 Documentation](https://docs.langchain.com/)

---

**Navigation:** [Prev: 01 Chat Models & Providers](./01-chat-models-and-providers.md) | [Module Index](./README.md) | [Next: 03 Prompt Templates](./03-prompt-templates.md)
