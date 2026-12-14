# Hierarchical Clustering (Model Card)

> Bottom-up (agglomerative) clustering that builds a nested tree of merges (dendrogram) using a pairwise linkage criterion.

| Metadata | Value |
| :--- | :--- |
| **Category** | Unsupervised (Clustering) |
| **Level** | Beginner |
| **Prerequisites** | [00 — K-Means & MiniBatchKMeans](./00-k-means-and-minibatch.md), [02 — Preprocessing Toolkit](../02-preprocessing-toolkit/README.md) |
| **Time to Read** | 15–20 minutes |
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
- **Core Idea:** `AgglomerativeClustering` starts with every observation as its own singleton cluster ($n$ clusters) and iteratively merges the two closest clusters until a single root cluster remains (or `n_clusters` / `distance_threshold` is reached). How "closest" is defined between two clusters $A$ and $B$ is governed by the **linkage criterion**:
  - **Ward (`'ward'`):** Minimizes the increase in total within-cluster variance (inertia) upon merging $A$ and $B$:
    $$\Delta(A, B) = \frac{|A||B|}{|A| + |B|} \|\mu_A - \mu_B\|_2^2$$
    *(Requires `metric='euclidean'`.)*
  - **Single (`'single'`):** $\min_{a \in A, b \in B} d(a, b)$ — captures elongated shapes, prone to chaining.
  - **Complete (`'complete'`):** $\max_{a \in A, b \in B} d(a, b)$ — favors compact, equal-diameter clusters.
  - **Average (`'average'`):** $\frac{1}{|A||B|} \sum_{a \in A, b \in B} d(a, b)$ — balanced compromise; works with any metric.
- **How It Learns (Diagram):**

```mermaid
flowchart LR
    X["Scaled Features X (or Distance Matrix)"] --> Init["N Singleton Clusters"]
    Init --> Dist["Compute Pairwise Cluster Distances (Linkage)"]
    Dist --> Merge["Merge Closest Pair (A, B)"]
    Merge --> Stop{"Reached n_clusters or distance_threshold?"}
    Stop -- No --> Dist
    Stop -- Yes --> Out["labels_ + children_ + distances_"]
```

- **Complexity:** Training $O(n^2 \log n)$ time (or $O(n^2)$ for single linkage) and $O(n^2)$ memory for the pairwise distance matrix without a `connectivity` graph. **No native `.predict(X_new)`** (transductive).

### Hand-Worked Numeric Example
Consider 4 1D points $x_1 = 1, x_2 = 2, x_3 = 5, x_4 = 7$ using **complete linkage** with Euclidean distance:
1. **Initial pairwise distances:** $d(1,2)=1$, $d(1,5)=4$, $d(1,7)=6$, $d(2,5)=3$, $d(2,7)=5$, $d(5,7)=2$.
2. **Merge 1:** Minimum distance is $d(1,2) = 1 \Rightarrow$ merge $\{1, 2\}$.
3. **Update complete-linkage distances to $\{1, 2\}$:**
   - $d_{\text{complete}}(\{1,2\}, \{5\}) = \max(d(1,5), d(2,5)) = \max(4, 3) = 4$.
   - $d_{\text{complete}}(\{1,2\}, \{7\}) = \max(d(1,7), d(2,7)) = \max(6, 5) = 6$.
   - Remaining: $d(\{5\}, \{7\}) = 2$.
4. **Merge 2:** Minimum distance is $d(\{5\}, \{7\}) = 2 \Rightarrow$ merge $\{5, 7\}$.
   - Cutting the dendrogram at `n_clusters=2` (or `distance_threshold=3.0`) yields $\{1, 2\}$ and $\{5, 7\}$.
5. **Merge 3 (root):** $d_{\text{complete}}(\{1,2\}, \{5,7\}) = \max(4, 6, 3, 5) = 6$.

---

## 2. When to Use (and When NOT to Use)
- **Use When:**
  - You want a **taxonomy / hierarchy** (dendrogram) to inspect cluster granularity at multiple levels before choosing a cut.
  - Dataset is small-to-medium ($n \le 10\text{k}$–$20\text{k}$) and you want deterministic results without random restarts.
  - You have a **custom distance/connectivity matrix** (e.g., spatial adjacency graph, cosine distance on embeddings).
- **Avoid When:**
  - Dataset is large ($n > 50\text{k}$) without sparse `connectivity` constraints — $O(n^2)$ memory will OOM.
  - You need fast `.predict(X_new)` on unseen production rows (use `kmeans` or `gmm`, or train a classifier on the resulting cluster labels).
  - Data has heavy noise/outliers that should be excluded rather than forced into a merge (`hdbscan` is better).

---

## 3. Data It Needs (Inputs & Preprocessing)
> Preprocessing pipelines live in the shared toolkit ([02 — Preprocessing Toolkit](../02-preprocessing-toolkit/README.md)).

| Requirement | Detail | Toolkit Helper / Notes |
| :--- | :--- | :--- |
| **Task Type** | Unsupervised Clustering (`clustering`) | `REGISTRY["agglomerative"]` |
| **Feature Types** | Numeric features, or precomputed pairwise distance matrix (`metric='precomputed'`) | Scale numeric features first |
| **Minimum Data Size + Reason** | Works even on tiny $n$ ($n \ge 5$) since no parametric centroid estimation is needed | Upper bound is memory: $n \lesssim 20\text{k}$ without connectivity |
| **Feature Scaling** | **Required** for Euclidean/Ward/Manhattan metrics; optional for cosine | `build_preprocessor("numeric_scaled", roles)` |
| **Native NaN Handling** | **No** — raises `ValueError` on `NaN` | Imputed via `SimpleImputer` in toolkit |
| **Native Categorical Handling** | **No** — requires encoding (or Gower distance via `metric='precomputed'`) | `categorical_onehot` for low-cardinality columns |
| **Outlier Sensitivity** | **High** for `single` (chaining) and `complete` (max distance); **Moderate** for `average` / `ward` | Clip outliers or switch to `hdbscan` |
| **Cluster-Size Imbalance Sensitivity** | **High** for `ward` (favors equal-size spherical clusters); **Low** for `single` | Choose linkage to match domain geometry |
| **Multicollinearity Sensitivity** | **Moderate** — redundant features overweight that direction in Euclidean distance | Apply `pca` if $d$ is large/collinear |
| **High-Dimensional Behavior** | Euclidean distances concentrate in high $d$; cosine metric (`linkage='average'`) or `pca` helps | Use `pca` or cosine metric |
| **Needs Labels (`y`)** | **No** — purely unsupervised (`fit_predict(X)`) | Labels used only for external validation |
| **Toolkit Recipe Name** | `"numeric_scaled"` | `build_preprocessor("numeric_scaled", roles)` |
| **Common Data Mistakes** | Using `linkage='ward'` with non-Euclidean `metric`, passing $n > 50\text{k}$ dense matrix, forgetting to scale | Keep `metric='euclidean'` for Ward |

---

## 4. How to Use It (Toolkit Call)
> **Rule:** Maximum 1 code block (<= 5 lines) calling `ml_toolkit`.

1. **Scale features:** Transform numeric features with `build_preprocessor("numeric_scaled", roles)`.
2. **Choose linkage & stopping rule:** Pick `linkage='ward'` (default) for compact clusters or `'average'` for custom metrics, and set either `n_clusters` or `distance_threshold` (with `n_clusters=None`).
3. **Fit & assign:** Call `model.fit_predict(X_scaled)` (note: `AgglomerativeClustering` has no `.predict()`).
4. **Evaluate & profile:** Score with `evaluate_clustering(X_scaled, labels)` and profile clusters via [06 — Cluster Profiling](../13-postprocessing-toolkit/06-cluster-profiling.md).

```python
from sklearn.datasets import make_blobs
from ml_toolkit.model_zoo import get_model
from ml_toolkit.evaluate import evaluate_clustering
X, _ = make_blobs(n_samples=150, centers=3, cluster_std=0.6, random_state=42)
print(evaluate_clustering(X, get_model("agglomerative").fit_predict(X)))
```

**Observed Output (scratch-verified):**
```text
{'n_clusters': 3.0, 'silhouette': 0.9071754292938268}
```

---

## 5. What It Produces (Outputs & Artifacts)
- **Output Type & Shape:** `fit_predict(X)` returns 1D integer array `labels` of shape `(n_samples,)` in `{0, ..., n_clusters - 1}`.
- **Labels vs Probabilities vs Scores:** Produces **hard cluster assignments** only (no probabilities, no `.predict()`).
- **Fitted Attributes:**
  - `labels_`: cluster assignment for each training sample.
  - `n_clusters_`: number of clusters found (especially useful when cutting by `distance_threshold`).
  - `children_`: shape `(n_samples - 1, 2)` — merge tree (which two nodes merged at each step; used to plot a dendrogram).
  - `distances_`: merge distances at each step (populated when `compute_distances=True` or `distance_threshold` is set).
  - `n_connected_components_`: connected components in the graph.

---

## 6. Key Hyperparameters
> Defaults verified against `E:\Learning\ML-scratch\registry_params.json` (scikit-learn `1.9.1`).

| Parameter | Meaning | Default (`sklearn`) | Typical Range | Effect When Increased | Tune-First Priority |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `n_clusters` | Target number of clusters (must be `None` if `distance_threshold` is set) | `2` *(toolkit: `3`)* | `2`–`30` or `None` | Finer clusters, smaller within-cluster variance | **1 (Highest)** |
| `linkage` | Cluster-to-cluster distance rule | `'ward'` | `'ward'`, `'complete'`, `'average'`, `'single'` | N/A (categorical choice; `'ward'` = compact, `'single'` = chaining) | **1 (Highest)** |
| `metric` | Pointwise distance metric | `'euclidean'` | `'euclidean'`, `'manhattan'`, `'cosine'`, `'precomputed'` | N/A (must be `'euclidean'` when `linkage='ward'`) | **2** |
| `distance_threshold` | Linkage distance above which clusters are not merged | `None` | `0.5`–`50.0` (data-dependent) | Fewer, larger clusters; automatically determines `n_clusters_` | **2** (if $K$ unknown) |
| `connectivity` | Sparse adjacency matrix constraining which clusters can merge | `None` | `kneighbors_graph(...)` | Enforces spatial/graph contiguity and cuts memory | **3** (for graphs/images) |
| `compute_distances` | Whether to store merge distances for dendrogram plotting | `False` | `True`, `False` | Slightly more memory; enables dendrogram visualization | Low |

---

## 7. Evaluation & Diagnostics
- **Primary Metrics:** Silhouette score (`evaluate_clustering`), Davies-Bouldin index, and **cophenetic correlation** (how faithfully the dendrogram preserves original pairwise distances).
- **Diagnostic Checks:**
  - Inspect the dendrogram (via `scipy.cluster.hierarchy.dendrogram` or `children_` + `distances_`) for large vertical jumps between merges — a large gap suggests a natural `distance_threshold`.
  - Check for **single-linkage chaining** (one giant cluster + many tiny 1–2 point clusters).

---

## 8. Pitfalls & Failure Modes

| Pitfall | Symptom | Root Cause | Fix |
| :--- | :--- | :--- | :--- |
| Calling `.predict(X_new)` | `AttributeError` | Agglomerative clustering is transductive (tree built on training points only) | Use `kmeans`/`gmm`, or train a classifier on `labels_` |
| Single-linkage chaining | One mega-cluster absorbing 95% of points + tiny outliers | A few bridge points link two dense blobs | Switch to `'ward'` or `'average'` linkage, or use `hdbscan` |
| Out-of-memory on large $n$ | Crash or extreme slowdown at $n > 30\text{k}$ | Dense $O(n^2)$ pairwise distance matrix | Supply sparse `connectivity` graph or use `minibatch_kmeans` |
| `ward` + `cosine` error | `ValueError` at fit time | Ward's variance-minimization formula is defined only for Euclidean distance | Use `linkage='average'` with `metric='cosine'` |

---

## 9. Comparison with Nearest Alternatives

| Dimension | `AgglomerativeClustering` | `KMeans` | `HDBSCAN` |
| :--- | :--- | :--- | :--- |
| **Output Structure** | Full merge hierarchy (dendrogram) | Flat partition | Condensed density hierarchy + flat cut |
| **Determinism** | 100% deterministic | Stochastic init (`random_state`) | Deterministic |
| **Out-of-sample `.predict()`** | No | Yes | No (in `sklearn`) |
| **Memory Complexity** | $O(n^2)$ without connectivity | $O(n d)$ | $O(n \log n)$–$O(n^2)$ |
| **Noise Rejection** | No (forces every point into tree) | No | Yes (`-1` label) |

---

## 10. Interview Questions

<details>
<summary>1. [Basic] What is the difference between single, complete, average, and Ward linkage?</summary>

- **Concise Answer:** Single linkage uses the minimum pairwise distance between two clusters (can trace elongated shapes, but suffers from chaining). Complete linkage uses the maximum distance (compact clusters, sensitive to outliers). Average linkage uses the mean pairwise distance. Ward linkage merges the pair that minimizes the increase in total within-cluster squared Euclidean error.
- **Go Deeper:** Ward linkage is the hierarchical analogue of K-Means' inertia objective and tends to produce the most balanced, spherical clusters on tabular numeric data.
- **Common Trap:** Trying to use `linkage='ward'` with `metric='cosine'` or `'manhattan'` — scikit-learn raises a `ValueError` because Ward's Lance-Williams update assumes Euclidean geometry.
</details>

<details>
<summary>2. [Basic] Why doesn't `AgglomerativeClustering` have a `.predict()` method?</summary>

- **Concise Answer:** Agglomerative clustering is a transductive algorithm that builds a merge tree over a fixed set of training points without learning parametric cluster boundaries or centroids. To assign new points, you must either refit on the combined data, assign each new point to the nearest cluster centroid/exemplar, or train a supervised classifier (e.g., KNN or LogisticRegression) on `(X_train, labels_)`.
- **Go Deeper:** In production pipelines where new records arrive continuously, `KMeans` or `GaussianMixture` is preferred over `AgglomerativeClustering`.
- **Common Trap:** Confusing `fit_predict()` (which works on training data) with `predict()` (which does not exist on `AgglomerativeClustering`).
</details>

<details>
<summary>3. [Intermediate] How can you scale Agglomerative Clustering to larger datasets (e.g., 50,000+ points)?</summary>

- **Concise Answer:** Pass a sparse `connectivity` matrix (such as `sklearn.neighbors.kneighbors_graph(X, n_neighbors=10)`) so the algorithm only considers merges between graph-connected neighbors, reducing memory and runtime dramatically. Alternatively, pre-cluster into e.g. 500 micro-clusters with `MiniBatchKMeans` and run `AgglomerativeClustering` on the 500 centroids.
- **Go Deeper:** Using `connectivity` also enforces spatial/topological contiguity, which is standard in image segmentation and spatial/geographical clustering.
- **Common Trap:** Using `connectivity` without checking connected components — if the $k$-NN graph is disconnected, `AgglomerativeClustering` warns and merges components arbitrarily at the end.
</details>

<details>
<summary>4. [Intermediate] How do you choose `distance_threshold` vs `n_clusters`?</summary>

- **Concise Answer:** Set `n_clusters=K` when business requirements dictate a fixed number of segments. Set `n_clusters=None` and `distance_threshold=T` when you want the data's natural scale to determine the cluster count — typically chosen by plotting the dendrogram (`compute_distances=True`) and cutting across the longest vertical stem (largest merge-distance jump).
- **Go Deeper:** `distance_threshold` is measured in the units of the chosen linkage and metric, so it is sensitive to feature scaling and sample size under Ward linkage (since Ward distance scales with $\sqrt{|A||B|/(|A|+|B|)}$).
- **Common Trap:** Leaving `n_clusters=2` (the default) when setting `distance_threshold` — scikit-learn requires `n_clusters=None` whenever `distance_threshold` is not `None`.
</details>

<details>
<summary>5. [Advanced] Why are greedy hierarchical merges irreversible, and when does that hurt?</summary>

- **Concise Answer:** Once two points or subclusters are merged early in the bottom-up pass, they can never be split apart in later steps. If an early greedy merge is suboptimal due to local noise or a bridge point, that error propagates all the way up the dendrogram.
- **Go Deeper:** Unlike K-Means (which can reassign points across iterations), agglomerative clustering never revisits earlier decisions. This is why `Ward` linkage is often used as a smart initialization for K-Means, or vice versa.
- **Common Trap:** Assuming a dendrogram cut at $K$ clusters always has lower inertia than K-Means with $K$ clusters — K-Means can refine assignments globally, whereas Ward's greedy cut cannot.
</details>

---

## 11. Further Reading
- [scikit-learn `AgglomerativeClustering` Documentation](https://scikit-learn.org/stable/modules/generated/sklearn.cluster.AgglomerativeClustering.html)
- [scikit-learn Hierarchical Clustering User Guide](https://scikit-learn.org/stable/modules/clustering.html#hierarchical-clustering)

---

**Navigation:** [Prev: 00 — K-Means & MiniBatchKMeans](./00-k-means-and-minibatch.md) | [Module Index](./README.md) | [Next: 02 — DBSCAN & HDBSCAN](./02-dbscan-and-hdbscan.md)
