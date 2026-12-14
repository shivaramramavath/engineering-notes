# 09 — Imbalanced Data

> Handle skewed class distributions using class_weight="balanced", PR-AUC, threshold tuning, and fold-safe resampling—without falling into the accuracy trap.

| Metadata | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [02 — Splitting Strategies](./02-splitting-strategies.md), [08 — Feature Selection](./08-feature-selection.md) |
| **Time to Read** | 14 minutes |
| **Status** | Complete (`imbalanced-learn 0.14.2` marked unverified locally) |
| **Version Baseline** | Python `3.14.0`, scikit-learn `1.9.1` |

---

## Table of Contents
1. [What & Why](#1-what--why)
2. [Core Concepts](#2-core-concepts)
3. [How It Works Internally](#3-how-it-works-internally)
4. [Interfaces & Abstractions](#4-interfaces--abstractions)
5. [Minimal Verified Example](#5-minimal-verified-example)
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
- **Definition:** Class imbalance occurs when one class (e.g., fraud, rare disease, churn) makes up a small fraction (e.g., 0.1%–5%) of the dataset.
- **Problem Statement:** A naive classifier predicting `"negative"` for every row achieves 99.5% accuracy on 0.5% fraud data while catching zero fraud. Standard loss functions also under-weight rare classes, pushing predicted probabilities below the default `0.5` decision threshold.
- **Real-World Relevance:** Fraud detection, medical screening, anomaly alerting, and ad-click prediction are all inherently imbalanced.

---

## 2. Core Concepts
- **Key Terms & Invariants:**
  - **Metrics First:** Replace Accuracy with **PR-AUC** (Precision-Recall AUC), **F1**, **Recall@k**, or **Matthews Correlation Coefficient (MCC)**.
  - **`class_weight="balanced"` (scikit-learn verified):** Reweights sample loss inversely proportional to class frequency: $w_c = \frac{N}{K \cdot N_c}$. Supported natively by `LogisticRegression`, `SVC`, `DecisionTreeClassifier`, `RandomForestClassifier`, and `scale_pos_weight` in XGBoost/LightGBM.
  - **Threshold Tuning:** Keep the model trained on true priors (preserving calibrated probabilities) and tune the decision threshold $\tau$ on validation data using `select_threshold_for_f1()` (`ml_toolkit/postprocess.py`).
  - **Resampling (SMOTE / ADASYN / Undersampling):** Synthesizes minority points (`SMOTE`) or subsamples majority points. *Note: `imbalanced-learn 0.14.2` is not installed in the local scratch environment, so `imblearn` live execution is unverified (not installed in local scratch env).*

---

## 3. How It Works Internally
If you use oversampling (like SMOTE), it **must** run *only* on the training fold inside CV—never on the full dataset before splitting, or synthetic neighbors of validation points will leak into training!

```mermaid
flowchart LR
    A[Imbalanced Train Fold] --> B{Choose Strategy}
    B -->|Loss Reweighting| C["get_model(..., class_weight='balanced')"]
    B -->|Calibrated Probabilities| D[Train on True Priors + Tune Threshold on Val]
    B -->|Resampling| E["Resample Train Fold Only (never Val/Test)"]
```

---

## 4. Interfaces & Abstractions
- `get_model("logistic_regression", class_weight="balanced")` passes `class_weight="balanced"` directly to the verified scikit-learn `1.9.1` estimator.
- Post-fit threshold optimization lives in `ml_toolkit/postprocess.py` (`select_threshold_for_f1`, `calibrate_classifier`).

---

## 5. Minimal Verified Example
> **Setup:** Uses `get_model` from `ml_toolkit/model_zoo.py` with scikit-learn `1.9.1` `class_weight="balanced"`.

```python
from ml_toolkit import get_model

clf = get_model("logistic_regression", class_weight="balanced")
print(clf.get_params()["class_weight"])
```

**Observed Output (verified in scikit-learn `1.9.1`):**
```text
balanced
```

*(Note: `imbalanced-learn 0.14.2` SMOTE/ADASYN execution is unverified (not installed in local scratch env).)*

---

## 6. Edge Cases & Pitfalls

| Pitfall / Mistake | Why It Happens | Symptom / Failure | Fix |
| :--- | :--- | :--- | :--- |
| Running SMOTE before `split_train_val_test` or CV | Resampling full `X, y` | Synthetic minority points derived from test rows appear in train (huge leakage!) | Use `imblearn.pipeline.Pipeline` inside CV, or prefer `class_weight="balanced"` |
| Using `class_weight="balanced"` AND expecting calibrated probabilities | Reweighting shifts predicted log-odds | Predicted probabilities are inflated toward 0.5+ | Calibrate with `calibrate_classifier` (`CalibratedClassifierCV`) or tune threshold on un-reweighted model |
| Evaluating with Accuracy or ROC-AUC alone | ROC-AUC can look high (0.95) even when precision at 80% recall is 2% | False positives overwhelm ops team in production | Track PR-AUC (`average_precision_score`) and Precision@k |
| Stratified split omitted | Random split puts 0 positives in `val_df` | `roc_auc_score` crashes with `Only one class present` | Always pass `stratify=True` in `split_train_val_test` |

---

## 7. Best Practices
- **Order of operations for imbalanced classification:**
  1. Use `StratifiedKFold` / `stratify=True`.
  2. Evaluate with PR-AUC, F1, and confusion matrix at business-relevant thresholds.
  3. Try `class_weight="balanced"` (or `scale_pos_weight = neg / pos` in XGBoost) and threshold tuning (`select_threshold_for_f1`) **before** reaching for SMOTE.
- Remember that `class_weight="balanced"` + threshold tuning achieves similar boundary shifts to random oversampling without duplicating data or inflating training time.

---

## 8. When to Use & Comparison

| Technique | Preserves Calibration? | Leakage Risk? | Best For |
| :--- | :--- | :--- | :--- |
| **Threshold Tuning (`select_threshold_for_f1`)** | **Yes** | Low (fit on val) | When calibrated probabilities and cost-sensitive decisions matter |
| **`class_weight="balanced"`** | No (shifts odds) | None | Fast, zero-dependency baseline for Logistic/SVM/RF/Trees |
| **Random Undersampling** | No | Low (if train-only) | Huge datasets ($N > 10^6$) where majority class is redundant |
| **SMOTE (`imbalanced-learn` — unverified locally)** | No | **High if done before CV** | Tabular low-data regimes; test carefully against `class_weight` |

---

## 9. Production Notes (Caching, Queues & Observability)
- **Caching:** Store the tuned decision threshold $\tau$ alongside the model artifact metadata so serving code never hardcodes `0.5`.
- **Background Work:** Route borderline predictions (e.g., probabilities near $\tau$) to human-review queues in fraud/moderation pipelines.
- **Telemetry:** Monitor positive prediction rate in production; base-rate shift (prior shift) directly invalidates a previously tuned threshold.

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Why can ROC-AUC look deceptively good on highly imbalanced datasets, and why is PR-AUC preferred?</summary>

- **Concise Answer:** ROC-AUC plots TPR vs FPR ($\text{FP} / (\text{FP} + \text{TN})$). When negatives vastly outnumber positives (e.g., 10,000 negatives vs 50 positives), even 500 false positives only raise FPR to `0.05`, keeping ROC-AUC high—while Precision is `50 / 550 = 9%`. PR-AUC plots Precision vs Recall, directly exposing false-positive overload.
- **Go Deeper:** The baseline for a random classifier on ROC-AUC is always `0.5`, whereas the baseline for PR-AUC equals the positive class prevalence $p$ (e.g., `0.005`), making improvements much clearer.
- **Common Trap:** Reporting `ROC-AUC = 0.96` on 0.1% fraud data and assuming the model is production-ready without checking precision at target recall.
</details>

<details>
<summary>2. [Intermediate] Why does SMOTE before cross-validation cause severe data leakage?</summary>

- **Concise Answer:** SMOTE generates synthetic minority samples by interpolating between nearest minority neighbors. If applied before CV, a synthetic point in the training fold can be interpolated from a real minority sample that lands in the validation fold—meaning the model trains on a near-copy of a validation point.
- **Go Deeper:** Always wrap SMOTE inside `imblearn.pipeline.Pipeline` (never `sklearn.pipeline.Pipeline` directly, which doesn't resample `y`) so resampling happens strictly inside each training fold.
- **Common Trap:** Checking CV accuracy after global SMOTE and seeing F1 jump from 0.40 to 0.92, only to see it drop back to 0.38 on an untouched test set.
</details>

---

## 11. Practice Exercises

<details>
<summary>Exercise 1: Compute scale_pos_weight / class_weight ratio</summary>

- **Task:** A binary dataset has 9,500 negatives (`y=0`) and 500 positives (`y=1`). What weights does `class_weight="balanced"` assign, and what is `scale_pos_weight` for XGBoost?
- **Solution:**
```text
class_weight="balanced": w_c = N / (K * N_c)
  w_0 = 10000 / (2 * 9500) = 0.5263
  w_1 = 10000 / (2 * 500)  = 10.0
scale_pos_weight (XGBoost) = N_neg / N_pos = 9500 / 500 = 19.0 (ratio w_1 / w_0 = 10.0 / 0.5263 = 19.0).
```
</details>

---

## 12. Summary & Cheat Sheet
- Never use Accuracy on imbalanced data; use **PR-AUC**, **F1**, or **MCC**.
- Start with `stratify=True`, `class_weight="balanced"`, and `select_threshold_for_f1()`.
- Never resample (`SMOTE`) before splitting/CV (`imbalanced-learn 0.14.2` unverified locally).

---

## 13. Further Reading
- [scikit-learn Precision-Recall Guide](https://scikit-learn.org/stable/auto_examples/model_selection/plot_precision_recall.html)
- [imbalanced-learn Documentation](https://imbalanced-learn.org/stable/)

---

**Navigation:** [Prev: 08 — Feature Selection](./08-feature-selection.md) | [Module Index](./README.md) | [Next: 10 — Text Preprocessing](./10-text-preprocessing.md)
