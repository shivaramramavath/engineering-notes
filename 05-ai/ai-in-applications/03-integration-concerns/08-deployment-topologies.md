# Deployment Topologies (AI Integration Pattern)

> Choose between single-service monoliths, split ML + LLM microservices, Redis-backed worker fleets, and serverless SSE endpoints—with explicit `/healthz` vs `/readyz` probes and proxy buffering controls.

| Metadata | Value |
| :--- | :--- |
| **Category** | Integration Concern |
| **Level** | Intermediate |
| **Tools Involved** | FastAPI + Uvicorn + Express/NestJS/Next.js + Docker + Redis (`BullMQ` / `arq`) |
| **Prerequisites** | [`../00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md), [`../../../04-devops/docker/README.md`](../../../04-devops/docker/README.md) |
| **Time to Implement** | 25–40 minutes |
| **Status** | Complete (offline FastAPI `TestClient` + Express/Vitest + `tsc --noEmit` verified; live Docker/K8s/Redis/BullMQ/arq marked unverified) |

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
- **Use Single Service When:** A single FastAPI or Node/TS API calls external LLM/Vector APIs with low CPU/memory footprint.
- **Use Split ML + LLM Services When:** Classical ML (`Predictor`, scikit-learn/XGBoost/ONNX) or local embeddings require Python's native runtime and dedicated CPU/RAM, while the product API is TypeScript (Express/NestJS/Next.js).
- **Use Worker Fleets (`BullMQ` / `arq` / Celery) When:** Document ingestion, batch scoring, or multi-step agents exceed HTTP request timeouts (`> 30 s`) and need durable retries.
- **Serverless SSE Caveats:** Serverless functions (AWS Lambda, Vercel Functions) enforce execution timeouts (`10–300 s`), cold starts on large ML artifacts, and response buffering on some gateways—never host heavy `Predictor` artifacts or unbounded agent loops in short-lived serverless handlers.

---

## 2. Component-Choice & Role Table

| Topology / Component | Role in This Pattern | Why This Choice | Swappable Port |
| :--- | :--- | :--- | :--- |
| **Single Service (FastAPI or TS)** | API + orchestration in one container | Lowest operational overhead for pure external-LLM apps | `LLMClient`, `Retriever` |
| **Split ML + LLM Services** | TS/Python API gateway + dedicated Python ML pod | Isolates CPU/RAM-heavy `Predictor` scaling from I/O-bound LLM streaming | `Predictor` (`HttpPredictor`) |
| **Worker Fleet (`BullMQ` / `arq`)** | Async background execution via Redis queue | Survives HTTP disconnects, supports rate-limited retries and `202 Accepted` | `Queue` |
| **SSE Reverse Proxy Headers** | `X-Accel-Buffering: no`, `Cache-Control: no-cache` | Prevents Nginx/Ingress from buffering token chunks until stream end | — |

---

## 3. Architecture & Data Flow

```mermaid
flowchart LR
    Client --> Gateway[API / Next.js Edge]
    Gateway -->|Short I/O| LLM[LLM / Vector API]
    Gateway -->|SSE Stream| Client
    Gateway -->|Low-latency ML| ML[Python ML Pod: /readyz]
    Gateway -->|Long Job 202| Redis[(Redis Queue)]
    Redis --> Workers[Worker Fleet: arq / BullMQ]
```

---

## 4. Interfaces Used (Ports)
> Defined once in [`00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md) — never duplicated here.

- `Predictor`
- `LLMClient`
- `Queue`
- `Cache`
- `Tracer`

---

## 5. Python Implementation (FastAPI / Service Layer)
> **Wiring only:** Assumes ports/fakes from `00-foundations/04-shared-interfaces` and `05-fake-adapters`.

```python
# py/test_03_06_to_10.py (excerpt: /healthz vs /readyz, 202 queue offload, and unbuffered SSE)
from typing import Any
from fastapi import FastAPI
from fastapi.responses import JSONResponse, StreamingResponse
from fakes import FakePredictor, InMemoryQueue


def create_topology_app(predictor: FakePredictor, queue: InMemoryQueue) -> FastAPI:
    app = FastAPI()
    app.state.ready = False

    @app.get("/healthz")
    def healthz() -> dict[str, str]:
        return {"status": "alive"}

    @app.get("/readyz")
    def readyz() -> JSONResponse:
        if not app.state.ready:
            return JSONResponse({"status": "warming"}, status_code=503)
        return JSONResponse({"status": "ready"}, status_code=200)

    @app.post("/v1/jobs")
    async def submit_job(payload: dict[str, Any]) -> JSONResponse:
        job_id = await queue.enqueue("ai_tasks", payload)
        return JSONResponse({"job_id": job_id, "status": "queued"}, status_code=202)

    @app.get("/v1/stream")
    async def stream() -> StreamingResponse:
        async def gen():
            yield 'data: {"delta":"ok"}\n\n'
            yield "data: [DONE]\n\n"

        return StreamingResponse(
            gen(),
            media_type="text/event-stream",
            headers={"Cache-Control": "no-cache", "X-Accel-Buffering": "no"},
        )

    return app
```

**Observed Output (scratch-verified via `pytest` + `TestClient`):**
```text
test_03_06_to_10.py::test_08_topology_probes_queue_and_sse PASSED        [ 60%]
```
*(Live Docker container orchestration, Nginx ingress, and Redis/`arq` worker fleet: unverified (requires external service).)*

---

## 6. TypeScript Implementation (NestJS / Express / Next.js)
> **Wiring only:** Assumes ports/fakes from `00-foundations/04-shared-interfaces` and `05-fake-adapters`.

```typescript
// ts/test_03_06_to_10.test.ts (excerpt: Express probes, 202 BullMQ-style offload, and SSE headers)
import express from "express";
import type { Queue } from "./ports.js";

export function createTopologyApp(queue: Queue, isReady: () => boolean) {
  const app = express();
  app.use(express.json());

  app.get("/healthz", (_req, res) => res.json({ status: "alive" }));
  app.get("/readyz", (_req, res) =>
    isReady() ? res.status(200).json({ status: "ready" }) : res.status(503).json({ status: "warming" }),
  );
  app.post("/v1/jobs", async (req, res) => {
    const jobId = await queue.enqueue("ai_tasks", req.body);
    res.status(202).json({ jobId, status: "queued" });
  });
  app.get("/v1/stream", (_req, res) => {
    res.setHeader("Content-Type", "text/event-stream");
    res.setHeader("Cache-Control", "no-cache");
    res.setHeader("X-Accel-Buffering", "no");
    res.write('data: {"delta":"ok"}\n\n');
    res.end("data: [DONE]\n\n");
  });
  return app;
}
```
*(In Next.js App Router, add `export const dynamic = "force-dynamic"` and return `new Response(readableStream, { headers: { "Content-Type": "text/event-stream", "X-Accel-Buffering": "no" } })` immediately.)*

**Observed Output (scratch-verified via `vitest` + `supertest` + `tsc --noEmit`):**
```text
 ✓ test_03_06_to_10.test.ts > 03-integration-concerns (06-10) > 08: readiness probes, queue offload, and SSE headers 1ms
```
*(Live BullMQ + Redis worker fleet and Next.js edge runtime: unverified (requires external service).)*

---

## 7. Python vs TypeScript Differences & Language Bridging
- **Process Model:** Python ML pods typically run Uvicorn with `--workers N` (one model copy per worker process, watch RAM!) or single-worker async + `anyio.to_thread.run_sync`. Node/TS API pods are single-threaded event loops suited for high-concurrency SSE fan-out.
- **ML Split Boundary:** Keep `Predictor` in a Python container and expose `/v1/predict` + `/readyz`; TypeScript consumes it via `HttpPredictor` with bounded `AbortSignal.timeout`.
- **Containerization:** Package Python ML and TS API in separate multi-stage Dockerfiles ([`../../../04-devops/docker/README.md`](../../../04-devops/docker/README.md)) so ML dependency rebuilds don't slow down TS frontend/API deploys.

---

## 8. Failure Modes, Retries & Guardrails

| Failure Mode | Impact | Mitigation / Guardrail |
| :--- | :--- | :--- |
| **Ingress/Nginx buffers SSE chunks** | Client sees blank screen then all tokens at once | Set `X-Accel-Buffering: no`, `Cache-Control: no-cache`, and flush headers immediately |
| **Serverless function timeout during agent loop** | Mid-stream `504 Gateway Timeout` & lost state | Offload tasks `> 15 s` to Redis queue (`202 Accepted` + `job_id` polling/WS) |
| **Pod receives traffic before ML model loads** | `500` errors on rollout | Separate `/healthz` (`200`) from `/readyz` (`503` until `lifespan` warm-up completes) |
| **Multiple Uvicorn workers OOM on large model** | Container `SIGKILL` (exit 137) | Size `--workers` to `(Pod RAM - overhead) / model_footprint` or isolate ML in its own pod |

---

## 9. Test Plan & Contract Verification
- **Probe Tests:** Assert `/healthz` returns `200` while `/readyz` returns `503` before warm-up and `200` after.
- **Offload & SSE Tests:** Assert `POST /v1/jobs` returns `202` with `job_id`, and `GET /v1/stream` includes `x-accel-buffering: no` and terminates with `[DONE]`.

---

## 10. Observability, Caching & Cost Control
- **Telemetry:** Propagate W3C `traceparent` across HTTP (`Gateway -> ML Pod`) and queue (`BullMQ` `bullmq-otel` / `arq` job dict) boundaries so a single OTel trace spans API, ML, and worker pods (*OTLP export unverified (requires external service)*).
- **Caching & Cost Control:** Place Redis cache in front of both the split ML service and LLM gateway so duplicate requests never cross the network or wake idle workers.

---

## 11. Interview Questions

<details>
<summary>1. [Intermediate] Why do you separate `/healthz` from `/readyz` in an AI/ML deployment?</summary>

- **Concise Answer:** `/healthz` (liveness) tells the orchestrator the process isn't deadlocked; `/readyz` (readiness) tells the load balancer not to route traffic until large ML models or vector index connections are loaded in `lifespan`.
- **Go Deeper:** If `/healthz` fails during a slow 20-second model load, Kubernetes enters a `CrashLoopBackOff`. Keeping `/healthz` `200` and `/readyz` `503` prevents premature restarts and `500`s during rolling deploys.
- **Common Trap:** Using a single `/health` endpoint for both liveness and readiness probes.
</details>

<details>
<summary>2. [Advanced] What goes wrong when deploying SSE LLM streaming on serverless platforms, and how do you fix it?</summary>

- **Concise Answer:** Serverless platforms enforce hard wall-clock timeouts, buffer responses if headers/runtime aren't configured for streaming, and suffer cold starts if ML libraries are bundled.
- **Go Deeper:** Use `force-dynamic` + Web `ReadableStream` for short streams (`< 30 s`), move long-running agents to a Redis-backed worker fleet (`202 Accepted`), and isolate Python ML in a warm container pod.
- **Common Trap:** Trying to run a 2-minute LangGraph agent inside a 30-second serverless HTTP route.
</details>

---

## 12. Further Reading
- [`../../../04-devops/docker/README.md`](../../../04-devops/docker/README.md)
- [`../01-single-tool-patterns/00-ml-model-as-a-prediction-api.md`](../01-single-tool-patterns/00-ml-model-as-a-prediction-api.md)
- [`../01-single-tool-patterns/09-langgraph-long-running-agents-with-queues.md`](../01-single-tool-patterns/09-langgraph-long-running-agents-with-queues.md)

---

**Navigation:** [Prev: Versioning Models, Prompts, Indices & Schemas](./07-versioning-models-prompts-indices-and-schemas.md) | [Module Index](./README.md) | [Next: Security](./09-security.md)
