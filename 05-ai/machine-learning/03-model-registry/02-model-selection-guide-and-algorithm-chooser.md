# Model Selection Guide and Algorithm Chooser

> Choose the right `REGISTRY` key in under 60 seconds using a structured decision tree and family-by-family comparison across regression, classification, clustering, dimensionality reduction, and anomaly detection.

| Metadata | Value |
| :--- | :--- |
| **Level** | Beginner to Intermediate |
| **Prerequisites** | [00 — The Model Zoo Registry and Defaults](./00-the-model-zoo-registry-and-defaults.md) |
| **Time to Read** | 12 minutes |
| **Status** | Complete |
| **Version Baseline** | `ml_toolkit.model_zoo.REGISTRY` (44 models) |

---

## Table of Contents
1. [What & Why](#1-what--why)
2. [Master Algorithm Decision Tree](#2-master-algorithm-decision-tree)
3. [Regression Chooser (`04-regression-models/`)](#3-regression-chooser-04-regression-models)
4. [Classification Chooser (`05-classification-models/`)](#4-classification-chooser-05-classification-models)
5. [Clustering Chooser (`06-clustering-models/`)](#5-clustering-chooser-06-clustering-models)
6. [Dimensionality Reduction Chooser (`07-dimensionality-reduction-models/`)](#6-dimensionality-reduction-chooser-07-dimensionality-reduction-models)
7. [Anomaly Detection Chooser (`08-anomaly-detection-models/`)](#7-anomaly-detection-chooser-08-anomaly-detection-models)
8. [Edge Cases & Pitfalls](#8-edge-cases--pitfalls)
9. [Best Practices](#9-best-practices)
10. [Interview Questions](#10-interview-questions)
11. [Practice Exercises](#11-practice-exercises)
12. [Summary & Cheat Sheet](#12-summary--cheat-sheet)
13. [Further Reading](#13-further-reading)

---

## 1. What & Why
- **Definition:** Algorithm selection is the systematic mapping from problem constraints (task type, sample count $N$, feature count $d$, feature types, interpretability, latency) to a small shortlist of candidate `REGISTRY` keys.
- **Problem Statement:** Jumping straight to `xgb_classifier` or `mlp_classifier` on every dataset wastes compute, hides data leakage, and often underperforms a regularized linear baseline on small or high-dimensional sparse data.
- **Real-World Relevance:** Strong ML engineers establish a fast, interpretable baseline first (`ridge` / `logistic_regression`), then test a tree ensemble (`hist_gbr` / `lgbm_classifier` / `xgb_classifier`), and only reach for specialized models when diagnostics justify them.

---

## 2. Master Algorithm Decision Tree

```mermaid
flowchart TD
    Start["Start: What is your ML task?"] --> HasLabels{"Do you have<br/>target labels y?"}

    HasLabels -- "Yes (Supervised)" --> TargetType{"Target y type?"}
    TargetType -- "Continuous" --> RegSize{"Data & Constraints?"}
    RegSize -- "Baseline / Linear / Sparse" --> RegLin["ridge / lasso / elastic_net"]
    RegSize -- "Count y >= 0" --> RegPois["poisson_glm"]
    RegSize -- "Prediction intervals" --> RegQuant["quantile_regressor"]
    RegSize -- "Small N (<1k) + uncertainty" --> RegGPR["gpr"]
    RegSize -- "Tabular > 1k rows" --> RegTree["hist_gbr / lgbm_regressor / xgb_regressor"]

    TargetType -- "Discrete Classes" --> ClfType{"Data & Constraints?"}
    ClfType -- "Baseline / Interpretable" --> ClfLin["logistic_regression / decision_tree_classifier"]
    ClfType -- "High-dim sparse (text/NLP)" --> ClfNB["logistic_regression / gaussian_nb"]
    ClfType -- "Tabular > 1k rows" --> ClfTree["hist_gbc / lgbm_classifier / xgb_classifier"]
    ClfType -- "Small N, smooth boundary" --> ClfSVM["svc / qda"]

    HasLabels -- "No (Unsupervised)" --> UnsupType{"Goal?"}
    UnsupType -- "Group similar rows" --> ClustShape{"Cluster shape & N?"}
    ClustShape -- "Spherical, K known" --> ClustKM["kmeans / minibatch_kmeans"]
    ClustShape -- "Arbitrary shape + noise" --> ClustDens["dbscan / hdbscan"]
    ClustShape -- "Soft probabilities" --> ClustGMM["gmm"]
    ClustShape -- "Hierarchy / Graph" --> ClustHier["agglomerative / spectral_clustering"]

    UnsupType -- "Compress / Visualize" --> DimType{"Use case?"}
    DimType -- "Dense linear / fast" --> DimPCA["pca"]
    DimType -- "Sparse TF-IDF / text" --> DimSVD["truncated_svd"]
    DimType -- "Non-linear transform" --> DimKPCA["kernel_pca"]
    DimType -- "2D/3D visual only" --> DimTSNE["tsne"]

    UnsupType -- "Flag rare outliers" --> AnomType{"Data assumptions?"}
    AnomType -- "General tabular" --> AnomIF["isolation_forest"]
    AnomType -- "Local density varies" --> AnomLOF["lof"]
    AnomType -- "Gaussian inliers" --> AnomEE["elliptic_envelope"]
    AnomType -- "Tight non-linear boundary" --> AnomSVM["one_class_svm"]
```

---

## 3. Regression Chooser ([`04-regression-models/`](../04-regression-models/README.md))

| `REGISTRY` Key(s) | Best For | Scaling Needed? | Native `NaN`? | Avoid When |
| :--- | :--- | :---: | :---: | :--- |
| `linear_regression`, `ridge` | Fast baseline, linear relationships, correlated features (`ridge`) | Yes | No | Strong non-linearities or interactions |
| `lasso`, `elastic_net` | Sparse feature selection (`lasso`), correlated sparse features (`elastic_net`) | Yes | No | Dense non-linear tabular data |
| `poisson_glm` | Non-negative count targets (`y >= 0`, e.g., claims, clicks) | Yes | No | Negative targets or non-count continuous targets |
| `quantile_regressor` | Median regression (`q=0.5`) or prediction intervals (`q=0.1, 0.9`) | Yes | No | Very large $N$ where LP solver is slow |
| `knn_regressor`, `svr` | Small-to-medium smooth non-linear surfaces | **Yes (critical)** | No | Large $N > 50\text{k}$ or high-dim sparse features |
| `gpr` | Small $N < 2\text{k}$ needing calibrated uncertainty ($\sigma$) | Yes | No | $N > 5\text{k}$ ($O(N^3)$ memory/time) |
| `decision_tree_regressor`, `random_forest_regressor` | Non-linear tabular baseline (`rf`), interpretable rules (`dt`) | No | No | Extrapolation outside training target range |
| `gbr`, `hist_gbr`, `xgb_regressor`, `lgbm_regressor` | Peak tabular accuracy; `hist_gbr`/`xgb`/`lgbm` for large $N$ | No | Yes (`hist_gbr`, `xgb`, `lgbm`) | Very small $N < 100$ (overfits easily) |

---

## 4. Classification Chooser ([`05-classification-models/`](../05-classification-models/README.md))

| `REGISTRY` Key(s) | Best For | Scaling Needed? | Native `NaN`? | Avoid When |
| :--- | :--- | :---: | :---: | :--- |
| `logistic_regression` | Interpretable baseline, calibrated probabilities, high-dim sparse | Yes | No | Complex non-linear feature interactions |
| `gaussian_nb` | Ultra-fast baseline, small $N$, Gaussian-like continuous features | No | No | Strongly correlated features |
| `lda`, `qda` | Linear/quadratic Gaussian class boundaries, built-in projection (`lda`) | Yes | No | $d \gg N$ without regularization |
| `knn_classifier`, `svc` | Small-to-medium $N$, smooth non-linear boundaries | **Yes (critical)** | No | $N > 50\text{k}$ (`svc` scales $O(N^2)$–$O(N^3)$) |
| `decision_tree_classifier`, `random_forest_classifier` | Rule extraction (`dt`), low-tuning robust baseline (`rf`) | No | No | High-cardinality sparse text |
| `gbc`, `adaboost` | Classic boosting on clean small-to-medium tabular data | No | No | Large $N$ (use histogram-based boosters instead) |
| `hist_gbc`, `xgb_classifier`, `lgbm_classifier` | Best-in-class tabular accuracy and speed | No | Yes | Strict linear interpretability required |
| `mlp_classifier` | Smooth continuous tabular/embedding inputs when tuned carefully | **Yes (critical)** | No | Small tabular datasets (tree ensembles usually win) |

---

## 5. Clustering Chooser ([`06-clustering-models/`](../06-clustering-models/README.md))

| `REGISTRY` Key(s) | Cluster Shape | Requires $K$? | Handles Noise (`-1`)? | Best For |
| :--- | :--- | :---: | :---: | :--- |
| `kmeans` | Spherical, equal variance | Yes (`n_clusters`) | No | Fast general-purpose segmentation |
| `minibatch_kmeans` | Spherical, equal variance | Yes (`n_clusters`) | No | Large $N > 100\text{k}$ |
| `gmm` | Elliptical (covariance-aware) | Yes (`n_components`) | No | Soft cluster probabilities (`predict_proba`) |
| `agglomerative` | Arbitrary (linkage-dependent) | Yes (`n_clusters`) | No | Dendrograms / hierarchical taxonomy ($N < 10\text{k}$) |
| `dbscan` | Arbitrary density-connected | No (`eps`, `min_samples`) | Yes | Uniform-density spatial clusters + outliers |
| `hdbscan` | Varying-density arbitrary | No (`min_cluster_size`) | Yes | Real-world noisy clusters without tuning `eps` |
| `spectral_clustering` | Non-convex graph communities | Yes (`n_clusters`) | No | Graph/manifold structures ($N < 5\text{k}$) |

---

## 6. Dimensionality Reduction Chooser ([`07-dimensionality-reduction-models/`](../07-dimensionality-reduction-models/README.md))

| `REGISTRY` Key | Linear? | Sparse Input? | Has `.transform(X_test)`? | Best For |
| :--- | :---: | :---: | :---: | :--- |
| `pca` | Yes | No (centers data) | Yes | Dense feature compression, whitening, variance analysis |
| `truncated_svd` | Yes | **Yes** | Yes | Sparse matrices (TF-IDF, one-hot) without centering |
| `kernel_pca` | No | No | Yes | Non-linear manifold projection usable in a `Pipeline` |
| `tsne` | No | No | **No** (`dimred_no_transform`) | 2D/3D exploratory visualization only |

---

## 7. Anomaly Detection Chooser ([`08-anomaly-detection-models/`](../08-anomaly-detection-models/README.md))

| `REGISTRY` Key | Assumption | Scaling Needed? | Best For |
| :--- | :--- | :---: | :--- |
| `isolation_forest` | Anomalies are few & isolated in random splits | No | Default high-dim tabular anomaly detector |
| `lof` (`novelty=True`) | Anomalies have lower local density than neighbors | **Yes** | Multi-modal data with varying cluster densities |
| `one_class_svm` | Inliers lie inside a tight kernel boundary | **Yes** | Clean inlier training set, small-to-medium $N$ |
| `elliptic_envelope` | Inliers follow a single multivariate Gaussian | Yes | Low-dim Gaussian-distributed sensor/telemetry data |

---

## 8. Edge Cases & Pitfalls

| Pitfall / Mistake | Why It Happens | Symptom / Failure | Fix |
| :--- | :--- | :--- | :--- |
| Using `kmeans` or `knn` without scaling | Euclidean distance is dominated by large-magnitude features | Clustering/classification ignores small-scale features | Always pair distance/linear/SVM/NN models with `StandardScaler` or `RobustScaler`. |
| Using `pca` on sparse TF-IDF matrices | `PCA` centers features ($X - \mu$), destroying sparsity | `TypeError: PCA does not support sparse input` | Use `truncated_svd` (`TruncatedSVD`) for sparse inputs. |
| Using `tsne` inside a train/test `Pipeline` | `TSNE` cannot project unseen `X_test` | `AttributeError: 'TSNE' object has no attribute 'transform'` | Use `pca` or `kernel_pca` for downstream features; reserve `tsne` for visualization. |
| Running `gpr` or `svc` on 200k rows | Kernel matrix is $O(N^2)$–$O(N^3)$ | Out-of-memory or multi-hour fit | Switch to `hist_gbr` / `lgbm_regressor` or `minibatch_kmeans` / linear models. |

---

## 9. Best Practices
- **Always benchmark a simple baseline first:** Run `ridge` or `logistic_regression` before `xgb_*` / `lgbm_*` to quantify how much non-linear signal actually exists.
- **Match preprocessing to the model family:** Tree ensembles need minimal scaling and handle `NaN` (in `hist_*`, `xgb`, `lgbm`), whereas linear, SVM, KNN, and neural models require imputation and scaling.
- **Let validation metrics decide:** Shortlist 2–3 diverse families from the tables above and compare them via `ml_toolkit.evaluate` under identical CV splits.

---

## 10. Interview Questions

<details>
<summary>1. [Basic] When should you prefer <code>ridge</code> or <code>logistic_regression</code> over gradient boosted trees?</summary>

- **Concise Answer:** Prefer linear models when $N$ is small relative to $d$ (e.g., high-dimensional sparse text/TF-IDF), when strict coefficient interpretability or ultra-low inference latency is required, or as a fast sanity-check baseline.
- **Go Deeper:** Linear models also extrapolate linearly beyond the training target range, whereas tree ensembles predict constant leaf averages and cannot extrapolate.
- **Common Trap:** Assuming gradient boosting always beats linear models regardless of dataset size or sparsity.
</details>

<details>
<summary>2. [Intermediate] Why would you choose <code>hdbscan</code> over <code>kmeans</code> for customer or log clustering?</summary>

- **Concise Answer:** `kmeans` forces every point into one of $K$ spherical clusters, which distorts clusters of irregular shape and lets outliers pull centroids. `hdbscan` discovers clusters of varying density without specifying $K$ upfront and labels true outliers as `-1`.
- **Go Deeper:** `hdbscan` does not have a standard `.predict(X_new)` method by default in the same way as `kmeans`, so production assignment may require `approximate_predict` or a supervised classifier trained on cluster labels.
- **Common Trap:** Using `kmeans` when cluster shapes are non-convex or when noise points shouldn't be forced into a cluster.
</details>

<details>
<summary>3. [Advanced] Why does <code>truncated_svd</code> work on sparse TF-IDF matrices when <code>pca</code> fails?</summary>

- **Concise Answer:** `PCA` subtracts the per-feature mean before computing the SVD, which turns every zero entry into a non-zero value and densifies the matrix. `TruncatedSVD` factorizes the uncentered sparse matrix directly (often called LSA in NLP).
- **Go Deeper:** In `scikit-learn`, `PCA` explicitly rejects `scipy.sparse` inputs to prevent accidental memory explosions.
- **Common Trap:** Calling `.toarray()` on a 100k × 50k TF-IDF matrix just to force `PCA` to run, causing an OOM crash.
</details>

---

## 11. Practice Exercises

<details>
<summary>Exercise 1: Map Scenario to `REGISTRY` Key</summary>

- **Task:** Pick the best `REGISTRY` key for each scenario:
  1. Predicting insurance claim counts (`y >= 0`) with linear interpretability.
  2. Compressing a 50,000-column sparse TF-IDF matrix to 100 dimensions.
  3. Detecting anomalies in 100k × 40 tabular telemetry with varying local densities.
- **Solution:**
```text
1. poisson_glm
2. truncated_svd (with n_components=100)
3. isolation_forest (fast on 100k rows) or lof (if varying local density is primary and N fits neighborhood search)
```
</details>

---

## 12. Summary & Cheat Sheet
- **Tabular baseline:** `ridge` (regression) / `logistic_regression` (classification).
- **Tabular peak accuracy:** `hist_gbr`/`lgbm_regressor`/`xgb_regressor` and `hist_gbc`/`lgbm_classifier`/`xgb_classifier`.
- **Clustering:** `kmeans` (spherical, known $K$), `hdbscan` (varying density + noise), `gmm` (soft probabilities).
- **Dim reduction:** `pca` (dense), `truncated_svd` (sparse), `tsne` (2D visualization only).
- **Anomaly detection:** `isolation_forest` (default), `lof` (varying density), `elliptic_envelope` (Gaussian).

---

## 13. Further Reading
- [scikit-learn Choosing the Right Estimator](https://scikit-learn.org/stable/machine_learning_map.html)
- [04 — Regression Models](../04-regression-models/README.md)
- [05 — Classification Models](../05-classification-models/README.md)

---

**Navigation:** [Prev: 01 — Adding a Model to the Registry](./01-adding-a-model-to-the-registry.md) | [Module Index](./README.md) | [Next: Module 04 — Regression Models](../04-regression-models/README.md)
