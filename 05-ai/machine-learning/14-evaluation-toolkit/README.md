# Module 14: Evaluation Toolkit (`14-evaluation-toolkit/`)

> **Scope:** Standardized evaluation helpers (`ml_toolkit/evaluate.py`), dummy baselines, cross-validation recipes, learning/validation curves, statistical model comparison, and evaluation pitfall prevention.

| Metadata | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [Module 02: Preprocessing Toolkit](../02-preprocessing-toolkit/README.md), [Module 03: Model Registry](../03-model-registry/README.md) |
| **Time to Read** | ~75 minutes (6 notes) |
| **Status** | Complete (scratch-verified) |
| **Version Baseline** | Python 3.14.0, scikit-learn 1.9.1, NumPy 2.4.6, SciPy 1.18.1 |

---

## Module Contents

| # | Note | Core Focus | Toolkit Helpers Referenced |
| :-: | :--- | :--- | :--- |
| 00 | [`00-metrics-by-task.md`](./00-metrics-by-task.md) | Canonical regression, classification, and clustering metrics (`ml_toolkit/evaluate.py`) | `evaluate_regression`, `evaluate_classification`, `evaluate_clustering`, `run_cv_evaluation` |
| 01 | [`01-baselines-and-sanity-checks.md`](./01-baselines-and-sanity-checks.md) | `DummyClassifier`, `DummyRegressor`, random-baseline ROC-AUC & PR-AUC | `evaluate_classification`, `evaluate_regression` |
| 02 | [`02-cross-validation-recipes.md`](./02-cross-validation-recipes.md) | `run_cv_evaluation` paired with `get_cv_splitter` (`kfold`, `stratified`, `group`, `timeseries`) | `run_cv_evaluation`, `get_cv_splitter` |
| 03 | [`03-learning-and-validation-curves.md`](./03-learning-and-validation-curves.md) | Diagnosing high bias (underfitting) vs high variance (overfitting) | `learning_curve`, `validation_curve` |
| 04 | [`04-statistical-comparison-of-models.md`](./04-statistical-comparison-of-models.md) | Paired t-test pitfalls on CV folds, McNemar's test, paired bootstrap CIs | `scipy.stats.chi2`, paired bootstrap |
| 05 | [`05-evaluation-pitfalls.md`](./05-evaluation-pitfalls.md) | Accuracy on imbalanced data, macro vs micro vs weighted averaging, ROC-AUC vs PR-AUC, CV leakage | `evaluate_classification`, `sklearn.pipeline.Pipeline` |

---

## Learning Objectives
After completing this module, you will be able to:
1. Evaluate any regression, classification, or clustering model with one canonical call from `ml_toolkit/evaluate.py` without rewriting metric boilerplate.
2. Establish non-negotiable dummy baselines before tuning complex estimators.
3. Match cross-validation splitters (`kfold`, `stratified`, `group`, `timeseries`) to data structure and avoid target/preprocessing leakage.
4. Diagnose bias vs. variance with learning and validation curves and compare competing models using statistically valid tests.

---

**Navigation:** [Prev: Postprocessing Toolkit](../13-postprocessing-toolkit/README.md) | [ML Track Index](../README.md) | [Next: Tuning & Selection](../15-tuning-and-selection/README.md)
