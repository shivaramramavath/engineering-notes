# Serving LlamaIndex in Production (Dual-Language Framework Note)

> Serving LlamaIndex RAG and Workflows behind a typed Python FastAPI service and a TypeScript (Express / NestJS / Next.js) API gateway using shared request/response contracts and streaming.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LlamaIndex |
| **Level** | Intermediate |
| **Prerequisites** | [`00-setup/03-setup-python.md`](../00-setup/03-setup-python.md), [`00-setup/04-setup-typescript.md`](../00-setup/04-setup-typescript.md), [`00-setup/01-python-vs-typescript-feature-parity-table.md`](../00-setup/01-python-vs-typescript-feature-parity-table.md) |
| **Time to Read** | 25–30 minutes |
| **Status** | Complete (core handler & Zod/Pydantic contracts verified offline; live FastAPI/Express HTTP server unverified without external server runtime) |
| **Python Baseline** | `llama-index-core >= 0.14.26`, `pydantic >= 2.x`, Python 3.12+ |
| **TypeScript Baseline** | `llamaindex ^0.12.1`, `zod ^4.x`, Node 22+ LTS, TS 5.x+ |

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
- **What It Is:** Separating **API edge concerns** (authentication, rate limiting, BFF aggregation, SSE forwarding) in TypeScript (Express / NestJS / Next.js) from **RAG & Workflow execution** in a Python FastAPI service.
- **Why It Exists:**
  1. **Honest TS Parity:** `LlamaIndexTS` (`llamaindex@0.12.x`) is archived upstream and lacks `PropertyGraphIndex`, `BM25Retriever`, `AgentWorkflow`, and advanced evaluators.
  2. **Async Non-Blocking I/O:** Calling `engine.aquery()` / `workflow.run()` inside FastAPI `async def` handlers keeps event loops responsive under concurrent LLM calls.
  3. **Typed Contracts:** Pydantic v2 (Python) and Zod (TypeScript) enforce identical request/response schemas across the HTTP boundary.
- **Related Sibling Notes:**
  - Python FastAPI: [`../../../03-backend/fastapi/README.md`](../../../03-backend/fastapi/README.md) and [`../../../03-backend/fastapi/16-ai-and-ml-serving/README.md`](../../../03-backend/fastapi/16-ai-and-ml-serving/README.md)
  - TypeScript Edge: [`../../../03-backend/nodejs/README.md`](../../../03-backend/nodejs/README.md), [`../../../03-backend/nestjs/README.md`](../../../03-backend/nestjs/README.md), and [`../../../02-frontend/nextjs/README.md`](../../../02-frontend/nextjs/README.md)

---

## 2. Architecture & Flow

```mermaid
sequenceDiagram
    participant Client as Browser / Mobile
    participant TS as TS Gateway (Next.js / NestJS / Express)
    participant Py as Python FastAPI RAG Service
    participant LI as LlamaIndex Index / Workflow
    participant LLM as LLM Provider

    Client->>TS: POST /api/rag/query (JWT + JSON)
    TS->>TS: Verify JWT + Zod validate QueryRequest
    TS->>Py: POST /v1/query (X-Tenant-Id + validated payload)
    Py->>LI: await engine.aquery(question, filters)
    LI->>LLM: Async completion / stream
    LLM-->>LI: Tokens + source nodes
    LI-->>Py: QueryResponse (Pydantic)
    Py-->>TS: JSON / SSE stream
    TS-->>Client: Typed response
```

---

## 3. Python Implementation
> **Setup:** Uses `Settings`, `MockLLM`, and `MockEmbedding` from [`00-setup/03-setup-python.md`](../00-setup/03-setup-python.md). In production, wire `RagService` into FastAPI's `lifespan` dependency container (see [`../../../03-backend/fastapi/16-ai-and-ml-serving/README.md`](../../../03-backend/fastapi/16-ai-and-ml-serving/README.md)).

```python
import asyncio
from pydantic import BaseModel, Field

from llama_index.core import Document, Settings, VectorStoreIndex
from llama_index.core.embeddings import MockEmbedding
from llama_index.core.llms import MockLLM
from llama_index.core.vector_stores import MetadataFilter, MetadataFilters

Settings.llm = MockLLM(max_tokens=64)
Settings.embed_model = MockEmbedding(embed_dim=8)


class QueryRequest(BaseModel):
    tenant_id: str = Field(min_length=1)
    question: str = Field(min_length=1, max_length=500)
    top_k: int = Field(default=3, ge=1, le=10)


class Citation(BaseModel):
    doc_id: str
    score: float


class QueryResponse(BaseModel):
    answer: str
    citations: list[Citation]


class RagService:
    def __init__(self, index: VectorStoreIndex) -> None:
        self._index = index

    async def query(self, req: QueryRequest) -> QueryResponse:
        filters = MetadataFilters(
            filters=[MetadataFilter(key="tenant_id", value=req.tenant_id)]
        )
        engine = self._index.as_query_engine(
            similarity_top_k=req.top_k, filters=filters
        )
        res = await engine.aquery(req.question)
        citations = [
            Citation(
                doc_id=n.node.ref_doc_id or n.node.node_id,
                score=round(float(n.score or 0.0), 4),
            )
            for n in res.source_nodes
        ]
        return QueryResponse(answer=str(res)[:80], citations=citations)


async def main() -> None:
    docs = [
        Document(
            text="Runbook: restart worker with SIGTERM.",
            doc_id="runbook-1",
            metadata={"tenant_id": "acme"},
        )
    ]
    service = RagService(VectorStoreIndex.from_documents(docs))
    resp = await service.query(
        QueryRequest(tenant_id="acme", question="How do I restart worker?")
    )
    print(resp.model_dump_json())


asyncio.run(main())
```

**Observed Output (Python, scratch-verified):**
```text
{"answer":"text text text text text text text text text text text text text text text text ","citations":[{"doc_id":"runbook-1","score":1.0}]}
```
*(FastAPI HTTP route binding `/v1/query` unverified: requires `fastapi`/`uvicorn` server runtime.)*

---

## 4. TypeScript Implementation
> **Setup:** Express, NestJS, or Next.js Route Handlers validate incoming requests with Zod and delegate to `RagServicePort`—allowing you to swap between local `llamaindex` TS (for simple vector search) and a Python FastAPI proxy (for full LlamaIndex parity).

```typescript
import { z } from "zod";

const QueryRequestSchema = z.object({
  tenantId: z.string().min(1),
  question: z.string().min(1).max(500),
  topK: z.number().int().min(1).max(10).default(3),
});

const QueryResponseSchema = z.object({
  answer: z.string(),
  citations: z.array(z.object({ docId: z.string(), score: z.number() })),
});

type QueryRequest = z.infer<typeof QueryRequestSchema>;
type QueryResponse = z.infer<typeof QueryResponseSchema>;

interface RagServicePort {
  query(req: QueryRequest): Promise<QueryResponse>;
}

// Production adapter: calls Python FastAPI `/v1/query` via fetch() with AbortSignal.timeout
class StubPythonRagProxy implements RagServicePort {
  async query(req: QueryRequest): Promise<QueryResponse> {
    return QueryResponseSchema.parse({
      answer: `[proxied:${req.tenantId}] Restart worker with SIGTERM.`,
      citations: [{ docId: "runbook-1", score: 0.98 }],
    });
  }
}

const req = QueryRequestSchema.parse({
  tenantId: "acme",
  question: "How do I restart worker?",
});
const gateway: RagServicePort = new StubPythonRagProxy();
const resp = await gateway.query(req);
console.log(JSON.stringify(resp));
```

**Observed Output (TypeScript, scratch-verified):**
```text
{"answer":"[proxied:acme] Restart worker with SIGTERM.","citations":[{"docId":"runbook-1","score":0.98}]}
```
*(Live HTTP `fetch` to FastAPI / Express / NestJS / Next.js server unverified: requires running HTTP servers.)*

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Package / Import** | `fastapi` + `llama_index.core` | `express` / `@nestjs/common` / `next/server` + `zod` | Keep `llamaindex` TS out of edge runtimes if it pulls heavy Node-only deps. |
| **Schema / Validation** | Pydantic v2 (`BaseModel`) | Zod (`z.object(...)`) | Generate OpenAPI from FastAPI and validate at the TS gateway edge. |
| **Async / Streaming** | `await engine.aquery()` / `StreamingResponse` (SSE) | `fetch()` `ReadableStream` / `for await...of` | Forward SSE chunks with `Content-Type: text/event-stream` and `Cache-Control: no-cache`. |
| **Feature Parity** | Full (Workflows, PropertyGraph, BM25, Evals) | Partial (Gateway + basic `VectorStoreIndex` only) | Hybrid TS-gateway + Python-RAG architecture gives full LlamaIndex capability. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** `RagServicePort` (`interface` in TS, `Protocol` in Python) lets you test Express/NestJS/Next.js routes with an in-memory stub in Vitest, then swap in `HttpPythonRagProxy` in production.
- **Caching:** Cache idempotent `QueryResponse` payloads in Redis keyed by `tenant_id + roles_hash + model_name + query_hash` before hitting the LLM.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Calling sync `engine.query()` in `async def` FastAPI route | Python | Event loop blocks; concurrent requests stall | Always use `await engine.aquery()` or `await workflow.run()`. |
| Rebuilding `VectorStoreIndex` per HTTP request | Both | High latency and memory leaks | Initialize index/retriever once in FastAPI `lifespan` and inject via `Depends`. |
| No request timeout on TS-to-Python `fetch` | TypeScript | Hanging sockets under LLM slowdowns | Pass `AbortSignal.timeout(30_000)` and propagate cancellation. |
| Buffering SSE responses at reverse proxy | Both | Streaming tokens arrive all at once | Disable proxy buffering (`X-Accel-Buffering: no`) and flush chunks immediately. |

---

## 8. When to Use (and When NOT to Use)
- **Use When:** Your product has a TypeScript web/API stack (Next.js, NestJS, Express) and needs full LlamaIndex Python capabilities (Workflows, hybrid search, evaluations) with strict schema contracts.
- **Avoid / Simplify When:** You are building a Python-only internal tool—serve FastAPI directly without adding an extra Node.js proxy hop.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why should a FastAPI LlamaIndex endpoint use `aquery()` instead of `query()`?</summary>

- **Concise Answer:** `aquery()` is non-blocking and awaits LLM/vector-DB network I/O on the asyncio event loop, whereas synchronous `query()` blocks the worker thread and kills concurrency.
- **Go Deeper:** If a legacy tool or local parser is strictly synchronous, offload it with `asyncio.to_thread()` or move it to an async ingestion worker.
- **Common Trap:** Marking a route `async def` while calling blocking `requests.post` or `engine.query()` inside it.
</details>

<details>
<summary>2. [Intermediate] How do you handle streaming RAG responses through a TypeScript gateway in front of FastAPI?</summary>

- **Concise Answer:** FastAPI returns a `StreamingResponse` (`text/event-stream`), and the TS gateway pipes the upstream `response.body` `ReadableStream` directly to the client without buffering.
- **Go Deeper:** Set `X-Accel-Buffering: no` on Nginx/reverse proxies, send periodic SSE heartbeat comments (`: keepalive`) for long retrieval steps, and pass `AbortSignal` so client disconnects cancel upstream LLM generation.
- **Common Trap:** Using `await response.text()` in the TS gateway, which buffers the entire stream and defeats time-to-first-token (TTFT).
</details>

<details>
<summary>3. [Advanced] Where should `VectorStoreIndex` and `Settings` be initialized in a FastAPI service?</summary>

- **Concise Answer:** Initialize `Settings`, vector store client, and index once inside FastAPI's `lifespan` context manager (`app.state`), not at module import time or per request.
- **Go Deeper:** `lifespan` ensures clean connection-pool startup and graceful shutdown (`close()`), and makes the service testable by overriding dependencies in `FastAPI` `app.dependency_overrides`.
- **Common Trap:** Creating a new `QdrantClient` or `MockEmbedding` inside every request handler, exhausting file descriptors and connection pools.
</details>

---

## 10. Further Reading
- [FastAPI Docs — Lifespan Events](https://fastapi.tiangolo.com/advanced/events/)
- [LlamaIndex Python Docs — Querying & Async](https://docs.llamaindex.ai/en/stable/module_guides/querying/)
- [LlamaIndex.TS Docs (archived reference)](https://ts.llamaindex.ai/)

---

**Navigation:** [Prev: Security](./04-security.md) | [Module Index](./README.md) | [Next: Ingestion Workers with Redis Queues](./06-ingestion-workers-with-redis-queues.md)
