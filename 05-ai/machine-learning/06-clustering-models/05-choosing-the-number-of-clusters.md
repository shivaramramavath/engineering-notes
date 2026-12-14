# Choosing the Number of Clusters ($K$) & Validation (Guide)

> Principled methods for selecting $K$ and validating unsupervised partitions using Elbow/inertia, Silhouette, Davies-Bouldin, BIC/AIC, and clustering stability.

| Metadata | Value |
| :--- | :--- |
| **Category** | Unsupervised (Model Selection & Validation) |
| **Level** | Intermediate |
| **Prerequisites** | [00 — K-Means & MiniBatchKMeans](./00-k-means-and-minibatch.md), [03 — Gaussian Mixture Models](./03-gaussian-mixture-models.md), [14 — Metrics by Task](../14-evaluation-toolkit/00-metrics-by-task.md) |
| **Time to Read** | 15–20 minutes |
| **Status** | Complete |
| **Library Baseline** | scikit-learn `1.9.1`, Python `3.14.0` |

---

## Table of Contents
1. [What It Is](#1-what-it-is)
2. [When to Use Each Criterion](#2-when-to-use-each-criterion)
3. [Data & Preprocessing Requirements](#3-data-and-preprocessing-requirements)
4. [How to Use It (Toolkit Call)](#4-how-to-use-it-toolkit-call)
5. [What Each Metric Produces (Formulas & Hand-Worked Example)](#5-what-each-metric-produces-formulas--hand-worked-example)
6. [Key Comparison Matrix](#6-key-comparison-matrix)
7. [Practical Workflow for Selecting $K$](#7-practical-workflow-for-selecting-k)
8. [Pitfalls & Failure Modes](#8-pitfalls--failure-modes)
9. [Interview Questions](#9-interview-questions)
10. [Further Reading](#10-further-reading)

---

## 1. What It Is
- **Core Idea:** Unlike supervised learning, clustering has no ground-truth target $y$ to cross-validate against. Increasing $K$ almost always reduces within-cluster distance (inertia) or increases training log-likelihood, so raw fit quality cannot choose $K$ alone. Instead, we balance **within-cluster cohesion** against **between-cluster separation**, **complexity penalties**, or **resample stability**:

```mermaid
flowchart LR
    X["Scaled Features X"] --> Sweep["Sweep K in [2..K_max]"]
    Sweep --> M1["Inertia (Elbow)"]
    Sweep --> M2["Silhouette (max)"]
    Sweep --> M3["Davies-Bouldin (min)"]
    Sweep --> M4["GMM BIC / AIC (min)"]
    Sweep --> M5["Bootstrap Stability (max ARI)"]
    M1 & M2 & M3 & M4 & M5 --> Decide["Consensus K + Domain Profiling"]
```

---

## 2. When to Use Each Criterion
- **Elbow Method (Inertia):** Quick visual heuristic for `kmeans` / `minibatch_kmeans` on roughly spherical clusters; look for the "knee" where marginal SSE reduction drops sharply.
- **Silhouette Score:** Best general-purpose geometric score when clusters are compact/convex; works across `kmeans`, `agglomerative`, `gmm`, and `dbscan` (with caution on non-convex shapes).
- **Davies-Bouldin Index (DBI):** Fast $O(K^2)$ centroid-based ratio of within-cluster scatter to between-cluster separation; useful when Silhouette's $O(n^2)$ pairwise matrix is too slow on large $n$.
- **BIC / AIC:** Principled likelihood-based selection **specifically for `gmm`**; simultaneously selects both `n_components` ($K$) and `covariance_type`.
- **Clustering Stability (Bootstrap / Subsample ARI):** Model-agnostic check — true clusters should reappear consistently across random 80% subsamples or bootstrap draws.

---

## 3. Data & Preprocessing Requirements
> Preprocessing pipelines live in the shared toolkit ([02 — Preprocessing Toolkit](../02-preprocessing-toolkit/README.md)).

| Requirement | Detail | Toolkit Helper / Notes |
| :--- | :--- | :--- |
| **Task Type** | Unsupervised Model Selection | `evaluate_clustering(X, labels)` |
| **Feature Types** | Continuous numeric (same scaled matrix used to fit the clusterer) | Never evaluate on unscaled raw columns if fit on scaled columns |
| **Minimum Data Size + Reason** | Needs $n \ge 2 \cdot K_{\max}$ (each cluster needs $\ge 2$ points for Silhouette/DBI) | `evaluate_clustering` returns `nan` if `n_clusters < 2` |
| **Feature Scaling** | **Required** — Inertia, Silhouette, and DBI all rely on Euclidean distances | `build_preprocessor("numeric_scaled", roles)` |
| **Native NaN Handling** | **No** | Impute via `SimpleImputer` first |
| **Native Categorical Handling** | **No** | Use encoded/embedded numeric matrix |
| **Outlier Sensitivity** | **High** for Inertia/DBI; **Moderate** for Silhouette | Exclude `-1` noise or inspect sensitivity with/without outliers |
| **Cluster-Size Imbalance Sensitivity** | Silhouette & DBI favor balanced convex blobs | Combine with stability & domain profiling |
| **Multicollinearity Sensitivity** | **Moderate** | Consistent with underlying clusterer |
| **High-Dimensional Behavior** | Silhouette saturates toward `0` as $d$ grows; reduce $d$ via `pca` first | Sample `sample_size=5000` in `silhouette_score` for large $n$ |
| **Needs Labels (`y`)** | **No** (internal validation); external ARI/NMI only if validation labels exist | Unsupervised |
| **Toolkit Recipe Name** | `"numeric_scaled"` | `build_preprocessor("numeric_scaled", roles)` |
| **Common Data Mistakes** | Computing Silhouette on raw `X` after clustering `X_scaled`, comparing BIC across different datasets | Always pass the exact `X_scaled` used in `fit_predict` |

---

## 4. How to Use It (Toolkit Call)
> **Rule:** Maximum 1 code block (<= 5 lines) calling `ml_toolkit`.

1. **Preprocess once:** Fit `build_preprocessor("numeric_scaled", roles)` to get `X_scaled`.
2. **Sweep $K$:** Loop $K \in \{2, \dots, K_{\max}\}$ with `get_model("kmeans", n_clusters=k)` and record `evaluate_clustering(X_scaled, labels)["silhouette"]` (plus `model.inertia_` or `gmm.bic(X_scaled)`).
3. **Check stability:** Repeat clustering on 5–10 random 80% subsamples and compute pairwise `adjusted_rand_score` on overlapping indices.
4. **Profile top candidates:** Compare the top 2 candidate $K$ values via [06 — Cluster Profiling](../13-postprocessing-toolkit/06-cluster-profiling.md) to verify business interpretability.

```python
from sklearn.datasets import make_blobs
from ml_toolkit.model_zoo import get_model
from ml_toolkit.evaluate import evaluate_clustering
X, _ = make_blobs(n_samples=150, centers=3, cluster_std=0.6, random_state=42)
print({k: round(evaluate_clustering(X, get_model("kmeans", n_clusters=k).fit_predict(X))["silhouette"], 4) for k in [2, 3, 4, 5]})
```

**Observed Output (scratch-verified):**
```text
{2: 0.7355, 3: 0.9072, 4: 0.7217, 5: 0.521}
```

---

## 5. What Each Metric Produces (Formulas & Hand-Worked Example)
- **Inertia (Within-Cluster SSE):** $\sum_{k=1}^K \sum_{x_i \in C_k} \|x_i - \mu_k\|_2^2$. Strictly decreases as $K$ increases; look for the elbow.
- **Silhouette Coefficient:** For sample $i$, let $a(i)$ be mean distance to other points in its own cluster, and $b(i)$ be the minimum mean distance to any other cluster:
  $$s(i) = \frac{b(i) - a(i)}{\max(a(i), b(i))} \in [-1, +1]$$
  Higher is better ($+1$ = dense & well-separated, $0$ = on boundary, $<0$ = likely misassigned).
- **Davies-Bouldin Index (DBI):** Average worst-case ratio of cluster spread $\sigma_k$ to centroid separation $d(\mu_k, \mu_j)$:
  $$\text{DBI} = \frac{1}{K} \sum_{k=1}^K \max_{j \neq k} \frac{\sigma_k + \sigma_j}{\|\mu_k - \mu_j\|_2}$$
  **Lower is better** (minimum $0$).
- **BIC / AIC (for GMM):** $\text{BIC} = -2 \ln \hat{L} + p \ln n$, $\text{AIC} = -2 \ln \hat{L} + 2p$, where $p$ is the number of free parameters. **Lower is better** in `sklearn` (`gmm.bic(X)`).

### Hand-Worked Numeric Example (Silhouette for 1 Point)
Suppose Cluster $A = \{0, 1\}$ and Cluster $B = \{5, 6\}$ in 1D. Compute the Silhouette $s(x)$ for $x = 1 \in A$:
1. **Intra-cluster distance $a(1)$:** Only other point in $A$ is $0 \Rightarrow a(1) = |1 - 0| = 1.0$.
2. **Nearest-other-cluster distance $b(1)$:** Mean distance to $B = \{5, 6\}$:
   $$b(1) = \frac{|1 - 5| + |1 - 6|}{2} = \frac{4 + 5}{2} = 4.5$$
3. **Silhouette $s(1)$:**
   $$s(1) = \frac{4.5 - 1.0}{\max(1.0, 4.5)} = \frac{3.5}{4.5} \approx +0.778$$
   A value of $+0.778$ confirms $x=1$ is strongly assigned to Cluster $A$.

---

## 6. Key Comparison Matrix

| Criterion | Direction | Complexity | Works for Non-Convex? | Best Paired With |
| :--- | :--- | :--- | :--- | :--- |
| **Elbow (Inertia)** | Look for knee | $O(nKd)$ (free from K-Means) | No | `kmeans`, `minibatch_kmeans` |
| **Silhouette Score** | **Maximize** ($\to 1$) | $O(n^2 d)$ (use `sample_size` if large) | Poorly (penalizes rings/moons) | `kmeans`, `agglomerative`, `gmm` |
| **Davies-Bouldin Index** | **Minimize** ($\to 0$) | $O(n d + K^2 d)$ (very fast) | No | `kmeans`, `minibatch_kmeans` |
| **BIC / AIC** | **Minimize** (in `sklearn`) | $O(n K d^2)$ (from GMM) | Elliptical only | `gmm` |
| **Bootstrap Stability (ARI)** | **Maximize** ($\to 1$) | $O(B \cdot \text{fit\_time})$ | **Yes** | Any clustering algorithm |

---

## 7. Practical Workflow for Selecting $K$
1. **Run a $K$ sweep ($K = 2 \dots 12$):** Plot Inertia, Silhouette, and Davies-Bouldin side by side (or BIC for GMM).
2. **Narrow to 2–3 candidate $K$ values:** Look for agreement (e.g., Silhouette peak + DBI trough + Elbow knee).
3. **Run stability check:** Subsample 80% of rows 5 times; if $K=4$ has ARI $= 0.95$ and $K=5$ drops to ARI $= 0.62$, $K=5$ is splitting a single natural cluster arbitrarily.
4. **Profile & validate with stakeholders:** Inspect per-cluster medians/sizes ([06 — Cluster Profiling](../13-postprocessing-toolkit/06-cluster-profiling.md)) — the best $K$ is both statistically stable and actionable.

---

## 8. Pitfalls & Failure Modes

| Pitfall | Symptom | Root Cause | Fix |
| :--- | :--- | :--- | :--- |
| Smooth Elbow with no clear knee | Ambiguous $K$ | Data has weak/overlapping cluster structure | Add Silhouette, DBI, and stability ARI |
| Silhouette $O(n^2)$ OOM | Hangs or crashes for $n > 50\text{k}$ | Full pairwise distance matrix | Pass `sample_size=5000` to `silhouette_score` or use Davies-Bouldin |
| Using Silhouette on moons/rings | Picks K-Means over DBSCAN/Spectral | Silhouette assumes convex Euclidean blobs | Use stability ARI or DBCV for non-convex manifolds |
| Ignoring `-1` noise in DBSCAN/HDBSCAN | Inflated or misleading Silhouette | Noise points grouped as a fake "cluster `-1`" | Compute Silhouette on `labels != -1` and report noise `%` separately |

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why can't you just pick the $K$ with the lowest K-Means inertia?</summary>

- **Concise Answer:** Inertia is the sum of squared distances from each point to its nearest centroid, which strictly decreases as $K$ increases and hits $0$ when $K = n$ (every point is its own cluster). Without a complexity penalty or separation term (like Silhouette or the Elbow knee), minimizing inertia always selects $K = n$.
- **Go Deeper:** The Elbow method looks for diminishing returns — the point where adding another centroid only splits an existing homogeneous cluster.
- **Common Trap:** Reporting "inertia dropped from 500 to 400 so $K+1$ is better" without checking whether the drop is just the expected $1/K$ geometric decay.
</details>

<details>
<summary>2. [Basic] What do Silhouette values near $+1$, $0$, and $-1$ mean?</summary>

- **Concise Answer:** Values near $+1$ mean the point is much closer to its own cluster than to the nearest neighboring cluster (well-clustered). Values near $0$ mean the point sits on the boundary between two clusters. Negative values (toward $-1$) mean the point is closer on average to a neighboring cluster than to its own (likely misassigned).
- **Go Deeper:** Plotting per-sample silhouette bars sorted by cluster reveals whether one cluster has wide, uniform bars while another has negative tails.
- **Common Trap:** Averaging Silhouette over a dataset where 90% of points are in one tight cluster and 10% are scattered — always inspect per-cluster silhouette distributions.
</details>

<details>
<summary>3. [Intermediate] When does BIC disagree with AIC for GMMs, and which should you prefer?</summary>

- **Concise Answer:** BIC penalizes free parameters by $p \ln n$, whereas AIC penalizes by $2p$. For any $n \ge 8$, $\ln n > 2$, so BIC penalizes complexity more heavily and selects fewer components $K$ than AIC. When the goal is discovering the true parsimonious number of clusters, prefer **BIC**; when the goal is pure density estimation for downstream likelihood scoring, AIC is often competitive.
- **Go Deeper:** Because `covariance_type='full'` adds $d(d+1)/2$ parameters per component, BIC is especially helpful in preventing over-parameterized covariance matrices.
- **Common Trap:** Forgetting that `sklearn`'s `gmm.bic(X)` and `gmm.aic(X)` are **minimized**, not maximized.
</details>

<details>
<summary>4. [Intermediate] How do you measure clustering stability, and why is it often better than single-run metrics?</summary>

- **Concise Answer:** Fit the clustering algorithm on multiple bootstrap or 80% random subsamples of the data and measure the pairwise agreement (e.g., Adjusted Rand Index) of cluster assignments on the overlapping points. A $K$ that matches the true structure will yield high agreement ($\text{ARI} \approx 0.9+$), whereas over-splitting a uniform blob produces arbitrary boundaries that shift on every resample.
- **Go Deeper:** Stability works for *any* clusterer (including DBSCAN/HDBSCAN and Spectral Clustering) and does not assume convex cluster geometry.
- **Common Trap:** Comparing raw cluster IDs (`0, 1, 2`) directly across runs without a permutation-invariant metric like ARI or NMI — cluster labels are arbitrary permutations.
</details>

<details>
<summary>5. [Advanced] Why does Silhouette Score degrade on high-dimensional data or non-convex manifolds?</summary>

- **Concise Answer:** In high dimensions ($d \gg 50$), Euclidean pairwise distances concentrate around their mean (curse of dimensionality), so $b(i) \approx a(i)$ and Silhouette collapses toward $0$ even for real clusters. On non-convex manifolds (e.g., concentric rings), points on opposite sides of the outer ring are farther from each other than from the inner ring, giving negative Silhouette despite perfect manifold separation.
- **Go Deeper:** Apply `pca` (retaining e.g. 90–95% variance) before computing Euclidean clustering and Silhouette, or use density/graph-based validation for manifolds.
- **Common Trap:** Abandoning a valid clustering because high-dimensional Silhouette is `0.15` — check stability and downstream cluster profiles instead.
</details>

---

## 10. Further Reading
- [scikit-learn Clustering Performance Evaluation](https://scikit-learn.org/stable/modules/clustering.html#clustering-performance-evaluation)
- [Rousseeuw (1987) — *Silhouettes: a graphical aid to the interpretation and validation of cluster analysis*](https://www.sciencedirect.com/science/article/pii/0377042787901257)

---

**Navigation:** [Prev: 04 — Spectral Clustering](./04-spectral-clustering.md) | [Module Index](./README.md) | [Next: 07 — Dimensionality Reduction](../07-dimensionality-reduction-models/README.md)
