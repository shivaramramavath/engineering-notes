# Evaluation Concepts

> Metrics translate model predictions into a single decision score; choosing the wrong metric (like accuracy on 99:1 fraud or R² on non-linear time trends) hides catastrophic model failures.

| Metadata | Value |
| :--- | :--- |
| **Level** | Beginner |
| **Prerequisites** | [04 Probability & Statistics Refresher](./04-probability-and-statistics-refresher.md) |
| **Time to Read** | 15 minutes |
| **Status** | Complete |
| **Version Baseline** | Theory-only (track-wide) |

---

## Table of Contents
1. [What & Why](#1-what--why)
2. [Core Concepts](#2-core-concepts)
3. [How It Works Internally](#3-how-it-works-internally)
4. [Interfaces & Abstractions](#4-interfaces--abstractions)
5. [Minimal Worked Numeric Example](#5-minimal-worked-numeric-example)
6. [Edge Cases & Pitfalls](#6-edge-cases--pitfalls)
7. [Best Practices](#7-best-practices)
8. [When to Use & Comparison](#8-when-to-use--comparison)
9. [Production Notes (Caching, Queues & Observability)](#9-production-notes-caching-queues--observability)
10. [Interview Questions](#10-interview-questions)
11. [Practice Exercises](#11-practice-exercises)
12. [Summary & Cheat Sheet](#12-summary--cheat-sheet)
13. [Further Reading](#13-further-reading)

---

## 1. What & Why
- **Definition:** Evaluation metrics quantify predictive quality on held-out data across **thresholded classification** (Precision, Recall, F1), **ranking/probability** (ROC-AUC, PR-AUC, LogLoss, Brier), **regression** (MAE, RMSE, R², MAPE), and **clustering** (Silhouette).
- **Problem Statement:** Every metric has blind spots: Accuracy ignores class imbalance; ROC-AUC can look deceptively high (`0.95`) when negatives outnumber positives `100:1`; R² rises artificially as you add junk features.
- **Real-World Relevance:** In `ml_toolkit.evaluate`, every task type computes a balanced suite of metrics rather than a single number so blind spots are caught immediately.

---

## 2. Core Concepts
- **Confusion Matrix (Thresholded Binary Classification):**
  - **TP:** True Positive; **FP:** False Positive (False Alarm); **TN:** True Negative; **FN:** False Negative (Miss).
  - **Precision:** `TP / (TP + FP)` — *"Of predicted positives, how many are truly positive?"*
  - **Recall (TPR / Sensitivity):** `TP / (TP + FN)` — *"Of actual positives, how many did we catch?"*
  - **F1 Score:** Harmonic mean `2 * P * R / (P + R)` — punishes extreme imbalance between P and R.
- **Threshold-Free Ranking & Calibration Metrics:**
  - **ROC-AUC:** Area under TPR vs. FPR (`FP / (FP + TN)`). Probability a random positive ranks above a random negative.
  - **PR-AUC (Average Precision):** Area under Precision vs. Recall. Far more informative under severe class imbalance because Precision depends on FP relative to TP, not TN.
  - **LogLoss / Brier Score:** Measure probability calibration, not just rank order.
- **Regression Metrics:**
  - **MAE:** `mean(|y - y_hat|)` — same unit as `y`, outlier-robust.
  - **RMSE:** `sqrt(mean((y - y_hat)²))` — same unit as `y`, penalises large errors heavily.
  - **R²:** `1 - SS_res / SS_tot` — fraction of variance explained relative to predicting `mean(y)` (`R² < 0` means worse than predicting the mean!).

---

## 3. How It Works Internally

```mermaid
flowchart LR
    A[Task Type?] -->|Classification| B{Imbalanced or Calibrated?}
    B -->|Balanced| C[Accuracy + F1 + ROC-AUC]
    B -->|Imbalanced| D[PR-AUC + Recall at Precision + LogLoss]
    A -->|Regression| E[RMSE + MAE + R2 + Residual Plot]
```

1. **Threshold Dependency:** Precision, Recall, F1, and Accuracy all depend on the decision threshold (default `0.5`); ROC-AUC and PR-AUC sweep all thresholds; LogLoss evaluates raw probabilities directly.
2. **Macro vs. Micro vs. Weighted F1:** **Macro F1** averages F1 equally across classes (treats rare classes equally); **Micro F1** pools all TP/FP/FN globally (equals Accuracy in single-label multiclass).

---

## 4. Interfaces & Abstractions
- **Theory Companion:** [`../../../07-cs-fundamentals/machine-learning-core/04-evaluation/README.md`](../../../07-cs-fundamentals/machine-learning-core/04-evaluation/README.md)
- **Applied Toolkit:** [`../14-evaluation-toolkit/README.md`](../14-evaluation-toolkit/README.md) and [`../13-postprocessing-toolkit/README.md`](../13-postprocessing-toolkit/README.md) (`select_threshold_for_f1`, `calibrate_classifier`).

---

## 5. Minimal Worked Numeric Example
**Confusion Matrix on 1,000 Transactions (50 Fraud, 950 Legit):**
Suppose a model flags 60 transactions: `TP = 40`, `FP = 20`, `FN = 10`, `TN = 930`.

| Metric | Formula | Calculation | Value |
| :--- | :--- | :--- | :---: |
| **Accuracy** | `(TP + TN) / Total` | `(40 + 930) / 1000` | `0.970` (97.0%) |
| **Precision** | `TP / (TP + FP)` | `40 / (40 + 20)` | `0.667` (66.7%) |
| **Recall** | `TP / (TP + FN)` | `40 / (40 + 10)` | `0.800` (80.0%) |
| **F1 Score** | `2 * P * R / (P + R)` | `2 * 0.667 * 0.800 / (0.667 + 0.800)` | `0.727` (72.7%) |
| **FPR** | `FP / (FP + TN)` | `20 / (20 + 930)` | `0.021` (2.1%) |

Compare with a **useless all-zero dummy model**: Accuracy = `950 / 1000 = 0.950` (95%!), yet Recall = `0.000` and F1 = `0.000`.

---

## 6. Edge Cases & Pitfalls

| Pitfall / Mistake | Why It Happens | Symptom / Failure | Fix |
| :--- | :--- | :--- | :--- |
| Using ROC-AUC alone on 1000:1 rare events | FPR denominator (`TN`) is huge | `0.98` ROC-AUC with terrible `10%` precision | Track **PR-AUC** and Precision@K |
| Using `0.5` threshold on imbalanced / cost-asymmetric tasks | Default `.predict()` behaviour | Missed critical positives or alert fatigue | Tune threshold on validation set (`13-postprocessing-toolkit/`) |
| Using MAPE when `y` can be `0` or near `0` | Division by `|y|` | `Inf` or astronomical percentage errors | Use MAE, RMSE, or sMAPE / WAPE |
| Comparing R² across different target scales/subsets | `SS_tot` changes with subset variance | Higher R² on wider-range data even with worse RMSE | Compare RMSE/MAE on the exact same test split |

---

## 7. Best Practices
- Always evaluate **multiple complementary metrics** (e.g., `PR-AUC` + `LogLoss` + `F1@tuned_threshold` for classification; `RMSE` + `MAE` + `R²` for regression).
- Inspect **residual plots** (predicted vs. actual, residuals vs. predicted) to spot heteroscedasticity or systematic bias.
- Keep threshold tuning strictly on the validation/CV out-of-fold predictions, never the test set.

---

## 8. When to Use & Comparison

| Metric | Best For | Avoid When | Trade-Off |
| :--- | :--- | :--- | :--- |
| **ROC-AUC** | Balanced ranking across thresholds | Extreme class imbalance (`< 1%` positives) | Invariant to base rate; hides high FP counts |
| **PR-AUC** | Rare-event detection (fraud, outage, disease) | Need to compare across datasets with different base rates | Base-rate sensitive; focuses on positive class |
| **LogLoss** | Calibrated probability estimation | Only top-K rank matters | Heavily penalises confident wrong predictions |
| **RMSE vs. MAE** | RMSE: large errors costly; MAE: outlier-heavy targets | Comparing across differently scaled targets | RMSE sensitive to outliers; MAE ignores tail severity |

---

## 9. Production Notes (Caching, Queues & Observability)
- **Caching:** Store thresholded operating points and calibration curves alongside model artifacts.
- **Background Work:** Compute offline slice metrics (by region, device, cohort) in batch evaluation pipelines.
- **Telemetry:** Track online precision/recall as delayed ground-truth labels arrive, plus score distribution drift.

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Why is F1 the harmonic mean of Precision and Recall instead of the arithmetic mean?</summary>

- **Concise Answer:** The arithmetic mean rewards extreme imbalance (e.g., `Precision = 1.0, Recall = 0.02` gives arithmetic mean `0.51`), whereas the harmonic mean (`2*P*R/(P+R) = 0.039`) stays low unless *both* Precision and Recall are high.
- **Go Deeper:** Generalised `F_beta` weights Recall `beta` times as important as Precision (`F_2` favours Recall; `F_0.5` favours Precision).
- **Common Trap:** Reporting micro-F1 on imbalanced multiclass data without checking macro-F1 (rare classes vanish in micro-F1).
</details>

<details>
<summary>2. [Intermediate] When can a model have `ROC-AUC = 0.95` and still be unusable in production?</summary>

- **Concise Answer:** On a 1,000:1 imbalanced dataset (e.g., 100 positives, 100,000 negatives), a `5%` FPR yields `5,000` false alarms for `95` true positives—giving `Precision = 95 / 5,095 = 1.86%` despite `ROC-AUC = 0.95`.
- **Go Deeper:** PR-AUC exposes this immediately because Precision directly compares `TP` against `FP`.
- **Common Trap:** Celebrating `ROC-AUC > 0.90` on rare-event problems without checking the Precision-Recall curve.
</details>

<details>
<summary>3. [Intermediate] Can `R²` ever be negative on a test set?</summary>

- **Concise Answer:** Yes—`R² = 1 - SS_res / SS_tot` becomes negative whenever the model's squared errors exceed the variance of `y` around its mean (meaning predicting the constant test mean would have been better).
- **Go Deeper:** On OLS training data with an intercept, `R²` is bounded in `[0, 1]`, but on a held-out test set (or with regularised/non-linear models) there is no lower bound.
- **Common Trap:** Assuming `R²` is literally the square of a correlation coefficient and therefore always `>= 0`.
</details>

---

## 11. Practice Exercises

<details>
<summary>Exercise 1: Compute Macro-F1 vs. Micro-F1</summary>

- **Task:** A 2-class imbalanced test set has Class A (90 rows: `TP=85, FP=5, FN=5`) and Class B (10 rows: `TP=2, FP=5, FN=8`). Notice `F1_A = 85 / (85 + 5) = 0.944` and `F1_B = 2*2 / (2*2 + 5 + 8) = 4/17 = 0.235`. What is Macro-F1 vs. Overall Accuracy?
- **Solution:** `Macro-F1 = (0.944 + 0.235) / 2 = 0.590`. `Overall Accuracy = (85 + 2) / 100 = 0.870`. Macro-F1 immediately exposes the failure on minority Class B.
</details>

---

## 12. Summary & Cheat Sheet
- **Precision** = `TP / (TP + FP)`; **Recall** = `TP / (TP + FN)`; **F1** = harmonic mean.
- **ROC-AUC** for balanced ranking; **PR-AUC** for rare-event detection; **LogLoss** for calibration.
- **RMSE** penalises large errors; **MAE** resists outliers; **R² < 0** means worse than the mean.

---

## 13. Further Reading
- [CS Fundamentals: Evaluation Metrics](../../../07-cs-fundamentals/machine-learning-core/04-evaluation/README.md)
- [scikit-learn: Metrics and Scoring](https://scikit-learn.org/stable/modules/model_evaluation.html)

---

**Navigation:** [Prev: 05 Linear Algebra & Calculus Refresher](./05-linear-algebra-and-calculus-refresher.md) | [Module Index](./README.md) | [Next: 07 Data Leakage](./07-data-leakage.md)
