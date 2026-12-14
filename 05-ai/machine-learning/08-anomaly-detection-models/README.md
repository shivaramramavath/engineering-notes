# Anomaly Detection Models (`08-anomaly-detection-models/`)

> **Scope:** Unsupervised and semi-supervised (novelty) anomaly detection algorithms for tabular data: tree-based isolation, density-based local neighborhoods, kernel boundaries, robust Gaussian covariance, and classical statistical/reconstruction baselines.

---

## Contents

| # | Note | Toolkit Key | Core Inductive Bias | Best For |
| :-: | :--- | :--- | :--- | :--- |
| 00 | [`00-isolation-forest.md`](./00-isolation-forest.md) | `isolation_forest` | Anomalies are few and different, so random axis-aligned splits isolate them in shorter tree paths | General-purpose tabular anomaly detection, high-throughput scoring, mixed-scale features |
| 01 | [`01-local-outlier-factor.md`](./01-local-outlier-factor.md) | `lof` | Anomalies have substantially lower local $k$-NN density than their neighbors | Multi-density clusters where global thresholds miss local outliers |
| 02 | [`02-one-class-svm.md`](./02-one-class-svm.md) | `one_class_svm` | Maps data into an RBF/kernel space and separates normal data from the origin with maximum margin | Clean (uncontaminated) novelty-detection training sets with smooth non-linear boundaries |
| 03 | [`03-elliptic-envelope.md`](./03-elliptic-envelope.md) | `elliptic_envelope` | Assumes normal data follows a unimodal multivariate Gaussian and flags high Mahalanobis distances | Low-to-moderate dimensional continuous data with elliptical normal clusters |
| 04 | [`04-statistical-and-reconstruction-methods.md`](./04-statistical-and-reconstruction-methods.md) | `pca` / `anomaly_alerts` | Flags extreme univariate tails (Z-score, IQR), multivariate Mahalanobis distance, or high reconstruction error | Fast interpretable baselines (Z-score/IQR) and high-dimensional correlated data (PCA/Autoencoders) |

---

## Quick Decision Guide

```mermaid
flowchart TD
    A[Tabular Anomaly Detection] --> B{Univariate or Multivariate?}
    B -->|Univariate / Quick Baseline| C[Z-score or IQR]
    B -->|Multivariate| D{Clean Normal-Only Train Set?}
    D -->|Yes - Novelty Detection| E{Smooth Non-linear Boundary Needed?}
    E -->|Yes, n <= 20k| F[One-Class SVM]
    E -->|No, Gaussian Ellipsoid| G[Elliptic Envelope]
    D -->|No - Contaminated Data| H{Varying Cluster Densities?}
    H -->|Yes, low/moderate dim| I[Local Outlier Factor]
    H -->|No / General Tabular / Fast| J[Isolation Forest]
    A --> K{High-Dim Correlated / Non-Linear Manifold?}
    K -->|Yes| L[PCA / Autoencoder Reconstruction Error]
```

---

## Shared Toolkit Integration

- **Model Registry:** [`../03-model-registry/00-the-model-zoo-registry-and-defaults.md`](../03-model-registry/00-the-model-zoo-registry-and-defaults.md) (`get_model`)
- **Preprocessing:** [`../02-preprocessing-toolkit/14-which-model-needs-which-preprocessing.md`](../02-preprocessing-toolkit/14-which-model-needs-which-preprocessing.md) (`build_preprocessor`)
- **Score-to-Alert Postprocessing:** [`../13-postprocessing-toolkit/07-anomaly-score-to-alert.md`](../13-postprocessing-toolkit/07-anomaly-score-to-alert.md) (`anomaly_alerts`, `top_k_indices`)
- **Evaluation:** [`../14-evaluation-toolkit/00-metrics-by-task.md`](../14-evaluation-toolkit/00-metrics-by-task.md)

---

**Navigation:** [Track Index](../README.md) | [Module Index](./README.md) | [Next: Isolation Forest](./00-isolation-forest.md)
