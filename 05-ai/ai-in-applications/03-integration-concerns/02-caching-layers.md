# Caching Layers (AI Integration Pattern)

> Multi-layer Redis caching across **embeddings**, **retrieval results**, **ML predictions**, and **LLM responses** using tenant-prefixed, versioned keys behind the `Cache` port.

| Metadata | Value |
| :--- | :--- |
| **Category** | Integration Concern |
| **Level** | Intermediate |
| **Tools Involved** | FastAPI + Express / NestJS + Redis (`Cache`) + `Embedder` / `Retriever` / `Predictor` / `LLMClient` |
| **Prerequisites** | [`../00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md), [`../00-foundations/08-configuration-secrets-and-versioning.md`](../00-foundations/08-configuration-secrets-and-versioning.md) |
| **Time to Implement** | 25–35 minutes |
| **Status** | Complete (offline verified with `InMemoryCache`; live Redis unverified — requires external service) |

---

## Table of Contents
1. [When to Use (and When NOT to Use)](#1-when-to-use-and-when-not-to-use)
2. [Component-Choice & Role Table](#2-component-choice--role-table)
3. [Architecture & Data Flow](#3-architecture--data-flow)
4. [Interfaces Used (Ports)](#4-interfaces-used-ports)
5. [Python Implementation (FastAPI / Service Layer)](#5-python-implementation-fastapi--service-layer)
6. [TypeScript Implementation (NestJS / Express / Next.js)](#6-typescript-implementation-nestjs--express--nextjs)
7. [Python vs TypeScript Differences & Language Bridging](#7-python-vs-typescript-differences--language-bridging)
8. [Failure Modes, Retries & Guardrails](#8-failure-modes-retries--guardrails)
9. [Test Plan & Contract Verification](#9-test-plan--contract-verification)
10. [Observability, Caching & Cost Control](#10-observability-caching--cost-control)
11. [Interview Questions](#11-interview-questions)
12. [Further Reading](#12-further-reading)

---

## 1. When to Use (and When NOT to Use)
- **Use When:** Queries, document chunks, or feature vectors repeat across requests, and you want sub-ms Redis lookups to cut embedding/LLM/ML latency and token cost.
- **Avoid / Simplify When:** Inputs are high-entropy (unique per-user timestamps/UUIDs), `temperature > 0` creative sampling is required, or real-time permissions change faster than the cache TTL.

---

## 2. Component-Choice & Role Table

| Cache Layer | Key Pattern | Typical TTL | Invalidation Trigger | Swappable Port |
| :--- | :--- | :--- | :--- | :--- |
| **1. Embedding** | `emb:{embed_model_ver}:{tenant}:{sha256(text)}` | `24 h` – `7 d` | Embedding model upgrade | `Cache` + `Embedder` |
| **2. Retrieval** | `ret:{index_ver}:{tenant}:{sha256(query+filters)}` | `5 min` – `1 h` | Document ingestion / ACL change | `Cache` + `Retriever` |
| **3. Prediction** | `pred:{model_ver}:{tenant}:{sha256(features)}` | `5 min` – `24 h` | ML model retrain / version bump | `Cache` + `Predictor` |
| **4. LLM Response** | `llm:{model}:{prompt_ver}:{tenant}:{sha256(prompt)}` | `5 min` – `1 h` | Prompt template or model version bump | `Cache` + `LLMClient` |

---

## 3. Architecture & Data Flow

```mermaid
flowchart LR
    Req["Request (tenant_id, input)"] --> Key["Build Versioned Tenant Key"]
    Key --> Redis[("Redis Cache")]
    Redis -->|"Cache Hit"| Resp["Return Cached Result"]
    Redis -->|"Cache Miss"| Adapter["Embedder / Retriever / Predictor / LLMClient"]
    Adapter --> Write["Cache.set(key, value, ttl)"]
    Write --> Resp
```

---

## 4. Interfaces Used (Ports)
> Defined once in [`00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md) — never duplicated here.

- `Cache` (`get`, `set`, `delete`)
- `Embedder`, `Retriever`, `Predictor`, `LLMClient`

---

## 5. Python Implementation (FastAPI / Service Layer)
> **Wiring only:** Assumes ports/fakes from `00-foundations/04-shared-interfaces` and `05-fake-adapters`.

```python
import hashlib
import json
import os

from ports import Cache, Embedder, LLMClient, LLMRequest, Message

MODEL_NAME = os.getenv("MODEL_NAME", "fake-llm-v1")


def cache_key(layer: str, version: str, tenant_id: str, raw: str) -> str:
    digest = hashlib.sha256(raw.encode("utf-8")).hexdigest()[:16]
    return f"{layer}:{version}:{tenant_id}:{digest}"


class LayeredAICache:
    def __init__(
        self, cache: Cache, embedder: Embedder, llm: LLMClient
    ) -> None:
        self._cache = cache
        self._embedder = embedder
        self._llm = llm

    async def get_embedding(
        self, tenant_id: str, text: str, version: str = "v1"
    ) -> tuple[list[float], bool]:
        key = cache_key("emb", version, tenant_id, text)
        hit = await self._cache.get(key)
        if hit is not None:
            return json.loads(hit), True
        vec = (await self._embedder.embed([text]))[0]
        await self._cache.set(key, json.dumps(vec), ttl_seconds=86400)
        return vec, False

    async def get_llm_response(
        self,
        tenant_id: str,
        prompt: str,
        prompt_version: str = "p1",
    ) -> tuple[str, bool]:
        key = cache_key("llm", f"{MODEL_NAME}:{prompt_version}", tenant_id, prompt)
        hit = await self._cache.get(key)
        if hit is not None:
            return hit, True
        resp = await self._llm.generate(
            LLMRequest(
                messages=[Message(role="user", content=prompt)], model=MODEL_NAME
            )
        )
        await self._cache.set(key, resp.content, ttl_seconds=300)
        return resp.content, False
```

**Observed Output (scratch-verified):**
```text
test_03_00_to_05.py::test_02_caching_layers_tenant_isolation_and_versioning PASSED [ 50%]
```

---

## 6. TypeScript Implementation (NestJS / Express / Next.js)
> **Wiring only:** Assumes ports/fakes from `00-foundations/04-shared-interfaces` and `05-fake-adapters`.

```typescript
import { createHash } from "node:crypto";
import type { Cache, Embedder, LLMClient } from "./ports.js";

const MODEL_NAME = process.env.MODEL_NAME ?? "fake-llm-v1";

export function makeCacheKey(
  layer: string,
  version: string,
  tenantId: string,
  raw: string,
): string {
  const digest = createHash("sha256").update(raw).digest("hex").slice(0, 16);
  return `${layer}:${version}:${tenantId}:${digest}`;
}

export async function getCachedEmbedding(
  cache: Cache,
  embedder: Embedder,
  tenantId: string,
  text: string,
  version = "v1",
): Promise<{ vec: number[]; hit: boolean }> {
  const key = makeCacheKey("emb", version, tenantId, text);
  const hit = await cache.get(key);
  if (hit !== null) return { vec: JSON.parse(hit) as number[], hit: true };
  const [vec] = await embedder.embed([text]);
  await cache.set(key, JSON.stringify(vec), 86400);
  return { vec: vec!, hit: false };
}

export async function getCachedLLMResponse(
  cache: Cache,
  llm: LLMClient,
  tenantId: string,
  prompt: string,
  promptVersion = "p1",
): Promise<{ content: string; hit: boolean }> {
  const key = makeCacheKey(
    "llm",
    `${MODEL_NAME}:${promptVersion}`,
    tenantId,
    prompt,
  );
  const hit = await cache.get(key);
  if (hit !== null) return { content: hit, hit: true };
  const resp = await llm.generate({
    messages: [{ role: "user", content: prompt }],
    model: MODEL_NAME,
  });
  await cache.set(key, resp.content, 300);
  return { content: resp.content, hit: false };
}
```

**Observed Output (scratch-verified):**
```text
✓ 02: isolates tenant cache keys and invalidates on version bump 1ms
```

---

## 7. Python vs TypeScript Differences & Language Bridging
- **Canonical Key Hashing:** When Python and TypeScript share a Redis cache (e.g., TS API reading embeddings written by a Python ingestion worker), canonicalize JSON keys (`sort_keys=True` in Python; deterministic key ordering in TS) before SHA-256 hashing so both languages produce identical cache keys.
- **Serialization:** Always serialize vectors/predictions as JSON strings (or compact Float32 base64) rather than Python `pickle`, which is unsafe and unreadable from TypeScript.

---

## 8. Failure Modes, Retries & Guardrails

| Failure Mode | Impact | Mitigation / Guardrail |
| :--- | :--- | :--- |
| Cross-tenant cache leak | Tenant B reads Tenant A's RAG/LLM answer | Always include `tenant_id` in the key prefix; never cache retrieval/LLM responses globally |
| Stale cache after prompt/model update | Old behavior persists until TTL expires | Include `{model}:{prompt_ver}` or `{index_ver}` in the key so deploys auto-invalidate |
| Redis unavailable | Service fails if cache is a hard dependency | Fail open: catch Redis errors, log warning, and fall through to adapter |
| Cache stampede on cold key | Burst of duplicate LLM calls | Add short-lived single-flight lock or jittered TTL |

---

## 9. Test Plan & Contract Verification
- **Contract Tests:** Verify `Cache.get`/`set`/`delete` and TTL expiration on `InMemoryCache`.
- **Unit Tests:** Assert cache hit on second identical call, miss on different `tenant_id`, and miss on `prompt_version` bump (`p1` -> `p2`).
- **Live Redis:** `unverified (requires external service)`.

---

## 10. Observability, Caching & Cost Control
- **Telemetry:** Record `cache.hit` (`true`/`false`) and `cache.layer` (`emb` | `ret` | `pred` | `llm`) on the active `Tracer` span.
- **Cost Control:** Caching embeddings and deterministic `temperature=0` LLM extraction/classification yields the highest token savings; avoid caching `temperature > 0` creative responses.

---

## 11. Interview Questions

<details>
<summary>1. [Intermediate] Why must `tenant_id` be in the cache key even for embedding or retrieval caches?</summary>

- **Concise Answer:** Retrieval results depend on tenant-scoped documents and ACLs; even if two tenants ask the exact same question, returning Tenant A's retrieved chunks to Tenant B is a data leak.
- **Go Deeper:** For public/shared embedding models, embeddings of identical raw strings are mathematically identical, but keeping `tenant_id` in the key still simplifies per-tenant GDPR deletion (`SCAN emb:*:{tenant_id}:*`).
- **Common Trap:** Hashing only the user prompt without `tenant_id`, `model`, or `prompt_version`.
</details>

<details>
<summary>2. [Advanced] How do you avoid manual `FLUSHALL` during a prompt or index rollout?</summary>

- **Concise Answer:** Bake `model_version`, `prompt_version`, and `index_version` directly into the Redis key (`llm:{model}:{prompt_ver}:{tenant}:{hash}`). Rolling out `p2` immediately misses `p1` keys while old `p1` keys expire naturally via TTL.
- **Go Deeper:** This also enables zero-downtime canary rollouts where `p1` and `p2` coexist in Redis without overwriting each other.
- **Common Trap:** Using static keys and trying to `DEL` millions of keys during deployment.
</details>

---

## 12. Further Reading
- [`../00-foundations/08-configuration-secrets-and-versioning.md`](../00-foundations/08-configuration-secrets-and-versioning.md)
- [`../02-combination-patterns/00-llamaindex-retrieval-plus-langchain-generation.md`](../02-combination-patterns/00-llamaindex-retrieval-plus-langchain-generation.md)
- [`./03-idempotency-retries-and-timeouts.md`](./03-idempotency-retries-and-timeouts.md)

---

**Navigation:** [Prev: Queue Architecture with Redis](./01-queue-architecture-with-redis.md) | [Module Index](./README.md) | [Next: Idempotency, Retries & Timeouts](./03-idempotency-retries-and-timeouts.md)
