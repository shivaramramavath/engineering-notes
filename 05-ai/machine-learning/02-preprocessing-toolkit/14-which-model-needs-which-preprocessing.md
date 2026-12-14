# 14 — Which Model Needs Which Preprocessing

> Complete data-requirements matrix for all 45 models across 8 families in ml_toolkit, mapping scaling, NaN handling, categorical encoding, and outlier sensitivity directly to build_preprocessor recipes.

| Metadata | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [13 — Building Pipelines with ColumnTransformer](./13-building-pipelines-with-columntransformer.md) |
| **Time to Read** | 12 minutes |
| **Status** | Complete |
| **Version Baseline** | Python `3.14.0`, scikit-learn `1.9.1`, XGBoost `3.4.1`, LightGBM `4.7.0` |

---

## Table of Contents
1. [What & Why](#1-what--why)
2. [Core Concepts](#2-core-concepts)
3. [How It Works Internally](#3-how-it-works-internally)
4. [Complete Model-Family Data-Requirements Matrix](#4-complete-model-family-data-requirements-matrix)
5. [Minimal Verified Example](#5-minimal-verified-example)
6. [Edge Cases & Pitfalls](#6-edge-cases--pitfalls)
7. [Best Practices](#7-best-practices)
8. [When to Use & Comparison](#8-when-to-use--comparison)
9. [Production Notes (Caching, Queues & Observability)](#9-production-notes-caching-queues--observability)
10. [Interview Questions](#10-interview-questions)
11. [Practice Exercises](#11-practice-exercises)
12. [Summary & Cheat Sheet](#12-summary--cheat-sheet)
13. [Further Reading](#13-further-reading)

---

## 1. What & Why
- **Definition:** A lookup matrix connecting every estimator family in `ml_toolkit/model_zoo.py` to its exact mathematical preprocessing requirements.
- **Problem Statement:** Applying tree-style preprocessing (`OrdinalEncoder`, unscaled numerics) to `SVC` or `KMeans` destroys performance, while applying `OneHotEncoder` + `StandardScaler` to a 50-level categorical for `LightGBM` wastes memory and fragments tree splits.
- **Real-World Relevance:** Picking the matching `build_preprocessor` recipe takes 5 seconds and prevents the most common silent accuracy drops in tabular ML.

---

## 2. Core Concepts
- **Four Axes of Model Requirements:**
  1. **Scaling:** Required for dot-product, regularized, gradient, distance, variance, and kernel models; **not** required for axis-aligned trees.
  2. **Native `NaN`s:** Only `HistGradientBoosting*`, `XGBoost`, and `LightGBM` handle `NaN`s natively in `ml_toolkit`; all others require imputation.
  3. **Categoricals:** Linear/distance/neural/clustering/dimred models need `OneHotEncoder` (or `TargetEncoder`); trees work with `OrdinalEncoder`, `TargetEncoder`, or native categoricals.
  4. **Outliers:** Squared-error linear, k-NN, K-Means, PCA, and `EllipticEnvelope` are highly sensitive; trees and `RobustScaler`-backed pipelines are resistant.

---

## 3. How It Works Internally
Use this decision tree whenever you select a model from `ml_toolkit/model_zoo.py`:

```mermaid
flowchart TD
    A[Select Model Family] --> B{Tree / GBDT?}
    B -->|Yes| C{Categorical Features?}
    C -->|No| D[numeric_unscaled]
    C -->|Yes| E[categorical_ordinal or categorical_target_safe]
    B -->|No: Linear / SVM / k-NN / MLP / Cluster / DimRed| F{Categorical Features?}
    F -->|No| G[numeric_scaled]
    F -->|Yes| H[categorical_onehot or categorical_target_safe]
```

---

## 4. Complete Model-Family Data-Requirements Matrix

All 45 estimators from `ml_toolkit/model_zoo.py` grouped by family:

| Model Family | `ml_toolkit` Keys | Scaling Needed? | Native `NaN`? | Categorical Encoding | Outlier Sensitivity | Multicollinearity Sensitivity | Default `ml_toolkit` Recipe |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Linear & GLMs (Regression)** | `linear_regression`, `ridge`, `lasso`, `elastic_net`, `poisson_glm`, `quantile_regressor` | **Yes** (critical for Ridge/Lasso/ElasticNet/GLM) | No | `OneHotEncoder` / `TargetEncoder` | High (except `quantile_regressor` MAE) | High (OLS); Moderate (Ridge/ElasticNet) | `numeric_scaled` / `categorical_onehot` |
| **Linear Classification** | `logistic_regression` | **Yes** (L2 penalty + solver convergence) | No | `OneHotEncoder` / `TargetEncoder` | Moderate-High | Moderate | `numeric_scaled` / `categorical_onehot` |
| **Distance & Kernel** | `knn_regressor`, `knn_classifier`, `svr`, `svc`, `gpr` | **Yes** (critical—Euclidean/RBF distances) | No | `OneHotEncoder` (low dim) / `TargetEncoder` | High (k-NN/GPR); Moderate (SVR/SVC) | Low-Moderate | `numeric_scaled` / `categorical_onehot` |
| **Naive Bayes & Discriminant Analysis** | `gaussian_nb`, `lda`, `qda` | Recommended (`lda`/`qda` covariance); optional (`gaussian_nb`) | No | `OneHotEncoder` (or `CategoricalNB` outside) | High (covariance/variance estimates) | High (`qda`/`lda` covariance inversion) | `numeric_scaled` / `categorical_onehot` |
| **Single Trees & Bagging** | `decision_tree_regressor`, `decision_tree_classifier`, `random_forest_regressor`, `random_forest_classifier`, `adaboost` | **No** (invariant to monotonic scaling) | No (in sklearn DT/RF) | `OrdinalEncoder` / `TargetEncoder` | Low (features); Moderate (MSE target) | Low (splits pick one feature) | `numeric_unscaled` / `categorical_ordinal` |
| **Gradient Boosted Trees** | `gbr`, `gbc`, `hist_gbr`, `hist_gbc`, `xgb_regressor`, `xgb_classifier`, `lgbm_regressor`, `lgbm_classifier` | **No** | **Yes** (`hist_*`, `xgb_*`, `lgbm_*`); No (`gbr`/`gbc`) | `OrdinalEncoder` / `TargetEncoder` / Native (`lgbm`/`xgb`) | Low | Low | `numeric_unscaled` / `categorical_ordinal` |
| **Neural Networks** | `mlp_classifier` | **Yes** (critical for gradient descent) | No | `OneHotEncoder` / `TargetEncoder` | High | Low-Moderate | `numeric_scaled` / `categorical_onehot` |
| **Clustering** | `kmeans`, `minibatch_kmeans`, `agglomerative`, `dbscan`, `hdbscan`, `gmm`, `spectral_clustering` | **Yes** (critical—distance & covariance based) | No | `OneHotEncoder` (careful with high dim) | High (`kmeans`/`gmm`); Low (`dbscan`/`hdbscan`) | Moderate | `numeric_scaled` / `categorical_onehot` |
| **Dimensionality Reduction** | `pca`, `kernel_pca`, `truncated_svd`, `tsne` | **Yes** (`pca`, `kernel_pca`, `tsne`); **No centering** (`truncated_svd` on sparse TF-IDF) | No | `OneHotEncoder` (or `TruncatedSVD` on text) | High (`pca`) | Tolerates & removes multicollinearity | `numeric_scaled` (`text_tfidf` for `truncated_svd`) |
| **Anomaly Detection** | `isolation_forest`, `lof`, `one_class_svm`, `elliptic_envelope` | **Yes** (`lof`, `one_class_svm`, `elliptic_envelope`); **No** (`isolation_forest`) | No | `OneHotEncoder` / `TargetEncoder` | **Keep outliers!** (outliers are the target) | High (`elliptic_envelope` covariance) | `numeric_scaled` (or `numeric_unscaled` for `isolation_forest`) |

---

## 5. Minimal Verified Example
> **Setup:** Pairs `build_preprocessor` with `get_model` via `build_training_pipeline` (`ml_toolkit`).

```python
from ml_toolkit import ColumnRoles, build_preprocessor, build_training_pipeline

roles = ColumnRoles(numeric=("n1", "n2"), categorical=("c1",))
pipe_lin = build_training_pipeline(build_preprocessor("categorical_onehot", roles), "logistic_regression")
pipe_tree = build_training_pipeline(build_preprocessor("categorical_ordinal", roles), "lgbm_classifier")
```

**Observed Output (verified API):**
```text
Pipeline(steps=[('prep', ColumnTransformer(...)), ('model', LogisticRegression(...))])
Pipeline(steps=[('prep', ColumnTransformer(...)), ('model', LGBMClassifier(...))])
```

---

## 6. Edge Cases & Pitfalls

| Pitfall / Mistake | Why It Happens | Symptom / Failure | Fix |
| :--- | :--- | :--- | :--- |
| Passing `numeric_unscaled` to `svc` or `knn_classifier` | Forgetting distance/RBF scale dependence | Accuracy collapses to majority class | Switch to `numeric_scaled` |
| Passing `categorical_ordinal` to `logistic_regression` | Arbitrary integers `0, 1, 2` treated as linear weights | Poor accuracy & nonsensical coefficients | Switch to `categorical_onehot` or `categorical_target_safe` |
| Passing `OneHotEncoder(sparse_output=True)` to `hist_gbc` | `HistGradientBoosting` requires dense arrays | `TypeError: Sparse data was passed` | Use `ml_toolkit`'s `categorical_onehot` (`sparse_output=False`) or `categorical_ordinal` |
| Using `StandardScaler` before `truncated_svd` on sparse text | Centering destroys sparsity | `ValueError` or OOM | Feed `text_tfidf` directly into `truncated_svd` |

---

## 7. Best Practices
- Match the recipe to the estimator family first (`numeric_scaled` / `categorical_onehot` for linear/SVM/k-NN/MLP/clustering/dimred; `numeric_unscaled` / `categorical_ordinal` for trees).
- Keep `ColumnRoles` fixed and swap `(recipe_name, model_name)` pairs cleanly when benchmarking linear vs tree baselines.
- For high-cardinality categoricals (`> 20` levels), test `categorical_target_safe` for both linear and tree models.

---

## 8. When to Use & Comparison

| Comparison Pair | Winner & Why |
| :--- | :--- |
| **`categorical_onehot` vs `categorical_ordinal` for `logistic_regression`** | **`categorical_onehot`** — Linear models require separate weights per category, not ordered integers. |
| **`categorical_ordinal` vs `categorical_onehot` for `lgbm_classifier` (50 categories)** | **`categorical_ordinal`** (or `categorical_target_safe`) — Avoids 50 sparse binary columns that dilute tree feature subsampling. |
| **`numeric_scaled` vs `numeric_unscaled` for `kmeans`** | **`numeric_scaled`** — K-Means minimizes Euclidean distance; unscaled features with large units dominate clusters. |

---

## 9. Production Notes (Caching, Queues & Observability)
- **Caching:** Store `(recipe_name, model_name)` together in experiment tracking metadata so model comparisons are always apples-to-apples.
- **Background Work:** Automated model-zoo benchmarking sweeps can iterate over `(recipe, model)` pairs in parallel worker queues.
- **Telemetry:** Log `prep.transform(X).shape[1]` alongside model metrics to catch unexpected one-hot expansion after retraining.

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Why does K-Means require StandardScaler while Random Forest does not?</summary>

- **Concise Answer:** K-Means assigns points to centroids using Euclidean distance $\sum_j (x_j - c_j)^2$, so a feature measured in meters vs millimeters dominates the distance sum. Random Forest splits one feature at a time using rank thresholds, which are invariant to monotonic rescaling.
- **Go Deeper:** The same distance sensitivity applies to `DBSCAN`, `AgglomerativeClustering`, `KNeighborsClassifier`, `SVC` (RBF kernel), `PCA`, and `MLPClassifier`.
- **Common Trap:** Scaling features for a Random Forest expecting an accuracy boost, or forgetting to scale before `PCA` / `KMeans`.
</details>

<details>
<summary>2. [Intermediate] Which models in scikit-learn / ml_toolkit handle NaNs natively without an imputer?</summary>

- **Concise Answer:** `HistGradientBoostingClassifier`, `HistGradientBoostingRegressor`, `XGBClassifier`, `XGBRegressor`, `LGBMClassifier`, and `LGBMRegressor` handle `NaN`s natively by learning optimal default split directions. Classic `GradientBoosting*`, `RandomForest*`, `DecisionTree*`, linear models, SVMs, k-NN, and MLPs all require imputation.
- **Go Deeper:** In `ml_toolkit`, `numeric_unscaled` still includes `SimpleImputer(strategy="median")` so that switching between `random_forest` and `lgbm` never crashes on `NaN`s.
- **Common Trap:** Assuming `RandomForestClassifier` or `GradientBoostingClassifier` in scikit-learn handles `NaN`s natively just because `HistGradientBoostingClassifier` does.
</details>

---

## 11. Practice Exercises

<details>
<summary>Exercise 1: Map 4 models to their ml_toolkit recipes</summary>

- **Task:** Given `ColumnRoles(numeric=("a", "b"), categorical=("c",))`, pick the best `build_preprocessor` recipe for: `ridge`, `xgb_classifier`, `kmeans`, `elliptic_envelope`.
- **Solution:**
```text
ridge             -> "categorical_onehot" (needs scaling + one-hot)
xgb_classifier    -> "categorical_ordinal" (or "categorical_target_safe"; unscaled + ordinal)
kmeans            -> "categorical_onehot" (needs scaling; drop or one-hot low-card categoricals)
elliptic_envelope -> "categorical_onehot" (covariance-based; needs scaling + imputation)
```
</details>

---

## 12. Summary & Cheat Sheet
- **Scale + One-Hot:** Linear, GLM, Logistic, k-NN, SVM, MLP, LDA/QDA, Clustering, PCA/t-SNE, LOF/OneClassSVM/EllipticEnvelope.
- **Unscaled + Ordinal (or Target):** Decision Trees, Random Forest, GBDT, HistGB, XGBoost, LightGBM, Isolation Forest.
- **Sparse (no centering):** `text_tfidf` $\to$ `TruncatedSVD` / Linear.

---

## 13. Further Reading
- [scikit-learn Choosing the Right Estimator](https://scikit-learn.org/stable/machine_learning_map.html)

---

**Navigation:** [Prev: 13 — Building Pipelines with ColumnTransformer](./13-building-pipelines-with-columntransformer.md) | [Module Index](./README.md) | [Next: 15 — Common Preprocessing Mistakes](./15-common-preprocessing-mistakes.md)
