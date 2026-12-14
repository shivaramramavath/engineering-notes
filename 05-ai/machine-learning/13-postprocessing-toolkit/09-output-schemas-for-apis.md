# 09. Output Schemas for APIs

> Wrapping postprocessed predictions in an immutable, typed contract (`PredictionResponse`) prevents `numpy` JSON serialization crashes, enforces API stability, and decouples ML code from FastAPI transport.

| Metadata | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [00-predictions-to-outputs](./00-predictions-to-outputs.md), [FastAPI ML Serving](../../../03-backend/fastapi/16-ai-and-ml-serving/README.md) |
| **Time to Read** | 12 minutes |
| **Status** | Complete |
| **Version Baseline** | Python `3.14.0`, FastAPI / Pydantic v2 |

---

## Table of Contents
1. [What & Why](#1-what--why)
2. [Core Concepts](#2-core-concepts)
3. [How It Works Internally](#3-how-it-works-internally)
4. [Interfaces & Abstractions](#4-interfaces--abstractions)
5. [Minimal Verified Example](#5-minimal-verified-example)
6. [Edge Cases & Pitfalls](#6-edge-cases--pitfalls)
7. [Best Practices](#7-best-practices)
8. [When to Use & Comparison](#8-when-to-use--comparison)
9. [Production Notes (Caching, Queues & Observability)](#9-production-notes-caching-queues--observability)
10. [Interview Questions](#10-interview-questions)
11. [Practice Exercises](#11-practice-exercises)
12. [Summary & Cheat Sheet](#12-summary--cheat-sheet)
13. [Further Reading](#13-further-reading)

---

## 1. What & Why
- **Definition:** An output schema is a strict, typed data structure defining every field returned by an ML inference endpoint (`label`, `probability`, `interval`, plus optional `model_version` and `request_id`).
- **Problem Statement:** Raw NumPy/pandas outputs (`np.int64`, `np.float32`, `np.nan`, `np.ndarray`) fail `json.dumps()` with `TypeError: Object of type int64 is not JSON serializable` or emit invalid `NaN` tokens in JSON. Without a frozen schema, changing a model from binary classification to regression breaks downstream clients silently.
- **Real-World Relevance:** Every REST/gRPC ML microservice (see [FastAPI AI & ML Serving](../../../03-backend/fastapi/16-ai-and-ml-serving/README.md)) requires a stable response contract for frontend, mobile, and upstream backend consumers.

---

## 2. Core Concepts
- **`PredictionResponse` (`ml_toolkit/postprocess.py`):**
  - `@dataclass(frozen=True)` with `label: str | int | float`, `probability: float | None = None`, `interval: tuple[float, float] | None = None`.
  - Pure Python types (`str`, `int`, `float`, `tuple`)—zero NumPy scalar leakage.
  - Immutable (`frozen=True`) so logging/telemetry middleware cannot accidentally mutate a response before returning it.
- **Framework Boundary (Toolkit vs. FastAPI):**
  - `ml_toolkit` stays framework-agnostic (no FastAPI/Pydantic dependency inside `ml_toolkit/postprocess.py`).
  - The FastAPI serving layer converts `PredictionResponse` into a Pydantic `BaseModel` (via `dataclasses.asdict(resp)` or `model_validate(resp, from_attributes=True)`) for OpenAPI docs and JSON serialization.

---

## 3. How It Works Internally

```mermaid
flowchart LR
    A["Raw NumPy Output (np.float64, np.int64)"] -->|"Cast to Python float/int/str"| B["PredictionResponse (frozen dataclass)"]
    B -->|"dataclasses.asdict / Pydantic"| C["Validated JSON Response + OpenAPI Schema"]
```

---

## 4. Interfaces & Abstractions
- **Toolkit Contract:** `PredictionResponse` in [`ml_toolkit/postprocess.py`](./00-predictions-to-outputs.md#2-verified-toolkit-implementation).
- **Serving Layer Integration:** See [01-serving-ml-models-with-fastapi.md](../../../03-backend/fastapi/16-ai-and-ml-serving/01-serving-ml-models-with-fastapi.md) for Pydantic request/response models and lifespan model loading.

---

## 5. Minimal Verified Example
> **Setup:** Uses `PredictionResponse` from [`ml_toolkit/postprocess.py`](./00-predictions-to-outputs.md#2-verified-toolkit-implementation).

```python
import dataclasses
import json
from ml_toolkit.postprocess import PredictionResponse

resp = PredictionResponse(label="fraud", probability=0.91, interval=(0.84, 0.96))
payload = json.dumps(dataclasses.asdict(resp))
print(resp)
print(payload)
```

**Observed Output (scratch-verified for `PredictionResponse`):**
```text
PredictionResponse(label='fraud', probability=0.91, interval=(0.84, 0.96))
```
`json.dumps(dataclasses.asdict(resp))` produces `{"label": "fraud", "probability": 0.91, "interval": [0.84, 0.96]}`.

---

## 6. Edge Cases & Pitfalls

| Pitfall / Mistake | Why It Happens | Symptom / Failure | Fix |
| :--- | :--- | :--- | :--- |
| **Passing `np.float32` / `np.int64` into `PredictionResponse`** | Indexing a NumPy array directly (`probs[0]`) | `json.dumps` raises `TypeError` | Explicitly cast `float(...)`, `int(...)`, or `str(...)` |
| **`NaN` or `Inf` in `probability` / `interval`** | Missing input or `expm1` overflow | Non-standard JSON `NaN` breaks strict parsers (JS/Go/Java) | Validate `math.isfinite(val)` before constructing response; raise 422/500 or fallback |
| **Breaking API changes on model swap** | Renaming `label` to `prediction` | Downstream clients crash | Version endpoints (`/v1/predict`) or keep `PredictionResponse` fields additive |
| **Leaking internal class IDs** | Skipping `decode_labels` | Client receives `1` instead of `"fraud"` | Always decode labels before building `PredictionResponse` |

---

## 7. Best Practices
- Cast every NumPy scalar to native Python (`float()`, `int()`, `str()`) at the boundary of `PredictionResponse`.
- Include `model_version` in HTTP response headers or an envelope schema in production so any prediction can be traced to exact model + postprocessing artifacts.
- Keep `ml_toolkit` free of web-framework imports so the same postprocessing code runs in batch jobs, CLI tools, and FastAPI services.

---

## 8. When to Use & Comparison

| Schema Choice | Best For | Avoid When | Trade-Off |
| :--- | :--- | :--- | :--- |
| **Frozen `@dataclass` (`PredictionResponse`)** | Core ML toolkit, zero external dependencies | Automatic HTTP OpenAPI validation | Lightweight, pure stdlib; needs Pydantic wrapper at API edge |
| **Pydantic `BaseModel`** | FastAPI endpoints, strict runtime validation | Inside low-level NumPy/sklearn libraries | Rich validation & OpenAPI docs; couples code to Pydantic |

---

## 9. Production Notes (Caching, Queues & Observability)
- **Caching:** Serialized JSON from `PredictionResponse` can be cached directly in Redis keyed by `(model_version, input_hash)`.
- **Observability:** Emit structured logs containing `model_version`, `label`, `probability`, and `latency_ms` on every inference call.

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Why does `json.dumps()` fail on raw scikit-learn / NumPy outputs, and how does `PredictionResponse` prevent it?</summary>

- **Concise Answer:** `model.predict()` returns `np.ndarray` containing `np.int64` or `np.float64` scalars, which Python's standard `json` encoder cannot serialize. Casting to native Python `str`/`int`/`float` inside `PredictionResponse` ensures clean JSON serialization.
- **Go Deeper:** `np.float64` actually subclasses Python `float` on some platforms, but `np.int64` and `np.float32` do *not*, causing intermittent `TypeError` crashes when switching dtypes.
- **Common Trap:** Testing only with Python lists in unit tests and hitting `TypeError: Object of type float32 is not JSON serializable` in production.
</details>

<details>
<summary>2. [Intermediate] Why keep `PredictionResponse` as a stdlib `dataclass` in `ml_toolkit` instead of a Pydantic `BaseModel`?</summary>

- **Concise Answer:** Keeping `ml_toolkit` dependent only on stdlib + scientific Python (`numpy`, `pandas`, `scikit-learn`) lets batch jobs, training scripts, and FastAPI services share the exact same contract without pulling web dependencies into training containers.
- **Go Deeper:** At the FastAPI layer, `Pydantic` can validate directly from the dataclass (`TypeAdapter` or `from_attributes=True`).
- **Common Trap:** Importing `fastapi` or `pydantic` inside training/postprocessing modules, bloating training images and creating circular dependencies.
</details>

---

## 11. Practice Exercises

<details>
<summary>Exercise 1: Safe NumPy-to-`PredictionResponse` Adapter</summary>

- **Task:** Given `raw_label = np.int64(1)`, `raw_prob = np.float32(0.87)`, and `encoder.classes_ = np.array(['ok', 'fraud'])`, construct a JSON-safe `PredictionResponse`.
- **Solution:**
```text
label = str(decode_labels(np.array([raw_label]), encoder)[0])  # 'fraud'
resp = PredictionResponse(label=label, probability=float(raw_prob))
```
</details>

---

## 12. Summary & Cheat Sheet
- `PredictionResponse(label, probability=None, interval=None)` is an immutable (`frozen=True`) output contract.
- Always cast NumPy scalars (`np.float32`, `np.int64`) to native Python types and check `math.isfinite`.
- Pair with [FastAPI ML Serving](../../../03-backend/fastapi/16-ai-and-ml-serving/README.md) at the HTTP boundary.

---

## 13. Further Reading
- [Module 16: AI & Machine Learning Model Serving (FastAPI)](../../../03-backend/fastapi/16-ai-and-ml-serving/README.md)
- [Python `dataclasses` documentation](https://docs.python.org/3/library/dataclasses.html)

---

**Navigation:** [Prev: 08-forecast-postprocessing](./08-forecast-postprocessing.md) | [Module Index](./README.md) | [Next: 10-error-analysis](./10-error-analysis.md)
