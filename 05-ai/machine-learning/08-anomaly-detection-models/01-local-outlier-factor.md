# Local Outlier Factor (LOF) (Model Card)

> Density-based anomaly detector whose core inductive bias is **local relative density**: a point is an outlier if its $k$-nearest-neighbor density is substantially lower than the densities of its own neighbors.

| Metadata | Value |
| :--- | :--- |
| **Category** | Unsupervised / Anomaly Detection |
| **Level** | Intermediate |
| **Prerequisites** | [`../02-preprocessing-toolkit/05-scaling-and-transforms.md`](../02-preprocessing-toolkit/05-scaling-and-transforms.md), [`../03-model-registry/00-the-model-zoo-registry-and-defaults.md`](../03-model-registry/00-the-model-zoo-registry-and-defaults.md) |
| **Time to Read** | 15–20 minutes |
| **Status** | Complete (scratch-verified) |
| **Library Baseline** | scikit-learn 1.9.1 (`LocalOutlierFactor`), Python 3.14.0 |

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

- **Core Idea:** Global distance thresholds fail when a dataset has both a tight, dense cluster and a wide, sparse cluster: a point sitting just outside the tight cluster may be closer to its neighbors than points inside the sparse cluster, yet it is still a clear local anomaly. LOF solves this by comparing each point's **local reachability density** ($\text{LRD}$) to the average $\text{LRD}$ of its $k$ nearest neighbors.
- **Mathematical Formulation:**
  1. **$k$-distance** $d_k(p)$: distance from $p$ to its $k$-th nearest neighbor; $N_k(p)$ is the set of $k$ nearest neighbors.
  2. **Reachability distance**:
     $$\text{reach-dist}_k(p, o) = \max\{d_k(o), \, d(p, o)\}$$
     Smoothing with $d_k(o)$ reduces statistical fluctuations for points very close to $o$.
  3. **Local Reachability Density (LRD)**: inverse of the average reachability distance from $p$'s neighbors:
     $$\text{LRD}_k(p) = \left( \frac{\sum_{o \in N_k(p)} \text{reach-dist}_k(p, o)}{|N_k(p)|} \right)^{-1}$$
  4. **Local Outlier Factor (LOF)**:
     $$\text{LOF}_k(p) = \frac{1}{|N_k(p)|} \sum_{o \in N_k(p)} \frac{\text{LRD}_k(o)}{\text{LRD}_k(p)}$$
     - $\text{LOF} \approx 1$: $p$ has similar density to its neighbors (inlier).
     - $\text{LOF} \gg 1$: $p$ has much lower density than its neighbors (outlier).
     In scikit-learn, `negative_outlier_factor_` (and `score_samples`) equals $-\text{LOF}_k(p)$, so **more negative = more anomalous**.
- **How It Learns (Diagram):**

```mermaid
flowchart LR
    X[Scaled Features X] --> KNN[Find k-nearest neighbors]
    KNN --> RD[Compute reachability distance]
    RD --> LRD[Compute Local Reachability Density]
    LRD --> LOF[Ratio of neighbor LRD to point LRD]
```

- **Complexity:** Training $O(n \log n)$ with KD-tree/Ball-tree in low dimensions ($d \lesssim 20$), degrading to $O(n^2)$ brute-force in high dimensions; Inference (when `novelty=True`) $O(n \log n)$ to $O(n)$ per query; Memory $O(n \cdot d)$ (stores training data).

### Hand-Worked Numeric Example

Suppose $k = 2$. Consider a point $p$ whose $2$ nearest neighbors $a$ and $b$ have:
- $\text{LRD}_2(a) = 4.0$, $\text{LRD}_2(b) = 4.0$ (both sit in a dense cluster with average reachability distance $0.25$).
- Meanwhile, $p$ sits slightly outside the cluster with $\text{reach-dist}_2(p, a) = 1.0$ and $\text{reach-dist}_2(p, b) = 1.0$.
1. Compute $\text{LRD}_2(p)$:
   $$\text{LRD}_2(p) = \left(\frac{1.0 + 1.0}{2}\right)^{-1} = 1.0$$
2. Compute $\text{LOF}_2(p)$:
   $$\text{LOF}_2(p) = \frac{1}{2}\left(\frac{4.0}{1.0} + \frac{4.0}{1.0}\right) = 4.0$$
3. In scikit-learn, `negative_outlier_factor_` is $-4.0$ (strongly negative $\implies$ outlier), whereas a core cluster member $a$ with $\text{LRD}_2(a) = 4.0$ surrounded by neighbors of $\text{LRD} = 4.0$ gets $\text{LOF}_2(a) = 1.0$ (`score = -1.0`, normal).

---

## 2. When to Use (and When NOT to Use)
- **Use When:**
  - Normal data forms **multiple clusters of different densities** (where global Isolation Forest or One-Class SVM thresholds fail).
  - Dataset size is small-to-medium ($n \le 50{,}000$) and dimensionality is low-to-moderate ($d \le 30$).
  - You need either **transductive** outlier detection (`novelty=False`, `fit_predict(X)`) or **inductive** novelty detection (`novelty=True`, `fit(X_train)` then `predict(X_test)`).
- **Avoid When:**
  - High-dimensional data ($d > 50$) without dimensionality reduction — Euclidean $k$-NN distances concentrate and become uninformative.
  - Very large datasets ($n > 100{,}000$) or strict low-latency serving — LOF stores all training points and runs $k$-NN search at inference.
  - Features are unscaled or dominated by noisy/irrelevant columns.

---

## 3. Data It Needs (Inputs & Preprocessing)
> Preprocessing pipelines live in the shared toolkit ([`../02-preprocessing-toolkit/13-building-pipelines-with-columntransformer.md`](../02-preprocessing-toolkit/13-building-pipelines-with-columntransformer.md)) — do not duplicate boilerplate here.

| Requirement | Detail | Toolkit Helper |
| :--- | :--- | :--- |
| **Task Type** | Unsupervised outlier detection (`novelty=False`) or novelty detection (`novelty=True`) | `get_model("lof")` |
| **Feature Types** | Continuous numeric features (distances must be meaningful) | `build_preprocessor` |
| **Minimum Data Size + Reason** | $n > \text{n\_neighbors}$ (typically $\ge 50$–$100$ rows) so neighborhood density estimates are stable | — |
| **Feature Scaling** | **Required** (`StandardScaler` or `RobustScaler`) — large-scale features dominate $k$-NN distance | `StandardScaler` / `RobustScaler` |
| **Native NaN Handling** | Not supported natively; impute missing values before fitting | `SimpleImputer` |
| **Native Categoricals** | Not supported natively; avoid high-cardinality one-hot encoding (inflates $d$) | `OrdinalEncoder` / PCA |
| **Outlier Sensitivity** | Moderate: a small cluster of $> k$ identical outliers can mask each other (`LRD` becomes high) | Tune `n_neighbors` |
| **Class Imbalance Sensitivity** | Designed for rare anomalies; if an anomaly cluster has size $\ge k$, LOF treats it as a dense normal cluster | Increase `n_neighbors` |
| **Multicollinearity Sensitivity** | Moderate–High: duplicated/collinear features double-weight that direction in Euclidean distance | PCA / drop redundant columns |
| **High-Dimensional Behavior** | **Poor** above $d \approx 30$–$50$ due to distance concentration (curse of dimensionality) | PCA / `TruncatedSVD` first |
| **Needs Labels** | No (`fit(X)` only) | — |
| **Toolkit Recipe Name** | `lof` (toolkit defaults: `n_neighbors=5`, `novelty=True`) | `get_model("lof")` |
| **Common Data Mistakes** | Forgetting to scale features; calling `predict(X_test)` when `novelty=False` (raises `AttributeError`); leaving duplicate rows (causes `reach-dist = 0` spikes) | Deduplicate or add tiny jitter if needed |

---

## 4. How to Use It (Toolkit Call)
> **Rule:** At most one 5-line call using the shared model registry / postprocessing toolkit.

1. Scale numeric features (e.g., with `StandardScaler` via `build_preprocessor`) and drop/reduce noisy high-dimensional columns.
2. Fetch the novelty-mode estimator with `get_model("lof", n_neighbors=20)` (toolkit sets `novelty=True` by default).
3. Fit on normal/clean training data (`model.fit(X_train)`).
4. Score unseen test samples with `decision_function(X_test)` (more negative = more anomalous).
5. Flag top anomalies using `anomaly_alerts(scores, quantile_cutoff=...)`.

```python
from ml_toolkit import get_model, anomaly_alerts
model = get_model("lof", n_neighbors=20).fit(X_train)
scores = model.decision_function(X_test)
alerts = anomaly_alerts(scores, quantile_cutoff=0.10)
```

**Observed Output (scratch-verified):**
```text
lof n_inliers: 17 n_outliers: 3 alerts_last2: [True, True] score_range: -3.089 to 0.521
```

---

## 5. What It Produces (Outputs & Artifacts)
- **Predictions:**
  - When `novelty=False` (sklearn default): only `fit_predict(X)` is available (`+1` inlier, `-1` outlier), and `negative_outlier_factor_` holds $-\text{LOF}_k(x)$ for each training point.
  - When `novelty=True` (toolkit default): `predict(X_new)` returns `+1`/`-1`, `score_samples(X_new)` returns $-\text{LOF}_k(x)$, and `decision_function(X_new) = score_samples(X_new) - offset_` (negative = outlier).
  - No native `predict_proba`; use [`../13-postprocessing-toolkit/07-anomaly-score-to-alert.md`](../13-postprocessing-toolkit/07-anomaly-score-to-alert.md) for quantile/top-$k$ alerting.
- **Fitted Attributes:** `negative_outlier_factor_` (for training points), `n_neighbors_`, `offset_`, `effective_metric_`, `n_features_in_`.

---

## 6. Key Hyperparameters

| Parameter | Meaning | Default (sklearn 1.9.1) | Typical Range | Effect When Increased | Tune-First Priority |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `n_neighbors` | Number of neighbors $k$ used for local density | `20` (toolkit: `5`) | `10`–`50` | Smoother, more global density estimates; catches larger anomaly clumps | **High** |
| `novelty` | `False` for transductive `fit_predict`; `True` for `predict` on new data | `False` (toolkit: `True`) | `True` / `False` | Enables `predict` / `decision_function` on unseen data | **High** (mode switch) |
| `contamination` | Expected outlier fraction (sets `offset_` for `predict`) | `'auto'` (threshold at $\text{LOF} = 1.5$, i.e. `offset_ = -1.5`) | `0.001`–`0.2` or `'auto'` | Flags more points as `-1`; does not alter `score_samples` | **Medium** |
| `metric` | Distance metric for neighbor search | `'minkowski'` (`p=2`, Euclidean) | `'euclidean'`, `'manhattan'`, `'cosine'` | Changes neighborhood geometry (`manhattan` helps in higher $d$) | **Medium** |
| `leaf_size` | Leaf size passed to `BallTree` / `KDTree` | `30` | `20`–`60` | Trade-off between tree build time and query speed (exact results unchanged) | **Low** |
| `n_jobs` | Parallel jobs for neighbor search | `None` | `-1` (all cores) | Faster neighbor queries on larger datasets | **Low** |

---

## 7. Evaluation & Diagnostics
- **Primary Metrics:** PR-AUC (`average_precision_score(-scores, y_true)`) and Recall@K when labeled anomalies exist; otherwise inspect score distribution and manual review precision of top-$k$ alerts. See [`../14-evaluation-toolkit/00-metrics-by-task.md`](../14-evaluation-toolkit/00-metrics-by-task.md).
- **Diagnostic Checks:**
  - Check sensitivity to `n_neighbors` across $k \in \{10, 20, 35, 50\}$; stable outliers should stay in the top-$k$ across values of $k$.
  - Verify `negative_outlier_factor_` on training data: normal points should cluster tightly around `-1.0`, while true outliers sit at `-1.5`, `-2.0`, or lower.

---

## 8. Pitfalls & Failure Modes

| Pitfall | Symptom | Root Cause | Fix |
| :--- | :--- | :--- | :--- |
| **Duplicate points in training set** | Extreme `LOF` spikes on normal points | Identical points have distance `0`, making `LRD` huge for neighbors | Deduplicate training rows or add tiny Gaussian jitter |
| **Unscaled features** | Anomalies in small-range features ignored | One large-scale feature dominates Euclidean distance | Always apply `StandardScaler` / `RobustScaler` |
| **Micro-cluster masking** | Tight group of $\ge k$ anomalies scores $\approx 1.0$ | All $k$ neighbors of each anomaly are other anomalies in the group | Increase `n_neighbors` above expected anomaly cluster size |
| **Calling `predict()` with `novelty=False`** | `AttributeError: predict is not available when novelty=False` | Sklearn disables `predict` in transductive mode to prevent train/test leakage | Set `novelty=True` (already default in `ml_toolkit`) |

---

## 9. Comparison with Nearest Alternatives

| Dimension | Local Outlier Factor (`lof`) | Isolation Forest | One-Class SVM | DBSCAN (`dbscan`) |
| :--- | :--- | :--- | :--- | :--- |
| **Core Mechanism** | Ratio of local $k$-NN densities | Random split path length | Kernel hyperplane margin | Global $\varepsilon$-neighborhood reachability |
| **Multi-Density Clusters** | **Excellent** | Moderate | Moderate | Poor (single global `eps`) |
| **Continuous Anomaly Score** | Yes (`-LOF`) | Yes (`decision_function`) | Yes (`decision_function`) | No (binary `-1` noise label only) |
| **Inference Speed** | Slow $O(n)$–$O(n \log n)$ | **Fast** $O(T \log \psi)$ | Moderate $O(n_{\text{SV}} \cdot d)$ | Transductive only (no `predict`) |
| **High-Dim ($d > 50$)** | Poor | Moderate | Moderate | Poor |

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Why does LOF succeed on multi-density clusters where global distance thresholds fail?</summary>

- **Concise Answer:** LOF compares each point's local density ($\text{LRD}$) to the $\text{LRD}$ of its own $k$ nearest neighbors rather than to a global density threshold, so a point outside a tight cluster is flagged even if its absolute neighbor distance is smaller than distances inside a sparse cluster.
- **Go Deeper:** Because $\text{LOF}$ is a dimensionless ratio of densities, it is locally scale-adaptive across regions of the feature space.
- **Common Trap:** Using `DBSCAN` or global $k$-NN distance on multi-density data and wondering why the entire sparse cluster gets flagged as noise.
</details>

<details>
<summary>2. [Basic] What is the difference between `novelty=False` and `novelty=True` in scikit-learn's `LocalOutlierFactor`?</summary>

- **Concise Answer:** `novelty=False` is transductive outlier detection (`fit_predict(X)` flags outliers inside the training set itself), whereas `novelty=True` is inductive novelty detection (`fit(X_train)` on clean normal data, then `predict(X_test)` / `decision_function(X_test)` on unseen data).
- **Go Deeper:** In `novelty=True` mode, `X_train` should not contain anomalies because `predict` assumes the training neighborhood defines normality.
- **Common Trap:** Calling `fit_predict` when `novelty=True` (scikit-learn raises a `ValueError` to prevent confusion).
</details>

<details>
<summary>3. [Intermediate] Why does LOF use "reachability distance" instead of raw Euclidean distance in LRD?</summary>

- **Concise Answer:** $\text{reach-dist}_k(p, o) = \max\{d_k(o), d(p, o)\}$ floors very small distances at $d_k(o)$, which stabilizes $\text{LRD}$ estimates and prevents near-duplicate points from blowing up the density ratio.
- **Go Deeper:** Without the floor $d_k(o)$, a pair of almost-identical points would have distance $\approx 0$, making their $\text{LRD} \to \infty$ and causing any nearby normal point to look like a massive outlier.
- **Common Trap:** Assuming reachability distance makes LOF completely immune to $> k$ exact duplicates (if all $k$ neighbors are duplicates, $d_k(o) = 0$ too!).
</details>

<details>
<summary>4. [Intermediate] How should you choose `n_neighbors` ($k$) in LOF?</summary>

- **Concise Answer:** Set $k$ larger than the smallest expected anomaly cluster size (to avoid masking) and smaller than the smallest normal cluster size (so normal clusters retain coherent local density); in practice, $k \in [10, 50]$ or averaging LOF across a range of $k$ works well.
- **Go Deeper:** Too small $k$ ($k < 5$) makes LOF noisy and sensitive to local jitter; too large $k$ turns LOF into a global density detector and loses multi-density sensitivity.
- **Common Trap:** Leaving `n_neighbors=5` on a dataset with 10-point anomaly bursts.
</details>

<details>
<summary>5. [Advanced] Why does LOF degrade in high dimensions ($d > 50$)?</summary>

- **Concise Answer:** Due to the curse of dimensionality, pairwise distances between points concentrate around the mean distance ($d_{\max} / d_{\min} \to 1$), so $k$-nearest neighbor distances lose contrast and $\text{LOF}$ scores collapse toward `1.0`.
- **Go Deeper:** Tree indexes (`KDTree`/`BallTree`) also degenerate to $O(n)$ linear scans when $d > 20$, hurting both accuracy and runtime.
- **Common Trap:** Running LOF directly on 200-column one-hot encoded tables instead of applying PCA or switching to Isolation Forest.
</details>

---

## 11. Further Reading
- [scikit-learn `LocalOutlierFactor` Documentation](https://scikit-learn.org/stable/modules/generated/sklearn.neighbors.LocalOutlierFactor.html)
- Breunig, M. M., Kriegel, H.-P., Ng, R. T., & Sander, J. (2000). *LOF: Identifying Density-Based Local Outliers*. ACM SIGMOD.

---

**Navigation:** [Module Index](./README.md) | [Prev: Isolation Forest](./00-isolation-forest.md) | [Next: One-Class SVM](./02-one-class-svm.md)
