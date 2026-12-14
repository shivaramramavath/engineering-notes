# Embeddings + ML Clustering, Classification & Anomaly Detection (AI Integration Pattern)

> Convert unstructured text into dense vectors via the `Embedder` port, then feed those vectors into scikit-learn classifiers, `KMeans` clusterers, or `IsolationForest` anomaly detectors behind the shared `Predictor` port with per-item Redis batch caching.

| Metadata | Value |
| :--- | :--- |
| **Category** | Combination Pattern |
| **Level** | Intermediate |
| **Tools Involved** | FastAPI + Express + `Embedder` + scikit-learn (`KMeans`, `IsolationForest`, `LogisticRegression`) + Redis |
| **Prerequisites** | [`../00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md), [`../../machine-learning/README.md`](../../machine-learning/README.md) |
| **Time to Implement** | 30–40 minutes |
| **Status** | Complete (FastAPI `TestClient` + `IsolationForest`/`KMeans` + Express/Vitest + `tsc --noEmit` verified offline; live Redis/OTLP marked unverified) |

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
- **Use When:** You need fast, low-cost semantic classification, topic clustering (`KMeans`), or novelty/anomaly detection (`IsolationForest`) over text/log streams without paying per-item LLM generation costs.
- **Avoid / Simplify When:**
  - You only need top-k similarity search over a corpus—use `Retriever` + `VectorStore` directly.
  - You need human-readable reasoning for each decision—pair with [`06-explaining-ml-predictions-with-an-llm.md`](./06-explaining-ml-predictions-with-an-llm.md).
  - Exact keyword rules or TF-IDF already separate classes cleanly—avoid external embedding API latency.

---

## 2. Component-Choice & Role Table

| Component / Tool | Role in This Pattern | Why This Tool (Not an Alternative) | Swappable Port |
| :--- | :--- | :--- | :--- |
| **`Embedder`** | Maps text to fixed-width dense vectors | Captures semantic similarity in one batched call | `Embedder` |
| **`IsolationForest` / `KMeans` / `LogisticRegression`** | Unsupervised anomaly, clustering, or supervised classification | Sub-millisecond CPU inference over embedding matrices (see [`../../machine-learning/README.md`](../../machine-learning/README.md)) | `Predictor` |
| **FastAPI / Express** | Batch `/v1/analyze` endpoint | Enforces batch size bounds (`max_length=64`), tenant headers, and task routing | HTTP Boundary |
| **Redis** | Per-item batch cache | Avoids re-embedding and re-scoring repeated log lines or tickets | `Cache` |
| **OpenTelemetry** | Batch & cache-miss observability | Tracks `batch.size`, `cache.misses`, `ml.task`, and `ml.model_version` | `Tracer` |

---

## 3. Architecture & Data Flow

```mermaid
flowchart LR
    Client[Client: Batch Texts + Task] --> API[FastAPI / Express]
    API --> CacheLookup[Per-Item Redis Cache Lookup]
    CacheLookup -->|Hits| Merge[Merge Cached Results]
    CacheLookup -->|Misses| Embed[Embedder.embed Batch]
    Embed -->|Vectors e_0..e_d| Predict[Predictor.predict_batch: KMeans / IsolationForest]
    Predict --> CacheSet[Cache.set Misses]
    CacheSet --> Merge
    Merge --> Response[Ordered Batch Response]
```

---

## 4. Interfaces Used (Ports)
> Defined once in [`00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md) — never duplicated here.

- `Embedder` (`dimensions`, `embed`)
- `Predictor` (`model_version`, `predict`, `predict_batch`)
- `Cache` (`get`, `set`)
- `Tracer` (`start_span`)

---

## 5. Python Implementation (FastAPI / Service Layer)
> **Wiring only:** Assumes ports/fakes from `00-foundations/04-shared-interfaces` and `05-fake-adapters`.

```python
# python/pattern_02_05_embeddings_ml.py
import hashlib
import json
from collections.abc import Sequence
from typing import Any, Literal

import numpy as np
from sklearn.cluster import KMeans
from sklearn.ensemble import IsolationForest

from ports import Cache, Embedder, PredictionInput, PredictionOutput, Predictor, Tracer


def vector_to_features(vector: Sequence[float]) -> dict[str, float]:
    return {f"e_{idx}": float(val) for idx, val in enumerate(vector)}


class SklearnEmbeddingAnomalyPredictor:
    """Real scikit-learn IsolationForest over embedding vectors behind Predictor port."""

    def __init__(self, baseline_vectors: Sequence[Sequence[float]], model_version: str = "iforest-emb-v1", contamination: float = 0.05) -> None:
        self._model_version = model_version
        self._dims = len(baseline_vectors[0])
        self._model = IsolationForest(contamination=contamination, random_state=42)
        self._model.fit(np.asarray(baseline_vectors, dtype=np.float64))

    @property
    def model_version(self) -> str:
        return self._model_version

    async def predict(self, item: PredictionInput) -> PredictionOutput:
        return (await self.predict_batch([item]))[0]

    async def predict_batch(self, items: Sequence[PredictionInput]) -> list[PredictionOutput]:
        if not items:
            return []
        matrix = np.array([[float(item.features[f"e_{i}"]) for i in range(self._dims)] for item in items], dtype=np.float64)
        preds = self._model.predict(matrix)
        scores = self._model.decision_function(matrix)
        outputs: list[PredictionOutput] = []
        for pred, score in zip(preds, scores, strict=True):
            anomaly_prob = float(1.0 / (1.0 + np.exp(5.0 * score)))
            label = "anomaly" if int(pred) == -1 else "normal"
            outputs.append(
                PredictionOutput(
                    label=label,
                    probability=round(anomaly_prob, 6),
                    model_version=self._model_version,
                    probabilities={"anomaly": round(anomaly_prob, 6), "normal": round(1.0 - anomaly_prob, 6)},
                )
            )
        return outputs


class EmbeddingMLService:
    """Composes Embedder -> Predictor (classifier, clusterer, or anomaly detector) + Cache."""

    def __init__(self, embedder: Embedder, predictors: dict[str, Predictor], cache: Cache, tracer: Tracer, embedder_version: str = "emb-v1") -> None:
        self._embedder = embedder
        self._predictors = predictors
        self._cache = cache
        self._tracer = tracer
        self._embedder_version = embedder_version

    async def analyze_batch(self, texts: Sequence[str], task: Literal["anomaly", "cluster"], tenant_id: str) -> list[dict[str, Any]]:
        predictor = self._predictors[task]
        with self._tracer.start_span("embedding_ml.analyze_batch", {"tenant.id": tenant_id, "ml.task": task, "batch.size": len(texts)}) as span:
            results: list[dict[str, Any] | None] = [None] * len(texts)
            miss_indices: list[int] = []
            miss_texts: list[str] = []

            for idx, text in enumerate(texts):
                digest = hashlib.sha256(text.encode("utf-8")).hexdigest()[:16]
                key = f"emb_ml:{tenant_id}:{task}:{self._embedder_version}:{predictor.model_version}:{digest}"
                cached = await self._cache.get(key)
                if cached is not None:
                    results[idx] = {**json.loads(cached), "cached": True}
                else:
                    miss_indices.append(idx)
                    miss_texts.append(text)

            span.set_attribute("cache.misses", len(miss_texts))
            if miss_texts:
                vectors = await self._embedder.embed(miss_texts)
                inputs = [PredictionInput(features=vector_to_features(vec), tenant_id=tenant_id) for vec in vectors]
                preds = await predictor.predict_batch(inputs)
                for idx, text, pred in zip(miss_indices, miss_texts, preds, strict=True):
                    digest = hashlib.sha256(text.encode("utf-8")).hexdigest()[:16]
                    key = f"emb_ml:{tenant_id}:{task}:{self._embedder_version}:{predictor.model_version}:{digest}"
                    item = {"label": pred.label, "probability": pred.probability, "model_version": pred.model_version, "probabilities": pred.probabilities, "cached": False}
                    await self._cache.set(key, json.dumps(item), ttl_seconds=600)
                    results[idx] = item
            return [r for r in results if r is not None]
```

**Observed Output (scratch-verified with FastAPI `TestClient` + `IsolationForest` + `KMeans`):**
```text
test_02_05_embeddings_ml.py::test_cluster_and_anomaly_endpoints PASSED   [ 40%]
test_02_05_embeddings_ml.py::test_partial_batch_cache_hit PASSED         [ 50%]
```

---

## 6. TypeScript Implementation (NestJS / Express / Next.js)
> **Wiring only:** Assumes ports/fakes from `00-foundations/04-shared-interfaces` and `05-fake-adapters`.

```typescript
// typescript/pattern_02_05_embeddings_ml.ts
import crypto from "node:crypto";
import type { Cache, Embedder, PredictionInput, Predictor, Tracer } from "./ports";

function vectorToFeatures(vector: readonly number[]): Record<string, number> {
  const features: Record<string, number> = {};
  vector.forEach((v, idx) => {
    features[`e_${idx}`] = v;
  });
  return features;
}

export class EmbeddingMLService {
  constructor(
    private readonly embedder: Embedder,
    private readonly predictors: Record<string, Predictor>,
    private readonly cache: Cache,
    private readonly tracer: Tracer,
    private readonly embedderVersion = "emb-v1",
    private readonly ttlSeconds = 600,
  ) {}

  async analyzeBatch(
    texts: readonly string[],
    task: "anomaly" | "cluster",
    tenantId: string,
  ): Promise<Array<Record<string, unknown>>> {
    const predictor = this.predictors[task];
    if (!predictor) throw new Error(`Unknown ML task: ${task}`);
    const span = this.tracer.startSpan("embedding_ml.analyze_batch", {
      "tenant.id": tenantId,
      "ml.task": task,
      "ml.model_version": predictor.modelVersion,
      "batch.size": texts.length,
    });
    try {
      const results: Array<Record<string, unknown> | null> = texts.map(() => null);
      const missIndices: number[] = [];
      const missTexts: string[] = [];

      for (let i = 0; i < texts.length; i += 1) {
        const text = texts[i] ?? "";
        const digest = crypto.createHash("sha256").update(text).digest("hex").slice(0, 16);
        const key = `emb_ml:${tenantId}:${task}:${this.embedderVersion}:${predictor.modelVersion}:${digest}`;
        const cached = await this.cache.get(key);
        if (cached !== null) {
          results[i] = { ...JSON.parse(cached), cached: true };
        } else {
          missIndices.push(i);
          missTexts.push(text);
        }
      }

      span.setAttribute("cache.misses", missTexts.length);
      if (missTexts.length > 0) {
        const vectors = await this.embedder.embed(missTexts);
        const inputs: PredictionInput[] = vectors.map((vec) => ({ features: vectorToFeatures(vec), tenantId }));
        const preds = await predictor.predictBatch(inputs);
        for (let idx = 0; idx < missIndices.length; idx += 1) {
          const origIdx = missIndices[idx]!;
          const text = missTexts[idx]!;
          const pred = preds[idx]!;
          const digest = crypto.createHash("sha256").update(text).digest("hex").slice(0, 16);
          const key = `emb_ml:${tenantId}:${task}:${this.embedderVersion}:${predictor.modelVersion}:${digest}`;
          const item = { label: pred.label, probability: pred.probability, modelVersion: pred.modelVersion, probabilities: pred.probabilities, cached: false };
          await this.cache.set(key, JSON.stringify(item), this.ttlSeconds);
          results[origIdx] = item;
        }
      }
      return results.filter((r): r is Record<string, unknown> => r !== null);
    } finally {
      span.end();
    }
  }
}
```

**Observed Output (scratch-verified with Vitest + `supertest` + `tsc --noEmit`):**
```text
 ✓ test_02_05_embeddings_ml.test.ts (1 test) 83ms
```

---

## 7. Python vs TypeScript Differences & Language Bridging
- **Vector Inference Location:** scikit-learn (`IsolationForest`, `KMeans`, `LogisticRegression`) runs in Python; TypeScript calls Python over HTTP (`predictBatch`) or runs an exported ONNX pipeline (`onnxruntime-node`).
- **Batching Parity:** Both implementations perform per-item cache lookups first and send **only cache misses** to `Embedder.embed()` and `Predictor.predictBatch()`, preserving original list ordering.

---

## 8. Failure Modes, Retries & Guardrails

| Failure Mode | Impact | Mitigation / Guardrail |
| :--- | :--- | :--- |
| Embedder dimension mismatch vs trained ML model | `ValueError` / shape mismatch at `predict_batch` | Include `embedder_version` in cache key and assert `len(vector) == expected_dims` on startup |
| Oversized batch exhausts memory/rate limits | OOM or 429 from embedding provider | Cap HTTP batch (`max_length=64`) and chunk internal `embed()` calls |
| Embedding model upgraded silently | Clusters/anomalies become meaningless | Pin `embedder_version` + `model_version` together; re-fit `KMeans`/`IsolationForest` on new vectors |
| Stale cache across tenants | Cross-tenant label leak | Prefix Redis keys with `tenant_id:task:embedder_version:model_version` |

---

## 9. Test Plan & Contract Verification
- **Contract Tests:** Verify `SklearnEmbeddingAnomalyPredictor` and `SklearnEmbeddingClusterPredictor` satisfy `Predictor`, and `FakeEmbedder` satisfies `Embedder`.
- **Unit & HTTP Tests:**
  - `POST /v1/analyze` with `task="cluster"` returns `cluster_*` labels; `task="anomaly"` returns `normal` / `anomaly`.
  - Partial batch cache hit: sending `[cached_text, new_text]` returns `cached: true` for index 0 and `cached: false` for index 1.
- **Live External Dependencies:** Live Redis and OTLP exporter are **unverified (requires external service)**.

---

## 10. Observability, Caching & Cost Control
- **Telemetry:** `embedding_ml.analyze_batch` span records `ml.task`, `ml.model_version`, `batch.size`, and `cache.misses`.
- **Caching:** Per-item Redis cache (`emb_ml:{tenant_id}:{task}:{embedder_version}:{model_version}:{sha256}`) avoids redundant embedding API calls on repeated log lines or tickets (*indicative only*).
- **Cost Control:** Batching `miss_texts` into a single `Embedder.embed()` call reduces HTTP round-trips.

---

## 11. Interview Questions

<details>
<summary>1. [Intermediate] Why cache per-item inside a batch endpoint instead of caching the entire batch request?</summary>

- **Concise Answer:** Individual log lines, alerts, or support queries repeat across different batches; per-item caching yields high hit rates even when batch compositions change.
- **Go Deeper:** Track `miss_indices` so you embed and score only uncached items in one batched call, then merge them back in original order.
- **Common Trap:** Hashing the entire `texts` array—one new item invalidates the cache for the other 63 items.
</details>

<details>
<summary>2. [Advanced] What happens if you upgrade the embedding model without retraining `IsolationForest` or `KMeans`?</summary>

- **Concise Answer:** The vector space rotates/scales completely, so existing centroids and isolation trees produce garbage scores.
- **Go Deeper:** Treat `(embedder_version, predictor.model_version)` as an atomic pair in config, deployment artifacts, and Redis cache keys.
- **Common Trap:** Updating `EMBEDDING_MODEL` in `.env` while keeping the old `joblib` pickle file.
</details>

---

## 12. Further Reading
- [`../../machine-learning/README.md`](../../machine-learning/README.md) — Clustering, anomaly detection & model persistence
- [`../01-single-tool-patterns/00-ml-model-as-a-prediction-api.md`](../01-single-tool-patterns/00-ml-model-as-a-prediction-api.md) — Serving `Predictor` over FastAPI

---

**Navigation:** [Prev: LLM as Feature Extractor for ML](./04-llm-as-feature-extractor-for-ml.md) | [Module Index](./README.md) | [Next: Explaining ML Predictions with an LLM](./06-explaining-ml-predictions-with-an-llm.md)
