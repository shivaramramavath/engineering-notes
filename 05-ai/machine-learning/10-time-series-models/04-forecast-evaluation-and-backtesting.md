# Forecast Evaluation & Backtesting (Model Card)

> Leakage-free validation protocol for time-series models whose core inductive bias is **temporal causality**: models are evaluated via chronological rolling-origin splits (`TimeSeriesSplit` — expanding vs. sliding window) and scale-aware error metrics (**MASE**, **MAE**, **RMSE**, **sMAPE**).

| Metadata | Value |
| :--- | :--- |
| **Category** | Time-Series / Evaluation & Backtesting Protocol |
| **Level** | Beginner–Intermediate |
| **Prerequisites** | [`./00-naive-and-seasonal-baselines.md`](./00-naive-and-seasonal-baselines.md), [`../14-evaluation-toolkit/00-metrics-by-task.md`](../14-evaluation-toolkit/00-metrics-by-task.md) |
| **Time to Read** | 15–20 minutes |
| **Status** | Complete (scratch-verified with `get_cv_splitter("timeseries")` and `run_cv_evaluation`) |
| **Library Baseline** | scikit-learn 1.9.1 (`TimeSeriesSplit`), NumPy 2.4.6, Python 3.14.0 |

---

## Table of Contents
1. [What It Is](#1-what-it-is)
2. [When to Use (and When NOT to Use)](#2-when-to-use-and-when-not-to-use)
3. [Data It Needs (Inputs & Preprocessing)](#3-data-it-needs-inputs--preprocessing)
4. [How to Use It (Toolkit Call)](#4-how-to-use-it-toolkit-call)
5. [What It Produces (Outputs & Artifacts)](#5-what-it-produces-outputs--artifacts)
6. [Key Hyperparameters](#6-key-hyperparameters)
7. [Evaluation & Diagnostics](#7-evaluation--diagnostics)
8. [Pitfalls & Failure Modes](#8-pitfalls--failure-modes)
9. [Comparison with Nearest Alternatives](#9-comparison-with-nearest-alternatives)
10. [Interview Questions](#10-interview-questions)
11. [Further Reading](#11-further-reading)

---

## 1. What It Is

- **Core Idea:** Standard $K$-fold cross-validation shuffles rows randomly, leaking future observations into training folds. Time-series backtesting (**rolling-origin evaluation**) strictly enforces `train_time < test_time` across multiple cutoffs:
  - **Expanding Window (`TimeSeriesSplit` default):** Training set grows (`[0..t_1] -> [0..t_2] -> ...`), maximizing historical data for stationary/global models.
  - **Sliding Window (`TimeSeriesSplit(max_train_size=W)`):** Training set keeps fixed width $W$ (`[t_k-W..t_k]`), discarding stale regimes when concept drift is strong.
  - **Gap (`gap=G`):** Inserts $G$ skipped steps between train end and test start to prevent overlap when targets or features use multi-step horizons.
- **Scale-Aware Metrics:**
  - **MAPE:** $\frac{100\%}{n}\sum \left|\frac{y_t - \hat{y}_t}{y_t}\right|$ — **breaks ($\infty$) when $y_t = 0$** and penalizes over-forecasts more heavily than under-forecasts!
  - **sMAPE:** $\frac{200\%}{n}\sum \frac{|y_t - \hat{y}_t|}{|y_t| + |\hat{y}_t|}$ — bounded in $[0, 200\%]$, but **still asymmetric** (e.g., $y=100, \hat{y}=50 \implies 66.7\%$, whereas $y=100, \hat{y}=150 \implies 40\%$) and undefined at $0/0$.
  - **MASE (Mean Absolute Scaled Error — Hyndman & Koehler 2006):**
    $$\text{MASE} = \frac{\text{MAE}_{\text{test}}}{\frac{1}{T - m}\sum_{t=m+1}^T |y_t - y_{t-m}|}$$
    Divides test MAE by the in-sample **Seasonal Naive** MAE: scale-free, handles zeros cleanly, and $\text{MASE} < 1$ means the model beats Seasonal Naive!
- **How It Learns (Diagram):**

```mermaid
flowchart LR
    T[Sorted Time Series] --> F1[Fold 1: Train 1..60 -> Test 61..75]
    T --> F2[Fold 2: Train 1..75 -> Test 76..90]
    T --> F3[Fold 3: Train 1..90 -> Test 91..105]
    F1 --> Agg[Aggregate Mean & Std of MASE / RMSE / MAE]
    F2 --> Agg
    F3 --> Agg
```

- **Complexity:** $O(K \cdot C_{\text{fit}})$ where $K = \text{n\_splits}$ and $C_{\text{fit}}$ is single-fold model training cost.

### Hand-Worked Numeric Example (MAPE vs sMAPE vs MASE Pitfall)

Suppose a seasonal series ($m=1$ Naive for simplicity) has training history `[10, 12, 10]` (so in-sample Naive MAE $= \frac{|12-10| + |10-12|}{2} = 2.0$) and 2 test points:
- Day 1: $y_1 = 0$, $\hat{y}_1 = 2$
- Day 2: $y_2 = 10$, $\hat{y}_2 = 12$

Compute the 3 metrics:
1. **MAPE:** Day 1 has $\frac{|0 - 2|}{0} = \infty \implies$ **MAPE is undefined / infinite!**
2. **sMAPE:** Day 1 gives $\frac{2 \cdot |0 - 2|}{0 + 2} = 200\%$; Day 2 gives $\frac{2 \cdot |10 - 12|}{10 + 12} = 18.18\%$; Mean sMAPE $= \mathbf{109.1\%}$ (even though every prediction was off by only 2 units!).
3. **MASE:** Test MAE $= \frac{|0 - 2| + |10 - 12|}{2} = 2.0$. Dividing by in-sample Naive MAE ($2.0$) gives $\text{MASE} = \frac{2.0}{2.0} = \mathbf{1.00}$ (clear, finite, and immediately tells you this model ties the Naive baseline).

---

## 2. When to Use (and When NOT to Use)
- **Use When:**
  - **Every time-series forecasting task**—expanding or sliding-window backtesting is mandatory before deploying any forecaster.
  - Comparing heterogeneous models (Naive vs ETS vs SARIMA vs LightGBM) across multiple seasonal/regime periods.
- **Avoid When:**
  - Rows are truly i.i.d. with no temporal dependence (use `stratified` or `kfold` CV instead).

---

## 3. Data It Needs (Inputs & Preprocessing)
> Always sort chronologically by timestamp before calling `get_cv_splitter("timeseries", n_splits=...)`.

| Requirement | Detail | Toolkit Helper |
| :--- | :--- | :--- |
| **Task Type** | Chronological cross-validation & backtesting | `get_cv_splitter("timeseries")` |
| **Feature Types** | Chronologically ordered `(X, y)` (or stacked multi-series sorted by `date` for global models) | `pd.DataFrame` sorted by time |
| **Minimum Data Size + Reason** | $\ge (n_{\text{splits}} + 1) \times \text{test\_size}$ so every fold has enough training history | — |
| **Feature Scaling** | Fit scalers/imputers **inside each fold** on `X_train` only (via `Pipeline`) to prevent future mean/std leakage | `Pipeline` + `build_preprocessor` |
| **Native NaN Handling** | Depends on the wrapped estimator | Estimator-specific |
| **Native Categoricals** | Fit encoders inside each fold | `Pipeline` |
| **Outlier Sensitivity** | **RMSE** is sensitive to large test spikes; **MAE / MASE** are robust; report both | `evaluate_regression` |
| **Class Imbalance Sensitivity** | Zero-heavy series break MAPE/sMAPE; use **MASE**, **WAPE** ($\frac{\sum |y - \hat{y}|}{\sum |y|}$), or **MAE** | MASE / WAPE |
| **Multicollinearity Sensitivity** | Not applicable to the splitter itself | — |
| **High-Dimensional Behavior** | Splitter cost is $O(1)$; total CV cost scales linearly with `n_splits` | — |
| **Needs Labels** | Yes: chronological ground-truth $y_t$ | — |
| **Toolkit Recipe Name** | `get_cv_splitter("timeseries")` + `run_cv_evaluation` | `splits.py` + `evaluate.py` |
| **Common Data Mistakes** | Using `KFold(shuffle=True)`, fitting `StandardScaler` before splitting, or sorting stacked multi-series by `sku_id` instead of `date` | Sort by `date` first! |

---

## 4. How to Use It (Toolkit Call)
> **Rule:** At most one 5-line call. Verified in `E:\Learning\ML-scratch` using `get_cv_splitter("timeseries")` and `run_cv_evaluation`.

1. Sort your feature DataFrame chronologically by timestamp.
2. Create a `TimeSeriesSplit` object with `get_cv_splitter("timeseries", n_splits=4)` (or set `max_train_size` directly on `TimeSeriesSplit` for a sliding window).
3. Wrap preprocessing + estimator in a `Pipeline` so scalers/imputers never see future folds.
4. Run `run_cv_evaluation(estimator, X, y, cv=cv, scoring=[...])`.
5. Compare mean & std of `MAE` / `RMSE` / `MASE` against your Seasonal Naive baseline on the exact same folds.

```python
from ml_toolkit import get_cv_splitter, get_model, run_cv_evaluation
cv = get_cv_splitter("timeseries", n_splits=4)
res = run_cv_evaluation(get_model("hist_gbr", random_state=42), X, y, cv=cv, scoring=["neg_root_mean_squared_error", "neg_mean_absolute_error"])
print(res)
```

**Observed Output (scratch-verified on `make_lag_features` seasonal+trend series, `n_splits=4`):**
```text
{'test_neg_root_mean_squared_error_mean': -2.3636, 'test_neg_root_mean_squared_error_std': 0.5538, 'test_neg_mean_absolute_error_mean': -1.9331, 'test_neg_mean_absolute_error_std': 0.4948}
```

---

## 5. What It Produces (Outputs & Artifacts)
- **Predictions / Outputs:** Fold-level test scores (`mean` and `std` across $K$ rolling-origin windows) from `run_cv_evaluation`, plus out-of-fold error curves over horizon $h = 1 \dots H$.
- **Learned Artifacts:** Split indices `(train_idx, test_idx)` per fold; per-fold fitted models (if retained for residual diagnostics).
- **Calibration / Uncertainty:** Empirical coverage of prediction intervals across all backtest folds (e.g., a 90% interval should contain $\approx 90\%$ of actuals).

---

## 6. Key Hyperparameters

| Parameter | Meaning | Default (`TimeSeriesSplit`) | Typical Range | Effect When Increased | Tune-First Priority |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `n_splits` | Number of rolling-origin folds | `5` | `3`–`10` | More evaluation windows, smaller initial training fold | **High** |
| `test_size` | Fixed number of steps $H$ per test fold | `None` ($\lfloor n / (n_{\text{splits}}+1) \rfloor$) | Forecast horizon $H$ | Matches actual production forecast horizon | **High** |
| `max_train_size` | Max training rows per fold (`None` = expanding; int = sliding) | `None` (expanding) | `None` or $2m$–$5m$ | Sliding window drops stale old regimes | **Medium** |
| `gap` | Number of samples skipped between train end and test start | `0` | `0` or lag/horizon gap | Prevents overlap leakage in multi-step targets | **Medium** |

---

## 7. Evaluation & Diagnostics
- **Primary Metrics:**
  - **MASE** (scale-free benchmark vs Seasonal Naive), **MAE** (median-optimal), **RMSE** (mean-optimal, penalizes large errors), **WAPE** ($\frac{\sum |y_t - \hat{y}_t|}{\sum |y_t|}$ for portfolio volume).
  - **Pinball Loss** $\max(q(y - \hat{y}), (q-1)(y - \hat{y}))$ for quantile forecasts.
- **Diagnostic Checks:**
  - Plot error **by fold** (to detect regime shifts) and **by horizon $h$** (to verify degradation curve from $h=1$ to $h=H$).

---

## 8. Pitfalls & Failure Modes

| Pitfall | Symptom | Root Cause | Fix |
| :--- | :--- | :--- | :--- |
| **Sorting global panel by ID** | Fold 1 trains on Store 1–80, tests on Store 81–100 (future leaks!) | `TimeSeriesSplit` splits by row index, unaware of timestamps | Sort panel by `date` first, or use custom date-cutoff generator |
| **MAPE / sMAPE on zeros** | `inf` or `200%` error dominates average | Zero demand days divide by `0` | Use **MASE**, **WAPE**, or **MAE** |
| **Pre-split scaling / imputation** | Val error artificially optimistic | `fit_transform` on entire series leaked future mean/std | Put preprocessing inside `Pipeline` |
| **Testing 1-step instead of $H$-step** | Backtest beats baseline, live 14-day forecast fails | Evaluated `X_test` with true `lag_1` instead of recursive/direct $H$-step | Simulate true $H$-step rollout inside each backtest fold |

---

## 9. Comparison with Nearest Alternatives

| Dimension | Expanding Window (`max_train_size=None`) | Sliding Window (`max_train_size=W`) | Purged / Gap TimeSeriesSplit | Random KFold (Invalid for TS) |
| :--- | :--- | :--- | :--- | :--- |
| **Training Size** | Grows each fold | Fixed width $W$ | Grows or fixed, minus `gap` | Fixed $(K-1)/K$ |
| **Best For** | Stationary / global patterns | Non-stationary / concept drift | Overlapping multi-step targets | I.i.d. tabular data **only** |
| **Leakage Risk** | Low (if sorted & piped) | Low (if sorted & piped) | **Lowest** | **Severe** (future leaks into past) |

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Why is random $K$-fold cross-validation invalid for time-series data?</summary>

- **Concise Answer:** Random $K$-fold lets future observations appear in the training set while predicting past observations, and because adjacent time points are strongly autocorrelated, the model memorizes local interpolation rather than true forecasting—producing wildly optimistic CV scores that collapse in production.
- **Go Deeper:** Even if you only have calendar features and no lags, concept drift and regime shifts mean random splits overestimate out-of-time generalization.
- **Common Trap:** Using `cross_val_score(..., cv=5)` in scikit-learn without realizing `cv=5` defaults to `KFold` (or `StratifiedKFold`), **not** `TimeSeriesSplit`!
</details>

<details>
<summary>2. [Basic] When should you choose a Sliding Window over an Expanding Window?</summary>

- **Concise Answer:** Choose a **Sliding Window** (`max_train_size=W`) when the underlying data-generating process experiences **concept drift** (e.g., pre-COVID vs post-COVID consumer behavior, changing ad-auction dynamics) so old data hurts rather than helps. Choose an **Expanding Window** when the process is stationary or you need maximum sample size for seasonal/global models.
- **Go Deeper:** You can also use an expanding window with **exponential sample weights** (`sample_weight`) so recent years count more without completely discarding older seasonal cycles.
- **Common Trap:** Making the sliding window shorter than $2m$ (two full seasonal cycles), which starves seasonal estimation.
</details>

<details>
<summary>3. [Intermediate] Why are MAPE and sMAPE dangerous in retail / demand forecasting, and what should you use instead?</summary>

- **Concise Answer:** **MAPE** divides by $y_t$, exploding to $\infty$ whenever actuals are `0` (intermittent demand) and systematically biasing models toward under-forecasting (over-forecasting is unbounded, under-forecasting is capped at 100%). **sMAPE** avoids $\infty$ (except at $0/0$) but is still asymmetric and jumps to 200% on zero actuals. Use **MASE** or **WAPE** ($\sum |y_t - \hat{y}_t| / \sum |y_t|$) instead.
- **Go Deeper:** If you optimize MSE/MAE and evaluate with MAPE, the optimal point forecast is *not* the conditional mean or median—under MAPE, the optimal prediction is skewed downward toward the $-1$-weighted median!
- **Common Trap:** Filtering out zero-sales days before computing MAPE, which silently hides the worst intermittent-demand errors.
</details>

<details>
<summary>4. [Intermediate] What is `gap` in `TimeSeriesSplit`, and when is it required?</summary>

- **Concise Answer:** `gap` skips $G$ observations between the end of the training fold and the start of the test fold. It is required whenever the target or features span a multi-step window (e.g., predicting 7-day forward return $y_{t+7} - y_t$, or financial labels using future barriers) so training targets don't overlap the test period.
- **Go Deeper:** In quantitative finance, this is known as **purged cross-validation** (López de Prado).
- **Common Trap:** Setting `gap=0` when predicting a 30-day rolling sum—the last 29 training rows share future days with the test set!
</details>

<details>
<summary>5. [Advanced] How do you use `TimeSeriesSplit` properly on a multi-series panel (e.g., 1,000 stores $\times$ 365 days)?</summary>

- **Concise Answer:** Do **not** pass a store-sorted DataFrame to `TimeSeriesSplit`, because it splits by row index rather than timestamp! Instead, either sort the stacked DataFrame strictly by `date` (if every store has the exact same dates) or generate `(train_idx, test_idx)` masks explicitly using date cutoffs (`df["date"] <= cutoff` vs `cutoff < df["date"] <= cutoff + H`).
- **Go Deeper:** Explicit date-cutoff splitting also handles unbalanced panels where some stores opened mid-year or had missing days.
- **Common Trap:** Grouping by `store_id` with `GroupKFold`—that tests cross-store generalization, not future-time forecasting!
</details>

---

## 11. Further Reading
- Hyndman, R. J., & Koehler, A. B. (2006). *Another look at measures of forecast accuracy* (MASE). International Journal of Forecasting.
- [scikit-learn `TimeSeriesSplit` Documentation](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.TimeSeriesSplit.html)

---

**Navigation:** [Prev: Lag Features & Gradient Boosting](./03-regression-with-lag-features-and-gradient-boosting.md) | [Module Index](./README.md) | [Track Index](../README.md)
