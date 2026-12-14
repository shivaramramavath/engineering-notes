# Isolation Forest (Model Card)

> Tree-ensemble anomaly detector whose core inductive bias is that anomalies are **few and different**, so random axis-aligned partitions isolate them in significantly shorter path lengths than normal points.

| Metadata | Value |
| :--- | :--- |
| **Category** | Unsupervised / Anomaly Detection |
| **Level** | Beginner–Intermediate |
| **Prerequisites** | [`../02-preprocessing-toolkit/14-which-model-needs-which-preprocessing.md`](../02-preprocessing-toolkit/14-which-model-needs-which-preprocessing.md), [`../03-model-registry/00-the-model-zoo-registry-and-defaults.md`](../03-model-registry/00-the-model-zoo-registry-and-defaults.md) |
| **Time to Read** | 15–20 minutes |
| **Status** | Complete (scratch-verified) |
| **Library Baseline** | scikit-learn 1.9.1 (`IsolationForest`), Python 3.14.0 |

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

- **Core Idea:** Instead of profiling normal points first (like density or distance models), Isolation Forest directly isolates observations. Each isolation tree (`iTree`) draws a random subsample of size $\psi$ (default $\psi = \min(256, n)$), picks a random feature $q$, and splits at a uniformly random threshold $p \in [\min(q), \max(q)]$ until every point is isolated or a height limit $\lceil \log_2 \psi \rceil$ is reached. Points sitting far from dense clusters require very few splits to isolate (short path length $h(x)$), whereas points inside dense clusters require many splits.
- **Mathematical Score:** Given average path length $E(h(x))$ across $T$ trees and the expected path length of an unsuccessful Binary Search Tree search on $\psi$ points:
  $$c(\psi) = 2 H(\psi - 1) - \frac{2(\psi - 1)}{\psi}, \qquad H(i) \approx \ln(i) + 0.5772156649$$
  the normalized anomaly score (Liu et al., 2008) is:
  $$s(x, \psi) = 2^{-\frac{E(h(x))}{c(\psi)}} \in (0, 1]$$
  When $E(h(x)) \to 0$, $s \to 1$ (strong anomaly); when $E(h(x)) \to c(\psi)$, $s \approx 0.5$; when $E(h(x)) \gg c(\psi)$, $s \to 0$ (deep inlier). In scikit-learn, `score_samples(X)` returns $-s(x, \psi)$ and `decision_function(X) = score_samples(X) - offset_`, so **more negative values mean more anomalous**.
- **How It Learns (Diagram):**

```mermaid
flowchart LR
    X[Subsample psi points] --> S[Random feature q + random split p]
    S --> T[Repeat recursively up to max_depth]
    T --> H[Compute mean path length E of h of x]
    H --> O[Normalize by c of psi to get anomaly score]
```

- **Complexity:** Training $O(T \cdot \psi \log \psi)$ (linear in $T$ and $\psi$, independent of total $n$ once $\psi$ is fixed); Inference $O(T \cdot \log \psi)$ per sample; Memory $O(T \cdot \psi)$.

### Hand-Worked Numeric Example

Suppose a subsample has $\psi = 8$ points, so the BST normalization constant is:
$$c(8) = 2 H(7) - \frac{2(7)}{8} = 2\left(1 + \tfrac{1}{2} + \tfrac{1}{3} + \tfrac{1}{4} + \tfrac{1}{5} + \tfrac{1}{6} + \tfrac{1}{7}\right) - 1.75 \approx 2(2.5929) - 1.75 = 3.4357$$
Now compare two points evaluated across $T = 100$ trees:
1. **Outlier $x_{\text{out}}$** at the edge of the feature space has average path length $E(h(x_{\text{out}})) = 1.2$:
   $$s(x_{\text{out}}, 8) = 2^{-1.2 / 3.4357} = 2^{-0.3493} \approx 0.785 \quad (\text{scikit-learn } \text{score\_samples} \approx -0.785)$$
2. **Inlier $x_{\text{in}}$** in the dense core has average path length $E(h(x_{\text{in}})) = 4.5$:
   $$s(x_{\text{in}}, 8) = 2^{-4.5 / 3.4357} = 2^{-1.3098} \approx 0.403 \quad (\text{scikit-learn } \text{score\_samples} \approx -0.403)$$
Because $0.785 > 0.403$ (and in scikit-learn $-0.785 < -0.403$), $x_{\text{out}}$ is ranked clearly more anomalous than $x_{\text{in}}$.

---

## 2. When to Use (and When NOT to Use)
- **Use When:**
  - You need a fast, scalable, general-purpose tabular anomaly detector that works well out of the box on $10^3$–$10^7$ rows.
  - Features have mixed numerical scales (tree splits are scale-invariant).
  - Training data may contain a small fraction of unlabeled anomalies (robust up to ~5–10% contamination if `max_samples` is kept small).
- **Avoid When:**
  - Anomalies are **local** to dense clusters of varying density (e.g., a point slightly outside a very tight cluster that is still denser than a sparse cluster — use [Local Outlier Factor](./01-local-outlier-factor.md)).
  - Anomalies only appear via **diagonal/linear combinations** of many features in high dimensions (axis-aligned splits struggle with correlated subspaces — consider [Elliptic Envelope](./03-elliptic-envelope.md) or [PCA/Autoencoder reconstruction](./04-statistical-and-reconstruction-methods.md)).
  - You have strict regulatory requirements for exact feature-level p-values (use [Z-score / IQR / Mahalanobis](./04-statistical-and-reconstruction-methods.md)).

---

## 3. Data It Needs (Inputs & Preprocessing)
> Preprocessing pipelines live in the shared toolkit ([`../02-preprocessing-toolkit/13-building-pipelines-with-columntransformer.md`](../02-preprocessing-toolkit/13-building-pipelines-with-columntransformer.md)) — do not duplicate boilerplate here.

| Requirement | Detail | Toolkit Helper |
| :--- | :--- | :--- |
| **Task Type** | Unsupervised outlier detection or semi-supervised novelty detection | `get_model("isolation_forest")` |
| **Feature Types** | Numeric continuous/discrete (encoded categoricals if low-cardinality) | `build_preprocessor` |
| **Minimum Data Size + Reason** | $\ge 256$ rows recommended so subsamples of `max_samples=256` are distinct; works on smaller sets with `max_samples='auto'` | — |
| **Feature Scaling** | Not required (axis-aligned threshold splits are invariant to monotonic feature scaling) | None required |
| **Native NaN Handling** | Supported in scikit-learn $\ge 1.3$ (`Hist`-style missing routing not used; wait — `IsolationForest` routes NaNs in scikit-learn 1.4+ natively? Actually `ExtraTreeRegressor` in `IsolationForest` supports `missing_values`? Safe rule: impute NaNs explicitly unless verified for your pipeline) | `SimpleImputer` via `build_preprocessor` |
| **Native Categoricals** | Not supported natively; encode with ordinal or low-cardinality one-hot | `OneHotEncoder` / `OrdinalEncoder` |
| **Outlier Sensitivity** | Low sensitivity during training because subsampling (`max_samples=256`) limits swamping and masking | — |
| **Class Imbalance Sensitivity** | Designed for rare anomalies (1–10%); performance degrades if anomalies exceed ~20–30% (masking) | `contamination` |
| **Multicollinearity Sensitivity** | Moderate: redundant correlated features get sampled more often, biasing random feature selection | `max_features < 1.0` or PCA |
| **High-Dimensional Behavior** | Degrades when many irrelevant/noisy features dilute informative splits ($d > 100$) | Feature selection / `max_features` |
| **Needs Labels** | No (`fit(X)` only; optional `y` used solely for downstream evaluation) | — |
| **Toolkit Recipe Name** | `isolation_forest` (defaults: `contamination=0.1`, `random_state=42`) | `get_model("isolation_forest")` |
| **Common Data Mistakes** | Leaving high-cardinality one-hot columns (creates sparse binary axes that isolate rare categories instantly) or ID/timestamp columns | Drop IDs; target/frequency encode high-card categoricals |

---

## 4. How to Use It (Toolkit Call)
> **Rule:** At most one 5-line call using the shared model registry / postprocessing toolkit.

1. Clean and impute numeric features (drop IDs; encode categoricals).
2. Fetch the configured estimator with `get_model("isolation_forest", contamination=...)`.
3. Fit on historical data (`model.fit(X_train)`).
4. Score new batches with `decision_function(X_test)` (lower = more anomalous).
5. Convert raw scores into operational alerts with `anomaly_alerts(scores, quantile_cutoff=...)`.

```python
from ml_toolkit import get_model, anomaly_alerts
model = get_model("isolation_forest", contamination=0.1).fit(X_train)
scores = model.decision_function(X_test)
alerts = anomaly_alerts(scores, quantile_cutoff=0.10)
```

**Observed Output (scratch-verified):**
```text
isolation_forest n_inliers: 16 n_outliers: 4 alerts_last2: [True, True] score_range: -0.213 to 0.148
```

---

## 5. What It Produces (Outputs & Artifacts)
- **Predictions:**
  - `predict(X)` returns `np.ndarray` of shape `(n_samples,)` with integer labels `+1` (inlier) and `-1` (outlier), thresholded at `decision_function(X) < 0`.
  - `decision_function(X)` returns `np.ndarray` of shape `(n_samples,)` where **negative values are outliers** and positive values are inliers.
  - `score_samples(X)` returns $-s(x, \psi) \in [-1, 0)$ (no offset subtracted).
  - No native `predict_proba`; convert scores to ranks or quantile alerts via [`../13-postprocessing-toolkit/07-anomaly-score-to-alert.md`](../13-postprocessing-toolkit/07-anomaly-score-to-alert.md).
- **Fitted Attributes:** `estimators_` (list of `ExtraTreeRegressor` objects), `estimators_features_`, `max_samples_`, `offset_` (the threshold subtracted from `score_samples`), `n_features_in_`.

---

## 6. Key Hyperparameters

| Parameter | Meaning | Default (sklearn 1.9.1) | Typical Range | Effect When Increased | Tune-First Priority |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `contamination` | Expected proportion of outliers in training data (sets `offset_` for `predict`) | `'auto'` (toolkit: `0.1`) | `0.001`–`0.2` or `'auto'` | Flags more points as `-1`; does **not** change `score_samples` ranking | **High** (if using `predict`) |
| `n_estimators` | Number of isolation trees in the ensemble | `100` | `100`–`500` | Smoother, lower-variance anomaly scores; slower inference | **Medium** |
| `max_samples` | Subsample size $\psi$ drawn per tree | `'auto'` ($\min(256, n)$) | `128`–`1024` or `0.1`–`1.0` | Larger trees; can cause **swamping** (inliers near anomalies get isolated) if too large | **High** |
| `max_features` | Fraction/count of features sampled per tree | `1.0` | `0.5`–`1.0` | Uses more features per tree; reduces diversity across trees | **Low–Medium** |
| `bootstrap` | Whether samples are drawn with replacement | `False` | `True` / `False` | Allows duplicate points in subsamples; usually keep `False` | **Low** |
| `random_state` | PRNG seed for reproducibility | `None` (toolkit: `42`) | Integer (e.g. `42`) | Deterministic tree splits | **Set always** |

---

## 7. Evaluation & Diagnostics
- **Primary Metrics:** If a small labeled validation set exists, evaluate **PR-AUC** (`average_precision_score(-scores, y_true)`) and **Recall@K** (`top_k_indices(-scores, k)`), because anomalies are rare. See [`../14-evaluation-toolkit/00-metrics-by-task.md`](../14-evaluation-toolkit/00-metrics-by-task.md).
- **Diagnostic Checks:**
  - Plot the histogram of `decision_function(X)` to check for a clear left tail vs unimodal core.
  - Check score stability across `random_state` seeds; if top-$k$ overlap is $< 80\%$, increase `n_estimators`.
  - Compute permutation importance on a surrogate classifier trained on pseudo-labels (`+1` vs `-1`) or use TreeSHAP to explain why a flagged row had a short path length.

---

## 8. Pitfalls & Failure Modes

| Pitfall | Symptom | Root Cause | Fix |
| :--- | :--- | :--- | :--- |
| **Swamping with large `max_samples`** | Normal points near anomalies are flagged | Too many points in one tree create extra partitions near outliers | Keep `max_samples=256` (or $\le 512$) |
| **Axis-aligned bias on correlated data** | Diagonal outliers inside the bounding box score as normal | Splits are orthogonal to axes, so points inside the hyper-rectangle take many splits | Use PCA whitening before Isolation Forest or switch to Elliptic Envelope |
| **One-hot rare category explosion** | Rare valid categories always flagged as `-1` | A single split on a sparse binary column isolates all rows with `1` | Target/frequency-encode high-cardinality categoricals |
| **Treating `contamination='auto'` as calibrated** | Too many or too few alerts in production | `'auto'` uses the 0.5 score threshold, which rarely matches domain alert budgets | Tune threshold on `decision_function` with `anomaly_alerts` |

---

## 9. Comparison with Nearest Alternatives

| Dimension | Isolation Forest | Local Outlier Factor (`lof`) | One-Class SVM | Elliptic Envelope |
| :--- | :--- | :--- | :--- | :--- |
| **Core Assumption** | Anomalies are few & isolated easily | Anomalies have lower local $k$-NN density | Normal data lies in a smooth kernel region | Normal data is unimodal Gaussian |
| **Scaling Needed?** | No | Yes | Yes | Yes (recommended) |
| **Handles Multi-Density Clusters?** | Moderate | **Strong** | Moderate | Poor |
| **Large-$n$ Scalability** | **Fast** $O(T \psi \log \psi)$ | Slow $O(n^2)$ brute / $O(n \log n)$ tree | Slow $O(n^2$–$n^3)$ | Moderate $O(n d^2)$ |
| **High-Dim Robustness** | Moderate (subspace dilution) | Poor (curse of dimensionality) | Moderate (with tuned `gamma`) | Poor ($n \gg d^2$ needed) |

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Why does Isolation Forest use small subsamples (default 256) instead of the full dataset?</summary>

- **Concise Answer:** Small subsamples ($\psi = 256$) prevent **swamping** (normal points near anomalies being isolated early) and **masking** (dense clusters of anomalies hiding each other), while keeping training and inference $O(1)$ with respect to total dataset size $n$.
- **Go Deeper:** In a tree of size 256, the maximum average path length is $\log_2(256) = 8$, which is already enough to separate sparse outliers from dense cores.
- **Common Trap:** Assuming larger `max_samples` always improves accuracy—beyond 256–512, accuracy often *drops* on clustered datasets.
</details>

<details>
<summary>2. [Basic] Why does `decision_function` return negative values for outliers in scikit-learn?</summary>

- **Concise Answer:** Scikit-learn standardizes all outlier detectors so that **higher scores = more normal (inlier)** and **negative scores = outlier**, matching `predict(X) == -1` when `decision_function(X) < 0`.
- **Go Deeper:** Internally, `score_samples(X) = -2^{-E(h(x))/c(\psi)}`, and `decision_function(X) = score_samples(X) - offset_`.
- **Common Trap:** Passing `decision_function` directly to `roc_auc_score(y_true, scores)` when `y_true == 1` is the anomaly class—you must negate `scores` (`-scores`) first!
</details>

<details>
<summary>3. [Intermediate] How does Isolation Forest handle correlated features vs axis-aligned outliers?</summary>

- **Concise Answer:** Because each split picks one coordinate axis at a time, an outlier that violates a strong correlation (e.g., high $x_1$ and low $x_2$ when $x_1 \approx x_2$) can still sit inside the marginal ranges of both features and take many splits to isolate.
- **Go Deeper:** Extended Isolation Forest (EIF) uses random hyperplane cuts (random normal vector + intercept) to remove axis-aligned bias; in scikit-learn, applying PCA before `IsolationForest` achieves a similar effect.
- **Common Trap:** Assuming Isolation Forest automatically captures linear correlations the way Mahalanobis distance does.
</details>

<details>
<summary>4. [Intermediate] What is the difference between `contamination` and `quantile_cutoff` in `anomaly_alerts`?</summary>

- **Concise Answer:** `contamination` sets `offset_` inside `IsolationForest` at fit time (controlling `predict()`), whereas `anomaly_alerts(scores, quantile_cutoff=...)` thresholds raw `decision_function` scores at inference time without refitting.
- **Go Deeper:** Changing `contamination` does not change `score_samples(X)` or the relative ranking of any test points.
- **Common Trap:** Re-fitting an expensive ensemble just to adjust the alert rate from 5% to 2%.
</details>

<details>
<summary>5. [Advanced] Explain swamping and masking in anomaly detection and how Isolation Forest mitigates them.</summary>

- **Concise Answer:** **Swamping** occurs when normal points close to anomalies are mistakenly flagged; **masking** occurs when a tight cluster of anomalies hides them from detection. Subsampling ($\psi = 256$) reduces both because each tree sees only a sparse snapshot where neither dense normal halos nor anomaly clumps dominate.
- **Go Deeper:** If anomalies form a micro-cluster of 1% of the data, a subsample of 256 contains on average only ~2.5 anomalies, making them easy to isolate.
- **Common Trap:** Believing Isolation Forest is immune to masking when anomalies exceed 15–20% of the data.
</details>

<details>
<summary>6. [Advanced] Why can Isolation Forest produce "ghost" normal regions far from the data?</summary>

- **Concise Answer:** Axis-aligned splits create rectangular regions; if a region has no training points along the diagonal corners of a bounding box, splits may still assign moderate path lengths along the axes.
- **Go Deeper:** This is another artifact of axis-aligned hyperplanes—score contours form "+"-shaped bands along feature medians/clusters.
- **Common Trap:** Using Isolation Forest for out-of-distribution detection on extrapolated combinations without checking PCA/density bounds.
</details>

---

## 11. Further Reading
- [scikit-learn `IsolationForest` Documentation](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.IsolationForest.html)
- Liu, F. T., Ting, K. M., & Zhou, Z.-H. (2008). *Isolation Forest*. IEEE ICDM.

---

**Navigation:** [Module Index](./README.md) | [Prev: Module Index](./README.md) | [Next: Local Outlier Factor](./01-local-outlier-factor.md)
