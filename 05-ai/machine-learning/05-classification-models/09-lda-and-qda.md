# LDA and QDA (Model Card)

> Gaussian Discriminant Analysis classifiers that model each class as a multivariate Gaussian: Linear Discriminant Analysis (`lda`) shares one covariance matrix across classes (linear boundary + supervised dim reduction), while Quadratic Discriminant Analysis (`qda`) fits a separate covariance per class (curved quadratic boundary).

| Metadata | Value |
| :--- | :--- |
| **Category** | Supervised (Classification — Generative / Discriminant) |
| **Level** | Intermediate |
| **Prerequisites** | [`00-logistic-regression.md`](./00-logistic-regression.md), [`02-naive-bayes.md`](./02-naive-bayes.md) |
| **Time to Read** | 15–20 minutes |
| **Status** | Complete (verified against `scikit-learn 1.9.1`) |
| **Library Baseline** | `scikit-learn 1.9.1` (`LinearDiscriminantAnalysis`, `QuadraticDiscriminantAnalysis`) |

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
- **Core Idea:** Both LDA and QDA model $P(\mathbf{x} \mid y = k) = \mathcal{N}(\boldsymbol{\mu}_k, \boldsymbol{\Sigma}_k)$ and classify via Bayes' rule:
  - **LDA (`lda`):** Assumes a **shared covariance** $\boldsymbol{\Sigma}_k = \boldsymbol{\Sigma}$ across all $K$ classes. The quadratic $\mathbf{x}^\top \boldsymbol{\Sigma}^{-1} \mathbf{x}$ terms cancel, yielding a **linear** decision boundary and an optional supervised projection onto at most $K - 1$ discriminant axes (`transform(X)`).
  - **QDA (`qda`):** Allows **class-specific covariances** $\boldsymbol{\Sigma}_k$, yielding a **quadratic** (parabolic/elliptical) decision boundary at the cost of $O(K d^2)$ parameters.
- **How It Learns (Diagram):**

```mermaid
flowchart LR
    X["Features X, Labels y"] --> M["Estimate Class Means mu_k & Priors pi_k"]
    M --> L["LDA: Shared Covariance Sigma -> Linear Boundary"]
    M --> Q["QDA: Per-Class Sigma_k -> Quadratic Boundary"]
```

- **Hand-Worked Numeric Example (1D LDA):** Suppose 2 classes with equal priors ($0.5, 0.5$), shared variance $\sigma^2 = 1$, $\mu_0 = 0$, $\mu_1 = 4$.
  - LDA log-odds: $\ln\frac{P(y=1 \mid x)}{P(y=0 \mid x)} = \frac{\mu_1 - \mu_0}{\sigma^2} x - \frac{\mu_1^2 - \mu_0^2}{2\sigma^2} + \ln\frac{\pi_1}{\pi_0} = 4x - 8 + 0$.
  - Decision boundary ($4x - 8 = 0$): $x = 2.0$ (midpoint). For $x = 3.0$, log-odds $= 4(3) - 8 = +4 \implies P(y=1 \mid x=3) = \sigma(4) \approx 0.982$.
- **Complexity:** Training $O(N d^2 + d^3)$ (covariance + SVD/inversion), Inference $O(K \cdot d)$ for LDA and $O(K \cdot d^2)$ for QDA.

---

## 2. When to Use (and When NOT to Use)
- **Use When:**
  - Continuous features are roughly Gaussian within each class and feature correlations matter (unlike `GaussianNB`).
  - You want **closed-form** training (no learning rate / iterations) or supervised dimensionality reduction up to $K - 1$ components (`lda.transform(X)`).
  - Classes have noticeably different covariance shapes (use `qda` with `reg_param > 0` when $N$ per class is large enough).
- **Avoid When:**
  - Features are sparse, binary/one-hot, or heavily skewed/multimodal.
  - $d > N_k$ (more features than samples in a class) without covariance shrinkage (`shrinkage='auto'` in LDA or `reg_param > 0` in QDA).

---

## 3. Data It Needs (Inputs & Preprocessing)
> Preprocessing pipelines live in [`../02-preprocessing-toolkit/`](../02-preprocessing-toolkit/README.md).

| Requirement | Detail | Toolkit Helper |
| :--- | :--- | :--- |
| **Task Type** | Binary & multiclass classification (+ supervised dim reduction for LDA) | `get_model("lda")` / `get_model("qda")` |
| **Feature Types** | Continuous numeric | `build_preprocessor(...)` |
| **Min Data Size + Reason** | LDA needs $N > d$; QDA needs $N_k > d$ per class (or regularize covariance) | — |
| **Scaling** | Recommended (not strictly required for unregularized LDA/QDA, **required** when using `shrinkage` or `reg_param`) | `numeric_scaled` |
| **Native NaN** | Not supported — must impute | `SimpleImputer` in recipe |
| **Native Categoricals** | Not supported — encode first (avoid high-dim sparse OHE) | `categorical_onehot` |
| **Outlier Sensitivity** | **High** — outliers distort sample means $\boldsymbol{\mu}_k$ and covariance matrices $\boldsymbol{\Sigma}_k$ | Outlier clipping / scaling |
| **Class Imbalance Sensitivity** | Moderate — controlled by `priors` (default empirical) | `priors` |
| **Multicollinearity Sensitivity** | **High** — collinear features make $\boldsymbol{\Sigma}$ singular; use `solver='lsqr', shrinkage='auto'` in LDA or `reg_param > 0` in QDA | `shrinkage` / `reg_param` |
| **High-Dim Behavior** | Poor without shrinkage; strong with `solver='lsqr', shrinkage='auto'` (Ledoit-Wolf) | `shrinkage='auto'` |
| **Needs Labels** | Yes | — |
| **Toolkit Recipe Name** | `numeric_scaled` | `build_preprocessor` |
| **Common Data Mistakes** | Fitting QDA with collinear features and `reg_param=0.0` (singular covariance warning); using LDA on sparse TF-IDF | Use `reg_param > 0` / `shrinkage='auto'` |

---

## 4. How to Use It (Toolkit Call)

1. Preprocess continuous features with `numeric_scaled`.
2. Choose `"lda"` (or `"qda"`, where `ml_toolkit` sets `reg_param=0.1` to prevent singular covariances).
3. Fit and evaluate; for LDA, optionally call `pipe.named_steps["model"].transform(X)` for supervised $K-1$ projections.

```python
from ml_toolkit import build_preprocessor, build_training_pipeline, evaluate_classification
prep = build_preprocessor("numeric_scaled", roles)
pipe = build_training_pipeline(prep, "lda", solver="lsqr", shrinkage="auto")
pipe.fit(X_train, y_train)
metrics = evaluate_classification(y_test, pipe.predict(X_test), pipe.predict_proba(X_test))
```

---

## 5. What It Produces (Outputs & Artifacts)
- **Predictions:** `predict(X)` returns `(N,)` class labels; `predict_proba(X)` returns `(N, K)` Gaussian posterior probabilities.
- **Learned Artifacts:**
  - `lda`: `means_` `(K, d)`, `coef_`, `intercept_`, `scalings_`, `explained_variance_ratio_`. Also supports `transform(X)` to project onto $\le K - 1$ axes.
  - `qda`: `means_`, `rotations_`, `scalings_`, `priors_`.
- **Calibration / Uncertainty:** Well-calibrated **only** if the Gaussian assumptions hold; otherwise probabilities can be overconfident. Check [`../13-postprocessing-toolkit/02-probability-calibration.md`](../13-postprocessing-toolkit/02-probability-calibration.md).

---

## 6. Key Hyperparameters
> Defaults verified from `scikit-learn 1.9.1` (`registry_params.json`). Note: `ml_toolkit` sets `reg_param=0.1` for `qda`.

| Model | Parameter | Default | Typical Range | Effect When Changed | Priority |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `lda` | `solver` | `'svd'` | `'svd'`, `'lsqr'`, `'eigen'` | `'lsqr'`/`'eigen'` enable `shrinkage` for collinear/high-$d$ data | **Tune first** |
| `lda` | `shrinkage` | `None` | `None`, `'auto'`, `0.0`–`1.0` | Shrinks $\boldsymbol{\Sigma}$ toward diagonal; `'auto'` uses Ledoit-Wolf | **Tune first** |
| `lda` | `n_components` | `None` | `1` to `min(d, K-1)` | Number of axes kept by `transform(X)` | Medium |
| `qda` | `reg_param` | `0.0` | `0.05`–`0.5` | Blends $\boldsymbol{\Sigma}_k$ toward identity matrix, preventing singular covariances | **Tune first** |
| Both | `priors` | `None` | `None` or array | Overrides empirical class priors | Low |

---

## 7. Evaluation & Diagnostics
- **Primary Metrics:** Accuracy, Macro-F1, ROC-AUC, Log-Loss; see [`../14-evaluation-toolkit/00-metrics-by-task.md`](../14-evaluation-toolkit/00-metrics-by-task.md).
- **Diagnostic Checks:** Watch for `LinAlgWarning: Variables are collinear` in QDA (fix by increasing `reg_param`); compare LDA vs QDA on CV to test if per-class covariances actually help.

---

## 8. Pitfalls & Failure Modes

| Pitfall | Symptom | Root Cause | Fix |
| :--- | :--- | :--- | :--- |
| Collinear features in QDA | `Variables are collinear` warning, wild test scores | $\boldsymbol{\Sigma}_k$ is singular when `reg_param=0.0` | Increase `reg_param` (e.g., `0.1`–`0.5`) or use `lda` |
| `shrinkage` error in LDA | `NotImplementedError: shrinkage not supported` | Used `solver='svd'` with `shrinkage` | Switch to `solver='lsqr'` |
| Non-Gaussian / skewed data | Poor accuracy & bad calibration | Outliers/skewness distort Gaussian mean & covariance | Apply power/log transform or switch to `logistic_regression` |
| Asking LDA for $> K-1$ components | `ValueError` | Rank of between-class scatter matrix is at most $K - 1$ | Set `n_components <= min(d, K - 1)` |

---

## 9. Comparison with Nearest Alternatives

| Dimension | LDA (`lda`) | QDA (`qda`) | GaussianNB (`gaussian_nb`) | Logistic Regression |
| :--- | :--- | :--- | :--- | :--- |
| **Covariance Assumption** | Shared full $\boldsymbol{\Sigma}$ | Per-class full $\boldsymbol{\Sigma}_k$ | Per-class diagonal (independent) | None (discriminative) |
| **Decision Boundary** | Linear | Quadratic | Quadratic (axis-aligned) | Linear |
| **Param Count** | $O(K d + d^2)$ | $O(K d^2)$ | $O(K d)$ | $O(K d)$ |
| **Supervised Dim Reduction** | Yes ($\le K - 1$) | No | No | No |

---

## 10. Interview Questions

<details>
<summary>1. [Basic] What is the key mathematical difference between LDA and QDA?</summary>

- **Concise Answer:** LDA assumes all classes share a single covariance matrix ($\boldsymbol{\Sigma}_k = \boldsymbol{\Sigma}$), producing a **linear** boundary. QDA estimates a separate covariance matrix $\boldsymbol{\Sigma}_k$ per class, producing a **quadratic** boundary.
- **Go Deeper:** QDA is more flexible (lower bias) but estimates $K$ times as many covariance parameters (higher variance), so it needs more samples per class or `reg_param > 0`.
- **Common Trap:** Thinking LDA and QDA are unsupervised like PCA.
</details>

<details>
<summary>2. [Basic] Why can LDA project data to at most $K - 1$ dimensions?</summary>

- **Concise Answer:** LDA maximizes between-class scatter relative to within-class scatter. The $K$ class centroids span at most a $(K - 1)$-dimensional subspace (e.g., 2 points define a line, 3 points define a plane), so the between-class scatter matrix has rank $\le \min(d, K - 1)$.
- **Go Deeper:** For binary classification ($K = 2$), LDA projects onto a single 1D line!
- **Common Trap:** Trying to use `LDA(n_components=5)` on a 3-class problem.
</details>

<details>
<summary>3. [Intermediate] Compare LDA vs Logistic Regression for linear classification.</summary>

- **Concise Answer:** Both produce linear decision boundaries, but LDA is **generative** (assumes Gaussian class-conditionals with shared covariance) while Logistic Regression is **discriminative** (directly optimizes conditional log-loss without distribution assumptions).
- **Go Deeper:** When features are truly Gaussian, LDA is slightly more statistically efficient (needs fewer samples); when features are non-Gaussian, skewed, or binary, Logistic Regression is much more robust.
- **Common Trap:** Assuming LDA is always better because it uses covariance — it fails badly when outliers or non-Gaussianity break $\mathcal{N}(\boldsymbol{\mu}_k, \boldsymbol{\Sigma})$.
</details>

<details>
<summary>4. [Intermediate] How does `shrinkage` in LDA (and `reg_param` in QDA) fix the $d > N$ problem?</summary>

- **Concise Answer:** When $d > N$, the sample covariance matrix is rank-deficient (singular) and cannot be inverted. Shrinkage blends the sample covariance toward a diagonal/identity matrix: $(1 - \gamma)\hat{\boldsymbol{\Sigma}} + \gamma \mathbf{D}$, making it well-conditioned and invertible.
- **Go Deeper:** Notice that as `reg_param` $\to 1$ in QDA, the off-diagonal covariances shrink toward a scaled identity, bridging QDA toward spherical/diagonal Gaussian classifiers.
- **Common Trap:** Leaving `solver='svd'` when trying to pass `shrinkage='auto'`.
</details>

<details>
<summary>5. [Advanced] Compare PCA vs LDA for dimensionality reduction.</summary>

- **Concise Answer:** PCA is **unsupervised** and finds orthogonal directions maximizing total feature variance. LDA is **supervised** and finds directions maximizing class separability (ratio of between-class to within-class variance).
- **Go Deeper:** If the direction of largest variance is perpendicular to the class-separating direction, PCA will discard the signal while LDA will capture it.
- **Common Trap:** Fitting LDA on the full dataset before train/test splitting — because LDA uses `y`, fitting it before splitting leaks label information!
</details>

---

## 11. Further Reading
- [scikit-learn Linear & Quadratic Discriminant Analysis](https://scikit-learn.org/stable/modules/lda_qda.html)

---

**Navigation:** [Prev: 08 — Voting and Stacking](./08-voting-and-stacking.md) | [Module Index](./README.md) | [Next: 10 — MLP Classifier](./10-mlp-classifier.md)
