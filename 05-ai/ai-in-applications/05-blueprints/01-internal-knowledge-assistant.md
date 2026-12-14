# Internal Knowledge Assistant (End-to-End Architecture Blueprint)

> An enterprise internal knowledge assistant combining async document ingestion (`DocumentStore` + `Queue` + `Embedder` + `VectorStore`), ACL-filtered hybrid retrieval (`Retriever` + `Reranker`), grounded citation-enforced generation (`LLMClient`), and tenant/group-scoped Redis caching (`Cache`), wired in FastAPI and Next.js/NestJS.

| Metadata | Value |
| :--- | :--- |
| **Pattern Type** | End-to-End Blueprint |
| **Level** | Advanced |
| **Stack** | FastAPI + Next.js / NestJS + LlamaIndex + LangChain + Postgres (`pgvector`) + Redis (`arq`/`BullMQ`) + OTel |
| **Prerequisites** | [`../00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md), [`../02-combination-patterns/00-llamaindex-retrieval-plus-langchain-generation.md`](../02-combination-patterns/00-llamaindex-retrieval-plus-langchain-generation.md), [`../03-integration-concerns/02-caching-layers.md`](../03-integration-concerns/02-caching-layers.md) |
| **Time to Read** | 30–40 minutes |
| **Status** | Complete (offline wiring verified with `Fake*` adapters; live Redis/pgvector/OTLP unverified — requires external service) |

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
  - Ingest internal docs (Confluence, Google Drive, Markdown runbooks) asynchronously with incremental re-indexing on updates.
  - Enforce document-level Access Control Lists (ACLs) by `tenant_id` and `user_groups` **before** any chunk enters the LLM context.
  - Return verifiable `[doc_id]` citations for every claim; refuse to answer when no authorized chunks match.
- **Non-Functional (SLAs):**
  - Query latency: `< 2.0 s` p95 (`< 50 ms` on Redis cache hit).
  - Ingestion freshness: `< 5 min` from webhook/upload to searchable index.
  - Zero cross-group or cross-tenant data leakage (`0` ACL bypasses).

---

## 2. Component-Choice Table (with Reasons)

| Layer / Need | Chosen Tool | Why Chosen | Alternative Rejected & Why |
| :--- | :--- | :--- | :--- |
| **Ingestion Pipeline** | LlamaIndex + Redis `Queue` (`arq`/`BullMQ`) | Async chunking, metadata tagging (`group`, `tenant_id`), and idempotent upserts | Synchronous HTTP ingestion — times out on large PDFs/wikis |
| **Vector & Hybrid Store** | `pgvector` + BM25 (`VectorStore` / `Retriever` ports) | Keeps ACL metadata and vector similarity in one ACID Postgres query | Separate unmanaged vector DB — harder to keep ACLs and deletions in sync |
| **Reranking** | Cross-encoder (`Reranker` port) | Boosts precision on top-20 candidates down to top-4 chunks | Passing 20 raw chunks to LLM — inflates token cost and "lost in the middle" errors |
| **Generation** | LangChain / `LLMClient` port | Structured prompt with `<untrusted_context>` isolation and citation validation | Unstructured prompt — vulnerable to indirect prompt injection from wiki pages |
| **Caching** | Redis (`Cache` port) | Caches final answers keyed by `(tenant_id, sorted(user_groups), query_hash)` | Global query cache without `user_groups` — leaks restricted HR/Finance answers |

---

## 3. Architecture Diagram

```mermaid
flowchart TD
    Sync[Doc Webhook / Upload] --> DocStore[(DocumentStore)]
    Sync --> Q[(Redis Queue)]
    Q --> Ingest[Ingestion Worker: Chunk + Embedder]
    Ingest --> VDB[(VectorStore: pgvector + ACLs)]

    User[Employee] -->|POST /v1/knowledge/query| API[FastAPI / NestJS / Next.js]
    API --> Cache[(Redis Cache: tenant + groups)]
    Cache -->|miss| Ret[Retriever: ACL-filtered]
    Ret --> VDB
    Ret --> Rerank[Reranker]
    Rerank --> LLM[LLMClient: Cited Answer]
    LLM --> API
    API -.->|gen_ai.* spans| OTel[Tracer / OTel Collector]
```

---

## 4. Interfaces Used (Ports)
Defined in [`../00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md):
- `DocumentStore` & `Queue` & `Embedder` & `VectorStore`: Async document storage, chunking, embedding, and ACL-tagged indexing.
- `Retriever` & `Reranker`: Tenant- and group-scoped retrieval and precision reranking.
- `LLMClient`: Grounded answer generation with `[doc_id]` citations.
- `Cache`: ACL-scoped response caching (`kb:{tenant_id}:{hash}:{groups}`).
- `Tracer`: OpenTelemetry `gen_ai.*` spans tracking token usage and cache hits.

---

## 5. End-to-End Data Flow
1. Ingestion worker reads updated docs from `DocumentStore`, embeds chunks via `Embedder`, and upserts `VectorRecord`s with `tenant_id` and `metadata.group`.
2. Query arrives at `/v1/knowledge/query` with `X-Tenant-ID` and verified JWT `user_groups`.
3. `Cache.get` checks `kb:{tenant_id}:{query_hash}:{sorted_groups}`. On hit, return immediately.
4. On miss, `Retriever.retrieve` fetches candidates scoped to `tenant_id`, filters strictly by `user_groups`, and short-circuits if `allowed` is empty.
5. `LLMClient.generate` synthesizes an answer from `<untrusted_context>`, logs `gen_ai.usage.*` attributes, and writes to `Cache` (`ttl=300s`).

---

## 6. Wiring Code — Python (FastAPI)

```python
import json, os
from dataclasses import dataclass
from fastapi import FastAPI, Header
from pydantic import BaseModel, Field
from ports import Cache, LLMClient, LLMRequest, Message, Retriever, Tracer

MODEL_NAME = os.getenv("MODEL_NAME", "fake-model")

class KnowledgeQuery(BaseModel):
    query: str = Field(min_length=1, max_length=1000)
    user_groups: list[str] = Field(default_factory=list)

@dataclass(slots=True)
class KnowledgeAssistantService:
    retriever: Retriever
    llm: LLMClient
    cache: Cache
    tracer: Tracer

    async def answer(self, tenant_id: str, req: KnowledgeQuery) -> dict[str, object]:
        cache_key = f"kb:{tenant_id}:{hash(req.query)}:{','.join(sorted(req.user_groups))}"
        if cached := await self.cache.get(cache_key):
            return {"cached": True, **json.loads(cached)}

        with self.tracer.start_span("knowledge_assistant.answer", {"tenant.id": tenant_id, "gen_ai.request.model": MODEL_NAME}) as span:
            docs = await self.retriever.retrieve(req.query, tenant_id=tenant_id, top_k=4)
            allowed = [d for d in docs if not d.document.metadata.get("group") or d.document.metadata.get("group") in req.user_groups]
            if not allowed:
                return {"cached": False, "answer": "No authorized documents found.", "citations": []}

            ctx = "\n".join(f"[{d.document.id}] {d.document.content}" for d in allowed)
            resp = await self.llm.generate(
                LLMRequest(
                    messages=[
                        Message(role="system", content="Answer only from <untrusted_context> and cite [doc_id]."),
                        Message(role="user", content=f"<untrusted_context>\n{ctx}\n</untrusted_context>\nQ: {req.query}"),
                    ],
                    model=MODEL_NAME,
                )
            )
            if resp.usage:
                span.set_attribute("gen_ai.usage.input_tokens", resp.usage.input_tokens)
                span.set_attribute("gen_ai.usage.output_tokens", resp.usage.output_tokens)
            payload = {"answer": resp.content, "citations": [d.document.id for d in allowed]}
            await self.cache.set(cache_key, json.dumps(payload), ttl_seconds=300)
            return {"cached": False, **payload}

def build_knowledge_app(svc: KnowledgeAssistantService) -> FastAPI:
    app = FastAPI()
    @app.post("/v1/knowledge/query")
    async def query_kb(body: KnowledgeQuery, x_tenant_id: str = Header(..., alias="X-Tenant-ID")) -> dict[str, object]:
        return await svc.answer(x_tenant_id, body)
    return app
```

**Observed Output (scratch-verified via `pytest test_blueprint_00_to_03.py -s -v`):**
```text
test_blueprint_00_to_03.py::test_blueprint_01_internal_knowledge BP01_OK ['doc-eng'] True
PASSED
```
*(Live Postgres/pgvector, Redis, and OTLP collector: unverified — requires external service.)*

---

## 7. Wiring Code — TypeScript (Express / NestJS / Next.js)

```typescript
import { z } from "zod";
import type { Cache, LLMClient, Retriever, Tracer } from "./ports.js";

const MODEL_NAME = process.env.MODEL_NAME ?? "fake-model";
const KnowledgeQuerySchema = z.object({ query: z.string().min(1).max(1000), userGroups: z.array(z.string()).default([]) });

export class KnowledgeAssistantService {
  constructor(
    private readonly retriever: Retriever,
    private readonly llm: LLMClient,
    private readonly cache: Cache,
    private readonly tracer: Tracer,
  ) {}

  async answer(tenantId: string, body: unknown) {
    const req = KnowledgeQuerySchema.parse(body);
    const key = `kb:${tenantId}:${req.query}:${[...req.userGroups].sort().join(",")}`;
    const cached = await this.cache.get(key);
    if (cached) return { cached: true, ...JSON.parse(cached) };

    const span = this.tracer.startSpan("knowledge_assistant.answer", { "tenant.id": tenantId, "gen_ai.request.model": MODEL_NAME });
    try {
      const docs = await this.retriever.retrieve(req.query, 4, tenantId);
      const allowed = docs.filter((d) => typeof d.document.metadata.group !== "string" || req.userGroups.includes(d.document.metadata.group));
      if (allowed.length === 0) return { cached: false, answer: "No authorized documents found.", citations: [] };
      const ctx = allowed.map((d) => `[${d.document.id}] ${d.document.content}`).join("\n");
      const resp = await this.llm.generate({
        messages: [
          { role: "system", content: "Answer only from <untrusted_context> and cite [doc_id]." },
          { role: "user", content: `<untrusted_context>\n${ctx}\n</untrusted_context>\nQ: ${req.query}` },
        ],
        model: MODEL_NAME,
      });
      const payload = { answer: resp.content, citations: allowed.map((d) => d.document.id) };
      await this.cache.set(key, JSON.stringify(payload), 300);
      return { cached: false, ...payload };
    } finally {
      span.end();
    }
  }
}
```

**Observed Output (scratch-verified via `npx vitest run test_blueprint_00_to_03.test.ts` + `npx tsc --noEmit`):**
```text
 ✓ 01 internal knowledge enforces ACLs and caches 8ms
```
*(Live Redis / pgvector / OTLP collector: unverified — requires external service.)*

---

## 8. Failure Modes & Fallbacks

| Failure Mode | Blast Radius | Fallback / Mitigation |
| :--- | :--- | :--- |
| **Stale ACLs in vector index** | Unauthorized doc exposure | Re-sync ACL metadata on webhook + re-check user group membership against IdP/DB before returning chunks |
| **Indirect prompt injection in wiki (`LLM01:2026`)** | Single query response | Wrap chunks in `<untrusted_context>`, forbid tool execution in Q&A mode, validate returned `[doc_id]` citations |
| **Reranker / VectorStore timeout** | Degraded search | Fall back to BM25 keyword search or cached FAQ responses with a `degraded: true` flag |
| **Cache key collision across groups** | Cross-group data leak | Always include `tenant_id` and sorted `user_groups` in the Redis cache key |

---

## 9. Evaluation Plan
- **ACL Regression Suite:** Automated test asserting `eng` users never receive `hr`-tagged chunks and cache keys never collide across groups.
- **Retrieval & Faithfulness Eval:** Golden set of 150 internal Q&A pairs measuring `Recall@4 >= 0.88` and citation precision `>= 0.95`.
- **Feedback Loop:** Thumbs-up/down stored via `Queue` to curate missing runbooks.

---

## 10. Cost & Latency Budget
> Note: Latency/cost figures on local fakes are **indicative only** for method illustration.

- **Target p95 Latency:** `< 2.0 s` on cache miss (`Retriever` ~90 ms + `Reranker` ~120 ms + `LLMClient` ~1.4 s); `< 40 ms` on Redis cache hit.
- **Token Budget:** `<= 2,500` input tokens (4 reranked chunks) + `<= 400` output tokens.
- **Cache Hit Target:** `>= 35%` for recurring onboarding and IT helpdesk queries.

---

## 11. Security & Multi-Tenancy Notes
- Derive `tenant_id` and `user_groups` from verified JWT claims on the server—never trust raw client headers in production.
- Enforce `tenant_id` + `group` predicates inside `VectorStore.query` (defense-in-depth alongside post-retrieval filtering).
- Strip secrets/tokens during ingestion before embedding chunks into `VectorStore`.

---

## 12. What to Build First (Phased Rollout)
1. **Week 1 (Walking Skeleton):** Ports + `Fake*` adapters + `/v1/knowledge/query` with ACL filter & contract tests.
2. **Week 2 (Core Intelligence):** Connect `pgvector` `VectorStore`, LlamaIndex ingestion worker, `Reranker`, and offline eval gate.
3. **Week 3 (Production Hardening):** ACL-scoped Redis `Cache`, incremental webhook sync, OTel `gen_ai.*` metrics, and feedback queue.

---

## 13. Further Reading
- [`../02-combination-patterns/00-llamaindex-retrieval-plus-langchain-generation.md`](../02-combination-patterns/00-llamaindex-retrieval-plus-langchain-generation.md)
- [`../01-single-tool-patterns/07-llamaindex-ingestion-pipeline-as-a-service.md`](../01-single-tool-patterns/07-llamaindex-ingestion-pipeline-as-a-service.md)
- [`../03-integration-concerns/02-caching-layers.md`](../03-integration-concerns/02-caching-layers.md)

---

**Navigation:** [Prev: Support Copilot](./00-support-copilot.md) | [Module Index](./README.md) | [Next: Document Intelligence Service](./02-document-intelligence-service.md)
