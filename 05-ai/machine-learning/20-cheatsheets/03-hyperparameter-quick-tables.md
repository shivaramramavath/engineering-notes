# 03: Hyperparameter Quick Tables

> **Goal:** Verified library defaults (from `E:\Learning\ML-scratch\registry_params.json`, scikit-learn `1.9.1`, XGBoost `3.4.1`, LightGBM `4.7.0`) and **tune-first** search ranges for the most commonly tuned `REGISTRY` models.

---

## 1. Linear & Kernel Models

| Model (`REGISTRY`) | Parameter | Library Default | Typical Search Range | Effect When Increased | Priority |
| :--- | :--- | :---: | :--- | :--- | :---: |
| `ridge` | `alpha` | `1.0` | `1e-3` to `1e3` (log) | Stronger $L_2$ shrinkage; lower variance, higher bias | **High** |
| `lasso` / `elastic_net` | `alpha` | `1.0` | `1e-4` to `1e1` (log) | Stronger sparsity; more coefficients zeroed out | **High** |
| `elastic_net` | `l1_ratio` | `0.5` | `0.1, 0.3, 0.5, 0.7, 0.9` | More $L_1$ (sparse) vs. $L_2$ (grouped) penalty | **Med** |
| `logistic_regression` | `C` | `1.0` | `1e-3` to `1e2` (log) | **Weaker** regularization ($C = 1/\lambda$); higher variance | **High** |
| `logistic_regression` | `max_iter` | `100` | `500`–`2000` | Allows solver to converge on scaled/high-dim data | **Fix** |
| `svc` / `svr` | `C` | `1.0` | `1e-2` to `1e3` (log) | Narrower margin / fewer violations; higher variance | **High** |
| `svc` / `svr` | `gamma` | `'scale'` | `'scale', 'auto', 1e-3..1e0` | Narrower RBF radius; more wiggly boundary (overfits) | **High** |
| `svr` | `epsilon` | `0.1` | `0.01` to `0.5` | Wider no-penalty tube; fewer support vectors | **Med** |

---

## 2. Neighbors & Neural Networks

| Model (`REGISTRY`) | Parameter | Library Default | Typical Search Range | Effect When Increased | Priority |
| :--- | :--- | :---: | :--- | :--- | :---: |
| `knn_classifier` / `knn_regressor` | `n_neighbors` | `5` | `3` to `51` (odd) | Smoother boundary; lower variance, higher bias | **High** |
| `knn_classifier` / `knn_regressor` | `weights` | `'uniform'` | `'uniform', 'distance'` | `'distance'` weights closer neighbors more | **Med** |
| `mlp_classifier` | `hidden_layer_sizes` | `(100,)` | `(64,), (128,), (128, 64)` | Higher capacity; slower, higher overfit risk | **High** |
| `mlp_classifier` | `alpha` | `0.0001` | `1e-5` to `1e-1` (log) | Stronger $L_2$ weight decay | **High** |
| `mlp_classifier` | `learning_rate_init` | `0.001` | `1e-4` to `1e-2` (log) | Larger Adam steps; too high destabilizes loss | **Med** |

---

## 3. Tree & Gradient Boosting Models

| Model (`REGISTRY`) | Parameter | Library Default | Typical Search Range | Effect When Increased | Priority |
| :--- | :--- | :---: | :--- | :--- | :---: |
| `random_forest_*` | `n_estimators` | `100` | `100` to `500` | Lower variance; diminishing returns + linear cost | **Med** |
| `random_forest_*` | `max_depth` | `None` | `5, 10, 20, None` | Deeper trees; higher variance (more overfitting) | **High** |
| `random_forest_*` | `min_samples_leaf` | `1` | `1, 3, 5, 10` | Smoother leaf averages; reduces overfitting | **High** |
| `random_forest_*` | `max_features` | `1.0` (reg) / `'sqrt'` (clf) | `'sqrt', 0.5, 0.8` | Less tree correlation when smaller; faster | **Med** |
| `hist_gbr` / `hist_gbc` | `learning_rate` | `0.1` | `0.01` to `0.2` (log) | Larger step per tree; pair smaller LR with more iters | **High** |
| `hist_gbr` / `hist_gbc` | `max_leaf_nodes` | `31` | `15, 31, 63, 127` | More complex trees; higher variance | **High** |
| `hist_gbr` / `hist_gbc` | `min_samples_leaf` | `20` | `10, 20, 50, 100` | Stronger leaf regularization; prevents small-leaf noise | **High** |
| `hist_gbr` / `hist_gbc` | `l2_regularization` | `0.0` | `0.0, 0.1, 1.0, 10.0` | Shrinks leaf weights | **Med** |
| `xgb_regressor` / `xgb_classifier` | `max_depth` | `None` (6 internal) | `3` to `10` | Deeper interactions; overfits fast above 8 | **High** |
| `xgb_regressor` / `xgb_classifier` | `learning_rate` | `None` (0.3 internal) | `0.01` to `0.2` (log) | Shrinkage per boosting round | **High** |
| `xgb_regressor` / `xgb_classifier` | `n_estimators` | `None` (100 internal) | `100` to `1000` (+ early stop) | More boosting rounds | **High** |
| `xgb_regressor` / `xgb_classifier` | `subsample` / `colsample_bytree` | `None` (1.0 internal) | `0.6` to `1.0` | Row/column subsampling; reduces variance & speeds up | **Med** |
| `lgbm_regressor` / `lgbm_classifier` | `num_leaves` | `31` | `15, 31, 63, 127` | Primary complexity knob (keep $< 2^{\text{max\_depth}}$) | **High** |
| `lgbm_regressor` / `lgbm_classifier` | `learning_rate` | `0.1` | `0.01` to `0.2` (log) | Shrinkage per tree | **High** |
| `lgbm_regressor` / `lgbm_classifier` | `min_child_samples` | `20` | `10, 20, 50, 100` | Prevents overfitting on small leaves | **High** |

> **Note on `ml_toolkit/model_zoo.py` overrides:** `REGISTRY` sets `n_estimators=50` on RF/GBDT/XGB/LGBM, `max_iter=1000` on `logistic_regression`, and `alpha=0.1` on `lasso`/`elastic_net` for fast smoke-test execution. Always tune `n_estimators` / `max_iter` with early stopping for real datasets.

---

## 4. Clustering, Dimensionality Reduction & Anomaly Detection

| Model (`REGISTRY`) | Parameter | Library Default | Typical Search Range | Effect When Increased | Priority |
| :--- | :--- | :---: | :--- | :--- | :---: |
| `kmeans` | `n_clusters` | `8` | `2` to `20` (elbow / silhouette) | More, smaller clusters | **High** |
| `dbscan` | `eps` | `0.5` | $k$-distance knee plot | Larger neighborhood; fewer noise points (`-1`), merges clusters | **High** |
| `dbscan` | `min_samples` | `5` | `3` to `2 * n_features` | Stricter core-point density; more noise points | **High** |
| `hdbscan` | `min_cluster_size` | `5` | `5` to `100` | Larger minimum cluster; fewer, stabler clusters | **High** |
| `gmm` | `n_components` | `1` | `2` to `15` (BIC / AIC) | More Gaussian mixture components | **High** |
| `gmm` | `covariance_type` | `'full'` | `'full', 'tied', 'diag', 'spherical'` | Controls ellipse freedom vs. parameter count | **Med** |
| `pca` | `n_components` | `None` | `0.90`–`0.99` (variance) or `2..50` | Keeps more variance / dimensions | **High** |
| `tsne` | `perplexity` | `30.0` | `5.0` to `50.0` (must be $< n$) | Balances local (low) vs. global (high) neighborhood focus | **High** |
| `isolation_forest` | `contamination` | `'auto'` | `'auto', 0.01..0.1` | Expected outlier fraction; shifts threshold only | **High** |
| `lof` | `n_neighbors` | `20` | `10` to `50` | Larger local density window | **High** |
| `one_class_svm` | `nu` | `0.5` | `0.01` to `0.2` | Upper bound on training outliers & lower bound on SVs | **High** |

---

**Navigation:** [Prev: Metric Formulas Quick Reference](./02-metric-formulas-quick-reference.md) | [Module Index](./README.md) | [Next: Common Errors and Fixes](./04-common-errors-and-fixes.md)
