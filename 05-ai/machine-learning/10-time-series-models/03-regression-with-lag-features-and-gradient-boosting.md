# Regression with Lag Features & Gradient Boosting (Model Card)

> Global tabular forecasting whose core inductive bias is **autoregressive feature engineering + axis-aligned tree ensembles**: a time series is converted into supervised `(lags, rolling stats, calendar, exogenous)` rows and modeled with `hist_gbr` or `lgbm_regressor`.

| Metadata | Value |
| :--- | :--- |
| **Category** | Time-Series / Global Tabular ML Forecasting |
| **Level** | Intermediate |
| **Prerequisites** | [`../02-preprocessing-toolkit/14-which-model-needs-which-preprocessing.md`](../02-preprocessing-toolkit/14-which-model-needs-which-preprocessing.md), [`../03-model-registry/00-the-model-zoo-registry-and-defaults.md`](../03-model-registry/00-the-model-zoo-registry-and-defaults.md), [`../04-regression-models/06-gradient-boosting-regressors.md`](../04-regression-models/06-gradient-boosting-regressors.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete (scratch-verified with `make_lag_features`, `hist_gbr`, `lgbm_regressor`) |
| **Library Baseline** | scikit-learn 1.9.1 (`HistGradientBoostingRegressor`), LightGBM 4.7.0 (`LGBMRegressor`), Python 3.14.0 |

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

- **Core Idea:** Instead of fitting a separate linear statistical model per series, lag-feature regression reframes forecasting as standard tabular supervised learning:
  $$y_t = f\big(y_{t-1}, y_{t-2}, \dots, y_{t-k},\ \text{rolling\_mean}(y)_{t-1},\ \text{calendar}(t),\ X_t^{\text{exog}}\big) + \epsilon_t$$
  - **Direct vs. Recursive Multi-Step:**
    - **Recursive:** Train one 1-step model $\hat{y}_{t+1} = f(y_t, y_{t-1}, \dots)$ and feed $\hat{y}_{t+1}$ back as `lag_1` to predict $\hat{y}_{t+2}$ (compounds errors over long horizons).
    - **Direct:** Train $H$ separate models (or a horizon-conditioned model with `horizon` as a feature) using only lags $\ge h$ that are actually known at forecast origin $T$.
- **How It Learns (Diagram):**

```mermaid
flowchart LR
    S[Raw Series + Exog] --> Lag[make_lag_features + Calendar/Rolling]
    Lag --> Split[Chronological Train/Test Split]
    Split --> GBDT[hist_gbr / lgbm_regressor]
    GBDT --> Fore[1-Step or Multi-Step Forecast]
```

- **Complexity:** Feature creation $O(T \cdot |\text{lags}|)$; Training $O(n_{\text{trees}} \cdot n_{\text{bins}} \cdot d \cdot T)$ (scales effortlessly to millions of rows across thousands of SKUs); Inference $O(n_{\text{trees}} \cdot \text{depth})$ per row.

### Hand-Worked Numeric Example

Suppose daily sales are `[10, 12, 15, 14, 18]` ($t=1 \dots 5$). Calling `make_lag_features(s, lags=(1, 2))` drops the first 2 rows (which have `NaN` lags) and produces:

| Row ($t$) | Target `y` ($y_t$) | `lag_1` ($y_{t-1}$) | `lag_2` ($y_{t-2}$) |
| :---: | :---: | :---: | :---: |
| $t = 3$ | `15` | `12` | `10` |
| $t = 4$ | `14` | `15` | `12` |
| $t = 5$ | `18` | `14` | `15` |

To forecast $t = 6$ (recursive 1-step), construct the feature row `[lag_1=18, lag_2=14]`. If the trained GBDT predicts $\hat{y}_6 = 17.5$, then for $t = 7$ the recursive feature row becomes `[lag_1=17.5, lag_2=18]`.

---

## 2. When to Use (and When NOT to Use)
- **Use When:**
  - You have **many related time series** (e.g., 10,000 retail SKUs) and want a **single global model** that pools cross-series patterns.
  - You have **rich exogenous & calendar features** (promotions, prices, weather, holidays, day-of-week) with non-linear interactions.
  - You have **multiple seasonalities** (hour-of-day + day-of-week + month-of-year) easily represented as calendar columns.
- **Avoid When:**
  - The series has a **strong unbounded upward/downward trend** outside the training range—decision trees **cannot extrapolate** beyond $\max(y_{\text{train}})$! (Fix: detrend/difference $y_t$ first, or predict $\Delta y_t = y_t - y_{t-1}$).
  - You have a tiny single univariate series ($T < 100$) with no exogenous features (use [Exponential Smoothing](./01-exponential-smoothing.md) or [ARIMA](./02-arima-and-sarima.md)).

---

## 3. Data It Needs (Inputs & Preprocessing)
> Use `make_lag_features(series, lags=...)` and `DatetimeFeatureExtractor` / `timeseries_lags` from `ml_toolkit.preprocess`.

| Requirement | Detail | Toolkit Helper |
| :--- | :--- | :--- |
| **Task Type** | Tabular regression on lagged/calendar features | `get_model("hist_gbr")` / `get_model("lgbm_regressor")` |
| **Feature Types** | Lagged targets (`lag_1`, `lag_7`), rolling stats (shifted by $\ge 1$!), calendar features, exogenous $X_t$, series ID | `make_lag_features`, `DatetimeFeatureExtractor` |
| **Minimum Data Size + Reason** | $\ge 100$–$500$ rows (or $\ge 1{,}000$ across pooled series) so tree histograms don't overfit | — |
| **Feature Scaling** | Not required for GBDTs | `build_preprocessor("timeseries_lags")` |
| **Native NaN Handling** | Supported natively by `hist_gbr` and `lgbm_regressor` (useful for early lags if not dropped) | Native missing-value split routing |
| **Native Categoricals** | Supported natively (`categorical_features="from_dtype"` in `hist_gbr`; `category` dtype in LightGBM) | `categorical_ordinal` / `category` dtype |
| **Outlier Sensitivity** | Low–Moderate for features; **High** for target spikes under MSE (`loss="squared_error"`)—consider `loss="absolute_error"` or `quantile` | `loss="absolute_error"` |
| **Class Imbalance Sensitivity** | Not applicable; for zero-inflated intermittent demand, use `tweedie` or `poisson` objective in LightGBM | `objective="tweedie"` |
| **Multicollinearity Sensitivity** | Low for predictions; adjacent lags (`lag_1`, `lag_2`) share feature importance | — |
| **High-Dimensional Behavior** | **Strong**; handles hundreds of lags, rolling windows, and SKU embeddings efficiently | `colsample_bytree` |
| **Needs Labels** | Yes: chronological target $y_t$ | — |
| **Toolkit Recipe Name** | `timeseries_lags` + `hist_gbr` / `lgbm_regressor` | `make_lag_features` + `get_model` |
| **Common Data Mistakes** | **Target leakage** in rolling features (`y.rolling(7).mean()` instead of `y.shift(1).rolling(7).mean()`), or random `train_test_split` | Always `shift(1)` before rolling; chronological split |

---

## 4. How to Use It (Toolkit Call)
> **Rule:** At most one 5-line call. Verified in `E:\Learning\ML-scratch` using `make_lag_features`, `get_model`, and `evaluate_regression`.

1. Sort series chronologically and call `make_lag_features(s, lags=(1, 2, 3, 12))` (plus shifted rolling/calendar features if available).
2. Split chronologically (`iloc[:-20]` train, `iloc[-20:]` test — never shuffle!).
3. Instantiate `get_model("hist_gbr", max_iter=100, random_state=42)` or `get_model("lgbm_regressor", n_estimators=100, verbose=-1, random_state=42)`.
4. Fit on `(X_tr, y_tr)` and predict on `X_te`.
5. Score with `evaluate_regression(y_te, y_pred)`.

```python
from ml_toolkit import make_lag_features, get_model, evaluate_regression
df = make_lag_features(s, lags=(1, 2, 3, 12))
X_tr, X_te, y_tr, y_te = df.drop(columns=["y"]).iloc[:-20], df.drop(columns=["y"]).iloc[-20:], df["y"].iloc[:-20], df["y"].iloc[-20:]
m = get_model("hist_gbr", max_iter=100, random_state=42).fit(X_tr, y_tr)
print(evaluate_regression(y_te.to_numpy(), m.predict(X_te)))
```

**Observed Output (scratch-verified on synthetic seasonal+trend series, `n=120`, last 20 held out):**
```text
hist_gbr: {'rmse': 1.6489, 'mae': 1.336, 'r2': 0.3445}
lgbm_regressor: {'rmse': 1.7575, 'mae': 1.3918, 'r2': 0.2554}
```

---

## 5. What It Produces (Outputs & Artifacts)
- **Predictions:** Continuous 1D `np.ndarray` of shape `(n_samples,)` (or quantile forecasts if `loss="quantile"` in `hist_gbr` / `objective="quantile"` in `lgbm_regressor`).
- **Learned Artifacts:** Fitted tree ensemble (`_predictors` / `booster_`), feature importances (`feature_importances_` in LightGBM), and bin thresholds.
- **Calibration / Uncertainty:** Point predictions only by default; obtain **prediction intervals** by training two quantile models (`quantile=0.1` and `quantile=0.9`) or using Conformal Prediction on chronological calibration residuals.

---

## 6. Key Hyperparameters

| Parameter | Meaning | Default (`hist_gbr` / `lgbm_regressor`) | Typical Range | Effect When Increased | Tune-First Priority |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `learning_rate` | Shrinkage step per boosting iteration | `0.1` | `0.01`–`0.1` | Faster fit, higher overfitting risk if `n_estimators` is fixed | **High** |
| `max_iter` / `n_estimators` | Number of boosting trees | `100` | `100`–`2000` | Lower bias, higher variance (pair with early stopping) | **High** |
| `max_leaf_nodes` / `num_leaves` | Max leaves per tree | `31` | `15`–`127` | Captures deeper lag/calendar interactions | **High** |
| `min_samples_leaf` / `min_child_samples` | Minimum samples in a leaf | `20` | `10`–`100` | Stronger regularization against noisy spikes | **Medium** |
| `loss` / `objective` | Loss function (`squared_error`, `absolute_error`, `quantile`, `tweedie`) | `'squared_error'` / `None` | Domain-dependent | `absolute_error` / `tweedie` handles outliers & zero-inflated counts | **High** |
| `l2_regularization` / `reg_lambda` | L2 penalty on leaf weights | `0.0` | `0.0`–`10.0` | Smooths leaf predictions | **Medium** |

---

## 7. Evaluation & Diagnostics
- **Primary Metrics:** `MASE`, `MAE`, `RMSE` (or Pinball Loss for quantile forecasts) across `TimeSeriesSplit` folds ([`./04-forecast-evaluation-and-backtesting.md`](./04-forecast-evaluation-and-backtesting.md)).
- **Diagnostic Checks:**
  - Compare **1-step** vs. **recursive $H$-step** error: if error explodes with $h$, switch to direct multi-horizon models or detrend the target.
  - Plot **predicted vs. actual** on the test tail: if predictions hit a flat ceiling on a growing series, trees are failing to extrapolate the trend!

---

## 8. Pitfalls & Failure Modes

| Pitfall | Symptom | Root Cause | Fix |
| :--- | :--- | :--- | :--- |
| **Tree extrapolation ceiling** | Forecasts flatten at $\max(y_{\text{train}})$ on growing series | Decision trees output bounded leaf averages | Detrend target ($\Delta y_t = y_t - y_{t-1}$ or $y_t - \text{rolling\_mean}$) |
| **Rolling-window target leakage** | Near-zero train/val error, terrible live accuracy | Computed `y.rolling(7).mean()` including $y_t$ itself | Always shift first: `y.shift(1).rolling(7).mean()` |
| **Recursive error compounding** | $h=1$ is accurate, $h=14$ drifts wildly | Predicted $\hat{y}_{t+1}$ fed back as `lag_1` accumulates bias | Train **direct** models per horizon or include only lags $\ge H$ |
| **Random KFold CV** | Val RMSE 3x lower than production RMSE | Adjacent correlated days leak into both train and val | Always use `get_cv_splitter("timeseries")` |

---

## 9. Comparison with Nearest Alternatives

| Dimension | Lag-Feature GBDT | Exponential Smoothing (ETS) | ARIMA / SARIMA | Naive / Seasonal Naive |
| :--- | :--- | :--- | :--- | :--- |
| **Trend Extrapolation** | **Poor** (must detrend target) | **Strong** (native damped trend) | **Strong** (native differencing) | Drift / None |
| **Exogenous & Calendar Features** | **Strong** (arbitrary non-linear) | None | Linear (`SARIMAX`) | None |
| **Multi-Series Global Model** | **Yes** (single model for $10^4$ SKUs) | No | No | No |
| **Training Speed on Large Data** | **Fast** (histogram binning) | Slow ($O(\text{series})$ loops) | Very slow for large $m$ | **Instant** |

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Why can't a Gradient Boosted Decision Tree extrapolate a linear upward trend?</summary>

- **Concise Answer:** Tree leaves partition the feature space into hyper-rectangles and predict the **average** target value of training samples in each leaf. Therefore, a GBDT can never predict outside $[\min(y_{\text{train}}), \max(y_{\text{train}})]$.
- **Go Deeper:** On a growing series, as `lag_1` exceeds all training values, it falls into the rightmost leaf and outputs a flat constant. Fix this by predicting differences ($y_t - y_{t-1}$), ratios ($y_t / y_{t-1}$), or residuals from a linear/ETS trend model.
- **Common Trap:** Adding `year` or `timestamp` as a tree feature expecting it to extrapolate—trees split on `year <= 2025` and predict flat constants for 2026+.
</details>

<details>
<summary>2. [Basic] What is the #1 leakage bug when engineering rolling features for time-series regression?</summary>

- **Concise Answer:** Computing `df["y"].rolling(7).mean()` without `.shift(1)` first—that includes the current target $y_t$ inside its own input feature!
- **Go Deeper:** Even with `.shift(1)`, if you are forecasting $h=7$ days ahead recursively or directly, `y.shift(1)` is unavailable at forecast origin $T$ for $T+7$ unless you use recursive predictions or `shift(7)`.
- **Common Trap:** Using `StandardScaler().fit_transform(full_df)` before chronological splitting, which leaks future mean/variance into training.
</details>

<details>
<summary>3. [Intermediate] Compare Direct vs. Recursive multi-step forecasting with GBDTs.</summary>

- **Concise Answer:** **Recursive** trains one 1-step model and feeds predictions back as lags for $h=2 \dots H$ (fast, shares one model, but errors compound). **Direct** trains $H$ separate models $f_h$ using only features available at origin $T$ (no error compounding, but $H\times$ training cost and forecasts across $h$ may be jagged).
- **Go Deeper:** A popular middle ground is **Direct-Recursive (DirRec)** or a single global model conditioned on `horizon` $h$ with horizon-safe lags.
- **Common Trap:** Using `lag_1` in a single model and evaluating it on `X_test` where `lag_1` contains *actual* $y_{t-1}$ from the test set—that only measures 1-step-ahead accuracy, not $H$-step-ahead accuracy!
</details>

<details>
<summary>4. [Intermediate] How does a "Global" LightGBM model beat 10,000 individual ARIMA models in retail forecasting?</summary>

- **Concise Answer:** Individual ARIMA models see only one short/noisy SKU history (often sparse or intermittent). A global LightGBM trained on all 10,000 SKUs stacked together learns shared cross-series patterns (holiday spikes, price elasticity, day-of-week curves) with orders of magnitude more data.
- **Go Deeper:** Scale-normalize each SKU (e.g., divide by historical mean or include `sku_mean` as a feature) so LightGBM can share patterns across high-volume and low-volume items.
- **Common Trap:** Stacking raw unnormalized sales across SKUs ranging from 1 unit/week to 10,000 units/week without scale features or Tweedie/Poisson loss.
</details>

<details>
<summary>5. [Advanced] How do you produce calibrated prediction intervals (P10, P50, P90) from a lag-feature GBDT?</summary>

- **Concise Answer:** Train separate GBDT models with **pinball (quantile) loss** for `alpha = 0.1, 0.5, 0.9`, or apply **Conformal Prediction** (e.g., EnbPI / chronological residual quantiles) on a held-out calibration window to guarantee finite-sample coverage.
- **Go Deeper:** Quantile GBDTs can suffer from *quantile crossing* ($\hat{q}_{0.1} > \hat{q}_{0.5}$); fix by sorting quantiles post-hoc or using LightGBM/postprocessing calibration.
- **Common Trap:** Assuming `± 1.96 * RMSE` from 1-step residuals is valid for $h=14$—forecast uncertainty widens with horizon $h$.
</details>

---

## 11. Further Reading
- [scikit-learn `HistGradientBoostingRegressor` Documentation](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.HistGradientBoostingRegressor.html)
- [LightGBM Documentation](https://lightgbm.readthedocs.io/en/stable/)
- Januschowski, T., et al. (2020). *Criteria for classifying forecasting methods* (Global vs Local models).

---

**Navigation:** [Prev: ARIMA & SARIMA](./02-arima-and-sarima.md) | [Module Index](./README.md) | [Next: Forecast Evaluation & Backtesting](./04-forecast-evaluation-and-backtesting.md)
