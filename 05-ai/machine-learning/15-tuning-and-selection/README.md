# Module 15: Tuning & Selection (`15-tuning-and-selection/`)

> **Scope:** Hyperparameter search strategies (`ml_toolkit/tune.py`), unbiased model selection via nested cross-validation, early stopping across GBDT and PyTorch, per-family tuning priorities, and reproducible experiment tracking.

| Metadata | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [Module 03: Model Registry](../03-model-registry/README.md), [Module 14: Evaluation Toolkit](../14-evaluation-toolkit/README.md) |
| **Time to Read** | ~65 minutes (5 notes) |
| **Status** | Complete (scratch-verified; Optuna 5.1.0 marked unverified for live execution) |
| **Version Baseline** | Python 3.14.0, scikit-learn 1.9.1, XGBoost 3.4.1, LightGBM 4.7.0, PyTorch 2.14.1 |

---

## Module Contents

| # | Note | Core Focus | Toolkit Helpers Referenced |
| :-: | :--- | :--- | :--- |
| 00 | [`00-grid-random-and-optuna-search.md`](./00-grid-random-and-optuna-search.md) | Exhaustive grid search, randomized search (`ml_toolkit/tune.py`), and Optuna 5.1.0 TPE overview | `grid_tune`, `random_tune`, `nested_cv_score` |
| 01 | [`01-nested-cross-validation.md`](./01-nested-cross-validation.md) | Eliminating hyperparameter selection bias with outer/inner CV loops | `nested_cv_score` |
| 02 | [`02-early-stopping.md`](./02-early-stopping.md) | Validation monitoring, patience, and best-checkpoint restoration (`HistGradientBoosting`, XGBoost, LightGBM, PyTorch) | `get_model`, native early-stopping APIs |
| 03 | [`03-tuning-priorities-per-model-family.md`](./03-tuning-priorities-per-model-family.md) | The 2–3 highest-leverage hyperparameters to tune first for Linear, SVM, Trees, RF, GBDT, and MLP | `get_model`, `REGISTRY` |
| 04 | [`04-experiment-tracking.md`](./04-experiment-tracking.md) | Reproducible seeds, config snapshots, artifact metadata, and Redis-backed async experiment logging | `ProjectConfig`, `save_artifact`, `ModelMetadata` |

---

## Learning Objectives
After completing this module, you will be able to:
1. Run deterministic grid and randomized hyperparameter searches using `ml_toolkit/tune.py` without leakage.
2. Estimate unbiased generalization performance of a tuned pipeline using nested cross-validation (`nested_cv_score`).
3. Configure early stopping correctly in `HistGradientBoosting`, XGBoost, LightGBM, and PyTorch without leaking the final test set.
4. Prioritize the 2–3 highest-impact hyperparameters for every major model family before wasting compute on low-impact knobs.
5. Log seeds, configs, metrics, and artifact metadata reproducibly, offloading non-blocking telemetry to Redis queues in production.

---

**Navigation:** [Prev: Evaluation Toolkit](../14-evaluation-toolkit/README.md) | [ML Track Index](../README.md) | [Next: Explainability Toolkit](../16-explainability-and-fairness/README.md)
