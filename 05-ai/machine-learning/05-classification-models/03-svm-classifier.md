# Support Vector Classifier — SVC (Model Card)

> A maximum-margin classifier that finds the separating hyperplane with the widest margin between classes, using kernel functions (like RBF) to model complex non-linear boundaries.

| Metadata | Value |
| :--- | :--- |
| **Category** | Supervised (Classification — Margin / Kernel) |
| **Level** | Intermediate |
| **Prerequisites** | [`../02-preprocessing-toolkit/05-scaling-and-transforms.md`](../02-preprocessing-toolkit/05-scaling-and-transforms.md) |
| **Time to Read** | 18–22 minutes |
| **Status** | Complete (verified against `scikit-learn 1.9.1`) |
| **Library Baseline** | `scikit-learn 1.9.1` (`sklearn.svm.SVC`) |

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
- **Core Idea:** SVC maximizes the geometric margin $\frac{2}{\|\mathbf{w}\|_2}$ between classes while allowing soft-margin violations $\xi_i$ controlled by $C$:
  $$\min_{\mathbf{w}, b, \xi} \frac{1}{2}\|\mathbf{w}\|_2^2 + C \sum_{i=1}^N \xi_i \quad \text{s.t. } y_i(\mathbf{w}^\top \phi(\mathbf{x}_i) + b) \ge 1 - \xi_i, \; \xi_i \ge 0$$
  Using the **kernel trick** $K(\mathbf{x}_i, \mathbf{x}_j) = \phi(\mathbf{x}_i)^\top \phi(\mathbf{x}_j)$ (default RBF: $\exp(-\gamma \|\mathbf{x}_i - \mathbf{x}_j\|^2)$), SVC learns non-linear boundaries without explicitly computing $\phi(\mathbf{x})$. Only points on or inside the margin (**support vectors**) have non-zero dual weights $\alpha_i$.
- **How It Learns (Diagram):**

```mermaid
flowchart LR
    X["Scaled Features X"] --> K["Kernel Matrix K(x_i, x_j)"]
    K --> QP["Solve Dual QP for Support Vectors"]
    QP --> M["Max-Margin Boundary w^T phi(x) + b = 0"]
    M --> Y["Signed Margin Score & Class"]
```

- **Hand-Worked Numeric Example (Linear Margin):** Suppose $\mathbf{w} = [1, 1]^\top, b = -3$.
  - Margin width is $\frac{2}{\|\mathbf{w}\|_2} = \frac{2}{\sqrt{1^2 + 1^2}} = \sqrt{2} \approx 1.414$.
  - For a positive point $\mathbf{x}_+ = [3, 2]^\top$ ($y=+1$): $f(\mathbf{x}_+) = 1(3) + 1(2) - 3 = +2 \ge 1$, so hinge loss $\max(0, 1 - 1\cdot 2) = 0$ (outside margin, not a support vector).
  - For a point $\mathbf{x}_m = [2, 1.5]^\top$ ($y=+1$): $f(\mathbf{x}_m) = 2 + 1.5 - 3 = +0.5 < 1$, so slack $\xi = 1 - 0.5 = 0.5$ (inside margin, becomes a support vector).
- **Complexity:** Training $O(N^2 d)$ to $O(N^3 d)$ (quadratic/cubic in $N$), Inference $O(N_{\text{sv}} \cdot d)$, Memory $O(N_{\text{sv}} \cdot d)$ plus kernel cache.

---

## 2. When to Use (and When NOT to Use)
- **Use When:**
  - Small-to-medium datasets ($N \le 20\text{k}$) with smooth, complex non-linear boundaries or high-dimensional continuous features ($d$ large, $N$ moderate).
  - Outliers far from the boundary should not pull the decision surface.
- **Avoid When:**
  - Large datasets ($N > 50\text{k}$) where kernel `SVC` becomes prohibitively slow (use `LinearSVC` or `hist_gbc` instead).
  - Calibrated probabilities are required out-of-the-box without an extra calibration step.

---

## 3. Data It Needs (Inputs & Preprocessing)
> Preprocessing pipelines live in [`../02-preprocessing-toolkit/`](../02-preprocessing-toolkit/README.md).

| Requirement | Detail | Toolkit Helper |
| :--- | :--- | :--- |
| **Task Type** | Binary & multiclass classification (internal OvO) | `get_model("svc")` |
| **Feature Types** | Dense numeric or scaled encoded categoricals | `build_preprocessor(...)` |
| **Min Data Size + Reason** | Works well on small $N$ ($N \ge 50$); slow above $N \approx 50\text{k}$ | — |
| **Scaling** | **Strictly required** — RBF `gamma='scale'` and L2 margin depend on feature scale | `numeric_scaled` |
| **Native NaN** | Not supported — must impute | `SimpleImputer` in recipe |
| **Native Categoricals** | Not supported — one-hot encode | `categorical_onehot` |
| **Outlier Sensitivity** | Low for far outliers (hinge loss is linear, not exponential); moderate for label noise near boundary | Tune `C` down |
| **Class Imbalance Sensitivity** | Moderate–High — majority class can push the margin | `class_weight="balanced"` |
| **Multicollinearity Sensitivity** | Low–Moderate (L2 margin regularization handles correlated features well) | — |
| **High-Dim Behavior** | Strong when $d > N$ (with `kernel='linear'` or tuned `C`/`gamma`) | `numeric_scaled` |
| **Needs Labels** | Yes | — |
| **Toolkit Recipe Name** | `numeric_scaled` or `categorical_onehot` | `build_preprocessor` |
| **Common Data Mistakes** | Skipping scaling; running RBF `SVC` on 200k rows; calling `predict_proba` without calibration | `numeric_scaled` |

---

## 4. How to Use It (Toolkit Call)

1. Scale all numeric features using `numeric_scaled` (or `categorical_onehot`).
2. Build the pipeline with `"svc"` (`C=1.0`, `kernel="rbf"`, `gamma="scale"`).
3. Fit on training data; use `decision_function` for ranking/ROC-AUC or wrap with `CalibratedClassifierCV` if you need probabilities.

```python
from ml_toolkit import build_preprocessor, build_training_pipeline, evaluate_classification
prep = build_preprocessor("numeric_scaled", roles)
pipe = build_training_pipeline(prep, "svc", C=1.0, kernel="rbf", gamma="scale")
pipe.fit(X_train, y_train)
metrics = evaluate_classification(y_test, pipe.predict(X_test), pipe.decision_function(X_test))
```

---

## 5. What It Produces (Outputs & Artifacts)
- **Predictions:** `predict(X)` returns `(N,)` class labels; `decision_function(X)` returns signed distances to the separating hyperplane (shape `(N,)` for binary, `(N, K)` for multiclass). Note: `probability` is `'deprecated'` in `scikit-learn 1.9.1` `SVC` defaults — use `CalibratedClassifierCV` for `predict_proba`.
- **Learned Artifacts:** `support_vectors_`, `support_` (indices), `dual_coef_`, `intercept_`, `n_support_`, `classes_`.
- **Calibration / Uncertainty:** `decision_function` scores are **not** probabilities. Wrap `SVC` in `CalibratedClassifierCV` (Platt scaling / isotonic); see [`../13-postprocessing-toolkit/02-probability-calibration.md`](../13-postprocessing-toolkit/02-probability-calibration.md).

---

## 6. Key Hyperparameters
> Defaults verified from `scikit-learn 1.9.1` (`registry_params.json`).

| Parameter | Meaning | Default | Typical Range | Effect When Increased | Priority |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `C` | Penalty for margin violations (inverse reg) | `1.0` | `1e-2` to `1e3` (log scale) | Narrower margin, fewer violations, lower bias, higher variance | **Tune first** |
| `kernel` | Similarity function | `'rbf'` | `'rbf'`, `'linear'`, `'poly'`, `'sigmoid'` | `'rbf'` fits curved boundaries; `'linear'` scales to high $d$ | **Tune first** |
| `gamma` | RBF/poly kernel width coefficient | `'scale'` | `'scale'`, `'auto'`, `1e-4` to `1e1` | Tighter, more local/spiky decision islands around support vectors | **Tune first** |
| `degree` | Polynomial degree (when `kernel='poly'`) | `3` | `2`–`5` | Higher-order feature interactions | Low |
| `class_weight` | Per-class `C` multiplier | `None` | `None`, `'balanced'` | Wider margin on minority class side | Medium |

---

## 7. Evaluation & Diagnostics
- **Primary Metrics:** Accuracy, Macro-F1, ROC-AUC (using `decision_function` for binary); see [`../14-evaluation-toolkit/00-metrics-by-task.md`](../14-evaluation-toolkit/00-metrics-by-task.md).
- **Diagnostic Checks:** Monitor `len(support_) / N` — if nearly all training points are support vectors ($> 70\%$), `gamma` is too high or data is noisy/overlapping.

---

## 8. Pitfalls & Failure Modes

| Pitfall | Symptom | Root Cause | Fix |
| :--- | :--- | :--- | :--- |
| Training hangs / OOM | Fit takes minutes/hours | $O(N^2)$–$O(N^3)$ kernel matrix on $N > 50\text{k}$ | Use `LinearSVC`, `SGDClassifier`, or `hist_gbc` |
| Unscaled features | Accuracy stuck at majority class | `gamma='scale'` collapses when feature variances differ wildly | Use `numeric_scaled` |
| Severe overfitting with RBF | 100% train accuracy, poor test accuracy | `gamma` and `C` both too large (memorizing points) | Decrease `gamma` and `C` on log grid |
| Missing `predict_proba` | `AttributeError` on `predict_proba` | `SVC` does not compute probabilities by default | Use `decision_function` or `CalibratedClassifierCV` |

---

## 9. Comparison with Nearest Alternatives

| Dimension | RBF SVC (`svc`) | Logistic Regression (`logistic_regression`) | HistGradientBoosting (`hist_gbc`) |
| :--- | :--- | :--- | :--- |
| **Boundary Shape** | Smooth non-linear (kernel) | Linear | Axis-aligned step functions |
| **Max Dataset Size** | ~$20\text{k}$–$50\text{k}$ rows | Millions of rows | Millions of rows |
| **Scaling Needed** | Yes | Yes | No |
| **Native Probabilities** | No (needs calibration) | Yes | Yes |

---

## 10. Interview Questions

<details>
<summary>1. [Basic] What are support vectors, and why is SVC memory-efficient at inference for clean data?</summary>

- **Concise Answer:** Support vectors are the training points that lie on or inside the margin (or are misclassified). All other points have dual weight $\alpha_i = 0$ and can be discarded after training, so inference only sums over support vectors.
- **Go Deeper:** Moving a non-support vector further from the boundary does not change the hyperplane at all.
- **Common Trap:** Thinking *every* training point is needed at inference like in k-NN.
</details>

<details>
<summary>2. [Basic] What do `C` and `gamma` control in an RBF SVC?</summary>

- **Concise Answer:** `C` controls the trade-off between a wide margin and training errors (high `C` = hard margin, low bias, high variance). `gamma` controls the reach of a single training point in the RBF kernel (high `gamma` = narrow Gaussian bump, complex wiggly boundary).
- **Go Deeper:** Both high `C` and high `gamma` push the model toward overfitting; tune them jointly on a log-spaced grid.
- **Common Trap:** Confusing `C` with regularization strength $\lambda$ — `C` is *inverse* regularization ($1/\lambda$).
</details>

<details>
<summary>3. [Intermediate] What is the kernel trick, and why does it work?</summary>

- **Concise Answer:** The dual SVM objective only depends on inner products $\mathbf{x}_i^\top \mathbf{x}_j$. Replacing the dot product with a positive semi-definite kernel $K(\mathbf{x}_i, \mathbf{x}_j) = \phi(\mathbf{x}_i)^\top \phi(\mathbf{x}_j)$ computes inner products in a high- (or infinite-) dimensional feature space without ever materializing $\phi(\mathbf{x})$.
- **Go Deeper:** The RBF kernel corresponds to an infinite-dimensional Taylor expansion of feature interactions.
- **Common Trap:** Thinking the kernel trick speeds up training for large $N$ — it avoids $O(d_{\phi})$ feature expansion, but still pays $O(N^2)$–$O(N^3)$ in sample count $N$.
</details>

<details>
<summary>4. [Intermediate] Why does `gamma='scale'` beat `gamma='auto'` on unstandardized or varied-dimension data?</summary>

- **Concise Answer:** `gamma='auto'` uses $1/d$, ignoring feature variance, whereas `gamma='scale'` uses $\frac{1}{d \cdot \text{Var}(X)}$, automatically adapting to the overall scale of $X$.
- **Go Deeper:** Even with `gamma='scale'`, individual features must still be scaled to equal variance so no single column dominates $\|\mathbf{x}_i - \mathbf{x}_j\|^2$.
- **Common Trap:** Thinking `gamma='scale'` eliminates the need for `StandardScaler`.
</details>

<details>
<summary>5. [Advanced] Compare Hinge Loss (SVC) vs Log-Loss (Logistic Regression).</summary>

- **Concise Answer:** Hinge loss $\max(0, 1 - y f(\mathbf{x}))$ is exactly $0$ once a point is correctly classified beyond margin $1$, producing sparse support vectors. Log-loss $\log(1 + e^{-y f(\mathbf{x})})$ never reaches $0$, so every point exerts a small pull and probabilities stay calibrated.
- **Go Deeper:** Hinge loss is piecewise linear and non-differentiable at $y f(\mathbf{x}) = 1$, whereas log-loss is $C^\infty$ smooth.
- **Common Trap:** Treating SVC `decision_function` values like log-odds.
</details>

---

## 11. Further Reading
- [scikit-learn SVC Documentation](https://scikit-learn.org/stable/modules/generated/sklearn.svm.SVC.html)

---

**Navigation:** [Prev: 02 — Naive Bayes](./02-naive-bayes.md) | [Module Index](./README.md) | [Next: 04 — Decision Tree Classifier](./04-decision-tree-classifier.md)
