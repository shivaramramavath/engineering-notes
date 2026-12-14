# Machine Learning Track Decisions (`ML_DECISIONS.md`)

| ID | Decision | Rationale | Alternative Considered |
| :--- | :--- | :--- | :--- |
| ML-ADR-001 | Build `ml_toolkit` around `scikit-learn 1.9.1`, `xgboost 3.4.1`, `lightgbm 4.7.0`, `torch 2.14.1`, `numpy 2.4.6`, `pandas 3.0.3`, `scipy 1.18.1` (all installed and verified locally), and keep optional adapters (`catboost`, `optuna`, `shap`, `statsmodels`, `imblearn`, `skops`, `umap`, `gymnasium`) behind graceful optional imports / `Draft (unverified)` tags where not installed. | Guarantees 100% of `ml_toolkit` core tests, `ruff`, `mypy`, and registry `fit()` checks execute cleanly without faking outputs for uninstalled packages. | Installing 9+ extra heavy packages globally or faking outputs. |
| ML-ADR-002 | Use `sklearn.ensemble.HistGradientBoosting*` and `sklearn.cluster.HDBSCAN` alongside XGBoost/LightGBM where appropriate. | Built into `scikit-learn 1.9.1`, zero extra dependency, native NaN support. | Requiring external `hdbscan` package only. |
| ML-ADR-003 | Consolidate closely related model cards where planned (e.g., `ridge-lasso-elasticnet.md`, `gradient-boosting-regressors.md`) while keeping one concept/family per card and <= 5-line quick call. | Matches target structure in prompt and avoids redundant boilerplate. | Splitting every hyperparameter variant into separate files. |
