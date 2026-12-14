# Spectral Clustering (Model Card)

> Graph-based clustering that embeds points into the top eigenvectors of a similarity graph Laplacian before partitioning with K-Means or discretization.

| Metadata | Value |
| :--- | :--- |
| **Category** | Unsupervised (Clustering / Graph) |
| **Level** | Intermediate |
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
- **Core Idea:** Instead of clustering in raw Euclidean coordinates (which fails on rings, spirals, or non-convex manifolds), Spectral Clustering builds an $n \times n$ similarity (affinity) matrix $W$ (via RBF kernel $W_{ij} = \exp(-\gamma \|x_i - x_j\|_2^2)$ or a $k$-nearest-neighbors graph), forms the normalized graph Laplacian:
  $$L_{\text{sym}} = I - D^{-1/2} W D^{-1/2}, \quad D_{ii} = \sum_j W_{ij}$$
  and computes the $K$ eigenvectors corresponding to the $K$ smallest eigenvalues of $L_{\text{sym}}$. In this $K$-dimensional spectral embedding, connected manifold components become compact, linearly separable blobs that `KMeans` (or `'discretize'` / `'cluster_qr'`) easily partitions.
- **How It Learns (Diagram):**

```mermaid
flowchart LR
    X["Scaled Features X (or Affinity W)"] --> Aff["Build Affinity Graph (RBF or k-NN)"]
    Aff --> Lap["Normalized Graph Laplacian L_sym"]
    Lap --> Eig["Smallest K Eigenvectors U (n x K)"]
    Eig --> Part["Partition U (kmeans / discretize / cluster_qr)"]
    Part --> Out["labels_ (0..K-1)"]
```

- **Complexity:** Training $O(n^3)$ naive eigendecomposition (or $O(n^2)$ / sparse $O(n \cdot k_{\text{nn}} \cdot K)$ with `affinity='nearest_neighbors'` and ARPACK/AMG); Memory $O(n^2)$ for dense RBF, $O(n \cdot k_{\text{nn}})$ for sparse $k$-NN. **No `.predict(X_new)`** (transductive).

### Hand-Worked Numeric Example (2-Component Graph Laplacian)
Suppose 4 points form two disconnected pairs $\{1, 2\}$ and $\{3, 4\}$ with unit edge weights ($W_{12}=W_{21}=1$, $W_{34}=W_{43}=1$, all others $0$):
1. **Degree matrix $D$:** $D = \text{diag}(1, 1, 1, 1) = I$.
2. **Normalized Laplacian $L_{\text{sym}} = I - D^{-1/2} W D^{-1/2}$:**
   $$L_{\text{sym}} = \begin{bmatrix} 1 & -1 & 0 & 0 \\ -1 & 1 & 0 & 0 \\ 0 & 0 & 1 & -1 \\ 0 & 0 & -1 & 1 \end{bmatrix}$$
3. **Eigenvalues & Eigenvectors for $K=2$:**
   - Each $2 \times 2$ block $\begin{bmatrix}1 & -1\\ -1 & 1\end{bmatrix}$ has eigenvalues $\{0, 2\}$.
   - The $K=2$ smallest eigenvalues are both $\lambda_1 = \lambda_2 = 0$, with indicator eigenvectors:
     $$u_1 = \frac{1}{\sqrt{2}}[1, 1, 0, 0]^T, \quad u_2 = \frac{1}{\sqrt{2}}[0, 0, 1, 1]^T$$
4. **Rows of $U = [u_1, u_2]$:** Points $1, 2$ map to $(0.707, 0)$ and points $3, 4$ map to $(0, 0.707)$ — trivially separated by K-Means into $\{1, 2\}$ and $\{3, 4\}$!

---

## 2. When to Use (and When NOT to Use)
- **Use When:**
  - Clusters are **non-convex manifolds** (concentric circles, intertwined moons) where $K$ is known.
  - Data is naturally a **similarity/adjacency graph** (`affinity='precomputed'`, e.g., social networks, image superpixels).
  - Dataset is small-to-medium ($n \le 10\text{k}$–$20\text{k}$).
- **Avoid When:**
  - Dataset is large ($n > 20\text{k}$–$50\text{k}$) with dense RBF affinity — $O(n^2)$ memory and $O(n^3)$ eigensolver bottleneck.
  - You need out-of-sample `.predict(X_new)` or automatic noise `-1` rejection (use `hdbscan` instead).
  - Clusters are already spherical/elliptical (use `kmeans` or `gmm` — much faster).

---

## 3. Data It Needs (Inputs & Preprocessing)
> Preprocessing pipelines live in the shared toolkit ([02 — Preprocessing Toolkit](../02-preprocessing-toolkit/README.md)).

| Requirement | Detail | Toolkit Helper / Notes |
| :--- | :--- | :--- |
| **Task Type** | Unsupervised Clustering (`clustering`) | `REGISTRY["spectral_clustering"]` |
| **Feature Types** | Continuous numeric, or precomputed symmetric affinity matrix (`affinity='precomputed'`) | Scale numeric features first |
| **Minimum Data Size + Reason** | $n \ge 20$–$30$ (needs enough points to form a connected $k$-NN/RBF neighborhood) | Must have $n > \text{n\_neighbors}$ |
| **Feature Scaling** | **Required** — RBF `gamma` and $k$-NN distances are scale-sensitive | `build_preprocessor("numeric_scaled", roles)` |
| **Native NaN Handling** | **No** — raises `ValueError` on `NaN` | Imputed via `SimpleImputer` in toolkit |
| **Native Categorical Handling** | **No** — encode or pass precomputed similarity matrix | `categorical_onehot` (low cardinality) |
| **Outlier Sensitivity** | **Moderate** — isolated outliers can create disconnected graph components (0 eigenvalues) | Use `nearest_neighbors` or remove extreme outliers |
| **Cluster-Size Imbalance Sensitivity** | **Moderate** — normalized cut (`L_sym`) balances cluster volume better than unnormalized cut | Prefer `'cluster_qr'` or `'discretize'` on unbalanced graphs |
| **Multicollinearity Sensitivity** | **Low–Moderate** — affects Euclidean distance inside RBF/$k$-NN | Apply `pca` if $d$ is large |
| **High-Dimensional Behavior** | Degrades in raw high $d$ as RBF similarities collapse; reduce $d$ first | Apply `pca` before spectral clustering |
| **Needs Labels (`y`)** | **No** — purely unsupervised (`fit_predict(X)`) | Labels used only for external validation |
| **Toolkit Recipe Name** | `"numeric_scaled"` | `build_preprocessor("numeric_scaled", roles)` |
| **Common Data Mistakes** | Leaving `affinity='rbf'` with unscaled features, ignoring disconnected-graph `UserWarning`, passing $n > 30\text{k}$ | Use `affinity='nearest_neighbors'` for manifold data |

---

## 4. How to Use It (Toolkit Call)
> **Rule:** Maximum 1 code block (<= 5 lines) calling `ml_toolkit`.

1. **Scale features:** Pass numeric features through `build_preprocessor("numeric_scaled", roles)`.
2. **Choose affinity & $K$:** Use `get_model("spectral_clustering", n_clusters=K, affinity="nearest_neighbors", n_neighbors=10)` for manifolds, or `affinity="rbf"` with tuned `gamma`.
3. **Fit & assign:** Call `labels = model.fit_predict(X_scaled)` (no `.predict()` method).
4. **Evaluate & profile:** Score with `evaluate_clustering` (note: Silhouette can under-score non-convex manifolds) and profile via [06 — Cluster Profiling](../13-postprocessing-toolkit/06-cluster-profiling.md).

```python
from sklearn.datasets import make_blobs
from ml_toolkit.model_zoo import get_model
from ml_toolkit.evaluate import evaluate_clustering
X, _ = make_blobs(n_samples=150, centers=3, cluster_std=0.6, random_state=42)
print(evaluate_clustering(X, get_model("spectral_clustering").fit_predict(X)))
```

**Observed Output (scratch-verified):**
```text
{'n_clusters': 3.0, 'silhouette': 0.9071754292938268}
```
*(Note: `sklearn` may emit `UserWarning: Graph is not fully connected` when `n_neighbors=5` leaves separated blobs as disconnected components — which is harmless when those components *are* the clusters, or you can increase `n_neighbors`.)*

---

## 5. What It Produces (Outputs & Artifacts)
- **Output Type & Shape:** `fit_predict(X)` returns 1D integer array `labels` of shape `(n_samples,)` in `{0, ..., n_clusters - 1}`.
- **Labels vs Probabilities vs Scores:** Produces **hard cluster assignments** only (no probabilities, no `.predict()`).
- **Fitted Attributes:**
  - `labels_`: cluster labels for training samples.
  - `affinity_matrix_`: shape `(n_samples, n_samples)` — the constructed (or precomputed) similarity matrix.
  - `n_features_in_`: number of input features seen during `fit`.

---

## 6. Key Hyperparameters
> Defaults verified against `E:\Learning\ML-scratch\registry_params.json` (scikit-learn `1.9.1`).

| Parameter | Meaning | Default (`sklearn`) | Typical Range | Effect When Increased | Tune-First Priority |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `n_clusters` | Number of clusters $K$ | `8` *(toolkit: `3`)* | `2`–`20` | More clusters; uses top $K$ eigenvectors | **1 (Highest)** |
| `affinity` | How similarity matrix $W$ is built | `'rbf'` *(toolkit: `'nearest_neighbors'`)* | `'rbf'`, `'nearest_neighbors'`, `'precomputed'` | `'nearest_neighbors'` is sparse & scales better than dense `'rbf'` | **1 (Highest)** |
| `n_neighbors` | Neighbors for `affinity='nearest_neighbors'` | `10` *(toolkit: `5`)* | `5`–`30` | Denser graph; avoids disconnected components but can bridge close clusters | **2** (if `nearest_neighbors`) |
| `gamma` | RBF kernel width $\exp(-\gamma \|x-y\|^2)$ | `1.0` | `0.01`–`10.0` | Larger `gamma` = sharper, narrower local neighborhoods | **2** (if `rbf`) |
| `assign_labels` | Final partitioning algorithm on eigenvectors | `'kmeans'` | `'kmeans'`, `'discretize'`, `'cluster_qr'` | `'cluster_qr'` is deterministic, fast, and often more accurate on unbalanced graphs | **3** |
| `n_init` | Restarts for `assign_labels='kmeans'` | `10` | `10`–`20` | More stable final K-Means step | Low |
| `n_components` | Number of eigenvectors used (defaults to `n_clusters`) | `None` | `n_clusters` | Usually leave `None` | Low |

---

## 7. Evaluation & Diagnostics
- **Primary Metrics:** Normalized Cut / Modularity (for graphs), External ARI/NMI (if ground-truth labels exist in validation), and Silhouette score (`evaluate_clustering` — best for convex clusters; use visual/domain checks for manifolds).
- **Diagnostic Checks:**
  - Inspect the **eigenvalue spectrum** of $L_{\text{sym}}$ (**eigengap heuristic**): a large gap between $\lambda_K$ and $\lambda_{K+1}$ strongly indicates $K$ natural clusters.
  - Watch for `UserWarning: Graph is not fully connected` — if unexpected, increase `n_neighbors` or decrease `gamma`.

---

## 8. Pitfalls & Failure Modes

| Pitfall | Symptom | Root Cause | Fix |
| :--- | :--- | :--- | :--- |
| Disconnected graph warning | `UserWarning` + arbitrary splits | `n_neighbors` too small or `gamma` too large (all affinities $\approx 0$) | Increase `n_neighbors` (e.g., `10`–`20`) or lower `gamma` |
| OOM / slow fit on $n > 25\text{k}$ | Memory spike or minutes-long hang | Dense `affinity='rbf'` builds $n \times n$ matrix | Use `affinity='nearest_neighbors'` or subsample + train classifier |
| Calling `.predict(X_new)` | `AttributeError` | Spectral clustering is transductive | Train a classifier on `(X_train, labels_)` for inference |
| Wrong `gamma` in RBF | All points in 1 cluster or fragmented | `gamma` too small ($\approx$ uniform graph) or too large ($\approx$ identity matrix) | Switch to `affinity='nearest_neighbors'` (much less brittle) |

---

## 9. Comparison with Nearest Alternatives

| Dimension | `SpectralClustering` | `HDBSCAN` | `KMeans` |
| :--- | :--- | :--- | :--- |
| **Non-Convex Manifolds** | Yes | Yes | No |
| **Requires $K$ upfront?** | Yes | No | Yes |
| **Noise Rejection (`-1`)** | No | Yes | No |
| **Graph / Precomputed Input** | Native (`affinity='precomputed'`) | Distance matrix only | No |
| **Scalability** | Small–Medium ($n \le 20\text{k}$) | Medium ($n \le 100\text{k}$) | Very High ($n > 1\text{M}$) |

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Why does Spectral Clustering work on concentric rings where K-Means fails?</summary>

- **Concise Answer:** K-Means operates directly in Euclidean input space, where concentric rings have the same centroid and cannot be separated by hyperplanes. Spectral Clustering first builds a local similarity graph (connecting each point to its nearest neighbors along each ring) and embeds points into the smallest eigenvectors of the graph Laplacian, mapping each connected ring to a distinct, linearly separable cluster.
- **Go Deeper:** In the ideal case of $K$ disconnected components, the $K$ eigenvectors with eigenvalue $0$ are piecewise-constant indicator vectors, so K-Means on those eigenvectors achieves 100% separation.
- **Common Trap:** Thinking Spectral Clustering uses *high*-variance eigenvectors like PCA — it actually uses the **smallest** eigenvalues of the Laplacian $L$ (which correspond to the smoothest cuts across the graph).
</details>

<details>
<summary>2. [Basic] Why is `affinity='nearest_neighbors'` often preferred over `affinity='rbf'`?</summary>

- **Concise Answer:** `affinity='rbf'` constructs a dense $n \times n$ matrix ($O(n^2)$ memory) and is very sensitive to the `gamma` scale parameter. `affinity='nearest_neighbors'` constructs a sparse graph with $O(n \cdot k)$ non-zeros, scales to much larger datasets, and adapts naturally to local neighborhood spacing.
- **Go Deeper:** For `nearest_neighbors`, the only key knob is `n_neighbors` (typically `5`–`20`), which is far more intuitive to tune than `gamma`.
- **Common Trap:** Setting `n_neighbors` too small (e.g. `2` or `3`), which fragments a single cluster into disconnected components.
</details>

<details>
<summary>3. [Intermediate] What is the "eigengap heuristic" for choosing $K$ in Spectral Clustering?</summary>

- **Concise Answer:** Sort the eigenvalues of the normalized Laplacian in ascending order: $0 = \lambda_1 \le \lambda_2 \le \dots \le \lambda_n$. The number of eigenvalues equal (or very close) to $0$ equals the number of connected components; therefore, choosing $K$ right before the largest jump $\lambda_{K+1} - \lambda_K$ (the **eigengap**) identifies the most stable graph partition.
- **Go Deeper:** By the Davis-Kahan theorem, a large eigengap guarantees that the $K$-dimensional eigenspace is stable against small perturbations in the similarity graph.
- **Common Trap:** Expecting exact zeros on noisy real-world graphs — with weak inter-cluster edges, $\lambda_1 \dots \lambda_K$ are *near* zero, not identically zero.
</details>

<details>
<summary>4. [Intermediate] What is the difference between `assign_labels='kmeans'`, `'discretize'`, and `'cluster_qr'`?</summary>

- **Concise Answer:** `'kmeans'` runs K-Means on the $K$ Laplacian eigenvectors (fast, standard, slightly stochastic). `'discretize'` iteratively finds a discrete partition matrix closest to the continuous eigenspace (less sensitive to initialization). `'cluster_qr'` uses QR decomposition with column pivoting directly on the eigenvectors — it is deterministic, requires no iterations, and often outperforms `'kmeans'` on unbalanced graphs.
- **Go Deeper:** `'cluster_qr'` was added in newer scikit-learn releases based on Damle et al. (2019) and avoids K-Means' local-minima issues in spectral embedding space.
- **Common Trap:** Leaving `assign_labels='kmeans'` without `random_state` and getting slightly different labels across runs.
</details>

<details>
<summary>5. [Advanced] Why does Spectral Clustering use the normalized Laplacian $L_{\text{sym}} = I - D^{-1/2}WD^{-1/2}$ instead of the unnormalized Laplacian $L = D - W$?</summary>

- **Concise Answer:** Minimizing the unnormalized RatioCut can trivially isolate a single outlier vertex of degree 1 because cutting 1 edge is cheap. Normalized graph cuts (NormalizedCut / $L_{\text{sym}}$) divide the cut cost by the total edge volume of each cluster, penalizing tiny isolated fragments and producing balanced clusters.
- **Go Deeper:** Shi & Malik (2000) showed that relaxing NormalizedCut leads to the generalized eigenvalue problem $(D - W)v = \lambda D v$, which is equivalent to the standard eigendecomposition of $L_{\text{sym}}$.
- **Common Trap:** Confusing graph Laplacian eigenvalues (smallest = smoothest cut) with covariance/PCA eigenvalues (largest = maximum variance).
</details>

---

## 11. Further Reading
- [scikit-learn `SpectralClustering` Documentation](https://scikit-learn.org/stable/modules/generated/sklearn.cluster.SpectralClustering.html)
- [von Luxburg (2007) — *A Tutorial on Spectral Clustering*](https://arxiv.org/abs/0711.0189)

---

**Navigation:** [Prev: 03 — Gaussian Mixture Models](./03-gaussian-mixture-models.md) | [Module Index](./README.md) | [Next: 05 — Choosing the Number of Clusters](./05-choosing-the-number-of-clusters.md)
