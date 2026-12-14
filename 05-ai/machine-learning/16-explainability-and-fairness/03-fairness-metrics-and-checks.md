# Fairness Metrics & Subgroup Checks

> Quantitative group fairness definitions (demographic parity, equalized odds, equal opportunity), subgroup auditing, and the calibration-vs.-fairness impossibility theorem.

| Metadata | Value |
| :--- | :--- |
| **Level** | Intermediate–Advanced |
| **Prerequisites** | [Module 14: Evaluation Toolkit](../14-evaluation-toolkit/README.md), [Module 13: Postprocessing Toolkit](../13-postprocessing-toolkit/README.md) |
| **Time to Read** | 16 minutes |
| **Status** | Complete (scratch-verified) |
| **Version Baseline** | Python 3.14.0, NumPy 2.4.6, scikit-learn 1.9.1 |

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
- **Definition:** Algorithmic fairness metrics quantify whether a model's predictions $\hat{Y}$ or error rates (TPR, FPR) or calibration behave equitably across protected demographic subgroups $A \in \{a, b\}$ (e.g., race, gender, age bracket).
- **Problem Statement:** Aggregate accuracy, ROC-AUC, or F1 scores can look strong overall while hiding severe disparities—such as a 2× higher false-positive rate or 30% lower recall—on an underrepresented subgroup.
- **Real-World Relevance:** Lending (ECOA / disparate impact 80% rule), hiring, healthcare triage, and criminal justice require pre-deployment subgroup audits and ongoing parity monitoring.

---

## 2. Core Concepts
- **Key Fairness Criteria (Binary Classification, Protected Attribute $A$):**

| Criterion | Mathematical Condition | Plain-English Meaning |
| :--- | :--- | :--- |
| **Demographic Parity (Statistical Parity)** | $P(\hat{Y}=1 \mid A=a) = P(\hat{Y}=1 \mid A=b)$ | Positive prediction rate is equal across groups (ignores ground truth $Y$) |
| **Equalized Odds** | $P(\hat{Y}=1 \mid Y=y, A=a) = P(\hat{Y}=1 \mid Y=y, A=b)$ for $y \in \{0, 1\}$ | Both **TPR** and **FPR** are equal across groups |
| **Equal Opportunity** | $P(\hat{Y}=1 \mid Y=1, A=a) = P(\hat{Y}=1 \mid Y=1, A=b)$ | **TPR** (recall on positive class) is equal across groups (relaxed equalized odds) |
| **Calibration Within Groups** | $P(Y=1 \mid S=s, A=a) = P(Y=1 \mid S=s, A=b) = s$ | A predicted score $s$ means the same true probability in every group |

- **Mental Model:** Fairness metrics are **mutually incompatible lenses** on a subgroup confusion matrix. You cannot optimize all of them simultaneously—you must choose the criterion that matches the domain's harm model (false positives vs. false negatives vs. representation).

---

## 3. How It Works Internally

### The Calibration-vs.-Fairness Impossibility Theorem (Kleinberg et al., 2016; Chouldechova, 2017)
If two groups $A=a$ and $A=b$ have **different base rates** $P(Y=1 \mid A=a) \ne P(Y=1 \mid A=b)$ and the classifier is **imperfect** (nonzero error):
- It is **mathematically impossible** to simultaneously satisfy:
  1. **Calibration within groups** ($P(Y=1 \mid S=s, A=g) = s$),
  2. **Equal FPR** ($P(\hat{Y}=1 \mid Y=0, A=a) = P(\hat{Y}=1 \mid Y=0, A=b)$), and
  3. **Equal FNR / Equal Opportunity** ($P(\hat{Y}=0 \mid Y=1, A=a) = P(\hat{Y}=0 \mid Y=1, A=b)$).

Similarly, when base rates differ, **Demographic Parity** and **Equalized Odds** cannot both hold for a non-trivial accurate classifier.

```mermaid
flowchart TD
    A["Unequal Base Rates P(Y=1|A=a) != P(Y=1|A=b) & Imperfect Classifier"] --> B{"Pick at most TWO (often only ONE)"}
    B --> C["Calibration Within Groups"]
    B --> D["Equal FPR across groups"]
    B --> E["Equal FNR / TPR (Equal Opportunity)"]
    C -. "Conflicts with D+E" .-> D
    D -. "Conflicts with C+E" .-> E
```

---

## 4. Interfaces & Abstractions
- **Toolkit Boundary:** Use `evaluate_classification(y_true, y_pred, y_prob)` from [`ml_toolkit/evaluate.py`](../14-evaluation-toolkit/00-metrics-by-task.md) sliced per subgroup mask `A == g`, or compute subgroup positive rates, TPR, and FPR directly from confusion matrices.
- **Postprocessing Mitigation:** Group-specific decision thresholds (see [Module 13: Postprocessing Toolkit](../13-postprocessing-toolkit/README.md)) can enforce Equal Opportunity or Demographic Parity after training without retraining the base model.

---

## 5. Minimal Verified Example
> **Setup:** Computes demographic parity (`pos_rate`), equal opportunity (`tpr`), and false-positive rate (`fpr`) across two groups `0` and `1`.

```python
# fairness_audit_example.py
import numpy as np

y_true = np.array([1, 1, 0, 0, 1, 0, 1, 0, 0, 0, 1, 1])
y_pred = np.array([1, 1, 1, 0, 1, 0, 1, 0, 0, 0, 0, 1])
grp = np.array([0, 0, 0, 0, 0, 0, 1, 1, 1, 1, 1, 1])

for g in [0, 1]:
    m = grp == g
    pos_rate = y_pred[m].mean()
    tpr = ((y_pred == 1) & (y_true == 1) & m).sum() / ((y_true == 1) & m).sum()
    fpr = ((y_pred == 1) & (y_true == 0) & m).sum() / ((y_true == 0) & m).sum()
    print(f"group={g}: pos_rate={pos_rate:.3f}, tpr={tpr:.3f}, fpr={fpr:.3f}")
```

**Observed Output (scratch-verified):**
```text
group=0: pos_rate=0.667, tpr=1.000, fpr=0.333
group=1: pos_rate=0.333, tpr=0.667, fpr=0.000
```
Here, `group=1` has half the positive selection rate (`0.333` vs `0.667` — failing the 80% disparate impact rule) and lower TPR (`0.667` vs `1.000` — failing equal opportunity), while `group=0` absorbs all false positives (`0.333` vs `0.000`).

---

## 6. Edge Cases & Pitfalls

| Pitfall / Mistake | Why It Happens | Symptom / Failure | Fix |
| :--- | :--- | :--- | :--- |
| **"Fairness through unawareness" (dropping $A$)** | Correlated proxy features (ZIP code, school, name) reconstruct $A$ | Disparities persist undetected because $A$ isn't logged for auditing | Keep protected attributes strictly for **offline/post-hoc auditing** even if excluded from model features |
| **Tiny subgroup sample sizes** | Rare intersectional slices ($n < 30$) have huge metric variance | Spurious parity alarms or false sense of safety | Report bootstrap confidence intervals or minimum-support thresholds before flagging |
| **Ignoring label bias in $Y$** | Historical labels reflect biased human decisions (e.g., arrests vs. actual offenses) | Equalized odds matches biased historical labels | Audit label provenance; pair equalized odds with demographic parity checks |
| **Single global threshold on uncalibrated scores** | Group score distributions differ | Large TPR/FPR gaps despite equal AUC | Calibrate per group or tune group-aware thresholds where legally permitted |

---

## 7. Best Practices
- **Always slice by subgroup** (and intersectional subgroups where sample size allows) before approving any model for production.
- **Pick your primary fairness metric explicitly** based on domain harm:
  - **Equal Opportunity** when missing positives is the primary harm (e.g., hiring, loan approval, medical screening).
  - **Equalized Odds** when both false positives and false negatives carry severe harm (e.g., fraud blocking, bail/recidivism).
  - **Demographic Parity** when historical labels are untrustworthy or legal mandates require equal selection rates (e.g., 4/5ths / 80% rule).
- Document all measured subgroup gaps and the chosen trade-off in the model's **Model Card** ([04 Model Cards and Documentation](./04-model-cards-and-documentation.md)).

---

## 8. When to Use & Comparison

| Criterion | Best For | Avoid When | Trade-Off |
| :--- | :--- | :--- | :--- |
| **Demographic Parity** | Enforcing equal selection rates / 80% rule; biased labels | Base rates legitimately differ and equal accuracy is required | Forces unequal error rates when base rates differ |
| **Equal Opportunity** | Ensuring qualified individuals in all groups have equal TPR | False positives are equally harmful to users | Ignores FPR disparities |
| **Equalized Odds** | Balancing both TPR and FPR parity | Base rates differ and strict calibration is required | Harder to satisfy simultaneously; lowers overall utility slightly |
| **Calibration Within Groups** | Risk scores consumed by humans or downstream expected-value math | Equal error rates across groups are legally mandated | Incompatible with equalized odds under unequal base rates |

---

## 9. Production Notes (Caching, Queues & Observability)
- **Caching:** Do not cache or expose protected attributes in online inference payloads unless required for authorized postprocessing; keep audit joins in an isolated analytics store.
- **Background Work:** Schedule periodic subgroup fairness audits (daily/weekly) via async batch jobs once ground-truth labels $Y$ arrive.
- **Telemetry:** Track `disparate_impact_ratio` ($\min_g P(\hat{Y}=1|A=g) / \max_g P(\hat{Y}=1|A=g)$), `tpr_gap`, and `fpr_gap` as first-class Grafana/alerting metrics alongside accuracy drift.

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Why does simply removing the protected attribute ("fairness through unawareness") fail?</summary>

- **Concise Answer:** Other features (ZIP code, browsing history, income, school) act as correlated proxies for protected attributes, allowing complex models to reconstruct and exploit the protected signal indirectly. Worse, removing $A$ from your dataset prevents you from even auditing subgroup disparities.
- **Go Deeper:** In linear models, proxy weights absorb the omitted variable bias; in tree ensembles, multi-feature splits isolate demographic clusters.
- **Common Trap:** Claiming a model is "unbiased because we didn't include gender or race as an input column."
</details>

<details>
<summary>2. [Intermediate] Explain the difference between Demographic Parity, Equal Opportunity, and Equalized Odds.</summary>

- **Concise Answer:** Demographic parity requires equal positive prediction rates $P(\hat{Y}=1 \mid A)$ regardless of true labels. Equal opportunity requires equal true positive rates $P(\hat{Y}=1 \mid Y=1, A)$. Equalized odds requires *both* equal TPR and equal FPR across groups.
- **Go Deeper:** Equal opportunity is a strict relaxation of equalized odds that focuses only on the $Y=1$ ("qualified") outcome.
- **Common Trap:** Confusing equalized odds (equal TPR and FPR) with calibration (equal $P(Y=1 \mid S=s)$).
</details>

<details>
<summary>3. [Advanced] State the calibration-vs.-fairness impossibility theorem and its practical implication.</summary>

- **Concise Answer:** Kleinberg et al. (2016) and Chouldechova (2017) proved that if two groups have different base rates $P(Y=1 \mid A)$ and the classifier is imperfect, it is mathematically impossible to simultaneously achieve calibration within groups, equal FPR, and equal FNR (TPR).
- **Go Deeper:** You can satisfy calibration OR equalized odds, not both (unless the classifier is 100% accurate or base rates are identical).
- **Common Trap:** Promising stakeholders that a model will be simultaneously calibrated *and* have identical TPR and FPR across groups with different base rates.
</details>

<details>
<summary>4. [Intermediate] What is the 80% (four-fifths) rule in disparate impact?</summary>

- **Concise Answer:** A regulatory heuristic (from US employment/lending guidelines) stating that the positive selection rate of a protected group should be at least 80% of the highest-selected group's rate: $\frac{P(\hat{Y}=1 \mid A=b)}{P(\hat{Y}=1 \mid A=a)} \ge 0.80$.
- **Go Deeper:** It operationalizes Demographic Parity as a ratio threshold rather than strict equality.
- **Common Trap:** Treating 0.81 as "certified fair" without checking TPR/FPR gaps or sample-size confidence intervals.
</details>

---

## 11. Practice Exercises

<details>
<summary>Exercise 1: Compute Subgroup Fairness Metrics from Confusion Counts</summary>

- **Task:** Group A has `(TP=40, FP=10, FN=10, TN=40)`. Group B has `(TP=15, FP=5, FN=15, TN=65)`. Compute Demographic Parity (selection rate), Equal Opportunity (TPR), and FPR for both groups. Which criteria are violated?
- **Solution:**
```text
Group A (n=100, base rate = 50/100 = 0.50):
  Selection rate = (40+10)/100 = 0.50
  TPR = 40/(40+10) = 0.80
  FPR = 10/(10+40) = 0.20

Group B (n=100, base rate = 30/100 = 0.30):
  Selection rate = (15+5)/100 = 0.20
  TPR = 15/(15+15) = 0.50
  FPR = 5/(5+65) = 0.071

Violations: Demographic parity (0.20 / 0.50 = 0.40 < 0.80), Equal Opportunity (0.50 vs 0.80), and Equalized Odds (both TPR and FPR differ).
```
</details>

---

## 12. Summary & Cheat Sheet
- **Demographic Parity:** Equal $P(\hat{Y}=1 \mid A)$ (80% rule).
- **Equal Opportunity:** Equal TPR $P(\hat{Y}=1 \mid Y=1, A)$.
- **Equalized Odds:** Equal TPR *and* equal FPR across $A$.
- **Impossibility Theorem:** Unequal base rates + imperfect model $\implies$ cannot have calibration + equal FPR + equal FNR simultaneously.

---

## 13. Further Reading
- [Kleinberg, Mullainathan, Raghavan (2016): Inherent Trade-Offs in the Fair Determination of Risk Scores](https://arxiv.org/abs/1609.05807)
- [Chouldechova (2017): Fair Prediction with Disparate Impact](https://arxiv.org/abs/1703.00056)
- [Fairlearn User Guide: Fairness Metrics](https://fairlearn.org/main/user_guide/assessment/common_fairness_metrics.html)

---

**Navigation:** [Prev: 02 PDP and ICE](./02-pdp-and-ice.md) | [Module Index](./README.md) | [Next: 04 Model Cards and Documentation](./04-model-cards-and-documentation.md)
