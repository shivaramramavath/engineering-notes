# Module 04: Model Evaluation & Experimentation (`04-evaluation/`)

> **Scope:** Classification metrics (confusion matrix, precision, recall, F1/F-beta, macro/micro/weighted averaging), ROC-AUC vs. PR-AUC curves, regression metrics (MAE, MSE, RMSE, $R^2$, Adjusted $R^2$), cost-optimal threshold selection, cross-validation pitfalls, and online A/B testing fundamentals.

---

## Contents

| # | Topic | File | Level | Status |
| :-: | :--- | :--- | :---: | :---: |
| 00 | Confusion Matrix, Precision, Recall & F1 | [`00-confusion-matrix-precision-recall-f1.md`](./00-confusion-matrix-precision-recall-f1.md) | Beginner | Complete |
| 01 | ROC-AUC & Precision-Recall Curves | [`01-roc-auc-and-pr-curves.md`](./01-roc-auc-and-pr-curves.md) | Intermediate | Complete |
| 02 | Regression Metrics (MAE, MSE, RMSE, $R^2$, Adj. $R^2$) | [`02-regression-metrics.md`](./02-regression-metrics.md) | Beginner | Complete |
| 03 | Threshold Selection & Cost Matrices | [`03-threshold-selection.md`](./03-threshold-selection.md) | Intermediate | Complete |
| 04 | Cross-Validation Pitfalls | [`04-cross-validation-pitfalls.md`](./04-cross-validation-pitfalls.md) | Intermediate | Complete |
| 05 | A/B Testing Basics | [`05-a-b-testing-basics.md`](./05-a-b-testing-basics.md) | Intermediate | Complete |

---

## Learning Outcomes
- Compute Precision, Recall, Specificity, $F_1$, $F_\beta$, and Macro/Micro/Weighted averages by hand from a confusion matrix.
- Choose between ROC-AUC and PR-AUC based on class balance and ranking vs. positive-detection goals.
- Select and interpret MAE, MSE, RMSE, $R^2$, and Adjusted $R^2$ for regression problems.
- Derive optimal classification thresholds using expected cost matrices and $F_\beta$ curves.
- Spot and fix cross-validation pitfalls (temporal leakage, group leakage, nested tuning bias, preprocessing contamination).
- Design and analyze online A/B tests (null/alternative hypotheses, power/sample size, $p$-values, peeking, SRM, novelty effects).

## Prerequisites
- [`00-foundations/`](../00-foundations/README.md) — Splits, cross-validation, and data leakage.
- [`01-data-and-features/`](../01-data-and-features/README.md) — Imbalanced data handling.

## Next Module
- [`05-optimisation/`](../05-optimisation/README.md) — Loss functions, gradient descent variants, learning rate schedules, and L1/L2 regularisation.
