# 00: Algorithm Chooser Flowchart

> **Goal:** Pick a sensible baseline and primary candidate from `ml_toolkit.model_zoo.REGISTRY` in under 30 seconds based on task type, data size, and feature regime.

---

## 1. Master Decision Tree

```mermaid
flowchart TD
    Start["Start: What is your ML task?"] --> HasLabels{"Do you have target labels y?"}

    HasLabels -- "Yes: Continuous y" --> RegSize{"Dataset size n_samples?"}
    HasLabels -- "Yes: Discrete classes" --> ClfSize{"Dataset size and regime?"}
    HasLabels -- "No: Discover groups" --> ClustShape{"Expected cluster geometry?"}
    HasLabels -- "No: Compress or visualize" --> DimType{"Linear or nonlinear projection?"}
    HasLabels -- "No: Flag rare outliers" --> AnomRegime{"Data shape and dimension?"}

    %% Regression branch
    RegSize -- "n < 10k, linear or interpretable" --> RegLin["ridge / lasso / elastic_net"]
    RegSize -- "Count or nonnegative rate y >= 0" --> RegCount["poisson_glm"]
    RegSize -- "Prediction intervals / median" --> RegQuant["quantile_regressor"]
    RegSize -- "n < 2k, smooth + uncertainty" --> RegGPR["gpr"]
    RegSize -- "Tabular n >= 1k, max accuracy" --> RegTree["hist_gbr / xgb_regressor / lgbm_regressor"]
    RegSize -- "Small nonlinear n < 10k" --> RegSmallNL["random_forest_regressor / svr"]

    %% Classification branch
    ClfSize -- "High-dim sparse / text / linear baseline" --> ClfLin["logistic_regression / lda"]
    ClfSize -- "Very small n, fast probabilistic" --> ClfNB["gaussian_nb / qda"]
    ClfSize -- "Small/medium n < 20k, margin-based" --> ClfSVC["svc"]
    ClfSize -- "Tabular n >= 1k, max accuracy" --> ClfTree["hist_gbc / xgb_classifier / lgbm_classifier"]
    ClfSize -- "Robust bagging baseline" --> ClfRF["random_forest_classifier"]
    ClfSize -- "Large dense tabular, smooth boundaries" --> ClfMLP["mlp_classifier"]

    %% Clustering branch
    ClustShape -- "Spherical, k known, n < 100k" --> CluKM["kmeans"]
    ClustShape -- "Spherical, k known, n > 100k" --> CluMB["minibatch_kmeans"]
    ClustShape -- "Soft/elliptical clusters + density" --> CluGMM["gmm"]
    ClustShape -- "Arbitrary shape + noise, fixed density" --> CluDB["dbscan"]
    ClustShape -- "Arbitrary shape + varying density" --> CluHDB["hdbscan"]
    ClustShape -- "Hierarchy / dendrogram needed, n < 10k" --> CluAgg["agglomerative"]
    ClustShape -- "Graph / non-convex manifold, n < 5k" --> CluSpec["spectral_clustering"]

    %% Dim Reduction branch
    DimType -- "Dense tabular, variance preservation" --> DimPCA["pca"]
    DimType -- "Sparse TF-IDF / counts, no centering" --> DimSVD["truncated_svd"]
    DimType -- "Nonlinear manifold, out-of-sample needed" --> DimKPCA["kernel_pca"]
    DimType -- "2D/3D visualization only" --> DimTSNE["tsne"]

    %% Anomaly Detection branch
    AnomRegime -- "Tabular, mixed features, fast" --> AnomIF["isolation_forest"]
    AnomRegime -- "Local density varies across clusters" --> AnomLOF["lof"]
    AnomRegime -- "High-dim boundary, small/medium n" --> AnomSVM["one_class_svm"]
    AnomRegime -- "Low-dim, roughly Gaussian inliers" --> AnomEE["elliptic_envelope"]
```

---

## 2. Task & Data Regime Quick Table

Use this table when you already know the task and want the **baseline**, **strongest default**, and **fallback** keys in `ml_toolkit.model_zoo.REGISTRY`.

| Task | Data Regime | Fast Baseline | Strongest Tabular Default | Alternative / Specialized |
| :--- | :--- | :--- | :--- | :--- |
| **Regression** | Linear / interpretable / $p \gg n$ | `linear_regression` | `ridge` / `elastic_net` | `lasso` (sparse feature selection) |
| **Regression** | Non-negative counts or rates | `poisson_glm` | `hist_gbr` (`loss='poisson'`) | `xgb_regressor` |
| **Regression** | Tabular, non-linear, $n \ge 1\text{k}$ | `decision_tree_regressor` | `hist_gbr` / `lgbm_regressor` | `xgb_regressor`, `random_forest_regressor` |
| **Regression** | Small $n < 1\text{k}$, uncertainty needed | `ridge` | `gpr` | `quantile_regressor` (prediction intervals) |
| **Classification** | Linear / high-dim sparse (TF-IDF) | `logistic_regression` | `logistic_regression` (tuned `C`) | `lda` (dense Gaussian classes) |
| **Classification** | Tabular, non-linear, $n \ge 1\text{k}$ | `decision_tree_classifier` | `hist_gbc` / `lgbm_classifier` | `xgb_classifier`, `random_forest_classifier` |
| **Classification** | Small $n < 10\text{k}$, continuous features | `logistic_regression` | `svc` (RBF kernel) | `knn_classifier`, `mlp_classifier` |
| **Classification** | Ultra-fast baseline / streaming | `gaussian_nb` | `sgd` / `minibatch` or `logistic_regression` | `qda` (quadratic boundary) |
| **Clustering** | Known $k$, spherical clusters | `kmeans` | `kmeans` / `gmm` | `minibatch_kmeans` ($n > 100\text{k}$) |
| **Clustering** | Unknown $k$, noise / outliers | `dbscan` | `hdbscan` | `agglomerative` (dendrogram) |
| **Dim. Reduction** | Dense features / preprocessing | `pca` | `pca` | `kernel_pca` (non-linear) |
| **Dim. Reduction** | Sparse matrix / 2D plot | `truncated_svd` | `truncated_svd` (sparse) / `tsne` (plot) | UMAP (`umap-learn`, unverified locally) |
| **Anomaly Detection** | General tabular outliers | `isolation_forest` | `isolation_forest` | `lof` (local density), `one_class_svm` |

---

## 3. Rule-of-Thumb Tie-Breakers

1. **Always fit a dummy or linear baseline first** (`logistic_regression` or `ridge`) before jumping to GBDTs; if linear gets 98% of the GBDT score, keep the simpler model.
2. **Prefer `hist_gbr` / `hist_gbc` or `lgbm_*` over `gbr` / `gbc` when $n > 10\text{k}$**: histogram binning is orders of magnitude faster and handles `NaN` natively.
3. **Never use `tsne` for downstream supervised features**: `TSNE` has no `.transform()` method for unseen test data (`dimred_no_transform` in `REGISTRY`); use `pca` or `kernel_pca` instead.
4. **Watch the $O(n^2)$–$O(n^3)$ wall**: `gpr`, `svc`, `svr`, `kernel_pca`, `agglomerative`, and `spectral_clustering` slow down sharply above $n \approx 10\text{k}\text{–}30\text{k}$.

---

**Navigation:** [Prev: Cheatsheets Index](./README.md) | [Module Index](./README.md) | [Next: Data Requirements Matrix](./01-data-requirements-matrix.md)
