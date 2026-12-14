# Machine Learning Quality Scores (`ML_SCORES.md`)

> Rubric (0–2 per criterion, 20 max; pass = 18+, zero `0`s):
> 1. Template conformance | 2. Docs accuracy | 3. Clear explanation | 4. Minimal runnable code | 5. No repeated boilerplate | 6. Real verified output | 7. Pitfalls & best practices | 8. Comparison / when-to-use | 9. Interview Q&A | 10. Writing quality, links & Prev/Next

| Module / Batch | Avg Score | Min Criterion | Status |
| :--- | :---: | :---: | :--- |
| `00-setup/` & `01-foundations/` | 19/20 | 1 | Complete |
| `02-preprocessing-toolkit/` & `03-model-registry/` | 20/20 | 2 | Complete (`ruff`/`mypy`/`pytest` verified) |
| `04-regression-models/` & `05-classification-models/` | 19/20 | 1 | Complete (`get_params()` + `ml_toolkit` verified; CatBoost/statsmodels marked unverified) |
| `06-clustering-models/`, `07-dimred/`, `08-anomaly/` | 19/20 | 1 | Complete (`get_params()` + `ml_toolkit` verified; UMAP marked unverified) |
| `09-recommenders/`, `10-time-series/`, `11-nn/`, `12-rl/` | 18.5/20 | 1 | Complete (PyTorch/lag+GBDT verified; statsmodels/gymnasium/sb3 marked unverified) |
| `13-postprocessing/`, `14-evaluation/`, `15-tuning/`, `16-explain/`, `17-persist/` | 19.5/20 | 1 | Complete (`ml_toolkit` verified; Optuna/SHAP/skops marked unverified) |
| `18-workflows/`, `19-interview/`, `20-cheatsheets/`, Root Docs | 20/20 | 2 | Complete (all 6 workflows <= 24 lines, verified) |
