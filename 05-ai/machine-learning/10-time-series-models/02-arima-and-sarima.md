# ARIMA & SARIMA (Model Card)

> Classical Box-Jenkins autoregressive integrated moving-average models whose core inductive bias is **linear autocorrelation after differencing**: once differenced $d$ (and seasonally $D$) times to achieve stationarity, $y'_t$ is a linear combination of past values (AR) and past forecast shocks (MA).

| Metadata | Value |
| :--- | :--- |
| **Category** | Time-Series / Autoregressive Statistical Forecasting |
| **Level** | Intermediate–Advanced |
| **Prerequisites** | [`./00-naive-and-seasonal-baselines.md`](./00-naive-and-seasonal-baselines.md), [`./01-exponential-smoothing.md`](./01-exponential-smoothing.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete (`statsmodels 0.16.0` marked `unverified locally` — not installed in scratch env) |
| **Library Baseline** | `statsmodels 0.16.0` (`ARIMA` / `SARIMAX`) — **unverified locally**; Python 3.14.0 |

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

- **Core Idea:** $\text{ARIMA}(p, d, q)$ models a univariate series via three mechanisms:
  1. **I (Integrated, order $d$):** Difference the series $d$ times ($\Delta y_t = y_t - y_{t-1}$) to remove trend and achieve **stationarity** (constant mean and variance).
  2. **AR (Autoregressive, order $p$):** Linear dependence on $p$ past differenced values: $\sum_{i=1}^p \phi_i y'_{t-i}$.
  3. **MA (Moving Average, order $q$):** Linear dependence on $q$ past white-noise forecast errors (shocks): $\sum_{j=1}^q \theta_j \epsilon_{t-j}$.
  $$\text{ARIMA}(p, d, q): \quad y'_t = c + \sum_{i=1}^p \phi_i y'_{t-i} + \sum_{j=1}^q \theta_j \epsilon_{t-j} + \epsilon_t$$
- **SARIMA $(p,d,q)(P,D,Q)_m$ & SARIMAX:** Adds seasonal differencing $D$, seasonal AR/MA terms at multiples of period $m$, and (in SARIMAX) exogenous regressors $X_t$.
- **How It Learns (Diagram):**

```mermaid
flowchart LR
    Y[Series y_t] --> Diff[Difference d and Seasonal D to Stationarity]
    Diff --> ID[Identify p,q,P,Q via ACF/PACF or AIC]
    ID --> MLE[Estimate phi and theta via MLE]
    MLE --> Fore[Recursive Multi-Step Forecast + Intervals]
```

- **Complexity:** Training $O(T \cdot (p + q + P + Q)^2)$ via Kalman filter state-space MLE (slow when $m$ is large, e.g., $m \ge 52$); Inference $O(H)$; Memory $O(T + m^2)$.

### Hand-Worked Numeric Example ($\text{AR}(1)$ with Differencing: $\text{ARIMA}(1, 1, 0)$)

Suppose $\phi_1 = 0.6$, $c = 0$, and the last 3 observed values are $y_{98} = 100, y_{99} = 105, y_{100} = 108$.
1. Compute first differences: $y'_{99} = 105 - 100 = 5$, $y'_{100} = 108 - 105 = 3$.
2. Forecast next difference $h=1$:
   $$\hat{y}'_{101} = \phi_1 y'_{100} = 0.6 \times 3 = 1.8 \implies \hat{y}_{101} = y_{100} + \hat{y}'_{101} = 108 + 1.8 = 109.8$$
3. Forecast $h=2$ recursively:
   $$\hat{y}'_{102} = \phi_1 \hat{y}'_{101} = 0.6 \times 1.8 = 1.08 \implies \hat{y}_{102} = 109.8 + 1.08 = 110.88$$
Notice how $\text{ARIMA}(1, 1, 0)$ naturally damps the recent momentum ($+5 \to +3 \to +1.8 \to +1.08$).

---

## 2. When to Use (and When NOT to Use)
- **Use When:**
  - You have a **univariate stationary (or difference-stationary) series** with clear autocorrelation structure ($T \ge 50$–$100$).
  - You need **calibrated prediction intervals** and optionally linear exogenous covariates (`SARIMAX`).
  - Seasonal period $m$ is small-to-moderate ($m \in \{4, 7, 12, 24\}$).
- **Avoid When:**
  - Seasonal period $m$ is large ($m = 52$ weekly or $m = 365$ daily)—SARIMA state-space matrices become $O(m^2)$ and extremely slow/memory-heavy (use Fourier terms + ARIMAX or [Lag Features + Gradient Boosting](./03-regression-with-lag-features-and-gradient-boosting.md)).
  - You have **thousands of related series** or strong **non-linear interactions** (use global GBDT).

---

## 3. Data It Needs (Inputs & Preprocessing)
> Check stationarity with **ADF** (Augmented Dickey-Fuller) and **KPSS** tests; stabilize growing variance with `np.log1p` or Box-Cox before differencing.

| Requirement | Detail | Toolkit Helper |
| :--- | :--- | :--- |
| **Task Type** | Univariate (or exogenous `SARIMAX`) statistical forecasting | `statsmodels` (`unverified locally`) |
| **Feature Types** | Regular-interval numeric target $y_t$ (+ optional numeric exogenous $X_t$ in `SARIMAX`) | `pd.Series` with `DatetimeIndex` |
| **Minimum Data Size + Reason** | $\ge 50$ points for non-seasonal ARIMA; $\ge 3m$ points for seasonal SARIMA | — |
| **Feature Scaling** | Variance stabilization (`log` / Box-Cox) on $y_t$ if heteroscedastic; scale `exog` $X_t$ for optimizer stability | `StandardScaler` on `exog` |
| **Native NaN Handling** | Kalman filter in `statsmodels` handles interior `NaN`s in $y_t$, but **not** in `exog` $X_t$ | Impute `exog` with `SimpleImputer` |
| **Native Categoricals** | Not supported directly; one-hot encode calendar/promo flags in `exog` | `OneHotEncoder` |
| **Outlier Sensitivity** | **High**: unmodeled level shifts or spikes distort AR/MA coefficients and inflate $\hat{\sigma}^2$; add pulse/step dummies in `exog` | Clip or add indicator dummy |
| **Class Imbalance Sensitivity** | Not applicable (continuous regression); poor for sparse intermittent count series | Croston / Poisson GLM |
| **Multicollinearity Sensitivity** | **High** in `exog` $X_t$ and between redundant $(p, q)$ orders (causes non-convergent MLE) | Keep $p, q \le 3$; drop collinear `exog` |
| **High-Dimensional Behavior** | Univariate $y_t$; high-dim `exog` slows MLE and overfits | Regularize / select `exog` |
| **Needs Labels** | Historical target $y_{1:T}$ (+ future `exog` $X_{T+1:T+H}$ if using `SARIMAX`) | — |
| **Toolkit Recipe Name** | Not in `ml_toolkit`; use `statsmodels.tsa.statespace.sarimax.SARIMAX` | `unverified locally` |
| **Common Data Mistakes** | Over-differencing ($d \ge 2$ creates artificial MA(1) unit root), or forgetting future `exog` values are required at `forecast(steps, exog=...)` | Check ADF + KPSS; never use $d > 2$ |

---

## 4. How to Use It (Toolkit Call)
> **Rule:** At most one 5-line call (`statsmodels 0.16.0` is **unverified locally** — not installed in the scratch environment).

1. Check stationarity (ADF/KPSS) and apply `log1p` if variance grows with level.
2. Select orders $(p, d, q)(P, D, Q)_m$ via ACF/PACF inspection or AIC grid search (`auto_arima`).
3. Fit `SARIMAX(y_train, order=(1,1,1), seasonal_order=(1,1,1,12)).fit(disp=False)`.
4. Generate point forecasts and 95% confidence intervals via `get_forecast(steps=len(y_test))`.
5. Evaluate with `evaluate_regression` on `TimeSeriesSplit` folds.

```python
# unverified locally (statsmodels 0.16.0 not installed in scratch env)
from statsmodels.tsa.statespace.sarimax import SARIMAX
fit = SARIMAX(y_train, order=(1, 1, 1), seasonal_order=(1, 1, 1, 12)).fit(disp=False)
y_pred = fit.forecast(steps=len(y_test))
```

---

## 5. What It Produces (Outputs & Artifacts)
- **Predictions:** Point forecasts via `.forecast(steps)` and full `PredictionResults` (mean, standard error, `conf_int()`) via `.get_forecast(steps)`.
- **Learned Artifacts:** `arparams` ($\phi$), `maparams` ($\theta$), `seasonalarparams`, `seasonalmaparams`, `resid`, `aic`, `bic`, `llf` (log-likelihood).
- **Calibration / Uncertainty:** Analytic Gaussian prediction intervals from the Kalman filter state covariance; interval width grows with horizon $h$.

---

## 6. Key Hyperparameters

| Parameter | Meaning | Default (`statsmodels 0.16.0`) | Typical Range | Effect When Increased | Tune-First Priority |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `order` $(p, d, q)$ | Non-seasonal AR, differencing, MA orders | `(1, 0, 0)` | $p,q \in [0,3]$, $d \in [0,2]$ | Higher $p, q$ captures richer autocorrelation but risks overfitting/root cancellation | **High** |
| `seasonal_order` $(P, D, Q, m)$ | Seasonal AR, diff, MA orders & period $m$ | `(0, 0, 0, 0)` | $P,Q \in [0,2]$, $D \in [0,1]$ | Captures seasonal dynamics; memory/time scales with $m^2$ | **High** |
| `trend` | Deterministic trend (`'n'`, `'c'`, `'t'`, `'ct'`) | `None` (`'n'`) | `'n'` or `'c'` | Adds drift/intercept (careful: with $d=1$, `'c'` creates a linear trend) | **Medium** |
| `enforce_stationarity` | Force AR roots inside unit circle | `True` | `True` / `False` | Guarantees non-explosive AR forecasts | **Keep `True`** |
| `enforce_invertibility` | Force MA roots inside unit circle | `True` | `True` / `False` | Guarantees unique MA representation | **Keep `True`** |

---

## 7. Evaluation & Diagnostics
- **Primary Metrics:** Out-of-sample `MASE`, `MAE`, `RMSE` on rolling-origin `TimeSeriesSplit`; **AICc / BIC** for in-sample order selection.
- **Diagnostic Checks:**
  - **Ljung-Box test** (`acorr_ljungbox(fit.resid)`): $p > 0.05$ confirms residuals have no remaining autocorrelation.
  - **ACF / PACF of residuals**: all lags within the $\pm 1.96/\sqrt{T}$ significance band.
  - Check **AR/MA root cancellation**: if $\hat{\phi}_1 \approx -\hat{\theta}_1$, you over-parameterized $(p, q)$!

---

## 8. Pitfalls & Failure Modes

| Pitfall | Symptom | Root Cause | Fix |
| :--- | :--- | :--- | :--- |
| **Over-differencing** | Residual variance *increases*; strong negative lag-1 ACF ($\approx -0.5$) | Applied $d=2$ when $d=1$ was already stationary | Use $d \le 1$ (or $d+D \le 2$); verify with ADF + KPSS |
| **Large-$m$ SARIMA freeze** | Model takes minutes or OOMs on `m=365` | State-space dimension grows with $m$ | Use **Fourier terms** ($\sin/\cos$) as `exog` in non-seasonal ARIMA, or GBDT |
| **Future `exog` leakage** | Great backtest, fails in production | Used contemporaneous features in `X_t` unknown at forecast time | Only use known-in-advance `exog` (calendar, scheduled promos) or lagged `exog` |
| **Non-convergent MLE** | `ConvergenceWarning` & wild forecasts | Collinear `exog` or redundant $(p, q)$ orders | Simplify $(p, q)$, scale `exog`, increase `maxiter` |

---

## 9. Comparison with Nearest Alternatives

| Dimension | ARIMA / SARIMA | Exponential Smoothing (ETS) | Lag-Feature GBDT | Naive / Seasonal Naive |
| :--- | :--- | :--- | :--- | :--- |
| **Core Mechanism** | Linear AR/MA on differenced $y_t$ | Exponentially weighted states | Non-linear trees on lags + features | Last value / cycle |
| **Exogenous Features?** | **Yes** (SARIMAX) | No | **Yes** (arbitrary non-linear) | No |
| **High-Frequency Seasonality ($m \ge 52$)** | Poor (slow $O(m^2)$) | Moderate | **Strong** (calendar features) | **Fast** |
| **Multi-Series Global Fit?** | No | No | **Yes** | No |

---

## 10. Interview Questions

<details>
<summary>1. [Basic] What do $p$, $d$, and $q$ mean in $\text{ARIMA}(p, d, q)$, and how do ACF/PACF help choose them?</summary>

- **Concise Answer:** $d$ is the number of non-seasonal differences needed for stationarity; $p$ is the Autoregressive order (lagged $y'$); $q$ is the Moving Average order (lagged forecast errors $\epsilon$). For a pure $\text{AR}(p)$ process, PACF cuts off sharply after lag $p$ while ACF decays geometrically; for a pure $\text{MA}(q)$ process, ACF cuts off after lag $q$ while PACF decays.
- **Go Deeper:** For mixed $\text{ARMA}(p, q)$ processes, both ACF and PACF tail off, so we rely on **AICc / BIC** grid search rather than eyeballing plots.
- **Common Trap:** Inspecting ACF/PACF on the *raw non-stationary* series instead of the *differenced* series.
</details>

<details>
<summary>2. [Basic] Why must a series be stationary before fitting ARMA, and how do you test for it?</summary>

- **Concise Answer:** ARMA assumes constant mean, constant variance, and time-invariant autocovariance; on a trending series, OLS/MLE estimates spurious correlations. Test with **ADF** (null: unit root / non-stationary; want $p < 0.05$) and **KPSS** (null: stationary; want $p > 0.05$).
- **Go Deeper:** Using *both* ADF and KPSS distinguishes trend-stationarity from difference-stationarity (unit root).
- **Common Trap:** Relying only on ADF—it has low power on short series.
</details>

<details>
<summary>3. [Intermediate] What happens if you over-difference a time series (e.g., $d=2$ when $d=1$ suffices)?</summary>

- **Concise Answer:** Over-differencing inflates the variance of the series and introduces an artificial **unit-root MA(1)** component ($\theta_1 \approx -1$), showing up as a sharp negative spike ($\approx -0.5$) at lag 1 of the ACF.
- **Go Deeper:** Over-differencing also causes prediction intervals to widen much faster than necessary at longer horizons.
- **Common Trap:** Automatically setting $d=1, D=1$ without checking whether seasonal differencing alone ($d=0, D=1$) already made the series stationary.
</details>

<details>
<summary>4. [Intermediate] How does `SARIMAX` differ from `Prophet` or `Lag-Feature GBDT` when modeling promotions and holidays?</summary>

- **Concise Answer:** `SARIMAX` models exogenous features $X_t$ **linearly** (additive effect on $y_t$ or regression with ARMA errors), whereas GBDT models **non-linear interactions** (e.g., a 20% discount boosts weekend sales 3x more than Tuesday sales).
- **Go Deeper:** In `SARIMAX`, `exog` affects the mean equation $y_t = X_t\beta + \eta_t$ where $\eta_t$ follows SARIMA—this is cleaner than putting `exog` inside an AR equation where coefficients are harder to interpret.
- **Common Trap:** Passing `exog` to `SARIMAX` during training and forgetting that you need *known future* `exog` values for all $H$ forecast steps.
</details>

<details>
<summary>5. [Advanced] Why does `SARIMA` struggle with daily ($m=365$) or hourly ($m=24, 168$) data, and what is the standard fix?</summary>

- **Concise Answer:** SARIMA's state-space representation requires a state vector of size $\ge m$, making Kalman filter updates $O(m^2$–$m^3)$ per time step—impractically slow for $m=365$. The fix is **Dynamic Harmonic Regression**: represent long/multiple seasonalities with $K$ pairs of Fourier terms ($\sin(2\pi k t / m), \cos(2\pi k t / m)$) passed as `exog` into a fast non-seasonal `ARIMA(p, d, q)`.
- **Go Deeper:** Fourier terms smoothly handle non-integer periods (like $m = 365.25$ for leap years) and multiple simultaneous seasonalities (daily + weekly + yearly).
- **Common Trap:** Trying to fit `seasonal_order=(1,1,1,365)` in `SARIMAX`, which hangs or exhausts RAM.
</details>

---

## 11. Further Reading
- Hyndman, R. J., & Athanasopoulos, G. (2021). *Forecasting: Principles and Practice (3rd ed.)*, Chapter 9 (ARIMA models).
- [statsmodels `SARIMAX` Documentation](https://www.statsmodels.org/stable/generated/statsmodels.tsa.statespace.sarimax.SARIMAX.html)

---

**Navigation:** [Prev: Exponential Smoothing](./01-exponential-smoothing.md) | [Module Index](./README.md) | [Next: Lag Features & Gradient Boosting](./03-regression-with-lag-features-and-gradient-boosting.md)
