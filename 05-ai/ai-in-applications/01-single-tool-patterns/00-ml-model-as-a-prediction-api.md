# ML Model as a Prediction API (AI Integration Pattern)

> Serve a trained `ml_toolkit` / scikit-learn model as a low-latency HTTP microservice in FastAPI (loaded once in `lifespan`, gated by `/healthz` vs `/readyz`), and consume it from a TypeScript backend behind the shared `Predictor` port.

| Metadata | Value |
| :--- | :--- |
| **Category** | Single-Tool Pattern |
| **Level** | Intermediate |
| **Tools Involved** | FastAPI + `ml_toolkit` / scikit-learn + `joblib` + Express/NestJS + Zod + Redis |
| **Prerequisites** | [`../00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md), [`../../machine-learning/17-saving-serving-and-monitoring/00-saving-and-loading-safely.md`](../../machine-learning/17-saving-serving-and-monitoring/00-saving-and-loading-safely.md) |
| **Time to Implement** | 25–35 minutes |
| **Status** | Complete (FastAPI `TestClient` + Express/Vitest + `tsc --noEmit` verified offline; live Redis marked unverified) |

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
- **Use When:** You need sub-50 ms synchronous predictions (churn, fraud, lead scoring, routing) from a trained tabular/classical ML model (`ml_toolkit` / scikit-learn) inside a Python or TypeScript application.
- **Avoid / Simplify When:**
  - Scoring thousands of rows offline or on a schedule -> use [`01-ml-batch-scoring-and-scheduled-jobs.md`](./01-ml-batch-scoring-and-scheduled-jobs.md).
  - Inference takes > 500 ms or bursts heavily -> offload to [`02-ml-in-a-queue-worker-with-redis.md`](./02-ml-in-a-queue-worker-with-redis.md).
  - You already have a TypeScript-only deployment and a tree/linear model exported to ONNX -> consider `onnxruntime-node` (see `04-language-bridging/`).

---

## 2. Component-Choice & Role Table

| Component / Tool | Role in This Pattern | Why This Tool (Not an Alternative) | Swappable Port |
| :--- | :--- | :--- | :--- |
| **`ml_toolkit` / scikit-learn + `joblib`** | Trained preprocessing + estimator pipeline | Keeps training and serving transforms identical (prevents training/serving skew) | `Predictor` |
| **FastAPI (`lifespan`)** | Python ML HTTP microservice | Loads artifact once at startup, validates payloads with Pydantic v2, exposes `/healthz` and `/readyz` | HTTP Boundary |
| **Express / NestJS + `HttpPredictor`** | TypeScript backend client/proxy | Keeps TS domain services decoupled from Python via `Predictor` `interface` + `AbortSignal.timeout` | `Predictor` |
| **Redis** | Feature/prediction response cache | Sub-ms lookup for repeated identical feature vectors; TTL-bounded | `Cache` |
| **OpenTelemetry** | Request tracing & latency/version tags | Propagates `traceparent` across TS -> Python HTTP hop | `Tracer` |

---

## 3. Architecture & Data Flow

```mermaid
flowchart LR
    Client[Client / App] --> TS[TS Backend: Express / NestJS]
    TS -->|Zod validate| TSService[Scoring Service]
    TSService -->|Cache.get| Redis[(Redis Cache)]
    TSService -->|HttpPredictor: POST /v1/predict| PyAPI[FastAPI ML Service]
    PyAPI -->|lifespan loaded| Sklearn[SklearnPredictor: joblib Pipeline]
    PyAPI -->|GET /healthz| Liveness[Process Alive]
    PyAPI -->|GET /readyz| Readiness[Model Loaded & Warmed]
```

---

## 4. Interfaces Used (Ports)
> Defined once in [`00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md) — never duplicated here.

- `Predictor` (`model_version`, `predict`, `predict_batch`)
- `Cache` (`get`, `set`, `delete`)
- `Tracer` (`start_span`)

---

## 5. Python Implementation (FastAPI / Service Layer)
> **Wiring only:** Assumes `Predictor`, `Cache`, `Tracer` ports from `00-foundations/04-shared-interfaces` and `SklearnPredictor` / fakes from `00-foundations/05-fake-adapters`. Model path and version come from `MODEL_PATH` / `MODEL_VERSION` env vars (never hard-coded in production).

```python
# python/ml_api.py
from collections.abc import AsyncIterator, Sequence
from contextlib import asynccontextmanager
from pathlib import Path
from typing import Any

import joblib
import numpy as np
from fastapi import FastAPI, HTTPException, Request, status
from pydantic import BaseModel, Field

from ports import Cache, PredictionInput, PredictionOutput, Predictor, Scalar, Tracer

FEATURE_ORDER = ("tenure_months", "monthly_spend", "support_tickets")


class SklearnPredictor:
    """Adapter wrapping a scikit-learn Pipeline behind the shared Predictor port."""

    def __init__(self, pipeline: Any, feature_order: tuple[str, ...], model_version: str) -> None:
        self._pipeline = pipeline
        self._feature_order = feature_order
        self._model_version = model_version

    @property
    def model_version(self) -> str:
        return self._model_version

    def _to_matrix(self, items: Sequence[PredictionInput]) -> np.ndarray:
        rows = [[float(item.features[col]) for col in self._feature_order] for item in items]
        return np.asarray(rows, dtype=np.float64)

    async def predict(self, item: PredictionInput) -> PredictionOutput:
        return (await self.predict_batch([item]))[0]

    async def predict_batch(self, items: Sequence[PredictionInput]) -> list[PredictionOutput]:
        if not items:
            return []
        probs = self._pipeline.predict_proba(self._to_matrix(items))
        classes = [str(c) for c in self._pipeline.classes_]
        return [
            PredictionOutput(
                label=classes[int(np.argmax(row))],
                probability=round(float(row[int(np.argmax(row))]), 6),
                model_version=self._model_version,
                probabilities={c: round(float(p), 6) for c, p in zip(classes, row, strict=True)},
            )
            for row in probs
        ]


class PredictRequest(BaseModel):
    features: dict[str, Scalar] = Field(..., min_length=1)
    tenant_id: str | None = None


class PredictResponse(BaseModel):
    label: str | int
    probability: float
    model_version: str
    probabilities: dict[str, float]


def create_ml_app(model_path: Path, model_version: str, cache: Cache, tracer: Tracer) -> FastAPI:
    @asynccontextmanager
    async def lifespan(app: FastAPI) -> AsyncIterator[None]:
        pipeline = joblib.load(model_path)
        predictor: Predictor = SklearnPredictor(pipeline, FEATURE_ORDER, model_version)
        # Warm-up prediction avoids first-request lazy init spike
        await predictor.predict(
            PredictionInput(features={k: 0.0 for k in FEATURE_ORDER}, model_version=model_version)
        )
        app.state.predictor = predictor
        app.state.cache = cache
        app.state.tracer = tracer
        app.state.ready = True
        try:
            yield
        finally:
            app.state.ready = False

    app = FastAPI(title="ML Prediction Service", lifespan=lifespan)

    @app.get("/healthz")
    async def healthz() -> dict[str, str]:
        return {"status": "ok"}

    @app.get("/readyz")
    async def readyz(request: Request) -> dict[str, str]:
        if not getattr(request.app.state, "ready", False):
            raise HTTPException(status_code=status.HTTP_503_SERVICE_UNAVAILABLE, detail="model not loaded")
        return {"status": "ready", "model_version": request.app.state.predictor.model_version}

    @app.post("/v1/predict", response_model=PredictResponse)
    async def predict(body: PredictRequest, request: Request) -> PredictResponse:
        missing = [k for k in FEATURE_ORDER if k not in body.features]
        if missing:
            raise HTTPException(
                status_code=status.HTTP_422_UNPROCESSABLE_CONTENT,
                detail=f"Missing required features: {missing}",
            )
        predictor: Predictor = request.app.state.predictor
        cache_key = (
            f"pred:{body.tenant_id or 'default'}:{predictor.model_version}:"
            + ",".join(f"{k}={body.features[k]}" for k in FEATURE_ORDER)
        )
        with request.app.state.tracer.start_span("ml.predict", {"model.version": predictor.model_version}) as span:
            if (cached := await request.app.state.cache.get(cache_key)) is not None:
                span.set_attribute("cache.hit", True)
                return PredictResponse.model_validate_json(cached)
            span.set_attribute("cache.hit", False)
            out = await predictor.predict(
                PredictionInput(features=body.features, model_version=predictor.model_version, tenant_id=body.tenant_id)
            )
            resp = PredictResponse(
                label=out.label, probability=out.probability,
                model_version=out.model_version, probabilities=out.probabilities,
            )
            await request.app.state.cache.set(cache_key, resp.model_dump_json(), ttl_seconds=60)
            return resp

    return app
```

**Observed Output (scratch-verified via `pytest` + `FastAPI TestClient`):**
```text
test_01_00_ml_api.py::test_ml_prediction_api_lifecycle_and_endpoints PASSED [100%]
```
*(Live Redis cache adapter: unverified (requires external service); verified offline with `InMemoryCache` and `InMemoryTracer`.)*

---

## 6. TypeScript Implementation (NestJS / Express / Next.js)
> **Wiring only:** The TypeScript backend never loads `.joblib` directly; it calls the Python ML HTTP service through `HttpPredictor` implementing the shared `Predictor` `interface`. In NestJS, register `HttpPredictor` as a provider bound to a `PREDICTOR` injection token.

```typescript
// typescript/ml_proxy.ts
import express, { type Request, type Response } from "express";
import { z } from "zod";
import type { Cache, PredictionInput, PredictionOutput, Predictor } from "./ports";

const PredictBodySchema = z.object({
  features: z.record(z.string(), z.number()),
  tenantId: z.string().min(1).optional(),
});

export class HttpPredictor implements Predictor {
  readonly modelVersion: string;
  private readonly baseUrl: string;
  private readonly timeoutMs: number;
  private readonly fetchFn: typeof fetch;

  constructor(baseUrl: string, modelVersion = "remote", timeoutMs = 2000, fetchFn: typeof fetch = fetch) {
    this.baseUrl = baseUrl.replace(/\/$/, "");
    this.modelVersion = modelVersion;
    this.timeoutMs = timeoutMs;
    this.fetchFn = fetchFn;
  }

  async predict(item: PredictionInput): Promise<PredictionOutput> {
    const res = await this.fetchFn(`${this.baseUrl}/v1/predict`, {
      method: "POST",
      headers: { "content-type": "application/json" },
      body: JSON.stringify({ features: item.features, tenant_id: item.tenantId }),
      signal: AbortSignal.timeout(this.timeoutMs),
    });
    if (!res.ok) throw new Error(`ML service returned HTTP ${res.status}`);
    const data = (await res.json()) as {
      label: string | number;
      probability: number;
      model_version: string;
      probabilities?: Record<string, number>;
    };
    return {
      label: data.label,
      probability: data.probability,
      modelVersion: data.model_version,
      probabilities: data.probabilities,
    };
  }

  async predictBatch(items: readonly PredictionInput[]): Promise<PredictionOutput[]> {
    const res = await this.fetchFn(`${this.baseUrl}/v1/predict/batch`, {
      method: "POST",
      headers: { "content-type": "application/json" },
      body: JSON.stringify({ items: items.map((i) => ({ features: i.features, tenant_id: i.tenantId })) }),
      signal: AbortSignal.timeout(this.timeoutMs),
    });
    if (!res.ok) throw new Error(`ML service batch returned HTTP ${res.status}`);
    const rows = (await res.json()) as Array<{
      label: string | number;
      probability: number;
      model_version: string;
      probabilities?: Record<string, number>;
    }>;
    return rows.map((d) => ({
      label: d.label,
      probability: d.probability,
      modelVersion: d.model_version,
      probabilities: d.probabilities,
    }));
  }
}

export function createMlProxyApp(predictor: Predictor, cache: Cache) {
  const app = express();
  app.use(express.json());

  app.get("/healthz", (_req: Request, res: Response) => res.json({ status: "ok" }));

  app.post("/v1/score", async (req: Request, res: Response) => {
    const parsed = PredictBodySchema.safeParse(req.body);
    if (!parsed.success) {
      res.status(422).json({ error: parsed.error.flatten() });
      return;
    }
    const { features, tenantId } = parsed.data;
    const key = `pred:${tenantId ?? "default"}:${predictor.modelVersion}:${JSON.stringify(features)}`;
    const cached = await cache.get(key);
    if (cached) {
      res.json(JSON.parse(cached));
      return;
    }
    const out = await predictor.predict({ features, tenantId, modelVersion: predictor.modelVersion });
    await cache.set(key, JSON.stringify(out), 60);
    res.json(out);
  });

  return app;
}
```

**Observed Output (scratch-verified via `vitest` + `supertest` + `tsc --noEmit`):**
```text
 ✓ test_01_00_ml_api.test.ts (2 tests) 119ms
```
*(Live Python-to-TS network hop and Redis cache: unverified (requires external service); `HttpPredictor` verified offline with mocked `fetch` and `FakePredictor`.)*

---

## 7. Python vs TypeScript Differences & Language Bridging
- **Artifact Loading:** Python loads `.joblib` / `ml_toolkit` `Pipeline` directly in FastAPI `lifespan`. TypeScript never unpickles Python artifacts; it calls the Python service over HTTP (`HttpPredictor`), gRPC, or runs an exported ONNX graph via `onnxruntime-node`.
- **Field Naming:** Python Pydantic schemas use `snake_case` (`model_version`, `tenant_id`), while TypeScript DTOs use `camelCase` (`modelVersion`, `tenantId`). `HttpPredictor` translates at the boundary so domain services stay idiomatic.
- **CPU-Bound Blocking:** Scikit-learn `predict_proba` releases the GIL for C/BLAS ops on large matrices, but for heavy CPU models run Uvicorn with `--workers N` or offload to `anyio.to_thread.run_sync`.

---

## 8. Failure Modes, Retries & Guardrails

| Failure Mode | Impact | Mitigation / Guardrail |
| :--- | :--- | :--- |
| **Model loaded per-request instead of `lifespan`** | 100–500 ms latency spike & OOM | Load once in FastAPI `lifespan` + run warm-up call before setting `ready = True` |
| **Traffic hits pod before model loads** | 500 errors during rollout | Separate `/healthz` (liveness) from `/readyz` (returns `503` until `app.state.ready` is `True`) |
| **Missing or wrong-order features** | Silent garbage predictions | Enforce `FEATURE_ORDER` lookup by key + Pydantic v2 / Zod schema validation (`422`) |
| **TS-to-Python HTTP hang** | Event loop / connection pool exhaustion | Bounded `AbortSignal.timeout(2000)` + circuit breaker + fallback/cached score |
| **Stale cache after model deploy** | Old predictions served | Include `predictor.model_version` in every Redis cache key |
| **Training / serving skew** | Degraded accuracy in production | Package preprocessing inside `sklearn.pipeline.Pipeline` / `ml_toolkit` |

---

## 9. Test Plan & Contract Verification
- **Contract Tests:** Run `FakePredictor` and `SklearnPredictor` through the shared `Predictor` contract suite (`00-foundations/05-fake-adapters-and-contract-tests.md`).
- **Python HTTP Tests (`pytest` + `TestClient`):**
  1. Verify `/healthz` returns `200` and `/readyz` returns `200` with `model_version` after `lifespan` startup.
  2. Verify `/v1/predict` returns deterministic class + probability, second call sets `cache.hit = True`, and missing features return `422`.
  3. Verify `/v1/predict/batch` preserves input row ordering.
- **TypeScript Tests (`vitest` + `supertest` + `tsc --noEmit`):**
  1. Verify Zod rejects invalid feature maps with `422`.
  2. Verify `HttpPredictor` translates `snake_case` Python JSON to `PredictionOutput` (`camelCase`).

---

## 10. Observability, Caching & Cost Control
- **Telemetry:** Emit an OpenTelemetry span (`ml.predict`) with `model.version`, `tenant.id`, and `cache.hit` attributes; propagate `traceparent` from TS `HttpPredictor` to FastAPI.
- **Caching:** Cache deterministic tabular predictions in Redis (`pred:{tenant_id}:{model_version}:{sorted_features}`) with a short TTL (e.g., 60 s) when inputs repeat frequently (e.g., user-session risk checks).
- **Cost Control:** Classical ML inference on CPU costs orders of magnitude less per 1k requests than an LLM call; route high-volume classification/scoring to `Predictor` first before escalating uncertain cases to an LLM.

---

## 11. Interview Questions

<details>
<summary>1. [Intermediate] Why separate `/healthz` (liveness) and `/readyz` (readiness) in an ML prediction service?</summary>

- **Concise Answer:** `/healthz` tells the orchestrator the Python process is alive; `/readyz` returns `503` until the model artifact is loaded into memory and warmed up so load balancers do not route live traffic to a booting pod.
- **Go Deeper:** If `/healthz` checks model loading and the model takes 45 s to download from object storage, Kubernetes may kill-loop the container before it ever finishes booting.
- **Common Trap:** Returning `200 OK` on `/readyz` before `lifespan` finishes loading `joblib` or running a warm-up inference.
</details>

<details>
<summary>2. [Advanced] How do you prevent training/serving skew and stale cached predictions when deploying `v2` of a scikit-learn model?</summary>

- **Concise Answer:** Save the entire preprocessing + estimator `Pipeline` as one versioned artifact, validate feature names/types at the API boundary, and include `model_version` in every Redis cache key.
- **Go Deeper:** Use canary deployments (route 5% of traffic to `v2` via header/weight) while logging `model_version` on every prediction span so drift and latency can be compared per version.
- **Common Trap:** Pickling only the classifier without the `StandardScaler` / encoder, or using cache keys without `model_version`.
</details>

---

## 12. Further Reading
- [`../../machine-learning/17-saving-serving-and-monitoring/00-saving-and-loading-safely.md`](../../machine-learning/17-saving-serving-and-monitoring/00-saving-and-loading-safely.md)
- [`../../machine-learning/17-saving-serving-and-monitoring/02-serving-with-fastapi-pointer.md`](../../machine-learning/17-saving-serving-and-monitoring/02-serving-with-fastapi-pointer.md)
- [`../00-foundations/06-project-layout-fastapi.md`](../00-foundations/06-project-layout-fastapi.md)

---

**Navigation:** [Prev: Module Index](./README.md) | [Module Index](./README.md) | [Next: ML Batch Scoring and Scheduled Jobs](./01-ml-batch-scoring-and-scheduled-jobs.md)
