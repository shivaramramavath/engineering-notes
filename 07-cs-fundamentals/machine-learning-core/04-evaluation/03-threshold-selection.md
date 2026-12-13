# Threshold Selection & Cost Matrices

> **Summary:** Classifiers output continuous probabilities $\hat{p} \in [0, 1]$, and converting them into binary decisions requires choosing a threshold $\tau$ aligned with asymmetric business costs, operational capacity limits, or $F_\beta$ / Youden's $J$ criteria rather than blindly defaulting to $\tau = 0.5$.

| Attribute | Details |
| :--- | :--- |
| **Subject** | ML Core |
| **Level** | Intermediate |
| **Prerequisites** | [01-roc-auc-and-pr-curves.md](./01-roc-auc-and-pr-curves.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 20 min |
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
A binary classifier predicts $\hat{p} = P(Y = 1 \mid X)$. The **decision rule** predicts positive ($\hat{y} = 1$) if and only if $\hat{p} \ge \tau$. **Threshold Selection** (Post-Processing) is the systematic optimization of $\tau \in (0, 1)$ on a **validation set** to maximize business utility, satisfy precision/recall SLAs, or minimize expected misclassification cost:
$$\tau^* = \arg\min_{\tau} \big( C_{FP} \cdot \text{FP}(\tau) + C_{FN} \cdot \text{FN}(\tau) \big)$$
From Bayesian decision theory, for **calibrated** probabilities, the theoretical cost-optimal threshold is:
$$\tau^* = \frac{C_{FP}}{C_{FP} + C_{FN}}$$
*(Assuming $C_{TP} = C_{TN} = 0$.)*

## 2. Why It Exists
Defaulting to $\tau = 0.5$ assumes (1) balanced 50/50 costs ($C_{FP} = C_{FN}$) and (2) well-calibrated probabilities. In reality, missing a `$5,000` fraudulent wire costs far more than sending a `$2` SMS verification alert, and on a 0.5% prevalence dataset, a calibrated model might rarely output $\hat{p} > 0.5$ at all!

## 3. Intuition & Analogy
Think of **airport security screening**:
- **High threshold ($\tau = 0.90$):** Only search passengers who look 90% suspicious—very few innocent travelers delayed (high Precision), but risky items slip through (low Recall).
- **Low threshold ($\tau = 0.05$):** Search anyone with even a 5% anomaly—catches nearly all threats (high Recall), at the cost of long security lines (high FP).
The TSA picks the threshold based on **threat cost vs. staffing capacity**, never an arbitrary "50%".

## 4. How It Works
```mermaid
flowchart LR
    Val[Validation Set Probs p_hat & Labels y] --> Cal{Are Probs Calibrated?}
    Cal -->|No & Cost Matrix Used| FixCal[Platt / Isotonic Calibration on Val Fold]
    Cal -->|Yes| Method{Selection Criterion}
    FixCal --> Method
    Method -->|Known Costs| Cost["Bayes Optimal: tau* = C_FP / (C_FP + C_FN)"]
    Method -->|Metric Target| Sweep[Sweep tau on Val: Max F1 / F_beta / Recall@Prec]
    Method -->|Queue Capacity K| TopK[Set tau at Top-K Score Quantile]
    Cost & Sweep & TopK --> Test[Lock tau* -> Evaluate Once on Test]
```

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Cost Matrix** | Table specifying dollar/utility cost of TP, FP, FN, TN outcomes. |
| **Bayes Optimal Threshold** | $\tau^* = \frac{C_{FP}}{C_{FP} + C_{FN}}$ for calibrated probabilities under zero TP/TN cost. |
| **Youden's $J$ Statistic** | $\max_\tau (\text{TPR}(\tau) - \text{FPR}(\tau))$; maximizes balanced sensitivity + specificity on ROC. |
| **Operating Point** | A specific $(\text{FPR}, \text{TPR})$ or $(\text{Recall}, \text{Precision})$ pair induced by a chosen $\tau$. |
| **Abstention / Gray Zone** | Two-threshold policy ($\tau_{\text{low}}, \tau_{\text{high}}$): auto-approve $< \tau_{\text{low}}$, auto-block $> \tau_{\text{high}}$, human-review in between. |

## 6. Worked Example / Numerical
Suppose a credit-card fraud model outputs calibrated probabilities $\hat{p}$.
- **Cost of False Positive ($C_{FP}$):** Blocking a legitimate card / sending alert costs **$10** in customer friction & support.
- **Cost of False Negative ($C_{FN}$):** Missing a fraudulent transaction costs **$190** in chargeback loss.

1. **Bayes Optimal Threshold:**
   $$\tau^* = \frac{C_{FP}}{C_{FP} + C_{FN}} = \frac{10}{10 + 190} = \frac{10}{200} = \mathbf{0.05}$$
2. **Expected Cost Check at $\hat{p} = 0.08$:**
   - **If we allow the transaction (predict `0`):** Expected loss $= \hat{p} \times C_{FN} = 0.08 \times \$190 = \mathbf{\$15.20}$.
   - **If we block/challenge (predict `1`):** Cost $= C_{FP} \times (1 - \hat{p}) = \$10 \times 0.92 = \mathbf{\$9.20}$ (or flat $\$10$ challenge fee).
   - Since $\$9.20 < \$15.20$, blocking at $\hat{p} = 0.08 > 0.05$ saves money! (Even though $\hat{p} = 0.08 \ll 0.50$!)

## 7. Advantages, Disadvantages & Trade-Offs
- **Threshold Tuning:** Zero retraining needed, preserves model calibration, adapts instantly when business costs or review-queue staffing change.
- **Risk:** Tuning $\tau$ on the **test set** causes optimistic bias; if probability calibration drifts in production, a fixed $\tau^*$ drifts off-target.

## 8. Comparison Table
| Criterion | Formula / Rule | Best Used When |
| :--- | :--- | :--- |
| **Bayes Cost-Optimal** | $\tau^* = \frac{C_{FP}}{C_{FP} + C_{FN}}$ | Probabilities are calibrated & dollar costs are known |
| **Max $F_1$ / $F_\beta$** | $\arg\max_\tau F_\beta(\tau)$ on Val | Imbalanced class, relative $P/R$ trade-off without exact dollars |
| **Constraint-Based** | $\max \text{Recall}$ s.t. $\text{Precision} \ge P_{\min}$ | SLA / UX guardrails (e.g., $\ge 90\%$ precision on auto-bans) |
| **Youden's $J$** | $\arg\max_\tau (\text{TPR} - \text{FPR})$ | Balanced clinical diagnostics (equal weight to Sens & Spec) |
| **Capacity-Based (Top-$K$)** | Top $K$ highest scores per day | Fixed human review bandwidth (e.g., 200 fraud analysts/day) |

## 9. Real-World Usage
- **Fraud & Content Moderation:** Uses **two thresholds** ($\tau_{\text{low}}, \tau_{\text{high}}$): auto-allow below $\tau_{\text{low}}$, send gray-zone cases to human moderators, auto-block above $\tau_{\text{high}}$.
- **Churn Retention Campaigns:** Rank users by $\hat{p}(\text{churn}) \times \text{LTV}$ and target the top $K$ within marketing budget.

## 10. Common Misconceptions
1. **"0.5 is the mathematically optimal threshold for every classifier."** — False! It is only optimal for calibrated probabilities when $C_{FP} = C_{FN}$.
2. **"You can apply $\tau^* = C_{FP}/(C_{FP}+C_{FN})$ to XGBoost/SVM scores trained with `scale_pos_weight`."** — False! `scale_pos_weight` or resampling distorts calibration; either sweep $\tau$ empirically on an untouched validation set, or recalibrate first!
3. **"Tune the threshold inside `GridSearchCV` on the test set."** — Never tune on test; use nested validation or `TunedThresholdClassifierCV` inside CV.

## 11. Quick Revision
- Never hard-code $\tau = 0.5$ without checking costs and calibration.
- **Bayes optimal threshold:** $\tau^* = \frac{C_{FP}}{C_{FP} + C_{FN}}$ (requires calibrated $\hat{p}$).
- Always select $\tau^*$ on **validation / out-of-fold** predictions, never on the test set.
- Consider **Top-$K$** thresholding when human review capacity is fixed, and **two-threshold gray zones** for human-in-the-loop workflows.
- **1-Minute Spoken Interview Answer:** "Classifiers output probabilities, not decisions, and the default 0.5 threshold only makes sense when false positives and false negatives cost the same and probabilities are calibrated. In practice, we choose the threshold on a validation set using one of three criteria: a cost matrix giving the Bayes-optimal threshold $C_{FP} / (C_{FP} + C_{FN})$ when probabilities are calibrated; sweeping thresholds to maximize $F_\beta$ or Recall at a fixed Precision guardrail; or picking a Top-$K$ cutoff when human review capacity is capped. Crucially, threshold tuning must happen on validation or out-of-fold data, never on the test set."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Why is 0.5 often the wrong decision threshold?</summary>

- **Concise Answer (2–5 sentences):** A 0.5 threshold assumes equal misclassification costs ($C_{FP} = C_{FN}$) and well-calibrated probabilities. In imbalanced or asymmetric-cost problems (like fraud, disease screening, or spam), one error is far costlier than the other, and uncalibrated models (or models trained on resampled data) have shifted probability scales.
- **Go Deeper:** For example, if missing fraud costs $500 and a false alarm costs $5, you should flag transactions even at $\hat{p} = 1\%$.
- **Likely Follow-Up:** *Does changing the threshold change ROC-AUC?* — No! ROC-AUC integrates over all thresholds; moving $\tau$ only moves your operating point along the curve.
- **Common Trap:** Retraining the whole model with different class weights just to shift the operating point, when moving $\tau$ on a calibrated model achieves the same goal cleanly.
</details>

<details>
<summary>2. [Basic] Derive the Bayes-optimal threshold $\tau^* = \frac{C_{FP}}{C_{FP} + C_{FN}}$.</summary>

- **Concise Answer (2–5 sentences):** Given calibrated probability $p = P(Y=1 \mid x)$ and zero cost for correct predictions: predicting positive incurs expected cost $(1-p) C_{FP}$, while predicting negative incurs expected cost $p C_{FN}$. We should predict positive whenever $(1-p) C_{FP} < p C_{FN}$, which rearranges to $p > \frac{C_{FP}}{C_{FP} + C_{FN}}$.
- **Go Deeper:** If $C_{TP}$ or $C_{TN}$ are non-zero (e.g., a positive action has a fixed benefit), the general threshold is $\frac{C_{FP} - C_{TN}}{(C_{FP} - C_{TN}) + (C_{FN} - C_{TP})}$.
- **Likely Follow-Up:** *What if $C_{FP} = \$20$ and $C_{FN} = \$80$?* — $\tau^* = 20 / (20 + 80) = 0.20$.
- **Common Trap:** Using this formula on uncalibrated SVM `decision_function` scores or `class_weight='balanced'` probabilities without recalibrating first.
</details>

<details>
<summary>3. [Intermediate] How do you tune a threshold without leaking test-set information?</summary>

- **Concise Answer (2–5 sentences):** Generate **out-of-fold (OOF)** validation probabilities via $k$-fold CV on the training set (or use a dedicated validation split), find the threshold $\tau^*$ that optimizes your metric/cost on those validation probabilities, and then freeze $\tau^*$ before evaluating once on the held-out test set.
- **Go Deeper:** In scikit-learn 1.5+, `TunedThresholdClassifierCV` automates out-of-fold threshold tuning cleanly inside pipelines.
- **Likely Follow-Up:** *Why not tune $\tau$ on the training set predictions?* — Training predictions are overfit (too confident), yielding a biased threshold that underperforms on unseen data.
- **Common Trap:** Sweeping thresholds on `y_test` and reporting the max F1 as your test score.
</details>

<details>
<summary>4. [Intermediate] When is a two-threshold (gray-zone / abstention) policy better than a single threshold?</summary>

- **Concise Answer (2–5 sentences):** When automated errors are expensive but human review is available at limited capacity. You auto-approve clear negatives ($\hat{p} < \tau_{\text{low}}$), auto-reject clear positives ($\hat{p} > \tau_{\text{high}}$), and route uncertain middle cases ($\tau_{\text{low}} \le \hat{p} \le \tau_{\text{high}}$) to human reviewers.
- **Go Deeper:** Those human-reviewed gray-zone labels also become high-value training data near the decision boundary (similar to Active Learning)!
- **Likely Follow-Up:** *How do you set $\tau_{\text{low}}$ and $\tau_{\text{high}}$?* — Set $\tau_{\text{high}}$ to hit high Precision (e.g., 99%), $\tau_{\text{low}}$ to hit high Recall (e.g., 99%), and adjust the width to match human review queue capacity.
- **Common Trap:** Routing *only* high-score predictions to humans—sometimes the highest-uncertainty cases ($\hat{p} \approx 0.5$) benefit most from human judgment.
</details>

<details>
<summary>5. [Intermediate] What is Youden's $J$ statistic, and when might it be suboptimal?</summary>

- **Concise Answer (2–5 sentences):** Youden's $J = \text{TPR}(\tau) - \text{FPR}(\tau) = \text{Sensitivity} + \text{Specificity} - 1$, which finds the point on the ROC curve farthest vertically from the diagonal chance line. It is suboptimal on heavily imbalanced data or unequal costs because it implicitly treats TPR and FPR as equally important regardless of class prevalence.
- **Go Deeper:** On a 1:1000 imbalanced dataset, a 1% increase in FPR creates 10x more false positives than a 1% increase in TPR creates true positives—Youden's $J$ ignores that!
- **Likely Follow-Up:** *What should you use instead on imbalanced data?* — Maximize $F_\beta$, cost-matrix utility, or Recall at a Precision floor.
- **Common Trap:** Blindly using Youden's $J$ on a 0.1% fraud dataset.
</details>

<details>
<summary>6. [Advanced] How should thresholds adapt when transaction amounts vary wildly (instance-dependent cost)?</summary>

- **Concise Answer (2–5 sentences):** When each sample $i$ has a different stake (e.g., transaction dollar amount $A_i$), a single global probability threshold $\tau$ is suboptimal! Instead, compute **expected value / expected loss** per sample: flag transaction $i$ if $\hat{p}_i \cdot A_i > C_{\text{review}}$, which effectively gives a dynamic per-sample threshold $\tau_i = C_{\text{review}} / A_i$.
- **Go Deeper:** Thus a `$10,000` wire is flagged at $\hat{p} = 0.01$ (expected fraud $\$100 > \$10$ review), while a `$5` coffee is only flagged at $\hat{p} > 0.80$ or ignored!
- **Likely Follow-Up:** *What does this require from $\hat{p}_i$?* — Strict **probability calibration**!
- **Common Trap:** Using a fixed $\tau = 0.5$ on both `$5` and `$50,000` transactions.
</details>

<details>
<summary>7. [Advanced] Why does `F1`-optimal thresholding on a validation set sometimes fail to transfer to production?</summary>

- **Concise Answer (2–5 sentences):** First, if the positive prevalence shifts in production (prior shift), the Precision-Recall curve changes and the $F_1$-optimal threshold shifts. Second, if the model's score distribution drifts over time, a fixed $\tau$ will flag too many or too few items (whereas a Top-$K$ percentile threshold stays volume-stable).
- **Go Deeper:** Monitoring predicted positive rate (alert volume) daily in production catches threshold drift immediately before labels even arrive.
- **Likely Follow-Up:** *If prevalence doubles from 1% to 2%, how does the optimal Bayes threshold change?* — Interestingly, the Bayes threshold $\frac{C_{FP}}{C_{FP}+C_{FN}}$ stays the same **if** the model's probabilities are recalibrated to the new prior!
- **Common Trap:** Setting a threshold once at launch and never monitoring alert volume or recalibrating.
</details>

<details>
<summary>8. [Advanced] In multi-class classification with asymmetric costs, how do you replace `argmax`?</summary>

- **Concise Answer (2–5 sentences):** Replace `argmax` with **Minimum Bayes Risk (MBR) decoding**: given predicted class probabilities $\hat{p}(y = k \mid x)$ and a $K \times K$ cost matrix $C(y_{\text{pred}}, y_{\text{true}})$, choose the class $c$ minimizing expected cost: $\hat{y} = \arg\min_c \sum_{k=1}^K C(c, k)\, \hat{p}(y = k \mid x)$.
- **Go Deeper:** When $C$ is the 0-1 loss ($0$ on diagonal, $1$ off-diagonal), MBR reduces exactly to `argmax_k p(k | x)`.
- **Likely Follow-Up:** *Give an example where MBR beats `argmax`.* — Medical diagnosis with classes `{Healthy: 0.45, Benign: 0.35, Malignant: 0.20}`: `argmax` predicts Healthy, but if missing Malignant costs $100\times$, MBR predicts Malignant!
- **Common Trap:** Assuming multi-class classification can only ever use `argmax`.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** A spam filter has calibrated probabilities. Blocking a legitimate email (`FP`) costs `$20` in lost business; letting a spam email through (`FN`) costs `$0.50` in user annoyance. Compute the Bayes-optimal threshold $\tau^*$.

<details>
<summary>Solution 1</summary>

$$\tau^* = \frac{C_{FP}}{C_{FP} + C_{FN}} = \frac{20}{20 + 0.50} = \frac{20}{20.5} \approx \mathbf{0.9756}$$
Only auto-block emails with $\ge 97.56\%$ spam probability!
</details>

**Problem 2:** A validation sweep yields:
- $\tau = 0.3$: Precision = $0.60$, Recall = $0.90$
- $\tau = 0.5$: Precision = $0.75$, Recall = $0.75$
- $\tau = 0.7$: Precision = $0.90$, Recall = $0.50$
Which threshold maximizes $F_1$? Which maximizes $F_2$?

<details>
<summary>Solution 2</summary>

- $\tau=0.3$: $F_1 = \frac{2(0.6)(0.9)}{1.5} = 0.720$; $F_2 = \frac{5(0.6)(0.9)}{4(0.6)+0.9} = \frac{2.7}{3.3} = \mathbf{0.818}$.
- $\tau=0.5$: $F_1 = \mathbf{0.750}$; $F_2 = 0.750$.
- $\tau=0.7$: $F_1 = \frac{2(0.9)(0.5)}{1.4} = 0.643$; $F_2 = \frac{5(0.9)(0.5)}{4(0.9)+0.5} = \frac{2.25}{4.1} = 0.549$.
Answer: **$\tau = 0.5$ maximizes $F_1$** ($0.750$); **$\tau = 0.3$ maximizes $F_2$** ($0.818$).
</details>

## 14. Further Reading
- [scikit-learn — Tuning the Decision Threshold for Class Prediction](https://scikit-learn.org/stable/modules/classification_threshold.html)
- [Elkan (2001) — The Foundations of Cost-Sensitive Learning](https://web.cs.iastate.edu/~honavar/elkan.pdf)

---
**Navigation:** [Previous: Regression Metrics](./02-regression-metrics.md) | [Module Index](./README.md) | [Next: Cross-Validation Pitfalls](./04-cross-validation-pitfalls.md)
