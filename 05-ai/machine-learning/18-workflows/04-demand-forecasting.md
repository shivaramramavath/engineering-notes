# Time-Series Demand Forecasting (Production Pattern Recipe)

> End-to-end demand forecasting using lag feature engineering, `TimeSeriesSplit` cross-validation, Ridge regression, conformal prediction intervals, and artifact persistence.

| Metadata | Value |
| :--- | :--- |
| **Track** | machine-learning |
| **Level** | Intermediate |
| **Prerequisites** | [02-preprocessing-toolkit](../02-preprocessing-toolkit/README.md), [10-time-series-models](../10-time-series-models/README.md), [14-evaluation-toolkit](../14-evaluation-toolkit/README.md) |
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
- **Scenario:** Forecast daily product demand from historical series with weekly seasonality and linear trend, producing point forecasts plus 90% prediction intervals without future-to-past leakage.
- **Success Criteria:**
  - Strictly causal lag features (`lag_1`, `lag_2`, `lag_7`) via `make_lag_features`.
  - Expanding-window cross-validation via `get_cv_splitter("timeseries")`.
  - Holdout `r2 >= 0.80`, calibrated 90% intervals via `conformal_residual_interval`, and model persisted.

---

## 2. Architecture Diagram

```mermaid
flowchart LR
    Series["Raw Demand Series"] --> Lags["make_lag_features (1, 2, 7)"]
    Lags --> Pipe["build_training_pipeline ('ridge')"]
    Pipe --> CV["run_cv_evaluation ('timeseries')"]
    Pipe --> Fit["fit (train) -> predict (val, test)"]
    Fit --> Eval["evaluate_regression (test)"]
    Fit --> Conf["conformal_residual_interval (val -> test)"]
    Eval --> Save["save_artifact (.joblib + .meta.json)"]
```

---

## 3. Components & Interfaces Used
- **Time-Series Features & Splits:** [`12-time-series-preprocessing.md`](../02-preprocessing-toolkit/12-time-series-preprocessing.md) (`make_lag_features`), [`02-splitting-strategies.md`](../02-preprocessing-toolkit/02-splitting-strategies.md) (`get_cv_splitter("timeseries")`)
- **Model & CV:** [`00-the-model-zoo-registry-and-api.md`](../03-model-registry/00-the-model-zoo-registry-and-defaults.md) (`ridge`), [`02-cross-validation-recipes.md`](../14-evaluation-toolkit/02-cross-validation-recipes.md) (`run_cv_evaluation`)
- **Postprocessing & Persistence:** [`05-confidence-and-prediction-intervals.md`](../13-postprocessing-toolkit/05-confidence-and-prediction-intervals.md), [`00-saving-and-loading-safely.md`](../17-saving-serving-and-monitoring/00-saving-and-loading-safely.md)

---

## 4. Step-by-Step Implementation

1. Convert the raw demand series into supervised lag rows (`lag_1`, `lag_2`, `lag_7`, `y`) with `make_lag_features`.
2. Build a `timeseries_lags` + `ridge` pipeline and run expanding-window CV via `get_cv_splitter("timeseries", n_splits=3)` and `run_cv_evaluation`.
3. Fit on the training prefix (`iloc[:-30]`), predict on validation (`iloc[-30:-15]`) and test (`iloc[-15:]`) windows, and evaluate with `evaluate_regression`.
4. Compute 90% conformal forecast intervals with `conformal_residual_interval` and persist with `save_artifact`.

```python
# workflows/04_demand_forecasting.py
import numpy as np, pandas as pd
from ml_toolkit import (
    ColumnRoles, build_preprocessor, build_training_pipeline, conformal_residual_interval,
    evaluate_regression, get_cv_splitter, make_lag_features, run_cv_evaluation, save_artifact,
)
rng, t = np.random.default_rng(42), np.arange(120)
series = pd.Series(50 + 0.3 * t + 10 * np.sin(2 * np.pi * t / 7) + rng.normal(0, 2.0, 120))
df = make_lag_features(series, lags=(1, 2, 7))
roles = ColumnRoles(numeric=("lag_1", "lag_2", "lag_7"), target="y")
X, y = df[list(roles.numeric)], df[roles.target]
pipe = build_training_pipeline(build_preprocessor("timeseries_lags", roles), "ridge", alpha=1.0)
cv_res = run_cv_evaluation(pipe, X.iloc[:-20], y.iloc[:-20], cv=get_cv_splitter("timeseries", n_splits=3), scoring="neg_root_mean_squared_error")
pipe.fit(X.iloc[:-30], y.iloc[:-30])
val_pred, te_pred = pipe.predict(X.iloc[-30:-15]), pipe.predict(X.iloc[-15:])
metrics = evaluate_regression(y.iloc[-15:].to_numpy(), te_pred)
lo, hi = conformal_residual_interval(y.iloc[-30:-15].to_numpy(), val_pred, te_pred[:3], alpha=0.1)
path = save_artifact(pipe, "artifacts_wf", model_name="demand_ridge", version="v1", metrics=metrics)
print("cv_rmse=", round(-cv_res["test_score_mean"], 2), "test_metrics=", {k: round(v, 3) for k, v in metrics.items()})
print("next_3_intervals=", [(round(float(a), 1), round(float(b), 1)) for a, b in zip(lo, hi)], "saved=", path.name)
```

---

## 5. Verification & Expected Output

Executed in `E:\Learning\ML-scratch\` against `ml_toolkit`:

```text
cv_rmse= 2.27 test_metrics= {'rmse': 2.214, 'mae': 1.808, 'r2': 0.87}
next_3_intervals= [(75.9, 84.1), (82.5, 90.8), (85.7, 93.9)] saved= demand_ridge-v1.joblib
```

---

## 6. Failure Modes, Retries & Fallbacks

| Failure Mode | Impact | Mitigation |
| :--- | :--- | :--- |
| Random `KFold` used instead of `TimeSeriesSplit` | Future leakage inflates CV accuracy | Always use `get_cv_splitter("timeseries")` |
| Missing/irregular timestamps | `shift(k)` no longer equals `k` days | Resample to a regular grid before `make_lag_features` |
| Non-linear promotional spikes | Linear `ridge` under-predicts peaks | Swap `"ridge"` for `"hist_gbr"` and add calendar features |

---

## 7. Performance, Cost & Caching
- **Training Cost:** `ridge` on 3 lag features fits in < 5ms; `TimeSeriesSplit` CV takes < 20ms.
- **Multi-Step Horizons:** For $h > 1$-step forecasts, either train direct horizon models or iterate `lag_1` predictions recursively.

---

## 8. Related Recipes & Further Reading
- [Tabular Regression Workflow](./01-tabular-regression.md)
- [Time-Series Preprocessing](../02-preprocessing-toolkit/12-time-series-preprocessing.md)
- [Forecast Postprocessing](../13-postprocessing-toolkit/08-forecast-postprocessing.md)

---

**Navigation:** [Prev: Anomaly Detection](./03-anomaly-detection.md) | [Module Index](./README.md) | [Next: Simple Recommender](./05-simple-recommender.md)
