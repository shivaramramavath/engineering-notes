# 00. Predictions to Outputs (`ml_toolkit/postprocess.py`)

> Raw model outputs (`predict`, `predict_proba`, `decision_function`) are mathematical artifacts; postprocessing translates them into calibrated probabilities, business decisions, uncertainty intervals, and typed API contracts.

| Metadata | Value |
| :--- | :--- |
| **Level** | Beginner |
| **Prerequisites** | [Module Index](./README.md), [03-preprocessing-toolkit](../03-preprocessing-toolkit/README.md) |
| **Time to Read** | 15 minutes |
| **Status** | Complete |
| **Version Baseline** | Python `3.14.0`, scikit-learn `1.9.1`, NumPy `2.4.6`, pandas `3.0.3` |

---

## Table of Contents
1. [What & Why](#1-what--why)
2. [Verified Toolkit Implementation](#2-verified-toolkit-implementation)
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
- **Definition:** Postprocessing is the deterministic, leak-free transformation layer applied *after* model inference (`predict`, `predict_proba`, `score_samples`) to produce domain-valid, decision-ready outputs.
- **Problem Statement:** Models are trained to optimize mathematical losses (MSE, log-loss, hinge loss, split impurity) in transformed spaces (log targets, integer-encoded labels, uncalibrated margins). Shipping those raw numbers causes silent failures: negative price forecasts, overconfident tree probabilities, suboptimal 0.50 binary thresholds on imbalanced data, or unactionable cluster IDs.
- **Real-World Relevance:** Every production ML system—from fraud alerting and dynamic pricing to medical triage and recommender ranking—relies on postprocessing to enforce business constraints, quantify uncertainty, and serialize typed responses.

---

## 2. Verified Toolkit Implementation

All notes in `13-postprocessing-toolkit/` import from this single verified module in `E:\Learning\ML-scratch\ml_toolkit\postprocess.py` (verified with `ruff`, `mypy`, and `pytest`).

```python
# ml_toolkit/postprocess.py
from __future__ import annotations

from collections.abc import Sequence
from dataclasses import dataclass
from typing import Any

import numpy as np
import pandas as pd
from sklearn.calibration import CalibratedClassifierCV
from sklearn.preprocessing import LabelEncoder


@dataclass(frozen=True)
class PredictionResponse:
    label: str | int | float
    probability: float | None = None
    interval: tuple[float, float] | None = None


def inverse_log_transform(y_log: np.ndarray) -> np.ndarray:
    return np.expm1(y_log)


def decode_labels(encoded: np.ndarray, encoder: LabelEncoder) -> np.ndarray:
    return np.asarray(encoder.inverse_transform(encoded))


def calibrate_classifier(base_estimator: Any, X: Any, y: Any, method: str = "sigmoid") -> CalibratedClassifierCV:
    cal = CalibratedClassifierCV(estimator=base_estimator, method=method, cv=3)
    cal.fit(X, y)
    return cal


def select_threshold_for_f1(y_true: np.ndarray, y_prob: np.ndarray) -> float:
    best_t = 0.5
    best_f1 = -1.0
    for t in np.linspace(0.1, 0.9, 17):
        preds = (y_prob >= t).astype(int)
        tp = int(np.sum((preds == 1) & (y_true == 1)))
        fp = int(np.sum((preds == 1) & (y_true == 0)))
        fn = int(np.sum((preds == 0) & (y_true == 1)))
        denom = 2 * tp + fp + fn
        f1 = (2 * tp / denom) if denom > 0 else 0.0
        if f1 > best_f1:
            best_f1 = f1
            best_t = float(t)
    return best_t


def top_k_indices(scores: np.ndarray, k: int) -> np.ndarray:
    return np.argsort(scores)[::-1][:k]


def conformal_residual_interval(
    y_cal_true: np.ndarray,
    y_cal_pred: np.ndarray,
    y_new_pred: np.ndarray,
    alpha: float = 0.1,
) -> tuple[np.ndarray, np.ndarray]:
    q = float(np.quantile(np.abs(y_cal_true - y_cal_pred), 1.0 - alpha))
    return y_new_pred - q, y_new_pred + q


def profile_clusters(df: pd.DataFrame, labels: Sequence[int]) -> pd.DataFrame:
    tagged = df.copy()
    tagged["cluster"] = list(labels)
    return tagged.groupby("cluster", as_index=True).mean(numeric_only=True)


def anomaly_alerts(scores: np.ndarray, quantile_cutoff: float = 0.05) -> np.ndarray:
    threshold = float(np.quantile(scores, quantile_cutoff))
    return scores <= threshold
```

---

## 3. How It Works Internally

Postprocessing mirrors preprocessing in reverse—and must obey the exact same **fit-on-train/cal, apply-on-test** discipline:

```mermaid
flowchart LR
    A["Raw Model Output"] --> B{"Task Type?"}
    B -->|Regression| C["inverse_log_transform + conformal_residual_interval"]
    B -->|Classification| D["calibrate_classifier + select_threshold_for_f1 + decode_labels"]
    B -->|Ranking / Recs| E["top_k_indices"]
    B -->|Clustering| F["profile_clusters"]
    B -->|Anomaly| G["anomaly_alerts"]
    C --> H["PredictionResponse"]
    D --> H
```

1. **Stateful postprocessors** (`calibrate_classifier`, `select_threshold_for_f1`, `conformal_residual_interval`, `anomaly_alerts` quantile threshold) learn parameters (`CalibratedClassifierCV` weights, threshold $t^*$, conformal quantile $q$) on **held-out validation/calibration data**—never on the test set and never on the same rows used to fit the base model.
2. **Stateless postprocessors** (`inverse_log_transform`, `top_k_indices`, `PredictionResponse`) are pure functions safe to run row-by-row at inference time.

---

## 4. Interfaces & Abstractions
- **Toolkit Source:** `ml_toolkit/postprocess.py` (above).
- **Data Contract:** `PredictionResponse` is a `@dataclass(frozen=True)` with `label: str | int | float`, `probability: float | None = None`, and `interval: tuple[float, float] | None = None`. Freezing it prevents accidental mutation between inference and API serialization.
- **Artifact Coupling:** Any stateful artifact (`LabelEncoder`, `CalibratedClassifierCV`, optimal threshold `t`, conformal `q`) must be persisted alongside the model in `ml_toolkit/persist.py`.

---

## 5. Minimal Verified Example
> **Setup:** Calls `ml_toolkit/postprocess.py` directly.

```python
import numpy as np
from ml_toolkit.postprocess import PredictionResponse, inverse_log_transform, top_k_indices

y_pred_log = np.log1p(np.array([100.0, 250.0, 1000.0]))
y_pred = inverse_log_transform(y_pred_log)
top2 = top_k_indices(y_pred, k=2)
resp = PredictionResponse(label=float(round(y_pred[top2[0]], 2)), interval=(950.0, 1050.0))
print(y_pred.round(2).tolist(), top2.tolist(), resp)
```

**Observed Output (scratch-verified):**
```text
[100.0, 250.0, 1000.0] [2, 1] PredictionResponse(label=1000.0, probability=None, interval=(950.0, 1050.0))
```

---

## 6. Edge Cases & Pitfalls

| Pitfall / Mistake | Why It Happens | Symptom / Failure | Fix |
| :--- | :--- | :--- | :--- |
| **Fitting postprocessors on training data** | Base model overfits train rows | Over-optimistic threshold $t^*$, under-covering conformal intervals | Use a dedicated calibration/OOF split |
| **Forgetting to save threshold / encoder** | Only `model.pkl` is persisted | API returns class `1` instead of `"churn"` or uses default `0.5` | Bundle postprocessing config with model artifact |
| **Tuning threshold on test set** | Peeking at test labels | Inflated F1 / recall that collapses in production | Tune on validation/OOF, evaluate once on test |
| **Mutating input DataFrames** | In-place column assignment | Side effects in caller code | `profile_clusters` calls `df.copy()` before tagging |

---

## 7. Best Practices
- Treat postprocessing as a first-class pipeline stage, versioned alongside preprocessing and model weights.
- Keep stateless transforms pure and vectorized (`np.expm1`, `np.argsort`).
- Never hardcode `0.5` as a binary classification threshold without checking class priors and business costs.
- Validate all final outputs against a strict schema (`PredictionResponse` / Pydantic) before returning them over HTTP.

---

## 8. When to Use & Comparison

| Approach | Best For | Avoid When | Trade-Off |
| :--- | :--- | :--- | :--- |
| **Dedicated postprocessing module (`ml_toolkit/postprocess.py`)** | Production ML pipelines, APIs, multi-model comparisons | One-off exploratory notebooks | Slight upfront structure for zero-bug reuse |
| **Ad-hoc inline scripts** | Quick EDA | Anything deployed or shared | Duplicated logic, silent train/serve skew |

---

## 9. Production Notes (Caching, Queues & Observability)
- **Caching:** Cache serialized `PredictionResponse` objects keyed by `(model_version, feature_hash)` when inputs repeat.
- **Background Work:** Batch postprocessing (e.g., `profile_clusters`, `anomaly_alerts` over daily windows) should run in background worker queues rather than blocking request threads.
- **Telemetry:** Log both raw model scores (`raw_prob`, `raw_pred`) and postprocessed outputs (`calibrated_prob`, `decision_label`, `threshold_used`) to detect calibration drift separately from feature drift.

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Why shouldn't you tune a classification threshold or fit a calibrator on the training set?</summary>

- **Concise Answer:** The base model already optimized its loss on the training set, so its training-set probabilities are systematically overconfident and its residuals are artificially small. Fitting a calibrator, threshold, or conformal quantile on training data bakes in that optimism, causing miscalibration and under-coverage in production.
- **Go Deeper:** Use either a separate held-out calibration split or out-of-fold (OOF) cross-validation predictions (`CalibratedClassifierCV(cv=3)` fits base estimators on $k-1$ folds and calibrates on the held-out fold).
- **Common Trap:** Tuning the threshold on the *test* set—which leaks test labels into model selection and invalidates your final metric.
</details>

<details>
<summary>2. [Intermediate] What is the difference between a stateless and a stateful postprocessor?</summary>

- **Concise Answer:** A stateless postprocessor (like `np.expm1` or `top_k_indices`) applies a fixed mathematical rule without learning parameters from data. A stateful postprocessor (like `CalibratedClassifierCV`, `select_threshold_for_f1`, or `conformal_residual_interval`) estimates parameters from a calibration dataset and must be persisted for inference.
- **Go Deeper:** Stateful postprocessors are vulnerable to distribution shift—if class priors or residual variance change in production, the stored threshold or conformal quantile becomes stale.
- **Common Trap:** Saving the model weights but forgetting to persist the `LabelEncoder` or optimal threshold, causing silent train/serve skew.
</details>

<details>
<summary>3. [Advanced] How do you structure postprocessing when multiple downstream consumers have different cost ratios?</summary>

- **Concise Answer:** Keep the ML model's output as a **well-calibrated probability** (or point estimate + uncertainty interval) and push the decision threshold or utility rule to the consumer/policy layer.
- **Go Deeper:** A calibrated probability is invariant to downstream cost changes as long as the data-generating process is stable. Different consumers (e.g., auto-block vs. manual review) can apply their own cost-optimal thresholds $t^* = C_{FP} / (C_{FP} + C_{FN})$ to the same calibrated probability.
- **Common Trap:** Hardcoding a single business threshold inside the training pipeline, forcing a full retrain whenever business costs change.
</details>

---

## 11. Practice Exercises

<details>
<summary>Exercise 1: Identify Stateful vs Stateless Steps</summary>

- **Task:** Classify each step as stateful or stateless and state which data split it may touch: (a) `inverse_log_transform`, (b) `select_threshold_for_f1`, (c) `top_k_indices`, (d) `conformal_residual_interval`.
- **Solution:**
```text
(a) inverse_log_transform: Stateless -> safe on any split / single inference row.
(b) select_threshold_for_f1: Stateful -> fit on validation/OOF split only; evaluate on test.
(c) top_k_indices: Stateless -> safe on any score vector.
(d) conformal_residual_interval: Stateful -> compute quantile q on calibration split only; apply to test/new predictions.
```
</details>

---

## 12. Summary & Cheat Sheet
- Postprocessing bridges raw model math and production decisions.
- Fit **stateful** postprocessors on validation/calibration/OOF splits—never train or test.
- Persist stateful artifacts (`LabelEncoder`, calibrator, threshold, quantile $q$) alongside the model.
- Use `PredictionResponse` as the single typed output contract.

---

## 13. Further Reading
- [scikit-learn: Probability Calibration](https://scikit-learn.org/stable/modules/calibration.html)
- [ML Serving Fundamentals (FastAPI)](../../../03-backend/fastapi/16-ai-and-ml-serving/01-serving-ml-models-with-fastapi.md)

---

**Navigation:** [Prev: Module Index](./README.md) | [Module Index](./README.md) | [Next: 01-inverse-transforms](./01-inverse-transforms.md)
