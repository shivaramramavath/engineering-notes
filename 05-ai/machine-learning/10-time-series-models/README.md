# Time-Series Models (`10-time-series-models/`)

> **Scope:** Forecasting baselines (Naive, Seasonal Naive, Drift), classical statistical models (Exponential Smoothing / Holt-Winters, ARIMA / SARIMA), global tabular ML forecasting with lag features and gradient boosting (`hist_gbr` / `lgbm_regressor`), and leakage-free time-series evaluation & backtesting.

---

## Contents

| # | Note | Core Inductive Bias | Best For |
| :-: | :--- | :--- | :--- |
| 00 | [`00-naive-and-seasonal-baselines.md`](./00-naive-and-seasonal-baselines.md) | Future repeats the last observed value, last seasonal cycle, or linear drift | Mandatory benchmark floors; random-walk series; MASE denominator |
| 01 | [`01-exponential-smoothing.md`](./01-exponential-smoothing.md) | Recent observations carry exponentially decaying weight for level, trend, and seasonality | Short-to-medium univariate series with clear trend/seasonality (Holt-Winters) |
| 02 | [`02-arima-and-sarima.md`](./02-arima-and-sarima.md) | Differenced series is stationary and linear in past values (AR) and past shocks (MA) | Univariate stationary/differenced series with autocorrelation & exogenous covariates (SARIMAX) |
| 03 | [`03-regression-with-lag-features-and-gradient-boosting.md`](./03-regression-with-lag-features-and-gradient-boosting.md) | Future target is a non-linear function of lagged targets, rolling stats, and calendar/exogenous features | Multi-series (global) forecasting, rich exogenous features, promos, holidays |
| 04 | [`04-forecast-evaluation-and-backtesting.md`](./04-forecast-evaluation-and-backtesting.md) | Future cannot leak into the past; rolling-origin CV and scale-free error metrics govern model selection | Chronological validation (`TimeSeriesSplit`), MASE/MAPE/sMAPE/pinball evaluation |

---

## Quick Decision Guide

```mermaid
flowchart TD
    A[Time-Series Forecasting] --> B[Always Build Naive & Seasonal Naive Baseline First]
    B --> C{Multiple Related Series or Rich Exogenous Features?}
    C -->|Yes - Global Tabular ML| D[Lag Features + HistGBR / LightGBM]
    C -->|No - Single Univariate Series| E{Dominant Mechanism?}
    E -->|Smooth Level + Trend + Seasonality| F[Exponential Smoothing / Holt-Winters]
    E -->|Autocorrelation & Differencing / Exog| G[ARIMA / SARIMA]
    D --> H[Evaluate via TimeSeriesSplit + MASE / RMSE / MAE]
    F --> H
    G --> H
```

---

## Shared Toolkit Integration

- **Lag & Datetime Features:** [`../02-preprocessing-toolkit/14-which-model-needs-which-preprocessing.md`](../02-preprocessing-toolkit/14-which-model-needs-which-preprocessing.md) (`make_lag_features`, `DatetimeFeatureExtractor`, `timeseries_lags`)
- **Model Registry:** [`../03-model-registry/00-the-model-zoo-registry-and-defaults.md`](../03-model-registry/00-the-model-zoo-registry-and-defaults.md) (`hist_gbr`, `lgbm_regressor`)
- **Chronological Splits & CV:** [`../14-evaluation-toolkit/00-metrics-by-task.md`](../14-evaluation-toolkit/00-metrics-by-task.md) (`get_cv_splitter("timeseries")`, `evaluate_regression`, `run_cv_evaluation`)

---

**Navigation:** [Track Index](../README.md) | [Prev: Recommenders & Association](../09-recommenders-and-association/README.md) | [Next: Naive & Seasonal Baselines](./00-naive-and-seasonal-baselines.md)
