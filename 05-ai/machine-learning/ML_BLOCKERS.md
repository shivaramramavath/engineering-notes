# Machine Learning Blockers (`ML_BLOCKERS.md`)

> Packages not installed in the local Python `3.14.0` environment (`catboost`, `statsmodels`, `imbalanced-learn`, `shap`, `optuna`, `skops`, `onnx`, `gymnasium`, `stable-baselines3`, `umap-learn`):
> - Live execution blocks that specifically require those external packages are marked `"unverified: <package> not installed in local scratch env"`.
> - Core `ml_toolkit` (`config`, `data_io`, `splits`, `preprocess`, `model_zoo`, `pipeline`, `evaluate`, `postprocess`, `tune` via sklearn Grid/RandomizedSearch, `explain` via sklearn permutation_importance/PDP, `persist` via joblib/metadata, `monitor` via NumPy/SciPy PSI & KS) runs and passes `ruff`, `mypy`, and `pytest` 100% locally.
