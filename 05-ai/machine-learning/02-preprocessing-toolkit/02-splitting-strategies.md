# 02 — Splitting Strategies

> Partition data into leakage-free train, validation, and test sets—or cross-validation folds—matched to your data's independence, class balance, group, and time structure.

| Metadata | Value |
| :--- | :--- |
| **Level** | Beginner to Intermediate |
| **Prerequisites** | [01 — Loading & Validating Data](./01-loading-and-validating-data.md) |
| **Time to Read** | 15 minutes |
| **Status** | Complete |
| **Version Baseline** | Python `3.14.0`, scikit-learn `1.9.1` |

---

## Table of Contents
1. [What & Why](#1-what--why)
2. [Core Concepts](#2-core-concepts)
3. [How It Works Internally](#3-how-it-works-internally)
4. [Interfaces & Abstractions (`ml_toolkit/splits.py`)](#4-interfaces--abstractions-ml_toolkitsplitspy)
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
- **Definition:** Data splitting separates observations into disjoint subsets for model fitting (**train**), hyperparameter/threshold selection (**validation**), and unbiased final evaluation (**test**).
- **Problem Statement:** Evaluating a model on data it has already seen—or data correlated with training rows via shared users, patients, or future timestamps—produces artificially optimistic metrics that collapse in production.
- **Real-World Relevance:** Choosing the right splitter (`StratifiedKFold`, `GroupKFold`, `TimeSeriesSplit`) is the single highest-leverage defense against data leakage.

---

## 2. Core Concepts
- **Key Terms & Invariants:**
  - **Train / Val / Test (`split_train_val_test`):** Two-stage split where `test_df` is carved out first, then `val_df` is carved from `train_val` using `rel_val = val_size / (1.0 - test_size)` so final proportions match `val_size` and `test_size` of the original dataset.
  - **K-Fold (`"kfold"`):** Shuffled $k$-way partition for i.i.d. regression.
  - **Stratified K-Fold (`"stratified"`):** Preserves class proportions across every fold (essential for classification, especially imbalanced targets).
  - **Group K-Fold (`"group"`):** Ensures all rows sharing a `group_col` (e.g., `patient_id`, `user_id`) stay in the same fold—never split across train and validation.
  - **Time-Series Split (`"timeseries"`):** Expanding-window temporal split where training indices always precede validation indices (`train < val`).

---

## 3. How It Works Internally
Notice the exact math in `split_train_val_test`: if `test_size=0.15` and `val_size=0.15`, the remaining `train_val` pool is `0.85` of the original rows. To make `val_df` equal `0.15` of the *original* dataset, the second split uses `rel_val = 0.15 / (1.0 - 0.15) = 0.1765`.

```mermaid
flowchart TD
    A[Full Dataset 100%] --> B[test_df: 15%]
    A --> C[train_val: 85%]
    C --> D["val_df: 0.15 / 0.85 of train_val (15% total)"]
    C --> E["train_df: remaining (70% total)"]
```

---

## 4. Interfaces & Abstractions (`ml_toolkit/splits.py`)
All holdout and cross-validation splitters live in `ml_toolkit/splits.py`.

```python
# ml_toolkit/splits.py
from __future__ import annotations

from collections.abc import Iterator

import numpy as np
import pandas as pd
from sklearn.model_selection import (
    GroupKFold,
    KFold,
    StratifiedKFold,
    TimeSeriesSplit,
    train_test_split,
)


def split_train_val_test(
    df: pd.DataFrame,
    target_col: str,
    *,
    val_size: float = 0.15,
    test_size: float = 0.15,
    stratify: bool = False,
    seed: int = 42,
) -> tuple[pd.DataFrame, pd.DataFrame, pd.DataFrame]:
    strat = df[target_col] if stratify else None
    train_val, test_df = train_test_split(
        df, test_size=test_size, random_state=seed, stratify=strat
    )
    rel_val = val_size / (1.0 - test_size)
    strat_tv = train_val[target_col] if stratify else None
    train_df, val_df = train_test_split(
        train_val, test_size=rel_val, random_state=seed, stratify=strat_tv
    )
    return train_df.reset_index(drop=True), val_df.reset_index(drop=True), test_df.reset_index(drop=True)


def get_cv_splitter(
    kind: str,
    *,
    n_splits: int = 5,
    seed: int = 42,
) -> KFold | StratifiedKFold | GroupKFold | TimeSeriesSplit:
    if kind == "kfold":
        return KFold(n_splits=n_splits, shuffle=True, random_state=seed)
    if kind == "stratified":
        return StratifiedKFold(n_splits=n_splits, shuffle=True, random_state=seed)
    if kind == "group":
        return GroupKFold(n_splits=n_splits)
    if kind == "timeseries":
        return TimeSeriesSplit(n_splits=n_splits)
    raise ValueError(f"Unknown CV splitter kind: {kind}")


def iter_cv_indices(
    splitter: KFold | StratifiedKFold | GroupKFold | TimeSeriesSplit,
    X: pd.DataFrame,
    y: pd.Series | None = None,
    groups: pd.Series | None = None,
) -> Iterator[tuple[np.ndarray, np.ndarray]]:
    return splitter.split(X, y, groups)
```

---

## 5. Minimal Verified Example
> **Setup:** Uses `split_train_val_test` and `get_cv_splitter` from `ml_toolkit/splits.py`, verified in `E:\Learning\ML-scratch\tests\test_toolkit.py`.

```python
from ml_toolkit import get_cv_splitter, split_train_val_test

tr, va, te = split_train_val_test(df, "target", val_size=0.2, test_size=0.2, stratify=True)
cv = get_cv_splitter("stratified", n_splits=2)
print(len(tr), len(va), len(te), type(cv).__name__)
```

**Observed Output (scratch-verified on 10-row DataFrame):**
```text
6 2 2 StratifiedKFold
```

---

## 6. Edge Cases & Pitfalls

| Pitfall / Mistake | Why It Happens | Symptom / Failure | Fix |
| :--- | :--- | :--- | :--- |
| Using random `KFold` on time series | Shuffling ignores temporal order | Model learns future patterns; production accuracy collapses | Sort chronologically and use `TimeSeriesSplit` |
| Splitting multi-row users randomly | Same user appears in train and test | Model memorizes user IDs/habits instead of generalizing | Use `GroupKFold` with `groups=df[roles.group_col]` |
| `stratify=True` with rare classes (`n < 2`) | `train_test_split` cannot put 1 sample in both splits | `ValueError: The least populated class in y has only 1 member` | Merge rare classes, collect more data, or disable stratification |
| Touching `test_df` during hyperparameter tuning | Tuning until test metric looks good | Overfitting to the test set (optimistic bias) | Tune only on `val_df` or CV over `train_val`; evaluate `test_df` once |

---

## 7. Best Practices
- **Split first, preprocess second:** Never compute scaling, imputation, or encoding statistics before calling `split_train_val_test()`.
- Reset indices (`reset_index(drop=True)`) after splitting—`split_train_val_test` does this automatically so positional indexing stays aligned.
- For small datasets (`N < 5,000`), prefer `k`-fold CV (or nested CV) over a single static validation split to reduce evaluation variance.

---

## 8. When to Use & Comparison

| Splitter | Best For | Avoid When | Trade-Off |
| :--- | :--- | :--- | :--- |
| **`split_train_val_test`** | Large datasets where 1 holdout val/test is fast & stable | Small datasets (`N < 1,000`) with high split variance | Fast ($1\times$ fit), higher variance than CV |
| **`KFold` (`"kfold"`)** | I.i.d. regression tasks | Classification (unbalanced) or grouped/temporal data | Uses all data for eval; $k\times$ training cost |
| **`StratifiedKFold` (`"stratified"`)** | Classification (balanced or imbalanced) | Continuous regression targets | Preserves class ratios per fold |
| **`GroupKFold` (`"group"`)** | Repeated measurements per user/patient/device | When group sizes are wildly skewed without stratification | Prevents entity leakage; fold sizes can vary |
| **`TimeSeriesSplit` (`"timeseries"`)** | Forecasting and temporal tabular data | Non-temporal i.i.d. data | Respects causality; earlier folds have smaller train sets |

---

## 9. Production Notes (Caching, Queues & Observability)
- **Caching:** Persist fold indices or split hashes alongside dataset version IDs so re-runs and ablations evaluate on the exact same partitions.
- **Background Work:** Distribute CV fold training across worker queues (1 fold per worker) when `k` is large or models are expensive.
- **Telemetry:** Log class distributions and date ranges across `train`, `val`, and `test` splits to catch unintended drift between splits.

---

## 10. Interview Questions

<details>
<summary>1. [Basic] What is the difference between a validation set and a test set?</summary>

- **Concise Answer:** The validation set is used repeatedly during development to compare models, tune hyperparameters, and pick decision thresholds. The test set is held strictly untouched until the very end to give an unbiased estimate of generalization performance.
- **Go Deeper:** Every time you make a modeling decision based on a split's score, you leak information from that split into your choices. That is why a single validation/test split is insufficient if you tune hyperparameters.
- **Common Trap:** Reporting the best validation score from grid search as the model's expected production performance.
</details>

<details>
<summary>2. [Intermediate] Why does split_train_val_test compute rel_val = val_size / (1.0 - test_size)?</summary>

- **Concise Answer:** Because the second `train_test_split` operates on `train_val` (which has fraction `1 - test_size` of the original rows), not the full DataFrame. Dividing by `1 - test_size` rescales `val_size` so the resulting `val_df` has the intended fraction of the original dataset.
- **Go Deeper:** For example, if `test_size=0.2` and `val_size=0.2`, passing `0.2` directly to the second split would yield `0.2 * 0.8 = 0.16` (16%) instead of 20%.
- **Common Trap:** Passing `val_size` directly into the second `train_test_split`, resulting in a smaller validation set than expected.
</details>

<details>
<summary>3. [Advanced] When is GroupKFold still insufficient on its own?</summary>

- **Concise Answer:** When data has both **groups** and **time** (e.g., longitudinal patient records or user clickstreams) or severe class imbalance across groups. Standard `GroupKFold` does not stratify by target and does not enforce temporal ordering.
- **Go Deeper:** Use `StratifiedGroupKFold` when you need both group isolation and class balance, or a **temporal group split** (cutoff date + group exclusion) when future observations must never leak into training.
- **Common Trap:** Assuming `GroupKFold` automatically balances classes across folds.
</details>

---

## 11. Practice Exercises

<details>
<summary>Exercise 1: Choose and invoke the right CV splitter</summary>

- **Task:** You have 50,000 hospital visits across 8,000 patients (`patient_id`) predicting 30-day readmission (`readmitted`). Which `ml_toolkit` splitter should you use and how do you iterate over folds?
- **Solution:**
```python
from ml_toolkit import get_cv_splitter, iter_cv_indices

splitter = get_cv_splitter("group", n_splits=5)
for train_idx, val_idx in iter_cv_indices(splitter, X, y, groups=df["patient_id"]):
    ...
```
</details>

---

## 12. Summary & Cheat Sheet
- `split_train_val_test` gives exact `train`/`val`/`test` fractions with optional stratification.
- `get_cv_splitter` supports `"kfold"`, `"stratified"`, `"group"`, and `"timeseries"`.
- Always match the splitter to your data's dependence structure (entities $\to$ `group`, time $\to$ `timeseries`, classes $\to$ `stratified`).

---

## 13. Further Reading
- [scikit-learn Cross-Validation Guide](https://scikit-learn.org/stable/modules/cross_validation.html)

---

**Navigation:** [Prev: 01 — Loading & Validating Data](./01-loading-and-validating-data.md) | [Module Index](./README.md) | [Next: 03 — Missing Values](./03-missing-values.md)
