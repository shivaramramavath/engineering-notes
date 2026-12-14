# K-Means & MiniBatchKMeans (Model Card)

> Centroid-based partitional clustering that minimizes within-cluster squared Euclidean distance (inertia) via alternating assignment and centroid updates.

| Metadata | Value |
| :--- | :--- |
| **Category** | Unsupervised (Clustering) |
| **Level** | Beginner |
| **Prerequisites** | [02 — Preprocessing Toolkit](../02-preprocessing-toolkit/README.md), [03 — Model Registry](../03-model-registry/00-the-model-zoo-registry-and-defaults.md) |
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
- **Core Idea:** K-Means partitions $n$ points into $K$ disjoint clusters $\{C_1, \dots, C_K\}$ by placing $K$ centroids $\{\mu_1, \dots, \mu_K\}$ so that each point belongs to its nearest centroid and total within-cluster sum of squares (inertia) is minimized:
  $$\min_{C_1,\dots,C_K} \sum_{k=1}^{K} \sum_{x_i \in C_k} \|x_i - \mu_k\|_2^2, \quad \mu_k = \frac{1}{|C_k|} \sum_{x_i \in C_k} x_i$$
  Lloyd's algorithm alternates between (1) assigning each point to its closest centroid and (2) recomputing each centroid as the mean of its assigned points. `MiniBatchKMeans` replaces the full-dataset pass with random mini-batches of size `batch_size`, trading a tiny amount of inertia for dramatic speedups on large $n$.
- **How It Learns (Diagram):**

```mermaid
flowchart LR
    X["Scaled Features X"] --> Init["k-means++ Init (K centroids)"]
    Init --> Assign["Assign each x_i to nearest mu_k"]
    Assign --> Update["Update mu_k = mean(C_k) (or mini-batch step)"]
    Update --> Conv{"Shift <= tol or max_iter?"}
    Conv -- No --> Assign
    Conv -- Yes --> Out["labels_ + cluster_centers_ + inertia_"]
```

- **Complexity:**
  - `KMeans`: Training $O(n \cdot K \cdot d \cdot I)$ where $I$ is iterations; Inference $O(K \cdot d)$ per sample; Memory $O(n \cdot d + K \cdot d)$.
  - `MiniBatchKMeans`: Training $O(b \cdot K \cdot d \cdot I)$ with $b = \text{batch\_size} \ll n$; Memory $O(b \cdot d + K \cdot d)$.

### Hand-Worked Numeric Example
Suppose $K = 2$ and 1D points $X = \{1, 2, 8, 9\}$ with initial centroids $\mu_1^{(0)} = 1$, $\mu_2^{(0)} = 2$:
1. **Assign step 1:** Distances to $(1, 2)$:
   - $x=1$: $|1-1|=0 < |1-2|=1 \Rightarrow C_1$
   - $x=2$: $|2-1|=1 > |2-2|=0 \Rightarrow C_2$
   - $x=8$: $|8-1|=7 > |8-2|=6 \Rightarrow C_2$
   - $x=9$: $|9-1|=8 > |9-2|=7 \Rightarrow C_2$
   So $C_1 = \{1\}$, $C_2 = \{2, 8, 9\}$.
2. **Update step 1:** $\mu_1^{(1)} = 1.0$, $\mu_2^{(1)} = \frac{2+8+9}{3} = 6.33$.
3. **Assign step 2:** $x=1, 2$ are closer to $1.0$; $x=8, 9$ are closer to $6.33$. So $C_1 = \{1, 2\}$, $C_2 = \{8, 9\}$.
4. **Update step 2:** $\mu_1^{(2)} = 1.5$, $\mu_2^{(2)} = 8.5$. Next assignment does not change $\Rightarrow$ **converged**.
5. **Final Inertia:** $(1-1.5)^2 + (2-1.5)^2 + (8-8.5)^2 + (9-8.5)^2 = 0.25 + 0.25 + 0.25 + 0.25 = 1.0$.

---

## 2. When to Use (and When NOT to Use)
- **Use When:**
  - Clusters are roughly spherical, similar in size/variance, and linearly separable (Voronoi cells).
  - You need a fast, deterministic-with-seed baseline that scales to $10^5$–$10^7$ rows (`minibatch_kmeans`).
  - You need fast `.predict(X_new)` assignment for unseen samples in production.
- **Avoid When:**
  - Clusters are non-convex (moons, rings), heavily elongated, or have wildly different densities/sizes.
  - Data contains extreme outliers (squared error pulls centroids toward outliers) or you need explicit noise rejection (`-1` labels).
  - Features are unscaled or predominantly high-cardinality categoricals without meaningful Euclidean geometry.

---

## 3. Data It Needs (Inputs & Preprocessing)
> Preprocessing pipelines live in the shared toolkit ([02 — Preprocessing Toolkit](../02-preprocessing-toolkit/README.md)) — do not duplicate boilerplate here.

| Requirement | Detail | Toolkit Helper / Notes |
| :--- | :--- | :--- |
| **Task Type** | Unsupervised Clustering (`clustering`) | `REGISTRY["kmeans"]`, `REGISTRY["minibatch_kmeans"]` |
| **Feature Types** | Continuous numeric (or dense embeddings) | Avoid raw categoricals; Euclidean distance must be meaningful |
| **Minimum Data Size + Reason** | $\ge 10 \cdot K$ samples (ideally $\ge 50 \cdot K$); too few samples per cluster destabilize means | Use `agglomerative` on tiny $n$ |
| **Feature Scaling** | **Required** — largest-variance feature dominates squared Euclidean distance | `build_preprocessor("numeric_scaled", roles)` |
| **Native NaN Handling** | **No** — raises `ValueError` on `NaN`/`inf` | Imputed via `SimpleImputer(strategy="median")` in toolkit |
| **Native Categorical Handling** | **No** — must encode; one-hot works only for low cardinality | `categorical_onehot` (watch dimensionality) |
| **Outlier Sensitivity** | **High** — squared loss $\lVert x - \mu \rVert_2^2$ drags centroids toward extremes | Winsorize/clip or use `hdbscan` |
| **Cluster-Size Imbalance Sensitivity** | **High** — splits large clusters or merges small ones to minimize total SSE | Use `gmm` or `hdbscan` for unequal sizes |
| **Multicollinearity Sensitivity** | **Moderate** — correlated features effectively double-weight that latent direction in Euclidean distance | Apply `pca` before K-Means if features are redundant |
| **High-Dimensional Behavior** | Degrades ($d \gtrsim 50$) as pairwise Euclidean distances concentrate (curse of dimensionality) | Reduce via `pca` / `truncated_svd` first |
| **Needs Labels (`y`)** | **No** — purely unsupervised (`fit(X)` / `fit_predict(X)`) | Optional ground-truth `y` used only for external validation (ARI/NMI) |
| **Toolkit Recipe Name** | `"numeric_scaled"` (or `"pca"` output) | `build_preprocessor("numeric_scaled", roles)` |
| **Common Data Mistakes** | Forgetting `StandardScaler`, clustering raw IDs/timestamps, using one-hot on high-cardinality columns | Drop IDs; scale all numeric features |

---

## 4. How to Use It (Toolkit Call)
> **Rule:** Maximum 1 code block (<= 5 lines) calling `ml_toolkit`.

1. **Prepare scaled features:** Pass your numeric DataFrame through `build_preprocessor("numeric_scaled", roles)` so every feature has zero mean and unit variance.
2. **Instantiate from registry:** Call `get_model("kmeans", n_clusters=K)` (or `"minibatch_kmeans"` for $n > 50\text{k}$).
3. **Fit and assign:** Call `labels = model.fit_predict(X_scaled)` to obtain integer cluster IDs $0 \dots K-1$.
4. **Evaluate & profile:** Pass `(X_scaled, labels)` to `evaluate_clustering`, then inspect per-cluster feature medians/means using [06 — Cluster Profiling](../13-postprocessing-toolkit/06-cluster-profiling.md).

```python
from sklearn.datasets import make_blobs
from ml_toolkit.model_zoo import get_model
from ml_toolkit.evaluate import evaluate_clustering
X, _ = make_blobs(n_samples=150, centers=3, cluster_std=0.6, random_state=42)
print(evaluate_clustering(X, get_model("kmeans").fit_predict(X)))
```

**Observed Output (scratch-verified):**
```text
{'n_clusters': 3.0, 'silhouette': 0.9071754292938268}
```
*(In `ML-scratch`, `minibatch_kmeans` on the same 150-point dataset also yields `{'n_clusters': 3.0, 'silhouette': 0.9071754292938268}`.)*

---

## 5. What It Produces (Outputs & Artifacts)
- **Output Type & Shape:**
  - `fit_predict(X)` / `predict(X)`: 1D integer array `labels` of shape `(n_samples,)` with values in `{0, 1, ..., n_clusters - 1}`.
  - `transform(X)`: 2D float array of shape `(n_samples, n_clusters)` giving Euclidean distances from each sample to each centroid (useful as nonlinear distance features).
- **Labels vs Probabilities vs Scores:** Produces **hard cluster assignments** only (no calibrated probabilities; use `gmm` if soft responsibilities are needed). Negative inertia (`score(X)`) serves as a closeness score.
- **Fitted Attributes:**
  - `cluster_centers_`: shape `(n_clusters, n_features)` — centroid coordinates in the preprocessed feature space.
  - `labels_`: training cluster assignments.
  - `inertia_`: total within-cluster sum of squared distances (SSE).
  - `n_iter_`: iterations run to convergence.
- **Downstream Postprocessing:** Profile cluster centroids and sizes in original units via [13 — Cluster Profiling](../13-postprocessing-toolkit/06-cluster-profiling.md) and invert scaling via [01 — Inverse Transforms](../13-postprocessing-toolkit/01-inverse-transforms.md).

---

## 6. Key Hyperparameters
> Defaults verified against `E:\Learning\ML-scratch\registry_params.json` (scikit-learn `1.9.1`).

### `KMeans` (`kmeans`)
| Parameter | Meaning | Default (`sklearn`) | Typical Range | Effect When Increased | Tune-First Priority |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `n_clusters` | Number of clusters $K$ | `8` *(toolkit: `3`)* | `2`–`50` | Finer partitions; inertia strictly decreases | **1 (Highest)** |
| `init` | Centroid initialization strategy | `'k-means++'` | `'k-means++'`, `'random'` | `'k-means++'` spreads initial centers, avoiding poor local minima | Keep `'k-means++'` |
| `n_init` | Independent restarts; best inertia kept | `'auto'` | `'auto'`, `10`–`20` | More restarts $\rightarrow$ lower chance of bad local minimum, slower fit | **2** |
| `max_iter` | Max Lloyd iterations per restart | `300` | `100`–`1000` | Allows convergence on complex/large data | Low |
| `tol` | Relative Frobenius norm change to stop | `0.0001` | `1e-5`–`1e-3` | Larger `tol` stops earlier (faster, slightly looser centroids) | Low |
| `algorithm` | Lloyd variant | `'lloyd'` | `'lloyd'`, `'elkan'` | `'elkan'` uses triangle inequality (faster on well-separated $d$, more memory) | Low |

### `MiniBatchKMeans` (`minibatch_kmeans`) Additional Parameters
| Parameter | Meaning | Default (`sklearn`) | Typical Range | Effect When Increased | Tune-First Priority |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `batch_size` | Samples per mini-batch update | `1024` | `256`–`4096` | Smoother centroid updates, closer to full K-Means, higher memory | **2** |
| `max_no_improvement` | Early stopping patience on smoothed inertia | `10` | `5`–`30` | Trains longer before stopping | Low |
| `reassignment_ratio` | Fraction of max count below which empty/tiny centers are reassigned | `0.01` | `0.001`–`0.05` | More aggressive rescue of dead centroids | Low |

---

## 7. Evaluation & Diagnostics
- **Primary Metrics:** Silhouette score (via `evaluate_clustering`), Calinski-Harabasz index, Davies-Bouldin index, and inertia (Elbow curve) — see [05 — Choosing the Number of Clusters](./05-choosing-the-number-of-clusters.md) and [14 — Metrics by Task](../14-evaluation-toolkit/00-metrics-by-task.md).
- **Diagnostic Checks:**
  - Plot silhouette width per cluster to spot split/merged clusters.
  - Check cluster size distribution: empty or 1-point clusters indicate $K$ is too high or outliers are dominating.
  - Measure stability (Adjusted Rand Index across random seeds / bootstrap resamples).

---

## 8. Pitfalls & Failure Modes

| Pitfall | Symptom | Root Cause | Fix |
| :--- | :--- | :--- | :--- |
| Unscaled features | Clusters align along a single high-magnitude column (e.g. income) | Squared Euclidean distance is scale-dependent | Always apply `StandardScaler` (`"numeric_scaled"`) |
| Wrong $K$ | Arbitrary splits of natural blobs or merged distinct groups | $K$ is fixed a priori by the user | Sweep $K$ with Silhouette + Elbow + stability ([Note 05](./05-choosing-the-number-of-clusters.md)) |
| Non-spherical / moon data | Crescent clusters sliced linearly down the middle | K-Means partitions space into convex Voronoi cells | Switch to `dbscan`, `hdbscan`, or `spectral_clustering` |
| Outlier capture | One centroid sits alone on 1–2 extreme points | Squared loss gives outliers quadratic pull | Clip/remove outliers or use `hdbscan` |

---

## 9. Comparison with Nearest Alternatives

| Dimension | `KMeans` / `MiniBatchKMeans` | `GaussianMixture` (`gmm`) | `HDBSCAN` (`hdbscan`) |
| :--- | :--- | :--- | :--- |
| **Cluster Shape** | Spherical (isotropic) | Elliptical (full/tied/diag covariance) | Arbitrary connected density |
| **Noise / Outliers** | Assigned to nearest centroid | Low log-likelihood, still assigned | Explicitly labeled `-1` |
| **Requires $K$ upfront?** | Yes | Yes | No |
| **Inference `.predict(X)`** | Fast ($O(Kd)$) | Fast ($O(Kd^2)$) + soft `predict_proba` | Approximate (`approximate_predict` in standalone; not in `sklearn.cluster.HDBSCAN`) |
| **Scalability** | Very high (`MiniBatchKMeans` scales to millions) | Moderate ($O(nKd^2)$) | Moderate ($O(n \log n)$–$O(n^2)$) |

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Why must features be scaled before running K-Means?</summary>

- **Concise Answer:** K-Means minimizes squared Euclidean distance $\sum \|x_i - \mu_k\|_2^2$. A feature with range $[0, 100{,}000]$ contributes $10^{10}$ times more squared difference than a feature in $[0, 1]$, so unscaled features cause K-Means to cluster almost exclusively along the largest-scale column.
- **Go Deeper:** Even after `StandardScaler`, features with skewed outliers still inflate variance; `RobustScaler` or log-transforms can help before scaling.
- **Common Trap:** Saying "K-Means doesn't converge without scaling" — it still converges, just to a meaningless solution dominated by one feature.
</details>

<details>
<summary>2. [Basic] How does `k-means++` initialization improve over random initialization?</summary>

- **Concise Answer:** Random initialization can place two centroids in the same dense region, trapping Lloyd's algorithm in a poor local minimum. `k-means++` picks the first centroid uniformly at random, then samples each subsequent centroid with probability proportional to $D(x)^2$ (squared distance to the nearest existing centroid), spreading initial centers apart.
- **Go Deeper:** `k-means++` achieves an $O(\log K)$-competitive expected inertia guarantee before Lloyd's steps even begin.
- **Common Trap:** Assuming `k-means++` guarantees the global optimum — it is still stochastic and should be paired with `n_init` restarts or a fixed `random_state`.
</details>

<details>
<summary>3. [Intermediate] When should you choose `MiniBatchKMeans` over `KMeans`, and what do you give up?</summary>

- **Concise Answer:** Choose `MiniBatchKMeans` when $n$ exceeds ~50,000–100,000 rows or when memory/latency constraints prevent full-dataset passes. It updates centroids using random mini-batches (`batch_size=1024`), running orders of magnitude faster while typically achieving within 1–3% of full K-Means inertia.
- **Go Deeper:** `MiniBatchKMeans` uses per-centroid learning rates $\eta_k = 1 / \text{count}_k$ so centroids stabilize as more batches are seen, and `reassignment_ratio` rescues centroids that receive too few points.
- **Common Trap:** Using `MiniBatchKMeans` on small datasets ($n < 5{,}000$) where full `KMeans` already finishes in milliseconds and gives tighter inertia.
</details>

<details>
<summary>4. [Intermediate] Why does K-Means fail on concentric rings or elongated ellipses?</summary>

- **Concise Answer:** K-Means assigns points to the nearest centroid in Euclidean distance, which mathematically partitions space into convex Voronoi polyhedra with linear boundaries. Concentric rings share the same center (so centroids overlap), and elongated ellipses cause points at the tips to be closer to a neighboring cluster's centroid.
- **Go Deeper:** K-Means is equivalent to a special case of EM for a GMM where all clusters have equal prior probability and identical isotropic covariance $\sigma^2 I$.
- **Common Trap:** Increasing `n_clusters` to "fix" non-convex shapes — that merely fragments each ring into pie slices.
</details>

<details>
<summary>5. [Advanced] Prove why Lloyd's algorithm is guaranteed to converge in finite steps.</summary>

- **Concise Answer:** There are finitely many ($K^n$) possible partitions of $n$ points into $K$ clusters. In the assignment step, each point moves only if its squared distance to the new centroid strictly decreases; in the update step, the sample mean uniquely minimizes sum of squared distances within each cluster. Because inertia strictly decreases on every non-identical step and is bounded below by $0$, Lloyd's algorithm cannot cycle and must terminate in finite steps.
- **Go Deeper:** While finite, worst-case runtime can be exponential in $n$ theoretically, though smoothed analysis shows polynomial expected time in practice.
- **Common Trap:** Confusing guaranteed convergence to a *local* minimum with convergence to the *global* minimum (which is NP-hard for general $K, d$).
</details>

---

## 11. Further Reading
- [scikit-learn `KMeans` Documentation](https://scikit-learn.org/stable/modules/generated/sklearn.cluster.KMeans.html)
- [scikit-learn `MiniBatchKMeans` Documentation](https://scikit-learn.org/stable/modules/generated/sklearn.cluster.MiniBatchKMeans.html)
- [Arthur & Vassilvitskii (2007) — *k-means++: The Advantages of Careful Seeding*](https://theory.stanford.edu/~sergei/papers/kMeansPP-soda.pdf)

---

**Navigation:** [Prev: Module Index](./README.md) | [Module Index](./README.md) | [Next: 01 — Hierarchical Clustering](./01-hierarchical-clustering.md)
