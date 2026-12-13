# Module 03: Unsupervised Learning (`03-unsupervised/`)

> **Scope:** Unsupervised pattern discovery, clustering, density estimation, anomaly detection, association rule mining, and recommender system foundations.

## Contents
| # | Note | Focus | Status |
| :-: | :--- | :--- | :---: |
| 00 | [k-Means Clustering](./00-k-means.md) | Lloyd's algorithm, WCSS/Inertia, k-Means++, Elbow & Silhouette | Complete |
| 01 | [Hierarchical Clustering](./01-hierarchical-clustering.md) | Dendrograms, Agglomerative vs. Divisive, Single/Complete/Average/Ward | Complete |
| 02 | [DBSCAN](./02-dbscan.md) | Core/Border/Noise points, $\epsilon$ & `MinPts`, arbitrary shapes, HDBSCAN | Complete |
| 03 | [Gaussian Mixture Models (GMM)](./03-gaussian-mixture-models.md) | Soft clustering, EM algorithm, covariance types, BIC/AIC | Complete |
| 04 | [Anomaly Detection](./04-anomaly-detection.md) | IQR/MAD vs. Z-score, Isolation Forest, LOF, One-Class SVM, Autoencoders | Complete |
| 05 | [Association Rules](./05-association-rules.md) | Support, Confidence, Lift, Apriori pruning, FP-Growth | Complete |
| 06 | [Recommender System Basics](./06-recommender-system-basics.md) | Content-Based, CF, Matrix Factorization (ALS/SVD), Two-Tower, NDCG@K | Complete |

## Learning Outcomes
- Compare centroid-based (k-Means), hierarchical, density-based (DBSCAN/HDBSCAN), and probabilistic (GMM) clustering—and pick the right one for a given data geometry.
- Compute worked numericals for k-Means WCSS, Hierarchical linkages, DBSCAN neighborhoods, GMM E-step responsibilities, IQR vs. Z-score masking, Association Rule Lift, and Cosine Similarity.
- Design end-to-end anomaly detection and multi-stage recommender pipelines while avoiding evaluation pitfalls (accuracy paradox, exposure bias, temporal leakage).

## Prerequisites
- [Module 00: ML Foundations](../00-foundations/README.md)
- [Module 01: Data & Features](../01-data-and-features/README.md)
- [Module 02: Supervised Learning Algorithms](../02-supervised-algorithms/README.md)

## Next Module
- [Module 04: Model Evaluation](../04-evaluation/README.md)
