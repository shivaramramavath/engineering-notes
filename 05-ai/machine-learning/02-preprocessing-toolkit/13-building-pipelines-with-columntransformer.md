# 13 — Building Pipelines with ColumnTransformer

> Compose heterogeneous numeric, categorical, text, datetime, image, and lag transformations into one leakage-free scikit-learn ColumnTransformer using all 9 ml_toolkit recipes.

| Metadata | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [00 — Config & Project Conventions](./00-config-and-project-conventions.md), [03–12](./README.md) |
| **Time to Read** | 16 minutes |
| **Status** | Complete |
| **Version Baseline** | Python `3.14.0`, scikit-learn `1.9.1`, pandas `3.0.3`, NumPy `2.4.6` |

---

## Table of Contents
1. [What & Why](#1-what--why)
2. [Core Concepts](#2-core-concepts)
3. [How It Works Internally](#3-how-it-works-internally)
4. [Interfaces & Abstractions (`ml_toolkit/preprocess.py`)](#4-interfaces--abstractions-ml_toolkitpreprocesspy)
5. [All 9 `build_preprocessor` Recipes](#5-all-9-build_preprocessor-recipes)
6. [Minimal Verified Example](#6-minimal-verified-example)
7. [Edge Cases & Pitfalls](#7-edge-cases--pitfalls)
8. [Best Practices](#8-best-practices)
9. [When to Use & Comparison](#9-when-to-use--comparison)
10. [Production Notes (Caching, Queues & Observability)](#10-production-notes-caching-queues--observability)
11. [Interview Questions](#11-interview-questions)
12. [Practice Exercises](#12-practice-exercises)
13. [Summary & Cheat Sheet](#13-summary--cheat-sheet)
14. [Further Reading](#14-further-reading)

---

## 1. What & Why
- **Definition:** `ColumnTransformer` routes subsets of columns in a DataFrame to dedicated sub-pipelines in parallel and concatenates their outputs into a single feature matrix.
- **Problem Statement:** Real-world datasets mix numeric, categorical, text, and datetime columns. Manually transforming each column type in separate scripts leads to train/inference skew, column misalignment, and data leakage.
- **Real-World Relevance:** Wrapping `ColumnTransformer` inside a `Pipeline` with an estimator (`build_training_pipeline` in Module 03) guarantees that **one `.fit()` call** and **one serialized artifact** encapsulate every preprocessing step.

---

## 2. Core Concepts
- **Key Terms & Invariants:**
  - **`Pipeline` (sequential):** Chains steps on the *same* columns (e.g., `SimpleImputer` $\to$ `StandardScaler`).
  - **`ColumnTransformer` (parallel):** Applies *different* pipelines to *different* column subsets (`num`, `cat`, `text`, `dt`) and `hstack`s the results.
  - **`remainder="drop"`:** Explicit allowlist behavior—any unlisted column (e.g., `target`, `id`, `group_col`) is dropped automatically rather than leaking into the model.
  - **Custom `BaseEstimator, TransformerMixin` (`DatetimeFeatureExtractor`):** Makes custom pandas logic compatible with `Pipeline`, `clone()`, `GridSearchCV`, and `joblib`/`skops` serialization.

---

## 3. How It Works Internally
During `.fit(X_train, y_train)`, `ColumnTransformer` slices `X_train` for each `(name, transformer, columns)` tuple, fits each branch independently, and concatenates outputs horizontally. During `.transform(X_val)`, it applies the *frozen* fitted branches without refitting.

```mermaid
flowchart TD
    A[Input DataFrame] --> B[ColumnTransformer]
    B --> C["num: SimpleImputer -> StandardScaler / Raw"]
    B --> D["cat: SimpleImputer -> OneHot / Ordinal / TargetEncoder"]
    B --> E["text: TfidfVectorizer(max_features=500)"]
    B --> F["dt: DatetimeFeatureExtractor"]
    B --> G["Unlisted Cols: remainder='drop'"]
    C --> H[Concatenated Feature Matrix]
    D --> H
    E --> H
    F --> H
```

---

## 4. Interfaces & Abstractions (`ml_toolkit/preprocess.py`)
All 9 preprocessing recipes, `DatetimeFeatureExtractor`, and `make_lag_features` live in `ml_toolkit/preprocess.py`.

```python
# ml_toolkit/preprocess.py
from __future__ import annotations

import numpy as np
import pandas as pd
from sklearn.base import BaseEstimator, TransformerMixin
from sklearn.compose import ColumnTransformer
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.impute import SimpleImputer
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import (
    OneHotEncoder,
    OrdinalEncoder,
    StandardScaler,
    TargetEncoder,
)

from ml_toolkit.config import ColumnRoles


class DatetimeFeatureExtractor(BaseEstimator, TransformerMixin):
    def fit(self, X: pd.DataFrame, y: object = None) -> DatetimeFeatureExtractor:
        return self

    def transform(self, X: pd.DataFrame) -> np.ndarray:
        col = X.iloc[:, 0]
        dt = pd.to_datetime(col, errors="coerce")
        feats = np.column_stack([
            dt.dt.year.fillna(0).to_numpy(),
            dt.dt.month.fillna(0).to_numpy(),
            dt.dt.day.fillna(0).to_numpy(),
            dt.dt.dayofweek.fillna(0).to_numpy(),
        ])
        return feats


def make_lag_features(series: pd.Series, lags: tuple[int, ...] = (1, 2, 3)) -> pd.DataFrame:
    df = pd.DataFrame({"y": series})
    for lag in lags:
        df[f"lag_{lag}"] = series.shift(lag)
    return df.dropna().reset_index(drop=True)


def build_preprocessor(recipe_name: str, roles: ColumnRoles) -> ColumnTransformer:
    num_cols = list(roles.numeric)
    cat_cols = list(roles.categorical)

    num_scaled = Pipeline([
        ("imputer", SimpleImputer(strategy="median")),
        ("scaler", StandardScaler()),
    ])
    num_unscaled = Pipeline([
        ("imputer", SimpleImputer(strategy="median")),
    ])
    cat_onehot = Pipeline([
        ("imputer", SimpleImputer(strategy="most_frequent")),
        ("encoder", OneHotEncoder(handle_unknown="ignore", sparse_output=False)),
    ])
    cat_ordinal = Pipeline([
        ("imputer", SimpleImputer(strategy="most_frequent")),
        ("encoder", OrdinalEncoder(handle_unknown="use_encoded_value", unknown_value=-1)),
    ])
    cat_target = Pipeline([
        ("imputer", SimpleImputer(strategy="most_frequent")),
        ("encoder", TargetEncoder(cv=3)),
    ])

    transformers: list[tuple[str, object, list[str] | str]] = []
    if recipe_name == "numeric_scaled":
        if num_cols:
            transformers.append(("num", num_scaled, num_cols))
    elif recipe_name == "numeric_unscaled":
        if num_cols:
            transformers.append(("num", num_unscaled, num_cols))
    elif recipe_name == "categorical_onehot":
        if num_cols:
            transformers.append(("num", num_scaled, num_cols))
        if cat_cols:
            transformers.append(("cat", cat_onehot, cat_cols))
    elif recipe_name == "categorical_ordinal":
        if num_cols:
            transformers.append(("num", num_unscaled, num_cols))
        if cat_cols:
            transformers.append(("cat", cat_ordinal, cat_cols))
    elif recipe_name == "categorical_target_safe":
        if num_cols:
            transformers.append(("num", num_scaled, num_cols))
        if cat_cols:
            transformers.append(("cat", cat_target, cat_cols))
    elif recipe_name == "text_tfidf":
        if roles.text is None:
            raise ValueError("ColumnRoles.text must be set for text_tfidf")
        transformers.append(("text", TfidfVectorizer(max_features=500), roles.text))
    elif recipe_name == "datetime_features":
        if roles.datetime_col is None:
            raise ValueError("ColumnRoles.datetime_col must be set for datetime_features")
        transformers.append(("dt", DatetimeFeatureExtractor(), [roles.datetime_col]))
    elif recipe_name == "image_basic":
        if num_cols:
            transformers.append(("img", StandardScaler(), num_cols))
    elif recipe_name == "timeseries_lags":
        if num_cols:
            transformers.append(("lags", num_unscaled, num_cols))
    else:
        raise ValueError(f"Unknown preprocessing recipe: {recipe_name}")

    return ColumnTransformer(transformers=transformers, remainder="drop")
```

---

## 5. All 9 `build_preprocessor` Recipes

| # | Recipe Name | Numeric Branch | Categorical / Special Branch | Typical Estimators |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `numeric_scaled` | Median impute + `StandardScaler` | — | Linear, Ridge, Lasso, Logistic, SVM, k-NN, MLP, PCA, K-Means |
| 2 | `numeric_unscaled` | Median impute | — | Decision Trees, RF, GBDT, HistGB, XGBoost, LightGBM |
| 3 | `categorical_onehot` | Median impute + `StandardScaler` | Most-frequent + `OneHotEncoder(handle_unknown="ignore", sparse_output=False)` | Linear, Logistic, SVM, MLP |
| 4 | `categorical_ordinal` | Median impute | Most-frequent + `OrdinalEncoder(unknown_value=-1)` | Trees, RF, GBDT, HistGB, LightGBM, XGBoost |
| 5 | `categorical_target_safe` | Median impute + `StandardScaler` | Most-frequent + `TargetEncoder(cv=3)` | High-cardinality tabular linear & tree models |
| 6 | `text_tfidf` | — | `TfidfVectorizer(max_features=500)` on `roles.text` | Logistic/Linear text classifiers, `TruncatedSVD` |
| 7 | `datetime_features` | — | `DatetimeFeatureExtractor` on `[roles.datetime_col]` | Tabular models with date columns |
| 8 | `image_basic` | `StandardScaler` on `roles.numeric` | — | Flattened-pixel baseline classifiers |
| 9 | `timeseries_lags` | Median impute on lag `roles.numeric` | — | Lagged tabular forecasters (paired with `make_lag_features`) |

---

## 6. Minimal Verified Example
> **Setup:** Verified across all 9 recipes in `E:\Learning\ML-scratch\tests\test_toolkit.py` (`test_all_preprocessing_recipes`).

```python
from ml_toolkit import ColumnRoles, build_preprocessor

roles = ColumnRoles(numeric=("n1", "n2"), categorical=("c1",), text="txt", datetime_col="dt")
for recipe in ("numeric_scaled", "categorical_onehot", "categorical_ordinal", "categorical_target_safe", "text_tfidf", "datetime_features"):
    out = build_preprocessor(recipe, roles).fit_transform(df, y)
    print(recipe, out.shape)
```

**Observed Output (scratch-verified in `test_all_preprocessing_recipes`):**
```text
numeric_scaled (10, 2)
categorical_onehot (10, 5)
categorical_ordinal (10, 3)
categorical_target_safe (10, 3)
text_tfidf (10, 12)
datetime_features (10, 4)
```

---

## 7. Edge Cases & Pitfalls

| Pitfall / Mistake | Why It Happens | Symptom / Failure | Fix |
| :--- | :--- | :--- | :--- |
| Setting `remainder="passthrough"` carelessly | Unlisted `id` or `target` column sneaks through | Target leakage or unscaled string ID crashes model | Keep `remainder="drop"` (default in `ml_toolkit`) |
| Calling `build_preprocessor("text_tfidf", roles)` with `roles.text=None` | Forgot to set `text` in `ColumnRoles` | `ValueError: ColumnRoles.text must be set for text_tfidf` | Set `ColumnRoles(text="your_col")` |
| `categorical_target_safe` called without `y` | `TargetEncoder` is supervised | `ValueError: TargetEncoder requires y` | Pass `y` to `.fit(X, y)` / `.fit_transform(X, y)` |
| Returning `sparse` matrix to `HistGradientBoosting` | `OneHotEncoder` defaults to `sparse_output=True` | `TypeError: Sparse data was passed, but dense data is required` | Set `sparse_output=False` (already set in `ml_toolkit`) |

---

## 8. Best Practices
- Always keep `remainder="drop"` so `ColumnRoles` acts as an explicit feature allowlist.
- Wrap `build_preprocessor(...)` inside `build_training_pipeline(...)` (`ml_toolkit/pipeline.py`) so cross-validation, tuning, and persistence treat preprocessing + model as one atomic estimator.
- Use `prep.get_feature_names_out()` when inspecting coefficients or permutation importance.

---

## 9. When to Use & Comparison

| Pattern | Best For | Avoid When | Trade-Off |
| :--- | :--- | :--- | :--- |
| **`ColumnTransformer` + `Pipeline`** | All tabular/mixed-modality ML workflows | Deep learning image/audio streaming loops | Atomic, leakage-free, serializable |
| **Manual pandas functions** | One-off EDA plots | Training, CV, tuning, or production serving | Fragile, easy to leak or misalign columns |

---

## 10. Production Notes (Caching, Queues & Observability)
- **Caching:** Serializing the full `Pipeline` (`save_artifact`) freezes both `ColumnTransformer` statistics and estimator weights together—zero train/serve skew.
- **Background Work:** `ColumnTransformer(..., n_jobs=...)` can parallelize branches if a single pipeline processes heavy text + tabular branches simultaneously.
- **Telemetry:** Validate input columns with `validate_schema` *before* calling `pipe.predict(df)` so missing columns raise clear errors instead of silent misindexing.

---

## 11. Interview Questions

<details>
<summary>1. [Basic] Why is remainder="drop" safer than remainder="passthrough" in ColumnTransformer?</summary>

- **Concise Answer:** `remainder="drop"` acts as a strict allowlist: only columns explicitly declared in `ColumnRoles` (`numeric`, `categorical`, `text`, `datetime_col`) enter the model. With `remainder="passthrough"`, an accidental `target`, `id`, or newly added raw column in production passes straight into the estimator.
- **Go Deeper:** In production, upstream tables frequently gain new metadata columns (`updated_at`, `ingest_batch_id`). `remainder="drop"` ignores them safely without breaking feature shape.
- **Common Trap:** Using `remainder="passthrough"` and accidentally passing `df` (still containing `target` or `customer_id`) into `prep.fit_transform(df)`.
</details>

<details>
<summary>2. [Intermediate] Why does ml_toolkit set sparse_output=False on OneHotEncoder?</summary>

- **Concise Answer:** Several scikit-learn estimators (like `HistGradientBoostingClassifier`, `GaussianNB`, `LinearDiscriminantAnalysis`, and `MLPClassifier` in certain configs) require dense arrays and fail on sparse CSR matrices. Setting `sparse_output=False` guarantees a uniform dense NumPy array across all models.
- **Go Deeper:** For very high-cardinality one-hot matrices where memory is tight, keep `sparse_output=True` and pair with sparse-compatible linear models (`LogisticRegression`, `Ridge`, `LinearSVC`), or switch to `"categorical_target_safe"`.
- **Common Trap:** Getting `TypeError: A sparse matrix was passed, but dense data is required` when switching from `LogisticRegression` to `HistGradientBoostingClassifier`.
</details>

---

## 12. Practice Exercises

<details>
<summary>Exercise 1: Extend ColumnRoles for a mixed tabular + text dataset</summary>

- **Task:** Why does `build_preprocessor("categorical_onehot", roles)` ignore `roles.text`, and how would you combine `categorical_onehot` and `text_tfidf` in scikit-learn?
- **Solution:**
```text
Each recipe in build_preprocessor() targets a focused pattern. To combine numeric, categorical, and text in one ColumnTransformer, pass all three tuples—("num", num_scaled, num_cols), ("cat", cat_onehot, cat_cols), and ("text", TfidfVectorizer(max_features=500), roles.text)—to ColumnTransformer(..., remainder="drop").
```
</details>

---

## 13. Summary & Cheat Sheet
- `ColumnTransformer` routes numeric, categorical, text, and datetime columns in parallel with `remainder="drop"`.
- `build_preprocessor()` provides 9 ready-to-use, leakage-free recipes (`numeric_scaled`, `numeric_unscaled`, `categorical_onehot`, `categorical_ordinal`, `categorical_target_safe`, `text_tfidf`, `datetime_features`, `image_basic`, `timeseries_lags`).
- Always wrap `build_preprocessor` inside `Pipeline` so `.fit()` runs on training folds only.

---

## 14. Further Reading
- [scikit-learn ColumnTransformer Documentation](https://scikit-learn.org/stable/modules/compose.html#columntransformer-for-heterogeneous-data)

---

**Navigation:** [Prev: 12 — Time-Series Preprocessing](./12-time-series-preprocessing.md) | [Module Index](./README.md) | [Next: 14 — Which Model Needs Which Preprocessing](./14-which-model-needs-which-preprocessing.md)
