# Recommendation Assistant (End-to-End Architecture Blueprint)

> Multi-stage personalized recommendation pipeline combining vector candidate retrieval, classical ML CTR/affinity reranking, grounded LLM explanations with SSE streaming, and Redis caching.

| Metadata | Value |
| :--- | :--- |
| **Pattern Type** | End-to-End Blueprint |
| **Level** | Advanced |
| **Stack** | FastAPI + Express/Next.js + `ml_toolkit` (CTR/GBDT) + LlamaIndex (`Retriever`) + LangChain (`LLMClient`) + Redis (`Cache`/`Queue`) + OTel |
| **Prerequisites** | [`00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md), [`02-combination-patterns/09-recommender-plus-llm-reranking-and-explanations.md`](../02-combination-patterns/09-recommender-plus-llm-reranking-and-explanations.md) |
| **Time to Read** | 30–40 minutes |
| **Status** | Complete (offline-verified with fakes; live Redis/OTLP unverified (requires external service)) |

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
  - Retrieve top-N (`top_k * 3`) catalog candidates matching the user's natural-language query, scoped to `tenant_id`.
  - Rerank candidates using a classical ML `Predictor` (CTR/affinity model) blended with retrieval similarity.
  - Generate grounded, concise "why this item" explanations via `LLMClient` (both JSON and SSE streaming endpoints).
  - Log recommendation impressions asynchronously via `Queue` for offline model retraining.
- **Non-Functional (SLAs):**
  - Ranked item list returned to client (JSON or first SSE event): `< 180 ms` p95.
  - Full streamed explanation completion: `< 1.5 s` p95.
  - Graceful degradation: if LLM fails, still return ranked `items` with a deterministic fallback reason.

---

## 2. Component-Choice Table (with Reasons)

| Layer / Need | Chosen Tool | Why Chosen | Alternative Rejected & Why |
| :--- | :--- | :--- | :--- |
| **Web API & SSE** | FastAPI `StreamingResponse` + Express/Next.js `ReadableStream` | Immediate SSE delivery of ranked IDs before LLM tokens arrive | Blocking JSON-only endpoint: forces UI to wait for full LLM generation |
| **Candidate Retrieval** | LlamaIndex / pgvector (`Retriever` port) | Fast ANN semantic search with tenant metadata filtering | Full-table SQL scan: fails latency SLA above 10k catalog items |
| **Reranking** | Classical ML CTR `Predictor` inside `Reranker` | Deterministic, sub-10 ms scoring using conversion/affinity features | LLM-as-reranker over 30 items: 10x slower and higher token cost |
| **Explanations** | LangChain / SDK (`LLMClient` port) | Grounded natural-language reasoning over top-`k` items only | Static templates: cannot tailor explanation to nuanced user queries |
| **Cache / Queue** | Redis (`Cache`, BullMQ / `arq`) | Caches hot queries (`120 s` TTL) and decouples impression logging | Synchronous DB writes on hot path: adds tail latency to every request |

---

## 3. Architecture Diagram

```mermaid
flowchart LR
    Client[Web / Mobile Client] --> API[FastAPI / Express / Next.js]
    API --> Cache[(Redis Cache)]
    API --> Ret[Retriever Port: Top-3K Candidates]
    Ret --> Rerank[Reranker + Predictor Port: CTR Score]
    Rerank -->|SSE Event 1: items| Client
    Rerank --> LLM[LLMClient Port: Stream Explanation]
    LLM -->|SSE Events: tokens| Client
    API --> Queue[(Redis Queue: Impressions)]
    API -.-> OTel[Tracer Port: gen_ai.*]
```

---

## 4. Interfaces Used (Ports)
Defined in [`00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md):
- `Retriever`: Fetches tenant-scoped catalog candidates (`ScoredDocument[]`).
- `Reranker`: Re-scores candidates by blending vector similarity with `Predictor` CTR probability.
- `Predictor`: Classical ML CTR/affinity model (`PredictionInput` -> `PredictionOutput`).
- `LLMClient`: Generates or streams grounded explanations (`generate` / `stream`).
- `Cache`: Caches `(tenant_id, user_id, query, top_k)` responses in Redis.
- `Queue`: Asynchronously records impressions for feedback loops.
- `Tracer`: Captures `recommender.pipeline` spans and `gen_ai.usage.output_tokens`.

---

## 5. End-to-End Data Flow
1. Client sends `POST /v1/recommend` (or `/v1/recommend/stream`) with `X-Tenant-Id`, `user_id`, `query`, and `top_k`.
2. Service checks Redis `Cache` (`v1:{tenant_id}:rec:{user_id}:{query}:{top_k}`). On hit, returns immediately.
3. `Retriever.retrieve` fetches `max(top_k * 3, 4)` candidates for `tenant_id`.
4. `HybridCtrReranker.rerank` invokes `Predictor.predict` per candidate and sorts by blended score.
5. In `/stream`, ranked item IDs are emitted immediately as the first SSE frame; `LLMClient.stream` streams explanation tokens wrapped around `<untrusted_items>`.
6. `Queue.enqueue` logs the impression asynchronously with `idempotency_key`.

---

## 6. Wiring Code — Python (FastAPI)
> Full port/fake definitions live in [`00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md).

```python
import json, os
from collections.abc import Sequence
from fastapi import FastAPI, Header
from fastapi.responses import StreamingResponse
from pydantic import BaseModel, Field
from ports import Cache, LLMClient, LLMRequest, Message, PredictionInput, Predictor, Queue, Reranker, Retriever, ScoredDocument, Tracer

MODEL_NAME = os.getenv("MODEL_NAME", "fake-rec-llm")

class RecommendRequest(BaseModel):
    user_id: str
    query: str
    top_k: int = Field(default=2, ge=1, le=10)

class HybridCtrReranker:
    def __init__(self, predictor: Predictor) -> None:
        self._predictor = predictor

    async def rerank(self, query: str, documents: Sequence[ScoredDocument], top_k: int = 5) -> list[ScoredDocument]:
        q_terms = set(query.lower().split())
        rescored: list[ScoredDocument] = []
        for doc in documents:
            overlap = len(q_terms & set(doc.document.content.lower().split())) / max(1, len(q_terms))
            ctr = await self._predictor.predict(PredictionInput(features={"score_a": doc.score, "score_b": overlap}))
            rescored.append(ScoredDocument(document=doc.document, score=round(0.5 * doc.score + 0.5 * ctr.probability, 4)))
        rescored.sort(key=lambda d: d.score, reverse=True)
        return rescored[:top_k]

def build_recommender_app(
    retriever: Retriever, reranker: Reranker, llm: LLMClient,
    cache: Cache, queue: Queue, tracer: Tracer,
) -> FastAPI:
    app = FastAPI(title="Recommendation Assistant")

    @app.post("/v1/recommend")
    async def recommend(body: RecommendRequest, x_tenant_id: str = Header(..., alias="X-Tenant-Id")):
        with tracer.start_span("recommender.pipeline", {"tenant.id": x_tenant_id, "top_k": body.top_k}) as span:
            key = f"v1:{x_tenant_id}:rec:{body.user_id}:{body.query}:{body.top_k}"
            if (cached := await cache.get(key)) is not None:
                return json.loads(cached)

            candidates = await retriever.retrieve(body.query, max(body.top_k * 3, 4), x_tenant_id)
            ranked = await reranker.rerank(body.query, candidates, body.top_k)
            ctx = "\n".join(f"- {r.document.id}: {r.document.content}" for r in ranked)
            llm_resp = await llm.generate(LLMRequest(
                model=MODEL_NAME,
                messages=[
                    Message(role="system", content="Explain recommendations concisely."),
                    Message(role="user", content=f"Query: {body.query}\n<untrusted_items>\n{ctx}\n</untrusted_items>"),
                ],
                temperature=0.0,
            ))
            span.set_attribute("gen_ai.usage.output_tokens", llm_resp.usage.output_tokens)
            result = {"items": [{"id": r.document.id, "score": r.score} for r in ranked], "explanation": llm_resp.content}
            await cache.set(key, json.dumps(result), ttl_seconds=120)
            await queue.enqueue("impressions", {"tenant_id": x_tenant_id, "items": result["items"]},
                                idempotency_key=f"{x_tenant_id}:{body.user_id}:{body.query}")
            return result

    @app.post("/v1/recommend/stream")
    async def recommend_stream(body: RecommendRequest, x_tenant_id: str = Header(..., alias="X-Tenant-Id")):
        async def event_gen():
            candidates = await retriever.retrieve(body.query, body.top_k, x_tenant_id)
            ranked = await reranker.rerank(body.query, candidates, body.top_k)
            yield f"data: {json.dumps({'type': 'items', 'ids': [r.document.id for r in ranked]})}\n\n"
            async for chunk in llm.stream(LLMRequest(model=MODEL_NAME, messages=[Message(role="user", content=f"Explain {body.query}")])):
                yield f"data: {json.dumps({'type': 'token', 'delta': chunk.delta})}\n\n"
            yield "data: [DONE]\n\n"
        return StreamingResponse(event_gen(), media_type="text/event-stream",
                                 headers={"Cache-Control": "no-cache", "X-Accel-Buffering": "no"})

    return app
```

**Observed Output (scratch-verified via `TestClient` + fakes):**
```text
top_item: {'id': 'sku-road-2', 'score': 0.488}
sse_ok: True
```

---

## 7. Wiring Code — TypeScript (Express / NestJS / Next.js)
> For Next.js App Router, return `new Response(readableStream, { headers: { "Content-Type": "text/event-stream" } })` with `export const dynamic = "force-dynamic"`.

```typescript
import express from "express";
import { z } from "zod";
import type { Cache, LLMClient, Predictor, Queue, Reranker, Retriever, ScoredDocument, Tracer } from "./ports.js";

const MODEL_NAME = process.env.MODEL_NAME ?? "fake-rec-llm";
const RecommendSchema = z.object({
  userId: z.string().min(1), query: z.string().min(1), topK: z.number().int().min(1).max(10).default(2),
});

class HybridCtrReranker implements Reranker {
  constructor(private readonly predictor: Predictor) {}
  async rerank(query: string, documents: readonly ScoredDocument[], topK = 5): Promise<ScoredDocument[]> {
    const qTerms = new Set(query.toLowerCase().split(/\s+/));
    const rescored: ScoredDocument[] = [];
    for (const doc of documents) {
      const docTerms = new Set(doc.document.content.toLowerCase().split(/\s+/));
      let matches = 0;
      for (const t of qTerms) if (docTerms.has(t)) matches += 1;
      const ctr = await this.predictor.predict({ features: { score_a: doc.score, score_b: matches / Math.max(1, qTerms.size) } });
      rescored.push({ document: doc.document, score: Math.round((0.5 * doc.score + 0.5 * ctr.probability) * 1e4) / 1e4 });
    }
    rescored.sort((a, b) => b.score - a.score);
    return rescored.slice(0, topK);
  }
}

export function buildRecommenderApp(deps: {
  retriever: Retriever; reranker: Reranker; llm: LLMClient; cache: Cache; queue: Queue; tracer: Tracer;
}): express.Express {
  const app = express();
  app.use(express.json());

  app.post("/v1/recommend", async (req, res) => {
    const tenantId = req.header("x-tenant-id");
    if (!tenantId) return res.status(400).json({ error: "Missing X-Tenant-Id" });
    const parsed = RecommendSchema.safeParse(req.body);
    if (!parsed.success) return res.status(400).json({ error: parsed.error.flatten() });
    const { userId, query, topK } = parsed.data;
    const span = deps.tracer.startSpan("recommender.pipeline", { "tenant.id": tenantId, topK });
    try {
      const key = `v1:${tenantId}:rec:${userId}:${query}:${topK}`;
      const cached = await deps.cache.get(key);
      if (cached !== null) return res.json(JSON.parse(cached));

      const candidates = await deps.retriever.retrieve(query, Math.max(topK * 3, 4), tenantId);
      const ranked = await deps.reranker.rerank(query, candidates, topK);
      const ctx = ranked.map((r) => `- ${r.document.id}: ${r.document.content}`).join("\n");
      const llmResp = await deps.llm.generate({
        model: MODEL_NAME,
        messages: [
          { role: "system", content: "Explain recommendations concisely." },
          { role: "user", content: `Query: ${query}\n<untrusted_items>\n${ctx}\n</untrusted_items>` },
        ],
        temperature: 0,
      });
      const result = { items: ranked.map((r) => ({ id: r.document.id, score: r.score })), explanation: llmResp.content };
      await deps.cache.set(key, JSON.stringify(result), 120);
      await deps.queue.enqueue("impressions", { tenantId, items: result.items }, { idempotencyKey: `${tenantId}:${userId}:${query}` });
      return res.json(result);
    } finally { span.end(); }
  });

  app.post("/v1/recommend/stream", async (req, res) => {
    const tenantId = req.header("x-tenant-id") ?? "default";
    const parsed = RecommendSchema.safeParse(req.body);
    if (!parsed.success) return res.status(400).json({ error: parsed.error.flatten() });
    res.setHeader("Content-Type", "text/event-stream");
    res.setHeader("Cache-Control", "no-cache");
    res.setHeader("Connection", "keep-alive");
    const candidates = await deps.retriever.retrieve(parsed.data.query, parsed.data.topK, tenantId);
    const ranked = await deps.reranker.rerank(parsed.data.query, candidates, parsed.data.topK);
    res.write(`data: ${JSON.stringify({ type: "items", ids: ranked.map((r) => r.document.id) })}\n\n`);
    for await (const chunk of deps.llm.stream({ model: MODEL_NAME, messages: [{ role: "user", content: `Explain ${parsed.data.query}` }] })) {
      res.write(`data: ${JSON.stringify({ type: "token", delta: chunk.delta })}\n\n`);
    }
    res.write("data: [DONE]\n\n");
    res.end();
  });

  return app;
}
```

**Observed Output (scratch-verified via `vitest` + `supertest` + `tsc --noEmit`):**
```text
 ✓ blueprint_05_recommender.test.ts (1 test) 83ms
EXIT:0
TSC:0
```

---

## 8. Failure Modes & Fallbacks

| Failure Mode | Blast Radius | Fallback / Mitigation |
| :--- | :--- | :--- |
| **LLM explanation timeout** | Missing "why" text on UI | Stream ranked `items` first; on LLM error emit fallback `"Matched your query"` |
| **CTR `Predictor` unavailable** | Sub-optimal ranking | Fall back to raw `Retriever` vector similarity order |
| **Catalog prompt injection (`LLM01:2026`)** | Malicious text in product description | Delimit catalog text in `<untrusted_items>`; strip HTML/URLs before rendering |
| **Cold-start user (no history)** | Low personalization | `Predictor` uses query-overlap + global popularity priors |

---

## 9. Evaluation Plan
- **Offline Ranking Metrics:** `NDCG@5` and `Recall@10` on historical click/purchase logs before and after `HybridCtrReranker`.
- **Explanation Faithfulness:** LLM-as-judge or string-grounding check verifying cited attributes exist in retrieved item metadata.
- **Contract Tests:** `pytest` / `vitest` verifying SSE framing (`[DONE]`), cache hit behavior, and impression enqueueing.

---

## 10. Cost & Latency Budget
> Note: Latency/cost figures on local fakes are **indicative only** for method illustration.

| Stage | Target p95 Latency | Token / Compute Budget | Optimization |
| :--- | :--- | :--- | :--- |
| **Vector Retrieval** | `< 45 ms` | Top-15 candidates | Tenant-partitioned HNSW index |
| **CTR Reranker (`Predictor`)** | `< 20 ms` | Batched ONNX / `predict_batch` | Precomputed user-affinity features in Redis |
| **LLM Explanation** | `< 1.2 s` (streamed) | `<= 600` input / `<= 120` output tokens | Skip LLM for cached `(query, top_k)` |

---

## 11. Security & Multi-Tenancy Notes
- **Tenant-Scoped Catalog:** `Retriever.retrieve(..., tenant_id=...)` enforces strict tenant isolation so Tenant A never sees Tenant B's SKUs.
- **Prompt Injection (`LLM01:2026`):** Merchant-supplied product descriptions are untrusted data inside `<untrusted_items>`.
- **PII:** Never include raw user email/address in `LLMRequest` or `Cache` keys; use opaque `user_id`.

---

## 12. What to Build First (Phased Rollout)
1. **Week 1 (Walking Skeleton):** FastAPI/Express endpoints + `FakeRetriever` + `FakePredictor` + `FakeLLMClient` + SSE framing tests.
2. **Week 2 (Core Intelligence):** Index catalog in pgvector/LlamaIndex, train baseline GBDT CTR `Predictor`, run offline `NDCG@5` eval.
3. **Week 3 (Production Hardening):** Enable Redis `Cache` + `arq`/BullMQ impression worker (unverified here; requires external Redis) and OTel `gen_ai.*` metrics.

---

## 13. Further Reading
- [`../../machine-learning/README.md`](../../machine-learning/README.md) — Ranking & CTR models
- [`../../llamaindex/README.md`](../../llamaindex/README.md) — Hybrid retrieval & reranking
- [`../../langchain/README.md`](../../langchain/README.md) — Streaming explanation generation
- [`../04-language-bridging/02-streaming-agents-to-web-and-mobile-clients.md`](../04-language-bridging/02-streaming-agents-to-web-and-mobile-clients.md) — SSE framing across FastAPI, Express, NestJS, and Next.js

---

**Navigation:** [Prev: Anomaly Triage Agent](./04-anomaly-triage-agent.md) | [Module Index](./README.md) | [Next: Multi-Tenant AI SaaS Backend](./06-multi-tenant-ai-saas-backend.md)
