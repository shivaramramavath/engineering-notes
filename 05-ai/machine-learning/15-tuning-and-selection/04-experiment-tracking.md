# Experiment Tracking & Reproducibility

> Record deterministic seeds, `ProjectConfig`, CV/test metrics, and `ModelMetadata` sidecars for every run, offloading high-frequency telemetry asynchronously via Redis queues.

| Metadata | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [Tuning Priorities per Model Family](./03-tuning-priorities-per-model-family.md), [Module 02: Preprocessing Toolkit](../02-preprocessing-toolkit/README.md) |
| **Time to Read** | 12 minutes |
| **Status** | Complete (`ml_toolkit/config.py` & `ml_toolkit/persist.py` scratch-verified; Redis queue pattern illustrated) |
| **Version Baseline** | Python 3.14.0, scikit-learn 1.9.1, joblib |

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
- **Definition:** Experiment tracking captures every input that produced a trained model—code version, random seed, data schema (`ColumnRoles`), hyperparameters, evaluation metrics, and serialized artifact paths—so any run can be audited or reproduced later.
- **Problem Statement:** Without structured tracking, teams overwrite `model.joblib`, forget which preprocessing recipe or seed produced a benchmark score, and cannot roll back when a newly promoted model regresses in production.
- **Real-World Relevance:** Bridges local notebooks/scripts and production CI/CD by ensuring every candidate model has an immutable version tag and JSON metadata sidecar before deployment.

---

## 2. Core Concepts
- **Key Terms & Invariants:**

| Artifact / Field | Purpose | Source in `ml_toolkit` |
| :--- | :--- | :--- |
| **Seed (`DEFAULT_SEED = 42`)** | Reproducible splits, sampling, and model initialization | `ml_toolkit/config.py` (`ProjectConfig.seed`) |
| **Schema (`ColumnRoles`)** | Explicit numeric, categorical, text, datetime, group, and target columns | `ml_toolkit/config.py` (`ColumnRoles`) |
| **Metadata Sidecar (`.meta.json`)** | Immutable JSON record of `model_name`, `version`, `created_utc`, `metrics` | `ml_toolkit/persist.py` (`ModelMetadata`, `save_artifact`) |
| **Async Event Stream** | Decouples training loop from slow DB/tracker writes | Redis Streams / Lists (`XADD` / `LPUSH`) |

- **Mental Model:** A lab notebook that automatically stamps every sample vial (`model.joblib`) with a barcode (`version`) and a typed manifest (`.meta.json`) so nobody ever asks *"Which data and parameters made `v3`?"*

---

## 3. How It Works Internally
1. **Configuration:** Instantiate `ProjectConfig(seed=42, roles=ColumnRoles(...))` as a frozen dataclass so training code cannot mutate config mid-run.
2. **Training & Evaluation:** Fit the `Pipeline`, compute metrics via `evaluate_classification` / `evaluate_regression`, and collect `best_params_` if tuned.
3. **Artifact Persistence:** `save_artifact` writes `<model_name>-<version>.joblib` and `<model_name>-<version>.meta.json` atomically into `artifact_dir`.
4. **Async Telemetry (Production):** Training workers push lightweight JSON run events to a Redis stream/queue; a background consumer flushes them to PostgreSQL / MLflow / S3 without slowing down training iterations.

```mermaid
flowchart LR
    C["ProjectConfig (seed, roles)"] --> T["Train & Tune Pipeline"]
    T --> E["Evaluate Metrics"]
    E --> S["save_artifact (.joblib + .meta.json)"]
    E --> R["Redis Stream / Queue (Async Log)"]
    R --> W["Background Worker -> Metrics DB"]
```

---

## 4. Interfaces & Abstractions
- Configuration dataclasses live in `ml_toolkit/config.py` (`ProjectConfig`, `ColumnRoles`, `DEFAULT_SEED`).
- Persistence helpers live in `ml_toolkit/persist.py` (`ModelMetadata`, `save_artifact`, `load_artifact`).

```python
# ml_toolkit/config.py (excerpt) & ml_toolkit/persist.py (interface summary)
# ProjectConfig(seed=42, artifact_dir=Path("artifacts"), roles=ColumnRoles(...))
# save_artifact(estimator, out_dir, *, model_name, version, metrics) -> Path
```

---

## 5. Minimal Verified Example
> **Setup:** Uses `ProjectConfig` from `ml_toolkit/config.py`, `evaluate_classification` from `ml_toolkit/evaluate.py`, and `save_artifact` from `ml_toolkit/persist.py`.

```python
# scratch_tracking_demo.py
import tempfile
from pathlib import Path
from sklearn.datasets import make_classification
from ml_toolkit.config import ProjectConfig, ColumnRoles
from ml_toolkit.model_zoo import get_model
from ml_toolkit.evaluate import evaluate_classification
from ml_toolkit.persist import save_artifact

cfg = ProjectConfig(seed=42, roles=ColumnRoles(numeric=("f0", "f1", "f2", "f3")))
X, y = make_classification(n_samples=120, n_features=4, random_state=cfg.seed)

model = get_model("logistic_regression", random_state=cfg.seed).fit(X, y)
metrics = evaluate_classification(y, model.predict(X), model.predict_proba(X))

with tempfile.TemporaryDirectory() as tmp:
    artifact_path = save_artifact(model, Path(tmp), model_name="logreg", version="v1", metrics=metrics)
    meta_text = artifact_path.with_suffix(".meta.json").read_text(encoding="utf-8")
    print("Saved:", artifact_path.name)
    print(meta_text)
```

**Observed Output (scratch-verified):**
```text
Saved: logreg-v1.joblib
{
  "model_name": "logreg",
  "version": "v1",
  "created_utc": "2026-12-14T05:49:51.592076+00:00",
  "metrics": {
    "accuracy": 0.9,
    "precision_macro": 0.9004449388209121,
    "recall_macro": 0.8999999999999999,
    "f1_macro": 0.899972214504029,
    "confusion_matrix": [
      [
        53,
        7
      ],
      [
        5,
        55
      ]
    ],
    "roc_auc": 0.9583333333333333,
    "pr_auc": 0.9544189563652953
  }
}
```

---

## 6. Edge Cases & Pitfalls

| Pitfall / Mistake | Why It Happens | Symptom / Failure | Fix |
| :--- | :--- | :--- | :--- |
| **Overwriting `latest.joblib`** | Saving without a semantic or timestamped `version` | Silent rollback impossibility; metrics mismatch in prod | Include immutable `version` (`v1`, git SHA, or UTC timestamp) |
| **Forgetting to set `random_state` everywhere** | Setting seed only on `train_test_split`, not on `XGBClassifier` or `MLP` | Non-reproducible metrics across runs | Thread `cfg.seed` into splitters, tuners, and estimators |
| **Synchronous HTTP logging inside inner loops** | Calling a remote tracking API after every Optuna trial or PyTorch batch | Training stalls on network latency or tracker downtime | Buffer locally or push events to a Redis queue (`XADD`) for async flushing |
| **Missing dataset / feature-schema fingerprint** | Logging metrics without `ColumnRoles` or data hash | Cannot tell which feature engineering version produced `v2` | Log `ColumnRoles` and dataset row/column counts or SHA-256 hash |

---

## 7. Best Practices
- **Freeze configuration:** Keep `ProjectConfig` and `ColumnRoles` as `frozen=True` dataclasses so experiments are immutable once started.
- **Log both mean and std for CV:** Record `cv_mean` and `cv_std` alongside single-split test metrics.
- **Separate artifact storage from metadata queries:** Store binary `.joblib`/`.onnx` blobs on disk/object storage and queryable JSON metadata in `.meta.json` or a lightweight DB.

---

## 8. When to Use & Comparison

| Option | Best For | Avoid When | Trade-Off |
| :--- | :--- | :--- | :--- |
| **`save_artifact` + `.meta.json`** | Lightweight, zero-server local/CI pipelines | Large teams needing central UI comparison across 1,000+ runs | Zero dependencies and git-friendly JSON; no built-in web dashboard |
| **Redis Queue + Metrics DB** | Distributed tuning workers & high-frequency PyTorch epoch logging | Single-script local experiments | Non-blocking training loop; requires running Redis + consumer worker |
| **Managed Trackers (MLflow / W&B)** | Multi-team model registries, artifact lineage, visual diffing | Air-gapped or minimal-dependency environments | Rich UI and lineage; heavier operational footprint |

---

## 9. Production Notes (Caching, Queues & Observability)
- **Caching:** Cache recent run summaries in Redis (`SETEX run:<id> 3600 <json>`) for fast dashboard reads without scanning disk `.meta.json` files.
- **Background Work:** Offload experiment metric/parameter logging to a Redis Stream (`XADD ml:experiments * payload <json>`) consumed by a background worker that writes to PostgreSQL/object storage; if the DB is temporarily down, training continues uninterrupted.
- **Telemetry:** Tag every logged run with `git_sha`, `python_version`, `sklearn_version`, `seed`, and `duration_sec` so environment drift is immediately visible.

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Why is setting `random_state=42` on `train_test_split` alone insufficient for reproducibility?</summary>

- **Concise Answer:** Estimators like `RandomForest`, `HistGradientBoosting`, `MLPClassifier`, and randomized tuners (`RandomizedSearchCV`, `TPESampler`) have their own internal RNGs. All of them must receive the same `seed` (`ProjectConfig.seed`), alongside `np.random.seed` / `torch.manual_seed` if used.
- **Go Deeper:** Even with fixed seeds, multi-threaded BLAS or GPU atomic operations can introduce tiny floating-point nondeterminism unless deterministic flags are enabled.
- **Common Trap:** Forgetting to pass `seed` into `random_tune(..., seed=cfg.seed)` while pinning it everywhere else.
</details>

<details>
<summary>2. [Intermediate] Why decouple experiment logging with a Redis queue in distributed training or hyperparameter sweeps?</summary>

- **Concise Answer:** Synchronous HTTP calls to a tracking server inside tight training or Optuna trial loops add network latency and turn tracking server outages into training failures. Pushing JSON events to a local/cluster Redis queue is sub-millisecond and lets a background worker batch-insert into the database.
- **Go Deeper:** Redis Streams (`XADD` + consumer groups `XREADGROUP`) provide at-least-once delivery and backpressure handling if the downstream database slows down.
- **Common Trap:** Logging every training mini-batch synchronously over HTTP, making network I/O slower than the GPU/CPU forward pass.
</details>

<details>
<summary>3. [Advanced] What minimum metadata must accompany a serialized `.joblib` model before production promotion?</summary>

- **Concise Answer:** Model name and immutable version, UTC creation timestamp, training/validation metrics, exact `ColumnRoles` / feature schema, library versions (`scikit-learn`, `xgboost`), and random seed.
- **Go Deeper:** In `scikit-learn`, loading a `.joblib` pickled under a different minor version can fail or misbehave; storing library versions in `.meta.json` catches compatibility mismatches before deployment.
- **Common Trap:** Deploying a `.joblib` file without recording the expected feature column order or preprocessing pipeline version.
</details>

---

## 11. Practice Exercises

<details>
<summary>Exercise 1: Add Git SHA & Library Versions to Run Metadata</summary>

- **Task:** Extend a tracking dict built from `ModelMetadata` to include `sklearn.__version__` and `cfg.seed` before serializing to JSON.
- **Solution:**
```python
import sklearn
from dataclasses import asdict

payload = {
    **asdict(meta),
    "seed": cfg.seed,
    "sklearn_version": sklearn.__version__,
}
```
</details>

---

## 12. Summary & Cheat Sheet
- Pin `ProjectConfig.seed` across splits, tuners, and estimators.
- Save every candidate model with an immutable `version` and `.meta.json` sidecar via `save_artifact`.
- Never block training loops on remote logging—offload telemetry to a Redis queue/stream.

---

## 13. Further Reading
- [scikit-learn Model Persistence & Security](https://scikit-learn.org/stable/model_persistence.html)
- [Redis Streams Documentation](https://redis.io/docs/latest/develop/data-types/streams/)

---

**Navigation:** [Prev: Tuning Priorities per Model Family](./03-tuning-priorities-per-model-family.md) | [Module Index](./README.md) | [Next: Explainability Toolkit](../16-explainability-and-fairness/README.md)
