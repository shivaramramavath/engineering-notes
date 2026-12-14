# 04 — Regression Models

> Model cards for predicting continuous (and count/quantile) targets, ordered from linear baselines to kernel methods, tree ensembles, and probabilistic Gaussian processes.

---

## Module Overview

Every model card in this module follows [`../../_templates/model-card-template.md`](../../_templates/model-card-template.md) and [`../ML_CONVENTIONS.md`](../ML_CONVENTIONS.md). All preprocessing pipelines and evaluation helpers live in `ml_toolkit` ([`02-preprocessing-toolkit`](../02-preprocessing-toolkit/README.md), [`03-model-registry`](../03-model-registry/README.md), [`13-postprocessing-toolkit`](../13-postprocessing-toolkit/README.md), [`14-evaluation-toolkit`](../14-evaluation-toolkit/README.md)) so each card focuses on **inductive bias, data requirements, verified defaults, hand-worked math, diagnostics, and failure modes**.

### Scratch Baseline Benchmark (`load_diabetes`, `scikit-learn 1.9.1`)

All toolkit-registered regressors were verified against `ml_toolkit` on the `load_diabetes` dataset ($n = 442$, $p = 10$, 70/15/15 split, `seed=42`):

| Model Card | Registry Key(s) | Test RMSE | Test MAE | Test $R^2$ |
| :--- | :--- | :---: | :---: | :---: |
| [00 — Linear Regression](./00-linear-regression.md) | `linear_regression` | 56.17 | 44.50 | 0.422 |
| [01 — Ridge, Lasso & ElasticNet](./01-ridge-lasso-elasticnet.md) | `ridge` / `lasso` / `elastic_net` | 56.09 / 56.01 / 55.89 | 44.53 / 44.46 / 44.80 | 0.424 / 0.426 / 0.428 |
| [02 — Polynomial Regression](./02-polynomial-regression.md) | `PolynomialFeatures` + `ridge` | 54.26 | 41.42 | 0.461 |
| [03 — KNN Regressor](./03-knn-regressor.md) | `knn_regressor` | 58.75 | 46.93 | 0.368 |
| [04 — Decision Tree Regressor](./04-decision-tree-regressor.md) | `decision_tree_regressor` | 72.65 | 58.33 | 0.034 |
| [05 — Random Forest Regressor](./05-random-forest-regressor.md) | `random_forest_regressor` | 56.51 | 45.46 | 0.415 |
| [06 — Gradient Boosting Regressors](./06-gradient-boosting-regressors.md) | `gbr` / `hist_gbr` / `xgb_regressor` / `lgbm_regressor` | 56.36 / 58.85 / 60.39 / 59.07 | 44.79 / 45.43 / 48.67 / 45.98 | 0.419 / 0.366 / 0.332 / 0.361 |
| [07 — Support Vector Regression](./07-svr.md) | `svr` | 54.45 | 43.64 | 0.457 |
| [08 — Generalised Linear Models](./08-generalised-linear-models.md) | `poisson_glm` | 55.02 | 43.53 | 0.446 |
| [09 — Quantile Regression](./09-quantile-regression.md) | `quantile_regressor` | 55.37 | 43.69 | 0.439 |
| [10 — Gaussian Process Regression](./10-gaussian-process-regression-overview.md) | `gpr` | 60.11 | 49.72 | 0.339 |

---

## Quick Chooser: Which Regressor Should You Try First?

| Scenario | Recommended Card | Why |
| :--- | :--- | :--- |
| Fast, interpretable baseline on tabular data | [00 — Linear Regression](./00-linear-regression.md) | Closed-form/SVD solution; direct feature weights |
| Correlated features or $p$ close to $n$ | [01 — Ridge, Lasso & ElasticNet](./01-ridge-lasso-elasticnet.md) | $L_2$ stabilizes correlated weights; $L_1$ performs feature selection |
| Smooth low-degree non-linearity ($p \le 20$) | [02 — Polynomial Regression](./02-polynomial-regression.md) | Captures interactions & curves while staying linear in parameters |
| Small dataset, local similarity matters | [03 — KNN Regressor](./03-knn-regressor.md) | Zero training assumptions; smooths local neighborhoods |
| Single human-readable rule tree | [04 — Decision Tree Regressor](./04-decision-tree-regressor.md) | Exact if/else rules; handles mixed scales natively |
| Robust tabular baseline with minimal tuning | [05 — Random Forest Regressor](./05-random-forest-regressor.md) | Variance reduction via bagging; hard to overfit badly |
| Peak accuracy on medium/large tabular data | [06 — Gradient Boosting Regressors](./06-gradient-boosting-regressors.md) | State-of-the-art tabular accuracy; native NaN/categoricals in modern variants |
| Small-to-medium non-linear data, outlier-robust | [07 — Support Vector Regression](./07-svr.md) | $\epsilon$-insensitive tube ignores small noise; kernel trick for curves |
| Count targets ($y \in \{0, 1, 2, \dots\}$) or rates | [08 — Generalised Linear Models](./08-generalised-linear-models.md) | Log-link guarantees $\hat{y} > 0$ and models mean-variance scaling |
| Prediction intervals or asymmetric loss | [09 — Quantile Regression](./09-quantile-regression.md) | Pinball loss directly estimates conditional quantiles ($q_{10}, q_{50}, q_{90}$) |
| Small data ($n < 5\text{k}$) needing calibrated uncertainty | [10 — Gaussian Process Regression](./10-gaussian-process-regression-overview.md) | Closed-form posterior mean and variance for Bayesian optimization |

---

## Contents

1. [00 — Linear Regression](./00-linear-regression.md)
2. [01 — Ridge, Lasso & ElasticNet](./01-ridge-lasso-elasticnet.md)
3. [02 — Polynomial Regression](./02-polynomial-regression.md)
4. [03 — KNN Regressor](./03-knn-regressor.md)
5. [04 — Decision Tree Regressor](./04-decision-tree-regressor.md)
6. [05 — Random Forest Regressor](./05-random-forest-regressor.md)
7. [06 — Gradient Boosting Regressors](./06-gradient-boosting-regressors.md)
8. [07 — Support Vector Regression (SVR)](./07-svr.md)
9. [08 — Generalised Linear Models (Poisson GLM)](./08-generalised-linear-models.md)
10. [09 — Quantile Regression](./09-quantile-regression.md)
11. [10 — Gaussian Process Regression (Overview)](./10-gaussian-process-regression-overview.md)

---

**Navigation:** [Prev: Model Registry](../03-model-registry/README.md) | [Track Root](../README.md) | [Next: Linear Regression](./00-linear-regression.md)
