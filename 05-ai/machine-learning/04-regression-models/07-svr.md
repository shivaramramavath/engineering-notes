# Support Vector Regression (`svr`) (Model Card)

> Margin-based kernel regressor that fits a smooth function within an $\epsilon$-insensitive tube around targets, ignoring errors smaller than $\epsilon$ and relying only on boundary support vectors.

| Metadata | Value |
| :--- | :--- |
| **Category** | Supervised (Regression / Kernel Method) |
| **Level** | Intermediate |
| **Prerequisites** | [Ridge, Lasso & ElasticNet](./01-ridge-lasso-elasticnet.md), [Scaling & Transforms](../02-preprocessing-toolkit/05-scaling-and-transforms.md) |
| **Time to Read** | 20 minutes |
| **Status** | Complete (verified in `E:\Learning\ML-scratch`) |
| **Library Baseline** | `scikit-learn 1.9.1` (`SVR`), Python `3.14.0` |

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
- **Core Idea:** SVR seeks the flattest function $f(\mathbf{x}) = \mathbf{w}^\top \phi(\mathbf{x}) + b$ that deviates from training targets $y_i$ by at most $\epsilon$, while penalizing points outside that $\epsilon$-tube linearly:
  $$\min_{\mathbf{w}, b, \xi} \frac{1}{2}\|\mathbf{w}\|_2^2 + C \sum_{i=1}^{n} \max\left(0,\; |y_i - f(\mathbf{x}_i)| - \epsilon\right)$$
  Via the **kernel trick** (default RBF kernel $K(\mathbf{x}, \mathbf{z}) = \exp(-\gamma \|\mathbf{x} - \mathbf{z}\|^2)$), SVR learns smooth non-linear curves without explicitly computing $\phi(\mathbf{x})$. Only points on or outside the $\epsilon$-tube become **support vectors** ($\alpha_i \neq 0$).
- **How It Learns (Diagram):**

```mermaid
flowchart LR
    X["Standardized Features X"] --> K["Kernel Matrix K(x_i, x_j)"]
    K --> QP["Convex QP Solver (epsilon-tube + C penalty)"]
    QP --> SV["Support Vectors (|error| >= epsilon)"]
    SV --> Y["Smooth Prediction y_hat"]
```

- **Complexity:** Training $O(n^2 p)$ to $O(n^3)$ (libsvm QP solver); Inference $O(n_{\text{SV}} \cdot p)$; Memory $O(n^2)$ kernel cache / $O(n_{\text{SV}} \cdot p)$ fitted model.

---

## 2. When to Use (and When NOT to Use)
- **Use When:**
  - Dataset is small-to-medium ($n \le 20{,}000$) with smooth non-linear relationships.
  - You want **outlier robustness** (linear slack penalty $C|\xi|$ beyond $\epsilon$ instead of squared error).
  - High-dimensional, moderate-sample regimes (e.g., $p \approx 100\text{–}1000$, $n \approx 500\text{–}5000$) where $L_2$ flatness prevents overfitting.
- **Avoid When:**
  - Dataset is large ($n > 50{,}000$) — training time scales super-quadratically ($O(n^2\text{–}n^3)$); use `LinearSVR` (linear kernel only) or [Histogram Gradient Boosting](./06-gradient-boosting-regressors.md).
  - You forget to scale features (`gamma='scale'` still assumes comparable feature variances, or one huge column dominates Euclidean distance).
  - Target $y$ spans $[0, 10^6]$ while default `epsilon=0.1` and `C=1.0` are unchanged — `C=1.0` will severely underfit unscaled large targets!

---

## 3. Data It Needs (Inputs & Preprocessing)
> Preprocessing pipelines live in [`02-preprocessing-toolkit`](../02-preprocessing-toolkit/14-which-model-needs-which-preprocessing.md) — do not duplicate boilerplate here.

| Requirement | Detail | Toolkit Helper |
| :--- | :--- | :--- |
| **Task Type** | Continuous regression ($y \in \mathbb{R}$) | `evaluate_regression` |
| **Feature Types** | Numeric (or one-hot encoded categoricals) | `ColumnRoles` |
| **Minimum Data Size + Reason** | Works well from $n \ge 50$ up to $n \approx 20\text{k}$; above $50\text{k}$ training becomes very slow | `split_train_val_test` |
| **Feature Scaling** | **Strictly required** — RBF kernel distance $\|\mathbf{x} - \mathbf{z}\|^2$ is dominated by largest-scale feature | `numeric_scaled` |
| **Native Missing Values (`NaN`)** | Not supported — must impute before fitting | `SimpleImputer` (in recipe) |
| **Native Categoricals** | Not supported — one-hot encode low-cardinality columns | `categorical_onehot` |
| **Outlier Sensitivity** | **Low–Moderate** — linear loss outside $\epsilon$-tube is much more robust than squared error | [Outliers](../02-preprocessing-toolkit/04-outliers.md) |
| **Class Imbalance Sensitivity** | N/A for classes; sparse regions revert toward bias $b$ under RBF kernel | — |
| **Multicollinearity Sensitivity** | **Low** — $L_2$ norm $\|\mathbf{w}\|_2^2$ stabilizes correlated features | — |
| **High-Dimensional Behavior ($p \gg n$)** | Strong with `kernel='linear'` or tuned `gamma`; RBF can struggle if many noise features dilute distances | `kernel='linear'` |
| **Needs Labels** | Yes (`y` continuous array) | — |
| **Toolkit Recipe Name** | `numeric_scaled` or `categorical_onehot` | `build_preprocessor` |
| **Common Data Mistakes** | Leaving `C=1.0` when $y$ has std $\gg 1$ (e.g., housing prices in \$100k), forgetting `StandardScaler`, using RBF SVR on $n=200\text{k}$ | [Common Mistakes](../02-preprocessing-toolkit/15-common-preprocessing-mistakes.md) |

---

## 4. How to Use It (Toolkit Call)

1. Define `ColumnRoles` and split into train/val/test sets.
2. Build `"numeric_scaled"` (mandatory for kernel distances).
3. Pass `"svr"` to `build_training_pipeline`, tuning `C` (especially if `std(y) > 1`, try `C=10.0` or `100.0`) and `gamma`.
4. Evaluate with `evaluate_regression`.

```python
from ml_toolkit import build_preprocessor, build_training_pipeline, evaluate_regression
prep = build_preprocessor("numeric_scaled", roles)
pipe = build_training_pipeline(prep, "svr", C=10.0).fit(X_train, y_train)
metrics = evaluate_regression(y_test, pipe.predict(X_test))
```

**Observed Output (scratch-verified on `load_diabetes`, $n=442, p=10$, 70/15/15 split, `seed=42`, `C=10.0`):**

| Metric | Value |
| :--- | :---: |
| Test RMSE | `54.45` |
| Test MAE | `43.64` |
| Test $R^2$ | `0.457` |

---

## 5. What It Produces (Outputs & Artifacts)
- **Predictions:** Continuous 1D array `y_pred` of shape `(n_samples,)`.
- **Fitted Attributes:**
  - `support_vectors_`: subset of training points that lie on or outside the $\epsilon$-tube.
  - `dual_coef_`: signed Lagrange multipliers $\alpha_i - \alpha_i^*$ for each support vector.
  - `intercept_`: bias scalar $b$.
- **Post-Processing:** Wrap residuals with [`conformal_residual_interval`](../13-postprocessing-toolkit/05-confidence-and-prediction-intervals.md) for calibrated prediction intervals.

---

## 6. Key Hyperparameters
> Defaults verified against `E:\Learning\ML-scratch\registry_params.json` (`scikit-learn 1.9.1`).

| Parameter | Meaning | Default | Typical Range | Effect When Increased | Tune-First Priority |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `C` | Penalty weight on errors outside $\epsilon$-tube | `1.0` | `0.1` to `1000.0` (scale with `std(y)`) | Tighter fit to data, lower bias, higher variance | **High** |
| `epsilon` | Half-width of the no-penalty tube around $f(\mathbf{x})$ | `0.1` | `0.01` to `1.0 * std(y)` | Fewer support vectors, smoother/flatter fit | **High** |
| `gamma` | RBF/poly/sigmoid kernel inverse width | `'scale'` | `'scale'`, `'auto'`, `1e-3` to `1.0` | Narrower local bumps; too large overfits every point | **High** |
| `kernel` | Similarity kernel function | `'rbf'` | `'rbf'`, `'linear'`, `'poly'` | `'linear'` is faster and extrapolates linearly | Medium |
| `degree` | Degree when `kernel='poly'` | `3` | `2` to `4` | Higher-order polynomial interactions | Low |
| `cache_size` | Kernel matrix cache in MB | `200` | `200` to `2000` | Speeds up training on medium $n$ | Operational |

---

## 7. Evaluation & Diagnostics
- **Primary Metrics:** RMSE, MAE, $R^2$ ([`00-metrics-by-task.md`](../14-evaluation-toolkit/00-metrics-by-task.md)).
- **Diagnostic Checks:**
  - **Support vector ratio (`len(svr.support_) / len(X_train)`):** If near `100%`, `epsilon` is too small or `C`/`gamma` are poorly scaled; if near `0%`, `epsilon` is wider than your target range and the model predicts a flat constant!

### Hand-Worked Numeric Example ($\epsilon$-Insensitive Loss)
Suppose $\epsilon = 1.0$, $C = 2.0$, and a model predicts $\hat{y} = [10.0, 10.5, 13.0]$ for true $y = [10.0, 11.2, 10.0]$.
1. **Point 1:** $|y_1 - \hat{y}_1| = |10.0 - 10.0| = 0.0 \le 1.0 \implies \text{loss} = 0$ (inside tube, not a support vector).
2. **Point 2:** $|y_2 - \hat{y}_2| = |11.2 - 10.5| = 0.7 \le 1.0 \implies \text{loss} = 0$ (still inside tube!).
3. **Point 3:** $|y_3 - \hat{y}_3| = |10.0 - 13.0| = 3.0 > 1.0 \implies \xi_3 = 3.0 - 1.0 = 2.0$.
4. **Total slack penalty:** $C \cdot \xi_3 = 2.0 \times 2.0 = 4.0$ (linear in $\xi_3$, unlike squared error $(3.0)^2 = 9.0$).

---

## 8. Pitfalls & Failure Modes

| Pitfall | Symptom | Root Cause | Fix |
| :--- | :--- | :--- | :--- |
| **`C=1.0` on Large-Scale Target $y$** | Model predicts nearly constant $\bar{y}$ ($R^2 \approx 0$) | When $y \in [0, 500]$, `C=1.0` is tiny relative to target scale | Scale `C` proportionally to `std(y)` (e.g., `C=10–100`) or use `TransformedTargetRegressor` |
| **Unscaled Features** | Poor accuracy even after tuning `C` | RBF distances collapse along large-range features | Always use `numeric_scaled` (`StandardScaler`) |
| **Very Slow Fit on $n > 50\text{k}$** | Training hangs for minutes/hours | Libsvm QP solver scales as $O(n^2\text{–}n^3)$ | Use `LinearSVR`, Nystroem + `Ridge`, or `hist_gbr` |
| **Overfitting with Huge `gamma`** | Train $R^2 = 0.99$, Test $R^2 = 0.05$ | Narrow Gaussian bumps memorize each training point | Decrease `gamma` or use `'scale'` |

---

## 9. Comparison with Nearest Alternatives

| Dimension | SVR (RBF) | Gaussian Process (`gpr`) | Polynomial + Ridge |
| :--- | :--- | :--- | :--- |
| **Loss Function** | $\epsilon$-insensitive (sparse, outlier-robust) | Squared error (Gaussian likelihood) | Squared error |
| **Native Uncertainty** | No | Yes (exact posterior std) | No |
| **Training Scaling** | $O(n^2\text{–}n^3)$ | $O(n^3)$ | $O(n P^2)$ |
| **Outlier Robustness** | High | Low | Low |

---

## 10. Interview Questions

<details>
<summary>1. [Basic] What is the epsilon-insensitive tube in SVR?</summary>

- **Concise Answer:** It is a band of width $\pm \epsilon$ around the predicted curve $f(\mathbf{x})$ inside which errors incur **zero** penalty. Only points outside or on the boundary of this tube contribute to the loss and become support vectors.
- **Go Deeper:** Larger $\epsilon$ produces sparser models (fewer support vectors) and faster inference, at the cost of ignoring fine-grained target variations smaller than $\epsilon$.
- **Common Trap:** Thinking `epsilon` is a numerical convergence tolerance (`tol` is the convergence tolerance; `epsilon` is the tube half-width).
</details>

<details>
<summary>2. [Basic] Why is SVR more robust to outliers than OLS or Ridge?</summary>

- **Concise Answer:** Beyond the $\epsilon$-tube, SVR penalizes residuals linearly ($C|\xi|$) rather than quadratically ($e^2$), so an extreme outlier pulls the fitted curve far less than in squared-error regression.
- **Go Deeper:** This is closely related to Huber loss / L1 loss, while still preserving a smooth quadratic penalty on $\mathbf{w}$ in feature space.
- **Common Trap:** Saying SVR is completely immune to outliers — if $C$ is huge, outliers still exert linear pull up to weight $C$.
</details>

<details>
<summary>3. [Intermediate] How do C and gamma interact in an RBF SVR?</summary>

- **Concise Answer:** `gamma` controls the width of each Gaussian kernel (higher `gamma` = sharper, more local bumps). `C` controls the penalty for errors outside the $\epsilon$-tube (higher `C` = less regularization, tighter fit). Increasing both together leads to severe overfitting.
- **Go Deeper:** `gamma='scale'` sets $\gamma = \frac{1}{p \cdot \text{Var}(X)}$, which automatically adapts to feature count $p$ (and equals $1/p$ after `StandardScaler`).
- **Common Trap:** Tuning `C` and `gamma` independently on a linear grid instead of a 2D log-grid.
</details>

<details>
<summary>4. [Intermediate] Why should C or epsilon be adjusted when target y is in the hundreds or thousands?</summary>

- **Concise Answer:** Because `epsilon=0.1` and `C=1.0` are in the units of $y$. If $y \sim 1000 \pm 200$, a tube of `0.1` is negligible and `C=1.0` barely penalizes errors compared to $\|\mathbf{w}\|^2$, causing severe underfitting.
- **Go Deeper:** Either scale $y$ using `TransformedTargetRegressor(regressor=SVR(), transformer=StandardScaler())` or set `C` on the order of `std(y)` and `epsilon` to ~`0.05 * std(y)`.
- **Common Trap:** Scaling `X` but forgetting that `SVR`'s `C` and `epsilon` also depend on the scale of `y`.
</details>

<details>
<summary>5. [Advanced] How can you scale kernel SVR ideas to n = 500,000 rows?</summary>

- **Concise Answer:** Replace exact `SVR(kernel='rbf')` with explicit random/Nystroem kernel feature maps (`Nystroem` or `RBFSampler`) followed by `LinearSVR` or `SGDRegressor(loss='epsilon_insensitive')`, which trains in $O(n \cdot D)$ time instead of $O(n^2\text{–}n^3)$.
- **Go Deeper:** `Nystroem(n_components=300)` approximates the $n \times n$ kernel matrix with a rank-300 factorization.
- **Common Trap:** Running exact `SVR` on 500k rows and waiting hours for libsvm to allocate a massive kernel cache.
</details>

---

## 11. Further Reading
- [scikit-learn SVR Documentation](https://scikit-learn.org/stable/modules/generated/sklearn.svm.SVR.html)
- [scikit-learn Support Vector Machines User Guide](https://scikit-learn.org/stable/modules/svm.html#regression)

---

**Navigation:** [Prev: Gradient Boosting Regressors](./06-gradient-boosting-regressors.md) | [Module Index](./README.md) | [Next: Generalised Linear Models](./08-generalised-linear-models.md)
