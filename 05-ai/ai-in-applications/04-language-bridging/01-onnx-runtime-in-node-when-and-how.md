# ONNX Runtime in Node: When and How (Language Bridging)

> Eliminates the Python network hop by exporting a trained classical ML model to an `.onnx` graph in Python and executing it in-process inside Node.js / TypeScript via `onnxruntime-node` (`v1.31.1`), behind the shared `Predictor` port.

| Metadata | Value |
| :--- | :--- |
| **Category** | Language Bridging |
| **Level** | Intermediate |
| **Tools Involved** | Python (`onnxruntime` `1.32.0`, `scikit-learn` / `skl2onnx`) + Node.js (`onnxruntime-node` `1.31.1`) + Express/NestJS |
| **Prerequisites** | [`../00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md), [`../../machine-learning/README.md`](../../machine-learning/README.md), [`00-python-ml-service-called-from-a-typescript-backend.md`](./00-python-ml-service-called-from-a-typescript-backend.md) |
| **Time to Implement** | 25–40 minutes |
| **Status** | Complete (Python `onnxruntime` 1.32.0 export/inference & Node `onnxruntime-node` 1.31.1 parity verified; `skl2onnx` export snippet marked unverified) |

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
- **Use When:**
  - Latency budget is tight (<5 ms total inference, e.g., inline fraud/spam scoring or ML routing before an LLM call) and you want zero Python service hops.
  - Preprocessing is purely numeric/vectorized (or already part of the ONNX graph, such as `StandardScaler` + `LogisticRegression` / `XGBoost`).
- **Avoid / Simplify When:**
  - Feature engineering relies on Python-only libraries (`spaCy`, `nltk`, `pandas` rolling windows, custom `ml_toolkit` transformers not supported by `skl2onnx`)—keep it in a Python service ([`00-python-ml-service-called-from-a-typescript-backend.md`](./00-python-ml-service-called-from-a-typescript-backend.md)) to avoid training/serving skew.
  - The model is huge (>200 MB) or updated hourly—independent Python workers scale and roll out models without restarting Node.js API pods.

---

## 2. Component-Choice & Role Table

| Component / Tool | Role in This Pattern | Why This Tool (Not an Alternative) | Swappable Port |
| :--- | :--- | :--- | :--- |
| **`onnxruntime` (Python `1.32.0`)** | Reference runtime for export & golden-fixture parity | Validates exported `.onnx` graph before shipping to Node | `Predictor` |
| **`onnxruntime-node` (TS `1.31.1`)** | In-process C++ N-API inference in Node.js | Sub-millisecond tensor execution with zero HTTP hop | `Predictor` |
| **`skl2onnx` (optional)** | Converts `scikit-learn` `Pipeline` to `.onnx` | Captures `StandardScaler` + estimator in one graph | — |
| **Redis (`Cache`)** | Caches predictions / model metadata | Avoids repeat tensor runs on identical feature vectors | `Cache` |

---

## 3. Architecture & Data Flow

```mermaid
flowchart LR
    Train[Python Training / Export] -->|".onnx artifact + golden JSON"| Store[(Artifact Registry / Volume)]
    Store --> NodeBoot[Node.js Startup: InferenceSession.create]
    Client --> TSAPI[Express / NestJS Route]
    TSAPI --> Port[Predictor Port]
    Port --> ORT[OnnxNodePredictor: onnxruntime-node]
    ORT -->|Float32Array Tensor| NodeBoot
```

---

## 4. Interfaces Used (Ports)
> Defined once in [`00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md) — never duplicated here.

- `Predictor` (`predict`, `predictBatch` / `predict_batch`, `modelVersion`)
- `FeatureExtractor` (`extract` — must produce exact feature ordering expected by the `.onnx` input tensor)
- `Cache` (`get`, `set`)
- `Tracer` (`startSpan` / `start_span`)

---

## 5. Python Implementation (FastAPI / Service Layer)
> **Wiring only:** Exports a tiny ONNX graph (`MatMul` + `Add` + `Sigmoid`) and wraps `onnxruntime.InferenceSession` behind `Predictor` to generate golden parity assertions.

```python
# python/onnx_export_and_predictor.py
from pathlib import Path
import numpy as np
import onnxruntime as ort
from ports import PredictionInput, PredictionOutput

# For scikit-learn pipelines, export with skl2onnx (unverified: requires skl2onnx):
# from skl2onnx import to_onnx
# onnx_model = to_onnx(sklearn_pipeline, X_sample[:1].astype(np.float32), target_opset=13)
# Path("model.onnx").write_bytes(onnx_model.SerializeToString())


class OnnxPredictor:
    def __init__(self, model_path: Path, model_version: str = "onnx-v1") -> None:
        self.model_version = model_version
        self._session = ort.InferenceSession(str(model_path))

    async def predict(self, item: PredictionInput) -> PredictionOutput:
        return (await self.predict_batch([item]))[0]

    async def predict_batch(self, items: list[PredictionInput]) -> list[PredictionOutput]:
        arr = np.array(
            [[float(i.features["f0"]), float(i.features["f1"])] for i in items],
            dtype=np.float32,
        )
        probs = self._session.run(["prob"], {"x": arr})[0].reshape(-1).tolist()
        return [
            PredictionOutput(
                label="high_risk" if p >= 0.5 else "low_risk",
                probability=float(p),
                model_version=self.model_version,
            )
            for p in probs
        ]
```

**Observed Output (scratch-verified with Python `onnxruntime` `1.32.0` on `tiny_risk.onnx`):**
```text
PY_ORT_OK [[0.9046505689620972], [0.14804717898368835]]
test_04_bridging.py::test_04_01_onnx_export_and_python_ort[asyncio] PASSED [ 66%]
```

---

## 6. TypeScript Implementation (NestJS / Express / Next.js)
> **Wiring only:** Loads the exact same `.onnx` artifact once at startup (singleton/DI provider) and implements `Predictor`.

```typescript
// typescript/onnx_node_predictor.ts
import * as ort from "onnxruntime-node";
import type { PredictionInput, PredictionOutput, Predictor } from "./ports.js";

export class OnnxNodePredictor implements Predictor {
  readonly modelVersion = "onnx-v1";
  private session: ort.InferenceSession | null = null;

  constructor(private readonly modelPath: string) {}

  private async getSession(): Promise<ort.InferenceSession> {
    if (!this.session) {
      this.session = await ort.InferenceSession.create(this.modelPath);
    }
    return this.session;
  }

  async predict(item: PredictionInput): Promise<PredictionOutput> {
    const [first] = await this.predictBatch([item]);
    return first;
  }

  async predictBatch(items: readonly PredictionInput[]): Promise<PredictionOutput[]> {
    const session = await this.getSession();
    const flat = new Float32Array(items.length * 2);
    items.forEach((item, idx) => {
      flat[idx * 2] = Number(item.features.f0);
      flat[idx * 2 + 1] = Number(item.features.f1);
    });
    const tensor = new ort.Tensor("float32", flat, [items.length, 2]);
    const results = await session.run({ x: tensor });
    const probs = Array.from(results.prob.data as Float32Array);
    return probs.map((p) => ({
      label: p >= 0.5 ? "high_risk" : "low_risk",
      probability: p,
      modelVersion: this.modelVersion,
    }));
  }
}
```

**Observed Output (scratch-verified with `onnxruntime-node` `1.31.1` on the exact same `tiny_risk.onnx`):**
```text
NODE_ORT_OK [ 0.9046505689620972, 0.14804717898368835 ]
 ✓ test_04_bridging.test.ts (4 tests) 150ms
```

---

## 7. Python vs TypeScript Differences & Language Bridging
- **Session Lifecycle:** `ort.InferenceSession.create(...)` is `async` in `onnxruntime-node` and loads native C++ shared libraries; initialize it once during NestJS `OnModuleInit` or Express startup, never per request.
- **Typed Arrays & Shapes:** Python uses `np.ndarray` (`dtype=np.float32`), whereas Node uses `Float32Array` wrapped in `new ort.Tensor("float32", flat, [batch, numFeatures])`. Always check `session.inputNames` and `session.outputNames` at startup.
- **Preprocessing Parity:** Put `StandardScaler` / `OneHotEncoder` inside the ONNX graph (`skl2onnx`) whenever possible so TypeScript never re-implements normalization math.

---

## 8. Failure Modes, Retries & Guardrails

| Failure Mode | Impact | Mitigation / Guardrail |
| :--- | :--- | :--- |
| Feature order / dtype mismatch (`float64` vs `float32`) | Silent garbage predictions or ORT shape error | Explicit feature-name-to-index map + `Float32Array` + golden fixture test |
| Loading `InferenceSession` per request | Memory leak & 50–200 ms latency spike | Singleton session initialized at app boot (`readyz` checks session loaded) |
| Native binary mismatch in Docker (`glibc` vs `musl`) | `onnxruntime-node` fails to load on Alpine | Use Debian-slim (`node:22-bookworm-slim`) instead of Alpine for ORT pods |
| Unsupported custom sklearn transformer | `skl2onnx` export fails or drops logic | Fall back to Python HTTP/gRPC `Predictor` ([`00`](./00-python-ml-service-called-from-a-typescript-backend.md)) |

---

## 9. Test Plan & Contract Verification
- **Cross-Runtime Golden Parity Test:** Export `.onnx` + golden `[input, expected_prob]` JSON in Python (`pytest`), then assert `expect(nodeProb).toBeCloseTo(pyProb, 6)` in TypeScript (`vitest`).
- **Contract Tests:** Run the shared `Predictor` contract suite against both `FakePredictor` and `OnnxNodePredictor`.

---

## 10. Observability, Caching & Cost Control
- **Telemetry:** Wrap `session.run(...)` in `Tracer.startSpan("ml.onnx.predict", { "ml.model_version": modelVersion, "ml.batch_size": items.length })`.
- **Caching & Cost:** In-process ORT eliminates cross-service network egress and Python pod idle cost; add Redis `Cache` only if feature extraction upstream is expensive.

---

## 11. Interview Questions

<details>
<summary>1. [Intermediate] Why does ONNX Runtime in Node.js still risk training/serving skew if you only export the estimator?</summary>

- **Concise Answer:** If scaling, imputation, or categorical encoding happens in Python `pandas`/`scikit-learn` outside the `.onnx` graph, TypeScript must re-implement those transforms and can drift in edge cases (NaNs, rounding, unseen categories).
- **Go Deeper:** Export the entire `sklearn.pipeline.Pipeline` (preprocessing + estimator) into one `.onnx` graph with `skl2onnx`, and gate CI with a golden-dataset parity test comparing Python vs Node outputs.
- **Common Trap:** Hand-coding `z = (x - mean) / std` constants in TypeScript and forgetting to update them when the model is retrained.
</details>

<details>
<summary>2. [Advanced] When is `onnxruntime-node` the wrong choice compared to a separate Python ML service?</summary>

- **Concise Answer:** When models exceed ~200 MB, require GPU inference or Python-only NLP/feature libraries, or retrain on a different cadence than the Node.js API deployment.
- **Go Deeper:** Bundling large `.onnx` models into Node.js pods couples API horizontal scaling to model memory footprint and forces API restarts on model updates.
- **Common Trap:** Running CPU-heavy batch inference inside the Node.js event loop thread pool and starving concurrent HTTP requests.
</details>

---

## 12. Further Reading
- [`onnxruntime-node` Official Docs](https://onnxruntime.ai/docs/get-started/with-javascript/node.html)
- [`skl2onnx` Documentation](https://onnx.ai/sklearn-onnx/)
- [`00-python-ml-service-called-from-a-typescript-backend.md`](./00-python-ml-service-called-from-a-typescript-backend.md)

---

**Navigation:** [Prev: Python ML Service Called from a TS Backend](./00-python-ml-service-called-from-a-typescript-backend.md) | [Module Index](./README.md) | [Next: Streaming Agents to Web & Mobile Clients](./02-streaming-agents-to-web-and-mobile-clients.md)
