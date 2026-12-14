# Multi-Tenant AI SaaS Backend (End-to-End Architecture Blueprint)

> Production multi-tenant AI SaaS platform combining tenant-isolated RAG, classical ML risk/priority scoring, per-tenant Redis quotas and caching, async usage billing queues, and OTel `gen_ai.*` attribution.

| Metadata | Value |
| :--- | :--- |
| **Pattern Type** | End-to-End Blueprint |
| **Level** | Advanced |
| **Stack** | FastAPI + Express/NestJS + `ml_toolkit` + LlamaIndex + LangChain + Redis (`Cache`/Quotas/`arq`/BullMQ) + Postgres (RLS) + OTel |
| **Prerequisites** | [`00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md), [`02-combination-patterns/13-multi-tenant-ai-backend.md`](../02-combination-patterns/13-multi-tenant-ai-backend.md) |
| **Time to Read** | 30–40 minutes |
| **Status** | Complete (offline-verified with fakes; live Redis/Postgres/OTLP unverified (requires external service)) |

---

## Table of Contents
1. [Requirements & Constraints](#1-requirements--constraints)
2. [Component-Choice Table (with Reasons)](#2-component-choice-table-with-reasons)
3. [Architecture Diagram](#3-architecture-diagram)
4. [Interfaces Used (Ports)](#4-interfaces-used-ports)
5. [End-to-End Data Flow](#5-end-to-end-data-flow)
6. [Wiring Code — Python (FastAPI)](#6-wiring-code--python-fastapi)
7. [Wiring Code — TypeScript (Express / NestJS / Next.js)](#7-wiring-code--typescript-express--nestjs--nextjs)
8. [Failure Modes & Fallbacks](#8-failure-modes--fallbacks)
9. [Evaluation Plan](#9-evaluation-plan)
10. [Cost & Latency Budget](#10-cost--latency-budget)
11. [Security & Multi-Tenancy Notes](#11-security--multi-tenancy-notes)
12. [What to Build First (Phased Rollout)](#12-what-to-build-first-phased-rollout)
13. [Further Reading](#13-further-reading)

---

## 1. Requirements & Constraints
- **Functional:**
  - Isolate all vector retrieval, document storage, and Redis cache keys strictly by `tenant_id`.
  - Enforce per-tenant rate/token quotas (`429 Too Many Requests` when exceeded) before invoking paid LLMs.
  - Run classical ML priority/risk scoring (`Predictor`) alongside tenant-scoped RAG (`Retriever` + `LLMClient`).
  - Emit per-tenant token usage events to an async billing/metering queue (`Queue` port) and OTel spans (`Tracer` port).
- **Non-Functional (SLAs):**
  - Zero cross-tenant data leakage (`0` tolerance).
  - Quota check overhead: `< 5 ms` p95.
  - End-to-end Q&A latency: `< 2.0 s` p95 (cache hit `< 20 ms`).

---

## 2. Component-Choice Table (with Reasons)

| Layer / Need | Chosen Tool | Why Chosen | Alternative Rejected & Why |
| :--- | :--- | :--- | :--- |
| **Web API** | FastAPI (Python) + Express/NestJS (TS) | Middleware/header extraction for `tenant_id` + Pydantic/Zod validation | Unstructured handlers: easy to forget `tenant_id` propagation |
| **Vector & Doc Store** | pgvector (Postgres RLS) + `DocumentStore` | Row-Level Security enforces tenant isolation at the database layer | Single shared index without mandatory filter: high blast radius on bug |
| **ML Scoring** | `ml_toolkit` / ONNX (`Predictor` port) | Fast, shared or per-tenant priority/churn/risk scoring | Calling LLM for numeric risk scores: costly and inconsistent |
| **Cache & Quotas** | Redis (`Cache` + atomic `INCR` / token bucket) | Shared state across horizontally scaled API pods | In-memory `dict`/`Map`: breaks per-tenant quota accuracy across replicas |
| **Billing / Metering** | Redis Queue (`arq` / BullMQ) | Decouples token accounting from user-facing latency | Synchronous Postgres `INSERT` per request: slows down response path |

---

## 3. Architecture Diagram

```mermaid
flowchart TD
    Client[Tenant Client] --> Gateway[Auth / Tenant Context]
    Gateway --> Quota{Redis Quota Check}
    Quota -->|Exceeded| R429[HTTP 429]
    Quota -->|Allowed| Cache[(Redis Cache: v1:tenant:qa)]
    Cache -->|Miss| ML[Predictor Port: Risk Score]
    Cache -->|Miss| Ret[Retriever Port: tenant_id filter]
    ML --> LLM[LLMClient Port: Grounded Answer]
    Ret --> LLM
    LLM --> Queue[(Redis Queue: billing-usage)]
    LLM -.-> OTel[Tracer Port: tenant.id + gen_ai.*]
```

---

## 4. Interfaces Used (Ports)
Defined in [`00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md):
- `Retriever` & `VectorStore`: Mandatory `tenant_id` parameter on `retrieve` / `query`.
- `Predictor`: Computes tenant request risk/priority score.
- `LLMClient`: Generates grounded answers strictly from `<tenant_context>`.
- `Cache`: Tenant-prefixed keys (`v1:{tenant_id}:qa:{question}`).
- `Queue`: Enqueues `billing-usage` jobs with `tenant_id` and token counts.
- `Tracer`: Attaches `tenant.id` and `gen_ai.usage.*` to every span.

---

## 5. End-to-End Data Flow
1. Request enters with authenticated `X-Tenant-Id` (derived from JWT/API key in production).
2. `TenantQuotaLimiter` checks per-tenant request/token budget; returns `429` if exhausted.
3. Service checks Redis `Cache` (`v1:{tenant_id}:qa:{question}`).
4. On miss, `Predictor.predict` scores priority/risk and `Retriever.retrieve(..., tenant_id=...)` fetches only that tenant's chunks.
5. `LLMClient.generate` answers using `<tenant_context>` delimiters; `Tracer` records `input_tokens` and `output_tokens`.
6. Response is cached and a `billing-usage` job is enqueued with `idempotency_key`.

---

## 6. Wiring Code — Python (FastAPI)
> Full port/fake definitions live in [`00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md).

```python
import json, os
from fastapi import FastAPI, Header, HTTPException
from pydantic import BaseModel, Field
from ports import Cache, LLMClient, LLMRequest, Message, PredictionInput, Predictor, Queue, Retriever, Tracer

MODEL_NAME = os.getenv("MODEL_NAME", "fake-saas-llm")

class QueryRequest(BaseModel):
    question: str = Field(min_length=1, max_length=500)
    priority_score_features: dict[str, float] = Field(default_factory=dict)

class TenantQuotaLimiter:
    def __init__(self, max_requests: int = 5) -> None:
        self._max, self._counts = max_requests, {}

    def check_and_increment(self, tenant_id: str) -> None:
        if (used := self._counts.get(tenant_id, 0)) >= self._max:
            raise HTTPException(status_code=429, detail=f"Quota exceeded for {tenant_id}")
        self._counts[tenant_id] = used + 1

def build_saas_app(
    retriever: Retriever, predictor: Predictor, llm: LLMClient,
    cache: Cache, queue: Queue, tracer: Tracer, quotas: TenantQuotaLimiter,
) -> FastAPI:
    app = FastAPI(title="Multi-Tenant AI SaaS Backend")

    @app.post("/v1/query")
    async def tenant_query(body: QueryRequest, x_tenant_id: str = Header(..., alias="X-Tenant-Id")):
        quotas.check_and_increment(x_tenant_id)
        with tracer.start_span("saas.query", {"tenant.id": x_tenant_id}) as span:
            key = f"v1:{x_tenant_id}:qa:{body.question}"
            if (cached := await cache.get(key)) is not None:
                return json.loads(cached)

            risk = await predictor.predict(PredictionInput(
                features={"score_a": body.priority_score_features.get("urgency", 0.2), "score_b": 0.1}
            ))
            docs = await retriever.retrieve(body.question, top_k=2, tenant_id=x_tenant_id)
            ctx = "\n".join(f"- [{d.document.id}] {d.document.content}" for d in docs)
            llm_resp = await llm.generate(LLMRequest(
                model=MODEL_NAME,
                messages=[
                    Message(role="system", content="Answer strictly from <tenant_context>. Never leak other tenants."),
                    Message(role="user", content=f"Q: {body.question}\n<tenant_context>\n{ctx}\n</tenant_context>"),
                ],
                temperature=0.0,
            ))
            span.set_attribute("gen_ai.usage.input_tokens", llm_resp.usage.input_tokens)
            span.set_attribute("gen_ai.usage.output_tokens", llm_resp.usage.output_tokens)

            result = {
                "tenant_id": x_tenant_id, "answer": llm_resp.content,
                "doc_ids": [d.document.id for d in docs], "risk_score": round(risk.probability, 4),
            }
            await cache.set(key, json.dumps(result), ttl_seconds=120)
            await queue.enqueue(
                "billing-usage",
                {"tenant_id": x_tenant_id, "tokens": llm_resp.usage.input_tokens + llm_resp.usage.output_tokens},
                idempotency_key=f"{x_tenant_id}:{body.question}",
            )
            return result

    return app
```

**Observed Output (scratch-verified via `TestClient` + fakes):**
```text
acme_docs: ['doc-a1'] beta_docs: ['doc-b1']
quota_429_status: 429
```

---

## 7. Wiring Code — TypeScript (Express / NestJS / Next.js)
> In production NestJS/Express, replace the in-memory `TenantQuotaLimiter` with a Redis Lua sliding-window / token-bucket limiter (`rate-limiting-quotas-and-cost-control.md`).

```typescript
import express from "express";
import { z } from "zod";
import type { Cache, LLMClient, Predictor, Queue, Retriever, Tracer } from "./ports.js";

const MODEL_NAME = process.env.MODEL_NAME ?? "fake-saas-llm";
const QuerySchema = z.object({
  question: z.string().min(1).max(500),
  priorityFeatures: z.record(z.string(), z.number()).default({}),
});

class TenantQuotaLimiter {
  private readonly counts = new Map<string, number>();
  constructor(private readonly maxRequests: number) {}
  allow(tenantId: string): boolean {
    const used = this.counts.get(tenantId) ?? 0;
    if (used >= this.maxRequests) return false;
    this.counts.set(tenantId, used + 1);
    return true;
  }
}

export function buildSaasApp(deps: {
  retriever: Retriever; predictor: Predictor; llm: LLMClient;
  cache: Cache; queue: Queue; tracer: Tracer; quotas: TenantQuotaLimiter;
}): express.Express {
  const app = express();
  app.use(express.json());

  app.post("/v1/query", async (req, res) => {
    const tenantId = req.header("x-tenant-id");
    if (!tenantId) return res.status(400).json({ error: "Missing X-Tenant-Id" });
    if (!deps.quotas.allow(tenantId)) return res.status(429).json({ error: `Quota exceeded for ${tenantId}` });

    const parsed = QuerySchema.safeParse(req.body);
    if (!parsed.success) return res.status(400).json({ error: parsed.error.flatten() });
    const { question, priorityFeatures } = parsed.data;
    const span = deps.tracer.startSpan("saas.query", { "tenant.id": tenantId });

    try {
      const key = `v1:${tenantId}:qa:${question}`;
      const cached = await deps.cache.get(key);
      if (cached !== null) return res.json(JSON.parse(cached));

      const risk = await deps.predictor.predict({ features: { score_a: priorityFeatures.urgency ?? 0.2, score_b: 0.1 } });
      const docs = await deps.retriever.retrieve(question, 2, tenantId);
      const ctx = docs.map((d) => `- [${d.document.id}] ${d.document.content}`).join("\n");
      const llmResp = await deps.llm.generate({
        model: MODEL_NAME,
        messages: [
          { role: "system", content: "Answer strictly from <tenant_context>. Never leak other tenants." },
          { role: "user", content: `Q: ${question}\n<tenant_context>\n${ctx}\n</tenant_context>` },
        ],
        temperature: 0,
      });
      span.setAttribute("gen_ai.usage.input_tokens", llmResp.usage.inputTokens);
      span.setAttribute("gen_ai.usage.output_tokens", llmResp.usage.outputTokens);

      const result = {
        tenantId, answer: llmResp.content,
        docIds: docs.map((d) => d.document.id), riskScore: Math.round(risk.probability * 1e4) / 1e4,
      };
      await deps.cache.set(key, JSON.stringify(result), 120);
      await deps.queue.enqueue("billing-usage", { tenantId, tokens: llmResp.usage.inputTokens + llmResp.usage.outputTokens },
        { idempotencyKey: `${tenantId}:${question}` });
      return res.json(result);
    } finally { span.end(); }
  });

  return app;
}
```

**Observed Output (scratch-verified via `vitest` + `supertest` + `tsc --noEmit`):**
```text
 ✓ blueprint_06_multi_tenant_saas.test.ts (1 test) 86ms
EXIT:0
TSC:0
```

---

## 8. Failure Modes & Fallbacks

| Failure Mode | Blast Radius | Fallback / Mitigation |
| :--- | :--- | :--- |
| **Cross-tenant cache or vector leak** | Critical security breach | Mandatory `tenant_id` in `Retriever`, Postgres RLS, and `v1:{tenant_id}:...` cache keys |
| **Noisy-neighbor tenant spike** | Exhausts shared LLM RPM/TPM | Per-tenant Redis quota limiter returns `429` before LLM call |
| **Redis outage** | Cache miss + quota bypass | Fail-closed or fall back to local in-memory rate cap + direct DB retrieval |
| **Billing queue lag** | Delayed usage dashboard | `idempotency_key` prevents double-billing on worker retries |

---

## 9. Evaluation Plan
- **Cross-Tenant Isolation Tests:** Automated CI tests querying identical questions across `acme` and `beta` asserting zero document/cache overlap.
- **Quota & Cost Gate:** Assert `429` enforcement after `N` requests and verify `billing-usage` jobs sum to exact `gen_ai.usage.*` token counts.
- **Groundedness Eval:** Offline RAGAS / faithfulness check on multi-tenant golden Q&A pairs.

---

## 10. Cost & Latency Budget
> Note: Latency/cost figures on local fakes are **indicative only** for method illustration.

| Stage | Target p95 Latency | Budget / Quota | Notes |
| :--- | :--- | :--- | :--- |
| **Quota + Cache Check** | `< 10 ms` | Redis `INCR` + `GET` | Short-circuits repeated tenant FAQs |
| **Tenant Retrieval + ML** | `< 60 ms` | Top-4 chunks | Postgres RLS + HNSW index |
| **LLM Generation** | `< 1.6 s` | Tiered per-tenant TPM cap | Attributed via `gen_ai.usage.*` |

---

## 11. Security & Multi-Tenancy Notes
- **Tenant Derivation:** Never trust raw `X-Tenant-Id` from public clients; extract `tenant_id` from verified JWT claims at the API gateway.
- **OWASP `LLM01:2026` (Prompt Injection):** Wrap tenant documents in `<tenant_context>` and enforce strict system instructions.
- **OWASP `LLM03:2026` (Excessive Agency):** Read-only `Retriever` port; any write tools require scoped per-tenant OAuth tokens.

---

## 12. What to Build First (Phased Rollout)
1. **Week 1 (Walking Skeleton):** FastAPI/Express `/v1/query` + `FakeRetriever` + `InMemoryCache` + `TenantQuotaLimiter` + isolation tests.
2. **Week 2 (Core Intelligence):** Wire pgvector with Postgres RLS, real `Embedder` + `LLMClient`, and golden Q&A eval.
3. **Week 3 (Production Hardening):** Enable Redis quotas/cache + `arq`/BullMQ billing workers (unverified here; requires external Redis/Postgres) and OTel `gen_ai.*` dashboards.

---

## 13. Further Reading
- [`../03-integration-concerns/04-rate-limiting-quotas-and-cost-control.md`](../03-integration-concerns/04-rate-limiting-quotas-and-cost-control.md) — Redis token buckets & per-tenant budgets
- [`../03-integration-concerns/05-observability.md`](../03-integration-concerns/05-observability.md) — OTel `gen_ai.*` spans & cost attribution
- [`../03-integration-concerns/09-security.md`](../03-integration-concerns/09-security.md) — OWASP `LLM01:2026` & `LLM03:2026` controls
- [`../../langchain/README.md`](../../langchain/README.md) & [`../../llamaindex/README.md`](../../llamaindex/README.md)

---

**Navigation:** [Prev: Recommendation Assistant](./05-recommendation-assistant.md) | [Module Index](./README.md) | [Next: Decision Records & Anti-Patterns](../06-decision-records-and-anti-patterns/README.md)
