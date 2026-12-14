# 12 — Time-Series Preprocessing

> Transform sequential observations into supervised tabular features using make_lag_features, rolling/expanding windows, and differencing without leaking future values into the past.

| Metadata | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [02 — Splitting Strategies](./02-splitting-strategies.md), [07 — Feature Engineering](./07-feature-engineering.md) |
| **Time to Read** | 14 minutes |
| **Status** | Complete |
| **Version Baseline** | Python `3.14.0`, pandas `3.0.3`, scikit-learn `1.9.1` |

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
- **Definition:** Time-series preprocessing converts chronologically ordered observations $y_1, y_2, \dots, y_T$ into causal tabular features (lags, rolling means/stds, differences, calendar parts) that predict future values $y_{t+h}$.
- **Problem Statement:** Standard tabular models assume i.i.d. rows and have no built-in memory of $y_{t-1}$. Conversely, naive feature engineering (centered rolling windows, forward-filling across gaps, or random shuffling) leaks future targets into past rows.
- **Real-World Relevance:** Demand forecasting, energy load prediction, and server capacity planning rely on lag + calendar features fed into gradient-boosted trees (`LightGBM`, `XGBoost`, `Ridge`).

---

## 2. Core Concepts
- **Key Terms & Invariants:**
  - **Lag Features (`make_lag_features`):** Shifts the series backward (`series.shift(lag)`) so row $t$ contains `[y_t, y_{t-1}, y_{t-2}, ...]`, dropping initial `NaN` rows.
  - **Rolling Windows (Causal):** `series.shift(1).rolling(window=7).mean()`—notice `.shift(1)` **before** `.rolling()` so $y_t$ itself is never included in its own feature!
  - **Differencing:** $\Delta y_t = y_t - y_{t-1}$ (or seasonal $y_t - y_{t-7}$) removes linear trends and stabilizes variance for linear/ARIMA-style models.
  - **Temporal Causality:** Every feature at time $t$ must depend **only** on information available at or before $t - h$ (where $h$ is forecast horizon).

---

## 3. How It Works Internally
`make_lag_features(series, lags=(1, 2, 3))` in `ml_toolkit/preprocess.py` constructs a supervised DataFrame `["y", "lag_1", "lag_2", ...]` using `series.shift(lag)` and calls `.dropna().reset_index(drop=True)` so no incomplete lag rows remain. Pair it with `build_preprocessor("timeseries_lags", roles)` and `get_cv_splitter("timeseries")`.

```mermaid
flowchart LR
    A["Chronological Series y_t"] --> B["Sort by Timestamp Ascending"]
    B --> C["make_lag_features (shift >= horizon)"]
    C --> D["TimeSeriesSplit (Train < Val)"]
    D --> E["build_preprocessor('timeseries_lags', roles)"]
```

---

## 4. Interfaces & Abstractions
- `make_lag_features(series, lags=(1, 2, 3))` and `build_preprocessor("timeseries_lags", roles)` in `ml_toolkit/preprocess.py` ([13 — Building Pipelines with ColumnTransformer](./13-building-pipelines-with-columntransformer.md)).

---

## 5. Minimal Verified Example
> **Setup:** Uses `make_lag_features` from `ml_toolkit/preprocess.py`, verified in `E:\Learning\ML-scratch\tests\test_toolkit.py`.

```python
import pandas as pd
from ml_toolkit import make_lag_features

lags = make_lag_features(pd.Series([1.0, 2.0, 3.0, 4.0, 5.0]), lags=(1, 2))
print(lags.to_dict(orient="list"))
```

**Observed Output (scratch-verified in `test_all_preprocessing_recipes`):**
```text
{'y': [3.0, 4.0, 5.0], 'lag_1': [2.0, 3.0, 4.0], 'lag_2': [1.0, 2.0, 3.0]}
```

---

## 6. Edge Cases & Pitfalls

| Pitfall / Mistake | Why It Happens | Symptom / Failure | Fix |
| :--- | :--- | :--- | :--- |
| Computing `rolling(7).mean()` without `.shift(1)` | Rolling window includes current timestamp $t$ | Target $y_t$ leaks into its own feature! | Always `.shift(horizon).rolling(window).mean()` |
| Using `bfill()` (backward fill) on missing sensors | Future observation fills past gap | Future values leak into past training rows | Use `ffill()` (forward fill) only, or tree native `NaN` |
| Using `lag_1` for a 7-day-ahead forecast | At inference time $t$, $y_{t+6}$ is unknown | Great offline CV, impossible to run in production | Minimum lag must be $\ge$ forecast horizon $h$ (or use recursive forecasting) |
| Shuffling rows or using `KFold` | Standard tabular habit | Adjacent correlated timestamps appear in both train and val | Sort by time and use `get_cv_splitter("timeseries")` |

---

## 7. Best Practices
- Always sort by `(entity_id, timestamp)` ascending before calling `.shift()` or `.rolling()`—and in multi-entity panels, group by `entity_id` (`df.groupby("store_id")["sales"].shift(1)`) so Store A's last row doesn't shift into Store B's first row!
- Combine lag features (`make_lag_features`) with calendar features (`DatetimeFeatureExtractor`) for seasonality + autoregression.
- Use `TimeSeriesSplit` for cross-validation, never shuffled `KFold`.

---

## 8. When to Use & Comparison

| Feature Type | Best For | Avoid When | Trade-Off |
| :--- | :--- | :--- | :--- |
| **Lags (`make_lag_features`)** | Short-term autocorrelation ($y_t$ depends on $y_{t-1}$) | Cold-start entities with no history | Direct & interpretable; drops initial `max(lags)` rows |
| **Rolling Mean / Std** | Smoothing noisy sensor/demand series | Non-causal windows (must `.shift(1)` first) | Captures local level & volatility; adds warmup `NaN`s |
| **Differencing ($\Delta y_t$)** | Linear models / tree extrapolation on trending series | Stationary series (over-differencing adds noise) | Removes trend; requires inverting predictions (`y_{t-1} + pred`) |

---

## 9. Production Notes (Caching, Queues & Observability)
- **Caching:** Store recent entity history windows (last `max(lags)` points) in Redis so online forecasting endpoints can assemble lag vectors in $O(1)$.
- **Background Work:** Recompute daily/hourly lag tables in scheduled batch ETL jobs.
- **Telemetry:** Monitor timestamp gaps and late-arriving events; missing `t-1` silently degrades lag features unless flagged.

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Why must you call .shift(1) before .rolling(7).mean() when creating time-series features?</summary>

- **Concise Answer:** By default, `series.rolling(7).mean()` at index `t` includes `series[t]` itself. If you are predicting `y_t`, including `y_t` inside its rolling average leaks the target directly into the feature. Calling `.shift(1)` first ensures the window only uses `t-7 ... t-1`.
- **Go Deeper:** For multi-step forecasting at horizon $h$, you must shift by at least $h$ (`.shift(h)`) so no unknown future values enter the window.
- **Common Trap:** Seeing near-zero RMSE in validation because `rolling(3).mean()` included the target value at `t`.
</details>

<details>
<summary>2. [Intermediate] What happens if you call make_lag_features on a concatenated multi-store dataset without grouping by store_id?</summary>

- **Concise Answer:** `series.shift(1)` shifts across row boundaries, so the first row of Store B receives the last row of Store A as its `lag_1`, corrupting the boundary rows of every store.
- **Go Deeper:** Always compute lags per entity via `df.groupby("store_id")["y"].shift(lag)` before dropping `NaN`s.
- **Common Trap:** Treating a panel dataset (multiple entities over time) as a single flat 1D series.
</details>

---

## 11. Practice Exercises

<details>
<summary>Exercise 1: Predict output shape of make_lag_features</summary>

- **Task:** If you pass a 100-row `pd.Series` to `make_lag_features(s, lags=(1, 2, 7))`, how many rows and columns does the returned DataFrame have?
- **Solution:**
```text
Rows: 100 - 7 = 93 rows (the first 7 rows have at least one NaN in lag_7 and are dropped by .dropna()).
Columns: 4 columns (["y", "lag_1", "lag_2", "lag_7"]).
```
</details>

---

## 12. Summary & Cheat Sheet
- `make_lag_features` builds `["y", "lag_1", ...]` and drops initial `NaN` warmup rows.
- Always sort chronologically, group by entity in panel data, and `.shift(>= horizon)` before `.rolling()`.
- Evaluate with `TimeSeriesSplit`, never shuffled `KFold`.

---

## 13. Further Reading
- [scikit-learn TimeSeriesSplit Documentation](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.TimeSeriesSplit.html)
- [pandas Windowing Operations](https://pandas.pydata.org/docs/user_guide/window.html)

---

**Navigation:** [Prev: 11 — Image Preprocessing](./11-image-preprocessing.md) | [Module Index](./README.md) | [Next: 13 — Building Pipelines with ColumnTransformer](./13-building-pipelines-with-columntransformer.md)
