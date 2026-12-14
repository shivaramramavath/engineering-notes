# Cost, Latency & Caching with Redis (Dual-Language Framework Note)

> Cutting LLM spend and tail latency by caching deterministic completions and embeddings behind `LlmCachePort` (`Protocol` / `interface`) with explicit TTLs and prompt/model key versioning.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangChain (`langchain-core` / `@langchain/core`) + Redis |
| **Level** | Intermediate |
| **Prerequisites** | [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md), [`02-testing-with-fakes.md`](./02-testing-with-fakes.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete (live Redis adapter unverified: no local Redis server; `InMemoryLlmCache` verified offline) |
| **Python Baseline** | `langchain-core 1.9.4`, `redis` (optional), Python `3.14.0` |
| **TypeScript Baseline** | `@langchain/core ^1.5.4`, `ioredis` (optional), Node `v24.11.1` |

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
- **What It Is:** A read-through / write-through cache boundary (`LlmCachePort`) keyed by `llm:{prompt_version}:{model_name}:{sha256(prompt)}` with a bounded TTL.
- **Why It Exists:** Repeated FAQ queries, classification prompts, and document embeddings waste tokens and add 500ms–3s of network latency. Caching behind a port lets tests run with `InMemoryLlmCache` while production binds Redis—and fails open on Redis outages.
- **Setup Reference:** Fake models live in [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md). For Node.js Redis service patterns (`CachePort`, fail-open reads, jitter), see [`../../../03-backend/nodejs/07-databases/redis/08_nodejs-integration/02_redis-service.md`](../../../03-backend/nodejs/07-databases/redis/08_nodejs-integration/02_redis-service.md).

---

## 2. Architecture & Flow

```mermaid
sequenceDiagram
    participant App as Application
    participant Key as Key Builder (prompt_version + MODEL_NAME + hash)
    participant Cache as LlmCachePort (InMemory / Redis)
    participant Model as ChatProvider (BaseChatModel)

    App->>Key: build_cache_key(prompt_version, model_name, prompt)
    App->>Cache: get(key)
    alt Cache Hit
        Cache-->>App: cached reply (0 tokens, <5ms)
    else Cache Miss or Redis Error (Fail Open)
        Cache-->>App: None / null
        App->>Model: invoke([HumanMessage])
        Model-->>App: fresh reply
        App->>Cache: set(key, reply, ttl_seconds)
    end
```

---

## 3. Python Implementation
> **Setup:** Uses `FakeListChatModel` from [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md). Production swaps `InMemoryLlmCache` for a `RedisLlmCache` wrapping `redis.Redis.get/setex` (**live Redis unverified: no local Redis server**).

```python
import hashlib
import time
from typing import Protocol
from langchain_core.language_models.fake_chat_models import FakeListChatModel
from langchain_core.messages import HumanMessage


class LlmCachePort(Protocol):
    def get(self, key: str) -> str | None: ...
    def set(self, key: str, value: str, ttl_seconds: int) -> None: ...


class InMemoryLlmCache:
    """Offline test/dev adapter implementing LlmCachePort with TTL."""

    def __init__(self) -> None:
        self._store: dict[str, tuple[str, float]] = {}

    def get(self, key: str) -> str | None:
        entry = self._store.get(key)
        if entry is None:
            return None
        value, expires_at = entry
        if time.monotonic() > expires_at:
            del self._store[key]
            return None
        return value

    def set(self, key: str, value: str, ttl_seconds: int) -> None:
        self._store[key] = (value, time.monotonic() + ttl_seconds)


def build_cache_key(prompt_version: str, model_name: str, prompt: str) -> str:
    digest = hashlib.sha256(prompt.encode("utf-8")).hexdigest()[:16]
    return f"llm:{prompt_version}:{model_name}:{digest}"


def cached_invoke(
    model: FakeListChatModel,
    cache: LlmCachePort,
    *,
    prompt_version: str,
    model_name: str,
    prompt: str,
    ttl_seconds: int = 300,
) -> tuple[str, bool]:
    key = build_cache_key(prompt_version, model_name, prompt)
    hit = cache.get(key)
    if hit is not None:
        return hit, True
    reply = str(model.invoke([HumanMessage(content=prompt)]).content)
    cache.set(key, reply, ttl_seconds=ttl_seconds)
    return reply, False


cache = InMemoryLlmCache()
model = FakeListChatModel(responses=["Cached answer v1", "Should not be called"])
r1, hit1 = cached_invoke(model, cache, prompt_version="v1", model_name="fake-model", prompt="What is SLA?")
r2, hit2 = cached_invoke(model, cache, prompt_version="v1", model_name="fake-model", prompt="What is SLA?")
r3, hit3 = cached_invoke(model, cache, prompt_version="v2", model_name="fake-model", prompt="What is SLA?")
print("Call 1:", r1, "cache_hit=", hit1)
print("Call 2:", r2, "cache_hit=", hit2)
print("Call 3 (version bump):", r3, "cache_hit=", hit3)
```

**Observed Output (Python, scratch-verified with `InMemoryLlmCache`):**
```text
Call 1: Cached answer v1 cache_hit= False
Call 2: Cached answer v1 cache_hit= True
Call 3 (version bump): Should not be called cache_hit= False
```

---

## 4. TypeScript Implementation
> **Setup:** Uses `FakeListChatModel` from [`../00-setup/03-setup-typescript.md`](../00-setup/03-setup-typescript.md). Production binds `RedisService` (`ioredis`) implementing `LlmCachePort` (**live Redis unverified: no local Redis server**).

```typescript
import { createHash } from "node:crypto";
import { HumanMessage } from "@langchain/core/messages";
import { FakeListChatModel } from "@langchain/core/utils/testing";

export interface LlmCachePort {
  get(key: string): Promise<string | null>;
  set(key: string, value: string, ttlSeconds: number): Promise<void>;
}

class InMemoryLlmCache implements LlmCachePort {
  private readonly store = new Map<string, { value: string; expiresAt: number }>();

  async get(key: string): Promise<string | null> {
    const entry = this.store.get(key);
    if (!entry) return null;
    if (Date.now() > entry.expiresAt) {
      this.store.delete(key);
      return null;
    }
    return entry.value;
  }

  async set(key: string, value: string, ttlSeconds: number): Promise<void> {
    this.store.set(key, { value, expiresAt: Date.now() + ttlSeconds * 1000 });
  }
}

function buildCacheKey(promptVersion: string, modelName: string, prompt: string): string {
  const digest = createHash("sha256").update(prompt, "utf8").digest("hex").slice(0, 16);
  return `llm:${promptVersion}:${modelName}:${digest}`;
}

async function cachedInvoke(
  model: FakeListChatModel,
  cache: LlmCachePort,
  opts: { promptVersion: string; modelName: string; prompt: string; ttlSeconds?: number }
): Promise<{ reply: string; cacheHit: boolean }> {
  const key = buildCacheKey(opts.promptVersion, opts.modelName, opts.prompt);
  const hit = await cache.get(key);
  if (hit !== null) return { reply: hit, cacheHit: true };

  const reply = String((await model.invoke([new HumanMessage(opts.prompt)])).content);
  await cache.set(key, reply, opts.ttlSeconds ?? 300);
  return { reply, cacheHit: false };
}

async function main(): Promise<void> {
  const cache = new InMemoryLlmCache();
  const model = new FakeListChatModel({ responses: ["Cached answer v1", "Should not be called"] });

  const c1 = await cachedInvoke(model, cache, { promptVersion: "v1", modelName: "fake-model", prompt: "What is SLA?" });
  const c2 = await cachedInvoke(model, cache, { promptVersion: "v1", modelName: "fake-model", prompt: "What is SLA?" });
  const c3 = await cachedInvoke(model, cache, { promptVersion: "v2", modelName: "fake-model", prompt: "What is SLA?" });

  console.log("Call 1:", c1.reply, "cache_hit=", c1.cacheHit);
  console.log("Call 2:", c2.reply, "cache_hit=", c2.cacheHit);
  console.log("Call 3 (version bump):", c3.reply, "cache_hit=", c3.cacheHit);
}

main();
```

**Observed Output (TypeScript, scratch-verified with `InMemoryLlmCache`):**
```text
Call 1: Cached answer v1 cache_hit= false
Call 2: Cached answer v1 cache_hit= true
Call 3 (version bump): Should not be called cache_hit= false
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Redis Client** | `redis.Redis` / `redis.asyncio.Redis` | `ioredis` / `node-redis` | Wrap behind `LlmCachePort` so business logic never imports Redis directly. |
| **Hashing** | `hashlib.sha256(...).hexdigest()` | `createHash("sha256").update(...).digest("hex")` | Both produce identical lowercase hex digests for cross-language cache sharing. |
| **TTL Units** | `setex(key, ttl_seconds, val)` (seconds) | `set(key, val, "EX", ttlSeconds)` (seconds) | `Date.now()` in TS uses milliseconds; convert explicitly. |
| **Feature Parity** | Full | Full | Identical key-versioning and fail-open semantics. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** `LlmCachePort` (`Protocol` in Python, `interface` in TypeScript) decouples caching from Redis client internals.
- **Fail-Open Policy:** If Redis times out or throws a connection error on `get()`, log a warning and return `None`/`null` so the request falls back to the live LLM rather than failing the user request.
- **Key Versioning:** Always include `prompt_version`, `MODEL_NAME`, and `temperature`/schema version in the cache key. Bumping `prompt_version` (`v1` → `v2`) gives instant zero-downtime cache invalidation without `FLUSHDB`.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Omitting `prompt_version` and `MODEL_NAME` from keys | Both | Stale answers served after prompt or model upgrade | Prefix keys with `llm:{prompt_version}:{model_name}:{hash}`. |
| Failing closed when Redis is down | Both | 500 errors on every LLM request during cache outage | Catch Redis errors in `get()`/`set()`, log metric, and fall back to LLM. |
| Caching non-deterministic (`temperature > 0`) or user-PII responses globally | Both | Cross-tenant data leak or stale creative output | Scope keys by `tenant_id` when needed; only cache deterministic (`temperature=0`) or public queries. |
| No TTL on cache entries | Both | Unbounded Redis memory growth & OOM evictions | Always set a bounded TTL (e.g., 300–3600s) with small jitter to prevent thundering herds. |

---

## 8. When to Use (and When NOT to Use)
- **Use When:** High-repeat deterministic prompts (classification, extraction, FAQ RAG, embeddings) where 20–60% cache hit rates cut cost and p95 latency.
- **Avoid / Simplify When:** Streaming personalized multi-turn chat where every prompt has unique conversation history.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why must `prompt_version` and `MODEL_NAME` be part of the LLM cache key?</summary>

- **Concise Answer:** Otherwise, updating your system prompt or upgrading `MODEL_NAME` continues serving stale outputs generated by the old prompt/model until TTL expiration.
- **Go Deeper:** Including both in the key prefix (`llm:{prompt_version}:{model_name}:{hash}`) provides instant, atomic cache invalidation on deploy.
- **Common Trap:** Hashing only the user's message string and forgetting the system prompt or JSON schema version.
</details>

<details>
<summary>2. [Intermediate] How should an LLM cache behave when Redis is unreachable?</summary>

- **Concise Answer:** Fail open: treat Redis read/write errors as a cache miss, emit a warning metric, and call the underlying `ChatProvider`.
- **Go Deeper:** Set aggressive Redis command timeouts (e.g., 20–50ms) so a degraded Redis node does not add seconds to LLM tail latency.
- **Common Trap:** Letting unhandled Redis connection exceptions crash the entire API handler.
</details>

<details>
<summary>3. [Advanced] Exact-match hashing vs semantic caching—what are the trade-offs?</summary>

- **Concise Answer:** Exact-match SHA-256 caching is deterministic, O(1), and zero-false-positive, whereas semantic caching (vector similarity on prompt embeddings) increases hit rates on paraphrased queries at the risk of returning wrong answers for subtle negations or entity changes.
- **Go Deeper:** Start with exact-match Redis caching behind `LlmCachePort`; add semantic caching only with strict similarity thresholds (`>= 0.96`) and entity/tenant filters.
- **Common Trap:** Applying semantic cache to queries with numbers/IDs ("status of order 101" vs "order 102"), causing cross-entity cache poisoning.
</details>

---

## 10. Further Reading
- [Redis Service & `CachePort` Pattern (Node.js)](../../../03-backend/nodejs/07-databases/redis/08_nodejs-integration/02_redis-service.md)
- [Python LangChain Docs](https://python.langchain.com/docs/introduction/)
- [TypeScript LangChain Docs](https://js.langchain.com/docs/introduction/)

---

**Navigation:** [Prev: 02 Testing with Fakes](./02-testing-with-fakes.md) | [Module Index](./README.md) | [Next: 04 Background Jobs with Redis Queues](./04-background-jobs-with-redis-queues.md)
