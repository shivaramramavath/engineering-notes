# Confusion Matrix, Precision, Recall & F1

> **Summary:** A confusion matrix tabulates True Positives, False Positives, False Negatives, and True Negatives to derive Precision (alarm purity), Recall (capture rate), Specificity, and their harmonic mean $F_1$—essential for evaluating classifiers beyond misleading Accuracy.

| Attribute | Details |
| :--- | :--- |
| **Subject** | ML Core |
| **Level** | Beginner |
| **Prerequisites** | [03-imbalanced-data.md](../01-data-and-features/03-imbalanced-data.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 25 min |
| **Status** | Complete |

---

## Table of Contents
- [1. What It Is](#1-what-it-is)
- [2. Why It Exists](#2-why-it-exists)
- [3. Intuition & Analogy](#3-intuition--analogy)
- [4. How It Works](#4-how-it-works)
- [5. Key Terms](#5-key-terms)
- [6. Worked Example / Numerical](#6-worked-example--numerical)
- [7. Advantages, Disadvantages & Trade-Offs](#7-advantages-disadvantages--trade-offs)
- [8. Comparison Table](#8-comparison-table)
- [9. Real-World Usage](#9-real-world-usage)
- [10. Common Misconceptions](#10-common-misconceptions)
- [11. Quick Revision](#11-quick-revision)
- [12. Interview Questions with Answers](#12-interview-questions-with-answers)
- [13. Practice Problems with Solutions](#13-practice-problems-with-solutions)
- [14. Further Reading](#14-further-reading)

---

## 1. What It Is
For binary classification at a chosen threshold, predictions vs. actual labels form a $2 \times 2$ **Confusion Matrix**:

```text
                      Predicted Positive    Predicted Negative
Actual Positive       TP (True Positive)    FN (False Negative / Type II)
Actual Negative       FP (False Positive)   TN (True Negative)
```

From these four counts:
- **Accuracy** $= \frac{TP + TN}{TP + FP + FN + TN}$
- **Precision (PPV)** $= \frac{TP}{TP + FP}$ ("Of all predicted positives, how many are truly positive?")
- **Recall (TPR / Sensitivity)** $= \frac{TP}{TP + FN}$ ("Of all actual positives, how many did we catch?")
- **Specificity (TNR)** $= \frac{TN}{TN + FP}$ ("Of all actual negatives, how many did we correctly clear?")
- **$F_1$ Score** $= \frac{2 \cdot P \cdot R}{P + R} = \frac{2 TP}{2 TP + FP + FN}$ (Harmonic mean of Precision and Recall)
- **$F_\beta$ Score** $= \frac{(1 + \beta^2) \cdot P \cdot R}{\beta^2 \cdot P + R}$ ($\beta > 1$ weights Recall higher; $\beta < 1$ weights Precision higher)

## 2. Why It Exists
Accuracy treats False Positives and False Negatives as equally costly and collapses into a useless metric under class imbalance. Decomposing errors into TP/FP/FN/TN lets engineers optimize for the exact asymmetric risk of the application (e.g., never missing cancer vs. never blocking a valid VIP customer).

## 3. Intuition & Analogy
Think of a **fire alarm**:
- **Recall:** Out of 100 real fires, how many triggered the alarm? (Missing a fire = **FN**, potentially fatal.)
- **Precision:** Out of 100 times the alarm rang, how many were real fires vs. burnt toast? (Burnt toast = **FP**, causes alarm fatigue.)
- **Harmonic Mean ($F_1$):** Punishes extreme imbalance between $P$ and $R$—a broken alarm that rings 24/7 gets 100% Recall and ~0% Precision; arithmetic mean would give ~50%, whereas $F_1 \approx 0\%$!

## 4. How It Works
```mermaid
flowchart LR
    Prob[Predicted Probabilities p_hat] --> Thresh[Apply Threshold tau]
    Thresh --> CM[Confusion Matrix: TP, FP, FN, TN]
    CM --> Prec[Precision = TP / TP+FP]
    CM --> Rec[Recall = TP / TP+FN]
    Prec & Rec --> F1[F1 = 2*P*R / P+R]
```

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **True Positive / Negative (TP / TN)** | Correctly predicted positive / negative sample. |
| **False Positive (FP, Type I Error)** | Negative sample falsely flagged as positive (false alarm). |
| **False Negative (FN, Type II Error)** | Positive sample falsely missed as negative (miss). |
| **Harmonic Mean** | $\frac{2ab}{a+b}$; dominated by the smaller of $a$ and $b$, so $F_1$ is high only when *both* $P$ and $R$ are high. |
| **Macro-F1** | Unweighted mean of per-class $F_1$ scores (treats every class equally regardless of support). |
| **Micro-F1** | Pools global $TP, FP, FN$ across all classes first (equals Accuracy in single-label multi-class). |
| **Weighted-F1** | Mean of per-class $F_1$ weighted by each class's true sample count (support). |

## 6. Worked Example / Numerical
*(Verified via Python in `E:\Learning\cs-scratch\verify_ml_metrics.py`)*

### Part A: Binary Fraud Detection (1,000 transactions: 50 actual fraud, 950 legitimate)
Observed counts: $TP = 40,\ FP = 20,\ FN = 10,\ TN = 930$.
1. **Accuracy:** $\frac{40 + 930}{1000} = 0.9700$ (**97.00%**).
2. **Precision:** $\frac{40}{40 + 20} = \frac{40}{60} = 0.6667$ (**66.67%**).
3. **Recall (TPR):** $\frac{40}{40 + 10} = \frac{40}{50} = 0.8000$ (**80.00%**).
4. **Specificity (TNR):** $\frac{930}{930 + 20} = \frac{930}{950} = 0.9789$ (**97.89%**).
5. **FPR & FNR:** $\text{FPR} = 20/950 = 0.0211$; $\text{FNR} = 10/50 = 0.2000$.
6. **$F_1$ Score:** $\frac{2 \times 0.6667 \times 0.8000}{0.6667 + 0.8000} = \frac{1.0667}{1.4667} = 0.7273$ (**72.73%**).
7. **$F_2$ (Recall-heavy):** $\frac{5 \times 0.6667 \times 0.8000}{4(0.6667) + 0.8000} = 0.7692$; **$F_{0.5}$ (Precision-heavy):** $\frac{1.25 \times 0.6667 \times 0.8000}{0.25(0.6667) + 0.8000} = 0.6897$.

### Part B: Multi-Class Averaging (3 Classes: A, B, C)
- **Class A** ($TP=40, FP=5, FN=10$, support $= 50$): $P_A = 40/45 = 0.8889$, $R_A = 40/50 = 0.8000$, $F_{1,A} = 0.8421$.
- **Class B** ($TP=20, FP=10, FN=10$, support $= 30$): $P_B = 20/30 = 0.6667$, $R_B = 20/30 = 0.6667$, $F_{1,B} = 0.6667$.
- **Class C** ($TP=15, FP=10, FN=5$, support $= 20$): $P_C = 15/25 = 0.6000$, $R_C = 15/20 = 0.7500$, $F_{1,C} = 0.6667$.
- **Macro-F1:** $\frac{0.8421 + 0.6667 + 0.6667}{3} = \mathbf{0.7251}$.
- **Weighted-F1:** $\frac{0.8421(50) + 0.6667(30) + 0.6667(20)}{100} = \mathbf{0.7544}$.
- **Micro-F1:** $\sum TP = 75,\ \sum FP = 25,\ \sum FN = 25 \implies P_{\mu} = 75/100 = 0.75,\ R_{\mu} = 75/100 = 0.75 \implies \text{Micro-F1} = \mathbf{0.7500}$.

## 7. Advantages, Disadvantages & Trade-Offs
- **Precision / Recall / $F_1$:** Focuses directly on the positive class, immune to $TN$ inflation; depends on a single fixed threshold $\tau$ and ignores $TN$ (e.g., $F_1$ doesn't distinguish $TN=0$ from $TN=10,000$).
- **Macro-F1:** Great when rare classes matter as much as common ones; heavily dragged down by one tiny noisy class.
- **Micro-F1:** Reflects overall per-instance performance; dominated by majority classes.

## 8. Comparison Table
| Metric | Formula | Uses $TN$? | Sensitive to Imbalance? | Optimize When |
| :--- | :--- | :---: | :---: | :--- |
| **Accuracy** | $(TP+TN)/N$ | Yes | **Yes** (misleading) | Balanced classes, equal FP/FN cost |
| **Precision** | $TP/(TP+FP)$ | No | Somewhat | FP is costly (spam filter, legal flags) |
| **Recall** | $TP/(TP+FN)$ | No | No (conditioned on $P$) | FN is costly (cancer, fraud, safety) |
| **$F_1$** | $2PR/(P+R)$ | No | Less than accuracy | Balanced Precision & Recall on rare positives |
| **MCC (Matthews)** | $\frac{TP\cdot TN - FP\cdot FN}{\sqrt{(TP+FP)(TP+FN)(TN+FP)(TN+FN)}}$ | **Yes** | Robust | Need symmetric single score across all 4 cells |

## 9. Real-World Usage
- **Medical Screening (Cancer / Sepsis):** Prioritize **Recall** (often $\ge 95\%$) or **$F_2$** so sick patients aren't sent home, accepting extra follow-up tests (FPs).
- **Email Spam / Content Moderation Auto-Delete:** Prioritize **Precision** (often $\ge 99\%$) or **$F_{0.5}$** so legitimate emails/accounts aren't wrongly deleted.

## 10. Common Misconceptions
1. **"You can maximize Precision and Recall simultaneously by tuning the threshold."** — False! Moving the threshold trades Precision for Recall (except if the model itself improves).
2. **"$F_1$ is the arithmetic average of Precision and Recall."** — False! It is the **harmonic** mean $\frac{2PR}{P+R}$, which is always $\le \frac{P+R}{2}$.
3. **"Micro-F1 and Accuracy are different in single-label multi-class classification."** — False! In single-label multi-class, every error is simultaneously 1 FP for the predicted class and 1 FN for the true class, so $\text{Micro-P} = \text{Micro-R} = \text{Micro-F1} = \text{Accuracy}$! (They *do* differ in multi-label classification.)

## 11. Quick Revision
- **Precision** $= TP / (TP + FP)$ (columns/predicted); **Recall** $= TP / (TP + FN)$ (rows/actual).
- **$F_1$** is the harmonic mean: high only when *both* $P$ and $R$ are high.
- **$F_2$** favors Recall; **$F_{0.5}$** favors Precision.
- **Macro-F1** averages per-class F1 equally; **Micro-F1** pools TP/FP/FN globally; **Weighted-F1** weights by class support.
- **1-Minute Spoken Interview Answer:** "A confusion matrix breaks predictions into TP, FP, FN, and TN. Precision measures how reliable positive predictions are—TP over TP plus FP—which matters when false alarms are costly, like spam filtering. Recall measures how many actual positives we capture—TP over TP plus FN—which matters when missing a positive is dangerous, like cancer or fraud. Because Precision and Recall trade off as we move the threshold, we summarize them with $F_1$, their harmonic mean, or $F_\beta$ to weight one higher. In multi-class settings, Macro-F1 treats all classes equally, Weighted-F1 weights by class size, and Micro-F1 pools counts globally."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Define Precision and Recall, and give one real-world use case where each dominates.</summary>

- **Concise Answer (2–5 sentences):** Precision is $TP / (TP + FP)$—the fraction of positive predictions that are actually correct. Recall is $TP / (TP + FN)$—the fraction of actual positives the model successfully detects. Precision dominates in spam filtering or auto-banning users (false positives anger users); Recall dominates in cancer screening or fraud detection (false negatives are dangerous or expensive).
- **Go Deeper:** In practice, teams often fix one metric as a guardrail and maximize the other—e.g., "Maximize Recall subject to Precision $\ge 80\%$."
- **Likely Follow-Up:** *What happens to Precision and Recall if you set the threshold to 0.0 (predict everything positive)?* — Recall = 100%, Precision = base positive rate (prevalence).
- **Common Trap:** Swapping the denominators of Precision ($TP+FP$) and Recall ($TP+FN$).
</details>

<details>
<summary>2. [Basic] Why does $F_1$ use the harmonic mean instead of the arithmetic mean?</summary>

- **Concise Answer (2–5 sentences):** The arithmetic mean rewards lopsided models: a trivial classifier predicting everything positive gets 100% Recall and 2% Precision, giving an arithmetic mean of 51%. The harmonic mean $\frac{2PR}{P+R}$ heavily penalizes whichever metric is smaller, yielding $\approx 3.9\%$ here, ensuring $F_1$ is high only when *both* Precision and Recall are strong.
- **Go Deeper:** By AM-GM-HM inequality, $\text{HM} \le \text{GM} \le \text{AM}$, with equality only when $P = R$.
- **Likely Follow-Up:** *When would you use $F_2$ instead of $F_1$?* — When Recall is roughly twice as important as Precision (e.g., medical triage or fraud alerts).
- **Common Trap:** Saying $F_1$ is the "average of Precision and Recall" without specifying harmonic mean.
</details>

<details>
<summary>3. [Intermediate] Explain Macro-F1 vs. Micro-F1 vs. Weighted-F1 in multi-class classification.</summary>

- **Concise Answer (2–5 sentences):** Macro-F1 computes $F_1$ for each class independently and takes the unweighted mean, giving rare classes equal voice. Micro-F1 sums global $TP, FP, FN$ across all classes before computing $F_1$, letting large classes dominate (and equaling Accuracy in single-label multi-class). Weighted-F1 averages per-class $F_1$ weighted by each class's support.
- **Go Deeper:** If a 3-class problem has 98% class A, 1% B, 1% C, and a model ignores B and C completely, Micro-F1 is ~0.98 while Macro-F1 is ~0.33—immediately exposing the failure!
- **Likely Follow-Up:** *When do Micro-F1 and Accuracy differ?* — In **multi-label** classification (where a sample can have multiple labels simultaneously) or when excluding a background class.
- **Common Trap:** Using Micro-F1 to evaluate an imbalanced multi-class problem and thinking rare classes are doing well.
</details>

<details>
<summary>4. [Intermediate] What is the Precision-Recall trade-off, and is it always strictly monotonic?</summary>

- **Concise Answer (2–5 sentences):** Raising the classification threshold makes the model stricter about predicting positive, which generally increases Precision (fewer FPs) and decreases Recall (more FNs). While Recall is strictly monotonically non-increasing as threshold rises, Precision is *not* strictly monotonic—it can wiggle locally if a cluster of negatives sits just above a positive score.
- **Go Deeper:** That's why PR curves look saw-toothed, whereas ROC curves are always monotonically non-decreasing.
- **Likely Follow-Up:** *Can you improve both Precision and Recall at the same time?* — Not by moving the threshold alone, but *yes* by training a better model or adding better features!
- **Common Trap:** Claiming Precision always increases monotonically with threshold.
</details>

<details>
<summary>5. [Intermediate] What is the Matthews Correlation Coefficient (MCC) and why do many practitioners prefer it over $F_1$?</summary>

- **Concise Answer (2–5 sentences):** MCC is a balanced correlation coefficient in $[-1, +1]$ that uses **all four** cells of the confusion matrix ($TP, FP, FN, TN$). Unlike $F_1$—which ignores $TN$ and changes if you swap which class is called "positive"—MCC is symmetric under class swapping and stays high only when the model performs well on both positive and negative classes.
- **Go Deeper:** $+1$ means perfect prediction, $0$ means random/constant prediction, and $-1$ means total disagreement.
- **Likely Follow-Up:** *What does MCC output for a model that predicts all zeros?* — The denominator becomes 0 (defined as $0.0$, clearly signaling a useless model).
- **Common Trap:** Thinking $F_1$ is symmetric if you flip `0` and `1` labels—$F_1$ completely changes when you swap the positive class!
</details>

<details>
<summary>6. [Intermediate] How does Specificity relate to False Positive Rate (FPR)?</summary>

- **Concise Answer (2–5 sentences):** Specificity is the True Negative Rate $\frac{TN}{TN + FP}$, and False Positive Rate is $\frac{FP}{TN + FP}$. Therefore, $\text{FPR} = 1 - \text{Specificity}$.
- **Go Deeper:** In ROC curves, the x-axis is $\text{FPR} = 1 - \text{Specificity}$ and the y-axis is $\text{TPR} = \text{Recall} = \text{Sensitivity}$.
- **Likely Follow-Up:** *Why is Sensitivity vs. Specificity popular in medicine, while Precision vs. Recall is popular in search/fraud?* — Sensitivity and Specificity are intrinsic to the test and invariant to disease prevalence, whereas Precision (PPV) depends heavily on prevalence.
- **Common Trap:** Confusing FPR ($FP / (FP+TN)$) with False Discovery Rate ($FP / (FP+TP) = 1 - \text{Precision}$).
</details>

<details>
<summary>7. [Advanced] Why does Precision depend on class prevalence (base rate), even if Sensitivity and Specificity stay constant?</summary>

- **Concise Answer (2–5 sentences):** By Bayes' theorem, $\text{Precision} = \frac{\text{TPR} \cdot \pi}{\text{TPR} \cdot \pi + \text{FPR} \cdot (1 - \pi)}$, where $\pi$ is the positive prevalence. Even with 99% Sensitivity and 99% Specificity, if a disease affects only 0.1% of people ($\pi = 0.001$), Precision is $\frac{0.99 \times 0.001}{0.99 \times 0.001 + 0.01 \times 0.999} \approx 9.0\%$—91% of positive alarms are false!
- **Go Deeper:** This is the **Base Rate Fallacy** and explains why a test validated on a 50/50 lab dataset collapses in Precision when deployed to a 0.1% prevalence population.
- **Likely Follow-Up:** *Does Recall change when prevalence shifts (assuming $P(X \mid Y)$ is unchanged)?* — No, TPR and FPR are conditioned on true class $Y$, so they remain invariant to prior shift.
- **Common Trap:** Deploying a model with "95% Precision on a balanced 50/50 test set" and expecting 95% Precision in a 1% prevalence production stream.
</details>

<details>
<summary>8. [Advanced] What is Cohen's Kappa, and when is it used?</summary>

- **Concise Answer (2–5 sentences):** Cohen's Kappa ($\kappa = \frac{p_o - p_e}{1 - p_e}$) measures agreement between predicted and true labels (or two human annotators) adjusted for agreement occurring by random chance ($p_e$). It is widely used to measure **inter-annotator agreement** when building ground-truth labeling pipelines.
- **Go Deeper:** $\kappa > 0.8$ is typically considered strong annotator agreement; $\kappa \le 0$ means agreement no better than chance.
- **Likely Follow-Up:** *What is a limitation of Cohen's Kappa?* — It can behave paradoxically on heavily skewed label distributions (high $p_o$ yet low $\kappa$).
- **Common Trap:** Using raw % agreement between human labelers on rare classes without adjusting for chance agreement.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** Given $TP = 30,\ FP = 10,\ FN = 20,\ TN = 140$, compute Accuracy, Precision, Recall, Specificity, and $F_1$.

<details>
<summary>Solution 1</summary>

- Total $= 30 + 10 + 20 + 140 = 200$.
- Accuracy $= (30 + 140)/200 = 170/200 = 0.85$ (85%).
- Precision $= 30/(30+10) = 30/40 = 0.75$ (75%).
- Recall $= 30/(30+20) = 30/50 = 0.60$ (60%).
- Specificity $= 140/(140+10) = 140/150 \approx 0.9333$ (93.33%).
- $F_1 = \frac{2 \times 0.75 \times 0.60}{0.75 + 0.60} = \frac{0.90}{1.35} \approx 0.6667$ (66.67%).
</details>

**Problem 2:** A medical test has 95% Sensitivity (Recall) and 95% Specificity, deployed on a population with 1% disease prevalence. What is its Precision?

<details>
<summary>Solution 2</summary>

Out of 10,000 people: 100 sick, 9,900 healthy.
- $TP = 0.95 \times 100 = 95$.
- $FP = 0.05 \times 9900 = 495$.
- Precision $= \frac{95}{95 + 495} = \frac{95}{590} \approx 16.10\%$.
</details>

## 14. Further Reading
- [scikit-learn — Classification Metrics](https://scikit-learn.org/stable/modules/model_evaluation.html#classification-metrics)
- [Google ML Crash Course — Classification: Accuracy, Precision, Recall](https://developers.google.com/machine-learning/crash-course/classification/accuracy-precision-recall)

---
**Navigation:** Previous: — | [Module Index](./README.md) | [Next: ROC-AUC & Precision-Recall Curves](./01-roc-auc-and-pr-curves.md)
