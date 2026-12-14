# UMAP — `umap-learn` (Model Card)

> Fast, non-linear manifold embedding that constructs a fuzzy topological graph in high dimensions and optimizes a low-dimensional layout via cross-entropy, preserving both local neighborhoods and more global structure than t-SNE.

| Metadata | Value |
| :--- | :--- |
| **Category** | Dimensionality Reduction (Non-linear Manifold, Unsupervised / Supervised) |
| **Level** | Intermediate |
| **Prerequisites** | [02-t-sne.md](./02-t-sne.md), [00-pca.md](./00-pca.md) |
| **Time to Read** | 15–20 minutes |
| **Status** | Complete (live execution **unverified — `umap-learn 0.6.0` not installed in local scratch env**) |
| **Library Baseline** | `umap-learn 0.6.0` (`umap.UMAP`; official docs) |

---

## Table of Contents
1. [What It Is](#1-what-it-is)
2. [When to Use (and When NOT to Use)](#2-when-to-use-and-when-not-to-use)
3. [Data It Needs (Inputs & Preprocessing)](#3-data-it-needs-inputs--preprocessing)
4. [How to Use It (Toolkit Call)](#4-how-to-use-it-toolkit-call)
5. [What It Produces (Outputs & Artifacts)](#5-what-it-produces-outputs--artifacts)
6. [Key Hyperparameters](#6-key-hyperparameters)
7. [Hand-Worked Numeric Example](#7-hand-worked-numeric-example)
8. [Evaluation & Diagnostics](#8-evaluation--diagnostics)
9. [Pitfalls & Failure Modes](#9-pitfalls--failure-modes)
10. [Comparison with Nearest Alternatives](#10-comparison-with-nearest-alternatives)
11. [Interview Questions](#11-interview-questions)
12. [Further Reading](#12-further-reading)

---

## 1. What It Is
- **Core Idea:** UMAP (Uniform Manifold Approximation and Projection) models the data as lying on a Riemannian manifold. It builds a weighted $k$-nearest-neighbor fuzzy graph in high dimensions (with local distance normalized by distance to the nearest neighbor $\rho_i$ and local scale $\sigma_i$), then optimizes a low-dimensional graph to match it by minimizing **fuzzy set cross-entropy** via stochastic gradient descent.
- **Mathematical Objective:** Minimize fuzzy cross-entropy between high-dimensional edge weights $v_{ij}$ and low-dimensional edge weights $w_{ij} = (1 + a \|y_i - y_j\|_2^{2b})^{-1}$:
  $$\mathcal{L} = \sum_{i \ne j} \left[ v_{ij} \log \frac{v_{ij}}{w_{ij}} + (1 - v_{ij}) \log \frac{1 - v_{ij}}{1 - w_{ij}} \right]$$
- **How It Learns (Diagram):**

```mermaid
flowchart LR
    X[Scaled Features X] --> KNN[Approximate k-NN Graph + Local Scale]
    KNN --> Spec[Spectral Initialization]
    Spec --> SGD[Negative-Sampling SGD on Fuzzy Cross-Entropy]
    SGD --> Y[Low-Dim Embedding Y + .transform support]
```

- **Complexity:** Approximate k-NN (NN-Descent) takes roughly $O(n^{1.14})$ empirical time; optimization takes $O(n \cdot k_{\text{neighbors}})$ with negative sampling, scaling easily to $100{,}000+$ rows.

---

## 2. When to Use (and When NOT to Use)
- **Use When:**
  - You need fast 2D/3D visualization on medium-to-large datasets ($10{,}000$–$1{,}000{,}000$ rows) where `TSNE` is too slow.
  - You need out-of-sample `.transform(X_test)` or target-guided supervised/semi-supervised reduction (`fit(X, y)`).
  - You want a higher-dimensional non-linear embedding (e.g., `n_components=10`–`50`) before density clustering (`HDBSCAN`).
- **Avoid When:**
  - You need exact linear interpretability or variance-explained guarantees — use [`PCA`](./00-pca.md).
  - Dataset is tiny ($n < 50$) — k-NN graph estimation is noisy; use `PCA`.
  - Strict determinism across hardware/OS is required without fixing `random_state` and `n_jobs=1` (parallel SGD is non-deterministic).

---

## 3. Data It Needs (Inputs & Preprocessing)
> Preprocessing pipelines live in [`02-preprocessing-toolkit`](../02-preprocessing-toolkit/13-building-pipelines-with-columntransformer.md).

| Requirement | Detail | Toolkit Helper / Guidance |
| :--- | :--- | :--- |
| **Task Type** | Unsupervised or supervised non-linear dimensionality reduction | `umap.UMAP` (external to `ml_toolkit`) |
| **Feature Types** | Dense or sparse numeric (supports custom `metric` like `'cosine'`) | Numeric or TF-IDF |
| **Minimum Data Size & Reason** | $n > \text{n\_neighbors}$ (typically $n \ge 50$) | — |
| **Feature Scaling** | **Required** for Euclidean/Manhattan metrics | `StandardScaler` (`numeric_scaled`) |
| **Native `NaN` Handling** | Not supported — impute first | `SimpleImputer(strategy="median")` |
| **Native Categorical Handling** | Not supported — encode first | `OneHotEncoder` (`categorical_onehot`) |
| **Outlier Sensitivity** | Low–Moderate (local $\rho_i$ and $\sigma_i$ adapt to local neighbor spacing) | Clip extreme outliers |
| **Class Imbalance Sensitivity** | Low in unsupervised mode; in supervised mode, minority classes need enough neighbors | — |
| **Multicollinearity Sensitivity** | Low, though pre-reducing $>100$ noisy dims with `PCA` improves k-NN speed | `PCA(50)` $\to$ `UMAP` |
| **High-Dimensional Behavior ($p \gg n$)** | Works with `'cosine'` metric or after `PCA`/`TruncatedSVD` pre-reduction | Use `metric='cosine'` for text |
| **Needs Labels?** | Optional (unsupervised by default; accepts `y` for supervised UMAP) | — |
| **Toolkit Recipe Name** | `numeric_scaled` (pre-process before `UMAP`) | `build_preprocessor("numeric_scaled", roles)` |
| **Common Data Mistakes** | Clustering UMAP output with `KMeans` assuming Euclidean distances equal true global densities | Prefer `HDBSCAN` or validate in original space |

---

## 4. How to Use It (Toolkit Call)
1. Preprocess features with `build_preprocessor("numeric_scaled", roles)` (or `text_tfidf` with `metric="cosine"`).
2. Instantiate `umap.UMAP(n_neighbors=15, min_dist=0.1, n_components=2, random_state=42)`.
3. Fit on `X_train` (optionally pass `y_train` for supervised projection).
4. Call `.transform(X_test)` to project held-out data into the learned manifold.

```python
# unverified (umap-learn 0.6.0 not installed in local scratch env)
import umap
reducer = umap.UMAP(n_neighbors=15, min_dist=0.1, n_components=2, random_state=42)
Z_train = reducer.fit_transform(X_train_scaled)
Z_test = reducer.transform(X_test_scaled)
```

**Observed Output:**
```text
unverified (umap-learn 0.6.0 not installed in local scratch env)
```

---

## 5. What It Produces (Outputs & Artifacts)
- **Transform Output:** Dense `np.ndarray` of shape `(n_samples, n_components)`. Supports `.transform(X_new)` and `.inverse_transform(Z)` (for `n_components >= 2` with Euclidean-like metrics).
- **Fitted Attributes:** `embedding_` (training coordinates), `graph_` (sparse fuzzy simplicial set adjacency matrix).
- **Downstream Connection:** Visualize 2D/3D coordinates or feed 5–20D embeddings into density-based clustering (`HDBSCAN`); validate clusters back in original feature space (`../13-postprocessing-toolkit/06-cluster-profiling.md`).

---

## 6. Key Hyperparameters

| Parameter | Meaning | Default (`umap-learn 0.6.0`) | Typical Range | Effect When Increased | Tune-First Priority |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `n_neighbors` | Size of local neighborhood for manifold approximation | `15` | `5`–`100` | Preserves more global structure; smooths over fine local detail | **1 (High)** |
| `min_dist` | Minimum allowed distance between embedded points | `0.1` | `0.0`–`0.8` | Spreads points out more evenly; `0.0` packs clusters tightly for clustering | **1 (High)** |
| `n_components` | Target embedding dimension | `2` | `2`–`50` | Higher capacity for downstream ML/clustering; `2`–`3` for plots | **2 (Medium)** |
| `metric` | Distance metric in input space | `'euclidean'` | `'euclidean'`, `'cosine'`, `'manhattan'` | Changes neighborhood geometry (use `'cosine'` for TF-IDF/embeddings) | **2 (Medium)** |
| `n_epochs` | SGD optimization epochs | `None` (auto: 200 or 500) | `200`–`1000` | Better convergence on large/complex manifolds; slower | **3 (Low)** |

---

## 7. Hand-Worked Numeric Example
Suppose point $i$ has 3 nearest neighbors at distances $d = [1.0, 2.0, 4.0]$:
1. **Subtract nearest-neighbor distance** $\rho_i = 1.0$ (local connectivity guarantee: every point is connected to its closest neighbor with weight $1.0$):
   $$d - \rho_i = [0.0, 1.0, 3.0]$$
2. **Compute directional fuzzy weights** $v_{j|i} = \exp(-(d_{ij} - \rho_i) / \sigma_i)$ with local scale $\sigma_i = 1.5$:
   $$v_{1|i} = e^0 = 1.0, \quad v_{2|i} = e^{-1/1.5} \approx 0.513, \quad v_{3|i} = e^{-3/1.5} = e^{-2} \approx 0.135$$
3. **Symmetrize** with $v_{i|j}$ via fuzzy union:
   $$v_{ij} = v_{j|i} + v_{i|j} - v_{j|i} v_{i|j}$$
   Unlike t-SNE (which normalizes probabilities to sum to 1), UMAP keeps raw fuzzy membership strengths in $[0, 1]$, then optimizes $w_{ij}$ in 2D to match $v_{ij}$ using both attractive and repulsive cross-entropy terms.

---

## 8. Evaluation & Diagnostics
- **Primary Metrics:** Neighborhood preservation (**Trustworthiness** and **Continuity**) and downstream task CV score (e.g., silhouette or classifier F1 when used as a feature extractor).
- **Diagnostic Checks:** Sweep `n_neighbors` (`10`, `30`, `50`) and `min_dist` (`0.0`, `0.1`, `0.5`) to verify that observed clusters are stable and not artifacts of one setting.

---

## 9. Pitfalls & Failure Modes

| Pitfall | Symptom | Root Cause | Fix |
| :--- | :--- | :--- | :--- |
| **Non-reproducible embeddings** | Output shifts across runs | Parallel SGD (`n_jobs > 1`) is non-deterministic | Set `random_state=42` (automatically sets `n_jobs=1` in `umap-learn`) |
| **Over-crowded clusters when clustering** | `HDBSCAN` merges adjacent clusters | `min_dist` is too large (e.g., `0.5`) | Set `min_dist=0.0` when feeding UMAP into clustering |
| **Using Euclidean on sparse TF-IDF** | Poor separation, dominated by document length | Raw Euclidean distance is sensitive to vector norms | Use `metric="cosine"` |
| **Assuming global distances are metric** | Misreading cluster gap widths | UMAP still normalizes local scales via $\rho_i, \sigma_i$ | Validate cluster differences in original feature space |

---

## 10. Comparison with Nearest Alternatives

| Dimension | `UMAP` | `TSNE` | `PCA` | `KernelPCA` |
| :--- | :--- | :--- | :--- | :--- |
| **Global Structure** | Moderate–Good | Poor | **Best (linear)** | Moderate |
| **Out-of-Sample `.transform()`** | **Yes** | No | **Yes** | **Yes** |
| **Runtime on 100k rows** | **Fast** | Slow | **Fastest** | OOM ($O(n^2)$) |
| **Supervised Mode** | **Yes (`y`)** | No | No | No |

---

## 11. Interview Questions

<details>
<summary>1. [Basic] What are the two most important hyperparameters in UMAP and what do they control?</summary>

- **Concise Answer:** `n_neighbors` controls the balance between local and global structure (smaller = very local, larger = broader topology), and `min_dist` controls how tightly points are packed together in the embedding.
- **Go Deeper:** For visualization, `min_dist=0.1` works well; for downstream clustering (`HDBSCAN`), `min_dist=0.0` is preferred.
- **Common Trap:** Confusing `n_neighbors` with `k` in `KMeans`—it is a neighborhood graph size, not the number of clusters.
</details>

<details>
<summary>2. [Intermediate] Why is UMAP generally faster and better at preserving global structure than t-SNE?</summary>

- **Concise Answer:** UMAP uses spectral initialization (graph Laplacian eigenvectors), approximate k-NN (NN-Descent), and negative sampling instead of computing all $O(n^2)$ repulsive forces, and its cross-entropy loss includes a repulsive $(1 - v_{ij})\log(1 - w_{ij})$ term that keeps globally distant clusters separated.
- **Go Deeper:** t-SNE's KL divergence only weakly penalizes placing distant points near each other unless initialized with PCA.
- **Common Trap:** Claiming UMAP preserves exact global Euclidean distances—it still normalizes local radii via $\rho_i$ and $\sigma_i$.
</details>

<details>
<summary>3. [Intermediate] How does UMAP support `.transform(X_test)` when t-SNE does not?</summary>

- **Concise Answer:** UMAP finds the $k$ nearest neighbors of each test point in the **fitted training set**, computes their fuzzy weights, and optimizes the test point's position in the fixed training embedding using SGD.
- **Go Deeper:** The training embedding stays frozen during `.transform()`, preventing test-to-train leakage.
- **Common Trap:** Calling `fit_transform` on concatenated `X_train` and `X_test` instead of `fit` on train + `transform` on test.
</details>

<details>
<summary>4. [Advanced] What role does $\rho_i$ (distance to nearest neighbor) play in UMAP's graph construction?</summary>

- **Concise Answer:** Subtracting $\rho_i$ ensures every point has at least one edge of weight $1.0$ (local connectivity), assuming the manifold is locally connected around every sample.
- **Go Deeper:** Without $\rho_i$, isolated points in sparse regions would disconnect from the graph completely.
- **Common Trap:** Ignoring outliers—an extreme outlier's nearest neighbor is far away, so $\rho_i$ forces an artificial weight-1 link to the rest of the graph.
</details>

<details>
<summary>5. [Advanced] When should you avoid running k-means on UMAP coordinates?</summary>

- **Concise Answer:** Almost always: UMAP is non-linear and does not preserve cluster variances or isotropic spherical shapes, which k-means assumes.
- **Go Deeper:** If you cluster UMAP embeddings, density-based methods (`HDBSCAN`) with `min_dist=0.0` are safer, and cluster interpretations must still be verified in the original feature space.
- **Common Trap:** Reporting UMAP-space silhouette scores as proof of real-world cluster quality.
</details>

---

## 12. Further Reading
- [`umap-learn` Official Documentation](https://umap-learn.readthedocs.io/en/latest/)
- [Understanding UMAP (PAIR / Google)](https://pair-code.github.io/understanding-umap/)

---

**Navigation:** [Prev: 02-t-sne.md](./02-t-sne.md) | [Module Index](./README.md) | [Next: 04-lda-as-reduction.md](./04-lda-as-reduction.md)
