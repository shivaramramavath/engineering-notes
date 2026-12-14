# 01: Data Requirements Matrix (All 44 `REGISTRY` Models)

> **Goal:** One-glance lookup of scaling, missing-value (`NaN`), categorical encoding, outlier sensitivity, and the matching `ml_toolkit.preprocess.build_preprocessor` recipe for every model in `REGISTRY`.

**Legend:**
- **Scaling:** `Yes` = sensitive to feature scale (requires `StandardScaler` / `RobustScaler`); `No` = scale-invariant.
- **Native NaN:** `Yes` = handles `np.nan` without imputation; `No` = crashes on `NaN` unless imputed.
- **Native Cat:** `Yes` = accepts categorical dtypes directly (or via `categorical_features` / `enable_categorical`); `No` = requires numeric encoding (`OneHotEncoder`, `OrdinalEncoder`, or `TargetEncoder`).
- **Outlier Sens.:** `High` / `Med` / `Low` sensitivity to extreme feature or target values.
- **Recommended Recipe:** Key passed to `build_preprocessor(recipe_name, roles)` in `ml_toolkit/preprocess.py`.

---

## 1. Regression Models (15)

| `REGISTRY` Key | Scaling | Native NaN | Native Cat | Outlier Sens. | Recommended Recipe |
| :--- | :---: | :---: | :---: | :---: | :--- |
| `linear_regression` | `Yes` (for coef comparison) | `No` | `No` | `High` | `numeric_scaled` / `categorical_onehot` |
| `ridge` | `Yes` | `No` | `No` | `High` | `numeric_scaled` / `categorical_onehot` |
| `lasso` | `Yes` | `No` | `No` | `High` | `numeric_scaled` / `categorical_onehot` |
| `elastic_net` | `Yes` | `No` | `No` | `High` | `numeric_scaled` / `categorical_onehot` |
| `knn_regressor` | `Yes` | `No` | `No` | `Med` | `numeric_scaled` / `categorical_onehot` |
| `decision_tree_regressor` | `No` | `Yes` (sklearn $\ge$ 1.3) | `No` | `Low` | `numeric_unscaled` / `categorical_ordinal` |
| `random_forest_regressor` | `No` | `Yes` (sklearn $\ge$ 1.4) | `No` | `Low` | `numeric_unscaled` / `categorical_ordinal` |
| `gbr` | `No` | `Yes` (sklearn $\ge$ 1.3) | `No` | `Med` (squared loss) | `numeric_unscaled` / `categorical_ordinal` |
| `hist_gbr` | `No` | `Yes` | `Yes` (`from_dtype`) | `Low` | `numeric_unscaled` / `categorical_ordinal` |
| `xgb_regressor` | `No` | `Yes` | `Yes` (`enable_categorical=True`) | `Low` | `numeric_unscaled` / `categorical_ordinal` |
| `lgbm_regressor` | `No` | `Yes` | `Yes` (pandas `category`) | `Low` | `numeric_unscaled` / `categorical_ordinal` |
| `svr` | `Yes` | `No` | `No` | `Low` ($\epsilon$-insensitive) | `numeric_scaled` / `categorical_onehot` |
| `poisson_glm` | `Yes` | `No` | `No` | `High` ($y \ge 0$ required) | `numeric_scaled` / `categorical_onehot` |
| `quantile_regressor` | `Yes` | `No` | `No` | `Low` ($L_1$ loss) | `numeric_scaled` / `categorical_onehot` |
| `gpr` | `Yes` | `No` | `No` | `High` | `numeric_scaled` / `categorical_onehot` |

---

## 2. Classification Models (14)

| `REGISTRY` Key | Scaling | Native NaN | Native Cat | Outlier Sens. | Recommended Recipe |
| :--- | :---: | :---: | :---: | :---: | :--- |
| `logistic_regression` | `Yes` | `No` | `No` | `Med` | `numeric_scaled` / `categorical_onehot` |
| `knn_classifier` | `Yes` | `No` | `No` | `Med` | `numeric_scaled` / `categorical_onehot` |
| `gaussian_nb` | `No` (variance-normalized) | `No` | `No` | `High` | `numeric_scaled` / `categorical_onehot` |
| `svc` | `Yes` | `No` | `No` | `Low` (margin-based) | `numeric_scaled` / `categorical_onehot` |
| `decision_tree_classifier` | `No` | `Yes` (sklearn $\ge$ 1.3) | `No` | `Low` | `numeric_unscaled` / `categorical_ordinal` |
| `random_forest_classifier` | `No` | `Yes` (sklearn $\ge$ 1.4) | `No` | `Low` | `numeric_unscaled` / `categorical_ordinal` |
| `gbc` | `No` | `Yes` (sklearn $\ge$ 1.3) | `No` | `Low` | `numeric_unscaled` / `categorical_ordinal` |
| `hist_gbc` | `No` | `Yes` | `Yes` (`from_dtype`) | `Low` | `numeric_unscaled` / `categorical_ordinal` |
| `xgb_classifier` | `No` | `Yes` | `Yes` (`enable_categorical=True`) | `Low` | `numeric_unscaled` / `categorical_ordinal` |
| `lgbm_classifier` | `No` | `Yes` | `Yes` (pandas `category`) | `Low` | `numeric_unscaled` / `categorical_ordinal` |
| `adaboost` | `No` | `No` (base tree dependent) | `No` | `High` (exponential loss) | `numeric_unscaled` / `categorical_ordinal` |
| `lda` | `Yes` (recommended) | `No` | `No` | `High` | `numeric_scaled` / `categorical_onehot` |
| `qda` | `Yes` (recommended) | `No` | `No` | `High` | `numeric_scaled` / `categorical_onehot` |
| `mlp_classifier` | `Yes` | `No` | `No` | `High` | `numeric_scaled` / `categorical_onehot` |

---

## 3. Clustering Models (7)

| `REGISTRY` Key | Scaling | Native NaN | Native Cat | Outlier Sens. | Recommended Recipe |
| :--- | :---: | :---: | :---: | :---: | :--- |
| `kmeans` | `Yes` | `No` | `No` | `High` (squared distance) | `numeric_scaled` |
| `minibatch_kmeans` | `Yes` | `No` | `No` | `High` | `numeric_scaled` |
| `agglomerative` | `Yes` | `No` | `No` | `Med`–`High` (linkage dependent) | `numeric_scaled` |
| `dbscan` | `Yes` | `No` | `No` | `Low` (labels noise `-1`) | `numeric_scaled` |
| `hdbscan` | `Yes` | `No` | `No` | `Low` (labels noise `-1`) | `numeric_scaled` |
| `gmm` | `Yes` | `No` | `No` | `High` | `numeric_scaled` |
| `spectral_clustering` | `Yes` | `No` | `No` | `Med` | `numeric_scaled` |

---

## 4. Dimensionality Reduction Models (4)

| `REGISTRY` Key | Scaling | Native NaN | Native Cat | Outlier Sens. | Recommended Recipe |
| :--- | :---: | :---: | :---: | :---: | :--- |
| `pca` | `Yes` | `No` | `No` | `High` (maximizes variance) | `numeric_scaled` |
| `kernel_pca` | `Yes` | `No` | `No` | `Med` | `numeric_scaled` |
| `truncated_svd` | `No` (preserve sparsity) | `No` | `No` | `High` | `text_tfidf` / `numeric_unscaled` |
| `tsne` | `Yes` | `No` | `No` | `Low` | `numeric_scaled` |

---

## 5. Anomaly Detection Models (4)

| `REGISTRY` Key | Scaling | Native NaN | Native Cat | Outlier Sens. | Recommended Recipe |
| :--- | :---: | :---: | :---: | :---: | :--- |
| `isolation_forest` | `No` | `Yes` (sklearn $\ge$ 1.4) | `No` | N/A (detects outliers) | `numeric_unscaled` / `categorical_ordinal` |
| `lof` | `Yes` | `No` | `No` | N/A (detects local outliers) | `numeric_scaled` |
| `one_class_svm` | `Yes` | `No` | `No` | N/A (boundary around inliers) | `numeric_scaled` |
| `elliptic_envelope` | `Yes` | `No` | `No` | N/A (assumes Gaussian inliers) | `numeric_scaled` |

---

## 6. Special Feature-Type Recipes (`ml_toolkit/preprocess.py`)

- **High-cardinality categoricals** (> 20 unique levels) with linear/distance/MLP models: use `categorical_target_safe` (`TargetEncoder(cv=3)`).
- **Text columns**: use `text_tfidf` (`TfidfVectorizer(max_features=500)`), pair with `logistic_regression`, `ridge`, or `truncated_svd`.
- **Datetime columns**: use `datetime_features` (`year`, `month`, `day`, `dayofweek`).
- **Time-series lags**: use `make_lag_features(...)` + `timeseries_lags`.

---

**Navigation:** [Prev: Algorithm Chooser Flowchart](./00-algorithm-chooser-flowchart.md) | [Module Index](./README.md) | [Next: Metric Formulas Quick Reference](./02-metric-formulas-quick-reference.md)
