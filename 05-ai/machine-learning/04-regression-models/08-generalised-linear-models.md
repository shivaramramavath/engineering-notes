# Generalised Linear Models (`poisson_glm`) (Model Card)

> Linear models extended via a link function and exponential-family deviance loss (e.g., Poisson log-link for non-negative counts and rates), guaranteeing valid target ranges and proper mean-variance scaling.

| Metadata | Value |
| :--- | :--- |
| **Category** | Supervised (Regression / GLM) |
| **Level** | Intermediate |
| **Prerequisites** | [Linear Regression](./00-linear-regression.md), [Ridge, Lasso & ElasticNet](./01-ridge-lasso-elasticnet.md) |
| **Time to Read** | 20 minutes |
| **Status** | Complete (`poisson_glm` verified in `E:\Learning\ML-scratch`; `statsmodels 0.16.0` unverified locally — not installed in scratch env) |
| **Library Baseline** | `scikit-learn 1.9.1` (`PoissonRegressor`), Python `3.14.0` |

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
- **Core Idea:** Standard OLS assumes $y \mid \mathbf{x}$ is Gaussian with constant variance and can predict negative numbers. A Generalised Linear Model (GLM) keeps a linear predictor $\eta = \mathbf{w}^\top \mathbf{x} + b$, maps it through an invertible **link function** $g(\mathbb{E}[y \mid \mathbf{x}]) = \eta$, and minimizes the distribution's **unit deviance** + $L_2$ penalty:
  - **Poisson GLM (`poisson_glm`):** Uses the **log link**, so $\hat{y} = \exp(\mathbf{w}^\top \mathbf{x} + b) > 0$, assuming $\text{Var}(y \mid \mathbf{x}) = \mathbb{E}[y \mid \mathbf{x}]$. It minimizes Poisson deviance:
    $$\min_{\mathbf{w}, b} \frac{1}{n}\sum_{i=1}^n 2\left(y_i \log\frac{y_i}{\hat{y}_i} - (y_i - \hat{y}_i)\right) + \alpha \|\mathbf{w}\|_2^2$$
  - Siblings in `scikit-learn`: `GammaRegressor` ($y > 0$, right-skewed, $\text{Var} \propto \mu^2$) and `TweedieRegressor` (zero-inflated insurance claims, $p \in (1, 2)$).
  - For classical statistical inference ($p$-values, confidence intervals, dispersion tests), `statsmodels 0.16.0` (`sm.GLM`) is standard *(unverified (not installed in local scratch env))*.
- **How It Learns (Diagram):**

```mermaid
flowchart LR
    X["Standardized Features X"] --> ETA["Linear Predictor eta = Xw + b"]
    ETA --> LINK["Inverse Link exp(eta)"]
    LINK --> Y["Strictly Positive Prediction y_hat > 0"]
```

- **Complexity:** Training $O(k_{\text{iter}} \cdot n p)$ via L-BFGS (typically 15–50 iterations); Inference $O(p)$.

---

## 2. When to Use (and When NOT to Use)
- **Use When:**
  - Target $y$ represents **non-negative counts** ($0, 1, 2, \dots$) or event rates (clicks, claims, arrivals, defects) where negative predictions are nonsensical.
  - Variance grows with the mean ($\text{Var}(y) \propto \mu$), e.g., busy days have larger swings than quiet days.
  - You want multiplicative feature effects: increasing $x_j$ by 1 unit multiplies $\hat{y}$ by $e^{w_j}$.
- **Avoid When:**
  - Target $y$ can be negative (Poisson/Gamma require $y \ge 0$ / $y > 0$ respectively).
  - Data has severe **overdispersion** ($\text{Var}(y) \gg \mu$) or **excess zeros** (zero-inflated counts) — consider Negative Binomial or Tweedie (`power` $\in (1, 2)$) or [Gradient Boosting (`loss='poisson'`)](./06-gradient-boosting-regressors.md).
  - Relationships between $\log(\mathbb{E}[y])$ and $\mathbf{x}$ are strongly non-linear.

---

## 3. Data It Needs (Inputs & Preprocessing)
> Preprocessing pipelines live in [`02-preprocessing-toolkit`](../02-preprocessing-toolkit/14-which-model-needs-which-preprocessing.md) — do not duplicate boilerplate here.

| Requirement | Detail | Toolkit Helper |
| :--- | :--- | :--- |
| **Task Type** | Non-negative count / rate regression ($y \ge 0$) | `evaluate_regression` |
| **Feature Types** | Numeric (or one-hot encoded categoricals) | `ColumnRoles` |
| **Minimum Data Size + Reason** | $n \ge 10 p$ recommended; $L_2$ penalty `alpha` stabilizes smaller samples | `split_train_val_test` |
| **Feature Scaling** | **Required** — L-BFGS convergence and `alpha \|\|w\|\|^2` penalty depend on feature scale | `numeric_scaled` |
| **Native Missing Values (`NaN`)** | Not supported — must impute before fitting | `SimpleImputer` (in recipe) |
| **Native Categoricals** | Not supported — must one-hot encode | `categorical_onehot` |
| **Outlier Sensitivity** | **Moderate** — Poisson deviance grows slower than squared error for large $y$, though extreme $\mathbf{x}$ can explode $\exp(\mathbf{w}^\top \mathbf{x})$ | [Outliers](../02-preprocessing-toolkit/04-outliers.md) |
| **Class Imbalance Sensitivity** | N/A for classes; handles many zeros naturally as long as $y \ge 0$ | — |
| **Multicollinearity Sensitivity** | **Low–Moderate** (built-in `alpha=1.0` $L_2$ penalty stabilizes weights) | — |
| **High-Dimensional Behavior ($p \gg n$)** | Stable with `alpha > 0`; L-BFGS handles moderate $p$ cleanly | `alpha` |
| **Needs Labels** | Yes ($y \ge 0$ array; raises `ValueError` if any $y_i < 0$) | — |
| **Toolkit Recipe Name** | `numeric_scaled` or `categorical_onehot` | `build_preprocessor` |
| **Common Data Mistakes** | Passing negative $y$ values, forgetting `StandardScaler` (causes $\exp(\eta)$ overflow), forgetting `sample_weight` for exposure/duration in rate modeling | [Common Mistakes](../02-preprocessing-toolkit/15-common-preprocessing-mistakes.md) |

---

## 4. How to Use It (Toolkit Call)

1. Verify all training targets satisfy $y \ge 0$.
2. Build `"numeric_scaled"` (or `"categorical_onehot"` for mixed data) so $\exp(\mathbf{w}^\top\mathbf{x})$ stays numerically well-behaved.
3. Pass `"poisson_glm"` to `build_training_pipeline`, tuning `alpha` ($L_2$ penalty).
4. Evaluate with `evaluate_regression` (and `mean_poisson_deviance` when comparing count models).

```python
from ml_toolkit import build_preprocessor, build_training_pipeline, evaluate_regression
prep = build_preprocessor("numeric_scaled", roles)
pipe = build_training_pipeline(prep, "poisson_glm", alpha=1.0).fit(X_train, y_train)
metrics = evaluate_regression(y_test, pipe.predict(X_test))
```

**Observed Output (scratch-verified on `load_diabetes`, $n=442, p=10$, 70/15/15 split, `seed=42`, `alpha=1.0`):**

| Metric | Value |
| :--- | :---: |
| Test RMSE | `55.02` |
| Test MAE | `43.53` |
| Test $R^2$ | `0.446` |

*(Note: `load_diabetes` target is strictly positive $[25, 346]$ with right-skew, so `poisson_glm` actually beats OLS `linear_regression` ($R^2 = 0.422$) on this dataset!)*

---

## 5. What It Produces (Outputs & Artifacts)
- **Predictions:** Strictly positive 1D array `y_pred` of shape `(n_samples,)` ($\hat{y} > 0$).
- **Fitted Attributes:**
  - `coef_`, `intercept_`: weights in log-mean space ($\log \hat{y} = \mathbf{w}^\top \mathbf{x} + b$).
  - `n_iter_`: number of L-BFGS iterations used.
- **Post-Processing:** No inverse-log transform is needed because `PoissonRegressor.predict()` already applies $\exp(\cdot)$! Wrap residuals with [`conformal_residual_interval`](../13-postprocessing-toolkit/05-confidence-and-prediction-intervals.md) if intervals are needed.

---

## 6. Key Hyperparameters
> Defaults verified against `E:\Learning\ML-scratch\registry_params.json` (`scikit-learn 1.9.1`).

| Parameter | Meaning | Default | Typical Range | Effect When Increased | Tune-First Priority |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `alpha` | $L_2$ regularization strength | `1.0` | `1e-3` to `100.0` | Shrinks coefficients toward 0; predictions move toward $\bar{y}$ | **High** |
| `max_iter` | Max L-BFGS iterations | `100` | `100` to `1000` | Allows convergence on ill-conditioned data | Medium |
| `tol` | Gradient convergence tolerance | `0.0001` | `1e-6` to `1e-3` | Faster, less exact convergence | Low |
| `fit_intercept` | Whether to fit bias $b$ | `True` | `True` / `False` | Forces $\hat{y} = 1$ at $\mathbf{x}=\mathbf{0}$ if `False` | Low |
| `solver` | Optimization algorithm | `'lbfgs'` | `'lbfgs'` or `'newton-cholesky'` | `'newton-cholesky'` can be faster when $n \gg p$ and $p \lesssim 1000$ | Low |

---

## 7. Evaluation & Diagnostics
- **Primary Metrics:** Mean Poisson Deviance (`mean_poisson_deviance`), RMSE, MAE ([`00-metrics-by-task.md`](../14-evaluation-toolkit/00-metrics-by-task.md)).
- **Diagnostic Checks:**
  - **Overdispersion check:** Compute $\hat{\phi} = \frac{\text{Pearson } \chi^2}{n - p}$. If $\hat{\phi} \gg 1$, data is overdispersed (variance exceeds mean); point predictions are still consistent, but parametric standard errors are too narrow.

### Hand-Worked Numeric Example
Suppose a fitted Poisson GLM has $b = 1.0$ and $w_1 = 0.5$ on feature $x_1$.
1. At $x_1 = 0$: $\eta = 1.0 + 0.5(0) = 1.0 \implies \hat{y} = e^{1.0} \approx 2.718$.
2. At $x_1 = 2$: $\eta = 1.0 + 0.5(2) = 2.0 \implies \hat{y} = e^{2.0} \approx 7.389$.
3. **Multiplicative interpretation:** Each $+1$ unit in $x_1$ multiplies the predicted count by $e^{0.5} \approx 1.649$ (+64.9%).
4. **Poisson deviance check:** If true $y = 3$ at $x_1 = 0$ ($\hat{y} = 2.718$), the sample deviance is:
   $$d = 2\left(3 \ln\frac{3}{2.718} - (3 - 2.718)\right) = 2(3(0.0987) - 0.282) \approx 0.028$$

---

## 8. Pitfalls & Failure Modes

| Pitfall | Symptom | Root Cause | Fix |
| :--- | :--- | :--- | :--- |
| **Negative Target Values** | `ValueError: Some value(s) of y are out of the valid range` | Poisson deviance requires $y \ge 0$ | Filter/fix negative $y$ or use OLS/Ridge |
| **Exponential Overflow** | `ConvergenceWarning` or huge test predictions | Unscaled features cause large $\eta = \mathbf{w}^\top \mathbf{x}$ inside $\exp(\eta)$ | Always use `numeric_scaled` and tune `alpha` |
| **Missing Exposure / Offset** | Predicting total accidents without accounting for exposure time | Rates depend on exposure $t_i$ ($\log \mu_i = \log t_i + \mathbf{x}_i^\top \mathbf{w}$) | Model rate $y_i / t_i$ with `sample_weight=t_i` in `PoissonRegressor` |
| **Severe Overdispersion** | Poor interval coverage or noisy fit | $\text{Var}(y) \gg \mathbb{E}[y]$ violates Poisson assumption | Use `TweedieRegressor(power=1.5)` or `hist_gbr(loss='poisson')` |

---

## 9. Comparison with Nearest Alternatives

| Dimension | `poisson_glm` | OLS on $\log(y + 1)$ | `hist_gbr` (`loss='poisson'`) |
| :--- | :--- | :--- | :--- |
| **Handles Exact Zeros ($y=0$)** | Yes (natively) | Requires $+1$ hack ($\log(y+1)$ biases mean!) | Yes (natively) |
| **Unbiased Mean on Original Scale** | Yes ($\mathbb{E}[y]$ directly) | No ($\exp(\mathbb{E}[\log y]) \neq \mathbb{E}[y]$ by Jensen's inequality) | Yes |
| **Non-linear Effects** | Linear in log-space only | Linear in log-space only | Full non-linear trees |
| **Interpretability** | High (multiplicative $e^{w_j}$) | Moderate | Moderate (SHAP) |

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Why use Poisson GLM instead of OLS on log(y + 1) for count data?</summary>

- **Concise Answer:** First, $\log(y+1)$ requires an arbitrary $+1$ offset for zeros. Second, by Jensen's inequality, $\exp(\mathbb{E}[\log y]) < \mathbb{E}[y]$, so exponentiating OLS predictions systematically under-predicts the mean. Poisson GLM models $\log(\mathbb{E}[y])$ directly and handles $y=0$ cleanly.
- **Go Deeper:** Poisson GLM also weights observations according to $\text{Var}(y) = \mu$, whereas OLS assumes constant variance in log-space.
- **Common Trap:** Exponentiating `log1p`-model predictions without a smearing correction and wondering why total predicted revenue/counts are 15% too low.
</details>

<details>
<summary>2. [Basic] What are the three components of any Generalised Linear Model (GLM)?</summary>

- **Concise Answer:** (1) Random component (exponential-family distribution of $y \mid \mathbf{x}$, e.g., Gaussian, Poisson, Binomial, Gamma), (2) Systematic component (linear predictor $\eta = \mathbf{w}^\top \mathbf{x} + b$), and (3) Link function $g(\mu) = \eta$ connecting the mean $\mu$ to $\eta$.
- **Go Deeper:** Logistic regression is also a GLM (Bernoulli distribution + logit link)!
- **Common Trap:** Confusing a GLM with a General Linear Model (which is multivariate OLS).
</details>

<details>
<summary>3. [Intermediate] How do you model count rates (e.g., claims per year of exposure) in scikit-learn's PoissonRegressor?</summary>

- **Concise Answer:** Fit on the rate $y_{\text{rate}} = \text{count} / \text{exposure}$ and pass `sample_weight=exposure` to `.fit()`. Mathematically, this is identical to using $\log(\text{exposure})$ as an offset in `statsmodels`.
- **Go Deeper:** Checking this equivalence is a classic actuarial/insurance modeling interview question.
- **Common Trap:** Including `exposure` as a regular feature instead of a `sample_weight`/offset — a linear feature estimates an arbitrary power of exposure rather than proportional scaling.
</details>

<details>
<summary>4. [Intermediate] What is overdispersion, and how do you handle it?</summary>

- **Concise Answer:** Overdispersion occurs when $\text{Var}(y \mid \mathbf{x}) > \mathbb{E}[y \mid \mathbf{x}]$, violating Poisson's equivariance assumption. You can handle it with Quasi-Poisson, Negative Binomial GLM (`statsmodels`), or Tweedie GLM (`power` $\in (1, 2)$).
- **Go Deeper:** Even with overdispersion, Poisson GLM point estimates remain consistent if the log-mean specification is correct, though deviance-based uncertainty is underestimated.
- **Common Trap:** Thinking `PoissonRegressor` can only be used on integer counts — it works for any non-negative continuous target whose variance scales linearly with its mean.
</details>

<details>
<summary>5. [Advanced] Why does PoissonRegressor use L2 regularization by default (alpha=1.0)?</summary>

- **Concise Answer:** Because the exponential inverse-link $\exp(\mathbf{w}^\top\mathbf{x})$ can cause weights to diverge to $\pm\infty$ on sparse/separable count patterns (e.g., a category with zero observed events), `alpha=1.0` keeps weights finite and L-BFGS well-conditioned.
- **Go Deeper:** Notice that `alpha=0.0` recovers the unpenalized MLE (like `statsmodels.GLM` default), which is useful when you want pure unregularized inference on well-conditioned data.
- **Common Trap:** Leaving `alpha=1.0` without tuning when $n$ is very large or features are unstandardized.
</details>

---

## 11. Further Reading
- [scikit-learn PoissonRegressor Documentation](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.PoissonRegressor.html)
- [scikit-learn Generalized Linear Models User Guide](https://scikit-learn.org/stable/modules/linear_model.html#generalized-linear-models)

---

**Navigation:** [Prev: Support Vector Regression (SVR)](./07-svr.md) | [Module Index](./README.md) | [Next: Quantile Regression](./09-quantile-regression.md)
