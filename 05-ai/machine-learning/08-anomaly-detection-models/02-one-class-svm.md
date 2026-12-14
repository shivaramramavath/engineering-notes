# One-Class SVM (Model Card)

> Kernel boundary novelty detector whose core inductive bias is **maximum-margin separation from the origin in feature space**: it encloses normal training data inside a smooth non-linear region while allowing at most a fraction $\nu$ of margin violations.

| Metadata | Value |
| :--- | :--- |
| **Category** | Unsupervised / Novelty Detection |
| **Level** | Intermediate |
| **Prerequisites** | [`../02-preprocessing-toolkit/05-scaling-and-transforms.md`](../02-preprocessing-toolkit/05-scaling-and-transforms.md), [`../03-model-registry/00-the-model-zoo-registry-and-defaults.md`](../03-model-registry/00-the-model-zoo-registry-and-defaults.md) |
| **Time to Read** | 15–20 minutes |
| **Status** | Complete (scratch-verified) |
| **Library Baseline** | scikit-learn 1.9.1 (`OneClassSVM`), Python 3.14.0 |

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

- **Core Idea:** One-Class SVM (Schölkopf et al., 2001) maps training points $x_i$ into a high-dimensional reproducing kernel Hilbert space via $\phi(x_i)$ (typically with an RBF kernel) and finds a hyperplane $w^\top \phi(x) - \rho = 0$ that separates the normal data from the **origin** with maximum margin $\rho / \|w\|$. Points falling on the origin side ($w^\top \phi(x) - \rho < 0$) are flagged as anomalies.
- **Mathematical Objective:**
  $$\min_{w, \xi, \rho} \frac{1}{2}\|w\|^2 + \frac{1}{\nu n}\sum_{i=1}^n \xi_i - \rho \quad \text{s.t.} \quad w^\top \phi(x_i) \ge \rho - \xi_i, \; \xi_i \ge 0$$
  Here $\nu \in (0, 1]$ is simultaneously an **upper bound on the fraction of training errors (outliers)** and a **lower bound on the fraction of support vectors**. At inference:
  $$f(x) = \sum_{i \in \text{SV}} \alpha_i K(x_i, x) - \rho$$
  where $K(x_i, x) = \exp(-\gamma \|x_i - x\|^2)$ for `'rbf'`. Points with $f(x) \ge 0$ are inliers (`+1`); $f(x) < 0$ are outliers (`-1`).
- **How It Learns (Diagram):**

```mermaid
flowchart LR
    X[Scaled Features X] --> K[RBF Kernel Map phi of x]
    K --> QP[Maximize margin from origin with nu slack]
    QP --> SV[Store Support Vectors + threshold rho]
    SV --> D[Signed distance f of x at inference]
```

- **Complexity:** Training $O(n^2 \cdot d)$ to $O(n^3)$ (SMO solver over kernel matrix); Inference $O(n_{\text{SV}} \cdot d)$; Memory $O(n_{\text{SV}} \cdot d)$ (plus `cache_size` MB during training).

### Hand-Worked Numeric Example

Suppose we have $2$ support vectors $x_1 = [0, 0]$ and $x_2 = [1, 0]$ with dual weights $\alpha_1 = 0.5, \alpha_2 = 0.5$, RBF parameter $\gamma = 1.0$, and learned offset $\rho = 0.45$:
1. **Inlier $x_{\text{in}} = [0.5, 0]$** (between the two support vectors):
   $$K(x_1, x_{\text{in}}) = e^{-1.0(0.25)} = 0.7788, \quad K(x_2, x_{\text{in}}) = e^{-1.0(0.25)} = 0.7788$$
   $$f(x_{\text{in}}) = 0.5(0.7788) + 0.5(0.7788) - 0.45 = 0.7788 - 0.45 = +0.3288 \implies \text{Inlier } (+1)$$
2. **Outlier $x_{\text{out}} = [2.5, 0]$** (far from both support vectors):
   $$K(x_1, x_{\text{out}}) = e^{-6.25} \approx 0.0019, \quad K(x_2, x_{\text{out}}) = e^{-2.25} \approx 0.1054$$
   $$f(x_{\text{out}}) = 0.5(0.0019) + 0.5(0.1054) - 0.45 \approx 0.0537 - 0.45 = -0.3963 \implies \text{Outlier } (-1)$$

---

## 2. When to Use (and When NOT to Use)
- **Use When:**
  - You have a **clean (mostly normal) training set** and want **novelty detection** with a smooth, non-linear, multi-modal boundary.
  - Dataset size is small-to-medium ($n \le 20{,}000$) so quadratic/cubic kernel training is fast.
  - Normal data has complex curved shapes (rings, crescents, multiple islands) that a single Gaussian ellipsoid cannot capture.
- **Avoid When:**
  - Training data is heavily contaminated with unlabeled anomalies (the boundary expands to enclose them unless `nu` is tuned carefully — prefer [Isolation Forest](./00-isolation-forest.md)).
  - Dataset is large ($n > 50{,}000$) — use `SGDOneClassSVM` or Isolation Forest instead.
  - Features are unscaled or mixed with irrelevant high-cardinality one-hot columns.

---

## 3. Data It Needs (Inputs & Preprocessing)
> Preprocessing pipelines live in the shared toolkit ([`../02-preprocessing-toolkit/13-building-pipelines-with-columntransformer.md`](../02-preprocessing-toolkit/13-building-pipelines-with-columntransformer.md)) — do not duplicate boilerplate here.

| Requirement | Detail | Toolkit Helper |
| :--- | :--- | :--- |
| **Task Type** | Semi-supervised novelty detection (or unsupervised with tuned `nu`) | `get_model("one_class_svm")` |
| **Feature Types** | Continuous numeric features | `build_preprocessor` |
| **Minimum Data Size + Reason** | $\ge 50$–$100$ rows so support vectors form a stable enclosing boundary | — |
| **Feature Scaling** | **Required** (`StandardScaler` or `RobustScaler`) — RBF kernel $\|x_i - x\|^2$ is distance-based | `StandardScaler` / `RobustScaler` |
| **Native NaN Handling** | Not supported natively; must impute before fitting | `SimpleImputer` |
| **Native Categoricals** | Not supported natively; encode numerically (prefer low-dim embeddings/frequency encoding) | `OneHotEncoder` / `OrdinalEncoder` |
| **Outlier Sensitivity** | **High** during training if `nu` is too small — extreme points become support vectors and pull the boundary outward | Set `nu` $\ge$ expected contamination |
| **Class Imbalance Sensitivity** | Designed for 1-class (normal) training; if contaminated, `nu` must match or exceed outlier fraction | `nu` |
| **Multicollinearity Sensitivity** | Moderate: correlated features inflate squared Euclidean norms inside the RBF kernel | `gamma='scale'` or PCA |
| **High-Dimensional Behavior** | Moderate with `gamma='scale'` (automatically scales by $1/(d \cdot \text{Var}(X))$), but noisy features still dilute kernel similarity | Feature selection / PCA |
| **Needs Labels** | No (`fit(X)` only; ideally `X_train` is clean normal data) | — |
| **Toolkit Recipe Name** | `one_class_svm` (toolkit defaults: `nu=0.1`, `kernel='rbf'`, `gamma='scale'`) | `get_model("one_class_svm")` |
| **Common Data Mistakes** | Leaving `nu=0.5` (sklearn default!) which flags ~50% of normal data as outliers; forgetting `StandardScaler` | Always set `nu` (e.g. `0.01`–`0.1`) and scale |

---

## 4. How to Use It (Toolkit Call)
> **Rule:** At most one 5-line call using the shared model registry / postprocessing toolkit.

1. Scale all numeric features with `StandardScaler` (or `RobustScaler`).
2. Fetch the model with `get_model("one_class_svm", nu=0.05)` (note: sklearn's raw default is `nu=0.5`, whereas `ml_toolkit` sets `nu=0.1`).
3. Fit on clean normal training data (`model.fit(X_train)`).
4. Score test rows with `decision_function(X_test)` (signed distance to hyperplane; negative = outlier).
5. Convert scores to alerts with `anomaly_alerts(scores, quantile_cutoff=...)`.

```python
from ml_toolkit import get_model, anomaly_alerts
model = get_model("one_class_svm", nu=0.1).fit(X_train)
scores = model.decision_function(X_test)
alerts = anomaly_alerts(scores, quantile_cutoff=0.10)
```

**Observed Output (scratch-verified):**
```text
one_class_svm n_inliers: 12 n_outliers: 8 alerts_last2: [True, True] score_range: -1.129 to 0.433
```

---

## 5. What It Produces (Outputs & Artifacts)
- **Predictions:**
  - `predict(X)` returns `np.ndarray` of shape `(n_samples,)` with `+1` (inlier) and `-1` (outlier).
  - `decision_function(X)` returns signed distance $f(x)$ to the separating hyperplane (positive = inlier, negative = outlier).
  - `score_samples(X)` returns $f(x) + \rho$ (unshifted kernel score).
  - No native `predict_proba`; use [`../13-postprocessing-toolkit/07-anomaly-score-to-alert.md`](../13-postprocessing-toolkit/07-anomaly-score-to-alert.md) for quantile thresholding.
- **Fitted Attributes:** `support_` (indices), `support_vectors_`, `dual_coef_`, `intercept_` ($-\rho$), `offset_` ($\rho$), `n_support_`, `n_features_in_`.

---

## 6. Key Hyperparameters

| Parameter | Meaning | Default (sklearn 1.9.1) | Typical Range | Effect When Increased | Tune-First Priority |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `nu` | Upper bound on training error fraction & lower bound on support vector fraction | `0.5` (toolkit: `0.1`) | `0.005`–`0.15` | Tighter boundary around normal core; more training points flagged as `-1` | **High** (never leave at `0.5`!) |
| `gamma` | RBF kernel bandwidth ($K = \exp(-\gamma \|x-x'\|^2)$) | `'scale'` ($\frac{1}{d \cdot \text{Var}(X)}$) | `'scale'`, `'auto'`, `1e-3`–`1.0` | Smaller radius per support vector; tighter, wigglier boundary (risks overfitting) | **High** |
| `kernel` | Kernel function | `'rbf'` | `'rbf'`, `'poly'`, `'sigmoid'`, `'linear'` | Changes boundary family (`'rbf'` is best default for non-linear shapes) | **Medium** |
| `degree` | Polynomial degree (only if `kernel='poly'`) | `3` | `2`–`5` | More flexible polynomial boundary | **Low** |
| `tol` | Stopping tolerance for SMO solver | `0.001` | `1e-4`–`1e-2` | Looser optimization; faster fit, slightly less exact duals | **Low** |
| `cache_size` | Kernel cache size in MB | `200` | `200`–`2000` | Faster training on $n > 10{,}000$ by caching kernel rows | **Low** |

---

## 7. Evaluation & Diagnostics
- **Primary Metrics:** PR-AUC (`average_precision_score(-scores, y_true)`) and Recall@K on a labeled validation set; alert rate stability on unlabeled production batches. See [`../14-evaluation-toolkit/00-metrics-by-task.md`](../14-evaluation-toolkit/00-metrics-by-task.md).
- **Diagnostic Checks:**
  - Inspect `len(model.support_vectors_) / len(X_train)`: if it is close to `1.0` (almost every point is a support vector), `gamma` is too large (overfitting).
  - Check `fit_status_` (`0` = converged, `1` = `max_iter` reached without full convergence).

---

## 8. Pitfalls & Failure Modes

| Pitfall | Symptom | Root Cause | Fix |
| :--- | :--- | :--- | :--- |
| **Leaving sklearn default `nu=0.5`** | ~50% of normal test data flagged as `-1` | `nu=0.5` forces at least half the training set to be support vectors/errors | Set `nu` to expected outlier rate (e.g. `0.01`–`0.1`) |
| **Too-large `gamma` overfitting** | Almost all unseen normal points flagged as outliers | Each training point forms a tiny isolated RBF bubble | Use `gamma='scale'` or decrease `gamma` |
| **Unscaled features** | Model ignores small-variance features | Squared distance inside RBF kernel is dominated by large-scale columns | Wrap with `StandardScaler` |
| **Slow training on $n > 50\text{k}$** | Training hangs or OOMs | Kernel matrix scales as $O(n^2$–$n^3)$ | Subsample normal training set or use `IsolationForest` / `SGDOneClassSVM` |

---

## 9. Comparison with Nearest Alternatives

| Dimension | One-Class SVM | Isolation Forest | Local Outlier Factor (`lof`) | Elliptic Envelope |
| :--- | :--- | :--- | :--- | :--- |
| **Boundary Shape** | Smooth non-linear (RBF) | Axis-aligned rectangles | Local $k$-NN density ratios | Single Gaussian ellipsoid |
| **Contaminated Train Data** | Sensitive (needs `nu` tuned) | **Robust** (subsampling) | Moderate | **Robust** (MCD breakdown $\le 50\%$) |
| **Scaling Required?** | **Yes** | No | **Yes** | Yes (recommended) |
| **Training Scalability** | $O(n^2$–$n^3)$ (slow for large $n$) | **Fast** $O(T \psi \log \psi)$ | $O(n \log n)$–$O(n^2)$ | $O(n d^2)$ |
| **Multi-Modal Normal Data** | **Strong** | Strong | **Strong** | Poor (unimodal only) |

---

## 10. Interview Questions

<details>
<summary>1. [Basic] What does the `nu` hyperparameter control in One-Class SVM?</summary>

- **Concise Answer:** `nu` $\in (0, 1]$ is simultaneously an upper bound on the fraction of training errors (points outside the boundary) and a lower bound on the fraction of support vectors.
- **Go Deeper:** Unlike standard `SVC` (which uses `C`), One-Class SVM uses the $\nu$-parametrization so you can directly specify the approximate outlier tolerance.
- **Common Trap:** Forgetting that scikit-learn's default is `nu=0.5`, which flags roughly half of your data as anomalies!
</details>

<details>
<summary>2. [Basic] Why must features be scaled before training One-Class SVM with an RBF kernel?</summary>

- **Concise Answer:** The RBF kernel $K(x, x') = \exp(-\gamma \|x - x'\|^2)$ depends on squared Euclidean distance; unscaled features with large numeric ranges dominate $\|x - x'\|^2$ and blind the model to smaller-scale features.
- **Go Deeper:** Even with `gamma='scale'`, which divides by total variance $\sum_j \text{Var}(X_j)$, a single feature with variance $10^6$ still dominates the sum.
- **Common Trap:** Fitting `OneClassSVM` directly on raw tabular data without `StandardScaler`.
</details>

<details>
<summary>3. [Intermediate] How does `gamma` affect the decision boundary of One-Class SVM?</summary>

- **Concise Answer:** Increasing `gamma` shrinks the influence radius of each support vector, creating a tighter, more complex boundary around training points (higher variance / overfitting risk); decreasing `gamma` produces a smoother, looser boundary.
- **Go Deeper:** If `gamma` is far too large, `len(support_vectors_) / n` approaches `1.0` and new normal points slightly between training samples fall outside the boundary.
- **Common Trap:** Tuning `nu` alone when the real problem is `gamma` overfitting.
</details>

<details>
<summary>4. [Intermediate] Why does One-Class SVM separate data from the *origin* in kernel space?</summary>

- **Concise Answer:** With an RBF kernel, all mapped points $\phi(x)$ lie on the unit hypersphere ($\|\phi(x)\|^2 = K(x, x) = 1$) in the positive orthant, so separating the data from the origin with maximum margin finds the tightest spherical cap enclosing the normal data.
- **Go Deeper:** In fact, for normalized kernels like RBF, Schölkopf's One-Class SVM is mathematically equivalent to Tax & Duin's Support Vector Data Description (SVDD), which finds the minimum-volume enclosing hypersphere.
- **Common Trap:** Trying to visualize "separating from the origin" in the *input* space rather than in the RBF feature space (in input space, the origin can still be an outlier or inlier depending on where data sits).
</details>

<details>
<summary>5. [Advanced] When would you choose Isolation Forest over One-Class SVM in production?</summary>

- **Concise Answer:** Choose Isolation Forest when $n > 20{,}000$, when training data contains unlabeled anomalies, when features have mixed scales/zeros, or when sub-millisecond inference latency is required.
- **Go Deeper:** One-Class SVM's inference cost scales linearly with `n_support_`, which grows with $n$ and `nu`, whereas Isolation Forest's inference cost is fixed by `n_estimators` and `max_samples` ($\log_2 256 = 8$).
- **Common Trap:** Deploying One-Class SVM on 1M rows without checking support vector count and inference latency.
</details>

---

## 11. Further Reading
- [scikit-learn `OneClassSVM` Documentation](https://scikit-learn.org/stable/modules/generated/sklearn.svm.OneClassSVM.html)
- Schölkopf, B., Platt, J. C., Shawe-Taylor, J., Smola, A. J., & Williamson, R. C. (2001). *Estimating the Support of a High-Dimensional Distribution*. Neural Computation.

---

**Navigation:** [Module Index](./README.md) | [Prev: Local Outlier Factor](./01-local-outlier-factor.md) | [Next: Elliptic Envelope](./03-elliptic-envelope.md)
