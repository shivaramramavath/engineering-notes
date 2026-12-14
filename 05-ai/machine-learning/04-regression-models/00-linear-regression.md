# Linear Regression (Model Card)

> Ordinary Least Squares (OLS) linear model that predicts a continuous target as a weighted sum of input features by minimizing squared residuals.

| Metadata | Value |
| :--- | :--- |
| **Category** | Supervised (Regression) |
| **Level** | Beginner |
| **Prerequisites** | [Preprocessing Toolkit](../02-preprocessing-toolkit/README.md), [Model Registry](../03-model-registry/00-the-model-zoo-registry-and-defaults.md) |
| **Time to Read** | 15–20 minutes |
| **Status** | Complete (verified in `E:\Learning\ML-scratch`) |
| **Library Baseline** | `scikit-learn 1.9.1` (`LinearRegression`), Python `3.14.0` |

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
- **Core Idea:** Linear Regression fits a hyperplane $\hat{y} = \mathbf{w}^\top \mathbf{x} + b$ by choosing weights $\mathbf{w}$ and bias $b$ that minimize the Residual Sum of Squares (RSS):
  $$\min_{\mathbf{w}, b} \sum_{i=1}^{n} \left(y_i - (\mathbf{w}^\top \mathbf{x}_i + b)\right)^2$$
  In `scikit-learn`, `LinearRegression` solves this via LAPACK SVD (`scipy.linalg.lstsq`) rather than explicitly inverting $\mathbf{X}^\top\mathbf{X}$, which handles rank-deficient matrices without blowing up.
- **How It Learns (Diagram):**

```mermaid
flowchart LR
    X["Scaled / Encoded Features X"] --> SVD["SVD / Least-Squares Solver"]
    SVD --> W["Fitted Weights coef_ & intercept_"]
    W --> Y["Point Prediction y_hat = Xw + b"]
```

- **Complexity:** Training $O(n p^2)$ for $n \ge p$ via SVD (or $O(n^2 p)$ if $p > n$); Inference $O(p)$ per sample; Memory $O(p)$ for weights (plus $O(np)$ during fit).

---

## 2. When to Use (and When NOT to Use)
- **Use When:**
  - You need a fast, interpretable baseline before trying tree ensembles or neural networks.
  - The relationship between features and target is approximately additive and linear (or made linear via feature engineering).
  - You want exact coefficient signs and magnitudes (on standardized features) to explain feature impact.
- **Avoid When:**
  - Features are strongly collinear and unregularized weights explode (use [Ridge / Lasso / ElasticNet](./01-ridge-lasso-elasticnet.md)).
  - The target has strong non-linear curves or high-order feature interactions you have not engineered (use [Polynomial Regression](./02-polynomial-regression.md) or [Gradient Boosting](./06-gradient-boosting-regressors.md)).
  - Extreme outliers dominate the squared error loss (consider [SVR](./07-svr.md) or [Quantile Regression](./09-quantile-regression.md)).

---

## 3. Data It Needs (Inputs & Preprocessing)
> Preprocessing pipelines live in [`02-preprocessing-toolkit`](../02-preprocessing-toolkit/14-which-model-needs-which-preprocessing.md) — do not duplicate boilerplate here.

| Requirement | Detail | Toolkit Helper |
| :--- | :--- | :--- |
| **Task Type** | Continuous regression ($y \in \mathbb{R}$) | `evaluate_regression` |
| **Feature Types** | Numeric (or one-hot encoded categoricals) | `ColumnRoles` |
| **Minimum Data Size + Reason** | $n \ge 10 p$ recommended; $n < p$ makes OLS underdetermined (infinite solutions) | `split_train_val_test` |
| **Feature Scaling** | Not required for predictions, but **required** to compare `coef_` magnitudes across features | `numeric_scaled` |
| **Native Missing Values (`NaN`)** | Not supported — must impute before fitting | `SimpleImputer` (in recipe) |
| **Native Categoricals** | Not supported — must one-hot encode (avoid ordinal encoding for nominal categories) | `categorical_onehot` |
| **Outlier Sensitivity** | **High** — squared residuals amplify large errors quadratically | [Outliers](../02-preprocessing-toolkit/04-outliers.md) |
| **Class Imbalance Sensitivity** | N/A for classes; sensitive to heavy-tailed or skewed target $y$ (consider log-transform) | [Inverse Transforms](../13-postprocessing-toolkit/01-inverse-transforms.md) |
| **Multicollinearity Sensitivity** | **High** — correlated features cause unstable, high-variance `coef_` estimates | Use [Ridge](./01-ridge-lasso-elasticnet.md) |
| **High-Dimensional Behavior ($p \gg n$)** | Unstable / zero training error with poor generalization; SVD picks minimum-norm solution | Use `ridge` or `lasso` |
| **Needs Labels** | Yes (`y` continuous array) | — |
| **Toolkit Recipe Name** | `numeric_scaled` (numeric-only) or `categorical_onehot` (mixed) | `build_preprocessor` |
| **Common Data Mistakes** | Leaving `NaN`s, ordinal-encoding nominal strings, forgetting `drop` or collinearity checks | [Common Mistakes](../02-preprocessing-toolkit/15-common-preprocessing-mistakes.md) |

---

## 4. How to Use It (Toolkit Call)

1. Define `ColumnRoles` separating numeric and categorical columns ([`00-config-and-project-conventions.md`](../02-preprocessing-toolkit/00-config-and-project-conventions.md)).
2. Split data into train/validation/test sets before any fitting ([`02-splitting-strategies.md`](../02-preprocessing-toolkit/02-splitting-strategies.md)).
3. Build the preprocessing pipeline using `build_preprocessor("numeric_scaled", roles)` (or `"categorical_onehot"` if categoricals exist).
4. Wrap the preprocessor and `"linear_regression"` with `build_training_pipeline`, fit on training data, and evaluate with `evaluate_regression`.

```python
from ml_toolkit import build_preprocessor, build_training_pipeline, evaluate_regression
prep = build_preprocessor("numeric_scaled", roles)
pipe = build_training_pipeline(prep, "linear_regression").fit(X_train, y_train)
metrics = evaluate_regression(y_test, pipe.predict(X_test))
```

**Observed Output (scratch-verified on `load_diabetes`, $n=442, p=10$, 70/15/15 split, `seed=42`):**

| Metric | Value |
| :--- | :---: |
| Test RMSE | `56.17` |
| Test MAE | `44.50` |
| Test $R^2$ | `0.422` |

---

## 5. What It Produces (Outputs & Artifacts)
- **Predictions:** Continuous 1D array `y_pred` of shape `(n_samples,)`. Predictions are unbounded in $(-\infty, +\infty)$ — if your target must be strictly positive (e.g., prices, counts), use a log-target + [`inverse_log_transform`](../13-postprocessing-toolkit/01-inverse-transforms.md) or [Poisson GLM](./08-generalised-linear-models.md).
- **Fitted Attributes:**
  - `coef_`: array of shape `(n_features,)` (or `(n_targets, n_features)` for multi-output) giving slope weights.
  - `intercept_`: scalar (or array) bias term $b$.
  - `rank_`, `singular_`: effective rank and singular values of the design matrix from SVD.
- **Uncertainty / Intervals:** OLS does not output intervals natively; wrap residuals with [`conformal_residual_interval`](../13-postprocessing-toolkit/05-confidence-and-prediction-intervals.md) for distribution-free prediction intervals.

---

## 6. Key Hyperparameters
> Defaults verified against `E:\Learning\ML-scratch\registry_params.json` (`scikit-learn 1.9.1`).

| Parameter | Meaning | Default | Typical Range | Effect When Increased | Tune-First Priority |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `fit_intercept` | Whether to learn bias $b$ | `True` | `True` / `False` | Forces line through origin if `False` | Low (keep `True` unless data is centered) |
| `positive` | Constrain all `coef_ >= 0` | `False` | `True` / `False` | Enforces non-negative weights (NNLS) | Low (domain-specific) |
| `copy_X` | Copy input `X` before centering | `True` | `True` / `False` | Prevents in-place mutation of `X` | None |
| `tol` | Precision threshold for `positive=True` solver | `1e-06` | `1e-8` to `1e-3` | Looser convergence if increased | None |
| `n_jobs` | CPU threads for multi-target problems | `None` | `None` or `-1` | Parallelizes across targets | None |

---

## 7. Evaluation & Diagnostics
- **Primary Metrics:** RMSE, MAE, $R^2$ — see [`00-metrics-by-task.md`](../14-evaluation-toolkit/00-metrics-by-task.md).
- **Diagnostic Checks:**
  1. **Residuals vs. Fitted plot:** Look for U-shapes (non-linearity) or funnel shapes (heteroscedasticity).
  2. **Q-Q plot of residuals:** Checks normality if you need classical parametric confidence intervals.
  3. **Variance Inflation Factor (VIF):** $\text{VIF}_j > 5\text{–}10$ indicates severe multicollinearity; switch to Ridge.

### Hand-Worked Numeric Example
Suppose we have 3 data points $(x_i, y_i)$: $(1, 2)$, $(2, 3)$, $(3, 5)$.
1. Compute means: $\bar{x} = \frac{1+2+3}{3} = 2$, $\bar{y} = \frac{2+3+5}{3} = \frac{10}{3} \approx 3.333$.
2. Compute centered products:
   - $\sum (x_i - \bar{x})(y_i - \bar{y}) = (-1)(-\frac{4}{3}) + (0)(-\frac{1}{3}) + (1)(\frac{5}{3}) = \frac{4}{3} + 0 + \frac{5}{3} = 3$.
   - $\sum (x_i - \bar{x})^2 = (-1)^2 + 0^2 + 1^2 = 2$.
3. Closed-form slope and intercept:
   $$w = \frac{3}{2} = 1.5, \qquad b = \bar{y} - w\bar{x} = \frac{10}{3} - 1.5(2) = \frac{1}{3} \approx 0.333$$
4. Predictions: $\hat{y} = [1.833,\; 3.333,\; 4.833]$. Residuals: $[0.167,\; -0.333,\; 0.167]$.
5. $\text{MSE} = \frac{0.167^2 + (-0.333)^2 + 0.167^2}{3} = \frac{0.167}{3} \approx 0.0556$, $\text{RMSE} \approx 0.236$.

---

## 8. Pitfalls & Failure Modes

| Pitfall | Symptom | Root Cause | Fix |
| :--- | :--- | :--- | :--- |
| **Multicollinearity** | Huge opposite-signed `coef_` for correlated features | $\mathbf{X}^\top\mathbf{X}$ is near-singular; variance of $\hat{\mathbf{w}}$ scales with $(\mathbf{X}^\top\mathbf{X})^{-1}$ | Drop redundant features or use [Ridge](./01-ridge-lasso-elasticnet.md) |
| **Dummy Variable Trap** | Rank deficiency warning or arbitrary baseline shift | One-hot encoding all $k$ levels alongside `fit_intercept=True` | SVD handles it numerically, or set `drop="first"` |
| **Extrapolation** | Wildly unrealistic predictions outside training range | Linear trend assumed to hold everywhere | Clamp inputs or switch to tree ensembles / domain bounds |
| **Outlier Distortion** | Slope tilts toward 1–2 extreme points | Squared loss penalizes error $e$ as $e^2$ | Winsorize/clip outliers or use Huber / [Quantile Regression](./09-quantile-regression.md) |

---

## 9. Comparison with Nearest Alternatives

| Dimension | Linear Regression (OLS) | Ridge ($L_2$) | Decision Tree Regressor |
| :--- | :--- | :--- | :--- |
| **Interpretability** | High (exact weights) | High (shrunk weights) | High (visual rules) |
| **Non-linear Relationships** | None without feature engineering | None without feature engineering | Native (axis-aligned steps) |
| **Multicollinearity Handling** | Poor (high-variance weights) | Strong (shrinks correlated weights) | Moderate (splits on one arbitrarily) |
| **Extrapolation** | Linear extrapolation | Linear extrapolation | Constant (flat outside training range) |

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Why does scikit-learn use SVD instead of the normal equation (X^T X)^{-1} X^T y?</summary>

- **Concise Answer:** Forming $\mathbf{X}^\top \mathbf{X}$ squares the condition number $\kappa(\mathbf{X})$ to $\kappa(\mathbf{X})^2$, causing numerical precision loss, and fails completely if $\mathbf{X}$ is rank-deficient. SVD operates directly on $\mathbf{X}$ and returns the minimum-norm least-squares solution safely.
- **Go Deeper:** The condition number of $\mathbf{X}$ measures sensitivity to perturbations; squaring it can lose half the floating-point digits on collinear tabular data.
- **Common Trap:** Claiming SVD is faster than Cholesky — Cholesky on $\mathbf{X}^\top\mathbf{X}$ is roughly $2\times$ faster when $\mathbf{X}$ is well-conditioned, so `scikit-learn` trades a small speed cost for numerical stability.
</details>

<details>
<summary>2. [Basic] Does Linear Regression require feature scaling?</summary>

- **Concise Answer:** Predictions $\hat{y}$ and $R^2$ are invariant to affine scaling of features in OLS, because weights rescale inversely. However, scaling is required if you compare `coef_` magnitudes to rank feature importance or if you switch to gradient-descent/regularized solvers.
- **Go Deeper:** Scaling $x_j$ by $c$ divides $w_j$ by $c$, leaving $w_j x_j$ unchanged.
- **Common Trap:** Saying OLS fails to converge without scaling — OLS in `scikit-learn` is solved analytically via SVD, not iterative gradient descent.
</details>

<details>
<summary>3. [Intermediate] What are the Gauss-Markov assumptions, and what happens when they fail?</summary>

- **Concise Answer:** Linearity, strict exogeneity ($\mathbb{E}[\epsilon \mid \mathbf{X}] = 0$), no perfect multicollinearity, and spherical errors ($\text{Var}(\epsilon \mid \mathbf{X}) = \sigma^2 \mathbf{I}$, i.e., homoscedasticity + no autocorrelation). Under these, OLS is BLUE (Best Linear Unbiased Estimator).
- **Go Deeper:** If heteroscedasticity or autocorrelation holds, OLS remains unbiased but is no longer minimum-variance, and standard errors become invalid.
- **Common Trap:** Including normality of residuals in Gauss-Markov — normality is NOT needed for BLUE; it is only used for exact finite-sample $t$/$F$ tests.
</details>

<details>
<summary>4. [Intermediate] Why can R^2 be negative on a test set?</summary>

- **Concise Answer:** $R^2 = 1 - \frac{\sum (y_i - \hat{y}_i)^2}{\sum (y_i - \bar{y}_{\text{test}})^2}$. On held-out test data, a model that predicts worse than simply outputting the test mean $\bar{y}_{\text{test}}$ yields $\text{SSE} > \text{SST}$, making $R^2 < 0$.
- **Go Deeper:** On the training set with an intercept, OLS minimizes SSE directly so $R^2 \in [0, 1]$ is guaranteed.
- **Common Trap:** Assuming $R^2$ is always the square of Pearson's $r$ — that identity only holds on the training set of OLS with an intercept.
</details>

<details>
<summary>5. [Advanced] What happens to OLS when p > n (more features than samples)?</summary>

- **Concise Answer:** The system $\mathbf{X}\mathbf{w} = \mathbf{y}$ is underdetermined with infinitely many zero-residual solutions. SVD returns the unique minimum-$L_2$-norm interpolator, which typically has massive variance and overfits badly on new data.
- **Go Deeper:** This connects to double descent in modern overparameterized linear models, though for standard tabular $p > n$ problems, explicit regularization (`ridge` or `lasso`) is almost always superior.
- **Common Trap:** Saying `LinearRegression()` raises a singular matrix error when $p > n$ — `scipy.linalg.lstsq` returns the minimum-norm solution without raising an error.
</details>

---

## 11. Further Reading
- [scikit-learn LinearRegression Documentation](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LinearRegression.html)
- [scikit-learn Linear Models User Guide](https://scikit-learn.org/stable/modules/linear_model.html#ordinary-least-squares)

---

**Navigation:** [Prev: Module Index](./README.md) | [Module Index](./README.md) | [Next: Ridge, Lasso & ElasticNet](./01-ridge-lasso-elasticnet.md)
