# Caching LLM Calls (Dual-Language Framework Note)

> Cache deterministic LLM responses by `(MODEL_NAME, prompt, parameters)` to cut latency and token spend, using `InMemoryCache` for local tests and a swappable Redis adapter in production.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangChain (`langchain-core` / `@langchain/core`) |
| **Level** | Intermediate |
| **Prerequisites** | [Python Setup](../00-setup/02-setup-python.md), [TypeScript Setup](../00-setup/03-setup-typescript.md), [Provider Interface & Fake Model](../00-setup/04-provider-interface-and-fake-model.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete (verified offline in `LC-scratch` with fake models; Redis adapter pattern unverified against live Redis) |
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
- **What It Is:** Exact-match response caching stores the model's `Generation` output keyed by a canonical representation of the prompt and model configuration (`MODEL_NAME`, temperature, tools, stop sequences).
- **Why It Exists:** LLM calls are slow (hundreds of milliseconds to seconds) and billed per token. Repeated evaluation runs, deterministic extraction jobs, and FAQ queries waste budget and latency without caching.
- **Key Versioning:** Never key solely on the raw prompt string. Include `MODEL_NAME` (from environment config) and a schema/prompt version prefix (e.g., `llm:v1:{MODEL_NAME}:{sha256}`) so upgrading `MODEL_NAME` or changing a system prompt invalidates stale entries cleanly.
- **Setup Reference:** Provider interfaces, fake/mock models, and `MODEL_NAME` env loading live once in [`00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

---

## 2. Architecture & Flow

```mermaid
sequenceDiagram
    participant App as Application
    participant LC as ChatModel / Runnable
    participant Cache as Cache Port (InMemory / Redis)
    participant Provider as LLM Provider
    App->>LC: invoke(messages)
    LC->>Cache: lookup(prompt, versioned llm_key)
    alt Cache Hit
        Cache-->>LC: Cached Generation[]
        LC-->>App: AIMessage (sub-millisecond)
    else Cache Miss
        Cache-->>LC: null / None
        LC->>Provider: API request
        Provider-->>LC: AIMessage
        LC->>Cache: update(prompt, versioned llm_key, generations)
        LC-->>App: AIMessage
    end
```

---

## 3. Python Implementation
> **Setup:** Uses the shared fake chat model pattern from [`00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

```python
import time
from langchain_core.caches import InMemoryCache
from langchain_core.globals import set_llm_cache
from langchain_core.language_models.fake_chat_models import FakeListChatModel
from langchain_core.messages import HumanMessage

# Global cache registration in Python (applies to all BaseChatModel calls)
set_llm_cache(InMemoryCache())

model = FakeListChatModel(
    responses=["Cached answer v1", "Should not be used on cache hit"]
)

t0 = time.perf_counter()
r1 = model.invoke([HumanMessage(content="What is LangChain?")])
t1 = time.perf_counter()
r2 = model.invoke([HumanMessage(content="What is LangChain?")])
t2 = time.perf_counter()

print(f"First call: {r1.content!r} ({(t1 - t0) * 1000:.3f} ms)")
print(f"Cache hit:  {r2.content!r} ({(t2 - t1) * 1000:.3f} ms)")

set_llm_cache(None)  # Reset global cache after test
```

**Observed Output (Python, scratch-verified):**
```text
First call: 'Cached answer v1' (28.427 ms)
Cache hit:  'Cached answer v1' (0.270 ms)
```

---

## 4. TypeScript Implementation
> **Setup:** Uses the shared fake chat model pattern from [`00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

```typescript
import { InMemoryCache } from "@langchain/core/caches";
import { FakeListChatModel } from "@langchain/core/utils/testing";

// Instance-scoped cache passed directly to the chat model
const cache = new InMemoryCache();
const model = new FakeListChatModel({
  responses: ["Cached TS answer v1", "Should not be used"],
  cache,
});

const t0 = performance.now();
const r1 = await model.invoke("What is LangChain?");
const t1 = performance.now();
const r2 = await model.invoke("What is LangChain?");
const t2 = performance.now();

console.log(`First call: ${JSON.stringify(r1.content)} (${(t1 - t0).toFixed(3)} ms)`);
console.log(`Cache hit:  ${JSON.stringify(r2.content)} (${(t2 - t1).toFixed(3)} ms)`);
```

**Observed Output (TypeScript, scratch-verified):**
```text
First call: "Cached TS answer v1" (2.735 ms)
Cache hit:  "Cached TS answer v1" (0.187 ms)
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Package / Import** | `langchain_core.caches.InMemoryCache`, `langchain_core.globals.set_llm_cache` | `@langchain/core/caches` (`InMemoryCache`) | Python registers globally by default (or per-model via `cache=`); TS passes `cache` per model instance. |
| **Cache Key Method** | `lookup(prompt: str, llm_string: str)` | `lookup(prompt: string, llmKey: string)` | Both include serialized model metadata in the second argument. |
| **Global vs Scoped** | `set_llm_cache(...)` mutates process-wide state | Explicit `cache` option on `BaseChatModel` | Global state in Python can leak across unit tests unless reset with `set_llm_cache(None)`. |
| **Feature Parity** | Full (`InMemoryCache`, `SQLiteCache`, Redis adapters) | Full (`InMemoryCache`, `BaseCache` subclassing) | Identical exact-match caching semantics; Redis adapters are user/community-wired in both. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Keep cache storage behind an explicit port (`Protocol` in Python, `interface` in TypeScript) so tests use `InMemoryCache` while production injects a TTL-bounded Redis adapter with key versioning (`MODEL_NAME` + prompt hash).
- **Redis Adapter Pattern (unverified against live Redis):**

```python
import hashlib
from typing import Protocol


class LlmCachePort(Protocol):
    def get(self, key: str) -> str | None: ...
    def set(self, key: str, value: str, ttl_seconds: int = 3600) -> None: ...


def build_cache_key(model_name: str, prompt: str, version: str = "v1") -> str:
    digest = hashlib.sha256(f"{model_name}:{prompt}".encode("utf-8")).hexdigest()
    return f"llm:{version}:{model_name}:{digest}"
```

```typescript
import { createHash } from "node:crypto";

export interface LlmCachePort {
  get(key: string): Promise<string | null>;
  set(key: string, value: string, ttlSeconds?: number): Promise<void>;
}

export function buildCacheKey(
  modelName: string,
  prompt: string,
  version = "v1"
): string {
  const digest = createHash("sha256")
    .update(`${modelName}:${prompt}`)
    .digest("hex");
  return `llm:${version}:${modelName}:${digest}`;
}
```

- **Caching & Queues:** Pair Redis response caching with a Redis-backed queue (e.g., BullMQ in Node or Celery/RQ in Python) to warm caches asynchronously during batch ingestion or evaluation sweeps.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Omitting `MODEL_NAME` or prompt version from keys | Both | Stale responses served after upgrading models or editing system prompts | Namespace keys with `llm:{version}:{MODEL_NAME}:{sha256}`. |
| Unbounded `InMemoryCache` in long-running servers | Both | Gradual OOM crash as unique prompts accumulate | Use `InMemoryCache` only for tests/CLI; use Redis with `TTL` + `maxmemory-policy allkeys-lru` in production. |
| Leaving `set_llm_cache(...)` active across tests | Python | Test B receives Test A's cached mock response | Reset with `set_llm_cache(None)` in a `pytest` fixture teardown, or pass `cache=` per model. |
| Caching non-deterministic or user-private prompts globally | Both | Cross-tenant data leak or stale high-temperature outputs | Scope keys by `tenant_id` when needed and bypass cache when `temperature > 0` or `stream=True` with side effects. |

---

## 8. When to Use (and When NOT to Use)
- **Use When:** Running repeatable evals, CI test suites, deterministic classification/extraction (`temperature=0`), or high-overlap FAQ traffic.
- **Avoid / Simplify When:** Every prompt contains unique real-time user state, strict freshness is required, or streaming token-by-token UX is mandatory without replay support.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why is exact-match LLM caching keyed on both the prompt and the serialized model string?</summary>

- **Concise Answer:** Changing `MODEL_NAME`, `temperature`, `max_tokens`, or bound tool schemas changes the distribution of valid outputs for the exact same prompt text.
- **Go Deeper:** LangChain's `BaseCache.lookup(prompt, llm_string)` separates the prompt from `llm_string` (or `llmKey` in TS) so parameter changes automatically miss stale entries.
- **Common Trap:** Hashing only `user_message` and forgetting `MODEL_NAME` or the system prompt causes silent regressions after deployments.
</details>

<details>
<summary>2. [Intermediate] How do you prevent memory leaks and cross-tenant leaks when deploying LLM caching to production?</summary>

- **Concise Answer:** Replace `InMemoryCache` with a Redis adapter enforcing TTLs and `allkeys-lru` eviction, and include `tenant_id` (plus `MODEL_NAME` and prompt version) in the cache key.
- **Go Deeper:** Never store PII-bearing prompts in a shared global namespace without tenant isolation and encryption at rest.
- **Common Trap:** Using `InMemoryCache` in a multi-worker FastAPI or Node server gives zero cross-worker hit rate and unbounded RAM growth.
</details>

<details>
<summary>3. [Advanced] When would you choose semantic caching over exact-match caching, and what is the trade-off?</summary>

- **Concise Answer:** Semantic caching embeds incoming prompts and returns a cached response if cosine similarity exceeds a threshold (e.g., `0.95`), trading higher hit rates on paraphrased queries for embedding latency and false-positive risk.
- **Go Deeper:** A single negated word ("can" vs "cannot") can still score >0.95 in embedding space, so semantic caches are dangerous for transactional or policy-sensitive workflows.
- **Common Trap:** Setting a loose similarity threshold without an output-verification guard.
</details>

---

## 10. Further Reading
- [Python LangChain Docs](https://python.langchain.com/docs/introduction/)
- [TypeScript LangChain Docs](https://js.langchain.com/docs/introduction/)
- [LangChain v1 Docs](https://docs.langchain.com/)

---

**Navigation:** [Prev: Token Counting & Message Trimming](./10-token-counting-and-message-trimming.md) | [Module Index](./README.md) | [Next: Rate Limits & Concurrency](./12-rate-limits-and-concurrency.md)
