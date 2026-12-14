# 06 — Encoding Categoricals

> Convert nominal, ordinal, and high-cardinality categorical columns into numeric representations using OneHotEncoder, OrdinalEncoder, and CV-safe TargetEncoder.

| Metadata | Value |
| :--- | :--- |
| **Level** | Beginner to Intermediate |
| **Prerequisites** | [05 — Scaling & Transforms](./05-scaling-and-transforms.md) |
| **Time to Read** | 15 minutes |
| **Status** | Complete |
| **Version Baseline** | Python `3.14.0`, scikit-learn `1.9.1` |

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
- **Definition:** Categorical encoding maps discrete string/object categories (`"red"`, `"blue"`, `"green"`) to numeric vectors or scalars suitable for ML estimators.
- **Problem Statement:** Assigning arbitrary integers (`0, 1, 2`) to nominal categories tricks linear models into assuming `"green" = 2 * "blue"`, while naive one-hot encoding on a 50,000-level `zip_code` column explodes memory and causes overfitting.
- **Real-World Relevance:** Choosing between one-hot, ordinal, and CV-smoothed target encoding directly determines both model accuracy and production memory footprint.

---

## 2. Core Concepts
- **Key Terms & Invariants:**
  - **`OneHotEncoder`:** Creates one binary column per category. Essential for linear/distance/neural models on low-to-medium cardinality nominal features. Use `handle_unknown="ignore"` so unseen categories at inference produce all-zeros instead of crashing.
  - **`OrdinalEncoder`:** Maps categories to integers `0, 1, ..., K-1`. Suitable for tree-based models (which can split anywhere) or truly ordered categories (`"low" < "med" < "high"`). Use `handle_unknown="use_encoded_value", unknown_value=-1`.
  - **`TargetEncoder(cv=3)`:** Replaces each category with a smoothed estimate of the target mean/posterior, computed via **internal cross-fitting** (`cv=3` in `ml_toolkit`) so a row's own target never leaks into its encoding!
  - **Frequency / Hashing Encoding:** Maps categories to their training count or fixed-size hash buckets (`FeatureHasher`) when cardinality is huge and memory is bounded.

---

## 3. How It Works Internally
In `ml_toolkit/preprocess.py`, `TargetEncoder(cv=3)` prevents target leakage during `.fit_transform(X_train, y_train)` by splitting `X_train` into 3 internal folds: each fold's categories are encoded using only the other 2 folds' targets, blended with the global target prior (empirical Bayes smoothing).

```mermaid
flowchart LR
    A[Categorical Column] --> B{Cardinality & Model?}
    B -->|Low <= 20, Linear/SVM/MLP| C["OneHotEncoder(handle_unknown='ignore')"]
    B -->|Tree Model: RF / XGB / LGBM| D["OrdinalEncoder(unknown_value=-1) or Native"]
    B -->|High Cardinality > 20| E["TargetEncoder(cv=3) with Smoothing"]
```

---

## 4. Interfaces & Abstractions
- Toolkit recipes in `ml_toolkit/preprocess.py` ([13 — Building Pipelines with ColumnTransformer](./13-building-pipelines-with-columntransformer.md)):
  - `"categorical_onehot"`
  - `"categorical_ordinal"`
  - `"categorical_target_safe"`

---

## 5. Minimal Verified Example
> **Setup:** Uses `build_preprocessor("categorical_target_safe", roles)` from `ml_toolkit/preprocess.py`.

```python
from ml_toolkit import ColumnRoles, build_preprocessor

prep = build_preprocessor("categorical_target_safe", ColumnRoles(numeric=("n1",), categorical=("c1",)))
X_out = prep.fit_transform(df, y)
print(X_out.shape)
```

**Observed Output (scratch-verified in `test_all_preprocessing_recipes`):**
```text
(10, 2)
```

---

## 6. Edge Cases & Pitfalls

| Pitfall / Mistake | Why It Happens | Symptom / Failure | Fix |
| :--- | :--- | :--- | :--- |
| Default `handle_unknown="error"` in `OneHotEncoder` | New category appears in test/prod | `ValueError: Found unknown categories` at inference | Set `handle_unknown="ignore"` (used in `ml_toolkit`) |
| Naive target encoding (`groupby(cat)[y].mean()`) | Row's own `y` is used to compute its feature | Massive overfitting on rare categories; CV looks great, test collapses | Use `sklearn.preprocessing.TargetEncoder(cv=3)` with smoothing |
| Using `OrdinalEncoder` for nominal features in Linear/k-NN | Imposes fake arithmetic ordering (`"cat"=0, "dog"=1, "bird"=2`) | Model learns `"dog"` is halfway between `"cat"` and `"bird"` | Use `OneHotEncoder` for linear/distance/neural models |
| `pd.get_dummies()` instead of `OneHotEncoder` | Doesn't remember training categories | Train and test get different column counts/order! | Always use `OneHotEncoder` inside `ColumnTransformer` |

---

## 7. Best Practices
- Never use `pd.get_dummies()` inside an ML pipeline—it has no `.fit()`/`.transform()` memory of training categories and breaks when test data is missing a category or has a new one.
- For high-cardinality features (`> 20–50` unique values), prefer `TargetEncoder(cv=3)` or `min_frequency` grouping in `OneHotEncoder(min_frequency=0.01, handle_unknown="infrequent_if_exist")`.
- For `LightGBM`, `XGBoost` (`enable_categorical=True`), and `CatBoost`, native categorical handling can outperform one-hot encoding on high-cardinality columns.

---

## 8. When to Use & Comparison

| Encoder | Output Dim | Safe for Linear/SVM/MLP? | Safe for Trees? | High Cardinality? |
| :--- | :--- | :--- | :--- | :--- |
| **`OneHotEncoder`** | $K$ (or $K-1$ if `drop="first"`) | **Yes** | Yes (can dilute splits if $K$ is large) | No (memory explosion) |
| **`OrdinalEncoder`** | $1$ | **No** (unless truly ordinal) | **Yes** | Moderate (trees still partition integers) |
| **`TargetEncoder(cv=3)`** | $1$ (binary/reg) or $C$ (multiclass) | **Yes** | **Yes** | **Yes** (with smoothing) |
| **`FeatureHasher` / Frequency** | Fixed $D$ or $1$ | Yes | Yes | **Yes** (bounded memory, hash collisions) |

---

## 9. Production Notes (Caching, Queues & Observability)
- **Caching:** `OneHotEncoder.categories_` and `TargetEncoder.encodings_` are stored inside the serialized `Pipeline` artifact.
- **Background Work:** `TargetEncoder` cross-fitting adds `cv` internal passes during `.fit()`, which is fast on tabular data; `.transform()` is an $O(1)$ dictionary lookup.
- **Telemetry:** Track the rate of `"unknown"` category hits at inference—a rising unknown rate indicates new product SKUs, regions, or upstream formatting changes.

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Why is pd.get_dummies() dangerous in production ML pipelines compared to OneHotEncoder?</summary>

- **Concise Answer:** `pd.get_dummies()` is stateless: it creates columns only for the categories present in whatever DataFrame you pass it. If a single inference row only has `"red"`, `get_dummies` produces 1 column instead of the 3 columns (`red`, `blue`, `green`) the model expects, crashing inference.
- **Go Deeper:** `OneHotEncoder(handle_unknown="ignore")` records `categories_` during `.fit()` on training data and guarantees identical output column order and width on every subsequent `.transform()` call.
- **Common Trap:** Calling `get_dummies()` on `train` and `test` separately and wondering why `model.predict(X_test)` raises a feature-count mismatch.
</details>

<details>
<summary>2. [Intermediate] How does scikit-learn's TargetEncoder prevent target leakage?</summary>

- **Concise Answer:** During `.fit_transform(X, y)`, `TargetEncoder(cv=3)` uses internal cross-fitting: each training fold's category values are encoded using target statistics computed only from the *other* folds, combined with empirical Bayes smoothing toward the global target mean.
- **Go Deeper:** Without cross-fitting, a unique category (like a rare user ID) would be encoded as `1.0` if its single row had `y=1` and `0.0` if `y=0`, giving the model a direct copy of `y` on the training set.
- **Common Trap:** Computing target encoding outside CV on the full training set before running `cross_val_score`—that still leaks validation fold targets into training folds.
</details>

---

## 11. Practice Exercises

<details>
<summary>Exercise 1: Choose the right encoding recipe for two scenarios</summary>

- **Task:** Pick the `ml_toolkit` `build_preprocessor` recipe for: (A) `LogisticRegression` with `country` (5 values), and (B) `RandomForestClassifier` with `merchant_category` (120 values).
- **Solution:**
```text
(A) "categorical_onehot" — LogisticRegression is linear and needs OneHotEncoder on low-cardinality nominal features plus StandardScaler on numerics.
(B) "categorical_ordinal" (or "categorical_target_safe") — RandomForest handles ordinal integers without linear ordering assumptions, and TargetEncoder(cv=3) is also strong for 120 categories.
```
</details>

---

## 12. Summary & Cheat Sheet
- Use `OneHotEncoder(handle_unknown="ignore")` for linear, distance, and neural models on low-cardinality nominal columns.
- Use `OrdinalEncoder(handle_unknown="use_encoded_value", unknown_value=-1)` for tree models.
- Use `TargetEncoder(cv=3)` for high-cardinality columns inside a `Pipeline`.

---

## 13. Further Reading
- [scikit-learn TargetEncoder Documentation](https://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.TargetEncoder.html)

---

**Navigation:** [Prev: 05 — Scaling & Transforms](./05-scaling-and-transforms.md) | [Module Index](./README.md) | [Next: 07 — Feature Engineering](./07-feature-engineering.md)
