# Gaussian Process Regression (`gpr`) (Model Card)

> Non-parametric Bayesian kernel regressor that places a Gaussian distribution over functions, yielding both smooth mean predictions and exact analytical uncertainty estimates ($\hat{\mu}, \hat{\sigma}$).

| Metadata | Value |
| :--- | :--- |
| **Category** | Supervised (Regression / Bayesian Kernel Method) |
| **Level** | Advanced |
| **Prerequisites** | [SVR](./07-svr.md), [Confidence & Prediction Intervals](../13-postprocessing-toolkit/05-confidence-and-prediction-intervals.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete (verified in `E:\Learning\ML-scratch`) |
| **Library Baseline** | `scikit-learn 1.9.1` (`GaussianProcessRegressor`), Python `3.14.0` |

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
- **Core Idea:** A Gaussian Process (GP) defines a prior over functions $f(\mathbf{x}) \sim \mathcal{GP}(m(\mathbf{x}), k(\mathbf{x}, \mathbf{x}'))$, where any finite collection of function values has a joint multivariate Gaussian distribution. Given noisy observations $\mathbf{y} = f(\mathbf{X}) + \epsilon$ ($\epsilon \sim \mathcal{N}(0, \alpha \mathbf{I})$), conditioning on $(\mathbf{X}, \mathbf{y})$ yields a **closed-form Gaussian posterior** at any test point $\mathbf{x}_*$:
  $$\mu_* = \mathbf{k}_*^\top (\mathbf{K} + \alpha \mathbf{I})^{-1} \mathbf{y}, \qquad \sigma_*^2 = k(\mathbf{x}_*, \mathbf{x}_*) - \mathbf{k}_*^\top (\mathbf{K} + \alpha \mathbf{I})^{-1} \mathbf{k}_*$$
  Notice that near training points, $\sigma_*$ shrinks; far from training data, $\sigma_*$ smoothly grows back to the prior standard deviation!
- **How It Learns (Diagram):**

```mermaid
flowchart LR
    X["Scaled Features X"] --> K["Kernel Matrix K(X, X) + alpha*I"]
    K --> MLL["Optimize Kernel Hyperparams via Log Marginal Likelihood"]
    MLL --> POST["Posterior Mean mu_* and Std sigma_*"]
```

- **Complexity:** Training $O(n^3)$ per optimizer step (Cholesky decomposition of $n \times n$ matrix $\mathbf{K}$); Inference $O(n)$ for mean $\mu_*$ and $O(n^2)$ for variance $\sigma_*^2$; Memory $O(n^2)$.

---

## 2. When to Use (and When NOT to Use)
- **Use When:**
  - Dataset is **small** ($n \le 5{,}000$, ideally $n \le 2{,}000$) and **calibrated epistemic uncertainty** is critical (e.g., Bayesian hyperparameter optimization, active learning, scientific/engineering surrogates).
  - The underlying function is smooth and continuous.
- **Avoid When:**
  - Dataset is large ($n > 10{,}000$) — exact Cholesky scales as $O(n^3)$ time and $O(n^2)$ RAM ($n=50\text{k}$ needs ~20 GB just for one matrix).
  - Target has sharp discontinuities or high-dimensional sparse categoricals (use [Gradient Boosting](./06-gradient-boosting-regressors.md)).
  - You leave `kernel=None` on noisy data without adding a `WhiteKernel` or setting `alpha >= 1e-2` (the default `alpha=1e-10` assumes nearly noiseless observations!).

---

## 3. Data It Needs (Inputs & Preprocessing)
> Preprocessing pipelines live in [`02-preprocessing-toolkit`](../02-preprocessing-toolkit/14-which-model-needs-which-preprocessing.md) — do not duplicate boilerplate here.

| Requirement | Detail | Toolkit Helper |
| :--- | :--- | :--- |
| **Task Type** | Continuous regression with uncertainty ($y \in \mathbb{R}$) | `evaluate_regression` |
| **Feature Types** | Low-to-moderate dimensional numeric features ($p \lesssim 30$) | `ColumnRoles` |
| **Minimum Data Size + Reason** | Excels on tiny data ($n = 15\text{–}1000$); impractical above $n \approx 5\text{k–}10\text{k}$ due to $O(n^3)$ | `split_train_val_test` |
| **Feature Scaling** | **Strictly required** — isotropic kernels (default RBF) use a single length-scale across all features | `numeric_scaled` |
| **Native Missing Values (`NaN`)** | Not supported — must impute before fitting | `SimpleImputer` (in recipe) |
| **Native Categoricals** | Not supported — one-hot encode low-cardinality columns | `categorical_onehot` |
| **Outlier Sensitivity** | **High** — Gaussian likelihood assumes normal noise; outliers distort length-scales and $\sigma_*$ | [Outliers](../02-preprocessing-toolkit/04-outliers.md) |
| **Class Imbalance Sensitivity** | N/A for classes; sparse regions automatically receive high predictive uncertainty $\sigma_*$ | — |
| **Multicollinearity Sensitivity** | **Low** — kernel matrix inversion is stabilized by `alpha * I` nugget | — |
| **High-Dimensional Behavior ($p \gg n$)** | Poor with isotropic RBF; ARD (`length_scale=np.ones(p)`) helps up to $p \approx 30$ | ARD RBF kernel |
| **Needs Labels** | Yes (`y` continuous array) | — |
| **Toolkit Recipe Name** | `numeric_scaled` | `build_preprocessor` |
| **Common Data Mistakes** | Leaving `alpha=1e-10` on noisy data (overfits noise), leaving `normalize_y=False` when $\bar{y} \neq 0$, running on $n > 10\text{k}$ | [Common Mistakes](../02-preprocessing-toolkit/15-common-preprocessing-mistakes.md) |

---

## 4. How to Use It (Toolkit Call)

1. Define `ColumnRoles` and split into train/val/test sets (ensure $n_{\text{train}} \le 5{,}000$).
2. Build `"numeric_scaled"` (`StandardScaler`).
3. Pass `"gpr"` with `normalize_y=True` (centers $y$ around 0) and a noise nugget `alpha=1e-2` (or a `WhiteKernel` inside `kernel`) to `build_training_pipeline`.
4. Call `pipe.named_steps["model"].predict(prep.transform(X_test), return_std=True)` when you need both $\hat{\mu}$ and $\hat{\sigma}$.

```python
from ml_toolkit import build_preprocessor, build_training_pipeline, evaluate_regression
prep = build_preprocessor("numeric_scaled", roles)
pipe = build_training_pipeline(prep, "gpr", alpha=1e-2, normalize_y=True, random_state=42).fit(X_train, y_train)
metrics = evaluate_regression(y_test, pipe.predict(X_test))
```

**Observed Output (scratch-verified on `load_diabetes`, $n=442, p=10$, 70/15/15 split, `seed=42`, `alpha=1e-2, normalize_y=True`):**

| Metric | Value |
| :--- | :---: |
| Test RMSE | `60.11` |
| Test MAE | `49.72` |
| Test $R^2$ | `0.339` |

---

## 5. What It Produces (Outputs & Artifacts)
- **Predictions:**
  - `predict(X)` returns posterior mean $\mu_*$ of shape `(n_samples,)`.
  - `predict(X, return_std=True)` returns `(y_mean, y_std)` — exact Gaussian predictive mean and standard deviation per point!
  - `predict(X, return_cov=True)` returns full `(n_samples, n_samples)` posterior covariance matrix.
- **Fitted Attributes:**
  - `kernel_`: optimized kernel with learned length-scale and amplitude hyperparameters.
  - `log_marginal_likelihood_value_`: log marginal likelihood (used for Bayesian model comparison).
  - `alpha_`: dual weights $(\mathbf{K} + \alpha \mathbf{I})^{-1} \mathbf{y}$.
- **Post-Processing:** Check empirical interval coverage of `y_mean ± 1.96 * y_std` (95% Gaussian interval) and calibrate with [`05-confidence-and-prediction-intervals.md`](../13-postprocessing-toolkit/05-confidence-and-prediction-intervals.md) if residuals are non-Gaussian.

---

## 6. Key Hyperparameters
> Defaults verified against `E:\Learning\ML-scratch\registry_params.json` (`scikit-learn 1.9.1`).

| Parameter | Meaning | Default | Typical Range | Effect When Increased | Tune-First Priority |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `kernel` | Prior covariance function | `None` (`1.0 * RBF(1.0)`) | `RBF`, `Matern(nu=1.5/2.5)`, `+ WhiteKernel()` | `Matern` allows rougher functions than `RBF` | **High** |
| `alpha` | Diagonal noise variance added to $\mathbf{K}$ | `1e-10` | `1e-4` to `1.0` (or learn via `WhiteKernel`) | Smoother fit, prevents interpolating noisy targets | **High** |
| `normalize_y` | Subtract mean (and scale std) of `y` before fit | `False` | `True` (recommended when $\bar{y} \neq 0$) | Prevents prior-mean-zero bias on shifted targets | **High** |
| `n_restarts_optimizer` | Random restarts for L-BFGS kernel optimization | `0` | `3` to `10` | Avoids bad local optima of log marginal likelihood | Medium |
| `optimizer` | Optimizer for kernel hyperparameters | `'fmin_l_bfgs_b'` | `'fmin_l_bfgs_b'` or `None` | `None` fixes kernel hyperparameters without tuning | Low |

---

## 7. Evaluation & Diagnostics
- **Primary Metrics:** RMSE, MAE, $R^2$, plus **Negative Log Predictive Density (NLPD)** to evaluate uncertainty quality ([`00-metrics-by-task.md`](../14-evaluation-toolkit/00-metrics-by-task.md)).
- **Diagnostic Checks:**
  - **Standardized residuals $z_i = (y_i - \mu_i) / \sigma_i$:** For a well-calibrated GP, ~95% of $z_i$ should lie in $[-1.96, +1.96]$.
  - **Inspect `gpr.kernel_`:** If `length_scale` hits a lower bound (`1e-5`), the GP is overfitting noise (raise `alpha` or add `WhiteKernel`).

### Hand-Worked Numeric Example
Suppose we have 1 training point $(x_1 = 0, y_1 = 2)$, prior mean $0$, RBF kernel $k(x, x') = \exp\big(-\frac{1}{2}(x - x')^2\big)$, and noise $\alpha = 0$ (noiseless).
1. Training matrix $\mathbf{K} = [k(0, 0)] = [1.0]$.
2. **Test point near training data ($x_* = 0$):**
   $k_* = k(0, 0) = 1.0 \implies \mu_* = 1.0(1.0)^{-1}(2) = 2.0$, and $\sigma_*^2 = 1.0 - 1.0(1.0)^{-1}(1.0) = 0.0$ (zero uncertainty!).
3. **Test point far from training data ($x_* = 3$):**
   $k_* = \exp(-4.5) \approx 0.011 \implies \mu_* = 0.011(2) = 0.022$ (reverts to prior mean $0$), and $\sigma_*^2 = 1.0 - 0.011^2 \approx 0.9999$ (full prior uncertainty $\sigma_* \approx 1.0$).

---

## 8. Pitfalls & Failure Modes

| Pitfall | Symptom | Root Cause | Fix |
| :--- | :--- | :--- | :--- |
| **`alpha=1e-10` on Noisy Targets** | Perfect train fit, terrible test RMSE, `length_scale -> 1e-5` | Tiny `alpha` forces GP to interpolate every noisy label | Set `alpha=1e-2`–`0.5` or add `WhiteKernel()` to `kernel` |
| **`normalize_y=False` on Non-Zero Mean $y$** | Predictions collapse toward `0` far from training points | GP prior mean is `0` | Always set `normalize_y=True` when $\bar{y} \neq 0$ |
| **Memory/Time Blowup ($n > 10\text{k}$)** | `MemoryError` or multi-minute fit | $O(n^2)$ matrix + $O(n^3)$ Cholesky | Subsample, use inducing-point Sparse GP (GPyTorch), or use `hist_gbr` |
| **Local Optima in Kernel Fit** | Suboptimal `length_scale` | Log marginal likelihood is non-convex | Set `n_restarts_optimizer=5` |

---

## 9. Comparison with Nearest Alternatives

| Dimension | Gaussian Process (`gpr`) | SVR (RBF) | Ridge Regression |
| :--- | :--- | :--- | :--- |
| **Analytical Uncertainty ($\sigma_*$)** | **Yes (exact posterior)** | No | No (only homoscedastic OLS approx) |
| **Sample Size Sweet Spot** | $n \le 2{,}000$ | $n \le 20{,}000$ | Any $n$ |
| **Hyperparameter Tuning** | Automatic via marginal likelihood | Manual CV grid (`C`, `gamma`, `epsilon`) | Fast CV (`RidgeCV`) |
| **Outlier Robustness** | Low | High | Low |

---

## 10. Interview Questions

<details>
<summary>1. [Basic] What does a Gaussian Process predict that standard regressors like Ridge or Random Forest don't?</summary>

- **Concise Answer:** A GP outputs a full Gaussian predictive distribution $\mathcal{N}(\mu_*, \sigma_*^2)$ at every test point, where $\sigma_*$ automatically grows in regions far from training data (epistemic uncertainty) and shrinks near observed points.
- **Go Deeper:** This makes GPs the backbone of **Bayesian Optimization** (e.g., Optuna/BoTorch acquisition functions like Expected Improvement or UCB).
- **Common Trap:** Thinking `RandomForestRegressor` tree-std gives the same thing — tree variance only measures ensemble disagreement on seen regions and doesn't revert to a calibrated prior far from data.
</details>

<details>
<summary>2. [Basic] Why does exact GPR scale as O(n^3) in training time?</summary>

- **Concise Answer:** Evaluating the log marginal likelihood and solving $(\mathbf{K} + \alpha\mathbf{I})^{-1}\mathbf{y}$ requires Cholesky decomposition of the dense $n \times n$ kernel matrix $\mathbf{K}$, which takes $O(n^3)$ FLOPs and $O(n^2)$ memory.
- **Go Deeper:** Sparse/inducing-point GPs (e.g., SVGP with $m \ll n$ inducing points) reduce this to $O(n m^2)$ (available in GPyTorch/GPflow, not built into `scikit-learn`).
- **Common Trap:** Trying to fit `GaussianProcessRegressor` on 100,000 rows in `scikit-learn`.
</details>

<details>
<summary>3. [Intermediate] How does GPR tune kernel hyperparameters (like length_scale) without cross-validation?</summary>

- **Concise Answer:** It maximizes the **log marginal likelihood** $\log p(\mathbf{y} \mid \mathbf{X}, \theta) = -\frac{1}{2}\mathbf{y}^\top \mathbf{K}_y^{-1}\mathbf{y} - \frac{1}{2}\log|\mathbf{K}_y| - \frac{n}{2}\log 2\pi$, which naturally balances data fit (first term) against model complexity (log-determinant Occam's razor term).
- **Go Deeper:** Because $\log p(\mathbf{y} \mid \mathbf{X}, \theta)$ has an automatic complexity penalty, GPs can tune multiple length-scales (ARD) without needing a separate validation split.
- **Common Trap:** Forgetting `n_restarts_optimizer > 0` — the marginal likelihood can have poor local optima.
</details>

<details>
<summary>4. [Intermediate] Why is the Matérn kernel often preferred over RBF in real-world engineering problems?</summary>

- **Concise Answer:** The RBF kernel assumes infinitely differentiable ($C^\infty$) functions, which is unrealistically smooth for many physical or hyperparameter-tuning surfaces. `Matern(nu=2.5)` or `Matern(nu=1.5)` models once- or twice-differentiable functions, fitting realistic slopes better.
- **Go Deeper:** As $\nu \to \infty$, the Matérn kernel converges to the RBF kernel; at $\nu = 0.5$, it is the exponential kernel (Ornstein-Uhlenbeck process, continuous but non-differentiable).
- **Common Trap:** Using default `RBF` on step-like or rough data without testing `Matern`.
</details>

<details>
<summary>5. [Advanced] What is the difference between setting alpha=0.1 vs. adding WhiteKernel(noise_level=0.1)?</summary>

- **Concise Answer:** Passing a scalar `alpha=0.1` fixes the observation noise variance during optimization, whereas adding `+ WhiteKernel()` treats the noise level as a learnable hyperparameter optimized via the log marginal likelihood (and includes noise variance in `return_std=True`).
- **Go Deeper:** Keeping a tiny `alpha=1e-10` alongside `WhiteKernel()` ensures numerical stability if `WhiteKernel` optimizes toward very small noise.
- **Common Trap:** Leaving both `alpha=1e-10` and no `WhiteKernel` on noisy data, causing extreme overfitting.
</details>

---

## 11. Further Reading
- [scikit-learn GaussianProcessRegressor Documentation](https://scikit-learn.org/stable/modules/generated/sklearn.gaussian_process.GaussianProcessRegressor.html)
- [scikit-learn Gaussian Processes User Guide](https://scikit-learn.org/stable/modules/gaussian_process.html)
- [Rasmussen & Williams — Gaussian Processes for Machine Learning](https://gaussianprocess.org/gpml/)

---

**Navigation:** [Prev: Quantile Regression](./09-quantile-regression.md) | [Module Index](./README.md) | [Next: Classification Models](../05-classification-models/README.md)
