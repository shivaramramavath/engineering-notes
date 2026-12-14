# Exponential Smoothing / Holt-Winters (Model Card)

> Classical state-space forecasting family whose core inductive bias is **exponentially decaying memory**: forecasts are weighted averages of past observations where weights decay geometrically with age, decomposed into **Level ($\ell_t$)**, **Trend ($b_t$)**, and **Seasonality ($s_t$)**.

| Metadata | Value |
| :--- | :--- |
| **Category** | Time-Series / State-Space Statistical Forecasting |
| **Level** | Intermediate |
| **Prerequisites** | [`./00-naive-and-seasonal-baselines.md`](./00-naive-and-seasonal-baselines.md) |
| **Time to Read** | 15–20 minutes |
| **Status** | Complete (`statsmodels 0.16.0` marked `unverified locally` — not installed in scratch env) |
| **Library Baseline** | `statsmodels 0.16.0` (`ExponentialSmoothing` / `ETSModel`) — **unverified locally**; Python 3.14.0 |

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

- **Core Idea:** Exponential Smoothing bridges Naive ($\alpha = 1$) and Global Mean ($\alpha \to 0$) by maintaining smoothed latent states updated at each step $t$:
  - **Simple Exponential Smoothing (SES, no trend/seasonality):**
    $$\ell_t = \alpha y_t + (1 - \alpha)\ell_{t-1}, \qquad \hat{y}_{t+h \mid t} = \ell_t$$
  - **Holt's Linear Trend (with optional damping $\phi \in (0, 1]$):**
    $$\ell_t = \alpha y_t + (1 - \alpha)(\ell_{t-1} + \phi b_{t-1}), \quad b_t = \beta^*(\ell_t - \ell_{t-1}) + (1 - \beta^*)\phi b_{t-1}$$
    $$\hat{y}_{t+h \mid t} = \ell_t + \left(\phi + \phi^2 + \dots + \phi^h\right) b_t$$
  - **Holt-Winters (Triple Exponential Smoothing, period $m$):** Adds a seasonal component $s_t$ with smoothing parameter $\gamma$, either **additive** ($y_t = \ell_t + b_t + s_t$, constant seasonal amplitude) or **multiplicative** ($y_t = (\ell_t + b_t) s_t$, seasonal amplitude scales with level).
- **How It Learns (Diagram):**

```mermaid
flowchart LR
    Y[Univariate Series y_t] --> Init[Initialize Level l_0, Trend b_0, Seasonal s_0]
    Init --> Rec[Recursive State Update with alpha, beta, gamma]
    Rec --> Opt[Optimize Parameters via MLE / SSE]
    Opt --> Fore[Multi-Step Forecast y_hat_t+h]
```

- **Complexity:** Training $O(T \cdot \text{n\_iter})$ per series (fast, typically milliseconds for $T \le 10^4$); Inference $O(H)$; Memory $O(T)$.

### Hand-Worked Numeric Example (SES)

Suppose $\alpha = 0.3$, initial level $\ell_0 = 100$, and we observe $y_1 = 110, y_2 = 104$:
1. At $t = 1$:
   $$\ell_1 = 0.3(110) + 0.7(100) = 33 + 70 = 103.0$$
2. At $t = 2$:
   $$\ell_2 = 0.3(104) + 0.7(103.0) = 31.2 + 72.1 = 103.3$$
3. Multi-step forecast from $t = 2$: $\hat{y}_{2+h \mid 2} = 103.3$ for $h = 1, 2, \dots$.
Notice how $\alpha = 0.3$ smooths out the jump to $110$ rather than overreacting like Naive ($\hat{y} = 104$).

---

## 2. When to Use (and When NOT to Use)
- **Use When:**
  - You have a **univariate series** with clear level, trend, and/or single seasonality (daily/weekly/monthly).
  - Series length is short-to-medium ($T \approx 2m$ to $5{,}000$) where deep learning or GBDT lags lack data.
  - You need fast, interpretable decomposition (level + trend + seasonal) and analytical prediction intervals (`ETSModel`).
- **Avoid When:**
  - You need **exogenous features** (promotions, weather, price) or **cross-learning across thousands of SKUs** (use [Lag Features + Gradient Boosting](./03-regression-with-lag-features-and-gradient-boosting.md)).
  - Series has **multiple overlapping seasonalities** (e.g., hourly data with both daily $m=24$ and weekly $m=168$ cycles—standard Holt-Winters only supports one $m$; use TBATS, Prophet, or GBDT with calendar features).

---

## 3. Data It Needs (Inputs & Preprocessing)
> Series must be strictly positive ($y_t > 0$) if using multiplicative trend or multiplicative seasonality.

| Requirement | Detail | Toolkit Helper |
| :--- | :--- | :--- |
| **Task Type** | Univariate multi-step statistical forecasting | `statsmodels` (`unverified locally`) |
| **Feature Types** | Single regular-interval numeric series $y_t$ | `pd.Series` with `DatetimeIndex` |
| **Minimum Data Size + Reason** | $\ge 2m$ observations for seasonal Holt-Winters (needed to initialize $s_0 \dots s_{m-1}$) | — |
| **Feature Scaling** | Not required | None |
| **Native NaN Handling** | Missing values break recursive state updates; impute/interpolate gaps before fitting | `series.interpolate()` |
| **Native Categoricals** | Not supported (univariate only) | — |
| **Outlier Sensitivity** | Moderate–High: large $\alpha$ or $\gamma$ absorbs spikes into state; winsorize extreme anomalies | Clip/winsorize |
| **Class Imbalance Sensitivity** | Not applicable; intermittent zeros break multiplicative seasonality (`y_t <= 0` error) | Use additive or Croston |
| **Multicollinearity Sensitivity** | Not applicable (univariate) | — |
| **High-Dimensional Behavior** | Univariate ($d = 1$); fits one model per series | — |
| **Needs Labels** | Historical target $y_{1:T}$ only | — |
| **Toolkit Recipe Name** | Not in `ml_toolkit`; use `statsmodels.tsa.holtwinters.ExponentialSmoothing` | `unverified locally` |
| **Common Data Mistakes** | Using `seasonal="mul"` when $y_t$ contains zeros or negatives, or forgetting `damped_trend=True` on long horizons | Prefer `damped_trend=True` |

---

## 4. How to Use It (Toolkit Call)
> **Rule:** At most one 5-line call (`statsmodels 0.16.0` is **unverified locally** — not installed in the scratch environment).

1. Ensure regular frequency on `y_train` and impute any missing timestamps.
2. Choose `trend="add"` with `damped_trend=True` (prevents runaway linear extrapolation) and `seasonal="add"` or `"mul"` with `seasonal_periods=m`.
3. Fit `ExponentialSmoothing(...).fit(optimized=True)`.
4. Generate `h`-step forecasts via `.forecast(len(y_test))`.
5. Evaluate against `y_test` with `evaluate_regression`.

```python
# unverified locally (statsmodels 0.16.0 not installed in scratch env)
from statsmodels.tsa.holtwinters import ExponentialSmoothing
fit = ExponentialSmoothing(y_train, trend="add", damped_trend=True, seasonal="add", seasonal_periods=12).fit()
y_pred = fit.forecast(len(y_test))
```

---

## 5. What It Produces (Outputs & Artifacts)
- **Predictions:** `pd.Series` / `np.ndarray` of length `horizon` via `.forecast(h)` (and prediction intervals via `ETSModel.get_prediction(...).summary_frame()`).
- **Learned Artifacts:** `params` (`smoothing_level` $\alpha$, `smoothing_trend` $\beta^*$, `smoothing_seasonal` $\gamma$, `damping_trend` $\phi$), `level`, `trend`, `season`, `fittedvalues`, `aic`, `bic`.
- **Calibration / Uncertainty:** `ETSModel` provides state-space Gaussian prediction intervals that widen naturally with horizon $h$.

---

## 6. Key Hyperparameters

| Parameter | Meaning | Default (`statsmodels 0.16.0`) | Typical Range | Effect When Increased | Tune-First Priority |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `trend` | Trend component (`None`, `"add"`, `"mul"`) | `None` | `"add"` / `None` | Captures upward/downward slope | **High** |
| `damped_trend` | Dampens trend over long horizons ($\phi \in (0, 1)$) | `False` | `True` / `False` | Prevents over-optimistic linear extrapolation at large $h$ | **High** |
| `seasonal` | Seasonal component (`None`, `"add"`, `"mul"`) | `None` | `"add"` / `"mul"` | Models repeating cycle of period $m$ | **High** |
| `seasonal_periods` ($m$) | Cycle length (e.g. 7, 12, 52) | `None` (inferred from index) | `4`–`52` | Defines seasonal state length | **High** |
| `smoothing_level` ($\alpha$) | Weight on most recent observation | Optimized via MLE | `0.01`–`0.99` | Higher = reacts faster to level shifts, noisier | Auto-fit |
| `smoothing_trend` ($\beta^*$) | Weight on recent trend changes | Optimized via MLE | `0.001`–`0.5` | Higher = faster slope adaptation | Auto-fit |
| `smoothing_seasonal` ($\gamma$) | Weight on recent seasonal changes | Optimized via MLE | `0.001`–`0.5` | Higher = adapts faster to changing seasonal shape | Auto-fit |

---

## 7. Evaluation & Diagnostics
- **Primary Metrics:** Out-of-sample `MASE`, `MAE`, `RMSE` on rolling-origin `TimeSeriesSplit` folds; **AIC / AICc** for comparing additive vs multiplicative vs damped specifications.
- **Diagnostic Checks:**
  - Plot **residuals** $e_t = y_t - \hat{y}_{t \mid t-1}$ and their ACF: residuals should look like zero-mean white noise with no remaining seasonal spikes.
  - Check if `smoothing_level` $\approx 1.0$ (indicates the series is close to a random walk).

---

## 8. Pitfalls & Failure Modes

| Pitfall | Symptom | Root Cause | Fix |
| :--- | :--- | :--- | :--- |
| **Undamped trend explosion** | 12-month forecast shoots off unrealistically | `damped_trend=False` extrapolates $b_T \cdot h$ forever | Set `damped_trend=True` |
| **Multiplicative crash on zeros** | `ValueError` or `inf` forecasts | `seasonal="mul"` or `trend="mul"` divides by zero/negative $y_t$ | Use `"add"` or `log1p` transform + `"add"` |
| **Dual seasonality ignored** | Hourly forecast misses weekly weekend dip | Holt-Winters only accepts one `seasonal_periods` | Use GBDT with hour + day-of-week features or TBATS |
| **Optimizer local minima** | Poor fit on short/noisy series | Default initialization sensitive to early points | Set `initialization_method="heuristic"` or `"estimated"` |

---

## 9. Comparison with Nearest Alternatives

| Dimension | Exponential Smoothing (ETS) | ARIMA / SARIMA | Naive / Seasonal Naive | Lag-Feature GBDT |
| :--- | :--- | :--- | :--- | :--- |
| **Core Mechanism** | Exponentially weighted states | Differencing + AR/MA lags | Last value / cycle | Tree splits on lags & features |
| **Stationarity Needed?** | **No** (models trend/season directly) | Yes (via differencing $d, D$) | No | No (but struggles to extrapolate trend) |
| **Exogenous Features?** | No | Yes (SARIMAX) | No | **Yes** |
| **Multi-Series Global Fit?** | No (1 model per series) | No (1 model per series) | No | **Yes** |

---

## 10. Interview Questions

<details>
<summary>1. [Basic] What do the three components in Holt-Winters (Triple Exponential Smoothing) represent?</summary>

- **Concise Answer:** **Level** ($\ell_t$, current baseline), **Trend** ($b_t$, current slope/rate of change), and **Seasonality** ($s_t$, repeating periodic offset/multiplier of length $m$). Each has its own smoothing parameter ($\alpha, \beta^*, \gamma$) controlling how fast it adapts to new data.
- **Go Deeper:** In Hyndman's ETS taxonomy, models are labeled `(Error, Trend, Seasonal)`, e.g., `ETS(A, Ad, M)` = Additive error, Additive damped trend, Multiplicative seasonality.
- **Common Trap:** Using `seasonal="mul"` when the series has zeros or negative values.
</details>

<details>
<summary>2. [Basic] When should you choose Multiplicative over Additive seasonality?</summary>

- **Concise Answer:** Choose **Additive** when seasonal swings have roughly constant magnitude regardless of the overall level (e.g., $\pm 50$ units every December). Choose **Multiplicative** when seasonal swings grow proportionally with the level (e.g., $\pm 20\%$ every December).
- **Go Deeper:** Equivalently, taking $\log(y_t)$ turns multiplicative seasonality into additive seasonality.
- **Common Trap:** Fitting additive seasonality to exponentially growing retail sales, which under-predicts peaks and over-predicts troughs as the series grows.
</details>

<details>
<summary>3. [Intermediate] Why is `damped_trend=True` almost always recommended for multi-step forecasting?</summary>

- **Concise Answer:** An undamped linear trend assumes the recent slope $b_T$ will continue unchanged forever, which consistently over-forecasts at medium/long horizons. Damping multiplies $b_t$ by $\phi \in (0, 1)$ at each step so the trend flattens toward an asymptote $\ell_T + \frac{\phi}{1-\phi} b_T$.
- **Go Deeper:** Empirical benchmarks (M3/M4 competitions) consistently show damped trend ETS outperforms undamped Holt's method across almost all horizons.
- **Common Trap:** Setting $\phi$ too small (e.g. `< 0.8`), which kills the trend immediately after $h=2$.
</details>

<details>
<summary>4. [Intermediate] How does Simple Exponential Smoothing relate to $\text{ARIMA}(0, 1, 1)$?</summary>

- **Concise Answer:** Simple Exponential Smoothing produces the exact same point forecasts as an $\text{ARIMA}(0, 1, 1)$ model without a constant, where the MA(1) coefficient $\theta_1$ equals $\alpha - 1$.
- **Go Deeper:** Similarly, Holt's linear trend corresponds to $\text{ARIMA}(0, 2, 2)$, and damped Holt corresponds to $\text{ARIMA}(1, 1, 2)$.
- **Common Trap:** Thinking ETS and ARIMA are completely disjoint—many linear ETS models are special cases of ARIMA, while non-linear multiplicative ETS models have no ARIMA equivalent.
</details>

<details>
<summary>5. [Advanced] Why can't standard Exponential Smoothing handle exogenous variables or multiple seasonalities, and how do you work around it?</summary>

- **Concise Answer:** Classical ETS state equations only track a single univariate state vector with one seasonal period $m$. To include promotions/holidays or dual seasonalities (hourly + weekly), switch to **SARIMAX**, **TBATS** (trigonometric seasonality), or **Lag-Feature Gradient Boosting**.
- **Go Deeper:** Alternatively, fit ETS on the base series and train a residual GBDT on exogenous features—combining ETS's trend extrapolation with tree non-linearity.
- **Common Trap:** Trying to force a 24-hour + 7-day cycle into `seasonal_periods=168` in Holt-Winters, which estimates 168 separate seasonal states and severely overfits short series.
</details>

---

## 11. Further Reading
- Hyndman, R. J., & Athanasopoulos, G. (2021). *Forecasting: Principles and Practice (3rd ed.)*, Chapter 8 (Exponential smoothing).
- [statsmodels `ExponentialSmoothing` Documentation](https://www.statsmodels.org/stable/generated/statsmodels.tsa.holtwinters.ExponentialSmoothing.html)

---

**Navigation:** [Prev: Naive & Seasonal Baselines](./00-naive-and-seasonal-baselines.md) | [Module Index](./README.md) | [Next: ARIMA & SARIMA](./02-arima-and-sarima.md)
