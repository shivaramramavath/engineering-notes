# Naive & Seasonal Baselines (Model Card)

> Zero-training benchmark forecasters whose core inductive bias is **persistence**: future values repeat the most recent observation (Naive), the most recent seasonal cycle (Seasonal Naive), or extrapolate the average historical slope (Drift).

| Metadata | Value |
| :--- | :--- |
| **Category** | Time-Series / Forecasting Baselines |
| **Level** | Beginner |
| **Prerequisites** | [`../14-evaluation-toolkit/00-metrics-by-task.md`](../14-evaluation-toolkit/00-metrics-by-task.md) |
| **Time to Read** | 10–15 minutes |
| **Status** | Complete (pure NumPy/pandas + `evaluate_regression` verified) |
| **Library Baseline** | NumPy 2.4.6 / pandas 3.0.3 / scikit-learn 1.9.1 (`DummyRegressor`), Python 3.14.0 |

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

- **Core Idea:** Before fitting any complex statistical or ML forecaster, you must establish the persistence floor:
  - **Naive (Random Walk):** $\hat{y}_{T+h \mid T} = y_T$ for all horizons $h = 1, 2, \dots, H$. Optimal under a pure random walk ($y_t = y_{t-1} + \epsilon_t$).
  - **Seasonal Naive (sNaive with period $m$):** $\hat{y}_{T+h \mid T} = y_{T + h - m \cdot \lceil h/m \rceil}$ (repeats the value from the same season last cycle, e.g., same day last week $m=7$, same month last year $m=12$).
  - **Drift:** Extrapolates the line between the first and last training points:
    $$\hat{y}_{T+h \mid T} = y_T + h \cdot \frac{y_T - y_1}{T - 1}$$
  - **Mean Baseline:** $\hat{y}_{T+h \mid T} = \bar{y}_{1:T}$ (only appropriate for stationary white noise with no trend/seasonality).
- **How It Learns (Diagram):**

```mermaid
flowchart LR
    Y[Sorted History y_1..y_T] --> Choice{Baseline Type}
    Choice -->|Naive| N[Repeat y_T]
    Choice -->|Seasonal Naive m| S[Repeat y_T+h-m]
    Choice -->|Drift| D[y_T + h * avg_slope]
```

- **Complexity:** Training $O(1)$ (no optimization); Inference $O(H)$ for horizon $H$; Memory $O(m)$ (only the last seasonal cycle is needed).

### Hand-Worked Numeric Example

Suppose weekly sales for the last 4 weeks ($m=2$ biweekly cycle for illustration) are:
$$y_1 = 100, \quad y_2 = 140, \quad y_3 = 110, \quad y_4 = 150 \quad (T = 4)$$
Forecast $h = 1$ ($t=5$) and $h = 2$ ($t=6$):
1. **Naive:** $\hat{y}_5 = y_4 = 150$, $\hat{y}_6 = y_4 = 150$.
2. **Seasonal Naive ($m=2$):** $\hat{y}_5 = y_{5-2} = y_3 = 110$, $\hat{y}_6 = y_{6-2} = y_4 = 150$.
3. **Drift:** Average slope $= \frac{y_4 - y_1}{4 - 1} = \frac{150 - 100}{3} = 16.67$.
   $$\hat{y}_5 = 150 + 1(16.67) = 166.67, \qquad \hat{y}_6 = 150 + 2(16.67) = 183.33$$
If the series has strong biweekly oscillation ($100 \to 140 \to 110 \to 150$), Seasonal Naive ($110, 150$) immediately beats both Naive and Drift!

---

## 2. When to Use (and When NOT to Use)
- **Use When:**
  - **Always as your first benchmark**—any ML/ARIMA model that cannot beat Seasonal Naive (i.e., $\text{MASE} \ge 1.0$) is adding complexity without value.
  - The series is a true random walk (e.g., short-horizon financial prices, exchange rates) where no predictable pattern exists.
  - You have cold-start or ultra-short series ($T < 2m$) where parameterized models overfit.
- **Avoid When:**
  - You have strong combined trend + seasonality (Seasonal Naive misses the trend; use [Exponential Smoothing](./01-exponential-smoothing.md)).
  - Promotions, holidays, or price changes drive sharp demand spikes (use [Lag Features + Gradient Boosting](./03-regression-with-lag-features-and-gradient-boosting.md)).

---

## 3. Data It Needs (Inputs & Preprocessing)
> Time-series must be sorted chronologically with a regular frequency (`D`, `W`, `M`, `H`) before indexing lags.

| Requirement | Detail | Toolkit Helper |
| :--- | :--- | :--- |
| **Task Type** | Univariate multi-step forecasting baseline | `evaluate_regression` |
| **Feature Types** | Single chronological target series $y_t$ (equally spaced timestamps) | `pd.Series` |
| **Minimum Data Size + Reason** | $\ge 1$ point for Naive; $\ge m$ points for Seasonal Naive of period $m$ | — |
| **Feature Scaling** | Not required | None |
| **Native NaN Handling** | Missing last value $y_T$ or $y_{T-m+h}$ breaks lookup; forward-fill or interpolate gaps first | `series.ffill()` |
| **Native Categoricals** | Not used | — |
| **Outlier Sensitivity** | **High** if $y_T$ (or $y_1$ in Drift) is a one-off spike—the spike is propagated to every future step | Winsorize / smooth anomalies |
| **Class Imbalance Sensitivity** | Not applicable (regression/forecasting); for intermittent zeros (spare parts), Naive predicts `0` often | Croston's method for intermittent demand |
| **Multicollinearity Sensitivity** | Not applicable | — |
| **High-Dimensional Behavior** | Univariate ($d = 1$) | — |
| **Needs Labels** | Historical target values $y_{1:T}$ only | — |
| **Toolkit Recipe Name** | Not in `model_zoo`; compute directly via `y.iloc[-1]` / `y.iloc[-m:]` and score with `evaluate_regression` | `evaluate_regression` |
| **Common Data Mistakes** | Unsorted timestamps, missing calendar gaps (e.g., weekends skipped so `shift(7)` is 9 days ago), or evaluating on shuffled splits | Reindex to complete `date_range` |

---

## 4. How to Use It (Toolkit Call)
> **Rule:** At most one 5-line call. Computes Seasonal Naive (`m=12`) and evaluates against `y_test` with `ml_toolkit.evaluate_regression`.

1. Sort the series chronologically and reindex to a complete regular frequency.
2. Split into `y_train` and `y_test` (horizon `h = len(y_test)`).
3. Repeat the last seasonal cycle `y_train.iloc[-m:]` across the horizon `h`.
4. Score with `evaluate_regression(y_test, y_pred)`.
5. Use this MAE as the denominator for **MASE** ([`./04-forecast-evaluation-and-backtesting.md`](./04-forecast-evaluation-and-backtesting.md)).

```python
import numpy as np
from ml_toolkit import evaluate_regression
m = 12
y_pred = np.resize(y_train.iloc[-m:].to_numpy(), len(y_test))
print(evaluate_regression(y_test.to_numpy(), y_pred))
```

---

## 5. What It Produces (Outputs & Artifacts)
- **Predictions:** 1D `np.ndarray` of shape `(horizon,)` containing point forecasts $\hat{y}_{T+1}, \dots, \hat{y}_{T+H}$.
- **Learned Artifacts:** None (or the last $m$ historical values).
- **Calibration / Uncertainty:** Analytic prediction intervals exist for Naive ($\hat{y}_{T+h} \pm z \hat{\sigma}\sqrt{h}$) and Seasonal Naive ($\pm z \hat{\sigma}\sqrt{\lfloor (h-1)/m \rfloor + 1}$), growing with $\sqrt{h}$.

---

## 6. Key Hyperparameters

| Parameter | Meaning | Default | Typical Range | Effect When Increased | Tune-First Priority |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `season_length` ($m$) | Number of steps per seasonal cycle | `1` (Naive) | `7` (daily-weekly), `12` (monthly), `24` (hourly), `52` (weekly) | Matches longer periodicity; requires $\ge m$ history | **High** (domain-fixed) |
| `horizon` ($H$) | Number of future steps to forecast | `1` | `1`–`m` | Uncertainty grows as $\sqrt{h}$ | **Domain-fixed** |

---

## 7. Evaluation & Diagnostics
- **Primary Metrics:** `MAE`, `RMSE`, and **MASE** (Mean Absolute Scaled Error, which literally divides your complex model's MAE by the in-sample Seasonal Naive MAE).
- **Diagnostic Checks:**
  - Inspect residuals $e_t = y_t - \hat{y}_t$: if residuals still show trend or autocorrelation, upgrade to [Exponential Smoothing](./01-exponential-smoothing.md) or [ARIMA/SARIMA](./02-arima-and-sarima.md).

---

## 8. Pitfalls & Failure Modes

| Pitfall | Symptom | Root Cause | Fix |
| :--- | :--- | :--- | :--- |
| **Calendar gap shift** | `shift(7)` aligns Monday with Wednesday | Missing weekend/holiday rows in DataFrame | Reindex to full `pd.date_range` before shifting |
| **One-off spike propagation** | Entire next month's forecast is 2x too high | $y_T$ or $y_{T-m}$ was a Black Friday / outage outlier | Use median of last $k$ cycles or clean outliers first |
| **Moving holidays** | Easter / Lunar New Year shifts week year-over-year | Fixed integer lag $m=52$ or $m=365$ misses floating dates | Use calendar features + GBDT ([`03-regression-with-lag-features-and-gradient-boosting.md`](./03-regression-with-lag-features-and-gradient-boosting.md)) |
| **Skipping baseline entirely** | Complex deep/GBDT model deployed despite losing to `y_{t-1}` | Only evaluated $R^2$ on shuffled rows | Always log Naive & Seasonal Naive on the exact same `TimeSeriesSplit` folds |

---

## 9. Comparison with Nearest Alternatives

| Dimension | Naive / Seasonal Naive | Drift | Exponential Smoothing (ETS) | Lag-Feature GBDT |
| :--- | :--- | :--- | :--- | :--- |
| **Parameters Learned** | **0** | **1** (global slope) | 2–15+ (level, trend, seasonal) | Hundreds of trees |
| **Captures Trend + Seasonality?** | No (one or the other) | Linear trend only | **Yes** (Holt-Winters) | **Yes** |
| **Exogenous Features?** | No | No | No (ETS) / Limited | **Yes** |
| **Speed & Simplicity** | **Instant** | **Instant** | Fast | Moderate |

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Why is Seasonal Naive mandatory in every forecasting benchmark?</summary>

- **Concise Answer:** It is zero-cost, leak-free, and surprisingly hard to beat on noisy or strongly seasonal series. If a complex ML model cannot beat Seasonal Naive on out-of-sample MAE/RMSE, the ML model is overfitting or mis-specified.
- **Go Deeper:** Seasonal Naive's in-sample MAE is the exact denominator of **MASE** (Mean Absolute Scaled Error), so $\text{MASE} < 1$ directly means "beats Seasonal Naive."
- **Common Trap:** Using `DummyRegressor(strategy="mean")` as the baseline on a trending or seasonal time series—the global mean is artificially terrible, making any lag model look falsely impressive.
</details>

<details>
<summary>2. [Basic] What is the difference between Naive and Drift forecasting?</summary>

- **Concise Answer:** Naive forecasts a flat line $\hat{y}_{T+h} = y_T$ for all horizons $h$, whereas Drift extrapolates the average historical slope $\frac{y_T - y_1}{T - 1}$ linearly into the future.
- **Go Deeper:** Drift is equivalent to an $\text{ARIMA}(0, 1, 0)$ with a constant (random walk with drift).
- **Common Trap:** Using Drift when $y_1$ or $y_T$ is a temporary outlier, which tilts the entire long-term slope.
</details>

<details>
<summary>3. [Intermediate] How does the prediction interval width of a Naive forecast scale with horizon $h$?</summary>

- **Concise Answer:** Under a random walk $y_t = y_{t-1} + \epsilon_t$ with i.i.d. $\epsilon_t \sim (0, \sigma^2)$, the $h$-step error is the sum of $h$ independent shocks, so its variance is $h\sigma^2$ and its standard deviation (and interval width) grows as $\sqrt{h}$.
- **Go Deeper:** For Seasonal Naive with period $m$, the error variance grows in steps as $(\lfloor (h-1)/m \rfloor + 1)\sigma^2$.
- **Common Trap:** Reporting constant-width confidence intervals across all horizons $h=1 \dots H$.
</details>

<details>
<summary>4. [Intermediate] Why does `R^2` often look deceptively high (> 0.95) on a Naive forecast of a trending series?</summary>

- **Concise Answer:** $R^2$ compares squared error against predicting the **global mean** $\bar{y}$. On a trending series, $\bar{y}$ is far away from $y_t$, so even a lagged Naive forecast $y_{t-1}$ achieves $R^2 > 0.95$ despite having zero predictive skill beyond persistence.
- **Go Deeper:** Always evaluate forecasting models using **MASE** or **skill score** ($1 - \text{MSE}_{\text{model}} / \text{MSE}_{\text{naive}}$) rather than raw $R^2$.
- **Common Trap:** Celebrating $R^2 = 0.98$ on stock prices or daily revenue when `y_{t-1}` gets $R^2 = 0.985$.
</details>

<details>
<summary>5. [Advanced] When is Seasonal Naive actually optimal in a theoretical sense?</summary>

- **Concise Answer:** Seasonal Naive is the minimum-MSE forecast when the true data-generating process is a seasonal random walk $y_t = y_{t-m} + \epsilon_t$ with zero-mean i.i.d. innovations $\epsilon_t$.
- **Go Deeper:** In practice, many retail and electricity series are close to seasonal random walks with slight level drift, which is why damped Holt-Winters or `SeasonalNaive + recent_level_adjustment` is so competitive.
- **Common Trap:** Assuming deep learning automatically beats Seasonal Naive on short univariate series (e.g., $T < 200$)—it usually overfits.
</details>

---

## 11. Further Reading
- Hyndman, R. J., & Athanasopoulos, G. (2021). *Forecasting: Principles and Practice (3rd ed.)*, Chapter 5.2 (Some simple forecasting methods).

---

**Navigation:** [Prev: Module Index](./README.md) | [Module Index](./README.md) | [Next: Exponential Smoothing](./01-exponential-smoothing.md)
