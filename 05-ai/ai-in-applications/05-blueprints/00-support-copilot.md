# Customer Support Copilot (End-to-End Architecture Blueprint)

> A multi-tenant customer support copilot combining deterministic ML triage (`Predictor`), ACL-scoped KB retrieval (`Retriever`), bounded SSE response streaming (`LLMClient` / `AgentRunner`), human-approved refund/escalation tools (`Tool`), and async Redis audit/CSAT queues (`Queue`), wired in FastAPI and Next.js/NestJS.

| Metadata | Value |
| :--- | :--- |
| **Pattern Type** | End-to-End Blueprint |
| **Level** | Advanced |
| **Stack** | FastAPI + Next.js App Router / NestJS + `ml_toolkit` + LlamaIndex + LangGraph + Redis (`arq`/`BullMQ`) + OTel |
| **Prerequisites** | [`../00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md), [`../02-combination-patterns/01-langgraph-orchestrating-langchain-tools-and-llamaindex-query-engines.md`](../02-combination-patterns/01-langgraph-orchestrating-langchain-tools-and-llamaindex-query-engines.md), [`../02-combination-patterns/03-ml-classifier-as-router-and-guardrail-in-front-of-an-llm.md`](../02-combination-patterns/03-ml-classifier-as-router-and-guardrail-in-front-of-an-llm.md) |
| **Time to Read** | 30–40 minutes |
| **Status** | Complete (offline wiring verified with `Fake*` adapters; live Redis/OTLP unverified — requires external service) |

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
  - Classify incoming support tickets by urgency and intent before invoking an LLM.
  - Retrieve tenant-scoped knowledge base (KB) articles and stream grounded draft replies to the support agent UI via SSE.
  - Require explicit human-in-the-loop (HITL) approval before executing state-changing actions (refunds, account credits, ticket escalation).
  - Record ticket triage, citations, and CSAT feedback asynchronously without blocking the HTTP stream.
- **Non-Functional (SLAs):**
  - Time-to-first-token (TTFT): `< 900 ms` p95.
  - Full draft completion: `< 4.5 s` p95.
  - Availability: `99.9%` (graceful degradation to deterministic KB links if the LLM provider times out).
  - Cost ceiling: `< $0.015` per ticket resolution via ML routing + Redis caching.

---

## 2. Component-Choice Table (with Reasons)

| Layer / Need | Chosen Tool | Why Chosen | Alternative Rejected & Why |
| :--- | :--- | :--- | :--- |
| **Web API & SSE** | FastAPI (`StreamingResponse`) / Next.js App Router (`ReadableStream`) | Native async SSE with `X-Accel-Buffering: no` and clean `AbortController` / disconnect cleanup | WebSockets — unnecessary bidirectional complexity for request-scoped token streaming |
| **ML Triage & Guardrail** | `ml_toolkit` (`Predictor` port; HTTP/ONNX bridge in TS) | `< 15 ms` deterministic urgency/intent scoring and prompt-injection pre-filtering before LLM spend | Zero-shot LLM classification on every ticket — 20x higher latency and cost |
| **KB Retrieval** | LlamaIndex (`Retriever` + `Reranker` ports) | Built-in hybrid search + metadata filtering scoped by `tenant_id` | Raw SQL `LIKE` — misses semantic phrasing in customer tickets |
| **Agent / Tool Loop** | LangGraph (`AgentRunner` + `Tool` ports) or bounded `LLMClient` | Explicit step budget (`max_steps`) and native `interrupt` / HITL checkpointing on refund tools | Unbounded ReAct loop — violates `LLM03:2026` Excessive Agency and risks runaway tool calls |
| **Cache & Queue** | Redis (`Cache` + `arq`/`BullMQ` `Queue`) | Sub-millisecond KB/FAQ cache hits and durable async audit/CSAT jobs with `traceparent` | In-process `BackgroundTasks` — lost on pod restart or OOM |

---

## 3. Architecture Diagram

```mermaid
flowchart TD
    UI[Agent UI] -->|POST /v1/support/stream| API[FastAPI / Next.js Route]
    API --> Cache[(Redis Cache)]
    API --> Pred[Predictor: ML Triage]
    Pred -->|high-risk / blocked| Fallback[Deterministic Escalation]
    Pred -->|allowed| Ret[Retriever: Tenant KB]
    Ret --> LLM[LLMClient / AgentRunner SSE]
    LLM -->|tool proposal: refund| HITL[HITL Approval Gate]
    LLM -->|SSE tokens| UI
    API -->|enqueue audit + CSAT| Q[(Redis Queue: arq / BullMQ)]
    Q --> Worker[Async Audit & CRM Sync Worker]
    API -.->|gen_ai.* spans| OTel[Tracer / OTel Collector]
```

---

## 4. Interfaces Used (Ports)
Defined in [`../00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md):
- `Predictor`: Pre-LLM urgency/intent classification and guardrail scoring.
- `Retriever`: Tenant-scoped KB retrieval (`top_k=3`).
- `LLMClient` (or `AgentRunner` + `Tool` when multi-step tool calling is enabled): Grounded response streaming.
- `Cache`: Tenant-prefixed FAQ/triage cache and per-tenant rate-limit counters.
- `Queue`: Async `support-audit` and CRM webhook sync jobs.
- `Tracer`: OpenTelemetry `gen_ai.*` spans (`gen_ai.request.model`, `support.triage`).

---

## 5. End-to-End Data Flow
1. Request arrives at `/v1/support/stream` with `X-Tenant-ID`, validated via Pydantic/Zod.
2. `Predictor.predict` scores urgency/risk; if flagged as abusive or prompt-injection, short-circuit to a safe escalation template.
3. `Retriever.retrieve` fetches top-k KB chunks filtered by `tenant_id` and wraps them in `<untrusted_context>` tags.
4. `LLMClient.stream` yields SSE `data:` frames (`delta`, `done`) to the client immediately.
5. After stream completion, `Queue.enqueue` dispatches an idempotent `support-audit` job (`audit:{tenant_id}:{ticket_id}`) for CRM logging and CSAT follow-up.

---

## 6. Wiring Code — Python (FastAPI)
> Uses `MODEL_NAME` from the environment (no hardcoded model IDs) and the shared ports/fakes from `00-foundations`.

```python
import json, os
from dataclasses import dataclass
from fastapi import FastAPI, Header
from fastapi.responses import StreamingResponse
from pydantic import BaseModel, Field
from ports import Cache, LLMClient, LLMRequest, Message, PredictionInput, Predictor, Queue, Retriever, Tracer

MODEL_NAME = os.getenv("MODEL_NAME", "fake-model")

class SupportQuery(BaseModel):
    query: str = Field(min_length=1, max_length=1000)
    ticket_id: str

@dataclass(slots=True)
class SupportCopilotService:
    predictor: Predictor
    retriever: Retriever
    llm: LLMClient
    cache: Cache
    queue: Queue
    tracer: Tracer

    async def handle_stream(self, tenant_id: str, req: SupportQuery):
        with self.tracer.start_span(
            "support_copilot.handle",
            {"tenant.id": tenant_id, "gen_ai.request.model": MODEL_NAME},
        ) as span:
            triage = await self.predictor.predict(
                PredictionInput(features={"score_a": min(1.0, len(req.query) / 20.0), "score_b": 0.5}, tenant_id=tenant_id)
            )
            docs = await self.retriever.retrieve(req.query, tenant_id=tenant_id, top_k=3)
            context = "\n".join(f"[{d.document.id}] {d.document.content}" for d in docs)
            prompt = f"Triage={triage.label} ({triage.probability:.2f}). <untrusted_context>\n{context}\n</untrusted_context>\nQuestion: {req.query}"
            async for chunk in self.llm.stream(LLMRequest(messages=[Message(role="user", content=prompt)], model=MODEL_NAME)):
                yield f"data: {json.dumps({'delta': chunk.delta, 'done': chunk.finish_reason is not None})}\n\n"
            await self.queue.enqueue(
                "support-audit",
                {"tenant_id": tenant_id, "ticket_id": req.ticket_id, "triage": triage.label},
                idempotency_key=f"audit:{tenant_id}:{req.ticket_id}",
            )
            span.set_attribute("support.triage", triage.label)

def build_support_app(svc: SupportCopilotService) -> FastAPI:
    app = FastAPI()
    @app.post("/v1/support/stream")
    async def stream_support(body: SupportQuery, x_tenant_id: str = Header(..., alias="X-Tenant-ID")) -> StreamingResponse:
        return StreamingResponse(svc.handle_stream(x_tenant_id, body), media_type="text/event-stream", headers={"Cache-Control": "no-cache", "X-Accel-Buffering": "no"})
    return app
```

**Observed Output (scratch-verified via `pytest test_blueprint_00_to_03.py -s -v`):**
```text
test_blueprint_00_to_03.py::test_blueprint_00_support_copilot BP00_OK positive 1
PASSED
```
*(Live Redis `arq` / OTLP collector: unverified — requires external service.)*

---

## 7. Wiring Code — TypeScript (Express / NestJS / Next.js)
> Web-standard `ReadableStream` SSE handler compatible with Next.js App Router (`export const dynamic = "force-dynamic"`) and NestJS/Express adapters.

```typescript
import { z } from "zod";
import type { LLMClient, Predictor, Queue, Retriever, Tracer } from "./ports.js";

const MODEL_NAME = process.env.MODEL_NAME ?? "fake-model";
const SupportQuerySchema = z.object({ query: z.string().min(1).max(1000), ticketId: z.string().min(1) });

export class SupportCopilotService {
  constructor(
    private readonly predictor: Predictor,
    private readonly retriever: Retriever,
    private readonly llm: LLMClient,
    private readonly queue: Queue,
    private readonly tracer: Tracer,
  ) {}

  streamResponse(tenantId: string, body: unknown): Response {
    const parsed = SupportQuerySchema.parse(body);
    const encoder = new TextEncoder();
    const stream = new ReadableStream({
      start: async (controller) => {
        const span = this.tracer.startSpan("support_copilot.handle", { "tenant.id": tenantId, "gen_ai.request.model": MODEL_NAME });
        try {
          const triage = await this.predictor.predict({ features: { score_a: 0.8, score_b: 0.5 }, tenantId });
          const docs = await this.retriever.retrieve(parsed.query, 3, tenantId);
          const ctx = docs.map((d) => `[${d.document.id}] ${d.document.content}`).join("\n");
          for await (const chunk of this.llm.stream({
            messages: [{ role: "user", content: `Triage=${triage.label}. <untrusted_context>\n${ctx}\n</untrusted_context>\nQ: ${parsed.query}` }],
            model: MODEL_NAME,
          })) {
            controller.enqueue(encoder.encode(`data: ${JSON.stringify({ delta: chunk.delta, done: chunk.finishReason !== null })}\n\n`));
          }
          await this.queue.enqueue("support-audit", { tenantId, ticketId: parsed.ticketId, triage: triage.label }, { idempotencyKey: `audit:${tenantId}:${parsed.ticketId}` });
          span.setAttribute("support.triage", triage.label);
        } finally {
          span.end();
          controller.close();
        }
      },
    });
    return new Response(stream, { headers: { "Content-Type": "text/event-stream", "Cache-Control": "no-cache" } });
  }
}
```

**Observed Output (scratch-verified via `npx vitest run test_blueprint_00_to_03.test.ts` + `npx tsc --noEmit`):**
```text
 ✓ 00 support copilot streams SSE and enqueues audit 28ms
```
*(Live BullMQ / OTLP collector: unverified — requires external service.)*

---

## 8. Failure Modes & Fallbacks

| Failure Mode | Blast Radius | Fallback / Mitigation |
| :--- | :--- | :--- |
| **LLM provider timeout / 429** | Single ticket stream | Bound with `asyncio.wait_for` / `AbortController`; fall back to returning top-3 `Retriever` KB links + escalation button |
| **Prompt injection in ticket/KB (`LLM01:2026`)** | Single tenant session | Pre-LLM `Predictor` guardrail + `<untrusted_context>` delimiters + strict citation check |
| **Unauthorized refund (`LLM03:2026`)** | Financial loss | `Tool` only emits a pending approval payload; actual refund requires HITL confirmation token and server-side amount cap |
| **Redis queue unavailable** | Audit / CSAT delay | Log structured fallback event to stdout/OTel so ticket response still streams; retry enqueue with bounded backoff |

---

## 9. Evaluation Plan
- **Contract Tests:** Run `Fake*` adapter suite on every PR (`test_contracts.py`, `contracts.test.ts`).
- **Offline Golden Set:** 200 historical tickets measuring ML triage F1 (`>= 0.88`), KB retrieval `Recall@3` (`>= 0.85`), and groundedness/citation accuracy (`>= 0.92`).
- **Online Monitoring:** Track agent edit-distance (how much agents modify drafted replies) and CSAT delta via async `support-audit` jobs.

---

## 10. Cost & Latency Budget
> Note: Latency/cost figures on local fakes are **indicative only** for method illustration.

- **Target p95 TTFT:** `< 900 ms` (`Predictor` ~10 ms + `Retriever` ~80 ms + LLM first token ~600 ms).
- **Token Budget:** `<= 1,800` input tokens (3 KB chunks) + `<= 350` output tokens per draft.
- **Cache Hit Target:** `>= 25%` on common FAQ/password-reset tickets via Redis `Cache`.

---

## 11. Security & Multi-Tenancy Notes
- Every `VectorStore` / `Retriever` query enforces `tenant_id` filtering at the database layer before chunks reach the LLM.
- State-changing tools (`refund`, `close_ticket`) use scoped per-user OAuth tokens and deterministic server-side parameter validation (`LLM03:2026`).
- Redact PII (emails, card numbers) before emitting `gen_ai.*` spans to `Tracer`.

---

## 12. What to Build First (Phased Rollout)
1. **Week 1 (Walking Skeleton):** Ports + `Fake*` adapters + FastAPI/Next.js SSE endpoint + `support-audit` queue contract.
2. **Week 2 (Core Intelligence):** Wire `ml_toolkit` triage `Predictor`, LlamaIndex tenant KB `Retriever`, and offline golden eval gate.
3. **Week 3 (Production Hardening):** Redis `Cache` + `arq`/`BullMQ` workers, HITL refund approval flow, OTel `gen_ai.*` dashboards, per-tenant rate limits.

---

## 13. Further Reading
- [`../02-combination-patterns/01-langgraph-orchestrating-langchain-tools-and-llamaindex-query-engines.md`](../02-combination-patterns/01-langgraph-orchestrating-langchain-tools-and-llamaindex-query-engines.md)
- [`../03-integration-concerns/00-sync-vs-async-vs-streaming-vs-batch.md`](../03-integration-concerns/00-sync-vs-async-vs-streaming-vs-batch.md)
- [`../03-integration-concerns/09-security.md`](../03-integration-concerns/09-security.md)

---

**Navigation:** [Prev: Module Index](./README.md) | [Module Index](./README.md) | [Next: Internal Knowledge Assistant](./01-internal-knowledge-assistant.md)
