# Module 07: Dimensionality Reduction Models

> Compress high-dimensional data into compact representations for visualization, noise reduction, faster downstream training, and manifold discovery.

| Metadata | Value |
| :--- | :--- |
| **Module** | `07-dimensionality-reduction-models` |
| **Prerequisites** | [01-foundations](../01-foundations/README.md), [02-preprocessing-toolkit](../02-preprocessing-toolkit/README.md), [03-model-registry](../03-model-registry/README.md) |
| **Library Baseline** | scikit-learn `1.9.1`, NumPy `2.4.6`, SciPy `1.18.1` (`umap-learn 0.6.0` unverified locally) |
| **Toolkit Namespace** | `ml_toolkit` (`get_model`, `build_preprocessor`, `build_training_pipeline`) |

---

## Module Map

| Note | Models Covered | Paradigm | Out-of-Sample `.transform()`? | Primary Use Case |
| :--- | :--- | :--- | :--- | :--- |
| [00-pca.md](./00-pca.md) | `pca` (`PCA`) | Linear, unsupervised | Yes | Variance-preserving compression, whitening, decorrelation |
| [01-kernel-pca-and-svd.md](./01-kernel-pca-and-svd.md) | `kernel_pca` (`KernelPCA`), `truncated_svd` (`TruncatedSVD`) | Non-linear kernel / Linear sparse | Yes | Non-linear manifolds (`KernelPCA`), sparse TF-IDF/LSA (`TruncatedSVD`) |
| [02-t-sne.md](./02-t-sne.md) | `tsne` (`TSNE`) | Non-linear manifold, unsupervised | No (`fit_transform` only) | 2D/3D local-neighborhood visualization |
| [03-umap.md](./03-umap.md) | UMAP (`umap-learn 0.6.0`, unverified locally) | Non-linear manifold, unsupervised/supervised | Yes | Fast 2D/3D visualization + general-purpose embedding |
| [04-lda-as-reduction.md](./04-lda-as-reduction.md) | `lda` (`LinearDiscriminantAnalysis`) | Linear, **supervised** | Yes | Class-separating projection up to $\min(C - 1, p)$ dims |
| [05-autoencoder-pointer.md](./05-autoencoder-pointer.md) | Autoencoders (pointer to Module 11) | Non-linear neural bottleneck | Yes | Complex high-dim manifolds (images, tabular, audio) |

---

## Quick Decision Guide

```mermaid
flowchart TD
    A[Need Dimensionality Reduction] --> B{Have class labels and want max separation?}
    B -- Yes --> C[LDA: 04-lda-as-reduction.md]
    B -- No --> D{Goal is 2D/3D visualization only?}
    D -- Yes --> E{Dataset > 10k rows or need .transform?}
    E -- Yes --> F[UMAP: 03-umap.md]
    E -- No --> G[t-SNE: 02-t-sne.md]
    D -- No --> H{Data is sparse e.g. TF-IDF?}
    H -- Yes --> I[TruncatedSVD: 01-kernel-pca-and-svd.md]
    H -- No --> J{Relationship is linear?}
    J -- Yes --> K[PCA: 00-pca.md]
    J -- No --> L[KernelPCA or Autoencoder: 01 / 05]
```

---

## Shared Rules Across This Module
1. **Fit on train only:** Always fit `PCA`, `TruncatedSVD`, `KernelPCA`, and `LDA` inside a `Pipeline` after `train_test_split` to prevent data leakage.
2. **Scale first (except `TruncatedSVD` on sparse counts/TF-IDF):** Variance-based methods (`PCA`, `KernelPCA`) are dominated by high-variance units unless standardized first.
3. **Never cluster blindly on t-SNE/UMAP distances:** Non-linear manifold embeddings distort global distances and cluster densities.

---

**Navigation:** [Prev: Module 06](../06-clustering-models/README.md) | [Track Index](../README.md) | [Next: 00-pca.md](./00-pca.md)
