# Evaluation Pitfalls (Imbalance, Averaging, AUC & CV Leakage)

> Catch the four silent evaluation bugs—accuracy illusion, wrong F1 averaging, ROC-AUC optimism on rare positives, and preprocessing leakage in CV—before they ship broken models.

| Metadata | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [`00-metrics-by-task.md`](./00-metrics-by-task.md), [`02-cross-validation-recipes.md`](./02-cross-validation-recipes.md) |
| **Time to Read** | 12 minutes |
| **Status** | Complete (scratch-verified) |
| **Version Baseline** | Python 3.14.0, scikit-learn 1.9.1, NumPy 2.4.6 |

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
- **Definition:** Evaluation pitfalls are metric or splitting mistakes that make a useless or overfit model look strong offline while failing in production.
- **Problem Statement:** On a 95/5 imbalanced fraud dataset, a classifier can score `0.94` accuracy, `0.94` micro-F1, `0.92` weighted-F1, and `0.83` ROC-AUC while having a mediocre `0.34` PR-AUC and `0.53` macro-F1. Worse, fitting a feature selector or scaler before CV can turn pure random noise into `0.79` CV accuracy.
- **Real-World Relevance:** These four pitfalls account for the majority of "worked in notebook, failed in production" incidents in tabular ML.

---

## 2. Core Concepts
- **1. Accuracy on Imbalanced Data:**
  - When positives are 5% (or 0.1%), predicting `0` for every row gives 95% (or 99.9%) accuracy. Accuracy weights every sample equally, so the majority class dominates.
- **2. Macro vs Micro vs Weighted Averaging:**
  - `micro`: pools all TP, FP, FN globally across classes—for single-label classification, `f1_micro == precision_micro == recall_micro == accuracy`.
  - `weighted`: averages per-class F1 weighted by class support $n_c / N$—still dominated by the majority class.
  - `macro`: unweighted mean across classes $\frac{1}{C} \sum_{c=1}^C F_{1,c}$—treats rare classes equally and exposes minority-class failure immediately (`evaluate_classification` uses `macro`).
- **3. ROC-AUC vs PR-AUC:**
  - **ROC-AUC** plots TPR vs $\text{FPR} = \frac{\text{FP}}{\text{FP} + \text{TN}}$. Because $\text{TN}$ is huge on imbalanced data, thousands of false positives barely budge FPR, keeping ROC-AUC artificially high.
  - **PR-AUC (`average_precision_score`)** plots Precision ($\frac{\text{TP}}{\text{TP} + \text{FP}}$) vs Recall ($\frac{\text{TP}}{\text{TP} + \text{FN}}$). Neither axis uses $\text{TN}$, so false positives immediately crush Precision.
- **4. Leakage in Cross-Validation:**
  - Fitting `StandardScaler`, `SimpleImputer`, `SelectKBest`, or `SMOTE` on the full dataset *before* calling `cross_validate` leaks validation-fold targets/distributions into training folds.

---

## 3. How It Works Internally
Wrapping preprocessing inside `sklearn.pipeline.Pipeline` guarantees that `fit_transform()` runs strictly on `X_train_fold` and `transform()` runs on `X_val_fold` inside every CV split.

```mermaid
flowchart LR
    A[Full X, y] -->|WRONG: fit SelectKBest before CV| B[Leaked X_sel -> CV Acc 0.79 on Pure Noise]
    A -->|RIGHT: Pipeline inside CV| C[Fold Train: fit_transform -> Fold Val: transform]
    C --> D[Honest CV Acc ~ 0.55 Chance]
```

---

## 4. Interfaces & Abstractions
- `evaluate_classification` in [`00-metrics-by-task.md`](./00-metrics-by-task.md) defaults to `macro` averaging and logs both `roc_auc` and `pr_auc` for binary tasks.
- `run_cv_evaluation` in [`02-cross-validation-recipes.md`](./02-cross-validation-recipes.md) should always receive a `Pipeline` (or `ml_toolkit/pipeline.py` wrapper) when any data-dependent preprocessing is used.

---

## 5. Minimal Verified Example
> **Setup:** Demonstrates (1) metric divergence on a 95/5 imbalanced dataset, and (2) how leaking `SelectKBest` before 5-fold CV inflates accuracy on pure Gaussian noise (`100` rows, `5000` random features).

```python
import numpy as np
from sklearn.datasets import make_classification
from sklearn.feature_selection import SelectKBest, f_classif
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import accuracy_score, average_precision_score, f1_score, roc_auc_score
from sklearn.model_selection import cross_val_score, train_test_split
from sklearn.pipeline import make_pipeline

# 1. Imbalanced 95/5 dataset
Xi, yi = make_classification(n_samples=1000, n_features=20, weights=[0.95, 0.05], random_state=42)
Xi_tr, Xi_te, yi_tr, yi_te = train_test_split(Xi, yi, test_size=0.3, stratify=yi, random_state=42)
clf = LogisticRegression(random_state=42).fit(Xi_tr, yi_tr)
yp, ypr = clf.predict(Xi_te), clf.predict_proba(Xi_te)[:, 1]
print(
    f"IMBAL: acc={accuracy_score(yi_te, yp):.4f}, "
    f"f1_micro={f1_score(yi_te, yp, average='micro'):.4f}, "
    f"f1_macro={f1_score(yi_te, yp, average='macro'):.4f}, "
    f"f1_weighted={f1_score(yi_te, yp, average='weighted'):.4f}, "
    f"roc_auc={roc_auc_score(yi_te, ypr):.4f}, "
    f"pr_auc={average_precision_score(yi_te, ypr):.4f}"
)

# 2. CV leakage on pure random noise (y has zero true relationship to X)
rng = np.random.default_rng(0)
Xn = rng.normal(size=(100, 5000))
yn = rng.integers(0, 2, size=100)
X_leaked = SelectKBest(f_classif, k=10).fit_transform(Xn, yn)
leaked_acc = cross_val_score(LogisticRegression(), X_leaked, yn, cv=5).mean()
clean_acc = cross_val_score(make_pipeline(SelectKBest(f_classif, k=10), LogisticRegression()), Xn, yn, cv=5).mean()
print(f"LEAKAGE: leaked_cv_acc={leaked_acc:.4f}, clean_cv_acc={clean_acc:.4f}")
```

**Observed Output (scratch-verified):**
```text
IMBAL: acc=0.9400, f1_micro=0.9400, f1_macro=0.5345, f1_weighted=0.9226, roc_auc=0.8336, pr_auc=0.3442
LEAKAGE: leaked_cv_acc=0.7900, clean_cv_acc=0.5500
```

---

## 6. Edge Cases & Pitfalls

| Pitfall / Mistake | Why It Happens | Symptom / Failure | Fix |
| :--- | :--- | :--- | :--- |
| Reporting `f1_micro` or `f1_weighted` on imbalanced data | Majority class support dominates the average | `0.92–0.94` F1 hides poor minority detection (`0.53` macro) | Always inspect `f1_macro` and per-class `classification_report` |
| Using ROC-AUC alone on rare-event detection (e.g., < 2% positives) | Huge TN count keeps FPR tiny even with many false alarms | `roc_auc = 0.83` while precision is low (`pr_auc = 0.34`) | Optimize and report `pr_auc` alongside `roc_auc` |
| Oversampling (`SMOTE`) before CV | Synthetic minority neighbors are shared across train/val folds | Near-100% CV recall that collapses on real test data | Oversample strictly inside each training fold |
| Target encoding / feature selection before `train_test_split` | Validation targets influence feature values/selection | `0.79` CV accuracy on pure noise | Put every supervised/unsupervised transform inside `Pipeline` |

---

## 7. Best Practices
- Use `evaluate_classification` ([`00-metrics-by-task.md`](./00-metrics-by-task.md)) so `f1_macro`, `roc_auc`, `pr_auc`, and `confusion_matrix` are always reported together.
- Put **all** data-dependent steps (imputation, scaling, encoding, feature selection, resampling) inside a `Pipeline` passed to `run_cv_evaluation`.
- Keep one **completely untouched test set** separated before any EDA, feature selection, or hyperparameter tuning.

---

## 8. When to Use & Comparison

| Averaging / Metric | Best For | Avoid When | Trade-Off |
| :--- | :--- | :--- | :--- |
| **`f1_macro`** | Imbalanced classification where every class matters | Tiny rare classes with 1–2 noisy samples | Penalizes minority failure equally with majority |
| **`f1_weighted`** | Reporting overall F1 proportional to class frequency | Rare-class detection (fraud, disease) | Masks poor minority recall |
| **`f1_micro`** | Multilabel classification | Single-label imbalanced classification (`== accuracy`) | Equals accuracy in single-label tasks |
| **`pr_auc`** | Rare positives (< 5–10% prevalence) | Comparing datasets with different positive prevalences | Baseline shifts with prevalence |

---

## 9. Production Notes (Caching, Queues & Observability)
- **Threshold Alignment:** High `pr_auc` only translates to business value after setting a cost-optimal decision threshold (see [`13-postprocessing-toolkit/`](../13-postprocessing-toolkit/README.md)).
- **Leakage Audits:** In production feature stores, enforce point-in-time joins so future aggregates never leak into historical training rows.

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Why is `f1_micro` equal to `accuracy` in single-label multiclass classification?</summary>

- **Concise Answer:** In single-label classification, every misclassified sample produces one False Positive (for the predicted class) and one False Negative (for the true class). Therefore, globally summed $\text{FP} = \text{FN}$, which makes global precision, global recall, `f1_micro`, and `accuracy` mathematically identical.
- **Go Deeper:** `f1_micro` only differs from accuracy in **multilabel** classification, where a single sample can have multiple predicted labels.
- **Common Trap:** Switching from `accuracy` to `f1_micro` thinking it fixes class-imbalance bias.
</details>

<details>
<summary>2. [Intermediate] Why can a model achieve ROC-AUC = 0.85 and PR-AUC = 0.34 on the same test set?</summary>

- **Concise Answer:** On imbalanced data (e.g., 5% positives), negatives outnumber positives 19 to 1. A model can rank most negatives below positives (low FPR $\rightarrow$ high ROC-AUC) while still producing enough false positives to keep precision low ($\text{Precision} = \text{TP} / (\text{TP} + \text{FP}) \rightarrow$ lower PR-AUC).
- **Go Deeper:** Always check the precision-recall curve when false-positive alerts have operational cost (e.g., manual fraud review).
- **Common Trap:** Claiming a model is "production-ready for fraud" based solely on `roc_auc > 0.85`.
</details>

<details>
<summary>3. [Intermediate] How did `SelectKBest` before CV achieve 79% accuracy on pure random noise?</summary>

- **Concise Answer:** With 5,000 random features and 100 samples, by pure chance several features correlate strongly with the random labels `yn`. Selecting those top-10 features using the full dataset leaks information about the validation folds' labels into the feature set, so CV sees artificially predictive features.
- **Go Deeper:** Moving `SelectKBest` inside `make_pipeline(SelectKBest(...), LogisticRegression())` forces feature selection to run only on each training fold's 80 rows, dropping CV accuracy back to chance (`0.55`).
- **Common Trap:** Performing feature selection, PCA, or scaling in a preprocessing script before running `cross_validate`.
</details>

---

## 11. Practice Exercises

<details>
<summary>Exercise 1: Spot the Bug in This Evaluation Snippet</summary>

- **Task:** Find the two evaluation pitfalls in:
  `X_scaled = StandardScaler().fit_transform(X); scores = cross_val_score(LogisticRegression(), X_scaled, y, cv=5, scoring="f1_weighted")` on a 98/2 imbalanced dataset.
- **Solution:**
```text
1. Preprocessing leakage: StandardScaler().fit_transform(X) was fit on the entire dataset before CV. Fix: pass make_pipeline(StandardScaler(), LogisticRegression()) to cross_val_score.
2. Misleading metric: scoring="f1_weighted" on 98/2 imbalanced data will be ~0.97 even if minority F1 is 0. Fix: use scoring="f1_macro" or "average_precision" (PR-AUC) with StratifiedKFold.
```
</details>

---

## 12. Summary & Cheat Sheet
- Never trust `accuracy`, `f1_micro`, or `f1_weighted` alone on imbalanced data—check `f1_macro` and `confusion_matrix`.
- Use **PR-AUC** (`average_precision_score`) alongside **ROC-AUC** whenever positives are rare.
- Put **every** transform inside a `Pipeline` before running `run_cv_evaluation`.

---

## 13. Further Reading
- [scikit-learn Common Pitfalls and Recommended Practices](https://scikit-learn.org/stable/common_pitfalls.html)

---

**Navigation:** [Prev: Statistical Comparison of Models](./04-statistical-comparison-of-models.md) | [Module Index](./README.md) | [Next: Tuning & Selection](../15-tuning-and-selection/README.md)
