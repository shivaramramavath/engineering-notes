# Polynomial Regression (`PolynomialFeatures` + `Ridge`) (Model Card)

> Basis-expansion regression that maps input features into polynomial terms and interactions, then fits a regularized linear model (`ridge`) to capture smooth curves.

| Metadata | Value |
| :--- | :--- |
| **Category** | Supervised (Regression) |
| **Level** | Beginner |
| **Prerequisites** | [Linear Regression](./00-linear-regression.md), [Ridge, Lasso & ElasticNet](./01-ridge-lasso-elasticnet.md), [Feature Engineering](../02-preprocessing-toolkit/07-feature-engineering.md) |
| **Time to Read** | 15–20 minutes |
| **Status** | Complete (verified in `E:\Learning\ML-scratch`) |
| **Library Baseline** | `scikit-learn 1.9.1` (`PolynomialFeatures` + `Ridge`), Python `3.14.0` |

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
- **Core Idea:** Polynomial Regression is **still a linear model in its parameters $\mathbf{w}$**, even though it is non-linear in the raw inputs $\mathbf{x}$. `PolynomialFeatures(degree=d)` expands $p$ features into all monomials up to total degree $d$ (e.g., for $[x_1, x_2]$ and $d=2$: $[x_1, x_2, x_1^2, x_1 x_2, x_2^2]$), and `Ridge` fits regularized weights on those expanded features.
- **How It Learns (Diagram):**

```mermaid
flowchart LR
    X["Scaled Features X (p cols)"] --> PF["PolynomialFeatures(degree=d)"]
    PF --> Z["Expanded Basis Z (C(p+d, d) cols)"]
    Z --> R["Ridge(alpha) Solver"]
    R --> Y["Smooth Curved Prediction y_hat"]
```

- **Complexity:** Expanded feature count is $P = \binom{p + d}{d} - 1$ (with `include_bias=False`). Training is $O(n P^2)$ via SVD/Cholesky; Inference is $O(P)$ per sample.

---

## 2. When to Use (and When NOT to Use)
- **Use When:**
  - Residual plots from linear regression show smooth U-shapes, saturation, or pairwise feature interactions.
  - Feature count is small-to-moderate ($p \le 20$) and degree is low ($d \in \{2, 3\}$).
  - You want an interpretable algebraic formula rather than a black-box tree ensemble.
- **Avoid When:**
  - $p$ is large ($p > 50$) or $d \ge 4$: feature count explodes combinatorially ($\binom{50+3}{3} = 23{,}426$ columns!).
  - You must extrapolate beyond the training domain (high-degree polynomials diverge rapidly to $\pm\infty$ at boundaries).
  - Relationships are sharp step functions or thresholds (use [Decision Trees](./04-decision-tree-regressor.md) or [Gradient Boosting](./06-gradient-boosting-regressors.md)).

---

## 3. Data It Needs (Inputs & Preprocessing)
> Preprocessing pipelines live in [`02-preprocessing-toolkit`](../02-preprocessing-toolkit/14-which-model-needs-which-preprocessing.md) — do not duplicate boilerplate here.

| Requirement | Detail | Toolkit Helper |
| :--- | :--- | :--- |
| **Task Type** | Continuous regression ($y \in \mathbb{R}$) | `evaluate_regression` |
| **Feature Types** | Numeric (or low-cardinality one-hot features) | `ColumnRoles` |
| **Minimum Data Size + Reason** | $n \ge 5 P$ recommended, where $P = \binom{p+d}{d}-1$; `ridge` regularization is essential if $n < P$ | `split_train_val_test` |
| **Feature Scaling** | **Critical** — scale *before* `PolynomialFeatures` (and optionally after) so $x^2, x^3$ do not overflow or dominate `alpha` | `numeric_scaled` |
| **Native Missing Values (`NaN`)** | Not supported — must impute before `PolynomialFeatures` | `SimpleImputer` (in recipe) |
| **Native Categoricals** | Not supported — one-hot encode first (or apply `PolynomialFeatures` only to numeric columns) | `categorical_onehot` |
| **Outlier Sensitivity** | **Very High** — an outlier at $x=10$ becomes $10^3 = 1000$ in degree 3 | [Outliers](../02-preprocessing-toolkit/04-outliers.md) |
| **Class Imbalance Sensitivity** | N/A for classes; sensitive to sparse boundary regions | — |
| **Multicollinearity Sensitivity** | **High** ($x$ and $x^3$ are strongly correlated) — always pair with `ridge`, not unregularized OLS | `get_model("ridge")` |
| **High-Dimensional Behavior ($p \gg n$)** | Combinatorial explosion; use `interaction_only=True` or switch to [SVR (RBF)](./07-svr.md) / [GBR](./06-gradient-boosting-regressors.md) | `interaction_only=True` |
| **Needs Labels** | Yes (`y` continuous array) | — |
| **Toolkit Recipe Name** | `numeric_scaled` + `PolynomialFeatures` + `ridge` | `build_preprocessor` |
| **Common Data Mistakes** | Fitting `PolynomialFeatures` before `StandardScaler` on uncentered data, forgetting `include_bias=False` with `fit_intercept=True`, degree $\ge 4$ | [Common Mistakes](../02-preprocessing-toolkit/15-common-preprocessing-mistakes.md) |

---

## 4. How to Use It (Toolkit Call)

1. Scale numeric features first with `build_preprocessor("numeric_scaled", roles)`.
2. Insert `PolynomialFeatures(degree=2, include_bias=False)` into a scikit-learn `Pipeline` before the estimator.
3. Use `get_model("ridge", alpha=10.0)` as the final step (higher `alpha` tames the extra correlated polynomial terms).
4. Evaluate with `evaluate_regression` and compare against linear `ridge` to confirm the extra complexity actually improves validation RMSE.

```python
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import PolynomialFeatures
from ml_toolkit import build_preprocessor, evaluate_regression, get_model
pipe = Pipeline([("prep", build_preprocessor("numeric_scaled", roles)), ("poly", PolynomialFeatures(degree=2, include_bias=False)), ("model", get_model("ridge", alpha=10.0))]).fit(X_train, y_train)
metrics = evaluate_regression(y_test, pipe.predict(X_test))
```

**Observed Output (scratch-verified on `load_diabetes`, $n=442, p=10$, 70/15/15 split, `seed=42`, `degree=2, alpha=10.0`):**

| Metric | Linear `ridge` (`alpha=1.0`) | `PolynomialFeatures(2)` + `ridge` (`alpha=10.0`) |
| :--- | :---: | :---: |
| Test RMSE | `56.09` | `54.26` |
| Test MAE | `44.53` | `41.42` |
| Test $R^2$ | `0.424` | `0.461` |

---

## 5. What It Produces (Outputs & Artifacts)
- **Predictions:** Continuous 1D array `y_pred` of shape `(n_samples,)`.
- **Fitted Attributes:**
  - `poly.get_feature_names_out()`: human-readable names for every generated term (e.g., `x0^2`, `x0 x1`).
  - `model.coef_`, `model.intercept_`: weight for each polynomial/interaction term.
- **Post-Processing:** Pair with [`conformal_residual_interval`](../13-postprocessing-toolkit/05-confidence-and-prediction-intervals.md) for uncertainty bands.

---

## 6. Key Hyperparameters
> `PolynomialFeatures` (`scikit-learn 1.9.1`) + `Ridge` defaults verified against `E:\Learning\ML-scratch\registry_params.json`.

| Parameter | Component | Meaning | Default | Typical Range | Effect When Increased | Tune-First Priority |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `degree` | `PolynomialFeatures` | Maximum total polynomial degree | `2` | `2` to `3` (rarely `4+`) | Captures curvier shapes; explodes feature count | **High** |
| `interaction_only` | `PolynomialFeatures` | Keep only cross-products ($x_1 x_2$), drop powers ($x_1^2$) | `False` | `True` / `False` | Reduces feature count and collinearity when `True` | Medium |
| `include_bias` | `PolynomialFeatures` | Add constant `1` column | `True` | `False` (with `Ridge`) | Redundant with `Ridge(fit_intercept=True)` | Low (set `False`) |
| `alpha` | `Ridge` | $L_2$ regularization strength | `1.0` | `1.0` to `1000.0` | Shrinks noisy high-degree terms | **High** |

---

## 7. Evaluation & Diagnostics
- **Primary Metrics:** RMSE, MAE, $R^2$ ([`00-metrics-by-task.md`](../14-evaluation-toolkit/00-metrics-by-task.md)).
- **Diagnostic Checks:**
  - **Train vs. Validation RMSE across `degree` $\in \{1, 2, 3, 4\}$:** Classic bias-variance U-curve. Stop at the lowest validation error.
  - **Boundary behavior check:** Inspect predictions at the 1st and 99th percentiles of each feature to ensure no Runge-like oscillation.

### Hand-Worked Numeric Example
Suppose $x = [-1, 0, 1, 2]$ and true $y = [1, 0, 1, 4]$ (exact $y = x^2$).
1. **Linear model:** $\hat{y} = w_1 x + b$ cannot bend; best fit gives $w_1 = 1.0, b = 1.0 \implies \hat{y} = [0, 1, 2, 3]$, $\text{MSE} = \frac{1+1+1+1}{4} = 1.0$.
2. **Degree-2 expansion (`include_bias=False`):**
   $$\mathbf{Z} = \begin{bmatrix} -1 & 1 \\ 0 & 0 \\ 1 & 1 \\ 2 & 4 \end{bmatrix}$$
3. **Fit:** With small regularization ($\alpha \to 0$), $w_1 \approx 0, w_2 \approx 1, b \approx 0 \implies \hat{y} = [1, 0, 1, 4]$, $\text{MSE} \approx 0$.
4. **Feature count check:** For $p = 10$ features (like `load_diabetes`) and $d = 2$ (`include_bias=False`), $P = \binom{10+2}{2} - 1 = 66 - 1 = 65$ features (10 linear + 10 squared + 45 pairwise interactions).

---

## 8. Pitfalls & Failure Modes

| Pitfall | Symptom | Root Cause | Fix |
| :--- | :--- | :--- | :--- |
| **Combinatorial Feature Explosion** | Memory error or massive overfit | $P = \binom{p+d}{d}$ grows as $O(p^d)$ | Keep $d \le 3$, use `interaction_only=True`, or switch to kernel/tree models |
| **Wild Boundary Extrapolation** | Predictions shoot to $\pm 10^6$ on slightly out-of-range test points | Polynomials grow as $x^d$ outside training support | Clip inputs, use splines (`SplineTransformer`), or use tree models |
| **Scaling After Expansion Only** | Huge numerical range in $x^3$ before Ridge sees it | Unscaled $x \in [1000, 2000]$ yields $x^3 \sim 10^{10}$ | Always run `StandardScaler` *before* `PolynomialFeatures` |
| **Using Unregularized OLS** | Train $R^2 = 0.99$, Test $R^2 = -5.0$ | $P$ approaches $n$ and polynomial terms are collinear | Always pair with `ridge` (or `elastic_net`) and tune `alpha` |

---

## 9. Comparison with Nearest Alternatives

| Dimension | Polynomial + Ridge | SVR (RBF Kernel) | Gradient Boosting (`hist_gbr`) |
| :--- | :--- | :--- | :--- |
| **Smoothness** | Globally smooth ($C^\infty$) | Smooth local kernels | Piecewise-constant steps |
| **High-$p$ Scalability** | Poor ($O(p^d)$ features) | Moderate ($O(n^2)$ samples) | Strong ($O(n p)$) |
| **Interpretability** | High (explicit formula) | Low (support vectors) | Moderate (SHAP / feature importance) |
| **Boundary Extrapolation** | Diverges as $x^d$ | Decays toward bias | Flat (constant) |

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Why is Polynomial Regression still called a "linear model"?</summary>

- **Concise Answer:** Because it is linear in the unknown parameters $\mathbf{w}$ ($\hat{y} = \mathbf{w}^\top \phi(\mathbf{x}) + b$), even though the basis map $\phi(\mathbf{x})$ is non-linear in $\mathbf{x}$. Therefore, the loss surface is still convex and has a closed-form least-squares/Ridge solution.
- **Go Deeper:** Any generalized additive or basis-expansion model (splines, Fourier features, RBF features) shares this property.
- **Common Trap:** Confusing linearity in $\mathbf{x}$ (straight line) with linearity in $\mathbf{w}$ (convex optimization).
</details>

<details>
<summary>2. [Basic] How many features does PolynomialFeatures(degree=3, include_bias=False) produce for p=10 inputs?</summary>

- **Concise Answer:** $\binom{10 + 3}{3} - 1 = \binom{13}{3} - 1 = 286 - 1 = 285$ features.
- **Go Deeper:** In general, $\binom{p+d}{d} - 1$ grows as $O(p^d / d!)$ for fixed $d$.
- **Common Trap:** Forgetting cross-terms ($x_1 x_2$) and answering $10 \times 3 = 30$.
</details>

<details>
<summary>3. [Intermediate] Why are B-splines (SplineTransformer) often preferred over high-degree polynomials?</summary>

- **Concise Answer:** High-degree polynomials suffer from Runge's phenomenon (wild oscillations near domain boundaries) and global coupling (changing one data point affects the curve everywhere). Splines fit piecewise low-degree polynomials joined smoothly at knots, keeping effects local.
- **Go Deeper:** `scikit-learn` provides `SplineTransformer` as a drop-in replacement for `PolynomialFeatures` when modeling smooth 1D/low-D curves.
- **Common Trap:** Increasing `degree` to 7 or 8 to fit a wiggly curve instead of switching to splines or tree ensembles.
</details>

<details>
<summary>4. [Intermediate] Should you scale features before or after PolynomialFeatures?</summary>

- **Concise Answer:** Always scale *before* `PolynomialFeatures` (and optionally again after if pairing with `Ridge`/`Lasso` so $x_1$ and $x_1^2$ have comparable variance). Scaling before prevents numerical overflow and ensures interaction terms aren't dominated by whichever raw feature had larger units.
- **Go Deeper:** Notice that if $x \sim \mathcal{N}(0, 1)$, then $\text{Var}(x^2) = 2$, so a second `StandardScaler` after `PolynomialFeatures` can further equalize the `Ridge` penalty across degrees.
- **Common Trap:** Leaving raw features like `income = 80000` unscaled, creating `income^2 = 6.4e9`.
</details>

<details>
<summary>5. [Advanced] How does the kernel trick in SVR relate to PolynomialFeatures?</summary>

- **Concise Answer:** A polynomial kernel $K(\mathbf{x}, \mathbf{z}) = (\gamma \mathbf{x}^\top \mathbf{z} + c)^d$ computes the exact inner product in the degree-$d$ polynomial feature space *implicitly* in $O(p)$ time without ever materializing the $\binom{p+d}{d}$ vector.
- **Go Deeper:** Explicit `PolynomialFeatures` is faster when $n \gg P$ (large $n$, small $p, d$), whereas kernel methods are faster when $P \gg n$.
- **Common Trap:** Using `PolynomialFeatures(degree=3)` on $p=1000$ features when a kernel method or tree model would avoid the memory blowup.
</details>

---

## 11. Further Reading
- [scikit-learn PolynomialFeatures Documentation](https://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.PolynomialFeatures.html)
- [scikit-learn Polynomial Interpolation User Guide](https://scikit-learn.org/stable/modules/linear_model.html#polynomial-regression-extending-linear-models-with-basis-functions)

---

**Navigation:** [Prev: Ridge, Lasso & ElasticNet](./01-ridge-lasso-elasticnet.md) | [Module Index](./README.md) | [Next: KNN Regressor](./03-knn-regressor.md)
