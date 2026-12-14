# ML Batch Scoring and Scheduled Jobs (AI Integration Pattern)

> Score large datasets offline or on a cron schedule in bounded chunks with idempotent chunk/output keys, exposed via a `202 Accepted` trigger-and-poll API for Python and TypeScript backends.

| Metadata | Value |
| :--- | :--- |
| **Category** | Single-Tool Pattern |
| **Level** | Intermediate |
| **Tools Involved** | `ml_toolkit` / scikit-learn + FastAPI `BackgroundTasks` / Cron + Express/NestJS + Redis |
| **Prerequisites** | [`../00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md), [`../../machine-learning/17-saving-serving-and-monitoring/03-batch-scoring.md`](../../machine-learning/17-saving-serving-and-monitoring/03-batch-scoring.md) |
| **Time to Implement** | 30–40 minutes |
| **Status** | Complete (FastAPI `TestClient` + Express/Vitest + `tsc --noEmit` verified offline; live Redis/Postgres/cron scheduler marked unverified) |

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
- **Use When:** You need to score thousands to millions of records (nightly churn risk, daily lead scoring, weekly anomaly sweeps) where throughput and restartability matter more than single-request latency.
- **Avoid / Simplify When:**
  - A user is waiting synchronously for one prediction -> use [`00-ml-model-as-a-prediction-api.md`](./00-ml-model-as-a-prediction-api.md).
  - Individual jobs arrive continuously from user actions and need distributed worker retries -> use [`02-ml-in-a-queue-worker-with-redis.md`](./02-ml-in-a-queue-worker-with-redis.md).

---

## 2. Component-Choice & Role Table

| Component / Tool | Role in This Pattern | Why This Tool (Not an Alternative) | Swappable Port |
| :--- | :--- | :--- | :--- |
| **`Predictor.predict_batch`** | Vectorized chunk inference | Amortizes matrix conversion and model overhead across `chunk_size` rows | `Predictor` |
| **Redis** | Idempotent chunk/status checkpointing | Prevents re-scoring completed chunks on retry; serves fast `GET /v1/batch-jobs/:id` polls | `Cache` |
| **Postgres / Object Store** | Durable scored output sink | Stores `score:{tenant_id}:{entity_id}:{model_version}` records for downstream queries | `DocumentStore` |
| **Cron / K8s `CronJob` / BullMQ Repeatable** | Scheduled trigger | Decouples schedule cadence from the scoring worker logic | Trigger Boundary |
| **OpenTelemetry** | Batch job span & chunk metrics | Tracks `job.id`, `model.version`, and chunk failure rates | `Tracer` |

---

## 3. Architecture & Data Flow

```mermaid
flowchart LR
    Cron[Cron / TS Trigger Client] -->|POST /v1/batch-jobs| API[FastAPI / Express API]
    API -->|202 Accepted + job_id| Cron
    API -->|Schedule chunks| Runner[Batch Runner]
    Runner -->|Check chunk key| Redis[(Redis Cache)]
    Runner -->|predict_batch| Pred[Predictor]
    Runner -->|Idempotent upsert| Sink[(DocumentStore / DB)]
    Cron -->|GET /v1/batch-jobs/:id| API
```

---

## 4. Interfaces Used (Ports)
> Defined once in [`00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md) — never duplicated here.

- `Predictor` (`model_version`, `predict_batch`)
- `Cache` (`get`, `set`)
- `DocumentStore` (`put`, `get`)
- `Tracer` (`start_span`)

---

## 5. Python Implementation (FastAPI / Service Layer)
> **Wiring only:** Assumes ports/fakes from `00-foundations/04-shared-interfaces` and `05-fake-adapters`. Uses `chunked(...)` with idempotent chunk keys (`batch:{tenant_id}:{job_id}:chunk:{idx}:{model_version}`) so retries skip completed chunks.

```python
# python/ml_batch_service.py
import json
from collections.abc import Sequence
from dataclasses import asdict
from typing import Any

from fastapi import BackgroundTasks, FastAPI, HTTPException, status
from pydantic import BaseModel, Field

from ports import Cache, Document, DocumentStore, PredictionInput, Predictor, Scalar, Tracer


def chunked(items: Sequence[Any], size: int) -> list[list[Any]]:
    return [list(items[i : i + size]) for i in range(0, len(items), size)]


class BatchRow(BaseModel):
    entity_id: str
    features: dict[str, Scalar]


class BatchJobRequest(BaseModel):
    job_id: str
    tenant_id: str
    chunk_size: int = Field(default=100, ge=1, le=500)
    rows: list[BatchRow] = Field(..., min_length=1)


class BatchJobStatus(BaseModel):
    job_id: str
    tenant_id: str
    status: str
    total_rows: int
    scored_rows: int
    chunks_completed: int
    model_version: str


async def run_batch_scoring(
    req: BatchJobRequest,
    predictor: Predictor,
    cache: Cache,
    doc_store: DocumentStore,
    tracer: Tracer,
) -> BatchJobStatus:
    status_key = f"batch:{req.tenant_id}:{req.job_id}:status"
    chunks = chunked(req.rows, req.chunk_size)
    scored_total = 0
    chunks_done = 0

    with tracer.start_span(
        "ml.batch_score",
        {"job.id": req.job_id, "tenant.id": req.tenant_id, "model.version": predictor.model_version},
    ):
        for idx, chunk in enumerate(chunks):
            chunk_key = f"batch:{req.tenant_id}:{req.job_id}:chunk:{idx}:{predictor.model_version}"
            if await cache.get(chunk_key) is not None:
                scored_total += len(chunk)
                chunks_done += 1
                continue

            inputs = [
                PredictionInput(features=r.features, model_version=predictor.model_version, tenant_id=req.tenant_id)
                for r in chunk
            ]
            outputs = await predictor.predict_batch(inputs)
            docs = [
                Document(
                    id=f"score:{req.tenant_id}:{row.entity_id}:{predictor.model_version}",
                    content=json.dumps(asdict(out)),
                    metadata={"job_id": req.job_id, "chunk": idx},
                    tenant_id=req.tenant_id,
                )
                for row, out in zip(chunk, outputs, strict=True)
            ]
            await doc_store.put(docs)
            await cache.set(chunk_key, "done", ttl_seconds=86_400)
            scored_total += len(chunk)
            chunks_done += 1

        final_status = BatchJobStatus(
            job_id=req.job_id, tenant_id=req.tenant_id, status="completed",
            total_rows=len(req.rows), scored_rows=scored_total,
            chunks_completed=chunks_done, model_version=predictor.model_version,
        )
        await cache.set(status_key, final_status.model_dump_json(), ttl_seconds=86_400)
        return final_status


def create_batch_app(predictor: Predictor, cache: Cache, doc_store: DocumentStore, tracer: Tracer) -> FastAPI:
    app = FastAPI(title="ML Batch Scoring API")

    @app.post("/v1/batch-jobs", status_code=status.HTTP_202_ACCEPTED, response_model=BatchJobStatus)
    async def submit_batch(body: BatchJobRequest, background_tasks: BackgroundTasks) -> BatchJobStatus:
        status_key = f"batch:{body.tenant_id}:{body.job_id}:status"
        if (existing := await cache.get(status_key)) is not None:
            return BatchJobStatus.model_validate_json(existing)

        queued = BatchJobStatus(
            job_id=body.job_id, tenant_id=body.tenant_id, status="queued",
            total_rows=len(body.rows), scored_rows=0, chunks_completed=0,
            model_version=predictor.model_version,
        )
        await cache.set(status_key, queued.model_dump_json(), ttl_seconds=86_400)
        background_tasks.add_task(run_batch_scoring, body, predictor, cache, doc_store, tracer)
        return queued

    @app.get("/v1/batch-jobs/{job_id}", response_model=BatchJobStatus)
    async def get_batch_status(job_id: str, tenant_id: str) -> BatchJobStatus:
        raw = await cache.get(f"batch:{tenant_id}:{job_id}:status")
        if raw is None:
            raise HTTPException(status_code=404, detail="job not found")
        return BatchJobStatus.model_validate_json(raw)

    return app
```

**Observed Output (scratch-verified via `pytest` + `FastAPI TestClient`):**
```text
test_01_01_ml_batch.py::test_batch_scoring_chunked_and_idempotent PASSED [ 66%]
```
*(Live Redis/Postgres/cron scheduler: unverified (requires external service); verified offline with `FakePredictor`, `InMemoryCache`, `_InMemoryDocumentStore`, and `InMemoryTracer`.)*

---

## 6. TypeScript Implementation (NestJS / Express / Next.js)
> **Wiring only:** TypeScript backends typically trigger scheduled/batch jobs (`POST /v1/batch-jobs`) and poll status (`GET /v1/batch-jobs/:jobId`), delegating `Predictor.predictBatch` to the Python ML service (`HttpPredictor`).

```typescript
// typescript/ml_batch_trigger.ts
import express, { type Request, type Response } from "express";
import { z } from "zod";
import type { Cache, Predictor } from "./ports";

const BatchTriggerSchema = z.object({
  jobId: z.string().min(1),
  tenantId: z.string().min(1),
  chunkSize: z.number().int().min(1).max(500).default(100),
  rows: z.array(z.object({ entityId: z.string().min(1), features: z.record(z.string(), z.number()) })).min(1),
});

interface BatchStatus {
  jobId: string;
  tenantId: string;
  status: "queued" | "completed";
  totalRows: number;
  scoredRows: number;
  chunksCompleted: number;
  modelVersion: string;
}

export function createBatchTriggerApp(predictor: Predictor, cache: Cache) {
  const app = express();
  app.use(express.json());

  app.post("/v1/batch-jobs", async (req: Request, res: Response) => {
    const parsed = BatchTriggerSchema.safeParse(req.body);
    if (!parsed.success) {
      res.status(422).json({ error: parsed.error.flatten() });
      return;
    }
    const { jobId, tenantId, chunkSize, rows } = parsed.data;
    const statusKey = `batch:${tenantId}:${jobId}:status`;
    const existing = await cache.get(statusKey);
    if (existing) {
      res.status(202).json(JSON.parse(existing));
      return;
    }

    let scoredRows = 0;
    let chunksCompleted = 0;
    for (let i = 0; i < rows.length; i += chunkSize) {
      const chunk = rows.slice(i, i + chunkSize);
      const chunkIdx = Math.floor(i / chunkSize);
      const chunkKey = `batch:${tenantId}:${jobId}:chunk:${chunkIdx}:${predictor.modelVersion}`;
      if (!(await cache.get(chunkKey))) {
        await predictor.predictBatch(
          chunk.map((r) => ({ features: r.features, tenantId, modelVersion: predictor.modelVersion })),
        );
        await cache.set(chunkKey, "done", 86400);
      }
      scoredRows += chunk.length;
      chunksCompleted += 1;
    }

    const finalStatus: BatchStatus = {
      jobId, tenantId, status: "completed", totalRows: rows.length,
      scoredRows, chunksCompleted, modelVersion: predictor.modelVersion,
    };
    await cache.set(statusKey, JSON.stringify(finalStatus), 86400);
    res.status(202).json(finalStatus);
  });

  app.get("/v1/batch-jobs/:jobId", async (req: Request, res: Response) => {
    const tenantId = String(req.query.tenantId ?? "");
    const raw = await cache.get(`batch:${tenantId}:${req.params.jobId}:status`);
    if (!raw) {
      res.status(404).json({ error: "job not found" });
      return;
    }
    res.json(JSON.parse(raw));
  });

  return app;
}
```

**Observed Output (scratch-verified via `vitest` + `supertest` + `tsc --noEmit`):**
```text
 ✓ test_01_01_ml_batch.test.ts (1 test) 100ms
```

---

## 7. Python vs TypeScript Differences & Language Bridging
- **Where Execution Lives:** Python runs `predict_batch` close to the data/model (in-process `SklearnPredictor` or Spark/Ray/worker). TypeScript acts as the API gateway or BullMQ repeatable-job scheduler that triggers Python and polls status.
- **Process Lifecycle:** FastAPI `BackgroundTasks` runs in the same process and is lost on pod restart; for jobs taking > 30 s, move chunk execution into a Redis worker ([`02-ml-in-a-queue-worker-with-redis.md`](./02-ml-in-a-queue-worker-with-redis.md)) or Kubernetes `CronJob`.

---

## 8. Failure Modes, Retries & Guardrails

| Failure Mode | Impact | Mitigation / Guardrail |
| :--- | :--- | :--- |
| **OOM on unbounded batch size** | Worker crash mid-job | Enforce `chunk_size <= 500` and stream rows from DB/S3 in pages |
| **Duplicate cron trigger / retry** | Double-billing or duplicate DB rows | Idempotent chunk keys (`batch:{tenant}:{job}:chunk:{idx}:{version}`) + upsert by `score:{tenant}:{entity}:{version}` |
| **Partial batch failure** | Job stuck in `queued`/`running` | Per-chunk checkpointing + dead-letter failed chunks + job TTL/timeout |
| **Cross-tenant data leak** | Tenant A reads Tenant B scores | Scope `status_key`, `chunk_key`, and `DocumentStore` queries by `tenant_id` |

---

## 9. Test Plan & Contract Verification
- **Contract Tests:** Run `FakePredictor` and `SklearnPredictor.predict_batch` against identical multi-row assertions.
- **Python HTTP Tests (`pytest` + `TestClient`):** Verify `202 Accepted` trigger, chunked completion (`scored_rows == 3`, `chunks_completed == 2`), and idempotent re-submission of the same `job_id`.
- **TypeScript Tests (`vitest` + `supertest` + `tsc --noEmit`):** Verify trigger/poll endpoints and chunk-level idempotency.

---

## 10. Observability, Caching & Cost Control
- **Telemetry:** Emit a parent `ml.batch_score` span with `job.id`, `tenant.id`, `model.version`, and `chunks_completed`; log duration per chunk to detect data-size or feature-extraction regressions.
- **Caching:** Store chunk completion flags and job status in Redis with a 24 h TTL (`86_400` s) so status polls never hit the primary database.
- **Cost Control:** Batch scoring saturates vectorized NumPy/BLAS routines, achieving much higher throughput per CPU core than one-row-at-a-time HTTP calls.

---

## 11. Interview Questions

<details>
<summary>1. [Intermediate] How do you make a batch ML scoring job safely restartable after a crash at chunk 42 of 100?</summary>

- **Concise Answer:** Checkpoint each completed chunk in Redis (`batch:{tenant}:{job}:chunk:{idx}:{model_version}`) and write outputs using deterministic idempotent keys (`score:{tenant}:{entity}:{model_version}`) via upsert.
- **Go Deeper:** On restart, the runner iterates all chunks, skips any whose checkpoint key exists, and only scores remaining chunks—preventing duplicate writes and wasted compute.
- **Common Trap:** Storing progress only in in-memory Python variables or appending duplicate rows without a deterministic primary key.
</details>

<details>
<summary>2. [Advanced] When should you move from FastAPI `BackgroundTasks` to a dedicated queue or Kubernetes `CronJob`?</summary>

- **Concise Answer:** Move off `BackgroundTasks` as soon as jobs exceed ~30 seconds, need survival across pod restarts/deploys, or require concurrency limits and retries.
- **Go Deeper:** `BackgroundTasks` shares the web server's event loop/memory; a large `predict_batch` spike can starve `/healthz` or OOM the API pod.
- **Common Trap:** Running multi-minute ML batch jobs inside web server worker processes.
</details>

---

## 12. Further Reading
- [`../../machine-learning/17-saving-serving-and-monitoring/03-batch-scoring.md`](../../machine-learning/17-saving-serving-and-monitoring/03-batch-scoring.md)
- [`../00-foundations/06-project-layout-fastapi.md`](../00-foundations/06-project-layout-fastapi.md)
- [`../00-foundations/07-project-layout-nestjs-and-nextjs.md`](../00-foundations/07-project-layout-nestjs-and-nextjs.md)

---

**Navigation:** [Prev: ML Model as a Prediction API](./00-ml-model-as-a-prediction-api.md) | [Module Index](./README.md) | [Next: ML in a Queue Worker with Redis](./02-ml-in-a-queue-worker-with-redis.md)
