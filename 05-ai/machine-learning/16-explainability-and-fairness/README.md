# Module 16: Explainability & Fairness (`16-explainability-and-fairness/`)

> **Scope:** Global and local model explainability (`ml_toolkit/explain.py`, Permutation Importance, SHAP, PDP/ICE), algorithmic fairness metrics and impossibility trade-offs, and standardized Model Cards for production governance.

| Metadata | Value |
| :--- | :--- |
| **Level** | Intermediate–Advanced |
| **Prerequisites** | [Module 14: Evaluation Toolkit](../14-evaluation-toolkit/README.md), [Module 15: Tuning & Selection](../15-tuning-and-selection/README.md) |
| **Time to Read** | ~75 minutes (5 notes) |
| **Status** | Complete (`ml_toolkit/explain.py` scratch-verified; `SHAP 0.54.1` live calls marked unverified) |
| **Version Baseline** | Python 3.14.0, scikit-learn 1.9.1, NumPy 2.4.6, SHAP 0.54.1 (unverified locally) |

---

## Module Contents

| # | Note | Core Focus | Toolkit / Key Concepts |
| :-: | :--- | :--- | :--- |
| 00 | [`00-permutation-importance.md`](./00-permutation-importance.md) | Canonical explainability module (`ml_toolkit/explain.py`), MDI vs. permutation importance on correlated features | `compute_permutation_importance` |
| 01 | [`01-shap.md`](./01-shap.md) | Shapley values, TreeSHAP, KernelSHAP, LinearSHAP, additivity ($\phi_0 + \sum \phi_i = f(x)$) | `shap.TreeExplainer`, `KernelExplainer`, `LinearExplainer` |
| 02 | [`02-pdp-and-ice.md`](./02-pdp-and-ice.md) | Partial Dependence Plots (PDP), Individual Conditional Expectation (ICE), heterogeneity masking, extrapolation | `compute_pdp_values` |
| 03 | [`03-fairness-metrics-and-checks.md`](./03-fairness-metrics-and-checks.md) | Demographic parity, equalized odds, equal opportunity, calibration-vs-fairness impossibility theorem | Subgroup confusion matrices, threshold parity |
| 04 | [`04-model-cards-and-documentation.md`](./04-model-cards-and-documentation.md) | Mitchell et al. (2019) Model Cards: intended use, subgroup evaluation, ethical considerations, limitations | Production governance & auditability |

---

## Learning Objectives
After completing this module, you will be able to:
1. Compute held-out permutation importance and partial dependence displays using `ml_toolkit/explain.py` without rewriting boilerplate.
2. Explain why tree Mean Decrease in Impurity (MDI) biases toward high-cardinality features and how correlated features split or mask permutation importance.
3. Choose the right SHAP explainer (`TreeExplainer`, `LinearExplainer`, `KernelExplainer`) and verify the local additivity invariant $\phi_0 + \sum_{i=1}^p \phi_i = f(x)$.
4. Pair PDP with ICE curves to uncover heterogeneous feature effects while guarding against out-of-distribution extrapolation.
5. Audit classifiers across protected subgroups using demographic parity, equalized odds, and equal opportunity, and document constraints in a Mitchell et al. Model Card.

---

**Navigation:** [Prev: Tuning & Selection](../15-tuning-and-selection/README.md) | [ML Track Index](../README.md) | [Next: Persistence & Monitoring](../17-saving-serving-and-monitoring/README.md)
