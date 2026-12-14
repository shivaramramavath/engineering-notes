# Human Feedback Loops & ML Retraining (AI Integration Pattern)

> Capture user thumbs-up/down and label corrections into a Redis `Queue`, assemble a labeled dataset in a Python worker, retrain an `ml_toolkit` / `scikit-learn` challenger model offline, and promote it only if it passes a champion/challenger gate.

| Metadata | Value |
| :--- | :--- |
| **Category** | Combination Pattern |
| **Level** | Advanced |
| **Tools Involved** | FastAPI + Express + Redis (`Queue`, `Cache`) + `scikit-learn` / `ml_toolkit` (`Predictor`) |
| **Prerequisites** | [`00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md), [`01-single-tool-patterns/02-ml-in-a-queue-worker-with-redis.md`](../01-single-tool-patterns/02-ml-in-a-queue-worker-with-redis.md), [`../../machine-learning/README.md`](../../machine-learning/README.md) |
| **Time to Implement** | 40–55 minutes |
| **Status** | Complete (offline prediction logging, idempotent queue, and scikit-learn champion/challenger gate verified; live Redis/BullMQ/arq/OTLP unverified — requires external service) |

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
- **Use When:** Users provide explicit feedback (thumbs up/down, corrected labels) on live predictions and you need a safe, auditable loop to retrain classical ML models without training-serving skew or silent accuracy regressions.
- **Avoid / Simplify When:** Labels are never corrected or volume is too low (< 50 samples/month) — log feedback to analytics and retrain manually on a schedule.

---

## 2. Component-Choice & Role Table

| Component / Tool | Role in This Pattern | Why This Tool (Not an Alternative) | Swappable Port |
| :--- | :--- | :--- | :--- |
| **Redis (`Cache`)** | Short-lived prediction snapshot (`pred:{prediction_id}`) | Joins user feedback back to exact serving-time `features` without client re-upload | `Cache` |
| **Redis (`Queue`)** | Durable feedback ingestion (`feedback-events`) | Decouples `POST /feedback` (`202 Accepted`) from dataset writes and retraining (`BullMQ` / `arq`) | `Queue` |
| **scikit-learn / `ml_toolkit`** | Offline retraining & champion/challenger evaluation | Reproducible `fit()` + holdout `accuracy_score` / F1 gate (see [`../../machine-learning/README.md`](../../machine-learning/README.md)) | `Predictor` |
| **FastAPI / Express** | `POST /predict` + `POST /feedback` API | Enforces `X-Tenant-Id` ownership and `idempotency_key` deduplication | HTTP Boundary |

---

## 3. Architecture & Data Flow

```mermaid
flowchart LR
    Client -->|"1. POST /predict"| API[FastAPI / Express]
    API -->|"predict()"| Champ[Champion Predictor]
    API -->|"SET pred:{id} (features)"| Cache[(Redis Cache)]
    Client -->|"2. POST /feedback {thumbs}"| API
    API -->|"enqueue(idempotency_key)"| Q[(Redis Queue)]
    Worker[Python Retrain Worker] -->|"dequeue & join label"| DS[(Labeled Dataset)]
    DS -->|"fit(challenger)"| Gate[Champion vs Challenger Gate]
    Gate -->|"if acc >= champ + lift"| Reg[(Active Model Pointer)]
```

---

## 4. Interfaces Used (Ports)
> Defined once in [`00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md) — never duplicated here.

- `Predictor`
- `Queue`
- `Cache`
- `Tracer`

---

## 5. Python Implementation (FastAPI / Service Layer)
> **Wiring only:** Assumes ports/fakes from `00-foundations/04-shared-interfaces` and `05-fake-adapters`.

```python
# python/pattern_14_feedback_retrain.py
import json
import uuid
from dataclasses import dataclass
from typing import Any, Literal

import numpy as np
from fastapi import FastAPI, Header, HTTPException, status
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import accuracy_score

from ports import Cache, PredictionInput, Predictor, Queue, Scalar, Tracer


@dataclass
class LabeledSample:
    features: dict[str, Scalar]
    label: int
    tenant_id: str


@dataclass
class RetrainResult:
    promoted: bool
    champion_accuracy: float
    challenger_accuracy: float
    active_model_version: str


class FeedbackAndRetrainService:
    QUEUE_NAME = "feedback-events"

    def __init__(
        self,
        champion: Predictor,
        queue: Queue,
        cache: Cache,
        tracer: Tracer,
        min_accuracy_lift: float = 0.02,
    ) -> None:
        self._champion = champion
        self._queue = queue
        self._cache = cache
        self._tracer = tracer
        self._min_lift = min_accuracy_lift
        self._dataset: list[LabeledSample] = []
        self._active_version = champion.model_version

    async def predict_and_log(self, tenant_id: str, features: dict[str, Scalar]) -> dict[str, Any]:
        with self._tracer.start_span("ml.predict_and_log", {"tenant.id": tenant_id}):
            out = await self._champion.predict(PredictionInput(features=features, tenant_id=tenant_id))
            prediction_id = f"pred-{uuid.uuid4().hex[:12]}"
            await self._cache.set(
                f"pred:{prediction_id}",
                json.dumps({
                    "tenant_id": tenant_id,
                    "features": dict(features),
                    "predicted_label": out.label,
                    "model_version": out.model_version,
                }),
                ttl_seconds=86400,
            )
            return {
                "prediction_id": prediction_id,
                "label": out.label,
                "probability": out.probability,
                "model_version": self._active_version,
            }

    async def submit_feedback(
        self,
        tenant_id: str,
        user_id: str,
        prediction_id: str,
        thumbs: Literal["up", "down"],
        corrected_label: Literal["positive", "negative"] | None = None,
        traceparent: str | None = None,
    ) -> str:
        raw = await self._cache.get(f"pred:{prediction_id}")
        if raw is None:
            raise HTTPException(status_code=status.HTTP_404_NOT_FOUND, detail="prediction_id not found or expired")
        record = json.loads(raw)
        if record["tenant_id"] != tenant_id:
            raise HTTPException(status_code=status.HTTP_403_FORBIDDEN, detail="prediction belongs to another tenant")
        return await self._queue.enqueue(
            self.QUEUE_NAME,
            {
                "prediction_id": prediction_id,
                "tenant_id": tenant_id,
                "user_id": user_id,
                "thumbs": thumbs,
                "corrected_label": corrected_label,
                "features": record["features"],
                "predicted_label": record["predicted_label"],
            },
            idempotency_key=f"fb:{prediction_id}:{user_id}",
            traceparent=traceparent,
        )

    async def process_feedback_batch(self, max_jobs: int = 100) -> int:
        ingested = 0
        while ingested < max_jobs:
            job = await self._queue.dequeue(self.QUEUE_NAME)
            if job is None:
                break
            p = job.payload
            label_str = (
                p["predicted_label"]
                if p["thumbs"] == "up"
                else (p.get("corrected_label") or ("negative" if p["predicted_label"] == "positive" else "positive"))
            )
            self._dataset.append(LabeledSample(features=p["features"], label=1 if label_str == "positive" else 0, tenant_id=p["tenant_id"]))
            await self._queue.ack(job.id)
            ingested += 1
        return ingested

    async def retrain_and_gate(self, holdout: list[LabeledSample], challenger_version: str = "sklearn-logreg-v2") -> RetrainResult:
        with self._tracer.start_span("ml.retrain_and_gate") as span:
            if len(self._dataset) < 4 or not holdout:
                raise ValueError("insufficient samples for retraining/evaluation")
            x_train = np.array([[float(s.features.get("score_a", 0.0)), float(s.features.get("score_b", 0.0))] for s in self._dataset])
            y_train = np.array([s.label for s in self._dataset])
            challenger_clf = LogisticRegression(random_state=42).fit(x_train, y_train)

            x_hold = np.array([[float(s.features.get("score_a", 0.0)), float(s.features.get("score_b", 0.0))] for s in holdout])
            y_true = [s.label for s in holdout]
            champ_preds = await self._champion.predict_batch([PredictionInput(features=s.features) for s in holdout])
            champ_acc = float(accuracy_score(y_true, [1 if p.label == "positive" else 0 for p in champ_preds]))
            chal_acc = float(accuracy_score(y_true, challenger_clf.predict(x_hold).tolist()))
            promoted = chal_acc >= champ_acc + self._min_lift
            if promoted:
                self._active_version = challenger_version
                await self._cache.set("ml:active_model_version", challenger_version)
            span.set_attribute("ml.champion.accuracy", champ_acc)
            span.set_attribute("ml.challenger.accuracy", chal_acc)
            span.set_attribute("ml.promoted", promoted)
            return RetrainResult(promoted, champ_acc, chal_acc, self._active_version)
```

**Observed Output (scratch-verified):**
```text
test_patterns_12_to_15.py::test_pattern_14_feedback_and_retrain[asyncio] PASSED [ 75%]
```

---

## 6. TypeScript Implementation (NestJS / Express / Next.js)
> **Wiring only:** Assumes ports/fakes from `00-foundations/04-shared-interfaces` and `05-fake-adapters`.

```typescript
// typescript/pattern_14_feedback_capture.ts
import express from "express";
import { z } from "zod";
import type { Cache, Predictor, Queue, Scalar } from "./ports.js";

export function createFeedbackApp(queue: Queue, cache: Cache, predictor: Predictor) {
  const app = express();
  app.use(express.json());

  const FeedbackSchema = z.object({
    predictionId: z.string().min(1),
    userId: z.string().min(1),
    thumbs: z.enum(["up", "down"]),
    correctedLabel: z.enum(["positive", "negative"]).optional(),
  });

  app.post("/predict", async (req, res) => {
    const tenantId = req.header("x-tenant-id");
    if (!tenantId) return res.status(400).json({ error: "missing X-Tenant-Id" });
    const out = await predictor.predict({ features: req.body.features as Record<string, Scalar>, tenantId });
    const predictionId = `pred-${Date.now()}`;
    await cache.set(
      `pred:${predictionId}`,
      JSON.stringify({ tenantId, features: req.body.features, predictedLabel: out.label }),
      86400,
    );
    return res.json({ predictionId, ...out });
  });

  app.post("/feedback", async (req, res) => {
    const tenantId = req.header("x-tenant-id");
    if (!tenantId) return res.status(400).json({ error: "missing X-Tenant-Id" });
    const parsed = FeedbackSchema.safeParse(req.body);
    if (!parsed.success) return res.status(422).json({ error: parsed.error.flatten() });

    const raw = await cache.get(`pred:${parsed.data.predictionId}`);
    if (!raw) return res.status(404).json({ error: "predictionId not found" });
    const pred = JSON.parse(raw) as { tenantId: string; features: Record<string, Scalar>; predictedLabel: string };
    if (pred.tenantId !== tenantId) return res.status(403).json({ error: "forbidden" });

    const jobId = await queue.enqueue(
      "feedback-events",
      { ...parsed.data, tenantId, features: pred.features, predictedLabel: pred.predictedLabel },
      { idempotencyKey: `fb:${parsed.data.predictionId}:${parsed.data.userId}`, traceparent: req.header("traceparent") },
    );
    return res.status(202).json({ status: "accepted", jobId });
  });

  return app;
}
```

**Observed Output (scratch-verified):**
```text
 ✓ test_patterns_12_to_15.test.ts (4 tests) 105ms
   ✓ Pattern 14: feedback endpoint enqueues idempotent job to Queue
```

---

## 7. Python vs TypeScript Differences & Language Bridging
- **Split Architecture:** TypeScript (Express/NestJS) handles `POST /predict` (via Python ML HTTP/gRPC or `onnxruntime-node`) and `POST /feedback` -> BullMQ `Queue`, while a **Python worker** (`arq` / Celery) consumes `feedback-events` to run `scikit-learn` / `ml_toolkit` retraining and exports the promoted ONNX/joblib artifact.
- **Trace Propagation:** Express forwards `traceparent` into `queue.enqueue(..., { traceparent })` so Python retraining spans link back to the user feedback request.

---

## 8. Failure Modes, Retries & Guardrails

| Failure Mode | Impact | Mitigation / Guardrail |
| :--- | :--- | :--- |
| Duplicate feedback clicks | Skewed class weights in retraining | Enforce `idempotency_key=f"fb:{prediction_id}:{user_id}"` in `Queue.enqueue()` |
| Label poisoning / noisy feedback | Model accuracy degrades | Require minimum batch size + champion/challenger holdout gate (`chal_acc >= champ_acc + min_lift`) |
| Training / serving skew | Offline accuracy doesn't match prod | Snapshot exact serving `features` in `pred:{prediction_id}` at prediction time |
| Cross-tenant feedback spoofing | Tenant A corrupts Tenant B's labels | Verify `record["tenant_id"] == tenant_id` before enqueuing feedback |

---

## 9. Test Plan & Contract Verification
- **Queue & Idempotency Tests:** Submit feedback twice with the same `(prediction_id, user_id)` and assert `InMemoryQueue` returns the same `job_id`.
- **Retrain Gate Tests:** Train challenger on `SklearnPredictor` feedback batch and assert `promoted=True` when holdout accuracy meets threshold, and `promoted=False` when holdout fails.

---

## 10. Observability, Caching & Cost Control
- **Telemetry:** Emit `ml.predict_and_log` and `ml.retrain_and_gate` spans with `ml.champion.accuracy`, `ml.challenger.accuracy`, and `ml.promoted`.
- **Caching:** Store `pred:{prediction_id}` in Redis with a 24h TTL so stale un-clicked predictions expire automatically without DB bloat.

---

## 11. Interview Questions

<details>
<summary>1. [Intermediate] Why log serving-time features under prediction_id instead of recomputing them during retraining?</summary>

- **Concise Answer:** Recomputing features later risks training-serving skew if upstream tables or feature logic changed since the prediction was made.
- **Go Deeper:** Logging the exact feature vector at inference time guarantees point-in-time correctness for the labeled dataset.
- **Common Trap:** Asking the client to send `features` back in `POST /feedback`, which exposes internal features and allows tampering.
</details>

<details>
<summary>2. [Advanced] Why require a champion/challenger gate before promoting a retrained model?</summary>

- **Concise Answer:** User feedback is often biased (e.g., users mostly thumbs-down hard edge cases), so blind retraining can overfit to noisy corrections and regress overall accuracy.
- **Go Deeper:** Evaluate both champion and challenger on a curated, stratified holdout set and require a minimum lift (`min_accuracy_lift`) before flipping `ml:active_model_version`.
- **Common Trap:** Auto-deploying every nightly retrain directly to 100% traffic without a holdout gate.
</details>

---

## 12. Further Reading
- [`../../machine-learning/README.md`](../../machine-learning/README.md) — `ml_toolkit`, evaluation metrics, and model versioning
- [`../01-single-tool-patterns/02-ml-in-a-queue-worker-with-redis.md`](../01-single-tool-patterns/02-ml-in-a-queue-worker-with-redis.md) — Redis queue worker pattern

---

**Navigation:** [Prev: Multi-Tenant AI Backend](./13-multi-tenant-ai-backend.md) | [Module Index](./README.md) | [Next: Evaluation Across Components](./15-evaluation-across-components.md)
