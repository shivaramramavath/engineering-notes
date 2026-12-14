# 08. Forecast Postprocessing

> Time-series models often predict differenced, log-scaled, or unconstrained horizon values; postprocessing recomposes trend/seasonality, enforces physical bounds, widens intervals with horizon $h$, and reconciles hierarchies.

| Metadata | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [01-inverse-transforms](./01-inverse-transforms.md), [05-confidence-and-prediction-intervals](./05-confidence-and-prediction-intervals.md), [12-anomaly-and-time-series](../08-anomaly-detection-models/README.md) |
| **Time to Read** | 14 minutes |
| **Status** | Complete |
| **Version Baseline** | Python `3.14.0`, NumPy `2.4.6`, pandas `3.0.3` |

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
- **Definition:** Forecast postprocessing transforms raw multi-step model outputs $\hat{z}_{t+1 \dots t+H}$ into coherent, domain-valid, uncertainty-aware forecasts $\hat{y}_{t+1 \dots t+H}$.
- **Problem Statement:**
  - Linear/tree regressors trained on differenced targets ($\Delta y_t = y_t - y_{t-1}$) output *changes*, not levels.
  - Unconstrained models can predict `-12` units of demand or `105%` CPU utilization.
  - Store-level forecasts often fail to sum to regional/national totals.
  - Forecast uncertainty grows with horizon $h \in \{1, \dots, H\}$—a single constant conformal $q$ under-covers far horizons and over-covers $h=1$.
- **Real-World Relevance:** Retail inventory replenishment, cloud capacity autoscaling, energy grid load balancing, and financial cash-flow planning.

---

## 2. Core Concepts
- **Recomposition (Undoing Differencing / Seasonal Decomposition):**
  - First-difference inversion: $\hat{y}_{t+h} = y_t + \sum_{j=1}^h \widehat{\Delta y}_{t+j}$ (cumulative sum anchored at last observed $y_t$).
  - Additive seasonal recomposition: $\hat{y}_{t+h} = \hat{T}_{t+h} + \hat{S}_{t+h} + \hat{R}_{t+h}$.
- **Physical Bounds & Rounding:**
  - Non-negativity / capacity clamping: `np.clip(y_hat, min_val, max_val)` (e.g., `0.0` for demand, `[0.0, 100.0]` for utilization `%`).
  - Integer rounding for discrete units (e.g., `np.round` for SKU counts) *after* aggregation, not before.
- **Horizon-Specific Conformal Intervals:**
  - Compute `conformal_residual_interval` **separately for each horizon step $h = 1, \dots, H$** so $q_h$ naturally widens as $h$ increases (capturing compounding uncertainty).
- **Hierarchical Reconciliation:**
  - Ensures bottom-level forecasts (SKUs/stores) sum coherently to top-level forecasts (regions/categories) via **Bottom-Up**, **Top-Down**, or **MinT** (Minimum Trace optimal combination).

---

## 3. How It Works Internally

```mermaid
flowchart LR
    A["Raw Multi-Step Output"] --> B["Undo Differencing / Log (cumsum + expm1)"]
    B --> C["Horizon-Wise Conformal q_h"]
    C --> D["Clip Bounds [0, max_cap]"]
    D --> E["Hierarchical Reconciliation (Bottom-Up / MinT)"]
```

---

## 4. Interfaces & Abstractions
- **Toolkit Building Blocks:** Reuses [`inverse_log_transform`](./01-inverse-transforms.md) and [`conformal_residual_interval`](./05-confidence-and-prediction-intervals.md) from [`ml_toolkit/postprocess.py`](./00-predictions-to-outputs.md#2-verified-toolkit-implementation), applied per horizon $h$.

---

## 5. Minimal Verified Example
> **Setup:** Demonstrates horizon-wise `conformal_residual_interval` + non-negativity clipping using `ml_toolkit/postprocess.py`.

```python
import numpy as np
from ml_toolkit.postprocess import conformal_residual_interval

# Simulated calibration residuals growing with horizon h=1, 2, 3
rng = np.random.default_rng(42)
y_cal_true = np.array([[10.0, 12.0, 15.0]] * 50)
y_cal_pred = y_cal_true + rng.normal(0, [1.0, 2.5, 4.5], size=(50, 3))
y_new_pred = np.array([2.0, 1.0, -0.5])  # raw forecast with negative h=3

lo_all, hi_all = [], []
for h in range(3):
    lo, hi = conformal_residual_interval(y_cal_true[:, h], y_cal_pred[:, h], y_new_pred[h : h + 1], alpha=0.1)
    lo_all.append(max(0.0, float(lo[0])))
    hi_all.append(max(0.0, float(hi[0])))

print(np.clip(y_new_pred, 0.0, None).tolist(), np.round(lo_all, 2).tolist(), np.round(hi_all, 2).tolist())
```

**Observed Output (scratch-verified):**
```text
[2.0, 1.0, 0.0] [0.47, 0.0, 0.0] [3.53, 4.91, 6.26]
```
Notice how the upper bound widens from `3.53` ($h=1$) to `6.26` ($h=3$) while negative lower bounds clip cleanly to `0.0`.

---

## 6. Edge Cases & Pitfalls

| Pitfall / Mistake | Why It Happens | Symptom / Failure | Fix |
| :--- | :--- | :--- | :--- |
| **Rounding before summing** | Rounding SKU forecasts to integers then summing | Store/region totals drift by $\pm N$ units | Sum continuous forecasts first, then round (or use integer reconciliation) |
| **Single conformal $q$ across all horizons** | Pooling $h=1$ and $h=30$ residuals | Over-covers $h=1$, severely under-covers $h=30$ | Compute $q_h$ separately per horizon $h$ |
| **Error accumulation in recursive differencing** | Feeding $\hat{y}_{t+1}$ back to predict $\Delta y_{t+2}$ | Drift explodes over long horizons | Use direct multi-horizon models or damped trend |
| **Clipping before interval computation** | Clipping calibration predictions distorts residuals | Asymmetric bias in $q_h$ | Compute conformal interval first, then clip `[lo, hi]` to domain bounds |

---

## 7. Best Practices
- Always anchor differenced forecasts to the **last verified actual** $y_t$ (not a stale cached value).
- Compute horizon-specific prediction intervals ($q_h$ for each $h$) using rolling-origin cross-validation residuals.
- Clip point forecasts *and* interval endpoints to physical domain bounds (`[0, capacity]`) as the final step before serving.

---

## 8. When to Use & Comparison

| Reconciliation / Interval Strategy | Best For | Avoid When | Trade-Off |
| :--- | :--- | :--- | :--- |
| **Horizon-wise conformal ($q_h$)** | Multi-step tabular/ML forecasters | Tiny calibration history ($< 30$ windows) | Adapts width to horizon $h$ automatically |
| **Bottom-Up Reconciliation** | Accurate granular SKU data | Very noisy/sparse bottom series (e.g., intermittent demand) | Simple; propagates bottom noise upward |
| **MinT (Optimal Reconciliation)** | Large hierarchies with noisy bottom & accurate top | Small 1-level forecasts | Statistically optimal; requires covariance estimation |

---

## 9. Production Notes (Caching, Queues & Observability)
- **Batch Pipelines:** Multi-horizon forecasts and hierarchical reconciliation typically run in scheduled batch DAGs, writing `(entity_id, horizon_date, p10, p50, p90)` to a serving table.
- **Observability:** Track **wMAPE** (weighted MAPE) and **pinball loss** / **coverage** per horizon bucket ($h=1\text{–}7$ vs $h=8\text{–}30$).

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Why should you clip negative demand forecasts *after* computing prediction intervals rather than before?</summary>

- **Concise Answer:** Clipping `y_pred` before computing calibration residuals distorts the residual distribution and breaks conformal coverage. Computing `[lo, hi]` first and then clipping both `y_pred` and `[lo, hi]` to `[0, inf)` preserves valid coverage on the non-negative domain.
- **Go Deeper:** For example, if `y_new_pred = -0.5` and `q = 6.76`, clipping `y_new_pred` to `0.0` first would shift `hi` from `6.26` to `6.76` artificially.
- **Common Trap:** Rounding or clipping intermediate forecasts inside recursive multi-step loops.
</details>

<details>
<summary>2. [Intermediate] Why does forecast uncertainty grow with horizon $h$, and how do you postprocess for it?</summary>

- **Concise Answer:** Future shocks compound over time, so $h$-step-ahead forecast errors have larger variance than 1-step-ahead errors ($\text{Var}(e_{t+h}) \propto h$ in a random walk). Postprocess by calibrating a separate conformal quantile $q_h$ (or quantile model) for each horizon $h$.
- **Go Deeper:** In rolling-origin CV, collect `(y_true[t+h] - y_pred[t+h])` grouped by `h` to build empirical $q_h$ curves.
- **Common Trap:** Using a single pooled residual standard deviation across a 30-day forecast horizon.
</details>

---

## 11. Practice Exercises

<details>
<summary>Exercise 1: Undoing First-Differencing</summary>

- **Task:** Last observed value is `y_t = 120.0`. Your model predicts 3-step differences `d_hat = [5.0, -2.0, 4.0]`. Recover `y_hat` for `t+1, t+2, t+3`.
- **Solution:**
```text
y_hat = 120.0 + np.cumsum([5.0, -2.0, 4.0]) = [125.0, 123.0, 127.0]
```
</details>

---

## 12. Summary & Cheat Sheet
- Undo differencing (`cumsum` from $y_t$) and log transforms (`expm1`) before business checks.
- Compute conformal intervals **per horizon $h$** so uncertainty widens naturally.
- Clip `[lo, y_hat, hi]` to physical bounds as the final step; round *after* hierarchical summation.

---

## 13. Further Reading
- [Hyndman & Athanasopoulos: Forecasting: Principles and Practice (Hierarchical Forecasting)](https://otexts.com/fpp3/hierarchical.html)
- [MAPIE Time Series Conformal Intervals](https://mapie.readthedocs.io/en/latest/)

---

**Navigation:** [Prev: 07-anomaly-score-to-alert](./07-anomaly-score-to-alert.md) | [Module Index](./README.md) | [Next: 09-output-schemas-for-apis](./09-output-schemas-for-apis.md)
