# Quantile Regression (`quantile_regressor`) (Model Card)

> Linear model trained with pinball (check) loss to predict conditional quantiles (e.g., median $q=0.50$, or $q=0.10 / 0.90$ for asymmetric prediction intervals) without assuming Gaussian errors.

| Metadata | Value |
| :--- | :--- |
| **Category** | Supervised (Regression) |
| **Level** | Intermediate |
| **Prerequisites** | [Linear Regression](./00-linear-regression.md), [Confidence & Prediction Intervals](../13-postprocessing-toolkit/05-confidence-and-prediction-intervals.md) |
| **Time to Read** | 15–20 minutes |
| **Status** | Complete (verified in `E:\Learning\ML-scratch`) |
| **Library Baseline** | `scikit-learn 1.9.1` (`QuantileRegressor`), Python `3.14.0` |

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
- **Core Idea:** OLS estimates the conditional **mean** $\mathbb{E}[y \mid \mathbf{x}]$. Quantile Regression estimates the conditional **$q$-th quantile** $Q_q(y \mid \mathbf{x})$ (default `quantile=0.5`, the conditional **median**) by minimizing the asymmetric **pinball loss** plus an $L_1$ penalty via linear programming (`solver='highs'`):
  $$\min_{\mathbf{w}, b} \frac{1}{n} \sum_{i=1}^{n} \rho_q\big(y_i - (\mathbf{w}^\top \mathbf{x}_i + b)\big) + \alpha \|\mathbf{w}\|_1$$
  where $\rho_q(u) = \max\big(q \cdot u,\; (q - 1) \cdot u\big)$ for residual $u = y - \hat{y}$. When $q = 0.5$, $\rho_{0.5}(u) = 0.5 |u|$ (Least Absolute Deviations / MAE).
- **How It Learns (Diagram):**

```mermaid
flowchart LR
    X["Standardized Features X"] --> LP["Linear Program (Pinball Loss + L1 Penalty)"]
    LP --> Q10["q=0.10 Model (Lower Bound)"]
    LP --> Q50["q=0.50 Model (Median)"]
    LP --> Q90["q=0.90 Model (Upper Bound)"]
```

- **Complexity:** Linear programming (`HiGHS` simplex/interior-point) scales roughly $O(n^{1.5\text{–}2} p)$ for dense tabular data; slower than OLS/Ridge for $n > 50\text{k}$. Inference is $O(p)$.

---

## 2. When to Use (and When NOT to Use)
- **Use When:**
  - You need **heteroscedastic prediction intervals** (e.g., train $q=0.10$ and $q=0.90$ models for an 80% interval whose width adapts with $\mathbf{x}$).
  - Under-prediction and over-prediction have **asymmetric costs** (e.g., inventory stockouts cost $9\times$ more than overstocking $\implies q = 0.90$).
  - Data has **heavy target outliers** and you want a robust median fit ($q = 0.50$).
- **Avoid When:**
  - You only need the conditional mean on clean data (use [Ridge](./01-ridge-lasso-elasticnet.md) — much faster).
  - Dataset is very large ($n > 50\text{k}$) or strongly non-linear — use `hist_gbr(loss='quantile', quantile=...)` or `lgbm_regressor(objective='quantile', alpha=...)` instead.

---

## 3. Data It Needs (Inputs & Preprocessing)
> Preprocessing pipelines live in [`02-preprocessing-toolkit`](../02-preprocessing-toolkit/14-which-model-needs-which-preprocessing.md) — do not duplicate boilerplate here.

| Requirement | Detail | Toolkit Helper |
| :--- | :--- | :--- |
| **Task Type** | Continuous / quantile regression ($y \in \mathbb{R}$) | `evaluate_regression` |
| **Feature Types** | Numeric (or one-hot encoded categoricals) | `ColumnRoles` |
| **Minimum Data Size + Reason** | Needs enough samples in tails for extreme quantiles ($q=0.05$ or $0.95$ needs $n \ge 200+$) | `split_train_val_test` |
| **Feature Scaling** | **Required** — `alpha \|\|w\|\|_1` penalty depends on feature scale | `numeric_scaled` |
| **Native Missing Values (`NaN`)** | Not supported — must impute before fitting | `SimpleImputer` (in recipe) |
| **Native Categoricals** | Not supported — must one-hot encode | `categorical_onehot` |
| **Outlier Sensitivity** | **Very Low** for $y$ outliers (linear pinball loss); **Moderate** for leverage points in $x$ | [Outliers](../02-preprocessing-toolkit/04-outliers.md) |
| **Class Imbalance Sensitivity** | N/A for classes; extreme quantiles ($q=0.99$) have high variance when tail samples are rare | — |
| **Multicollinearity Sensitivity** | **Moderate** ($L_1$ penalty selects arbitrarily among correlated features) | — |
| **High-Dimensional Behavior ($p \gg n$)** | $L_1$ penalty keeps solution sparse, though LP solver slows down for large $p$ | `alpha` |
| **Needs Labels** | Yes (`y` continuous array) | — |
| **Toolkit Recipe Name** | `numeric_scaled` or `categorical_onehot` | `build_preprocessor` |
| **Common Data Mistakes** | Leaving default `alpha=1.0` (which uses $L_1$ penalty on average pinball loss and can shrink all `coef_` to zero on scaled targets!), forgetting quantile crossing | [Common Mistakes](../02-preprocessing-toolkit/15-common-preprocessing-mistakes.md) |

---

## 4. How to Use It (Toolkit Call)

1. Define `ColumnRoles` and split into train/val/test sets.
2. Build `"numeric_scaled"` (or `"categorical_onehot"`).
3. Pass `"quantile_regressor"` with desired `quantile` (e.g., `0.5`) and a **small** `alpha` (e.g., `0.01`, since default `alpha=1.0` can over-regularize!) to `build_training_pipeline`.
4. Evaluate with `evaluate_regression` (and `mean_pinball_loss` for the chosen quantile).

```python
from ml_toolkit import build_preprocessor, build_training_pipeline, evaluate_regression
prep = build_preprocessor("numeric_scaled", roles)
pipe = build_training_pipeline(prep, "quantile_regressor", quantile=0.5, alpha=0.01).fit(X_train, y_train)
metrics = evaluate_regression(y_test, pipe.predict(X_test))
```

**Observed Output (scratch-verified on `load_diabetes`, $n=442, p=10$, 70/15/15 split, `seed=42`, `quantile=0.5, alpha=0.01`):**

| Metric | Value |
| :--- | :---: |
| Test RMSE | `55.37` |
| Test MAE | `43.69` |
| Test $R^2$ | `0.439` |

---

## 5. What It Produces (Outputs & Artifacts)
- **Predictions:** Continuous 1D array `y_pred` of shape `(n_samples,)` estimating the $q$-th conditional quantile.
- **Fitted Attributes:**
  - `coef_`, `intercept_`: weights for the quantile hyperplane (sparse when `alpha > 0`).
  - `n_iter_`: solver iterations.
- **Post-Processing:** Combine `q=0.10` and `q=0.90` predictions into prediction intervals (clip/sort if crossing occurs, or calibrate with Conformalized Quantile Regression in [`05-confidence-and-prediction-intervals.md`](../13-postprocessing-toolkit/05-confidence-and-prediction-intervals.md)).

---

## 6. Key Hyperparameters
> Defaults verified against `E:\Learning\ML-scratch\registry_params.json` (`scikit-learn 1.9.1`).

| Parameter | Meaning | Default | Typical Range | Effect When Increased | Tune-First Priority |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `quantile` ($q$) | Target quantile to estimate | `0.5` | `0.05` to `0.95` | Shifts prediction upward toward upper tail | **Task-defined** |
| `alpha` | $L_1$ regularization strength | `1.0` | `0.0` to `0.5` | Higher = sparser `coef_`; `alpha=1.0` often collapses weights to 0! | **High** |
| `fit_intercept` | Whether to fit bias $b$ | `True` | `True` / `False` | Forces hyperplane through origin if `False` | Low |
| `solver` | Linear programming solver | `'highs'` | `'highs'`, `'highs-ds'`, `'highs-ipm'` | `'highs-ipm'` (interior point) can be faster on larger dense matrices | Low |

---

## 7. Evaluation & Diagnostics
- **Primary Metrics:** Pinball loss (`mean_pinball_loss(y_true, y_pred, alpha=q)`), empirical coverage rate (`np.mean(y_test <= y_pred_q)` should be close to `q`), and MAE for $q=0.5$.
- **Diagnostic Checks:**
  - **Coverage check:** For a well-calibrated $q=0.90$ model, ~90% of held-out test targets should fall below $\hat{y}_{0.90}$.
  - **Quantile crossing check:** Verify $\hat{y}_{0.10} \le \hat{y}_{0.50} \le \hat{y}_{0.90}$ across test samples.

### Hand-Worked Numeric Example (Pinball Loss)
Suppose $q = 0.80$ (we penalize under-prediction $4\times$ more than over-prediction) and true $y = 100$.
1. **Case A (Under-prediction, $\hat{y} = 90$):** Residual $u = y - \hat{y} = +10 > 0$.
   $$\rho_{0.8}(10) = 0.8 \times 10 = 8.0$$
2. **Case B (Over-prediction, $\hat{y} = 110$):** Residual $u = y - \hat{y} = -10 < 0$.
   $$\rho_{0.8}(-10) = (0.8 - 1) \times (-10) = (-0.2)(-10) = 2.0$$
3. Under-predicting by 10 costs `8.0`, while over-predicting by 10 costs `2.0` — pushing $\hat{y}$ to the 80th percentile!

---

## 8. Pitfalls & Failure Modes

| Pitfall | Symptom | Root Cause | Fix |
| :--- | :--- | :--- | :--- |
| **All Coefficients Collapse to Zero** | Model predicts constant sample quantile for all inputs | Default `alpha=1.0` is too large for average pinball loss when `y` is small/moderate | Set `alpha=0.0` or tune `alpha` in `[1e-4, 0.1]` |
| **Quantile Crossing** | $\hat{y}_{0.10} > \hat{y}_{0.90}$ for some test points | Separate linear fits for $q=0.1$ and $q=0.9$ can intersect | Sort `[q_low, q_high]` per row or use Conformalized Quantile Regression |
| **Slow Fit on Large $n$** | LP solver takes minutes for $n > 100\text{k}$ | Linear program size scales with $n$ | Switch to `hist_gbr(loss='quantile', quantile=q)` |
| **Poor Coverage at Extreme Tails** | `q=0.99` model misses actual 99th percentile on test | Too few tail samples in training set | Conformalize intervals on a calibration split |

---

## 9. Comparison with Nearest Alternatives

| Dimension | `quantile_regressor` | `hist_gbr` (`loss='quantile'`) | Conformal Residual Interval |
| :--- | :--- | :--- | :--- |
| **Functional Form** | Linear | Non-linear trees | Wraps *any* point regressor |
| **Heteroscedastic Widths** | Yes (width varies with $\mathbf{x}$) | Yes (width varies with $\mathbf{x}$) | Constant width (unless normalized) |
| **Exact Finite-Sample Coverage** | Asymptotic only | Asymptotic only | **Guaranteed** ($1 - \alpha$ under exchangeability) |
| **Speed on $n > 100\text{k}$** | Slow | Fast | Fast |

---

## 10. Interview Questions

<details>
<summary>1. [Basic] What does Quantile Regression estimate at q=0.5, and how does it differ from OLS?</summary>

- **Concise Answer:** At $q=0.5$, Quantile Regression minimizes MAE ($\frac{1}{2}|y - \hat{y}|$) and estimates the conditional **median**, whereas OLS minimizes MSE and estimates the conditional **mean**. On skewed or outlier-heavy targets, the median is far more robust.
- **Go Deeper:** For symmetric conditional distributions (like Gaussian errors), the conditional mean and conditional median coincide.
- **Common Trap:** Using `QuantileRegressor` with default `alpha=1.0` and thinking quantile regression "ignores features" when `alpha=1.0` simply regularized all weights to zero.
</details>

<details>
<summary>2. [Basic] How do you build an 80% prediction interval using Quantile Regression?</summary>

- **Concise Answer:** Train two models: one with `quantile=0.10` (lower bound) and one with `quantile=0.90` (upper bound). The interval $[\hat{y}_{0.10}, \hat{y}_{0.90}]$ targets 80% conditional coverage.
- **Go Deeper:** Unlike homoscedastic OLS intervals ($\hat{y} \pm 1.28 \hat{\sigma}$), quantile regression intervals naturally widen in high-noise regions of feature space.
- **Common Trap:** Using `quantile=0.20` and `quantile=0.80` for an 80% interval — that only covers $80\% - 20\% = 60\%$!
</details>

<details>
<summary>3. [Intermediate] What is quantile crossing and why does it happen?</summary>

- **Concise Answer:** Quantile crossing occurs when $\hat{Q}_{q_1}(\mathbf{x}) > \hat{Q}_{q_2}(\mathbf{x})$ for $q_1 < q_2$ (e.g., the 10th percentile prediction exceeds the 90th percentile). It happens because each quantile model is fit independently without non-crossing constraints.
- **Go Deeper:** In practice, sorting predictions (`np.sort`) or applying Conformalized Quantile Regression (CQR) fixes crossing and restores coverage guarantees.
- **Common Trap:** Assuming linear quantile lines cannot cross — two non-parallel lines in $\mathbb{R}^p$ always intersect somewhere unless constrained to share slopes.
</details>

<details>
<summary>4. [Intermediate] Why is pinball loss used in supply-chain demand forecasting?</summary>

- **Concise Answer:** Because over-stocking (holding cost $h$) and under-stocking (lost sale/backorder cost $b$) have asymmetric costs. By the Newsvendor formula, the optimal order quantity is the $q = \frac{b}{b + h}$ quantile of demand!
- **Go Deeper:** If a stockout costs $\$9$ and holding costs $\$1$, you train with $q = \frac{9}{9+1} = 0.90$.
- **Common Trap:** Forecasting the *mean* demand with RMSE and ordering the mean — that guarantees stockouts 50% of the time for symmetric demand.
</details>

<details>
<summary>5. [Advanced] How does Conformalized Quantile Regression (CQR) improve over raw Quantile Regression?</summary>

- **Concise Answer:** Raw quantile regression has no finite-sample coverage guarantee (test coverage might be 72% instead of 80%). CQR computes conformity scores $E_i = \max(\hat{q}_{\text{lo}}(x_i) - y_i,\; y_i - \hat{q}_{\text{hi}}(x_i))$ on a calibration set and shifts both bounds by the $(1-\alpha)$ quantile of $E_i$, guaranteeing exact distribution-free coverage.
- **Go Deeper:** CQR combines the adaptive width of quantile regression with the finite-sample guarantee of conformal prediction.
- **Common Trap:** Computing conformity scores on the training set instead of a held-out calibration split (which underestimates interval width).
</details>

---

## 11. Further Reading
- [scikit-learn QuantileRegressor Documentation](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.QuantileRegressor.html)
- [scikit-learn Quantile Regression Example](https://scikit-learn.org/stable/auto_examples/linear_model/plot_quantile_regression.html)

---

**Navigation:** [Prev: Generalised Linear Models](./08-generalised-linear-models.md) | [Module Index](./README.md) | [Next: Gaussian Process Regression](./10-gaussian-process-regression-overview.md)
