# Multi-Tenant AI Backend (AI Integration Pattern)

> Enforce strict tenant isolation across `VectorStore` namespaces/filters, per-tenant ML model/threshold configs, tenant-prefixed Redis `Cache` keys, and daily token quotas in FastAPI and Express.

| Metadata | Value |
| :--- | :--- |
| **Category** | Combination Pattern |
| **Level** | Advanced |
| **Tools Involved** | FastAPI + Express + `VectorStore` / `Retriever` + `Predictor` + `LLMClient` + Redis (`Cache`) |
| **Prerequisites** | [`00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md), [`00-foundations/05-fake-adapters-and-contract-tests.md`](../00-foundations/05-fake-adapters-and-contract-tests.md), [`../../machine-learning/README.md`](../../machine-learning/README.md), [`../../llamaindex/README.md`](../../llamaindex/README.md) |
| **Time to Implement** | 35–50 minutes |
| **Status** | Complete (offline HTTP + tenant isolation/quota tests verified; live Redis/VectorDB/OTLP unverified — requires external service) |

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
- **Use When:** A single B2B/SaaS deployment serves multiple tenants with strict data isolation, per-tenant model tiers or ML escalation thresholds, and per-tenant token budgets.
- **Avoid / Simplify When:** The application is single-tenant or internal-only — skip tenant config registries and per-tenant quota accounting.

---

## 2. Component-Choice & Role Table

| Component / Tool | Role in This Pattern | Why This Tool (Not an Alternative) | Swappable Port |
| :--- | :--- | :--- | :--- |
| **VectorStore / Retriever** | Namespace/metadata-isolated RAG lookup | Enforces `tenant_id` filtering at query time (fail-closed) | `VectorStore`, `Retriever` |
| **Predictor (`ml_toolkit`)** | Classical ML scoring with per-tenant thresholds | Cheap, deterministic escalation/routing before expensive LLM calls (see [`../../machine-learning/README.md`](../../machine-learning/README.md)) | `Predictor` |
| **LLMClient** | Per-tenant model tier routing | Selects `cfg.llm_model` per tenant without changing business logic | `LLMClient` |
| **Redis** | Tenant-prefixed response cache + token quota counter | Sub-ms `t:{tenant_id}:...` isolation prevents cross-tenant cache poisoning | `Cache` |

---

## 3. Architecture & Data Flow

```mermaid
flowchart LR
    Client -->|"POST /v1/ask + X-Tenant-Id"| API[FastAPI / Express]
    API --> Svc[MultiTenantAIService]
    Svc -->|"1. Check TenantConfig"| Cfg[(TenantConfig Registry)]
    Svc -->|"2. Check t:{tenant}:quota:tokens"| Redis[(Redis Cache)]
    Svc -->|"3. Check t:{tenant}:qa:..."| Redis
    Svc -->|"4. retrieve(tenant_id)"| Ret[Retriever / VectorStore]
    Svc -->|"5. predict(features, tenant_id)"| ML[Predictor]
    Svc -->|"6. generate(model=cfg.llm_model)"| LLM[LLMClient]
```

---

## 4. Interfaces Used (Ports)
> Defined once in [`00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md) — never duplicated here.

- `Retriever` (backed by `VectorStore`)
- `Predictor`
- `LLMClient`
- `Cache`
- `Tracer`

---

## 5. Python Implementation (FastAPI / Service Layer)
> **Wiring only:** Assumes ports/fakes from `00-foundations/04-shared-interfaces` and `05-fake-adapters`.

```python
# python/pattern_13_multi_tenant.py
import hashlib
import json
from dataclasses import dataclass
from typing import Any

from fastapi import FastAPI, Header, HTTPException, status
from pydantic import BaseModel, Field

from ports import Cache, LLMClient, LLMRequest, Message, PredictionInput, Predictor, Retriever, Scalar, Tracer


@dataclass(frozen=True, slots=True)
class TenantConfig:
    tenant_id: str
    llm_model: str
    ml_threshold: float
    daily_token_quota: int
    cache_ttl_seconds: int = 300


class MultiTenantAIService:
    """Enforces tenant isolation across VectorStore/Retriever, Predictor, Cache, and token quotas."""

    def __init__(
        self,
        configs: dict[str, TenantConfig],
        retriever: Retriever,
        predictor: Predictor,
        llm: LLMClient,
        cache: Cache,
        tracer: Tracer,
    ) -> None:
        self._configs = configs
        self._retriever = retriever
        self._predictor = predictor
        self._llm = llm
        self._cache = cache
        self._tracer = tracer

    def _require_config(self, tenant_id: str) -> TenantConfig:
        cfg = self._configs.get(tenant_id)
        if cfg is None:
            raise HTTPException(status_code=status.HTTP_403_FORBIDDEN, detail=f"unknown or disabled tenant: {tenant_id}")
        return cfg

    def _quota_key(self, tenant_id: str) -> str:
        return f"t:{tenant_id}:quota:tokens"

    def _cache_key(self, tenant_id: str, model: str, query: str) -> str:
        digest = hashlib.sha256(query.encode("utf-8")).hexdigest()[:16]
        return f"t:{tenant_id}:qa:{model}:{digest}"

    async def answer_and_score(self, tenant_id: str, query: str, features: dict[str, Scalar]) -> dict[str, Any]:
        cfg = self._require_config(tenant_id)
        with self._tracer.start_span(
            "multi_tenant.answer_and_score",
            {"tenant.id": tenant_id, "gen_ai.request.model": cfg.llm_model},
        ) as span:
            used_raw = await self._cache.get(self._quota_key(tenant_id))
            used_tokens = int(used_raw) if used_raw is not None else 0
            if used_tokens >= cfg.daily_token_quota:
                raise HTTPException(status_code=status.HTTP_429_TOO_MANY_REQUESTS, detail="tenant daily token quota exceeded")

            ckey = self._cache_key(tenant_id, cfg.llm_model, query)
            cached = await self._cache.get(ckey)
            if cached is not None:
                data = json.loads(cached)
                data["cache_hit"] = True
                return data

            docs = await self._retriever.retrieve(query, top_k=3, tenant_id=tenant_id)
            ml_out = await self._predictor.predict(PredictionInput(features=features, tenant_id=tenant_id))
            escalate = ml_out.probability >= cfg.ml_threshold

            context = "\n".join(d.document.content for d in docs)
            llm_resp = await self._llm.generate(
                LLMRequest(
                    model=cfg.llm_model,
                    messages=[
                        Message(role="system", content=f"<untrusted_context>\n{context}\n</untrusted_context>"),
                        Message(role="user", content=query),
                    ],
                    metadata={"tenant_id": tenant_id},
                )
            )
            new_used = used_tokens + llm_resp.usage.input_tokens + llm_resp.usage.output_tokens
            await self._cache.set(self._quota_key(tenant_id), str(new_used), ttl_seconds=86400)
            span.set_attribute("gen_ai.usage.input_tokens", llm_resp.usage.input_tokens)
            span.set_attribute("gen_ai.usage.output_tokens", llm_resp.usage.output_tokens)

            result = {
                "tenant_id": tenant_id,
                "answer": llm_resp.content,
                "model": llm_resp.model,
                "doc_ids": [d.document.id for d in docs],
                "ml_probability": ml_out.probability,
                "ml_escalate": escalate,
                "tokens_used_today": new_used,
                "cache_hit": False,
            }
            await self._cache.set(ckey, json.dumps(result), ttl_seconds=cfg.cache_ttl_seconds)
            return result
```

**Observed Output (scratch-verified):**
```text
test_patterns_12_to_15.py::test_pattern_13_multi_tenant_isolation_and_quotas[asyncio] PASSED [ 50%]
```

---

## 6. TypeScript Implementation (NestJS / Express / Next.js)
> **Wiring only:** Assumes ports/fakes from `00-foundations/04-shared-interfaces` and `05-fake-adapters`.

```typescript
// typescript/pattern_13_multi_tenant.ts
import type { Cache, LLMClient, Predictor, Retriever, Scalar, Tracer } from "./ports.js";

interface TenantConfig {
  tenantId: string;
  llmModel: string;
  mlThreshold: number;
  dailyTokenQuota: number;
}

class MultiTenantAIService {
  constructor(
    private readonly configs: Record<string, TenantConfig>,
    private readonly retriever: Retriever,
    private readonly predictor: Predictor,
    private readonly llm: LLMClient,
    private readonly cache: Cache,
    private readonly tracer: Tracer,
  ) {}

  async ask(tenantId: string, query: string, features: Record<string, Scalar>) {
    const cfg = this.configs[tenantId];
    if (!cfg) throw Object.assign(new Error(`unknown tenant: ${tenantId}`), { statusCode: 403 });

    const span = this.tracer.startSpan("multi_tenant.ask", {
      "tenant.id": tenantId,
      "gen_ai.request.model": cfg.llmModel,
    });
    try {
      const quotaKey = `t:${tenantId}:quota:tokens`;
      const used = Number((await this.cache.get(quotaKey)) ?? "0");
      if (used >= cfg.dailyTokenQuota) {
        throw Object.assign(new Error("tenant daily token quota exceeded"), { statusCode: 429 });
      }

      const cacheKey = `t:${tenantId}:qa:${cfg.llmModel}:${query}`;
      const cached = await this.cache.get(cacheKey);
      if (cached) return { ...(JSON.parse(cached) as Record<string, unknown>), cacheHit: true };

      const docs = await this.retriever.retrieve(query, 3, tenantId);
      const mlOut = await this.predictor.predict({ features, tenantId });
      const llmResp = await this.llm.generate({
        model: cfg.llmModel,
        messages: [
          { role: "system", content: `<untrusted_context>${docs.map((d) => d.document.content).join("\n")}</untrusted_context>` },
          { role: "user", content: query },
        ],
      });

      const newUsed = used + llmResp.usage.inputTokens + llmResp.usage.outputTokens;
      await this.cache.set(quotaKey, String(newUsed), 86400);

      const payload = {
        tenantId,
        answer: llmResp.content,
        model: llmResp.model,
        docIds: docs.map((d) => d.document.id),
        mlProbability: mlOut.probability,
        mlEscalate: mlOut.probability >= cfg.mlThreshold,
        tokensUsedToday: newUsed,
        cacheHit: false,
      };
      await this.cache.set(cacheKey, JSON.stringify(payload), 300);
      return payload;
    } finally {
      span.end();
    }
  }
}
```

**Observed Output (scratch-verified):**
```text
 ✓ test_patterns_12_to_15.test.ts (4 tests) 105ms
   ✓ Pattern 13: multi-tenant isolation, cache prefixing, and token quota
```

---

## 7. Python vs TypeScript Differences & Language Bridging
- **ML Thresholds in TS:** In TypeScript backends, `Predictor` calls a Python ML service over HTTP/gRPC or runs an exported ONNX model via `onnxruntime-node` (`v1.31.1`), while `mlThreshold` remains a tenant config value evaluated in the service layer.
- **Atomic Quota Increments:** In production Redis, replace `get` + `set` with `INCRBY` + `EXPIRE` (or a Lua script) to prevent race conditions under concurrent requests (`unverified (requires external service)`).

---

## 8. Failure Modes, Retries & Guardrails

| Failure Mode | Impact | Mitigation / Guardrail |
| :--- | :--- | :--- |
| Cross-tenant cache poisoning | Tenant A sees Tenant B's answer | Prefix every Redis key with `t:{tenant_id}:` and include `cfg.llm_model` |
| Missing `tenant_id` in vector query | Unfiltered global search | Fail closed: require non-empty `tenant_id` in `TenantConfig` and `VectorStore.query()` |
| Noisy-neighbor token exhaustion | One tenant drains LLM budget | Enforce per-tenant `daily_token_quota` returning HTTP `429` |
| Client-spoofed `tenant_id` | Privilege escalation | Extract `tenant_id` from verified JWT/auth header, never from JSON body |

---

## 9. Test Plan & Contract Verification
- **Isolation Tests:** Upsert documents for `acme` and `globex` into `InMemoryVectorStore`; assert `acme` queries never return `globex` `doc_ids`.
- **Quota & Cache Tests:** Assert second identical query returns `cache_hit: true` without consuming extra tokens, and exceeding `daily_token_quota` returns `429`.

---

## 10. Observability, Caching & Cost Control
- **Telemetry:** Tag every span with `tenant.id`, `gen_ai.request.model`, `gen_ai.usage.input_tokens`, and `gen_ai.usage.output_tokens` for per-tenant cost attribution.
- **Caching:** Response caching (`t:{tenant_id}:qa:{model}:{hash}`) avoids duplicate LLM spend on repeated tenant queries.

---

## 11. Interview Questions

<details>
<summary>1. [Intermediate] Why include the model name in the tenant cache key?</summary>

- **Concise Answer:** When a tenant upgrades or downgrades `llm_model` in `TenantConfig`, including `{model}` in `t:{tenant_id}:qa:{model}:{hash}` prevents serving stale responses from the previous model tier.
- **Go Deeper:** Also include a prompt/index version tag if your RAG corpus updates frequently.
- **Common Trap:** Using only `hash(query)` as the cache key, which causes both cross-tenant leaks and stale model outputs.
</details>

<details>
<summary>2. [Advanced] How do you choose between namespace-per-tenant vs metadata-filter isolation in a VectorStore?</summary>

- **Concise Answer:** Use physical namespaces/collections for strict compliance or large tenants (easy deletion, independent HNSW graphs), and metadata filters (`tenant_id`) for thousands of small tenants where per-tenant index overhead is too high.
- **Go Deeper:** Even with metadata filters, enforce `tenant_id` inside the `VectorStore` adapter itself rather than trusting callers to pass it.
- **Common Trap:** Filtering `tenant_id` *after* `top_k` retrieval in application code, which leaks existence and returns fewer than `k` results.
</details>

---

## 12. Further Reading
- [`../../llamaindex/README.md`](../../llamaindex/README.md) — Multi-tenant metadata filtering and index isolation
- [`../../machine-learning/README.md`](../../machine-learning/README.md) — Threshold tuning and ML routing

---

**Navigation:** [Prev: Conversational App with Memory](./12-conversational-app-with-memory.md) | [Module Index](./README.md) | [Next: Human Feedback Loops & ML Retraining](./14-human-feedback-loops-and-ml-retraining.md)
