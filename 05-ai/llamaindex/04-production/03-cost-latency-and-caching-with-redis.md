# Cost, Latency, and Caching with Redis (Dual-Language Framework Note)

> Cut LLM/embedding API spend and p95 latency by placing embedding and query caches behind a `CachePort` (`Protocol` / `interface`) with versioned SHA-256 keys, TTLs, and Redis adapters.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LlamaIndex |
| **Level** | Intermediate |
| **Prerequisites** | [`00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md), [`02-rag/13-caching-and-incremental-indexing.md`](../02-rag/13-caching-and-incremental-indexing.md) |
| **Time to Read** | 25 minutes |
| **Status** | Complete (in-memory `CachePort` verified; live Redis `unverified (requires external service)`) |
| **Python Baseline** | `llama-index-core >= 0.14.0` (`0.14.26` verified), `redis >= 5.x`, Python `3.12+` |
| **TypeScript Baseline** | `llamaindex >= 0.12.1` (`@llamaindex/core >= 0.6.22`), `ioredis` / `redis`, Node `22 LTS` / `24` |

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
- **What It Is:** A caching layer behind `CachePort` (`Protocol` in Python, `interface` in TypeScript) that intercepts expensive **embedding** and **query/synthesis** calls using deterministic, versioned keys (`embed:<schema_version>:<model>:<sha256>`), enforcing **TTLs** and tracking `hits`, `misses`, and `tokens_saved`.
- **Why It Exists:** Repeatedly embedding identical queries/documents and re-running identical RAG queries wastes both money and `200ms–2000ms` of latency. Versioned keys let you invalidate stale caches instantly when you upgrade your embedding model or prompt template.
- **Setup Reference:** `MockEmbedding` / `FakeEmbedding` and `MODEL_NAME` configuration live once in [`00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md).

---

## 2. Architecture & Flow

```mermaid
flowchart LR
    Req["Query / Document Text"] --> Key["Key: embed:v1:model:sha256"]
    Key --> Port{"CachePort.get(key)"}
    Port -- Hit --> Return["Return Cached Vector / Answer (+tokens_saved)"]
    Port -- Miss --> Model["Call Embedder / LLM"]
    Model --> Store["CachePort.set(key, val, ttl)"]
    Store --> Return
```

---

## 3. Python Implementation
> **Setup:** Uses `MockEmbedding` from [`00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md). Live Redis is `unverified (requires external service)`; `InMemoryCacheAdapter` verifies the exact `CachePort` contract offline.

```python
import hashlib
import json
import time
from dataclasses import dataclass
from typing import Protocol

from llama_index.core.embeddings import MockEmbedding


class CachePort(Protocol):
    def get(self, key: str) -> str | None: ...
    def set(self, key: str, value: str, ttl_seconds: int) -> None: ...


class InMemoryCacheAdapter:
    """Offline stand-in for RedisCacheAdapter (same TTL & key-version contract)."""

    def __init__(self) -> None:
        self._store: dict[str, tuple[str, float]] = {}

    def get(self, key: str) -> str | None:
        item = self._store.get(key)
        if item is None:
            return None
        val, expires_at = item
        if time.monotonic() > expires_at:
            del self._store[key]
            return None
        return val

    def set(self, key: str, value: str, ttl_seconds: int) -> None:
        self._store[key] = (value, time.monotonic() + ttl_seconds)


# Production Redis adapter (unverified: requires external Redis service):
# class RedisCacheAdapter:
#     def __init__(self, client) -> None:  # redis.Redis
#         self._client = client
#     def get(self, key: str) -> str | None:
#         return self._client.get(key)
#     def set(self, key: str, value: str, ttl_seconds: int) -> None:
#         self._client.setex(key, ttl_seconds, value)


@dataclass
class CacheMetrics:
    hits: int = 0
    misses: int = 0
    tokens_saved: int = 0


class CachedEmbedder:
    def __init__(
        self, embed_model: MockEmbedding, cache: CachePort,
        schema_version: str = "v1", ttl_seconds: int = 3600,
    ) -> None:
        self._embed_model = embed_model
        self._cache = cache
        self._version = schema_version
        self._ttl = ttl_seconds
        self.metrics = CacheMetrics()

    def _make_key(self, text: str) -> str:
        digest = hashlib.sha256(text.encode("utf-8")).hexdigest()[:16]
        return f"embed:{self._version}:{self._embed_model.model_name}:{digest}"

    def embed(self, text: str) -> list[float]:
        key = self._make_key(text)
        cached = self._cache.get(key)
        if cached is not None:
            self.metrics.hits += 1
            self.metrics.tokens_saved += max(1, len(text.split()))
            return json.loads(cached)

        self.metrics.misses += 1
        vec = self._embed_model.get_text_embedding(text)
        self._cache.set(key, json.dumps(vec), self._ttl)
        return vec


cache = InMemoryCacheAdapter()
embedder = CachedEmbedder(MockEmbedding(embed_dim=8), cache, schema_version="v1", ttl_seconds=60)
v1 = embedder.embed("How do I configure Redis TTL for embeddings?")
v2 = embedder.embed("How do I configure Redis TTL for embeddings?")
assert v1 == v2
print(f"Embed dim={len(v1)} hits={embedder.metrics.hits} misses={embedder.metrics.misses} tokens_saved={embedder.metrics.tokens_saved}")
```

**Observed Output (Python, `InMemoryCacheAdapter` scratch-verified; live Redis `unverified (requires external service)`):**
```text
Embed dim=8 hits=1 misses=1 tokens_saved=8
```

---

## 4. TypeScript Implementation
> **Setup:** Imports `FakeEmbedding` from [`00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md). Live Redis is `unverified (requires external service)`.

```typescript
import { createHash } from "node:crypto";
import { FakeEmbedding } from "./fake_providers.mts";

export interface CachePort {
  get(key: string): Promise<string | null>;
  set(key: string, value: string, ttlSeconds: number): Promise<void>;
}

class InMemoryCacheAdapter implements CachePort {
  private readonly store = new Map<string, { value: string; expiresAt: number }>();

  async get(key: string): Promise<string | null> {
    const item = this.store.get(key);
    if (!item) return null;
    if (Date.now() > item.expiresAt) {
      this.store.delete(key);
      return null;
    }
    return item.value;
  }

  async set(key: string, value: string, ttlSeconds: number): Promise<void> {
    this.store.set(key, { value, expiresAt: Date.now() + ttlSeconds * 1000 });
  }
}

// Production Redis adapter (unverified: requires external Redis service):
// class RedisCacheAdapter implements CachePort {
//   constructor(private readonly redis: import("ioredis").default) {}
//   async get(key: string) { return this.redis.get(key); }
//   async set(key: string, value: string, ttlSeconds: number) {
//     await this.redis.set(key, value, "EX", ttlSeconds);
//   }
// }

class CachedEmbedder {
  hits = 0;
  misses = 0;
  tokensSaved = 0;

  constructor(
    private readonly embedder: FakeEmbedding,
    private readonly cache: CachePort,
    private readonly version = "v1",
    private readonly ttlSeconds = 3600,
  ) {}

  private makeKey(text: string): string {
    const digest = createHash("sha256").update(text).digest("hex").slice(0, 16);
    return `embed:${this.version}:fake-embed:${digest}`;
  }

  async embed(text: string): Promise<number[]> {
    const key = this.makeKey(text);
    const cached = await this.cache.get(key);
    if (cached !== null) {
      this.hits += 1;
      this.tokensSaved += Math.max(1, text.split(/\s+/).length);
      return JSON.parse(cached) as number[];
    }
    this.misses += 1;
    const vec = await this.embedder.getTextEmbedding(text);
    await this.cache.set(key, JSON.stringify(vec), this.ttlSeconds);
    return vec;
  }
}

const cache = new InMemoryCacheAdapter();
const embedder = new CachedEmbedder(new FakeEmbedding(8), cache, "v1", 60);
const v1 = await embedder.embed("How do I configure Redis TTL for embeddings?");
const v2 = await embedder.embed("How do I configure Redis TTL for embeddings?");
console.log(`Embed dim=${v1.length} hits=${embedder.hits} misses=${embedder.misses} tokensSaved=${embedder.tokensSaved}`);
```

**Observed Output (TypeScript, `InMemoryCacheAdapter` scratch-verified; live Redis `unverified (requires external service)`):**
```text
Embed dim=8 hits=1 misses=1 tokensSaved=8
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Built-in Ingestion Cache** | `IngestionCache` + `RedisCache` (`llama-index-storage-kvstore-redis`) | Custom `CachePort` + `ioredis` / `redis` | Python has native `IngestionCache`; TS uses a clean `CachePort` wrapper. |
| **Async Redis Client** | `redis.asyncio` | `ioredis` or `node-redis` | Both support `SETEX` / `SET ... EX` atomic TTL writes. |
| **Key Hashing** | `hashlib.sha256` | `node:crypto` `createHash("sha256")` | Identical deterministic SHA-256 keys across both languages. |
| **Feature Parity** | **Full** | **Full** at `CachePort` boundary | Custom `CachePort` is simple, idiomatic, and independent of `LlamaIndexTS` archive status. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** `CachePort` (`Protocol` / `interface`) lets unit tests run against `InMemoryCacheAdapter` while production runs `RedisCacheAdapter`.
- **Two-Layer Redis Strategy:**
  1. **Embedding Cache (Long TTL, e.g., 7–30 days):** Keyed by `embed:<version>:<model>:<sha256(text)>`—embeddings for a fixed model are deterministic.
  2. **Query/Response Cache (Short TTL, e.g., 5–60 min):** Keyed by `query:<version>:<tenant_id>:<index_version>:<sha256(query)>`—always include `tenant_id` and `index_version`!
- **Async Side Effects:** Offload cache warming and usage-metering writes to a Redis queue so cache writes never block response streaming.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Omitting `tenant_id` from query cache keys | Both | Cross-tenant data leak via cached RAG answers | Always namespace query keys with `tenant_id` (and RBAC role hash if applicable). |
| Omitting `model_name` / `schema_version` from keys | Both | Vector dimension mismatch after upgrading embedding model | Include `version` and `model_name` in every cache key. |
| Caching without a TTL | Both | Redis OOM / stale answers after document updates | Set explicit `ttl_seconds` and bump `index_version` on re-ingestion. |
| Failing the request when Redis is down | Both | Cache outage takes down the entire RAG API | Wrap `CachePort.get/set` in fail-open `try/except` (`try/catch`) with a warning metric. |

---

## 8. When to Use (and When NOT to Use)
- **Use When:** Handling high-frequency FAQ/repeat queries, re-ingesting overlapping document chunks, or enforcing strict per-request latency and token budgets.
- **Avoid / Simplify When:** Every query is strictly unique, real-time, and unshared across users—caching adds Redis hop overhead with near-zero hit rate.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] What must be included in a production RAG query cache key?</summary>

- **Concise Answer:** `schema_version`, `tenant_id` (or access scope), `index_version`, `model_name`, and the SHA-256 hash of the normalized query.
- **Go Deeper:** Forgetting `tenant_id` causes cross-tenant leaks; forgetting `index_version` serves stale answers after document updates.
- **Common Trap:** Hashing only the raw query string `sha256(query)`.
</details>

<details>
<summary>2. [Intermediate] Why should a Redis cache fail open rather than fail closed for RAG?</summary>

- **Concise Answer:** Redis is a latency/cost optimization, not the source of truth; if Redis is unreachable, catching the error and falling back to the embedder/LLM keeps the service available.
- **Go Deeper:** Pair fail-open behavior with a circuit breaker and an alert on cache error rate so a silent Redis outage doesn't cause an unexpected LLM bill spike.
- **Common Trap:** Letting `RedisConnectionError` crash the `/query` endpoint.
</details>

<details>
<summary>3. [Advanced] How does exact-match SHA-256 caching compare to semantic caching?</summary>

- **Concise Answer:** Exact-match caching has zero false positives and sub-millisecond lookups; semantic caching (vector similarity > `0.95` on the query) increases hit rate for paraphrases but risks returning the wrong answer for negated or entity-swapped queries (e.g., "reset password" vs "delete account").
- **Go Deeper:** In production, use exact-match caching by default and only enable semantic caching with strict metadata/entity guards.
- **Common Trap:** Setting a loose semantic threshold (e.g., `0.85`) and serving wrong answers to users.
</details>

---

## 10. Further Reading
- [LlamaIndex Ingestion Cache & Redis](https://docs.llamaindex.ai/en/stable/module_guides/loading/ingestion_pipeline/)
- [Redis Python (`redis-py`) Documentation](https://redis.readthedocs.io/)

---

**Navigation:** [Prev: 02 - Evaluation in CI](./02-evaluation-in-ci.md) | [Module Index](./README.md) | [Next: 04 - Security](./04-security.md)
