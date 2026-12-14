# 06 — Clustering Models

> Unsupervised algorithms that partition or group unlabeled observations by distance, density, hierarchy, probability density, or graph connectivity.

| Metadata | Value |
| :--- | :--- |
| **Module** | `06-clustering-models` |
| **Prerequisites** | [01 — Foundations](../01-foundations/README.md), [02 — Preprocessing Toolkit](../02-preprocessing-toolkit/README.md), [03 — Model Registry](../03-model-registry/README.md) |
| **Downstream** | [13 — Postprocessing: Cluster Profiling](../13-postprocessing-toolkit/06-cluster-profiling.md), [14 — Evaluation Toolkit](../14-evaluation-toolkit/00-metrics-by-task.md) |
| **Library Baseline** | Python `3.14.0`, scikit-learn `1.9.1` |

---

## Module Map

| Order | Note | Registry Key(s) | Core Inductive Bias | Best For |
| :---: | :--- | :--- | :--- | :--- |
| 00 | [K-Means & MiniBatchKMeans](./00-k-means-and-minibatch.md) | `kmeans`, `minibatch_kmeans` | Spherical, equal-variance Voronoi cells around centroids | Fast baseline segmentation on scaled numeric data |
| 01 | [Hierarchical Clustering](./01-hierarchical-clustering.md) | `agglomerative` | Nested tree (dendrogram) of merges by linkage criterion | Exploring multi-scale taxonomy without fixing $K$ upfront |
| 02 | [DBSCAN & HDBSCAN](./02-dbscan-and-hdbscan.md) | `dbscan`, `hdbscan` | Contiguous high-density regions separated by low-density gaps | Arbitrary-shape clusters + automatic noise/outlier rejection (`-1`) |
| 03 | [Gaussian Mixture Models (GMM)](./03-gaussian-mixture-models.md) | `gmm` | Soft probabilistic mixture of $K$ multivariate Gaussians | Elliptical clusters, overlapping boundaries, density/BIC scoring |
| 04 | [Spectral Clustering](./04-spectral-clustering.md) | `spectral_clustering` | Graph cuts on top eigenvectors of similarity Laplacian | Non-convex manifolds (moons, rings) and graph-structured data |
| 05 | [Choosing the Number of Clusters](./05-choosing-the-number-of-clusters.md) | — | Elbow/inertia, Silhouette, Davies-Bouldin, BIC/AIC, stability | Principled $K$ selection and cluster validation |

---

## Quick Decision Guide

1. **Need a fast, scalable baseline on compact, roughly spherical clusters?** Start with `kmeans` (or `minibatch_kmeans` when $n > 50\text{k}$).
2. **Expect arbitrary shapes or outliers/noise points?** Use `hdbscan` (varying densities) or `dbscan` (uniform density).
3. **Need soft cluster probabilities or elongated/tilted elliptical clusters?** Use `gmm` (`covariance_type='full'`).
4. **Want a visual hierarchy across granularities or have a custom distance matrix?** Use `agglomerative`.
5. **Have non-convex manifolds (e.g., concentric rings) on small/medium $n$?** Use `spectral_clustering` (`affinity='nearest_neighbors'`).

---

**Navigation:** [Prev: 05 — Classification Models](../05-classification-models/README.md) | [Track Index](../README.md) | [Next: 00 — K-Means & MiniBatchKMeans](./00-k-means-and-minibatch.md)
