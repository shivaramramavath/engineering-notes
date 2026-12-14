# Cross-Validation Recipes (`run_cv_evaluation` + `get_cv_splitter`)

> Estimate out-of-sample generalization reliably across tabular, imbalanced, grouped, and temporal datasets using `ml_toolkit` CV helpers.

| Metadata | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [`00-metrics-by-task.md`](./00-metrics-by-task.md), [Module 02: Preprocessing Toolkit](../02-preprocessing-toolkit/README.md) |
| **Time to Read** | 12 minutes |
| **Status** | Complete (scratch-verified) |
| **Version Baseline** | Python 3.14.0, scikit-learn 1.9.1, NumPy 2.4.6 |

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
- **Definition:** Cross-validation (CV) partitions data into $k$ train/validation folds, fits the estimator (or full `Pipeline`) from scratch on each training fold, and aggregates out-of-fold scores into mean and standard deviation.
- **Problem Statement:** A single `train_test_split` can be unusually lucky or unlucky—especially on small or imbalanced datasets—giving noisy model comparisons.
- **Real-World Relevance:** `run_cv_evaluation` paired with `get_cv_splitter` enforces fold-level isolation and consistent mean/std reporting across all model families.

---

## 2. Core Concepts
- **`get_cv_splitter(kind, n_splits=5, seed=42)` (`ml_toolkit/splits.py`):**
  - `"kfold"` $\rightarrow$ `KFold(n_splits, shuffle=True, random_state=seed)`: standard i.i.d. regression.
  - `"stratified"` $\rightarrow$ `StratifiedKFold(n_splits, shuffle=True, random_state=seed)`: preserves class ratios in every fold (default for classification).
  - `"group"` $\rightarrow$ `GroupKFold(n_splits)`: keeps all rows sharing a group ID (e.g., `user_id`, `patient_id`) in the same fold so no entity leaks across train/val.
  - `"timeseries"` $\rightarrow$ `TimeSeriesSplit(n_splits)`: expanding-window forward splits; never trains on future data to predict the past.
- **`run_cv_evaluation(estimator, X, y, *, cv, scoring)` (`ml_toolkit/evaluate.py`):**
  - Calls `cross_validate(..., return_train_score=False)` and returns `test_<metric>_mean` and `test_<metric>_std` for every metric in `scoring`.

---

## 3. How It Works Internally
`run_cv_evaluation` clones the estimator once per fold, fits on $k-1$ folds, scores the held-out fold, and summarizes the $k$ scores.

```mermaid
flowchart LR
    A[get_cv_splitter kind] --> B[CV Splitter Object]
    B --> C[run_cv_evaluation: clone & fit per fold]
    C --> D[Collect test_metric across k folds]
    D --> E[Return test_metric_mean & test_metric_std]
```

---

## 4. Interfaces & Abstractions
- `run_cv_evaluation` is defined in [`00-metrics-by-task.md`](./00-metrics-by-task.md) (`ml_toolkit/evaluate.py`).
- `get_cv_splitter` is defined in `ml_toolkit/splits.py` (see [Module 02: Preprocessing Toolkit](../02-preprocessing-toolkit/README.md)).
- Always pass a full `sklearn.pipeline.Pipeline` (preprocessing + estimator) as `estimator` to `run_cv_evaluation` so scalers, imputers, and encoders are fit *inside* each fold.

---

## 5. Minimal Verified Example
> **Setup:** Combines `get_cv_splitter("stratified", n_splits=5, seed=42)` and `run_cv_evaluation` from `ml_toolkit`.

```python
from sklearn.datasets import make_classification
from sklearn.linear_model import LogisticRegression
from ml_toolkit.evaluate import run_cv_evaluation
from ml_toolkit.splits import get_cv_splitter

Xc, yc = make_classification(n_samples=300, n_features=10, weights=[0.8, 0.2], random_state=42)
cv_strat = get_cv_splitter("stratified", n_splits=5, seed=42)
summary = run_cv_evaluation(
    LogisticRegression(random_state=42),
    Xc,
    yc,
    cv=cv_strat,
    scoring=["accuracy", "f1_macro", "roc_auc"],
)
print("CV:", summary)
```

**Observed Output (scratch-verified):**
```text
CV: {'test_accuracy_mean': 0.95, 'test_accuracy_std': 0.018257418583505554, 'test_f1_macro_mean': 0.9208118255070717, 'test_f1_macro_std': 0.03399049402697946, 'test_roc_auc_mean': 0.9542007637752319, 'test_roc_auc_std': 0.02797011322388658}
```

---

## 6. Edge Cases & Pitfalls

| Pitfall / Mistake | Why It Happens | Symptom / Failure | Fix |
| :--- | :--- | :--- | :--- |
| Using `kfold` on time-ordered data | Shuffling mixes future timestamps into training folds | Artificially high CV scores that collapse in production | Use `get_cv_splitter("timeseries")` |
| Using `kfold` when rows share `user_id` / `session_id` | Same entity appears in both train and validation folds | Model memorizes entity IDs instead of generalizing | Use `get_cv_splitter("group")` and pass `groups=` to `cross_validate` |
| Fitting `StandardScaler` or `SMOTE` before `run_cv_evaluation` | Test-fold statistics leak into training folds | Optimistically biased CV score | Put all preprocessing inside an `sklearn.pipeline.Pipeline` |
| Using `n_splits=10` on rare-class data with `< 10` positives | Some folds end up with 0 positive samples | `roc_auc_score` raises `ValueError` or returns `NaN` | Lower `n_splits` (e.g., `5` or `3`) with `stratified` |

---

## 7. Best Practices
- Match the splitter to the data-generating process: `stratified` for classification, `kfold` for i.i.d. regression, `group` for multi-row entities, `timeseries` for temporal data.
- Keep a **final held-out test set** untouched until after CV-based model selection and hyperparameter tuning finish.
- Report both `_mean` and `_std`: a slightly lower mean with half the variance often generalizes better in production.

---

## 8. When to Use & Comparison

| Splitter (`kind`) | Best For | Avoid When | Trade-Off |
| :--- | :--- | :--- | :--- |
| **`kfold`** | I.i.d. regression | Imbalanced classification, grouped, or time-series data | Fast, simple, but ignores class balance |
| **`stratified`** | Binary & multiclass classification | Continuous regression targets or temporal order | Preserves class proportions per fold |
| **`group`** | Multiple observations per user/patient/device | When group sizes vary wildly (consider `StratifiedGroupKFold`) | Prevents entity leakage; fold sizes may be unequal |
| **`timeseries`** | Forecasting / temporal logs | I.i.d. tabular snapshots | Respects causal order; earlier folds have smaller training sets |

---

## 9. Production Notes (Caching, Queues & Observability)
- **Compute Cost:** $k$-fold CV multiplies training time by $k$; for expensive GBDTs on large datasets, use `n_splits=3` or a single time-based validation split during rapid iteration, then `n_splits=5` for final selection.
- **Reproducibility:** Always fix `seed=42` in `get_cv_splitter` so competing models are evaluated on identical fold partitions.

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Why should you use `StratifiedKFold` instead of `KFold` for classification?</summary>

- **Concise Answer:** `StratifiedKFold` ensures every fold has the same class distribution as the full dataset. With plain `KFold` on imbalanced data, some folds may receive too few (or zero) minority-class examples, inflating metric variance.
- **Go Deeper:** `StratifiedKFold` is especially critical when computing `roc_auc` or `f1_macro` per fold, because a fold with zero positives makes `roc_auc` undefined.
- **Common Trap:** Using `KFold` by default for classification without checking class counts.
</details>

<details>
<summary>2. [Intermediate] When is `GroupKFold` mandatory even if your classes are balanced?</summary>

- **Concise Answer:** Whenever multiple rows belong to the same underlying entity (e.g., multiple visits per patient, multiple transactions per user, or augmented copies of the same image). Without `GroupKFold`, the model can memorize entity-specific signatures present in both train and validation folds.
- **Go Deeper:** If you need both group isolation and class balance, use `StratifiedGroupKFold`.
- **Common Trap:** Splitting at the row level instead of the entity level.
</details>

<details>
<summary>3. [Advanced] Why does `run_cv_evaluation` compute `np.std(vals)` across $k$ folds, and why shouldn't you treat `mean +/- 1.96 * std / sqrt(k)` as an exact confidence interval?</summary>

- **Concise Answer:** Training folds overlap by $(k-2)/(k-1)$ of their data, so the $k$ fold scores are not independent samples. Treating them as i.i.d. underestimates the true standard error.
- **Go Deeper:** `std` is still valuable as a fold-to-fold stability diagnostic, while formal model comparisons should use corrected tests or held-out paired tests (see [`04-statistical-comparison-of-models.md`](./04-statistical-comparison-of-models.md)).
- **Common Trap:** Running a naive paired t-test on 5-fold CV scores and claiming statistical significance.
</details>

---

## 11. Practice Exercises

<details>
<summary>Exercise 1: Choose the Right Splitter</summary>

- **Task:** Pick the `get_cv_splitter` `kind` for: (a) predicting house prices from independent listings, (b) predicting 30-day hospital readmission with multiple admissions per patient, (c) predicting next-week store demand.
- **Solution:**
```text
(a) "kfold" (i.i.d. regression)
(b) "group" (patient_id groups prevent patient leakage; or StratifiedGroupKFold if imbalanced)
(c) "timeseries" (temporal order; no future leakage)
```
</details>

---

## 12. Summary & Cheat Sheet
- Pair `get_cv_splitter(kind, n_splits=5, seed=42)` with `run_cv_evaluation(estimator, X, y, cv=cv, scoring=...)`.
- Always wrap preprocessing inside a `Pipeline` before passing to `run_cv_evaluation`.
- Report both `test_<metric>_mean` and `test_<metric>_std`.

---

## 13. Further Reading
- [scikit-learn Cross-Validation](https://scikit-learn.org/stable/modules/cross_validation.html)

---

**Navigation:** [Prev: Baselines & Sanity Checks](./01-baselines-and-sanity-checks.md) | [Module Index](./README.md) | [Next: Learning & Validation Curves](./03-learning-and-validation-curves.md)
