# 03 — Missing Values

> Understand why values go missing (MCAR, MAR, MNAR), choose between imputation and native NaN handling, and fit every imputer strictly inside training folds.

| Metadata | Value |
| :--- | :--- |
| **Level** | Beginner to Intermediate |
| **Prerequisites** | [02 — Splitting Strategies](./02-splitting-strategies.md) |
| **Time to Read** | 12 minutes |
| **Status** | Complete |
| **Version Baseline** | Python `3.14.0`, scikit-learn `1.9.1`, pandas `3.0.3` |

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
- **Definition:** Missing value handling replaces or natively routes `NaN`/`None` entries so estimators that require finite numeric matrices can fit and predict without crashing or biasing estimates.
- **Problem Statement:** Dropping every row with a single `NaN` discards valuable training data and breaks at inference time when a live user omits an optional field. Conversely, imputing with global means before splitting leaks test-set distribution statistics into training.
- **Real-World Relevance:** In production tabular data, **the fact that a value is missing is often predictive** (e.g., an omitted income field or a sensor dropout).

---

## 2. Core Concepts
- **Key Terms & Invariants:**
  - **MCAR (Missing Completely At Random):** Missingness is independent of both observed and unobserved values (e.g., random packet drop). Safe to impute without bias.
  - **MAR (Missing At Random):** Missingness depends on *other observed* features (e.g., older users less likely to fill out app survey). Multivariate imputers (`KNNImputer`, `IterativeImputer`) or missing indicators help.
  - **MNAR (Missing Not At Random):** Missingness depends on the *missing value itself* (e.g., very high earners omitting income). Imputation alone loses signal—add `add_indicator=True`!
  - **Native NaN Routing:** `HistGradientBoosting*`, `XGBoost`, and `LightGBM` learn optimal default split directions for `NaN` during training without requiring an imputer.

---

## 3. How It Works Internally
In `ml_toolkit/preprocess.py`, numeric recipes use `SimpleImputer(strategy="median")` and categorical recipes use `SimpleImputer(strategy="most_frequent")` inside a `Pipeline`. Median is chosen over mean because it is robust to skewed distributions and outliers.

```mermaid
flowchart LR
    A[Raw Column with NaN] --> B{Model Supports Native NaN?}
    B -->|Yes: HistGB / XGB / LGBM| C[Pass NaN directly or impute]
    B -->|No: Linear / SVM / k-NN / MLP| D[Fit Imputer on Train Fold Only]
    D --> E{MNAR Suspected?}
    E -->|Yes| F[Add Binary Missing Indicator]
    E -->|No| G[Transform Train / Val / Test]
```

---

## 4. Interfaces & Abstractions
- Toolkit implementation: [13 — Building Pipelines with ColumnTransformer](./13-building-pipelines-with-columntransformer.md) (`ml_toolkit/preprocess.py`).
- Every numeric and categorical recipe in `build_preprocessor()` wraps `SimpleImputer` inside a `sklearn.pipeline.Pipeline` so `.fit()` computes medians/modes **only on training data**.

---

## 5. Minimal Verified Example
> **Setup:** Uses `ColumnRoles` and `build_preprocessor` from `ml_toolkit/preprocess.py`, verified in `E:\Learning\ML-scratch\tests\test_toolkit.py`.

```python
from ml_toolkit import ColumnRoles, build_preprocessor

roles = ColumnRoles(numeric=("n1", "n2"), categorical=("c1",))
prep = build_preprocessor("categorical_onehot", roles)
X_transformed = prep.fit_transform(df)
```

**Observed Output (scratch-verified in `test_all_preprocessing_recipes`):**
```text
(10, 5)  # 2 imputed+scaled numeric cols + 3 one-hot categories ('x', 'y', 'z'); zero NaNs remain
```

---

## 6. Edge Cases & Pitfalls

| Pitfall / Mistake | Why It Happens | Symptom / Failure | Fix |
| :--- | :--- | :--- | :--- |
| Imputing before `split_train_val_test` | Calling `df.fillna(df.median())` globally | Data leakage from val/test into train | Fit `SimpleImputer` inside `ColumnTransformer` / `Pipeline` |
| Using `strategy="mean"` on skewed features | Extreme outliers pull the mean upward | Imputed values are unrealistically high | Use `strategy="median"` (default in `ml_toolkit`) |
| Dropping rows with `dropna()` at inference | Habit from exploratory notebooks | Inference API crashes or refuses to return predictions | Always impute or use native-NaN tree models |
| Forgetting `MissingIndicator` on MNAR data | Assuming imputation recovers the missingness signal | Model misses strong predictive signal (e.g., skipped credit check) | Pass `add_indicator=True` to `SimpleImputer` |

---

## 7. Best Practices
- Default to `SimpleImputer(strategy="median")` for numeric features and `SimpleImputer(strategy="most_frequent")` (or `fill_value="missing"`) for categoricals.
- Always pair `add_indicator=True` when missingness rate differs across target classes.
- Monitor `missing_rate_delta` in production (`ml_toolkit/monitor.py`)—a sudden spike in `NaN`s usually indicates an upstream ETL bug.

---

## 8. When to Use & Comparison

| Strategy | Best For | Avoid When | Trade-Off |
| :--- | :--- | :--- | :--- |
| **`SimpleImputer(strategy="median")`** | Fast baseline, skewed numerics, linear/SVM/MLP | High MNAR signal without indicator | $O(N)$ fast & deterministic; ignores feature correlations |
| **`SimpleImputer(strategy="most_frequent")` / `"constant"`** | Categorical columns | When `"missing"` itself is an informative category (prefer `"constant"`) | Simple; `"most_frequent"` can inflate majority category |
| **`KNNImputer`** | Small/medium MAR datasets with correlated features | Large $N$ ($O(N^2)$ distance cost) or high dimensions | Captures local correlations; slow at inference |
| **`IterativeImputer` (MICE)** | Complex MAR relationships in tabular research | Latency-critical serving | Models each feature from others; slow & experimental API |
| **Native NaN (HistGB / XGB / LGBM)** | Gradient-boosted trees on tabular data | Linear, SVM, k-NN, PCA, MLP | Zero extra transform; learns split direction for `NaN` |

---

## 9. Production Notes (Caching, Queues & Observability)
- **Caching:** Fitted imputer statistics (`statistics_` array) are tiny and serialized inside the saved `Pipeline` artifact.
- **Background Work:** Heavy `KNNImputer` or `IterativeImputer` pipelines should be benchmarked on inference latency before online deployment.
- **Telemetry:** Track per-feature missingness rates in production payloads and alert when `missing_rate_delta` exceeds threshold (e.g., `> 0.05`).

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Why does ml_toolkit default to median imputation rather than mean imputation for numeric columns?</summary>

- **Concise Answer:** The median is resistant to extreme outliers and heavy-tailed distributions (e.g., income, transaction amounts). A single extreme value can distort the sample mean, whereas the median remains representative of the typical observation.
- **Go Deeper:** For symmetric, Gaussian-like features, mean and median are nearly identical, so median is a safer default across arbitrary tabular schemas.
- **Common Trap:** Using mean imputation on skewed features and then feeding them to a linear model, creating artificial leverage points.
</details>

<details>
<summary>2. [Intermediate] How do XGBoost, LightGBM, and HistGradientBoosting handle missing values natively?</summary>

- **Concise Answer:** During tree building, for each candidate split threshold, the algorithm evaluates sending all `NaN` samples to the left child versus the right child and picks whichever direction minimizes the split loss.
- **Go Deeper:** If a feature had no `NaN`s during training but receives `NaN`s at inference, tree libraries route `NaN`s to the default direction (often the child with more training samples), which may be suboptimal—so test-time missingness should still be monitored.
- **Common Trap:** Imputing with `-999` for tree models when native `NaN` is supported; `-999` forces the tree to treat missing values as numerically smaller than every valid value, which can distort splits if real values can be negative.
</details>

<details>
<summary>3. [Advanced] When would you add a binary missingness indicator alongside median imputation?</summary>

- **Concise Answer:** Whenever data is **MNAR** (Missing Not At Random) or when missingness correlates with the target—for example, a missing medical lab test because the doctor did not suspect a condition, or an omitted income field on a loan application.
- **Go Deeper:** `SimpleImputer(strategy="median", add_indicator=True)` appends a binary column per feature that had `NaN`s during `fit()`, preserving the missingness signal for linear and neural models.
- **Common Trap:** Enabling `add_indicator=True` on columns that only develop `NaN`s in production (not seen in `fit()`), which adds no indicator column for those features unless `MissingIndicator(features="all")` is used.
</details>

---

## 11. Practice Exercises

<details>
<summary>Exercise 1: Diagnose a missing-value leakage bug</summary>

- **Task:** A teammate runs `df["age"] = df["age"].fillna(df["age"].median())` before `split_train_val_test(df, "target")`. Explain the bug and how `ml_toolkit` fixes it.
- **Solution:**
```text
Bug: Computing df["age"].median() on the full dataset leaks validation and test distribution information into the training set.
Fix: Leave NaNs in df, split first via split_train_val_test(), and pass ColumnRoles(numeric=("age",)) to build_preprocessor("numeric_scaled", roles), which fits SimpleImputer(strategy="median") strictly on the training split.
```
</details>

---

## 12. Summary & Cheat Sheet
- Identify missingness mechanism: **MCAR** (safe), **MAR** (multivariate/indicator), **MNAR** (always add missingness indicator).
- Use `SimpleImputer(strategy="median")` + `Pipeline` so statistics are learned on train folds only.
- Tree boosters (`HistGB`, `XGBoost`, `LightGBM`) handle `NaN` natively; linear/distance/neural models require imputation.

---

## 13. Further Reading
- [scikit-learn Imputation of Missing Values](https://scikit-learn.org/stable/modules/impute.html)

---

**Navigation:** [Prev: 02 — Splitting Strategies](./02-splitting-strategies.md) | [Module Index](./README.md) | [Next: 04 — Outliers](./04-outliers.md)
