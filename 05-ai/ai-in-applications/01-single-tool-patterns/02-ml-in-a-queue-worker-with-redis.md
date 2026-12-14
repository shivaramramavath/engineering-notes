# ML in a Queue Worker with Redis (AI Integration Pattern)

> Decouple slow or bursty ML inference from HTTP request timeouts by enqueueing jobs into Redis (`arq` / Celery in Python, BullMQ in TypeScript) with `idempotency_key` and W3C `traceparent` propagation, processed by a dedicated Python `Predictor` worker.

| Metadata | Value |
| :--- | :--- |
| **Category** | Single-Tool Pattern |
| **Level** | Intermediate |
| **Tools Involved** | FastAPI + Express/NestJS + Redis (`arq` / Celery / BullMQ) + `ml_toolkit` / scikit-learn |
| **Prerequisites** | [`../00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md), [`./00-ml-model-as-a-prediction-api.md`](./00-ml-model-as-a-prediction-api.md) |
| **Time to Implement** | 30–40 minutes |
| **Status** | Complete (`InMemoryQueue` + `TestClient` + `Vitest` verified offline; live Redis / `arq` / Celery / BullMQ marked unverified) |

---

## Table of Contents
1. [When to Use (and When NOT to Use)](#1-when-to-use-and-when-not-to-use)
2. [Component-Choice & Role Table](#2-component-choice--role-table)
3. [Architecture & Data Flow](#3-architecture--data-flow)
4. [Interfaces Used (Ports)](#4-interfaces-used-ports)
5. [Python Implementation (FastAPI + Worker)](#5-python-implementation-fastapi--worker)
6. [TypeScript Implementation (Express / BullMQ Enqueue)](#6-typescript-implementation-express--bullmq-enqueue)
7. [Python vs TypeScript Differences & Language Bridging](#7-python-vs-typescript-differences--language-bridging)
8. [Failure Modes, Retries & Guardrails](#8-failure-modes-retries--guardrails)
9. [Test Plan & Contract Verification](#9-test-plan--contract-verification)
10. [Observability, Caching & Cost Control](#10-observability-caching--cost-control)
11. [Interview Questions](#11-interview-questions)
12. [Further Reading](#12-further-reading)

---

## 1. When to Use (and When NOT to Use)
- **Use When:** Single ML inference requests take > 300–500 ms (heavy feature pipelines, large ensembles, CPU contention), traffic arrives in spiky bursts, or callers need durable retries without holding HTTP connections open.
- **Avoid / Simplify When:**
  - Inference finishes in < 50 ms and fits inside a standard HTTP request -> use [`00-ml-model-as-a-prediction-api.md`](./00-ml-model-as-a-prediction-api.md).
  - You are scoring a fixed dataset on a nightly cron -> use [`01-ml-batch-scoring-and-scheduled-jobs.md`](./01-ml-batch-scoring-and-scheduled-jobs.md).

---

## 2. Component-Choice & Role Table

| Component / Tool | Role in This Pattern | Why This Tool (Not an Alternative) | Swappable Port |
| :--- | :--- | :--- | :--- |
| **Redis Queue (`arq` / Celery / BullMQ)** | Durable job broker with retries & DLQ | Absorbs traffic bursts, isolates slow CPU inference from API pods | `Queue` |
| **Redis Result Store** | Short-TTL job status & output store | Sub-ms `GET /v1/jobs/{job_id}` polling without DB pressure | `Cache` |
| **Python ML Worker (`Predictor`)** | Executes model inference in-process | Loads model once at worker startup; processes jobs concurrently/safely | `Predictor` |
| **FastAPI / Express API** | Ingress validation + `202 Accepted` | Validates schema, deduplicates via `idempotency_key`, injects `traceparent` | HTTP Boundary |
| **OpenTelemetry** | Cross-queue trace continuity | Propagates `traceparent` from API enqueue into worker `ml.worker.predict` span | `Tracer` |

---

## 3. Architecture & Data Flow

```mermaid
flowchart LR
    Client[Client] -->|POST /v1/predict/async + traceparent| API[FastAPI / Express API]
    API -->|Queue.enqueue + idempotency_key| RedisQ[(Redis Queue: arq / Celery / BullMQ)]
    API -->|202 Accepted + job_id| Client
    RedisQ -->|dequeue| Worker[Python ML Worker]
    Worker -->|predict| Pred[Predictor]
    Worker -->|Cache.set job:id| RedisC[(Redis Result Store)]
    Worker -->|ack| RedisQ
    Client -->|GET /v1/jobs/:id| API
    API -->|Cache.get job:id| RedisC
```

---

## 4. Interfaces Used (Ports)
> Defined once in [`00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md) — never duplicated here.

- `Queue` (`enqueue`, `dequeue`, `ack`)
- `Predictor` (`model_version`, `predict`)
- `Cache` (`get`, `set`)
- `Tracer` (`start_span`)

---

## 5. Python Implementation (FastAPI + Worker)
> **Wiring only:** Assumes `Queue`, `Predictor`, `Cache`, and `Tracer` ports from `00-foundations/04-shared-interfaces`. In production, bind `Queue` to an `arq` or Celery adapter (live Redis/arq/Celery: *unverified (requires external service)*); offline tests use `InMemoryQueue`.

```python
# python/ml_queue_service.py
import json
from dataclasses import asdict

from fastapi import FastAPI, Header, HTTPException, status
from pydantic import BaseModel, Field

from ports import Cache, PredictionInput, Predictor, Queue, Scalar, Tracer


class EnqueuePredictRequest(BaseModel):
    tenant_id: str
    features: dict[str, Scalar] = Field(..., min_length=1)
    idempotency_key: str | None = None


class EnqueueResponse(BaseModel):
    job_id: str
    status: str


class JobResultResponse(BaseModel):
    job_id: str
    status: str
    result: dict[str, object] | None = None


def create_queue_api(queue: Queue, cache: Cache) -> FastAPI:
    app = FastAPI(title="Queued ML API")

    @app.post("/v1/predict/async", status_code=status.HTTP_202_ACCEPTED, response_model=EnqueueResponse)
    async def enqueue_prediction(
        body: EnqueuePredictRequest,
        traceparent: str | None = Header(default=None),
    ) -> EnqueueResponse:
        job_id = await queue.enqueue(
            "ml.predict",
            {"tenant_id": body.tenant_id, "features": body.features},
            idempotency_key=body.idempotency_key,
            traceparent=traceparent,
        )
        if await cache.get(f"job:{job_id}") is None:
            await cache.set(
                f"job:{job_id}",
                json.dumps({"job_id": job_id, "status": "queued", "result": None}),
                ttl_seconds=3600,
            )
        return EnqueueResponse(job_id=job_id, status="queued")

    @app.get("/v1/jobs/{job_id}", response_model=JobResultResponse)
    async def get_job(job_id: str) -> JobResultResponse:
        raw = await cache.get(f"job:{job_id}")
        if raw is None:
            raise HTTPException(status_code=404, detail="job not found")
        return JobResultResponse.model_validate_json(raw)

    return app


async def process_one_job(queue: Queue, predictor: Predictor, cache: Cache, tracer: Tracer) -> bool:
    """Worker handler (wired into arq/Celery in production)."""
    job = await queue.dequeue("ml.predict")
    if job is None:
        return False

    attrs: dict[str, Scalar] = {"job.id": job.id, "model.version": predictor.model_version}
    if job.traceparent:
        attrs["traceparent"] = job.traceparent

    with tracer.start_span("ml.worker.predict", attrs) as span:
        try:
            out = await predictor.predict(
                PredictionInput(
                    features=job.payload["features"],
                    model_version=predictor.model_version,
                    tenant_id=job.payload.get("tenant_id"),
                )
            )
            await cache.set(
                f"job:{job.id}",
                json.dumps({"job_id": job.id, "status": "completed", "result": asdict(out)}),
                ttl_seconds=3600,
            )
            await queue.ack(job.id)
            return True
        except Exception as exc:
            span.record_exception(exc)
            await cache.set(
                f"job:{job.id}",
                json.dumps({"job_id": job.id, "status": "failed", "result": None}),
                ttl_seconds=3600,
            )
            raise
```

**Production `arq` Worker Note (*unverified (requires external service)*):**
- Load `SklearnPredictor` once in `arq` `on_startup(ctx)` and store it on `ctx["predictor"]`; read `job_payload["traceparent"]` to attach the worker span to the originating API trace.

**Observed Output (scratch-verified via `pytest` + `FastAPI TestClient` + `InMemoryQueue`):**
```text
test_01_02_ml_queue.py::test_queued_ml_enqueue_worker_and_poll PASSED    [100%]
```

---

## 6. TypeScript Implementation (Express / BullMQ Enqueue)
> **Wiring only:** In a TypeScript backend, `Queue` is backed by **BullMQ** (`bullmq-otel` for automatic `traceparent` propagation — live Redis/BullMQ: *unverified (requires external service)*). If the ML model lives in Python, the TypeScript worker either calls `HttpPredictor` or enqueues onto a shared Redis queue consumed by Python (`arq`/Celery).

```typescript
// typescript/ml_queue_api.ts
import express, { type Request, type Response } from "express";
import { z } from "zod";
import type { Cache, Predictor, Queue, Tracer } from "./ports";

const EnqueueSchema = z.object({
  tenantId: z.string().min(1),
  features: z.record(z.string(), z.number()),
  idempotencyKey: z.string().min(1).optional(),
});

export function createQueueApiApp(queue: Queue, cache: Cache) {
  const app = express();
  app.use(express.json());

  app.post("/v1/predict/async", async (req: Request, res: Response) => {
    const parsed = EnqueueSchema.safeParse(req.body);
    if (!parsed.success) {
      res.status(422).json({ error: parsed.error.flatten() });
      return;
    }
    const traceparent = req.header("traceparent");
    const jobId = await queue.enqueue(
      "ml.predict",
      { tenantId: parsed.data.tenantId, features: parsed.data.features },
      { idempotencyKey: parsed.data.idempotencyKey, traceparent },
    );
    if (!(await cache.get(`job:${jobId}`))) {
      await cache.set(`job:${jobId}`, JSON.stringify({ jobId, status: "queued", result: null }), 3600);
    }
    res.status(202).json({ jobId, status: "queued" });
  });

  app.get("/v1/jobs/:jobId", async (req: Request, res: Response) => {
    const raw = await cache.get(`job:${req.params.jobId}`);
    if (!raw) {
      res.status(404).json({ error: "job not found" });
      return;
    }
    res.json(JSON.parse(raw));
  });

  return app;
}

export async function runOneMlWorkerJob(
  queue: Queue,
  predictor: Predictor,
  cache: Cache,
  tracer: Tracer,
): Promise<boolean> {
  const job = await queue.dequeue("ml.predict");
  if (!job) return false;

  const span = tracer.startSpan("ml.worker.predict", {
    "job.id": job.id,
    "model.version": predictor.modelVersion,
    ...(job.traceparent ? { traceparent: job.traceparent } : {}),
  });
  try {
    const out = await predictor.predict({
      features: job.payload.features as Record<string, number>,
      tenantId: String(job.payload.tenantId),
      modelVersion: predictor.modelVersion,
    });
    await cache.set(`job:${job.id}`, JSON.stringify({ jobId: job.id, status: "completed", result: out }), 3600);
    await queue.ack(job.id);
    return true;
  } catch (err) {
    span.recordException(err);
    throw err;
  } finally {
    span.end();
  }
}
```

**Observed Output (scratch-verified via `vitest` + `supertest` + `tsc --noEmit` + `InMemoryQueue`):**
```text
 ✓ test_01_02_ml_queue.test.ts (1 test) 111ms
```

---

## 7. Python vs TypeScript Differences & Language Bridging
- **Cross-Language Queueing:** BullMQ uses Redis Streams/Hashes with a BullMQ-specific job structure, while `arq` and Celery use Python-specific Redis keys/JSON formats. For TS-enqueue -> Python-worker, either:
  1. Have the TS BullMQ worker call the Python ML FastAPI service via `HttpPredictor`, **or**
  2. Enqueue a plain JSON message into a shared Redis list/stream (`LPUSH` / `XADD`) or have TS call Python's `POST /v1/predict/async` endpoint.
- **Trace Propagation:** `bullmq-otel` / `opentelemetry-instrumentation-celery` automate context injection; with `arq`, pass `traceparent` explicitly in the job payload (as shown above).

---

## 8. Failure Modes, Retries & Guardrails

| Failure Mode | Impact | Mitigation / Guardrail |
| :--- | :--- | :--- |
| **Client retries `POST /v1/predict/async`** | Duplicate ML jobs & wasted worker CPU | Deduplicate on `idempotency_key` inside `Queue.enqueue` |
| **Poison-pill payload crashes worker** | Infinite retry loop | Cap `max_attempts` (e.g., 3) with exponential backoff -> move to Dead-Letter Queue (DLQ) |
| **Large raw payload inside Redis** | Redis memory exhaustion | Store large inputs in `DocumentStore` (S3/Postgres) and pass only `doc_id` in the queue payload |
| **Orphaned `queued` status on worker crash** | Client polls forever | Set job TTL in Redis (`3600` s) + worker visibility timeout / heartbeat |

---

## 9. Test Plan & Contract Verification
- **Contract Tests:** Verify `InMemoryQueue` and production Redis queue adapters satisfy `idempotency_key` deduplication, `traceparent` preservation, and `ack`.
- **Offline End-to-End Tests (`pytest` + `vitest`):**
  1. `POST /v1/predict/async` returns `202` with `job_id`.
  2. Re-sending with the same `idempotency_key` returns the same `job_id`.
  3. Worker dequeues, runs `FakePredictor`, records `traceparent` on `InMemoryTracer`, writes `completed` to `InMemoryCache`, and calls `ack`.
  4. `GET /v1/jobs/{job_id}` returns `completed` and `model_version`.

---

## 10. Observability, Caching & Cost Control
- **Telemetry:** Propagate W3C `traceparent` across the queue boundary so API enqueue latency, queue wait time, and worker inference time appear in one distributed trace.
- **Caching:** Store completed job results in Redis (`job:{job_id}`) with a bounded TTL (`3600` s) and optionally cache feature-hash predictions (`pred:...`) so identical queued requests short-circuit.
- **Cost Control:** Autoscale ML worker replicas on Redis queue depth (`LLEN` / BullMQ waiting count) rather than keeping idle GPU/high-CPU pods provisioned 24/7.

---

## 11. Interview Questions

<details>
<summary>1. [Intermediate] Why pass an `idempotency_key` and `traceparent` when enqueueing an ML job?</summary>

- **Concise Answer:** `idempotency_key` prevents duplicate jobs when clients or gateways retry `POST /v1/predict/async`; `traceparent` links the asynchronous worker span back to the originating HTTP request trace.
- **Go Deeper:** Without `idempotency_key`, a network blip after `202` enqueue causes double work; without `traceparent`, queue-wait and worker errors are invisible in distributed traces.
- **Common Trap:** Relying on random UUIDs generated inside the server instead of a client-supplied `idempotency_key`.
</details>

<details>
<summary>2. [Advanced] How should a TypeScript (BullMQ) backend trigger a Python (`ml_toolkit`) model asynchronously?</summary>

- **Concise Answer:** Either have the BullMQ worker call the Python FastAPI ML service via `HttpPredictor` (cleanest separation), or have the TS API call Python's `POST /v1/predict/async` which enqueues into `arq`/Celery.
- **Go Deeper:** Mixing BullMQ's internal Redis key format with a custom Python consumer is brittle across BullMQ upgrades; keeping each queue owned by one language runtime avoids schema coupling.
- **Common Trap:** Writing a custom Python parser for BullMQ's Lua-managed Redis keys instead of bridging at HTTP/gRPC or a shared Redis Stream contract.
</details>

---

## 12. Further Reading
- [`../00-foundations/06-project-layout-fastapi.md`](../00-foundations/06-project-layout-fastapi.md)
- [`../00-foundations/07-project-layout-nestjs-and-nextjs.md`](../00-foundations/07-project-layout-nestjs-and-nextjs.md)
- [`../../machine-learning/17-saving-serving-and-monitoring/02-serving-with-fastapi-pointer.md`](../../machine-learning/17-saving-serving-and-monitoring/02-serving-with-fastapi-pointer.md)

---

**Navigation:** [Prev: ML Batch Scoring and Scheduled Jobs](./01-ml-batch-scoring-and-scheduled-jobs.md) | [Module Index](./README.md) | [Next: LangChain Structured Extraction Endpoint](./03-langchain-structured-extraction-endpoint.md)
