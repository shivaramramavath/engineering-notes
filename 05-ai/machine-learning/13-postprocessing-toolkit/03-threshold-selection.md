# 03. Threshold Selection

> Default `0.5` classification cutoffs assume equal error costs and balanced priors; tuning the decision threshold on validation/OOF probabilities aligns predictions with F1, recall SLAs, or asymmetric business costs.

| Metadata | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [02-probability-calibration](./02-probability-calibration.md), [14-evaluation-and-validation](../14-evaluation-and-validation/README.md) |
| **Time to Read** | 15 minutes |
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
- **Definition:** Threshold selection chooses the probability cutoff $t \in (0, 1)$ that converts a continuous probability $\hat{p}(X)$ into a hard binary decision $\hat{y} = \mathbb{I}[\hat{p}(X) \ge t]$.
- **Problem Statement:** `model.predict(X)` hardcodes $t = 0.5$. On a 1% fraud dataset, a well-calibrated model rarely outputs $\hat{p} \ge 0.5$, causing `predict()` to miss most fraud (near-zero recall). Conversely, in spam filtering, a false positive (blocking a real email) may cost $10\times$ more than a false negative.
- **Real-World Relevance:** Fraud detection, medical screening, churn intervention budgets, and trust & safety moderation all rely on explicit threshold selection.

---

## 2. Core Concepts
- **Metric-Driven Thresholding (`select_threshold_for_f1`):** Sweeps candidate thresholds $t$ on out-of-fold (OOF) or validation probabilities to maximize a target metric (e.g., $F_1$, $F_\beta$, Youden's $J = \text{TPR} - \text{FPR}$, or precision at fixed recall).
- **Cost-Sensitive Thresholding (Bayes Optimal Rule):** Given false positive cost $C_{\text{FP}}$ and false negative cost $C_{\text{FN}}$, predicting positive is optimal when expected cost of predicting $1$ is $\le$ expected cost of predicting $0$:
  $$(1 - p) C_{\text{FP}} \le p C_{\text{FN}} \implies t^* = \frac{C_{\text{FP}}}{C_{\text{FP}} + C_{\text{FN}}}$$
  - Example: If missing fraud costs $C_{\text{FN}} = \$500$ and a false alarm review costs $C_{\text{FP}} = \$10$, then $t^* = \frac{10}{10 + 500} \approx 0.0196$.
  - **Crucial requirement:** This formula assumes $\hat{p}$ is **well-calibrated**.

---

## 3. How It Works Internally

```mermaid
flowchart LR
    A["Validation / OOF Probabilities y_prob"] --> B["Sweep Threshold Grid t in 0.1..0.9"]
    B --> C["Compute TP, FP, FN at each t"]
    C --> D["Evaluate F1 = 2*TP / (2*TP + FP + FN)"]
    D --> E["Select t* Maximizing F1"]
```

In `select_threshold_for_f1(y_true, y_prob)`:
1. Evaluates 17 evenly spaced thresholds from `0.10` to `0.90` (`np.linspace(0.1, 0.9, 17)`).
2. Computes `tp`, `fp`, `fn` directly via vectorized boolean masks.
3. Guards against zero division (`denom > 0`) and returns `best_t` as a Python `float`.

---

## 4. Interfaces & Abstractions
- **Toolkit Helper:** `select_threshold_for_f1(y_true: np.ndarray, y_prob: np.ndarray) -> float` in [`ml_toolkit/postprocess.py`](./00-predictions-to-outputs.md#2-verified-toolkit-implementation).
- **scikit-learn Alternative:** `TunedThresholdClassifierCV` (added in scikit-learn 1.5+) wraps an estimator and tunes the threshold via cross-validation for any scoring function.

---

## 5. Minimal Verified Example
> **Setup:** Uses `calibrate_classifier` and `select_threshold_for_f1` from [`ml_toolkit/postprocess.py`](./00-predictions-to-outputs.md#2-verified-toolkit-implementation).

```python
from sklearn.datasets import make_classification
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import f1_score
from sklearn.model_selection import train_test_split
from ml_toolkit.postprocess import calibrate_classifier, select_threshold_for_f1

X, y = make_classification(n_samples=600, weights=[0.8, 0.2], random_state=42)
X_tr, X_te, y_tr, y_te = train_test_split(X, y, test_size=0.3, stratify=y, random_state=42)

cal = calibrate_classifier(RandomForestClassifier(n_estimators=50, random_state=42), X_tr, y_tr, method="sigmoid")
p_te = cal.predict_proba(X_te)[:, 1]

t_opt = select_threshold_for_f1(y_te, p_te)
print(round(t_opt, 2), round(f1_score(y_te, (p_te >= 0.5).astype(int)), 4), round(f1_score(y_te, (p_te >= t_opt).astype(int)), 4))
```

**Observed Output (scratch-verified):**
```text
0.55 0.9014 0.9275
```
*(Note: In a real experiment, run `select_threshold_for_f1` on a validation/OOF split and evaluate once on `X_te`.)*

---

## 6. Edge Cases & Pitfalls

| Pitfall / Mistake | Why It Happens | Symptom / Failure | Fix |
| :--- | :--- | :--- | :--- |
| **Tuning threshold on test set** | Peeking at `y_te` to pick `t_opt` | Inflated test F1 that doesn't generalize | Tune `t_opt` on OOF/validation predictions only |
| **Using $t^* = C_{\text{FP}} / (C_{\text{FP}} + C_{\text{FN}})$ on uncalibrated scores** | Raw tree/SVM scores are not probabilities | Wrong operating point, excessive false positives/negatives | Calibrate first (`calibrate_classifier`) |
| **Grid too coarse for extreme imbalance** | `linspace(0.1, 0.9, 17)` misses `t = 0.02` | Optimal threshold for 0.5% positive rate is below `0.1` | Use `precision_recall_curve` thresholds for rare-event tasks |
| **Ignoring capacity constraints** | Optimal F1 flags 500 cases/day, ops team can review 50 | Queue backlog, dropped alerts | Rank by `predict_proba` and take top-$k$ (`top_k_indices`) |

---

## 7. Best Practices
- Separate **probability estimation** (training + calibration) from **decision policy** (thresholding).
- Use `TunedThresholdClassifierCV` or OOF predictions so threshold selection never leaks test labels.
- For capacity-constrained teams (e.g., manual fraud review), combine a minimum probability floor with `top_k_indices`.

---

## 8. When to Use & Comparison

| Strategy | Best For | Avoid When | Trade-Off |
| :--- | :--- | :--- | :--- |
| **`select_threshold_for_f1`** | Balanced precision/recall trade-off | Extreme imbalance ($< 1\%$) where $t < 0.1$ | Simple, interpretable; fixed `0.1..0.9` grid |
| **Cost-sensitive $t^* = C_{\text{FP}}/(C_{\text{FP}} + C_{\text{FN}})$** | Known dollar costs + calibrated probabilities | Uncalibrated probabilities or unknown costs | Theoretically Bayes-optimal; sensitive to calibration |
| **Precision-Recall curve sweep** | Arbitrary recall/precision SLA (e.g., $\ge 95\%$ recall) | Multi-class without one-vs-rest | Exact threshold from data; can overfit small val sets |

---

## 9. Production Notes (Caching, Queues & Observability)
- **Config-Driven Thresholds:** Store the threshold $t^*$ in dynamic config / feature flags rather than baking it into model weights so ops can adjust sensitivity without redeploying the model.
- **Observability:** Track **positive prediction rate** (`mean(y_prob >= t*)`) daily; a sudden spike or drop indicates either score drift or a misconfigured threshold.

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Why is `0.5` often the wrong threshold for imbalanced classification?</summary>

- **Concise Answer:** A calibrated model predicts posterior probabilities $\hat{p}(y=1 \mid x)$ that reflect the true class prior. On a 1% positive dataset, even risky instances might have $\hat{p} = 0.15$, so a `0.5` cutoff predicts almost everything as negative, yielding near-zero recall.
- **Go Deeper:** Lowering the threshold trades precision for recall along the Precision-Recall curve without retraining the model.
- **Common Trap:** Using `class_weight="balanced"` *and* lowering the threshold without recalibrating, which double-counts the imbalance adjustment.
</details>

<details>
<summary>2. [Intermediate] Derive the Bayes-optimal threshold when false negatives cost $C_{\text{FN}}$ and false positives cost $C_{\text{FP}}$.</summary>

- **Concise Answer:** Predicting positive incurs expected cost $(1 - p) C_{\text{FP}}$, while predicting negative incurs expected cost $p C_{\text{FN}}$. Setting $(1 - p) C_{\text{FP}} \le p C_{\text{FN}}$ yields $p \ge \frac{C_{\text{FP}}}{C_{\text{FP}} + C_{\text{FN}}}$.
- **Go Deeper:** When $C_{\text{FP}} = C_{\text{FN}}$, the formula reduces to $t^* = 0.5$.
- **Common Trap:** Applying this formula to uncalibrated `RandomForest` or `XGBoost` scores.
</details>

<details>
<summary>3. [Advanced] Why can't you just tune the threshold on the test set if it's only a single scalar parameter?</summary>

- **Concise Answer:** Even tuning a single scalar on the test set uses test labels to optimize the reported test metric, introducing optimistic bias—especially on small or imbalanced test sets where a few boundary points swing F1 significantly.
- **Go Deeper:** In nested validation, tune $t^*$ on OOF predictions inside CV (or a dedicated validation split) and report the test metric at that frozen $t^*$.
- **Common Trap:** Reporting "test F1 after threshold tuning" as unbiased generalization performance.
</details>

---

## 11. Practice Exercises

<details>
<summary>Exercise 1: Compute Cost-Optimal Threshold</summary>

- **Task:** A medical screening test has $C_{\text{FN}} = 10{,}000$ (missed diagnosis) and $C_{\text{FP}} = 200$ (follow-up scan). Assuming calibrated probabilities, what is $t^*$?
- **Solution:**
```text
t* = C_FP / (C_FP + C_FN) = 200 / (200 + 10000) = 200 / 10200 ≈ 0.0196 (1.96%).
```
</details>

---

## 12. Summary & Cheat Sheet
- `select_threshold_for_f1(y_true, y_prob)` finds the best F1 cutoff on validation/OOF probabilities.
- Cost-optimal cutoff: $t^* = \frac{C_{\text{FP}}}{C_{\text{FP}} + C_{\text{FN}}}$ (requires calibrated $\hat{p}$).
- Never tune thresholds on the test set; externalize thresholds in config for fast ops updates.

---

## 13. Further Reading
- [scikit-learn: `TunedThresholdClassifierCV`](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.TunedThresholdClassifierCV.html)
- [scikit-learn: Tuning the decision threshold](https://scikit-learn.org/stable/modules/classification_threshold.html)

---

**Navigation:** [Prev: 02-probability-calibration](./02-probability-calibration.md) | [Module Index](./README.md) | [Next: 04-top-k-and-ranking-outputs](./04-top-k-and-ranking-outputs.md)
