# 07 — Feature Engineering

> Create high-signal domain ratios, polynomial interactions, binned features, and calendar/cyclical datetime encodings without introducing leakage or feature explosion.

| Metadata | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [06 — Encoding Categoricals](./06-encoding-categoricals.md) |
| **Time to Read** | 14 minutes |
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
- **Definition:** Feature engineering transforms raw columns into domain-meaningful representations (ratios, interactions, calendar parts, aggregations) that make the target relationship easier for a model to learn.
- **Problem Statement:** Linear models cannot represent non-linear interactions ($x_1 \cdot x_2$) or periodic cycles (hour 23 is 1 hour from hour 0), and decision trees struggle to approximate diagonal ratios ($x_1 / x_2$) without deep staircase splits.
- **Real-World Relevance:** On tabular datasets, thoughtful domain features routinely beat switching from Random Forest to XGBoost.

---

## 2. Core Concepts
- **Key Terms & Invariants:**
  - **Domain Ratios & Differences:** `debt_to_income = debt / (income + 1e-6)`, `price_per_sqft = price / sqft`. Row-wise deterministic transforms have zero leakage risk.
  - **Polynomial & Interaction Features (`PolynomialFeatures`):** Adds $x_i^2$ and $x_i x_j$ for linear models. Watch out for $O(d^2)$ feature explosion!
  - **Binning / Discretization (`KBinsDiscretizer`):** Converts continuous features into quantile or uniform bins, allowing linear models to learn piecewise-constant non-linear effects.
  - **Datetime Extraction (`DatetimeFeatureExtractor`):** Extracts `year`, `month`, `day`, `dayofweek` (implemented in `ml_toolkit/preprocess.py`). For periodic hours/months in linear/neural models, add $\sin(2\pi t / T), \cos(2\pi t / T)$ so hour 23 and hour 0 are adjacent.
  - **Group Aggregations:** Per-entity stats (`user_mean_spend`). **Must** be computed strictly using training rows (or past-only windows in time series) to avoid leakage!

---

## 3. How It Works Internally
Stateless row-wise transforms (like `DatetimeFeatureExtractor` in `ml_toolkit/preprocess.py`) implement `BaseEstimator, TransformerMixin` with a no-op `fit()` and deterministic `transform()`, while stateful transforms (`KBinsDiscretizer`, `PolynomialFeatures`) learn bin edges/output shapes in `fit()`.

```mermaid
flowchart LR
    A[Raw Features] --> B{Stateless or Stateful?}
    B -->|Stateless: Ratios, Datetime, Sin/Cos| C[Safe Row-Wise Transform]
    B -->|Stateful: Bins, Group Aggs, TF-IDF| D[Fit Strictly Inside Train Fold]
    C --> E[Model / Downstream Scaler]
    D --> E
```

---

## 4. Interfaces & Abstractions
- `DatetimeFeatureExtractor` and `build_preprocessor("datetime_features", roles)` live in `ml_toolkit/preprocess.py` ([13 — Building Pipelines with ColumnTransformer](./13-building-pipelines-with-columntransformer.md)).

---

## 5. Minimal Verified Example
> **Setup:** Uses `build_preprocessor("datetime_features", roles)` from `ml_toolkit/preprocess.py`.

```python
from ml_toolkit import ColumnRoles, build_preprocessor

prep = build_preprocessor("datetime_features", ColumnRoles(datetime_col="dt"))
X_dt = prep.fit_transform(df)
print(X_dt.shape, X_dt[0])  # [year, month, day, dayofweek]
```

**Observed Output (scratch-verified in `test_all_preprocessing_recipes`):**
```text
(10, 4) [2026.    1.    1.    3.]
```

---

## 6. Edge Cases & Pitfalls

| Pitfall / Mistake | Why It Happens | Symptom / Failure | Fix |
| :--- | :--- | :--- | :--- |
| Division by zero in ratio features | Denominator (`income`, `clicks`) is `0` | `inf` / `NaN` crashes `StandardScaler` or model | Add epsilon or `np.where(denom > 0, num / denom, 0.0)` |
| `PolynomialFeatures(degree=3)` on 100 columns | Combinatorial growth $\binom{100+3}{3} = 176,851$ cols | OOM crash and severe overfitting | Use `degree=2, interaction_only=True` on selected numeric cols |
| Group aggregations computed on full DataFrame | `df.groupby("user")["spend"].transform("mean")` before split | Test-set user behavior leaks into training features | Compute group stats on `train_df` only and `.map()` to `val`/`test` |
| Unparsed/corrupt date strings | Mixed date formats or `"N/A"` | `ValueError` during `pd.to_datetime` | Use `pd.to_datetime(col, errors="coerce")` + `.fillna(0)` (done in `ml_toolkit`) |

---

## 7. Best Practices
- Start with simple, interpretable domain ratios before adding blind polynomial expansions.
- Wrap any custom row-wise feature engineering in a `BaseEstimator, TransformerMixin` inside `Pipeline` so training and serving execute identical code.
- Use cyclical $(\sin, \cos)$ encoding for periodic features (`hour`, `month`, `dayofweek`) when using linear, k-NN, or neural models; trees can use raw integer parts directly.

---

## 8. When to Use & Comparison

| Technique | Best For | Avoid When | Trade-Off |
| :--- | :--- | :--- | :--- |
| **Domain Ratios** | Tabular linear & tree models (`price / area`) | Denominator is mostly zero/missing | High interpretability & signal; requires domain knowledge |
| **`PolynomialFeatures`** | Linear/Logistic/Ridge on low-dim numerics ($d \le 20$) | High-dim data or tree models (trees already model interactions) | Captures non-linearities for linear models; quadratic column growth |
| **`KBinsDiscretizer`** | Linear models on non-monotonic curves (e.g., age risk) | Tree models (redundant) or small $N$ | Learns non-linear thresholds; loses within-bin precision |
| **`DatetimeFeatureExtractor`** | Any tabular dataset with timestamps | Pure sequence forecasting without calendar seasonality | Extracts 4 clean numeric parts; ignores hour/minute unless extended |

---

## 9. Production Notes (Caching, Queues & Observability)
- **Caching:** Precompute expensive entity-level aggregations (e.g., 30-day rolling user spend) in an offline feature store / Redis rather than computing them on the fly per API request.
- **Background Work:** Batch-backfill historical feature tables asynchronously before training.
- **Telemetry:** Monitor `NaT` (coerce-failed date) rates in production payloads to detect upstream timestamp format changes.

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Why are cyclical (sin/cos) encodings useful for hour-of-day in linear models, and why are they less critical for decision trees?</summary>

- **Concise Answer:** Linear models treat `hour=23` and `hour=0` as maximally far apart ($|23 - 0| = 23$), even though they are 1 hour apart. Mapping `hour` to $(\sin(2\pi h/24), \cos(2\pi h/24))$ places hour 23 right next to hour 0 on the unit circle. Decision trees can simply isolate `hour >= 22` or `hour <= 2` with two splits.
- **Go Deeper:** Using only `sin` without `cos` is ambiguous because $\sin(\theta) = \sin(\pi - \theta)$ maps two different times of day to the same value; both `sin` and `cos` are needed for a unique 2D representation.
- **Common Trap:** Using `OneHotEncoder` on `hour` works too (24 columns), so compare 24-dim one-hot vs 2-dim sin/cos when dimensionality matters.
</details>

<details>
<summary>2. [Intermediate] How can group-aggregation features ("user's average order value") cause data leakage?</summary>

- **Concise Answer:** If you compute `df.groupby("user_id")["order_value"].transform("mean")` on the entire dataset before splitting, future or test-set orders influence the mean feature of training rows—and if the target correlates with order value, test targets leak directly into train.
- **Go Deeper:** Compute group statistics strictly on `train_df` (with a global fallback for unseen users in `val`/`test`), or in temporal data use expanding/rolling past-only windows (`.shift(1).expanding().mean()`).
- **Common Trap:** Thinking `groupby().mean()` is "just a feature" and safe to run during initial pandas data prep before `train_test_split`.
</details>

---

## 11. Practice Exercises

<details>
<summary>Exercise 1: Add cyclical month encoding</summary>

- **Task:** Write a 2-line formula to encode `month` ($1 \dots 12$) into `month_sin` and `month_cos`.
- **Solution:**
```python
import numpy as np
month_sin = np.sin(2 * np.pi * (month - 1) / 12.0)
month_cos = np.cos(2 * np.pi * (month - 1) / 12.0)
```
</details>

---

## 12. Summary & Cheat Sheet
- Row-wise deterministic transforms (ratios, `DatetimeFeatureExtractor`, sin/cos) are leakage-free.
- Stateful transforms (`KBinsDiscretizer`, `PolynomialFeatures`, group aggregations) must be fit on **training folds only**.
- Guard every division against zero denominators.

---

## 13. Further Reading
- [scikit-learn Generating Polynomial Features](https://scikit-learn.org/stable/modules/preprocessing.html#polynomial-features)

---

**Navigation:** [Prev: 06 — Encoding Categoricals](./06-encoding-categoricals.md) | [Module Index](./README.md) | [Next: 08 — Feature Selection](./08-feature-selection.md)
