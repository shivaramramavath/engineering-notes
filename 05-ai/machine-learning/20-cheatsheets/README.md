# Module 20: Cheatsheets (`20-cheatsheets/`)

> **Scope:** High-density, single-page quick-reference sheets for the entire Machine Learning track: algorithm selection flowcharts, a 44-model data requirements matrix, metric formulas, verified hyperparameter defaults, and common failure modes with fixes.

| Metadata | Value |
| :--- | :--- |
| **Level** | All Levels (Quick Reference) |
| **Prerequisites** | [Module 02: Preprocessing Toolkit](../02-preprocessing-toolkit/README.md), [Module 03: Model Registry](../03-model-registry/README.md), [Module 14: Evaluation Toolkit](../14-evaluation-toolkit/README.md) |
| **Time to Read** | ~30 minutes (5 cheatsheets, designed for rapid lookup) |
| **Status** | Complete (verified against `ml_toolkit` and `registry_params.json`) |
| **Version Baseline** | Python 3.14.0, scikit-learn 1.9.1, XGBoost 3.4.1, LightGBM 4.7.0, NumPy 2.4.6, SciPy 1.18.1 |

---

## Module Contents

| # | Note | Core Focus | Primary Use Case |
| :-: | :--- | :--- | :--- |
| 00 | [`00-algorithm-chooser-flowchart.md`](./00-algorithm-chooser-flowchart.md) | Mermaid decision tree + task/regime quick table | Picking a starting model family in < 30 seconds |
| 01 | [`01-data-requirements-matrix.md`](./01-data-requirements-matrix.md) | Compact reference matrix across all 44 `REGISTRY` models | Checking scaling, NaN, categorical, outlier, and recipe needs |
| 02 | [`02-metric-formulas-quick-reference.md`](./02-metric-formulas-quick-reference.md) | RMSE, MAE, $R^2$, LogLoss, Precision/Recall/F1, ROC-AUC, PR-AUC, Silhouette, PSI, KS | Verifying formulas, ranges, and when to use each metric |
| 03 | [`03-hyperparameter-quick-tables.md`](./03-hyperparameter-quick-tables.md) | Verified defaults from `registry_params.json` + tune-first priorities | Setting up `Optuna` / `GridSearchCV` / `RandomizedSearchCV` grids |
| 04 | [`04-common-errors-and-fixes.md`](./04-common-errors-and-fixes.md) | Data leakage, accuracy trap, convergence warnings, uncalibrated probs, NaN/categorical crashes | Diagnosing and fixing broken pipelines fast |

---

## How to Use These Cheatsheets

1. **Starting a new problem?** Open [`00-algorithm-chooser-flowchart.md`](./00-algorithm-chooser-flowchart.md) to pick 1 baseline and 1–2 strong candidates.
2. **Building the preprocessing pipeline?** Check [`01-data-requirements-matrix.md`](./01-data-requirements-matrix.md) for the exact `build_preprocessor(...)` recipe and whether scaling or encoding is required.
3. **Choosing an evaluation or drift metric?** Look up the formula, bounds, and edge cases in [`02-metric-formulas-quick-reference.md`](./02-metric-formulas-quick-reference.md).
4. **Tuning hyperparameters?** Grab verified library defaults and tune-first ranges from [`03-hyperparameter-quick-tables.md`](./03-hyperparameter-quick-tables.md).
5. **Hit a warning, crash, or suspiciously high score?** Scan [`04-common-errors-and-fixes.md`](./04-common-errors-and-fixes.md) for the symptom and one-line fix.

---

**Navigation:** [Prev: Saving, Serving & Monitoring](../17-saving-serving-and-monitoring/README.md) | [ML Track Index](../README.md) | [Next: Algorithm Chooser Flowchart](./00-algorithm-chooser-flowchart.md)
