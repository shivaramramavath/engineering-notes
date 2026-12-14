# Module 17: Saving, Serving & Monitoring (`17-saving-serving-and-monitoring/`)

> **Scope:** Production lifecycle of classical & tabular ML models: safe artifact serialization (`ml_toolkit/persist.py`), ONNX graph export & `onnxruntime` inference, FastAPI serving boundaries, chunked batch scoring, statistical drift monitoring (`ml_toolkit/monitor.py`), and automated retraining triggers with shadow/canary rollouts.

| Metadata | Value |
| :--- | :--- |
| **Level** | Intermediate to Advanced |
| **Prerequisites** | [Module 02: Preprocessing Toolkit](../02-preprocessing-toolkit/README.md), [Module 14: Evaluation Toolkit](../14-evaluation-toolkit/README.md), [Module 16: Explainability & Fairness](../16-explainability-and-fairness/README.md) |
| **Time to Read** | ~80 minutes (6 notes) |
| **Status** | Complete (`ml_toolkit` & `onnxruntime 1.31.1` scratch-verified; `skops 0.16.0` & `skl2onnx` marked unverified locally) |
| **Version Baseline** | Python 3.14.0, scikit-learn 1.9.1, NumPy 2.4.6, SciPy 1.18.1, ONNX Runtime 1.31.1 |

---

## Module Contents

| # | Note | Core Focus | Toolkit / External Boundary |
| :-: | :--- | :--- | :--- |
| 00 | [`00-saving-and-loading-safely.md`](./00-saving-and-loading-safely.md) | Artifact serialization (`ml_toolkit/persist.py`), `pickle`/`joblib` RCE risks, `skops 0.16.0` | `ModelMetadata`, `save_artifact`, `load_artifact` |
| 01 | [`01-onnx-export.md`](./01-onnx-export.md) | Portable ONNX graph export (`skl2onnx`) and `onnxruntime 1.31.1` inference sessions | `onnxruntime.InferenceSession` |
| 02 | [`02-serving-with-fastapi-pointer.md`](./02-serving-with-fastapi-pointer.md) | ML-to-backend boundary, lifespan loading, Redis caching & async scoring queues | [`03-backend/fastapi/16-ai-and-ml-serving/`](../../../03-backend/fastapi/16-ai-and-ml-serving/README.md) |
| 03 | [`03-batch-scoring.md`](./03-batch-scoring.md) | Chunked Parquet/SQL scoring, idempotency keys, schema validation | `pyarrow` / `pandas` chunked pipelines |
| 04 | [`04-drift-monitoring.md`](./04-drift-monitoring.md) | Statistical drift detection (`ml_toolkit/monitor.py`), data vs. concept drift | `population_stability_index`, `ks_drift_check`, `missing_rate_delta` |
| 05 | [`05-retraining-triggers.md`](./05-retraining-triggers.md) | Scheduled vs. drift vs. performance triggers, shadow & canary rollouts | Model registry & CI/CD promotion gates |

---

## Learning Objectives
After completing this module, you will be able to:
1. Serialize and version trained scikit-learn pipelines safely with structured metadata (`ml_toolkit/persist.py`), and explain why untrusted `pickle`/`joblib` files pose remote code execution (RCE) risks compared to `skops` or ONNX.
2. Export classical ML pipelines to ONNX graphs and run low-latency inference via `onnxruntime.InferenceSession`.
3. Separate ML artifact design from backend HTTP serving using FastAPI lifespan hooks, Redis response caching, and Redis-backed async scoring queues.
4. Design idempotent, schema-validated batch scoring jobs over chunked Parquet or SQL tables.
5. Detect covariate shift, missingness spikes, and concept drift in production using PSI, Kolmogorov–Smirnov tests, and label-delayed performance monitoring (`ml_toolkit/monitor.py`).
6. Choose between scheduled, drift-triggered, and performance-triggered retraining, and validate new candidates safely with shadow and canary rollouts.

---

**Navigation:** [Prev: Explainability & Fairness](../16-explainability-and-fairness/README.md) | [ML Track Index](../README.md) | [Next: End-to-End Workflows](../18-workflows/README.md)
