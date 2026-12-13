# ROC-AUC & Precision-Recall Curves

> **Summary:** ROC-AUC measures a classifier's threshold-free ranking ability by plotting True Positive Rate against False Positive Rate, whereas Precision-Recall (PR) curves plot Precision against Recall and are far more informative under severe class imbalance.

| Attribute | Details |
| :--- | :--- |
| **Subject** | ML Core |
| **Level** | Intermediate |
| **Prerequisites** | [00-confusion-matrix-precision-recall-f1.md](./00-confusion-matrix-precision-recall-f1.md) |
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
- **ROC Curve (Receiver Operating Characteristic):** Plots $\text{TPR (Recall)} = \frac{TP}{P}$ on the y-axis against $\text{FPR} = \frac{FP}{N}$ on the x-axis as the decision threshold $\tau$ sweeps from $1$ down to $0$.
- **ROC-AUC:** Area under the ROC curve ($\in [0, 1]$). Equivalently, the **probability that a randomly chosen positive example receives a higher predicted score than a randomly chosen negative example** (Mann-Whitney $U$ statistic):
  $$\text{ROC-AUC} = P(\hat{y}_+ > \hat{y}_-) + \tfrac{1}{2} P(\hat{y}_+ = \hat{y}_-)$$
- **PR Curve (Precision-Recall Curve):** Plots Precision $\frac{TP}{TP+FP}$ on the y-axis against Recall $\frac{TP}{P}$ on the x-axis across all thresholds. Summarized by **PR-AUC** or **Average Precision (AP)**.

## 2. Why It Exists
Precision, Recall, and $F_1$ evaluate a classifier at **one single threshold** (like $0.5$). If you want to compare two models across *all* possible operating thresholds—or evaluate pure **ranking quality** before picking a business threshold—you need threshold-independent curves: ROC and PR.

## 3. Intuition & Analogy
Imagine a **talent scout ranking 100 job applicants** from highest score to lowest:
- **ROC-AUC** asks: *"If I pick one qualified candidate and one unqualified candidate at random, what is the chance the scout ranked the qualified one higher?"* (50% = coin flip; 100% = perfect separation.)
- **PR-AUC** asks: *"As I invite the top $k$ ranked candidates for interviews to capture $R\%$ of all qualified people, how pure (free of unqualified candidates) is my interview shortlist?"*

## 4. How It Works
```mermaid
flowchart LR
    Scores[Sort Samples by Score p_hat Descending] --> Sweep[Sweep Threshold tau from High to Low]
    Sweep --> ROC[Compute FPR vs TPR -> Trapezoidal ROC-AUC]
    Sweep --> PR[Compute Recall vs Precision -> Stepwise AP / PR-AUC]
```

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **TPR (True Positive Rate)** | $TP / (TP + FN) = \text{Recall}$. |
| **FPR (False Positive Rate)** | $FP / (FP + TN) = 1 - \text{Specificity}$. |
| **ROC-AUC** | Area under TPR vs. FPR curve; $0.5$ = random guessing, $1.0$ = perfect ranking. |
| **PR-AUC / Average Precision** | Area under Precision vs. Recall curve; random baseline equals positive prevalence $\pi = P / (P+N)$. |
| **Calibration Invariance** | ROC-AUC depends only on **rank order** of scores, not their absolute probability values. |

## 6. Worked Example / Numerical
*(Verified via Python in `E:\Learning\cs-scratch\verify_ml_metrics.py`)*

Suppose we have **5 test samples** sorted by predicted probability descending:
`y_score = [0.90, 0.80, 0.70, 0.55, 0.30]`, `y_true = [1, 1, 0, 1, 0]` ($P = 3$ positives, $N = 2$ negatives).

Sweep threshold $\tau$ across each score:
| Threshold $\tau$ | $TP$ | $FP$ | $\text{FPR} = FP/2$ | $\text{TPR (Recall)} = TP/3$ | $\text{Precision} = TP/(TP+FP)$ |
| :---: | :---: | :---: | :---: | :---: | :---: |
| $>0.90$ | 0 | 0 | 0.0000 | 0.0000 | 1.0000 (conv.) |
| $0.90$ | 1 | 0 | 0.0000 | 0.3333 | 1.0000 |
| $0.80$ | 2 | 0 | 0.0000 | 0.6667 | 1.0000 |
| $0.70$ | 2 | 1 | 0.5000 | 0.6667 | 0.6667 |
| $0.55$ | 3 | 1 | 0.5000 | 1.0000 | 0.7500 |
| $0.30$ | 3 | 2 | 1.0000 | 1.0000 | 0.6000 |

1. **ROC-AUC (Trapezoidal Rule):**
   - Segment $(0, 0) \to (0, 0.6667)$: $\Delta x = 0 \implies 0$.
   - Segment $(0, 0.6667) \to (0.5, 0.6667)$: $0.5 \times 0.6667 = 0.3333$.
   - Segment $(0.5, 0.6667) \to (0.5, 1.0)$: $\Delta x = 0 \implies 0$.
   - Segment $(0.5, 1.0) \to (1.0, 1.0)$: $0.5 \times 1.0 = 0.5000$.
   - **Total ROC-AUC** $= 0.3333 + 0.5000 = \mathbf{0.8333}$ ($5/6$).
   - **Mann-Whitney Check:** $P \times N = 3 \times 2 = 6$ positive-negative pairs. Positive `0.90` beats both negatives (`0.70, 0.30`: 2); `0.80` beats both (2); `0.55` beats only `0.30` (1). Total concordant $= 5/6 = \mathbf{0.8333}$!
2. **Average Precision (Stepwise PR-AUC):**
   - $\text{AP} = \sum (R_n - R_{n-1}) P_n = (0.3333 - 0)(1.0) + (0.6667 - 0.3333)(1.0) + (1.0 - 0.6667)(0.75) = 0.3333 + 0.3333 + 0.2500 = \mathbf{0.9167}$.

## 7. Advantages, Disadvantages & Trade-Offs
- **ROC-AUC:** Prevalence-invariant, intuitive probabilistic meaning ($P(\hat{y}_+ > \hat{y}_-)$), great for balanced data or general ranking; **hides false-positive explosion** when negatives vastly outnumber positives.
- **PR-AUC:** Directly reflects minority-class Precision at every Recall level; baseline shifts with class prevalence ($\pi$), making cross-dataset comparison harder.

## 8. Comparison Table
| Property | ROC-AUC | PR-AUC / Average Precision |
| :--- | :--- | :--- |
| **Axes** | TPR (y) vs. FPR (x) | Precision (y) vs. Recall (x) |
| **Random Classifier Baseline** | Always **0.50** | Equals positive prevalence $\pi = P/(P+N)$ |
| **Sensitive to Class Imbalance?** | No (can look optimistically high) | **Yes** (exposes FP explosion on rare positives) |
| **Monotonic Curve?** | Always non-decreasing | Precision can wiggle non-monotonically |
| **Best Use Case** | Balanced classes, both classes equally important | Imbalanced data (fraud, disease, ads, search) |

## 9. Real-World Usage
- **Credit Scoring / Churn (moderate imbalance):** ROC-AUC (or Gini $= 2 \cdot \text{AUC} - 1$) is standard.
- **Fraud / Rare Disease / Information Retrieval (severe imbalance):** **PR-AUC** (and Precision@K / Recall@Precision) is preferred because $100\times$ more negatives makes FPR look tiny even when Precision is terrible.

## 10. Common Misconceptions
1. **"High ROC-AUC (0.95) guarantees good Precision on a 0.1% fraud dataset."** — False! With 1,000,000 negatives and 1,000 positives, $\text{FPR} = 0.01$ looks great on ROC, yet creates $10,000$ False Positives vs. $1,000$ True Positives—Precision is $< 10\%$!
2. **"ROC-AUC = 0.5 means the model has 50% accuracy, and ROC-AUC = 0.9 means 90% accuracy."** — False! ROC-AUC measures **ranking**, not calibrated accuracy. Multiplying all probabilities by $0.1$ leaves ROC-AUC unchanged while destroying accuracy at threshold $0.5$!
3. **"A model with ROC-AUC = 0.2 is worse than random and useless."** — Actually, a model with AUC = 0.2 has learned strong inverted signal; flipping its predictions ($1 - \hat{y}$) gives AUC = **0.8**!

## 11. Quick Revision
- **ROC** plots TPR vs. FPR; random baseline = **0.5**.
- **ROC-AUC** = probability a random positive outranks a random negative (rank-only, threshold-free).
- **PR curve** plots Precision vs. Recall; random baseline = **positive prevalence $\pi$**.
- Use **PR-AUC** over ROC-AUC for **heavily imbalanced** problems where Precision on the positive class matters.
- ROC-AUC ignores calibration—always check **Brier Score / Log-Loss** if you need accurate probabilities.
- **1-Minute Spoken Interview Answer:** "ROC-AUC plots True Positive Rate against False Positive Rate across all thresholds and equals the probability that a random positive example is scored higher than a random negative example. It's threshold-free and has a constant 0.5 random baseline, making it great for balanced ranking tasks. However, on severely imbalanced datasets—like 0.1% fraud—FPR stays tiny even with thousands of false positives, making ROC-AUC look overly optimistic. In those cases, we use the Precision-Recall curve and PR-AUC, which directly tracks minority Precision against Recall against a baseline equal to the positive prevalence."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the probabilistic interpretation of ROC-AUC?</summary>

- **Concise Answer (2–5 sentences):** ROC-AUC equals the probability that a randomly chosen positive instance is assigned a higher predicted score than a randomly chosen negative instance (with ties counted as 0.5). Because it only depends on pairwise rankings, it is invariant to any strictly monotonic transformation of the predicted scores.
- **Go Deeper:** This is why ROC-AUC is mathematically equivalent to the normalized Mann-Whitney $U$ statistic.
- **Likely Follow-Up:** *If you square every predicted probability ($p^2$), does ROC-AUC change?* — No, because $x^2$ is strictly increasing on $[0, 1]$, preserving all ranks!
- **Common Trap:** Thinking ROC-AUC measures how close probabilities are to 0 and 1 (calibration)—that's Log-Loss or Brier Score.
</details>

<details>
<summary>2. [Basic] Why is PR-AUC preferred over ROC-AUC on heavily imbalanced datasets?</summary>

- **Concise Answer (2–5 sentences):** ROC's x-axis is $\text{FPR} = FP / (FP + TN)$. When $TN$ is huge (e.g., 99.9% negatives), thousands of false positives barely move FPR, keeping ROC-AUC artificially high. PR curves replace FPR with Precision $= TP / (TP + FP)$, which immediately drops when false positives pile up relative to true positives.
- **Go Deeper:** Notice $TN$ does not appear anywhere in Precision or Recall, so PR curves focus 100% on the minority class.
- **Likely Follow-Up:** *What is the PR-AUC of a random guessing classifier?* — A horizontal line at $y = \text{prevalence} = \frac{P}{P + N}$.
- **Common Trap:** Comparing PR-AUC numbers across two datasets with *different* positive prevalences—because the baseline itself shifts!
</details>

<details>
<summary>3. [Intermediate] Can Model A have a higher ROC-AUC than Model B, yet Model B has a higher PR-AUC?</summary>

- **Concise Answer (2–5 sentences):** Yes! ROC-AUC weights errors across the entire $[0, 1]$ FPR range equally, whereas PR-AUC (especially on imbalanced data) is heavily sensitive to mistakes at the very top of the ranked list (low FPR, high Precision). If Model B ranks the top 1% of positives very cleanly while Model A is better in the middle ranks, Model B can win on PR-AUC even if Model A wins on ROC-AUC.
- **Go Deeper:** Davis & Goadrich (2006) proved a one-to-one correspondence between ROC and PR curves, *except* a curve dominating in ROC space does not guarantee equal area-under-curve dominance in PR space.
- **Likely Follow-Up:** *What if you only care about FPR < 1% (e.g., fraud blocking)?* — Use **Partial ROC-AUC** (up to $\text{FPR} = 0.01$) or **Recall at Fixed Precision**.
- **Common Trap:** Assuming ROC-AUC dominance always implies PR-AUC dominance.
</details>

<details>
<summary>4. [Intermediate] Why shouldn't you use trapezoidal interpolation blindly for PR-AUC (why does scikit-learn prefer `average_precision_score`)?</summary>

- **Concise Answer (2–5 sentences):** Linearly interpolating between distant points in Precision-Recall space (trapezoidal rule) is overly optimistic because Precision does not change linearly between recall steps. `average_precision_score` uses a stepwise weighted sum $\sum (R_n - R_{n-1}) P_n$ without optimistic linear interpolation.
- **Go Deeper:** Specifically, if Recall jumps from $0.0$ to $0.5$ at $P=0.5$, linear interpolation from $(0, 1)$ to $(0.5, 0.5)$ overestimates area compared to the true achievable precision-recall operating points.
- **Likely Follow-Up:** *What value is assigned at Recall = 0 on a PR curve?* — By convention, Precision = 1.0.
- **Common Trap:** Mixing up `auc(recall, precision)` (trapezoidal) and `average_precision_score(y_true, y_score)` (stepwise) when comparing models.
</details>

<details>
<summary>5. [Intermediate] How do you compute ROC-AUC for multi-class classification?</summary>

- **Concise Answer (2–5 sentences):** Use **One-vs-Rest (OvR)**—treating each class $c$ as positive against all other classes combined and averaging (macro or weighted by prevalence)—or **One-vs-One (OvO)**—averaging pairwise AUCs across all $\binom{K}{2}$ class pairs.
- **Go Deeper:** OvO (`multi_class='ovo'` in `roc_auc_score`) is insensitive to class imbalance across pairs, while OvR (`multi_class='ovr'`) is easier to interpret per class.
- **Likely Follow-Up:** *Does multi-class `roc_auc_score` need hard class predictions or probability vectors?* — Full probability matrix `(n_samples, n_classes)` whose rows sum to 1.
- **Common Trap:** Passing `model.predict(X)` (hard 0/1 labels) into `roc_auc_score` instead of `model.predict_proba(X)[:, 1]`.
</details>

<details>
<summary>6. [Advanced] Why does passing hard binary predictions (`0` or `1`) instead of probabilities into `roc_auc_score` give a misleadingly low score?</summary>

- **Concise Answer (2–5 sentences):** Hard `0/1` predictions collapse all thresholds into a single operating point $(\text{FPR}, \text{TPR})$, turning the ROC curve into just two straight line segments connecting $(0,0) \to (\text{FPR}, \text{TPR}) \to (1,1)$ (area $= \frac{1 + \text{TPR} - \text{FPR}}{2}$, i.e., Balanced Accuracy). You lose all ranking granularity across scores.
- **Go Deeper:** Always pass continuous scores (`predict_proba` or `decision_function`) to `roc_auc_score` and `average_precision_score`.
- **Likely Follow-Up:** *Does `decision_function` (unbounded SVM margins) work for ROC-AUC?* — Yes! Since ROC-AUC only uses rank order, any monotonic score works—no sigmoid needed.
- **Common Trap:** Calling `roc_auc_score(y_test, model.predict(X_test))`.
</details>

<details>
<summary>7. [Advanced] What is Calibration, and how can a model have 0.95 ROC-AUC yet terrible Log-Loss?</summary>

- **Concise Answer (2–5 sentences):** Calibration means that among predictions with score $\hat{p} = 0.80$, roughly 80% are truly positive. Because ROC-AUC only checks rank order, a model whose probabilities are compressed into $[0.51, 0.52]$ can still achieve 0.95 ROC-AUC if positives outrank negatives, while suffering awful Log-Loss and failing at threshold $0.5$.
- **Go Deeper:** Tree ensembles (Random Forest) and SVMs often output poorly calibrated probabilities; fix them using **Platt Scaling** (logistic calibration) or **Isotonic Regression** on a held-out calibration/validation fold.
- **Likely Follow-Up:** *Does Platt Scaling change ROC-AUC?* — No, because logistic scaling is strictly monotonic!
- **Common Trap:** Assuming a high-AUC model's raw `predict_proba` output can be multiplied directly by dollar amounts without checking a calibration curve (reliability diagram).
</details>

<details>
<summary>8. [Advanced] What is the relationship between ROC-AUC and the Gini Coefficient in credit risk modeling?</summary>

- **Concise Answer (2–5 sentences):** In credit scoring, the Gini coefficient (Somers' D) is simply a rescaled ROC-AUC: $\text{Gini} = 2 \cdot \text{ROC-AUC} - 1$, mapping $[0.5, 1.0]$ onto $[0.0, 1.0]$ so a random model scores $0$ and a perfect model scores $1$.
- **Go Deeper:** Similarly, **KS-statistic** (Kolmogorov-Smirnov) in credit risk equals $\max_\tau |\text{TPR}(\tau) - \text{FPR}(\tau)|$, which is the maximum vertical distance between the ROC curve and the diagonal random line (Youden's $J$ statistic).
- **Likely Follow-Up:** *What does a negative Gini mean?* — ROC-AUC $< 0.5$ (predictions are inverted).
- **Common Trap:** Confusing this ranking Gini coefficient with Decision Tree Gini impurity ($1 - \sum p_i^2$).
</details>

## 13. Practice Problems with Solutions

**Problem 1:** Given `y_score = [0.95, 0.75, 0.60, 0.40]` and `y_true = [1, 0, 1, 0]`, compute ROC-AUC using Mann-Whitney concordant pairs.

<details>
<summary>Solution 1</summary>

- Positives: `0.95, 0.60` ($P=2$); Negatives: `0.75, 0.40` ($N=2$). Total pairs $= 2 \times 2 = 4$.
- Pairs where positive > negative: `(0.95, 0.75)`, `(0.95, 0.40)`, `(0.60, 0.40)` $\to 3$ out of $4$ (since `0.60 < 0.75`).
- **ROC-AUC** $= 3/4 = \mathbf{0.75}$.
</details>

**Problem 2:** A fraud dataset has 0.2% positive rate. Model X gets ROC-AUC = 0.96 and PR-AUC = 0.15. Model Y gets ROC-AUC = 0.94 and PR-AUC = 0.48. Which model should you likely deploy for a fraud alert queue, and why?

<details>
<summary>Solution 2</summary>

Deploy **Model Y**: on a 0.2% prevalence dataset, ROC-AUC is dominated by the 99.8% negatives, whereas PR-AUC = 0.48 vs. 0.15 shows Model Y has drastically higher Precision on the top-ranked fraud alerts sent to investigators.
</details>

## 14. Further Reading
- [scikit-learn — ROC and Precision-Recall Curves](https://scikit-learn.org/stable/auto_examples/model_selection/plot_roc.html)
- [Saito & Rehmsmeier (2015) — The Precision-Recall Plot Is More Informative than the ROC Plot When Evaluating Binary Classifiers on Imbalanced Datasets](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0118432)

---
**Navigation:** [Previous: Confusion Matrix, Precision, Recall & F1](./00-confusion-matrix-precision-recall-f1.md) | [Module Index](./README.md) | [Next: Regression Metrics](./02-regression-metrics.md)
