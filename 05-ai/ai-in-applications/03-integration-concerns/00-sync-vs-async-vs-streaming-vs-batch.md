# Sync vs Async vs Streaming vs Batch (AI Integration Pattern)

> Choosing and wiring the right execution mode—blocking HTTP, Server-Sent Events (SSE) streaming, Redis-queued async jobs (`202 Accepted`), or chunked batch processing—behind the shared `LLMClient`, `Predictor`, `Queue`, and `Cache` ports.

| Metadata | Value |
| :--- | :--- |
| **Category** | Integration Concern |
| **Level** | Intermediate |
| **Tools Involved** | FastAPI + Express / NestJS / Next.js + Redis (`Queue`, `Cache`) |
| **Prerequisites** | [`../00-foundations/03-reference-architecture-ports-and-adapters.md`](../00-foundations/03-reference-architecture-ports-and-adapters.md), [`../00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md) |
| **Time to Implement** | 25–35 minutes |
| **Status** | Complete (offline verified; live Redis unverified — requires external service) |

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

| Mode | Latency Target | Use When | Avoid / Simplify When |
| :--- | :--- | :--- | :--- |
| **Sync HTTP (`200`)** | `< 2 s` (ML `< 100 ms`) | Structured extraction, classical ML scoring (`Predictor`), short classification | Multi-step agents, long RAG synthesis, or >10 s jobs that risk proxy timeouts |
| **Streaming SSE (`text/event-stream`)** | TTFT `< 800 ms` | Interactive chat, agent progress events, long-form generation | Background ingestion or strict JSON schema responses needed atomically |
| **Async Queue (`202 Accepted`)** | `5 s` – `15 min` | Document ingestion, multi-step LangGraph workflows, heavy batch triggers | Interactive UI expecting an immediate answer in <1 s |
| **Batch (Chunked / Cron)** | Minutes – hours | Nightly ML scoring (`predict_batch`), bulk re-embedding, offline evals | Single-user on-demand requests |

---

## 2. Component-Choice & Role Table

| Component / Tool | Role in This Pattern | Why This Tool (Not an Alternative) | Swappable Port |
| :--- | :--- | :--- | :--- |
| **FastAPI / Express / Next.js** | HTTP + SSE transport layer | Native `StreamingResponse` (FastAPI) and `ReadableStream` / `res.write` (TS) | — |
| **LLM / ML Adapter** | Generates text, streams tokens, or scores features | Isolated behind `LLMClient` / `Predictor` so mode dispatch stays framework-agnostic | `LLMClient` / `Predictor` |
| **Redis Queue** | Durable offload for `async` and `batch` chunks | Sub-ms enqueue, `BullMQ` (TS) / `arq` or `Celery` (Python), built-in retries | `Queue` |
| **Redis Cache** | Job status store (`queued` -> `completed`) | Fast polling lookup without hitting primary SQL DB | `Cache` |

---

## 3. Architecture & Data Flow

```mermaid
flowchart LR
    Client --> API["API Gateway / Route Handler"]
    API -->|"< 2s Sync"| Sync["LLMClient.generate / Predictor.predict"]
    API -->|"Interactive SSE"| Stream["LLMClient.stream -> text/event-stream"]
    API -->|"> 5s Async 202"| Q["Queue.enqueue + Cache status"]
    API -->|"Bulk Items 202"| Batch["Chunked Queue.enqueue"]
    Q --> Worker["Background Worker"]
    Batch --> Worker
    Worker --> Cache["Cache: status & result"]
```

---

## 4. Interfaces Used (Ports)
> Defined once in [`00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md) — never duplicated here.

- `LLMClient` (`generate` for sync, `stream` for SSE)
- `Predictor` (`predict` for sync, `predict_batch` for batch chunks)
- `Queue` (`enqueue` for async & batch)
- `Cache` (job status/result store)

---

## 5. Python Implementation (FastAPI / Service Layer)
> **Wiring only:** Assumes ports/fakes from `00-foundations/04-shared-interfaces` and `05-fake-adapters`.

```python
import json
import os
from typing import Any

from fastapi import FastAPI, HTTPException
from fastapi.responses import JSONResponse, StreamingResponse
from ports import Cache, LLMClient, LLMRequest, Message, Queue

MODEL_NAME = os.getenv("MODEL_NAME", "fake-llm-v1")


def build_execution_mode_app(
    llm: LLMClient, queue: Queue, cache: Cache
) -> FastAPI:
    app = FastAPI()

    @app.post("/v1/ai/execute")
    async def execute(body: dict[str, Any]) -> Any:
        mode = body.get("mode", "sync")
        prompt = str(body.get("prompt", ""))
        tenant_id = str(body.get("tenant_id", "default"))

        if mode == "sync":
            resp = await llm.generate(
                LLMRequest(
                    messages=[Message(role="user", content=prompt)],
                    model=MODEL_NAME,
                )
            )
            return {"mode": "sync", "content": resp.content, "model": resp.model}

        if mode == "streaming":

            async def event_stream():
                async for chunk in llm.stream(
                    LLMRequest(
                        messages=[Message(role="user", content=prompt)],
                        model=MODEL_NAME,
                    )
                ):
                    yield f"data: {json.dumps({'delta': chunk.delta, 'finish_reason': chunk.finish_reason})}\n\n"

            return StreamingResponse(
                event_stream(),
                media_type="text/event-stream",
                headers={"Cache-Control": "no-cache", "X-Accel-Buffering": "no"},
            )

        if mode == "async":
            job_id = await queue.enqueue(
                "ai.tasks",
                {"tenant_id": tenant_id, "prompt": prompt},
                idempotency_key=body.get("idempotency_key"),
            )
            await cache.set(
                f"job:{tenant_id}:{job_id}",
                json.dumps({"status": "queued"}),
                ttl_seconds=3600,
            )
            return JSONResponse(
                status_code=202, content={"mode": "async", "job_id": job_id}
            )

        if mode == "batch":
            items = list(body.get("items", []))
            chunk_size = 2
            job_ids: list[str] = []
            for i in range(0, len(items), chunk_size):
                chunk = items[i : i + chunk_size]
                jid = await queue.enqueue(
                    "ai.batch",
                    {"tenant_id": tenant_id, "items": chunk, "chunk_index": i // chunk_size},
                )
                job_ids.append(jid)
            return JSONResponse(
                status_code=202,
                content={"mode": "batch", "chunks": len(job_ids), "job_ids": job_ids},
            )

        raise HTTPException(status_code=400, detail=f"Unsupported mode: {mode}")

    return app
```

**Observed Output (scratch-verified):**
```text
test_03_00_to_05.py::test_00_execution_modes PASSED                      [ 16%]
```

---

## 6. TypeScript Implementation (NestJS / Express / Next.js)
> **Wiring only:** Assumes ports/fakes from `00-foundations/04-shared-interfaces` and `05-fake-adapters`.

```typescript
import express from "express";
import type { Cache, LLMClient, Queue } from "./ports.js";

const MODEL_NAME = process.env.MODEL_NAME ?? "fake-llm-v1";

export function buildExecutionApp(llm: LLMClient, queue: Queue, cache: Cache) {
  const app = express();
  app.use(express.json());

  app.post("/v1/ai/execute", async (req, res) => {
    const { mode = "sync", prompt = "", tenantId = "default", items = [] } =
      req.body as {
        mode?: string;
        prompt?: string;
        tenantId?: string;
        items?: string[];
      };

    if (mode === "sync") {
      const resp = await llm.generate({
        messages: [{ role: "user", content: prompt }],
        model: MODEL_NAME,
      });
      return res.json({ mode: "sync", content: resp.content, model: resp.model });
    }

    if (mode === "streaming") {
      res.setHeader("Content-Type", "text/event-stream");
      res.setHeader("Cache-Control", "no-cache");
      res.setHeader("Connection", "keep-alive");

      let closed = false;
      res.on("close", () => {
        closed = true;
      });

      for await (const chunk of llm.stream({
        messages: [{ role: "user", content: prompt }],
        model: MODEL_NAME,
      })) {
        if (closed) break;
        res.write(
          `data: ${JSON.stringify({ delta: chunk.delta, finishReason: chunk.finishReason })}\n\n`,
        );
      }
      return res.end();
    }

    if (mode === "async") {
      const jobId = await queue.enqueue("ai.tasks", { tenantId, prompt });
      await cache.set(
        `job:${tenantId}:${jobId}`,
        JSON.stringify({ status: "queued" }),
        3600,
      );
      return res.status(202).json({ mode: "async", jobId });
    }

    if (mode === "batch") {
      const chunkSize = 2;
      const jobIds: string[] = [];
      for (let i = 0; i < items.length; i += chunkSize) {
        const chunk = items.slice(i, i + chunkSize);
        const jid = await queue.enqueue("ai.batch", {
          tenantId,
          items: chunk,
          chunkIndex: i / chunkSize,
        });
        jobIds.push(jid);
      }
      return res
        .status(202)
        .json({ mode: "batch", chunks: jobIds.length, jobIds });
    }

    return res.status(400).json({ error: `Unsupported mode: ${mode}` });
  });

  return app;
}
```

> **Next.js App Router SSE note:** Set `export const dynamic = "force-dynamic"` and return `new Response(readableStream, { headers: { "Content-Type": "text/event-stream", "Cache-Control": "no-cache" } })` immediately.

**Observed Output (scratch-verified):**
```text
✓ 00: dispatches sync, streaming, async, and batch modes 62ms
```

---

## 7. Python vs TypeScript Differences & Language Bridging
- **SSE Disconnect Detection:** In Express, listen on `res.on("close", ...)` (not `req.on("close")`, which fires when the request body finishes reading). In FastAPI, Starlette cancels the async generator when the client disconnects.
- **CPU-Bound ML Batching:** `Predictor.predict_batch` runs in Python (NumPy/scikit-learn); TypeScript backends either chunk and enqueue onto a Python worker via Redis or call a Python batch service over HTTP/gRPC.

---

## 8. Failure Modes, Retries & Guardrails

| Failure Mode | Impact | Mitigation / Guardrail |
| :--- | :--- | :--- |
| Reverse proxy buffers SSE (`nginx`) | Client sees no tokens until stream ends | Send `X-Accel-Buffering: no` and `Cache-Control: no-cache` |
| Sync endpoint exceeds 30 s gateway timeout | `504 Gateway Timeout` + wasted tokens | Enforce strict `< 10 s` sync budget; offload longer tasks to `Queue` (`202`) |
| Unbounded batch payload in single job | Worker OOM or Redis payload limit | Split into fixed-size chunks (`chunk_size`) before `Queue.enqueue` |
| Client disconnects mid-SSE | Wasted upstream LLM tokens | Check `closed` flag / `request.is_disconnected()` and abort upstream stream |

---

## 9. Test Plan & Contract Verification
- **Contract Tests:** Verify `FakeLLMClient.stream`, `InMemoryQueue.enqueue`, and `InMemoryCache.set` pass shared contracts.
- **Unit & HTTP Tests:** `pytest` + `TestClient` (Python) and `vitest` + `supertest` (TS) asserting `200` JSON for `sync`, `text/event-stream` chunks for `streaming`, and `202` + `job_id` for `async` and `batch`.
- **Live Redis:** `unverified (requires external service)`.

---

## 10. Observability, Caching & Cost Control
- **Telemetry:** Tag every `Tracer` span with `ai.execution_mode` (`sync` | `streaming` | `async` | `batch`) plus `gen_ai.operation.name` and `gen_ai.usage.*`.
- **Caching & Queues:** Serve repeatable sync/batch outputs from Redis `Cache` before hitting `LLMClient`; offload slow work to Redis `Queue` (`BullMQ` / `arq` / `Celery`) so API workers stay non-blocking.

---

## 11. Interview Questions

<details>
<summary>1. [Intermediate] When should you choose SSE streaming over a 202 Async Queue?</summary>

- **Concise Answer:** Choose SSE when a human is waiting interactively and you can emit partial tokens or progress events within `< 1 s` TTFT. Choose `202 Accepted` + Redis Queue when work takes >15–30 s, needs durable retries/DLQ, or doesn't require an open HTTP connection.
- **Go Deeper:** You can combine both: enqueue the job (`202`) and stream worker progress via Redis Pub/Sub -> SSE.
- **Common Trap:** Holding a synchronous HTTP or SSE connection open for a 5-minute ingestion job—load balancers and mobile networks will drop the socket.
</details>

<details>
<summary>2. [Advanced] Why did Express `req.on("close")` break SSE cancellation in tests, and what is the fix?</summary>

- **Concise Answer:** On a `POST` SSE route, `req` emits `"close"` as soon as the request body stream is consumed, falsely aborting the response stream. Use `res.on("close", ...)` to detect actual client socket disconnect.
- **Go Deeper:** Always pair `res.on("close")` with an `AbortController` passed to the upstream LLM SDK so token generation stops immediately on disconnect.
- **Common Trap:** Forgetting `X-Accel-Buffering: no`, causing `nginx` to buffer the entire SSE response until completion.
</details>

---

## 12. Further Reading
- [`../01-single-tool-patterns/04-langchain-chat-endpoint-with-streaming.md`](../01-single-tool-patterns/04-langchain-chat-endpoint-with-streaming.md)
- [`../01-single-tool-patterns/01-ml-batch-scoring-and-scheduled-jobs.md`](../01-single-tool-patterns/01-ml-batch-scoring-and-scheduled-jobs.md)
- [`./01-queue-architecture-with-redis.md`](./01-queue-architecture-with-redis.md)

---

**Navigation:** [Module Index](./README.md) | [Next: Queue Architecture with Redis](./01-queue-architecture-with-redis.md)
