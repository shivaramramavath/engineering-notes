# Ridge, Lasso & ElasticNet (Model Card)

> Regularized linear regression models that penalize coefficient size ($L_2$, $L_1$, or both) to prevent overfitting and handle correlated or high-dimensional features.

| Metadata | Value |
| :--- | :--- |
| **Category** | Supervised (Regression) |
| **Level** | Beginner |
| **Prerequisites** | [Linear Regression](./00-linear-regression.md), [Scaling & Transforms](../02-preprocessing-toolkit/05-scaling-and-transforms.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete (verified in `E:\Learning\ML-scratch`) |
| **Library Baseline** | `scikit-learn 1.9.1` (`Ridge`, `Lasso`, `ElasticNet`), Python `3.14.0` |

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
- **Core Idea:** Regularized linear models add a penalty term on $\mathbf{w}$ (never the intercept $b$) to the squared error loss, trading a small amount of bias for a large reduction in variance:
  - **Ridge ($L_2$):** $\min_{\mathbf{w}, b} \|\mathbf{y} - \mathbf{X}\mathbf{w} - b\|_2^2 + \alpha \|\mathbf{w}\|_2^2$ — shrinks all weights smoothly toward zero (closed form: $\hat{\mathbf{w}} = (\mathbf{X}^\top\mathbf{X} + \alpha\mathbf{I})^{-1}\mathbf{X}^\top\mathbf{y}$).
  - **Lasso ($L_1$):** $\min_{\mathbf{w}, b} \frac{1}{2n}\|\mathbf{y} - \mathbf{X}\mathbf{w} - b\|_2^2 + \alpha \|\mathbf{w}\|_1$ — drives weak feature weights to **exact zero** (automatic feature selection).
  - **ElasticNet ($L_1 + L_2$):** $\min_{\mathbf{w}, b} \frac{1}{2n}\|\mathbf{y} - \mathbf{X}\mathbf{w} - b\|_2^2 + \alpha \rho \|\mathbf{w}\|_1 + \frac{\alpha(1-\rho)}{2}\|\mathbf{w}\|_2^2$ — combines sparsity ($L_1$) with grouped stability for correlated features ($L_2$).
- **How It Learns (Diagram):**

```mermaid
flowchart LR
    X["Standardized Features X"] --> L["RSS Loss + alpha * Penalty(w)"]
    L --> R["Ridge: L2 shrinks all w"]
    L --> LA["Lasso: L1 zeros out weak w"]
    L --> EN["ElasticNet: L1 + L2 balance"]
```

- **Complexity:**
  - **Ridge:** Training $O(np^2)$ (SVD/Cholesky) or $O(k_{\text{iter}} np)$ for iterative solvers; Inference $O(p)$.
  - **Lasso / ElasticNet:** Training $O(k_{\text{iter}} np)$ via coordinate descent; Inference $O(p)$.

---

## 2. When to Use (and When NOT to Use)
- **Use When:**
  - **Ridge:** Features are correlated (multicollinearity), $p$ is large relative to $n$, and most features carry some signal.
  - **Lasso:** You suspect only a sparse subset of features truly matters and want automatic feature selection.
  - **ElasticNet:** You want sparsity *and* have groups of correlated features (where Lasso arbitrarily picks one and drops the rest).
- **Avoid When:**
  - True relationships are strongly non-linear and you have not engineered polynomial/spline features (use [Gradient Boosting](./06-gradient-boosting-regressors.md) or [SVR](./07-svr.md)).
  - You forget to standardize features first — unscaled features receive unequal regularization penalties.

---

## 3. Data It Needs (Inputs & Preprocessing)
> Preprocessing pipelines live in [`02-preprocessing-toolkit`](../02-preprocessing-toolkit/14-which-model-needs-which-preprocessing.md) — do not duplicate boilerplate here.

| Requirement | Detail | Toolkit Helper |
| :--- | :--- | :--- |
| **Task Type** | Continuous regression ($y \in \mathbb{R}$) | `evaluate_regression` |
| **Feature Types** | Numeric (or one-hot encoded categoricals) | `ColumnRoles` |
| **Minimum Data Size + Reason** | Works even when $n < p$ (e.g., $n=50, p=500$) because penalty makes the problem well-posed | `split_train_val_test` |
| **Feature Scaling** | **Strictly required** — penalties depend on weight magnitude, which depends on feature scale | `numeric_scaled` |
| **Native Missing Values (`NaN`)** | Not supported — must impute before fitting | `SimpleImputer` (in recipe) |
| **Native Categoricals** | Not supported — must one-hot encode | `categorical_onehot` |
| **Outlier Sensitivity** | **High** — squared data-fit term still dominates for extreme $y$ | [Outliers](../02-preprocessing-toolkit/04-outliers.md) |
| **Class Imbalance Sensitivity** | N/A for classes; skewed targets benefit from log-transform | [Inverse Transforms](../13-postprocessing-toolkit/01-inverse-transforms.md) |
| **Multicollinearity Sensitivity** | **Low (Ridge / ElasticNet)**, **Moderate (Lasso)** — Ridge splits weight evenly across correlated features | `ridge` / `elastic_net` |
| **High-Dimensional Behavior ($p \gg n$)** | **Strong** — Lasso selects at most $n$ variables; Ridge/ElasticNet remain stable for arbitrary $p$ | `ridge` / `elastic_net` |
| **Needs Labels** | Yes (`y` continuous array) | — |
| **Toolkit Recipe Name** | `numeric_scaled` or `categorical_onehot` | `build_preprocessor` |
| **Common Data Mistakes** | Skipping `StandardScaler`, comparing `alpha` across Ridge and Lasso (different $1/(2n)$ scaling!) | [Common Mistakes](../02-preprocessing-toolkit/15-common-preprocessing-mistakes.md) |

---

## 4. How to Use It (Toolkit Call)

1. Define `ColumnRoles` and split into train/val/test before fitting.
2. Build `"numeric_scaled"` (or `"categorical_onehot"` for mixed data) so all features have unit variance.
3. Choose `"ridge"`, `"lasso"`, or `"elastic_net"` in `build_training_pipeline` and tune `alpha` on a log-grid (`0.001` to `100.0`).
4. Evaluate on validation/test sets with `evaluate_regression`.

```python
from ml_toolkit import build_preprocessor, build_training_pipeline, evaluate_regression
prep = build_preprocessor("numeric_scaled", roles)
pipe = build_training_pipeline(prep, "elastic_net", alpha=0.1, l1_ratio=0.5).fit(X_train, y_train)
metrics = evaluate_regression(y_test, pipe.predict(X_test))
```

**Observed Output (scratch-verified on `load_diabetes`, $n=442, p=10$, 70/15/15 split, `seed=42`):**

| Model (`params`) | Test RMSE | Test MAE | Test $R^2$ |
| :--- | :---: | :---: | :---: |
| `ridge` (`alpha=1.0`) | `56.09` | `44.53` | `0.424` |
| `lasso` (`alpha=0.1`) | `56.01` | `44.46` | `0.426` |
| `elastic_net` (`alpha=0.1, l1_ratio=0.5`) | `55.89` | `44.80` | `0.428` |

---

## 5. What It Produces (Outputs & Artifacts)
- **Predictions:** Continuous 1D array `y_pred` of shape `(n_samples,)`.
- **Fitted Attributes:**
  - `coef_`: shrunk weights (exact zeros for dropped features in `lasso` and `elastic_net`).
  - `intercept_`: unpenalized bias term.
  - `n_iter_`: number of iterations run by the coordinate-descent or iterative solver (`lasso`, `elastic_net`, or iterative `ridge`).
- **Post-Processing:** Use [`conformal_residual_interval`](../13-postprocessing-toolkit/05-confidence-and-prediction-intervals.md) for prediction intervals or [`inverse_log_transform`](../13-postprocessing-toolkit/01-inverse-transforms.md) if trained on $\log(y)$.

---

## 6. Key Hyperparameters
> Defaults verified against `E:\Learning\ML-scratch\registry_params.json` (`scikit-learn 1.9.1`).

| Parameter | Applies To | Meaning | Default | Typical Range | Effect When Increased | Tune-First Priority |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `alpha` | All three | Overall regularization strength | `1.0` | `1e-4` to `1e3` (log scale) | Stronger shrinkage; more zeros in Lasso/ElasticNet | **High** |
| `l1_ratio` | `elastic_net` | Mix between $L_1$ (`1.0`) and $L_2$ (`0.0`) | `0.5` | `0.05` to `0.95` | More sparse (Lasso-like) | **High** |
| `max_iter` | All three (`None` in Ridge) | Max solver iterations | `1000` (Lasso/EN), `None` (Ridge) | `1000` to `10000` | Prevents `ConvergenceWarning` on small `alpha` | Medium |
| `tol` | All three | Stopping tolerance | `0.0001` | `1e-5` to `1e-2` | Looser convergence (faster, less exact) | Low |
| `selection` | `lasso`, `elastic_net` | Coordinate update order | `'cyclic'` | `'cyclic'` or `'random'` | `'random'` often converges faster on correlated data | Low |
| `solver` | `ridge` | Linear algebra solver | `'auto'` | `'auto'`, `'svd'`, `'cholesky'`, `'sag'` | `'sag'`/`'saga'` scales better to huge $n$ | Low |

---

## 7. Evaluation & Diagnostics
- **Primary Metrics:** RMSE, MAE, $R^2$ ([`00-metrics-by-task.md`](../14-evaluation-toolkit/00-metrics-by-task.md)).
- **Diagnostic Checks:**
  - **Regularization Path:** Plot `coef_` vs. $\log(\alpha)$ — verify weights shrink smoothly (Ridge) or hit zero sequentially (Lasso).
  - **Non-zero feature count:** Count `np.sum(coef_ != 0)` in Lasso/ElasticNet to inspect sparsity.

### Hand-Worked Numeric Example (Ridge vs. Lasso on 1D Feature)
Suppose standardized data has $n = 2$ samples with $\sum x_i^2 = 2$ and $\sum x_i y_i = 4$ (centered, so $b = 0$).
1. **OLS:** $w_{\text{OLS}} = \frac{\sum x_i y_i}{\sum x_i^2} = \frac{4}{2} = 2.0$.
2. **Ridge ($\alpha = 2.0$):**
   $$w_{\text{Ridge}} = \frac{\sum x_i y_i}{\sum x_i^2 + \alpha} = \frac{4}{2 + 2} = 1.0$$
   Ridge shrinks $2.0 \to 1.0$ (never exact zero for finite $\alpha$).
3. **Lasso ($\alpha = 0.5$):** Minimizes $\frac{1}{2n}(y - xw)^2 + \alpha |w|$. Soft-thresholding gives:
   $$w_{\text{Lasso}} = \frac{\text{sign}(\rho)\max(|\rho| - n\alpha, 0)}{\sum x_i^2} = \frac{\max(4 - 2(0.5), 0)}{2} = \frac{3}{2} = 1.5$$
   If $\alpha$ increases to $2.0$, then $n\alpha = 4 \ge |\rho|$, so $w_{\text{Lasso}} = 0$ exactly!

---

## 8. Pitfalls & Failure Modes

| Pitfall | Symptom | Root Cause | Fix |
| :--- | :--- | :--- | :--- |
| **Unscaled Features** | Large-magnitude features barely shrunk; small-scale features zeroed out | Penalty $\alpha \|w\|$ is scale-dependent | Always use `numeric_scaled` (`StandardScaler`) |
| **`ConvergenceWarning` in Lasso** | Warning that objective did not converge | `alpha` very small or correlated features with `max_iter=1000` | Increase `max_iter=10000` or set `selection="random"` |
| **Lasso Drops Useful Correlated Feature** | Only 1 of 5 correlated sensors gets non-zero weight | $L_1$ corners prefer sparse vertices | Switch to `elastic_net` (`l1_ratio=0.5`) or `ridge` |
| **Comparing `alpha` Directly** | Same `alpha=1.0` over-regularizes Lasso but barely touches Ridge | `Ridge` uses RSS ($\sum e^2$), while `Lasso` divides by $2n$ | Tune `alpha` independently per model via `RidgeCV` / `LassoCV` |

---

## 9. Comparison with Nearest Alternatives

| Dimension | Ridge ($L_2$) | Lasso ($L_1$) | ElasticNet ($L_1 + L_2$) |
| :--- | :--- | :--- | :--- |
| **Feature Selection** | No (dense shrunk weights) | Yes (exact zeros) | Yes (grouped sparsity) |
| **Correlated Features** | Keeps all, splits weights evenly | Arbitrarily picks one | Keeps or drops correlated groups together |
| **Closed-Form Solution** | Yes | No (coordinate descent) | No (coordinate descent) |
| **Max Selected Features ($p > n$)** | All $p$ | At most $n$ | Up to $p$ |

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Why does Lasso produce exact zeros while Ridge only shrinks weights toward zero?</summary>

- **Concise Answer:** The $L_1$ constraint region ($|w_1| + |w_2| \le t$) is a diamond with sharp corners on the coordinate axes, whereas the $L_2$ constraint ($w_1^2 + w_2^2 \le t$) is a smooth circle. Elliptical RSS contours are far more likely to touch the diamond at a corner (where one or more $w_j = 0$).
- **Go Deeper:** Equivalently, the subgradient of $|w_j|$ at $w_j = 0$ is $[-1, 1]$, creating a dead-zone where small correlations cannot push $w_j$ away from zero (soft-thresholding).
- **Common Trap:** Thinking Lasso is "better" than Ridge — when all features are truly informative (dense signal), Ridge usually beats Lasso in predictive MSE.
</details>

<details>
<summary>2. [Basic] Why is the intercept b excluded from the regularization penalty?</summary>

- **Concise Answer:** Penalizing the intercept would shrink predictions toward $0$ rather than the target mean $\bar{y}$, making the model sensitive to adding a constant shift to $y$.
- **Go Deeper:** Centering $\mathbf{y}$ and $\mathbf{X}$ lets us solve $b = \bar{y} - \bar{\mathbf{x}}^\top \mathbf{w}$ separately from the penalized weights.
- **Common Trap:** Forgetting that `StandardScaler` centers $\mathbf{X}$ but not $\mathbf{y}$ — `fit_intercept=True` handles $\bar{y}$ automatically.
</details>

<details>
<summary>3. [Intermediate] How does ElasticNet fix Lasso's limitations on correlated features and p > n data?</summary>

- **Concise Answer:** When $p > n$, Lasso can select at most $n$ variables before saturating, and when features are highly correlated, Lasso picks one arbitrarily. Adding the strictly convex $L_2$ term ($\frac{\alpha(1-\rho)}{2}\|\mathbf{w}\|_2^2$) makes the objective strictly convex, ensuring a unique solution and encouraging correlated features to enter/leave together.
- **Go Deeper:** Strict convexity guarantees stability under small data perturbations.
- **Common Trap:** Setting `l1_ratio=0.0` in `ElasticNet` — `scikit-learn` warns that `ElasticNet` with `l1_ratio=0` is slower than `Ridge` and should use `Ridge` directly.
</details>

<details>
<summary>4. [Intermediate] How does Ridge handle multicollinearity mathematically?</summary>

- **Concise Answer:** In $\hat{\mathbf{w}} = (\mathbf{X}^\top\mathbf{X} + \alpha\mathbf{I})^{-1}\mathbf{X}^\top\mathbf{y}$, adding $\alpha > 0$ to the diagonal shifts every eigenvalue $\lambda_i$ of $\mathbf{X}^\top\mathbf{X}$ to $\lambda_i + \alpha > 0$, making the matrix invertible and capping the condition number.
- **Go Deeper:** In SVD terms, Ridge damps singular value $d_i$ by factor $\frac{d_i^2}{d_i^2 + \alpha}$, shrinking low-variance (noisy) directions the most.
- **Common Trap:** Believing Ridge reduces variance *without* adding bias — Ridge explicitly introduces shrinkage bias to achieve lower total MSE (bias-variance tradeoff).
</details>

<details>
<summary>5. [Advanced] Why shouldn't you use Lasso coefficients for causal inference or p-values?</summary>

- **Concise Answer:** Lasso performs data-dependent model selection and shrinks non-zero coefficients toward zero, so standard OLS $p$-values on the selected subset are biased (post-selection inference problem) and underestimate uncertainty.
- **Go Deeper:** Valid inference after Lasso requires specialized methods like sample splitting (select on fold A, fit OLS on fold B) or debiased Lasso.
- **Common Trap:** Running `Lasso` to pick features and then reporting unadjusted OLS $p$-values on the same dataset.
</details>

---

## 11. Further Reading
- [scikit-learn Ridge Documentation](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.Ridge.html)
- [scikit-learn Lasso Documentation](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.Lasso.html)
- [scikit-learn ElasticNet Documentation](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.ElasticNet.html)

---

**Navigation:** [Prev: Linear Regression](./00-linear-regression.md) | [Module Index](./README.md) | [Next: Polynomial Regression](./02-polynomial-regression.md)
