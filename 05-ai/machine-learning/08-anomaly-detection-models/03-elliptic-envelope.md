# Elliptic Envelope (Model Card)

> Robust Gaussian covariance anomaly detector whose core inductive bias is **unimodal multivariate normality**: it fits a minimum-covariance-determinant (MCD) ellipsoid to the normal core and flags points with high Mahalanobis distance.

| Metadata | Value |
| :--- | :--- |
| **Category** | Unsupervised / Parametric Anomaly Detection |
| **Level** | Beginner–Intermediate |
| **Prerequisites** | [`../02-preprocessing-toolkit/05-scaling-and-transforms.md`](../02-preprocessing-toolkit/05-scaling-and-transforms.md), [`../03-model-registry/00-the-model-zoo-registry-and-defaults.md`](../03-model-registry/00-the-model-zoo-registry-and-defaults.md) |
| **Time to Read** | 15–20 minutes |
| **Status** | Complete (scratch-verified) |
| **Library Baseline** | scikit-learn 1.9.1 (`EllipticEnvelope` / `MinCovDet`), Python 3.14.0 |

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

- **Core Idea:** Standard sample mean and covariance are easily corrupted by a few extreme outliers ("masking"). `EllipticEnvelope` uses Rousseeuw's **Minimum Covariance Determinant (MCD)** estimator: it searches for a subset of $h$ observations ($n/2 < h \le n$, controlled by `support_fraction`) whose sample covariance matrix has the **smallest determinant** (tightest ellipsoid). It then computes each point's **Mahalanobis distance** from that robust center $\hat{\mu}$ using the robust covariance $\hat{\Sigma}$.
- **Mathematical Score:** The squared Mahalanobis distance is:
  $$D_M^2(x) = (x - \hat{\mu})^\top \hat{\Sigma}^{-1} (x - \hat{\mu})$$
  Under a true $d$-dimensional Gaussian distribution, $D_M^2(x) \sim \chi^2_d$. In scikit-learn, `score_samples(X)` returns $-D_M^2(x)$ (actually $-D_M(x)$? Wait: in sklearn `EllipticEnvelope.score_samples(X)` returns `-self.mahalanobis(X)`, which is $-D_M^2(x)$), and `decision_function(X) = -D_M^2(x) - \text{offset\_}$, where **more negative values indicate larger Mahalanobis distance (stronger anomaly)**.
- **How It Learns (Diagram):**

```mermaid
flowchart LR
    X[Continuous Features X] --> MCD[Find h-subset with minimum cov determinant]
    MCD --> EST[Estimate robust mean mu and precision Sigma^-1]
    EST --> MD[Compute Mahalanobis distance D_M^2]
    MD --> THR[Threshold at contamination quantile]
```

- **Complexity:** Training $O(n \cdot d^2 + d^3)$ per FastMCD C-step iteration; Inference $O(d^2)$ per sample; Memory $O(d^2)$ (stores $\hat{\mu}$ and $\hat{\Sigma}^{-1}$).

### Hand-Worked Numeric Example

Suppose we have $2$D normal data with robust MCD center $\hat{\mu} = [0, 0]$ and robust covariance:
$$\hat{\Sigma} = \begin{bmatrix} 4 & 0 \\ 0 & 1 \end{bmatrix} \implies \hat{\Sigma}^{-1} = \begin{bmatrix} 0.25 & 0 \\ 0 & 1.0 \end{bmatrix}$$
Notice feature $x_1$ has standard deviation $2$ (wider spread), while $x_2$ has standard deviation $1$ (tighter spread). Compare two test points at Euclidean distance $2.0$ from the origin:
1. **Point $A = [2, 0]$** (along the high-variance axis):
   $$D_M^2(A) = \begin{bmatrix} 2 & 0 \end{bmatrix} \begin{bmatrix} 0.25 & 0 \\ 0 & 1 \end{bmatrix} \begin{bmatrix} 2 \\ 0 \end{bmatrix} = 4(0.25) = 1.0$$
2. **Point $B = [0, 2]$** (along the low-variance axis):
   $$D_M^2(B) = \begin{bmatrix} 0 & 2 \end{bmatrix} \begin{bmatrix} 0.25 & 0 \\ 0 & 1 \end{bmatrix} \begin{bmatrix} 0 \\ 2 \end{bmatrix} = 4(1.0) = 4.0$$
Even though $A$ and $B$ have the exact same Euclidean distance ($2.0$) from $[0, 0]$, $B$ has $4\times$ larger squared Mahalanobis distance ($4.0$ vs $1.0$) because it violates the tighter variance along $x_2$.

---

## 2. When to Use (and When NOT to Use)
- **Use When:**
  - Normal data is **unimodal and roughly elliptical/Gaussian** (e.g., sensor readings, physical measurements, financial spreads, quality-control metrics).
  - You want to detect **correlation-breaking anomalies** (points that fall inside each feature's individual range but violate the joint covariance).
  - You have many more rows than features ($n \gg d^2$, typically $n > 5d$ minimum, ideally $n > 20d$).
- **Avoid When:**
  - Normal data is **multi-modal** (two or more separate clusters) or strongly non-linear (rings/crescents) — a single ellipsoid will wrap empty space between clusters and miss anomalies there (use [LOF](./01-local-outlier-factor.md) or [One-Class SVM](./02-one-class-svm.md)).
  - High-dimensional or rank-deficient data ($d \ge n$, or perfectly collinear features) — $\hat{\Sigma}$ becomes singular or ill-conditioned.
  - Features are heavily skewed, discrete, or binary one-hot columns.

---

## 3. Data It Needs (Inputs & Preprocessing)
> Preprocessing pipelines live in the shared toolkit ([`../02-preprocessing-toolkit/13-building-pipelines-with-columntransformer.md`](../02-preprocessing-toolkit/13-building-pipelines-with-columntransformer.md)) — do not duplicate boilerplate here.

| Requirement | Detail | Toolkit Helper |
| :--- | :--- | :--- |
| **Task Type** | Unsupervised outlier detection (parametric Gaussian) | `get_model("elliptic_envelope")` |
| **Feature Types** | Continuous numeric features (ideally symmetric / bell-shaped) | `PowerTransformer` / `QuantileTransformer` |
| **Minimum Data Size + Reason** | $n > (n_{\text{features}} + 1)$ strictly required for invertible covariance; $n \ge 10 \cdot d$ recommended for stable MCD | — |
| **Feature Scaling** | Technically scale-invariant for Mahalanobis distance, but `StandardScaler` + `PowerTransformer` improves numerical conditioning | `StandardScaler` |
| **Native NaN Handling** | Not supported natively; impute missing values before fitting | `SimpleImputer` |
| **Native Categoricals** | Not supported natively; binary/one-hot columns make covariance nearly singular | Drop or use continuous embeddings |
| **Outlier Sensitivity** | **High breakdown point** (MCD tolerates up to $(n - h)/n \le 50\%$ outliers without corrupting $\hat{\mu}, \hat{\Sigma}$) | `support_fraction` |
| **Class Imbalance Sensitivity** | Designed for rare anomalies; `contamination` sets the alert threshold | `contamination` |
| **Multicollinearity Sensitivity** | **High** — perfectly collinear or duplicate features make $\hat{\Sigma}$ singular (`LinAlgError` / huge condition number) | Drop collinear features / PCA |
| **High-Dimensional Behavior** | **Poor** when $d$ is large relative to $n$ (covariance estimation requires $O(d^2)$ parameters) | PCA before `EllipticEnvelope` |
| **Needs Labels** | No (`fit(X)` only) | — |
| **Toolkit Recipe Name** | `elliptic_envelope` (toolkit defaults: `contamination=0.1`, `random_state=42`) | `get_model("elliptic_envelope")` |
| **Common Data Mistakes** | Passing constant columns (`std == 0`), duplicate features, or $d > n$; passing skewed heavy-tailed features without log/power transform | VarianceThreshold / `PowerTransformer` |

---

## 4. How to Use It (Toolkit Call)
> **Rule:** At most one 5-line call using the shared model registry / postprocessing toolkit.

1. Remove constant/collinear columns and apply `StandardScaler` (plus `PowerTransformer` if features are skewed).
2. Fetch the estimator with `get_model("elliptic_envelope", contamination=0.1)`.
3. Fit on historical data (`model.fit(X_train)`).
4. Score test samples with `decision_function(X_test)` (more negative = larger Mahalanobis distance).
5. Convert scores into alerts with `anomaly_alerts(scores, quantile_cutoff=...)`.

```python
from ml_toolkit import get_model, anomaly_alerts
model = get_model("elliptic_envelope", contamination=0.1).fit(X_train)
scores = model.decision_function(X_test)
alerts = anomaly_alerts(scores, quantile_cutoff=0.10)
```

**Observed Output (scratch-verified):**
```text
elliptic_envelope n_inliers: 15 n_outliers: 5 alerts_last2: [True, True] score_range: -141.157 to 7.453
```

---

## 5. What It Produces (Outputs & Artifacts)
- **Predictions:**
  - `predict(X)` returns `np.ndarray` of shape `(n_samples,)` with `+1` (inlier) and `-1` (outlier).
  - `decision_function(X)` returns $-D_M^2(x) - \text{offset\_}$ (negative = outlier).
  - `mahalanobis(X)` returns the raw squared Mahalanobis distance $D_M^2(x) \ge 0$ (higher = more anomalous).
  - No native `predict_proba`; use [`../13-postprocessing-toolkit/07-anomaly-score-to-alert.md`](../13-postprocessing-toolkit/07-anomaly-score-to-alert.md) or $\chi^2_d$ tail probabilities.
- **Fitted Attributes:** `location_` ($\hat{\mu}$), `covariance_` ($\hat{\Sigma}$), `precision_` ($\hat{\Sigma}^{-1}$), `support_` (boolean mask of points in the MCD subset), `offset_`, `dist_` (training distances).

---

## 6. Key Hyperparameters

| Parameter | Meaning | Default (sklearn 1.9.1) | Typical Range | Effect When Increased | Tune-First Priority |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `contamination` | Expected proportion of outliers in $(0, 0.5]$ | `0.1` | `0.005`–`0.15` | Flags more points as `-1` (`offset_` moves closer to 0) | **High** |
| `support_fraction` | Fraction of points included in MCD raw estimate | `None` ($\frac{n + d + 1}{2n}$) | `0.5`–`0.95` or `None` | Higher statistical efficiency, but lower breakdown point (less robust to heavy contamination) | **Medium** |
| `assume_centered` | If `True`, assumes data is already zero-mean | `False` | `False` (almost always) | Skips robust mean estimation; only use on pre-centered residuals | **Low** |
| `store_precision` | Whether to store $\hat{\Sigma}^{-1}$ | `True` | `True` | Required for fast `mahalanobis` / `decision_function` | **Low** |
| `random_state` | PRNG seed for FastMCD subsampling | `None` (toolkit: `42`) | Integer (e.g. `42`) | Deterministic MCD solution | **Set always** |

---

## 7. Evaluation & Diagnostics
- **Primary Metrics:** PR-AUC (`average_precision_score(-scores, y_true)`) and Recall@K when labeled anomalies exist. See [`../14-evaluation-toolkit/00-metrics-by-task.md`](../14-evaluation-toolkit/00-metrics-by-task.md).
- **Diagnostic Checks:**
  - Compare empirical `mahalanobis(X_train)` quantiles against theoretical $\chi^2_d$ quantiles (QQ-plot): if normal points deviate wildly, the Gaussian assumption is violated (apply `PowerTransformer` or switch to `IsolationForest`).
  - Check `np.linalg.cond(model.covariance_)`: a condition number $> 10^6$ signals severe multicollinearity.

---

## 8. Pitfalls & Failure Modes

| Pitfall | Symptom | Root Cause | Fix |
| :--- | :--- | :--- | :--- |
| **Multi-modal normal clusters** | High false-negative rate between clusters | Single ellipsoid covers empty space between modes | Use `LOF`, `OneClassSVM`, or fit a `GaussianMixture` |
| **Collinear / constant features** | `LinAlgError` or wildly inflated `mahalanobis` scores | Singular or near-singular $\hat{\Sigma}$ | Drop zero-variance/collinear features or apply PCA |
| **Heavy-tailed non-Gaussian features** | Many valid tail points flagged (`score < -100`) | Exponential/log-normal tails violate Gaussian assumption | Apply `PowerTransformer(method='yeo-johnson')` first |
| **Too few samples ($n \lesssim d^2$)** | Unstable covariance & poor generalization | Too many covariance parameters $d(d+1)/2$ for $n$ rows | Reduce $d$ with PCA or use `IsolationForest` |

---

## 9. Comparison with Nearest Alternatives

| Dimension | Elliptic Envelope | Isolation Forest | Local Outlier Factor (`lof`) | One-Class SVM |
| :--- | :--- | :--- | :--- | :--- |
| **Core Assumption** | Unimodal Gaussian ellipsoid | Few & different (axis splits) | Local $k$-NN density ratio | Smooth kernel region |
| **Correlation Awareness** | **Exact** (full covariance $\hat{\Sigma}$) | Weak (axis-aligned splits) | Moderate (Euclidean $k$-NN) | Moderate (isotropic RBF) |
| **Multi-Modal Normal Data** | **Poor** | Strong | **Strong** | **Strong** |
| **High-Dim ($d > 50$)** | **Poor** ($n \gg d^2$ required) | Moderate | Poor | Moderate |
| **Inference Speed** | **Very Fast** $O(d^2)$ | Fast $O(T \log \psi)$ | Slow $O(n \log n)$ | Moderate $O(n_{\text{SV}} d)$ |

---

## 10. Interview Questions

<details>
<summary>1. [Basic] How does Elliptic Envelope differ from standard Mahalanobis distance?</summary>

- **Concise Answer:** Standard Mahalanobis distance uses the sample mean and covariance of *all* points, which outliers can pull and inflate (**masking**); `EllipticEnvelope` uses the **Minimum Covariance Determinant (MCD)** to estimate mean and covariance from only the tightest core subset.
- **Go Deeper:** Even a single extreme outlier can stretch the standard covariance ellipse toward itself, making its own Mahalanobis distance look small! MCD prevents this up to a ~50% contamination breakdown point.
- **Common Trap:** Using `EmpiricalCovariance` instead of `MinCovDet` / `EllipticEnvelope` on contaminated data.
</details>

<details>
<summary>2. [Basic] Why can a point have a small Euclidean distance to the mean yet a huge Mahalanobis distance?</summary>

- **Concise Answer:** Mahalanobis distance divides by the covariance structure: a small deviation along a **low-variance** direction (or a direction that breaks a strong feature correlation) produces a large Mahalanobis distance.
- **Go Deeper:** Geometrically, Mahalanobis distance equals Euclidean distance after whitening ($z = \Sigma^{-1/2}(x - \mu)$).
- **Common Trap:** Assuming `StandardScaler` alone equals Mahalanobis distance—`StandardScaler` normalizes marginal variances but ignores off-diagonal feature correlations.
</details>

<details>
<summary>3. [Intermediate] What happens when you fit `EllipticEnvelope` on data with two distinct normal clusters?</summary>

- **Concise Answer:** It fits a single giant ellipsoid spanning both clusters (or locks onto one cluster if `support_fraction` is small), either missing anomalies in the empty gap between clusters or flagging the entire second cluster as outliers.
- **Go Deeper:** For multi-modal Gaussian data, use a Gaussian Mixture Model (`get_model("gmm")`) and threshold `score_samples(X)` (log-likelihood) instead.
- **Common Trap:** Applying `EllipticEnvelope` without checking whether the normal data is unimodal.
</details>

<details>
<summary>4. [Intermediate] What is the relationship between squared Mahalanobis distance and the $\chi^2$ distribution?</summary>

- **Concise Answer:** If $x \sim \mathcal{N}(\mu, \Sigma)$ in $d$ dimensions, then $D_M^2(x) \sim \chi^2_d$, which gives a principled statistical threshold (e.g., $\chi^2_{d, 0.99}$) for flagging anomalies.
- **Go Deeper:** When $\hat{\mu}, \hat{\Sigma}$ are estimated from finite samples via MCD, `EllipticEnvelope` empirically calibrates `offset_` using the `contamination` quantile rather than relying purely on asymptotic $\chi^2_d$.
- **Common Trap:** Using $\chi^2_d$ critical values on non-Gaussian or heavily skewed features without transforming them first.
</details>

<details>
<summary>5. [Advanced] Why does `EllipticEnvelope` fail when $d$ approaches or exceeds $n$, and how do you fix it?</summary>

- **Concise Answer:** A $d \times d$ covariance matrix has $d(d+1)/2$ free parameters; when $d$ is large relative to $n$ (and especially when $h \approx n/2$ in MCD), the subset covariance becomes singular or severely ill-conditioned.
- **Go Deeper:** Fix by reducing dimensionality first with PCA (`n_components` $\ll n/10$), using shrinkage covariance (`LedoitWolf` / `OAS`) for non-MCD Mahalanobis, or switching to `IsolationForest`.
- **Common Trap:** Passing raw 100-dimensional features with 200 rows into `EllipticEnvelope`.
</details>

---

## 11. Further Reading
- [scikit-learn `EllipticEnvelope` Documentation](https://scikit-learn.org/stable/modules/generated/sklearn.covariance.EllipticEnvelope.html)
- Rousseeuw, P. J., & Driessen, K. V. (1999). *A Fast Algorithm for the Minimum Covariance Determinant Estimator*. Technometrics.

---

**Navigation:** [Module Index](./README.md) | [Prev: One-Class SVM](./02-one-class-svm.md) | [Next: Statistical and Reconstruction Methods](./04-statistical-and-reconstruction-methods.md)
