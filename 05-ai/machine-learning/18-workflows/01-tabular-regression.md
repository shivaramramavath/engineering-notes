# Tabular Regression with Conformal Intervals (Production Pattern Recipe)

> End-to-end mixed-type regression with 3-way split, one-hot preprocessing, `HistGradientBoostingRegressor`, split-conformal prediction intervals, permutation importance, and versioned persistence.

| Metadata | Value |
| :--- | :--- |
| **Track** | machine-learning |
| **Level** | Intermediate |
| **Prerequisites** | [02-preprocessing-toolkit](../02-preprocessing-toolkit/README.md), [04-regression-models](../04-regression-models/README.md), [13-postprocessing-toolkit](../13-postprocessing-toolkit/README.md) |
| **Time to Implement** | 15–25 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [Problem & Goal](#1-problem--goal)
2. [Architecture Diagram](#2-architecture-diagram)
3. [Components & Interfaces Used](#3-components--interfaces-used)
4. [Step-by-Step Implementation](#4-step-by-step-implementation)
5. [Verification & Expected Output](#5-verification--expected-output)
6. [Failure Modes, Retries & Fallbacks](#6-failure-modes-retries--fallbacks)
7. [Performance, Cost & Caching](#7-performance-cost--caching)
8. [Related Recipes & Further Reading](#8-related-recipes--further-reading)

---

## 1. Problem & Goal
- **Scenario:** Predict continuous property prices from numeric (`sqft`, `age`) and categorical (`city`) features, returning both point estimates and distribution-free 90% prediction intervals (`alpha=0.1`).
- **Success Criteria:**
  - Test `r2 >= 0.80` with zero preprocessing leakage.
  - 90% conformal residual intervals calibrated on held-out validation residuals (`va`).
  - Feature importance audited via `compute_permutation_importance` and model saved via `save_artifact`.

---

## 2. Architecture Diagram

```mermaid
flowchart LR
    Raw["Raw DataFrame"] --> Val["validate_schema"]
    Val --> Split["split_train_val_test"]
    Split --> Pipe["build_training_pipeline ('hist_gbr')"]
    Pipe --> Eval["evaluate_regression (test)"]
    Pipe --> Conf["conformal_residual_interval (val -> test)"]
    Pipe --> Imp["compute_permutation_importance"]
    Eval --> Save["save_artifact (.joblib + .meta.json)"]
```

---

## 3. Components & Interfaces Used
- **Config & Validation:** [`00-config-and-project-conventions.md`](../02-preprocessing-toolkit/00-config-and-project-conventions.md), [`01-loading-and-validating-data.md`](../02-preprocessing-toolkit/01-loading-and-validating-data.md)
- **Splitting & Preprocessing:** [`02-splitting-strategies.md`](../02-preprocessing-toolkit/02-splitting-strategies.md), [`13-building-pipelines-with-column-transformer.md`](../02-preprocessing-toolkit/13-building-pipelines-with-columntransformer.md)
- **Model & Evaluation:** [`00-the-model-zoo-registry-and-api.md`](../03-model-registry/00-the-model-zoo-registry-and-defaults.md) (`hist_gbr`), [`00-metrics-by-task.md`](../14-evaluation-toolkit/00-metrics-by-task.md) (`evaluate_regression`)
- **Postprocessing & Explainability:** [`05-confidence-and-prediction-intervals.md`](../13-postprocessing-toolkit/05-confidence-and-prediction-intervals.md), [`00-permutation-importance.md`](../16-explainability-and-fairness/00-permutation-importance.md)
- **Persistence:** [`00-saving-and-loading-safely.md`](../17-saving-serving-and-monitoring/00-saving-and-loading-safely.md)

---

## 4. Step-by-Step Implementation

1. Validate the input schema and declare `ColumnRoles` (`sqft`, `age` numeric; `city` categorical; `target` continuous).
2. Split into `tr`, `va`, and `te` with `split_train_val_test`.
3. Fit a `categorical_onehot` + `hist_gbr` pipeline on `tr`, then compute test `rmse`, `mae`, and `r2`.
4. Use `va` residuals in `conformal_residual_interval(..., alpha=0.1)` for 90% prediction bounds, audit feature importance with `compute_permutation_importance`, and persist with `save_artifact`.

```python
# workflows/01_tabular_regression.py
import numpy as np, pandas as pd
from ml_toolkit import (
    ColumnRoles, build_preprocessor, build_training_pipeline,
    compute_permutation_importance, conformal_residual_interval,
    evaluate_regression, save_artifact, split_train_val_test, validate_schema,
)
rng = np.random.default_rng(42)
n, sqft, age = 300, rng.normal(1800, 400, 300), rng.integers(1, 50, 300)
df = validate_schema(pd.DataFrame({
    "sqft": sqft, "age": age, "city": rng.choice(["east", "west", "north"], n),
    "target": 120 * sqft - 800 * age + rng.normal(0, 15000, n),
}), ["sqft", "age", "city", "target"])
roles = ColumnRoles(numeric=("sqft", "age"), categorical=("city",), target="target")
tr, va, te = split_train_val_test(df, roles.target, seed=42)
pipe = build_training_pipeline(build_preprocessor("categorical_onehot", roles), "hist_gbr")
pipe.fit(tr[["sqft", "age", "city"]], tr[roles.target])
te_pred = pipe.predict(te[["sqft", "age", "city"]])
metrics = evaluate_regression(te[roles.target].to_numpy(), te_pred)
lo, hi = conformal_residual_interval(va[roles.target].to_numpy(), pipe.predict(va[["sqft", "age", "city"]]), te_pred[:3], alpha=0.1)
imp = compute_permutation_importance(pipe, te[["sqft", "age", "city"]], te[roles.target], n_repeats=3)
path = save_artifact(pipe, "artifacts_wf", model_name="house_reg", version="v1", metrics=metrics)
print("metrics=", {k: round(v, 2) for k, v in metrics.items()})
print("interval_0=", (round(float(lo[0]), 1), round(float(hi[0]), 1)), "imp=", np.round(imp["importances_mean"], 3).tolist(), "saved=", path.name)
```

---

## 5. Verification & Expected Output

Executed in `E:\Learning\ML-scratch\` against `ml_toolkit`:

```text
metrics= {'rmse': 18891.46, 'mae': 14409.85, 'r2': 0.87}
interval_0= (180688.8, 244581.9) imp= [1.93, 0.098, -0.009] saved= house_reg-v1.joblib
```

---

## 6. Failure Modes, Retries & Fallbacks

| Failure Mode | Impact | Mitigation |
| :--- | :--- | :--- |
| Heteroscedastic residuals | Constant-width conformal intervals under-cover high-variance regions | Switch to `quantile_regressor` or log-target + `inverse_log_transform` |
| Extrapolation beyond training `sqft` range | Tree-based `hist_gbr` predicts flat constants outside support | Fall back to `ridge` when linear extrapolation is required |
| Correlated features dilute permutation importance | Importance splits across collinear columns | Group/drop redundant features or inspect `PDP` |

---

## 7. Performance, Cost & Caching
- **Training Cost:** `hist_gbr` bins continuous features into 255 histograms and fits in < 0.2s on 300 rows.
- **Conformal Overhead:** Computing the `(1 - alpha)` quantile on `va` residuals is $O(n_{val} \log n_{val})$ and adds zero runtime latency at serving.
- **Persistence:** `save_artifact` writes both `house_reg-v1.joblib` and `house_reg-v1.meta.json` with `rmse`, `mae`, and `r2`.

---

## 8. Related Recipes & Further Reading
- [Tabular Classification Workflow](./00-tabular-classification.md)
- [Demand Forecasting Workflow](./04-demand-forecasting.md)
- [Confidence & Prediction Intervals](../13-postprocessing-toolkit/05-confidence-and-prediction-intervals.md)

---

**Navigation:** [Prev: Tabular Classification](./00-tabular-classification.md) | [Module Index](./README.md) | [Next: Customer Segmentation](./02-customer-segmentation.md)
