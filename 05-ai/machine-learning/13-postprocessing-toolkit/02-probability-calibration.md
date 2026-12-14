# 02. Probability Calibration

> Many classifiers (Random Forests, SVMs, Naive Bayes, boosted trees) output scores that rank well but are *not* true probabilities; calibration maps raw scores to empirical frequencies.

| Metadata | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [00-predictions-to-outputs](./00-predictions-to-outputs.md), [06-classification-models](../05-classification-models/README.md) |
| **Time to Read** | 18 minutes |
| **Status** | Complete |
| **Version Baseline** | Python `3.14.0`, scikit-learn `1.9.1`, NumPy `2.4.6` |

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
- **Definition:** A classifier is **well-calibrated** if among all instances predicted to have probability $p$, roughly a fraction $p$ actually belong to the positive class: $\mathbb{P}(Y = 1 \mid \hat{p}(X) = p) = p$.
- **Problem Statement:**
  - **SVMs & Boosted Trees** often push scores away from 0 and 1, or have sigmoid-shaped distortion.
  - **Random Forests** average leaf proportions, pulling probabilities away from 0 and 1 (under-confident).
  - **Naive Bayes** assumes feature independence, pushing probabilities toward 0 and 1 (over-confident).
  - **ROC-AUC** only measures *ranking*—a model with 0.95 ROC-AUC can still have terrible probability estimates.
- **Real-World Relevance:** Expected-value calculations ($\text{EV} = p \times \text{payout}$), insurance pricing, medical risk scores, and cost-sensitive thresholding all break if $\hat{p}$ is not a true probability.

---

## 2. Core Concepts
- **Brier Score (`brier_score_loss`):** Mean squared error of probability predictions:
  $$\text{Brier} = \frac{1}{N} \sum_{i=1}^N (\hat{p}_i - y_i)^2$$
  Lower is better (`0.0` is perfect). Brier score decomposes into **reliability** (calibration error), **resolution** (sharpness), and **uncertainty**.
- **Reliability Diagram (Calibration Curve):** Bins predicted probabilities (e.g., $[0, 0.1), [0.1, 0.2), \dots$) and plots mean predicted $\hat{p}$ on the x-axis vs. observed positive fraction on the y-axis. Perfect calibration lies on $y = x$.
- **Platt Scaling (`method="sigmoid"`):** Fits a 1D logistic regression on the base model's raw score $f(x)$:
  $$\hat{p}(x) = \frac{1}{1 + \exp(A f(x) + B)}$$
  Parametric (2 parameters $A, B$), assumes a sigmoidal distortion.
- **Isotonic Regression (`method="isotonic"`):** Fits a non-parametric, piecewise-constant, monotonically non-decreasing step function $m(f(x))$ minimizing $\sum (y_i - m(f(x_i)))^2$. Can fix any monotonic distortion, but needs more data ($N \gtrsim 1000$) to avoid overfitting.

---

## 3. How It Works Internally

```mermaid
flowchart LR
    A["Train Data (X, y)"] -->|"cv=3 splits"| B["Fit Base Estimator on Folds 1,2"]
    B -->|"Predict on Held-Out Fold 3"| C["Out-of-Fold Scores f(X)"]
    C -->|"Fit Sigmoid or Isotonic"| D["Calibrator Mapping f(X) -> p_cal"]
    D --> E["Average Fold Calibrators at Inference"]
```

In `calibrate_classifier(base_estimator, X, y, method="sigmoid")`:
1. `CalibratedClassifierCV(estimator=base_estimator, method=method, cv=3)` splits `(X, y)` into 3 stratified folds.
2. Each fold trains a copy of `base_estimator` on 2 folds and fits the calibrator (`sigmoid` or `isotonic`) on the held-out fold's `predict_proba` or `decision_function` scores—preventing calibration leakage.
3. At inference, `cal.predict_proba(X_test)` averages the calibrated probabilities across the 3 fold calibrators.

---

## 4. Interfaces & Abstractions
- **Toolkit Helper:** `calibrate_classifier(base_estimator, X, y, method="sigmoid") -> CalibratedClassifierCV` in [`ml_toolkit/postprocess.py`](./00-predictions-to-outputs.md#2-verified-toolkit-implementation).
- **Important:** `CalibratedClassifierCV` in `calibrate_classifier` expects an *unfitted* `base_estimator` when `cv=3` (default in toolkit).

---

## 5. Minimal Verified Example
> **Setup:** Uses `calibrate_classifier` from [`ml_toolkit/postprocess.py`](./00-predictions-to-outputs.md#2-verified-toolkit-implementation).

```python
from sklearn.datasets import make_classification
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import brier_score_loss
from sklearn.model_selection import train_test_split
from ml_toolkit.postprocess import calibrate_classifier

X, y = make_classification(n_samples=600, weights=[0.8, 0.2], random_state=42)
X_tr, X_te, y_tr, y_te = train_test_split(X, y, test_size=0.3, stratify=y, random_state=42)

rf = RandomForestClassifier(n_estimators=50, random_state=42).fit(X_tr, y_tr)
p_raw = rf.predict_proba(X_te)[:, 1]

cal_sig = calibrate_classifier(RandomForestClassifier(n_estimators=50, random_state=42), X_tr, y_tr, method="sigmoid")
cal_iso = calibrate_classifier(RandomForestClassifier(n_estimators=50, random_state=42), X_tr, y_tr, method="isotonic")

print(
    round(brier_score_loss(y_te, p_raw), 4),
    round(brier_score_loss(y_te, cal_sig.predict_proba(X_te)[:, 1]), 4),
    round(brier_score_loss(y_te, cal_iso.predict_proba(X_te)[:, 1]), 4),
)
```

**Observed Output (scratch-verified):**
```text
0.0365 0.0313 0.0311
```

---

## 6. Edge Cases & Pitfalls

| Pitfall / Mistake | Why It Happens | Symptom / Failure | Fix |
| :--- | :--- | :--- | :--- |
| **Isotonic regression on small data ($N < 1000$)** | Non-parametric step function has high variance | Staircase jumps, worse test Brier score than Platt | Use `method="sigmoid"` when calibration samples $< 1000$ |
| **Calibrating on training set** | Base model memorizes training rows | Calibrator sees near-0/1 scores, learns wrong mapping | Always use CV (`cv=3`+) or a held-out calibration split |
| **Calibrating after SMOTE / oversampling** | Oversampling shifts the base rate $\mathbb{P}(Y=1)$ | All predicted probabilities are inflated | Calibrate on *unresampled* data reflecting true production priors |
| **Expecting ROC-AUC to jump** | Calibration is a monotonic transform | ROC-AUC stays nearly identical | Measure calibration with **Brier score** or **log-loss**, not AUC |

---

## 7. Best Practices
- Always check `brier_score_loss` and a reliability curve before and after calibration.
- Use `method="sigmoid"` (Platt) as the safe default; switch to `method="isotonic"` only with $N \ge 1000$ calibration samples and non-sigmoidal distortion.
- Remember: Logistic Regression trained with log-loss on well-specified features is already calibrated—don't blindly add a second calibrator without checking Brier score.

---

## 8. When to Use & Comparison

| Method | Best For | Avoid When | Trade-Off |
| :--- | :--- | :--- | :--- |
| **Platt Scaling (`sigmoid`)** | Small calibration sets ($N < 1000$), SVM margins, S-shaped distortion | Strongly asymmetric/non-sigmoidal distortion | Low variance, 2 parameters; parametric bias |
| **Isotonic Regression (`isotonic`)** | Large calibration sets ($N \ge 1000$), arbitrary monotonic distortion | Small data (overfits into step jumps) | Zero parametric bias; high variance on small $N$ |
| **Uncalibrated** | Pure top-$k$ ranking where only ordering matters | Expected value, cost-sensitive thresholds, risk scores | Zero extra compute; probabilities may lie |

---

## 9. Production Notes (Caching, Queues & Observability)
- **Latency:** `CalibratedClassifierCV(cv=3)` runs 3 base estimators per inference call. If latency is tight, either use `FrozenEstimator` (sklearn 1.6+) on a single held-out calibration split or distill into a single model.
- **Observability:** Monitor **Expected Calibration Error (ECE)** and **Brier score** on delayed ground-truth labels; base-rate shifts in production immediately break calibration.

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Why can a classifier have 0.95 ROC-AUC and still be poorly calibrated?</summary>

- **Concise Answer:** ROC-AUC only depends on the *relative ordering* (rank) of positive vs. negative scores. Multiplying or shifting probabilities monotonically preserves ROC-AUC while completely distorting their numerical meaning as frequencies.
- **Go Deeper:** For example, dividing all probabilities by 10 leaves ROC-AUC unchanged, but turns a 60% risk into a 6% risk—ruining expected-value decisions.
- **Common Trap:** Reporting ROC-AUC as evidence that predicted probabilities are trustworthy.
</details>

<details>
<summary>2. [Intermediate] When do you choose Platt scaling (`sigmoid`) vs. Isotonic regression?</summary>

- **Concise Answer:** Use Platt scaling when calibration data is limited ($< 1000$ samples) or when the distortion is roughly sigmoidal. Use Isotonic regression when you have plenty of calibration data ($> 1000$ samples) and the reliability curve has non-sigmoidal kinks.
- **Go Deeper:** Isotonic regression fits a piecewise-constant monotonic step function with $O(N)$ degrees of freedom, making it prone to overfitting small datasets.
- **Common Trap:** Using isotonic regression on 200 validation samples and seeing Brier score degrade on test data.
</details>

<details>
<summary>3. [Advanced] What happens to probability calibration if you train with class weights (`class_weight="balanced"`) or SMOTE?</summary>

- **Concise Answer:** Both techniques artificially inflate the positive class prior seen by the model, shifting all predicted probabilities upward relative to true population frequencies.
- **Go Deeper:** If you resample or reweight during training, you must calibrate on an *unresampled* validation set (or apply prior-odds correction $\text{logit}(p_{\text{true}}) = \text{logit}(p_{\text{bal}}) - \ln(\text{odds}_{\text{bal}} / \text{odds}_{\text{true}})$).
- **Common Trap:** Shipping a `class_weight="balanced"` model's `predict_proba` directly as a probability estimate.
</details>

---

## 11. Practice Exercises

<details>
<summary>Exercise 1: Verify Brier Score vs ROC-AUC Invariance</summary>

- **Task:** Take a calibrated classifier's probabilities `p`, compute `p_scaled = p * 0.5`, and compare `roc_auc_score` and `brier_score_loss` before and after scaling.
- **Solution:**
```text
roc_auc_score(y, p) == roc_auc_score(y, p * 0.5) (identical rank ordering).
brier_score_loss(y, p * 0.5) increases significantly because predicted probabilities no longer match empirical frequencies.
```
</details>

---

## 12. Summary & Cheat Sheet
- **Calibration** aligns $\hat{p}$ with true empirical frequency $\mathbb{P}(Y=1 \mid \hat{p}=p)$.
- **Platt (`sigmoid`)** = 2-parameter logistic fit (small $N$).
- **Isotonic (`isotonic`)** = non-parametric monotonic step function ($N \ge 1000$).
- Evaluate with **Brier score** (`brier_score_loss`) and **reliability diagrams**, never ROC-AUC alone.

---

## 13. Further Reading
- [scikit-learn: Probability Calibration User Guide](https://scikit-learn.org/stable/modules/calibration.html)
- [scikit-learn: `CalibratedClassifierCV`](https://scikit-learn.org/stable/modules/generated/sklearn.calibration.CalibratedClassifierCV.html)

---

**Navigation:** [Prev: 01-inverse-transforms](./01-inverse-transforms.md) | [Module Index](./README.md) | [Next: 03-threshold-selection](./03-threshold-selection.md)
