# DBSCAN & HDBSCAN (Model Card)

> Density-based clustering that discovers arbitrary-shape clusters as contiguous high-density regions and explicitly labels sparse outliers as noise (`-1`).

| Metadata | Value |
| :--- | :--- |
| **Category** | Unsupervised (Clustering) |
| **Level** | Intermediate |
| **Prerequisites** | [00 — K-Means & MiniBatchKMeans](./00-k-means-and-minibatch.md), [02 — Preprocessing Toolkit](../02-preprocessing-toolkit/README.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete |
| **Library Baseline** | scikit-learn `1.9.1`, Python `3.14.0` |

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
- **Core Idea:**
  - **DBSCAN** (*Density-Based Spatial Clustering of Applications with Noise*) defines a point $x_i$ as a **core point** if at least `min_samples` points (including $x_i$) lie within radius `eps` ($\epsilon$). Clusters are maximal connected components of density-reachable core points, plus **border points** within `eps` of a core point. Any point not reachable from a core point is labeled **noise (`-1`)**.
  - **HDBSCAN** (*Hierarchical DBSCAN*) removes the global `eps` threshold by transforming distances into **mutual reachability distance**:
    $$d_{\text{mreach}-k}(a, b) = \max\{\text{core}_k(a),\; \text{core}_k(b),\; d(a, b)\}$$
    where $\text{core}_k(x)$ is the distance from $x$ to its $k$-th (`min_samples`) nearest neighbor. It builds a minimum spanning tree over $d_{\text{mreach}-k}$, condenses the hierarchy using `min_cluster_size`, and extracts the most persistent clusters across density levels (`'eom'` = Excess of Mass).
- **How It Learns (Diagram):**

```mermaid
flowchart LR
    X["Scaled Features X"] --> D["Pairwise / k-NN Distances"]
    D -->|"DBSCAN: fixed eps"| Core["Core Points (>= min_samples in eps)"]
    D -->|"HDBSCAN: mutual reachability"| MST["MST + Condensed Tree"]
    Core --> Comp["Connected Components + Border Points"]
    MST --> EOM["Excess of Mass (eom) / Leaf Selection"]
    Comp --> Out["labels_ (clusters 0..K-1 and noise -1)"]
    EOM --> Out
```

- **Complexity:**
  - `DBSCAN`: Training $O(n \log n)$ with KD-tree/Ball-tree in low $d$, $O(n^2)$ in high $d$ or non-tree metrics; Memory $O(n)$–$O(n^2)$.
  - `HDBSCAN`: Training $O(n \log n)$–$O(n^2)$ depending on $d$ and tree algorithm; Memory $O(n)$–$O(n^2)$.

### Hand-Worked Numeric Example (DBSCAN)
Suppose 1D points $X = \{1.0, 1.4, 2.0, 2.3, 8.0\}$ with `eps = 0.7` and `min_samples = 2`:
1. **Count $\epsilon$-neighbors (including self) for each point:**
   - $x=1.0$: $\{1.0, 1.4\}$ $\rightarrow$ count $= 2 \ge 2$ (**Core**)
   - $x=1.4$: $\{1.0, 1.4, 2.0\}$ $\rightarrow$ count $= 3 \ge 2$ (**Core**)
   - $x=2.0$: $\{1.4, 2.0, 2.3\}$ $\rightarrow$ count $= 3 \ge 2$ (**Core**)
   - $x=2.3$: $\{2.0, 2.3\}$ $\rightarrow$ count $= 2 \ge 2$ (**Core**)
   - $x=8.0$: $\{8.0\}$ $\rightarrow$ count $= 1 < 2$ (Not core)
2. **Form connected components of core points:** $1.0 \leftrightarrow 1.4 \leftrightarrow 2.0 \leftrightarrow 2.3$ are all density-connected $\Rightarrow$ **Cluster `0`**.
3. **Assign remaining points:** $8.0$ is not within `0.7` of any core point $\Rightarrow$ **Noise (`-1`)**.
4. **Result:** `labels_ = [0, 0, 0, 0, -1]`. Notice we never specified $K=1$!

---

## 2. When to Use (and When NOT to Use)
- **Use When:**
  - Clusters have **non-convex, arbitrary shapes** (crescents, rings, geospatial roads/hotspots).
  - You do **not** know $K$ in advance and want automatic **outlier/noise detection** (`-1`).
  - Clusters have **varying densities** $\rightarrow$ strongly prefer **HDBSCAN** over DBSCAN.
- **Avoid When:**
  - You need fast `.predict(X_new)` on unseen streaming points (`sklearn.cluster.DBSCAN` and `sklearn.cluster.HDBSCAN` are transductive; no `.predict()`).
  - Data is very high-dimensional ($d > 50$) without dimensionality reduction — Euclidean neighborhoods become sparse and uniform.
  - Every point *must* belong to a valid cluster (no `-1` noise allowed).

---

## 3. Data It Needs (Inputs & Preprocessing)
> Preprocessing pipelines live in the shared toolkit ([02 — Preprocessing Toolkit](../02-preprocessing-toolkit/README.md)).

| Requirement | Detail | Toolkit Helper / Notes |
| :--- | :--- | :--- |
| **Task Type** | Unsupervised Clustering (`clustering`) | `REGISTRY["dbscan"]`, `REGISTRY["hdbscan"]` |
| **Feature Types** | Continuous numeric (or precomputed distance matrix) | Spatial/embedding features work well |
| **Minimum Data Size + Reason** | $\ge 20$–$50$ points (must exceed `min_samples` / `min_cluster_size` to form non-noise clusters) | Too few points $\rightarrow$ all `-1` |
| **Feature Scaling** | **Required** — `eps` and `core_k` distances assume comparable scales across features | `build_preprocessor("numeric_scaled", roles)` |
| **Native NaN Handling** | **No** — raises `ValueError` on `NaN` | Imputed via `SimpleImputer` in toolkit |
| **Native Categorical Handling** | **No** — encode or use custom precomputed distance | `categorical_onehot` (keep low-dim) |
| **Outlier Sensitivity** | **Very Low** — outliers are isolated as `-1` rather than distorting cluster centers | Core strength of density clustering |
| **Cluster-Size Imbalance Sensitivity** | **Low** (DBSCAN finds small & large clusters if density $\ge \text{min\_samples}/\text{eps}^d$; HDBSCAN handles varying density) | Tune `min_cluster_size` in HDBSCAN |
| **Multicollinearity Sensitivity** | **Moderate** — redundant features inflate distances in that subspace | Apply `pca` if features are heavily correlated |
| **High-Dimensional Behavior** | Poor in raw high $d$ ($> 50$): distances concentrate, making `eps` brittle | Reduce to $d \le 15$–$30$ via `pca` or UMAP first |
| **Needs Labels (`y`)** | **No** — purely unsupervised (`fit_predict(X)`) | Labels used only for external validation |
| **Toolkit Recipe Name** | `"numeric_scaled"` | `build_preprocessor("numeric_scaled", roles)` |
| **Common Data Mistakes** | Leaving `eps=0.5` unscaled, forgetting `StandardScaler`, not checking `%` of `-1` noise points | Always inspect noise fraction |

---

## 4. How to Use It (Toolkit Call)
> **Rule:** Maximum 1 code block (<= 5 lines) calling `ml_toolkit`.

1. **Scale features:** Run `build_preprocessor("numeric_scaled", roles)` (and `pca` if $d > 30$).
2. **Pick DBSCAN vs HDBSCAN:** Use `get_model("hdbscan", min_cluster_size=15)` when densities vary; use `get_model("dbscan", eps=..., min_samples=...)` when you know the physical radius (e.g., geospatial meters).
3. **Fit and inspect noise:** Call `labels = model.fit_predict(X_scaled)` and check the fraction of `-1` labels.
4. **Evaluate & profile:** Call `evaluate_clustering(X_scaled, labels)` and profile non-noise clusters (`labels != -1`) via [06 — Cluster Profiling](../13-postprocessing-toolkit/06-cluster-profiling.md).

```python
from sklearn.datasets import make_blobs
from ml_toolkit.model_zoo import get_model
from ml_toolkit.evaluate import evaluate_clustering
X, _ = make_blobs(n_samples=150, centers=3, cluster_std=0.6, random_state=42)
print(evaluate_clustering(X, get_model("hdbscan").fit_predict(X)))
```

**Observed Output (scratch-verified):**
```text
{'n_clusters': 3.0, 'silhouette': 0.9071754292938268}
```
*(In `ML-scratch`, `dbscan` with `eps=0.8, min_samples=3` on the same dataset yields `{'n_clusters': 3.0, 'silhouette': 0.852931370038049}`.)*

---

## 5. What It Produces (Outputs & Artifacts)
- **Output Type & Shape:** `fit_predict(X)` returns 1D integer array `labels` of shape `(n_samples,)` with values in `{-1, 0, 1, ..., n_clusters - 1}`, where **`-1` denotes noise/outliers**.
- **Labels vs Probabilities vs Scores:**
  - `DBSCAN`: Hard assignments + noise `-1` only.
  - `HDBSCAN` (`sklearn.cluster.HDBSCAN`): Hard assignments + `probabilities_` (cluster membership strength in `[0, 1]`, `0.0` for noise!).
- **Fitted Attributes:**
  - `DBSCAN`: `labels_`, `core_sample_indices_`, `components_` (copy of core samples).
  - `HDBSCAN`: `labels_`, `probabilities_`, `centroids_` / `medoids_` (if `store_centers` is set).

---

## 6. Key Hyperparameters
> Defaults verified against `E:\Learning\ML-scratch\registry_params.json` (scikit-learn `1.9.1`).

### `DBSCAN` (`dbscan`)
| Parameter | Meaning | Default (`sklearn`) | Typical Range | Effect When Increased | Tune-First Priority |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `eps` | Neighborhood radius $\epsilon$ | `0.5` *(toolkit: `0.8`)* | `0.1`–`5.0` (on scaled data) | Fewer noise points, larger/merged clusters | **1 (Highest)** |
| `min_samples` | Min points in $\epsilon$-ball to be a core point | `5` *(toolkit: `3`)* | `3`–`50` (often $\approx 2 \cdot d$) | Stricter density requirement $\rightarrow$ more `-1` noise, splits sparse bridges | **2** |
| `metric` | Distance function | `'euclidean'` | `'euclidean'`, `'manhattan'`, `'cosine'` | Changes neighborhood geometry | Low–Med |

### `HDBSCAN` (`hdbscan`)
| Parameter | Meaning | Default (`sklearn`) | Typical Range | Effect When Increased | Tune-First Priority |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `min_cluster_size` | Minimum points to form a valid cluster | `5` | `5`–`200` | Fewer, larger clusters; small groups absorbed or marked `-1` | **1 (Highest)** |
| `min_samples` | $k$ for core distance (defaults to `min_cluster_size` when `None`) | `None` | `1`–`50` | More conservative clustering $\rightarrow$ more points declared noise `-1` | **2** |
| `cluster_selection_method` | Tree-cutting rule | `'eom'` | `'eom'`, `'leaf'` | `'leaf'` produces smaller, more homogeneous micro-clusters than `'eom'` | **2** |
| `cluster_selection_epsilon` | Minimum distance threshold to merge micro-clusters | `0.0` | `0.0`–`1.0` | Prevents over-splitting dense clusters at very small distances | Low–Med |
| `allow_single_cluster` | Whether root can be returned as 1 cluster | `False` | `False`, `True` | Allows returning a single cluster instead of forced sub-splits | Low |
| `store_centers` | Whether to compute `'centroid'`, `'medoid'`, `'both'` | `None` | `None`, `'centroid'`, `'medoid'` | Enables downstream nearest-center assignment | Low |

---

## 7. Evaluation & Diagnostics
- **Primary Metrics:** Silhouette score (compute on non-noise points `labels != -1` as well as overall, and always report **noise fraction** `(labels == -1).mean()`), plus **DBCV** (*Density-Based Clustering Validation*) when evaluating non-convex shapes.
- **Diagnostic Checks:**
  - **k-Distance Plot (for DBSCAN `eps`):** Sort distances to the $k$-th nearest neighbor ($k = \text{min\_samples} - 1$) in ascending order; look for the "knee" where distances shoot up sharply — that $y$-value is a strong candidate for `eps`.
  - Check noise fraction: $> 30\%$ noise usually means `eps` is too small (DBSCAN) or `min_samples` is too high (HDBSCAN).

---

## 8. Pitfalls & Failure Modes

| Pitfall | Symptom | Root Cause | Fix |
| :--- | :--- | :--- | :--- |
| All points labeled `-1` | `n_clusters == 0` | `eps` too small or `min_samples` / `min_cluster_size` too large | Use k-distance plot to raise `eps`, or lower `min_cluster_size` |
| One giant cluster (`0`) | Everything merges into 1 blob | `eps` too large (DBSCAN) or bridge points linking clusters | Lower `eps` or increase `min_samples` |
| Varying-density failure (DBSCAN) | Dense cluster merges or sparse cluster becomes all `-1` | Single global `eps` cannot fit two density regimes | Switch to `hdbscan` |
| High-dimensional breakdown | Unstable clusters or all noise | Curse of dimensionality makes Euclidean distances uniform | Reduce dimensions with `pca` or UMAP before clustering |

---

## 9. Comparison with Nearest Alternatives

| Dimension | `DBSCAN` | `HDBSCAN` | `KMeans` |
| :--- | :--- | :--- | :--- |
| **Arbitrary Shapes** | Yes | Yes | No (spherical only) |
| **Varying Densities** | No (single global `eps`) | Yes (hierarchical density) | No |
| **Noise / Outlier Label (`-1`)** | Yes | Yes | No |
| **Key Knob** | `eps` (hard to guess) | `min_cluster_size` (intuitive) | `n_clusters` |
| **Out-of-sample `.predict()`** | No | No (in `sklearn`) | Yes |

---

## 10. Interview Questions

<details>
<summary>1. [Basic] What are core points, border points, and noise points in DBSCAN?</summary>

- **Concise Answer:** A **core point** has at least `min_samples` points (including itself) within radius `eps`. A **border point** has fewer than `min_samples` neighbors within `eps`, but lies within `eps` of at least one core point. A **noise point (`-1`)** is neither a core point nor within `eps` of any core point.
- **Go Deeper:** Border points that lie within `eps` of two different clusters' core points can be assigned deterministically to whichever core point is visited first (making border-point assignment slightly order-dependent in DBSCAN).
- **Common Trap:** Forgetting that `min_samples` in scikit-learn **includes the point itself** (so `min_samples=5` means 4 *other* neighbors within `eps`).
</details>

<details>
<summary>2. [Basic] How do you systematically pick `eps` for DBSCAN instead of guessing?</summary>

- **Concise Answer:** Compute the distance from every point to its $k$-th nearest neighbor (where $k = \text{min\_samples} - 1$), sort those distances in ascending order, and plot them (the **k-distance graph**). The "elbow" or sharp upward bend marks the transition from dense cluster interiors to sparse noise/gaps, giving a principled `eps`.
- **Go Deeper:** Always compute this on scaled features (`StandardScaler`), and verify the resulting noise percentage `(labels == -1).mean()` is reasonable for your domain.
- **Common Trap:** Using Silhouette score blindly to tune `eps` — Silhouette penalizes non-convex shapes and can reward merging clusters or dropping half the data as `-1`.
</details>

<details>
<summary>3. [Intermediate] How does HDBSCAN solve DBSCAN's single-`eps` limitation?</summary>

- **Concise Answer:** Instead of cutting at one global radius `eps`, HDBSCAN computes each point's local core distance $\text{core}_k(x)$ and defines the mutual reachability distance $\max\{\text{core}_k(a), \text{core}_k(b), d(a, b)\}$, which pushes sparse points further apart while keeping dense regions tight. It then builds a hierarchy of all possible `eps` cuts and selects clusters that persist longest across density levels (Excess of Mass).
- **Go Deeper:** Because `min_cluster_size` is an intuitive domain parameter (e.g., "at least 20 customers per segment") rather than a geometric radius, HDBSCAN is much easier to tune on real datasets.
- **Common Trap:** Leaving `min_samples=None` when data is noisy and `min_cluster_size` is large — setting a smaller explicit `min_samples` (e.g. `min_samples=5, min_cluster_size=50`) lets you require big clusters without forcing extreme core density.
</details>

<details>
<summary>4. [Intermediate] Why is Silhouette Score misleading for DBSCAN / HDBSCAN on crescent or ring clusters?</summary>

- **Concise Answer:** Silhouette score measures Euclidean distance to the nearest neighboring cluster vs. mean intra-cluster distance, which inherently assumes convex, globular clusters. A tight ring surrounding an inner blob can have a *negative* or low Silhouette score even when DBSCAN/HDBSCAN recovered the true structure perfectly.
- **Go Deeper:** Use density-based validation (DBCV) or visual/domain inspection of cluster profiles rather than Euclidean Silhouette alone for non-convex clusters.
- **Common Trap:** Rejecting a great HDBSCAN solution because its Silhouette is lower than K-Means on curved/manifold data.
</details>

<details>
<summary>5. [Advanced] Why does `sklearn.cluster.DBSCAN` lack `.predict(X_new)`, and how do you assign new points in production?</summary>

- **Concise Answer:** DBSCAN defines clusters via connected components of training core points; adding new points could theoretically bridge two existing clusters or form a new core cluster, changing the training partition. In production, you either assign `X_new` to the cluster of its nearest training core point within `eps` (else `-1`), or train a supervised classifier (e.g., `KNeighborsClassifier` or `HistGradientBoostingClassifier`) on `(X_train, labels_)`.
- **Go Deeper:** Note that `sklearn.cluster.HDBSCAN` also does not implement `.predict()` natively (unlike the standalone `hdbscan` library's `approximate_predict`).
- **Common Trap:** Calling `dbscan.predict(X_test)` in a scikit-learn `Pipeline` — it raises `AttributeError`.
</details>

---

## 11. Further Reading
- [scikit-learn `DBSCAN` Documentation](https://scikit-learn.org/stable/modules/generated/sklearn.cluster.DBSCAN.html)
- [scikit-learn `HDBSCAN` Documentation](https://scikit-learn.org/stable/modules/generated/sklearn.cluster.HDBSCAN.html)
- [Campello, Moulavi & Sander (2013) — *Density-Based Clustering Based on Hierarchical Density Estimates*](https://link.springer.com/chapter/10.1007/978-3-642-37456-2_14)

---

**Navigation:** [Prev: 01 — Hierarchical Clustering](./01-hierarchical-clustering.md) | [Module Index](./README.md) | [Next: 03 — Gaussian Mixture Models](./03-gaussian-mixture-models.md)
