# Module 18: End-to-End Workflows (`18-workflows`)

> Production-ready, <= 25-line end-to-end recipes composing `ml_toolkit` from raw data validation through preprocessing, training, postprocessing, evaluation, persistence, and drift checks.

---

## Workflow Index

| File | Workflow | Primary Model(s) | Key `ml_toolkit` Stages |
| :--- | :--- | :--- | :--- |
| [00-tabular-classification.md](./00-tabular-classification.md) | Tabular Binary Classification | `lgbm_classifier` | `validate_schema` -> `split_train_val_test` -> `categorical_onehot` -> `calibrate_classifier` -> `select_threshold_for_f1` -> `evaluate_classification` -> `ks_drift_check` -> `save_artifact` |
| [01-tabular-regression.md](./01-tabular-regression.md) | Tabular Regression + Intervals | `hist_gbr` | `validate_schema` -> `split_train_val_test` -> `categorical_onehot` -> `evaluate_regression` -> `conformal_residual_interval` -> `compute_permutation_importance` -> `save_artifact` |
| [02-customer-segmentation.md](./02-customer-segmentation.md) | Unsupervised Customer Segmentation | `kmeans` | `validate_schema` -> `numeric_scaled` -> `evaluate_clustering` -> `profile_clusters` -> `save_artifact` |
| [03-anomaly-detection.md](./03-anomaly-detection.md) | Unsupervised Anomaly Detection | `isolation_forest` | `validate_schema` -> `numeric_scaled` -> `anomaly_alerts` -> `top_k_indices` -> `population_stability_index` -> `save_artifact` |
| [04-demand-forecasting.md](./04-demand-forecasting.md) | Time-Series Demand Forecasting | `ridge` | `make_lag_features` -> `timeseries_lags` -> `get_cv_splitter("timeseries")` -> `run_cv_evaluation` -> `evaluate_regression` -> `conformal_residual_interval` -> `save_artifact` |
| [05-simple-recommender.md](./05-simple-recommender.md) | Collaborative Filtering Recommender | `truncated_svd` | `get_model("truncated_svd")` -> matrix reconstruction -> `top_k_indices` -> `save_artifact` |

---

## Design Rules

1. **Zero Boilerplate:** Every workflow is <= 25 lines of Python, composed strictly of `ml_toolkit` calls (plus NumPy/pandas for toy data or matrix reconstruction where `ml_toolkit` has no recommender helper).
2. **Leakage-Safe by Construction:** Splits happen before preprocessing (`ColumnTransformer` inside `Pipeline`), calibration and threshold selection use validation data, and time-series evaluation uses `TimeSeriesSplit`.
3. **Production Hand-Off:** Every workflow finishes with `save_artifact` (`.joblib` + `.meta.json`) and, where applicable, a drift check (`ks_drift_check` or `population_stability_index`).

---

**Navigation:** [Prev: Module 17 — Saving, Serving & Monitoring](../17-saving-serving-and-monitoring/README.md) | [Course Index](../README.md) | [Next: Tabular Classification](./00-tabular-classification.md)
