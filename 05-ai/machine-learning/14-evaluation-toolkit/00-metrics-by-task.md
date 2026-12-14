# Metrics by Task (`ml_toolkit/evaluate.py`)

> One canonical evaluation module for regression, classification, clustering, and cross-validation summaries so every model card and workflow reports consistent, comparable metrics.

| Metadata | Value |
| :--- | :--- |
| **Level** | Beginner–Intermediate |
| **Prerequisites** | [Module 02: Preprocessing Toolkit](../02-preprocessing-toolkit/README.md), [Module 03: Model Registry](../03-model-registry/README.md) |
| **Time to Read** | 12 minutes |
| **Status** | Complete (scratch-verified) |
| **Version Baseline** | Python 3.14.0, scikit-learn 1.9.1, NumPy 2.4.6 |

---

## Table of Contents
1. [What & Why](#1-what--why)
2. [Core Concepts](#2-core-concepts)
3. [How It Works Internally](#3-how-it-works-internally)
4. [Interfaces & Abstractions (`ml_toolkit/evaluate.py`)](#4-interfaces--abstractions-ml_toolkitevaluatepy)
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
- **Definition:** `ml_toolkit/evaluate.py` is the single source of truth for computing task-specific performance dictionaries (`dict[str, float]` or `dict[str, Any]`) across regression, classification, clustering, and k-fold cross-validation.
- **Problem Statement:** Ad-hoc metric scripts scatter `accuracy_score`, `f1_score(..., average=...)`, and `root_mean_squared_error` across notebooks with inconsistent averaging (`macro` vs `weighted`), missing probability metrics (`roc_auc`, `pr_auc`), or crashes on edge cases like single-cluster outputs.
- **Real-World Relevance:** Standardized evaluation schemas allow automated CI gates, experiment trackers, and model cards to compare candidate models apples-to-apples before deployment.

---

## 2. Core Concepts
- **Regression (`evaluate_regression`):**
  - `rmse`: Root Mean Squared Error — penalizes large errors quadratically; same units as target $y$.
  - `mae`: Mean Absolute Error — linear penalty; robust to target outliers; same units as $y$.
  - `r2`: Coefficient of Determination ($1 - \text{SS}_{\text{res}} / \text{SS}_{\text{tot}}$) — fraction of variance explained; `0.0` equals predicting $\bar{y}$, negative values mean worse than the mean.
- **Classification (`evaluate_classification`):**
  - `accuracy`, `precision_macro`, `recall_macro`, `f1_macro` (`zero_division=0`), and `confusion_matrix`.
  - When `y_prob` is supplied and the target is binary (`len(np.unique(y_true)) == 2`), also computes threshold-free ranking metrics: `roc_auc` and `pr_auc` (`average_precision_score`).
- **Clustering (`evaluate_clustering`):**
  - Counts non-noise clusters (`unique - {-1}` for DBSCAN/HDBSCAN compatibility) and computes `silhouette` score when `n_clusters >= 2` (otherwise returns `NaN`).
- **Cross-Validation (`run_cv_evaluation`):**
  - Wraps `sklearn.model_selection.cross_validate` and aggregates every `test_*` array into `test_<metric>_mean` and `test_<metric>_std`.

---

## 3. How It Works Internally
Each evaluator accepts NumPy arrays, delegates to `scikit-learn` metric primitives, casts outputs to native Python `float` (or `.tolist()` for confusion matrices) so results are JSON-serializable, and guards against degenerate inputs.

```mermaid
flowchart LR
    A[y_true / y_pred / y_prob / X] --> B{Task Type}
    B -->|Regression| C[evaluate_regression: rmse, mae, r2]
    B -->|Classification| D[evaluate_classification: acc, macro P/R/F1, CM + optional AUC]
    B -->|Clustering| E[evaluate_clustering: n_clusters, silhouette or NaN]
    B -->|CV| F[run_cv_evaluation: test_*_mean & test_*_std]
```

---

## 4. Interfaces & Abstractions (`ml_toolkit/evaluate.py`)
All evaluation notes in this module reference the four verified functions below (tested with `ruff`, `mypy`, and `pytest` in `E:\Learning\ML-scratch\`).

```python
# ml_toolkit/evaluate.py
from __future__ import annotations

from typing import Any

import numpy as np
from sklearn.metrics import (
    accuracy_score,
    average_precision_score,
    confusion_matrix,
    f1_score,
    mean_absolute_error,
    precision_score,
    r2_score,
    recall_score,
    roc_auc_score,
    root_mean_squared_error,
    silhouette_score,
)
from sklearn.model_selection import cross_validate


def evaluate_regression(y_true: np.ndarray, y_pred: np.ndarray) -> dict[str, float]:
    return {
        "rmse": float(root_mean_squared_error(y_true, y_pred)),
        "mae": float(mean_absolute_error(y_true, y_pred)),
        "r2": float(r2_score(y_true, y_pred)),
    }


def evaluate_classification(
    y_true: np.ndarray,
    y_pred: np.ndarray,
    y_prob: np.ndarray | None = None,
) -> dict[str, Any]:
    out: dict[str, Any] = {
        "accuracy": float(accuracy_score(y_true, y_pred)),
        "precision_macro": float(precision_score(y_true, y_pred, average="macro", zero_division=0)),
        "recall_macro": float(recall_score(y_true, y_pred, average="macro", zero_division=0)),
        "f1_macro": float(f1_score(y_true, y_pred, average="macro", zero_division=0)),
        "confusion_matrix": confusion_matrix(y_true, y_pred).tolist(),
    }
    if y_prob is not None and len(np.unique(y_true)) == 2:
        probs = y_prob[:, 1] if y_prob.ndim == 2 else y_prob
        out["roc_auc"] = float(roc_auc_score(y_true, probs))
        out["pr_auc"] = float(average_precision_score(y_true, probs))
    return out


def evaluate_clustering(X: np.ndarray, labels: np.ndarray) -> dict[str, float]:
    unique = set(labels.tolist())
    n_clusters = len(unique - {-1})
    if n_clusters < 2:
        return {"n_clusters": float(n_clusters), "silhouette": float("nan")}
    return {
        "n_clusters": float(n_clusters),
        "silhouette": float(silhouette_score(X, labels)),
    }


def run_cv_evaluation(
    estimator: Any,
    X: Any,
    y: Any,
    *,
    cv: Any,
    scoring: str | list[str],
) -> dict[str, float]:
    res = cross_validate(estimator, X, y, cv=cv, scoring=scoring, return_train_score=False)
    summary: dict[str, float] = {}
    for k, vals in res.items():
        if k.startswith("test_"):
            summary[f"{k}_mean"] = float(np.mean(vals))
            summary[f"{k}_std"] = float(np.std(vals))
    return summary
```

---

## 5. Minimal Verified Example
> **Setup:** Calls `evaluate_regression`, `evaluate_classification`, and `evaluate_clustering` from `ml_toolkit/evaluate.py`.

```python
from sklearn.cluster import KMeans
from sklearn.datasets import make_blobs, make_classification, make_regression
from sklearn.linear_model import LogisticRegression, Ridge
from sklearn.model_selection import train_test_split
from ml_toolkit.evaluate import evaluate_classification, evaluate_clustering, evaluate_regression

Xr, yr = make_regression(n_samples=200, n_features=5, noise=10.0, random_state=42)
Xr_tr, Xr_te, yr_tr, yr_te = train_test_split(Xr, yr, test_size=0.2, random_state=42)
print("REG:", evaluate_regression(yr_te, Ridge().fit(Xr_tr, yr_tr).predict(Xr_te)))

Xc, yc = make_classification(n_samples=300, n_features=10, weights=[0.8, 0.2], random_state=42)
Xc_tr, Xc_te, yc_tr, yc_te = train_test_split(Xc, yc, test_size=0.2, stratify=yc, random_state=42)
clf = LogisticRegression(random_state=42).fit(Xc_tr, yc_tr)
print("CLF:", evaluate_classification(yc_te, clf.predict(Xc_te), clf.predict_proba(Xc_te)))

Xb, _ = make_blobs(n_samples=150, centers=3, random_state=42)
print("CLU:", evaluate_clustering(Xb, KMeans(n_clusters=3, random_state=42, n_init=10).fit(Xb).labels_))
```

**Observed Output (scratch-verified):**
```text
REG: {'rmse': 9.158190539254733, 'mae': 7.6415627790214105, 'r2': 0.990331295605128}
CLF: {'accuracy': 0.95, 'precision_macro': 0.9177018633540373, 'recall_macro': 0.9402618657937807, 'f1_macro': 0.9283154121863799, 'confusion_matrix': [[45, 2], [1, 12]], 'roc_auc': 0.9410801963993453, 'pr_auc': 0.9182864144402605}
CLU: {'n_clusters': 3.0, 'silhouette': 0.844795031920084}
```

---

## 6. Edge Cases & Pitfalls

| Pitfall / Mistake | Why It Happens | Symptom / Failure | Fix |
| :--- | :--- | :--- | :--- |
| Passing 2D `predict_proba` to `roc_auc_score` directly | `roc_auc_score` expects 1D positive-class probabilities for binary targets | `ValueError: y should be a 1d array` | `evaluate_classification` slices `y_prob[:, 1]` when `y_prob.ndim == 2` |
| Computing `silhouette_score` on 1 cluster (or all noise `-1`) | Silhouette requires at least 2 distinct clusters | `ValueError: Number of labels is 1` | `evaluate_clustering` checks `n_clusters < 2` and returns `NaN` |
| Zero predicted positives for a class | Precision/F1 divides by `TP + FP = 0` | `UndefinedMetricWarning` or `NaN` | `zero_division=0` is set explicitly in `evaluate_classification` |
| Multiclass `y_prob` with binary-only AUC branch | `len(np.unique(y_true)) == 2` is False for 3+ classes | `roc_auc`/`pr_auc` omitted for multiclass | Use `roc_auc_score(..., multi_class="ovr")` explicitly when needed |

---

## 7. Best Practices
- Always pass `y_prob=clf.predict_proba(X_test)` for binary classifiers so threshold-independent `roc_auc` and `pr_auc` are logged alongside thresholded `f1_macro`.
- Report both `rmse` and `mae` for regression: a large gap (`rmse >> mae`) signals heavy-tailed residuals or outliers.
- Pair `evaluate_classification` with threshold tuning in [`13-postprocessing-toolkit/`](../13-postprocessing-toolkit/README.md) when class costs are asymmetric.

---

## 8. When to Use & Comparison

| Metric / Helper | Best For | Avoid When | Trade-Off |
| :--- | :--- | :--- | :--- |
| **`rmse` vs `mae`** | `rmse` when large errors are costly; `mae` for outlier robustness | Comparing across datasets with different target scales | `r2` is scale-free, whereas `rmse`/`mae` are in target units |
| **`f1_macro` vs `accuracy`** | Imbalanced classification (`f1_macro` weights all classes equally) | Purely balanced costs where only total error rate matters | `f1_macro` can be noisy if a class has very few support samples |
| **`roc_auc` vs `pr_auc`** | `roc_auc` for balanced ranking; `pr_auc` for rare positives | Thresholded deployment decisions (use confusion matrix + threshold tuning) | `pr_auc` baseline equals positive prevalence, not `0.5` |

---

## 9. Production Notes (Caching, Queues & Observability)
- **Serialization:** All returned scalars are cast to native `float` (and confusion matrices to nested `list`), making outputs directly JSON-serializable for experiment logs and monitoring payloads.
- **Background Work:** Computing `silhouette_score` is $O(n^2)$ in sample count; for large clustering datasets ($n > 20{,}000$), pass `sample_size` or offload evaluation to a background worker.
- **Telemetry:** Log metric dictionaries with model version, dataset hash, and split name (`val` vs `test`) to detect silent regressions.

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Why should you log both RMSE and MAE on a regression problem?</summary>

- **Concise Answer:** RMSE squares residuals before averaging, so a few large errors dominate it, whereas MAE weights all errors linearly. Comparing `rmse` and `mae` immediately reveals whether error comes from consistent small noise or a handful of extreme outliers.
- **Go Deeper:** Under Gaussian noise, $\text{RMSE} \approx \sqrt{\pi / 2}\,\text{MAE} \approx 1.253\,\text{MAE}$. A much larger ratio indicates heavy tails or outliers.
- **Common Trap:** Using $R^2$ alone and missing that predictions are off by an unacceptable absolute margin in business units.
</details>

<details>
<summary>2. [Intermediate] Why does `evaluate_clustering` subtract `{-1}` before checking `n_clusters < 2`?</summary>

- **Concise Answer:** Density-based clusterers such as DBSCAN and HDBSCAN label noise/outlier points as `-1`. Counting `-1` as a cluster would inflate `n_clusters` and could make 1 real cluster + noise look like 2 clusters.
- **Go Deeper:** `silhouette_score` requires at least 2 valid clusters to compute inter-cluster separation ($b(i)$).
- **Common Trap:** Passing raw `len(set(labels))` and crashing or misreporting `n_clusters` on DBSCAN outputs.
</details>

<details>
<summary>3. [Intermediate] When can `roc_auc` be high while `f1_macro` at default threshold 0.5 is poor?</summary>

- **Concise Answer:** `roc_auc` measures ranking quality across all thresholds, whereas `f1_macro` evaluates hard predictions at a fixed threshold (typically `0.5`). On imbalanced data or uncalibrated models, probabilities may rank positives above negatives cleanly yet all fall below `0.5`.
- **Go Deeper:** Threshold optimization (e.g., maximizing $F_1$ on validation probabilities) resolves this without retraining the model.
- **Common Trap:** Discarding a strong ranking model because default `predict()` at `0.5` yielded low recall.
</details>

---

## 11. Practice Exercises

<details>
<summary>Exercise 1: Interpret a Regression & Clustering Output</summary>

- **Task:** Suppose `evaluate_regression` returns `{'rmse': 45.0, 'mae': 12.0, 'r2': 0.82}` and `evaluate_clustering` returns `{'n_clusters': 1.0, 'silhouette': nan}`. What does each result tell you?
- **Solution:**
```text
1. Regression: RMSE (45.0) >> MAE (12.0) (~3.75x) indicates a few severe outlier residuals despite decent overall variance explained (R2 = 0.82). Inspect worst-error samples or consider Huber/quantile loss.
2. Clustering: Only 1 non-noise cluster was found, so silhouette is undefined (NaN). Adjust eps/min_samples (DBSCAN) or n_clusters (KMeans).
```
</details>

---

## 12. Summary & Cheat Sheet
- Use `evaluate_regression`, `evaluate_classification`, `evaluate_clustering`, and `run_cv_evaluation` from `ml_toolkit/evaluate.py` as the single evaluation interface.
- Regression: `rmse` (outlier-sensitive), `mae` (robust), `r2` (variance explained).
- Classification: `accuracy`, `precision_macro`, `recall_macro`, `f1_macro`, `confusion_matrix`, plus `roc_auc` and `pr_auc` when `y_prob` is provided for binary targets.
- Clustering: `n_clusters` (excluding `-1`) and `silhouette` (`NaN` if `< 2` clusters).

---

## 13. Further Reading
- [scikit-learn Metrics and Scoring](https://scikit-learn.org/stable/modules/model_evaluation.html)

---

**Navigation:** [Prev: Module Index](./README.md) | [Module Index](./README.md) | [Next: Baselines & Sanity Checks](./01-baselines-and-sanity-checks.md)
