# Handling Imbalanced Data

> **Summary:** Class imbalance occurs when one target class vastly outnumbers another (e.g., 99:1 fraud or rare disease); handling it requires appropriate metrics (PR-AUC, F1, Recall), cost-sensitive class weights or focal loss, careful resampling (SMOTE/undersampling inside training folds only), and post-hoc probability threshold tuning.

| Attribute | Details |
| :--- | :--- |
| **Subject** | ML Core |
| **Level** | Intermediate |
| **Prerequisites** | [02-feature-engineering-and-selection.md](./02-feature-engineering-and-selection.md) |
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
**Imbalanced Data** refers to classification datasets where the class distribution is skewed—mildly (e.g., 80:20) or severely (e.g., 99.9:0.1 in fraud, ad clicks, or rare cancer screening). Standard classifiers trained to minimize unweighted 0-1 error or cross-entropy gravitate toward predicting the majority class, achieving high overall accuracy while completely missing the minority class.

## 2. Why It Exists
Real-world rare events don't occur 50% of the time—and the minority class is almost always the one with **higher business or safety cost** (missing a fraudulent transaction or malignant tumor is far costlier than a false alarm). Addressing imbalance ensures the model learns discriminative minority patterns and optimizes the true asymmetric decision cost.

## 3. Intuition & Analogy
Imagine a **medical screening test** where 1 in 1,000 patients has a disease. A lazy doctor who tells *every* patient "You are healthy" is **99.9% accurate**, yet **0% useful** because they miss 100% of sick patients. To fix this, you either penalize missing a sick patient $1,000\times$ harder (class weights), study more sick patient cases (oversampling), or lower the suspicion bar for ordering a follow-up test (threshold tuning).

## 4. How It Works
```mermaid
flowchart TD
    Imb[Imbalanced Dataset: e.g. 99:1] --> Metric[1. Fix Metric First: PR-AUC, F1, Cost]
    Metric --> Strategy{Choose Mitigation}
    Strategy -->|Algorithmic| CW[Class Weights / Focal Loss]
    Strategy -->|Data-Level inside Train Fold| Resamp[SMOTE Oversampling / Undersampling]
    Strategy -->|Decision-Level| Thresh[Calibrate Probs + Tune Threshold]
    CW & Resamp & Thresh --> Eval[Evaluate on Untouched Imbalanced Val/Test]
```

**How SMOTE Works:** For a minority sample $x_i$, pick one of its $k$ nearest minority neighbors $x_{zi}$, and synthesize a new point along the line segment:
$$x_{\text{new}} = x_i + \lambda (x_{zi} - x_i), \quad \lambda \sim \text{Uniform}(0, 1)$$

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Class Weighting** | Multiplying the loss of minority samples by $w_1 = \frac{N}{2 N_1}$ (e.g., `class_weight='balanced'` in sklearn). |
| **Random Oversampling** | Duplicating minority-class rows; simple but risks memorizing exact minority points. |
| **Random Undersampling** | Dropping majority-class rows; fast on huge data, discards potentially useful majority information. |
| **SMOTE** | Synthetic Minority Over-sampling Technique: interpolates new minority points between nearest minority neighbors. |
| **Focal Loss** | Down-weights easy majority examples via $(1 - p_t)^\gamma$ so neural nets focus on hard/minority cases. |
| **Probability Calibration** | Ensuring predicted probabilities reflect true event frequencies (note: resampling/weighting distorts raw probabilities!). |

## 6. Worked Example / Numerical
Suppose a fraud dataset has **10,000 training rows**: $N_0 = 9,900$ legitimate (`0`) and $N_1 = 100$ fraud (`1`) (1% positive rate):
1. **Accuracy Trap:** A dummy all-zero classifier gets **99.0% accuracy**, **0.0% Recall**, and **undefined/0.0 F1**.
2. **Balanced Class Weights (`class_weight='balanced'`):**
   - $w_0 = \frac{10000}{2 \times 9900} \approx 0.5051$
   - $w_1 = \frac{10000}{2 \times 100} = 50.0$
   - Ratio $w_1 / w_0 = 99:1$. Missing 1 fraud case now penalizes the loss **99x more** than falsely flagging 1 legitimate transaction.
3. **XGBoost `scale_pos_weight`:** Set `scale_pos_weight` $= N_0 / N_1 = 9900 / 100 = 99.0$.
4. **SMOTE:** If oversampling to 1:1 inside the training fold, SMOTE generates $9,900 - 100 = 9,800$ synthetic fraud points—**never** on the validation/test folds!

## 7. Advantages, Disadvantages & Trade-Offs
- **Class Weights / `scale_pos_weight`:** Zero extra data/memory, no synthetic noise, easy to tune; distorts predicted probabilities upward unless recalibrated.
- **Threshold Tuning (with calibrated probabilities):** Often **sufficient on its own** when the model already ranks positives well (high AUC) without distorting calibration!
- **SMOTE:** Helps linear/distance models form broader minority regions; struggles in high dimensions (Euclidean distance breaks down) and can generate noisy points overlapping the majority class.
- **Random Undersampling:** Great when $N = 100\text{M}$ rows and minority has 100k rows (fast training, plenty of signal); loses data on small datasets.

## 8. Comparison Table
| Technique | Modifies Data? | Preserves Calibration? | Best When | Main Risk |
| :--- | :---: | :---: | :--- | :--- |
| **Threshold Tuning** | No | **Yes** | Model ranks well (good ROC/PR-AUC) | Needs calibrated probabilities |
| **Class Weights** | No (loss only) | No (over-predicts positives) | Standard tabular / GBDT / Linear | Distorted probabilities |
| **Random Undersampling** | Yes (shrinks majority) | No | Massive datasets ($>1\text{M}$ rows) | Discards useful majority boundary info |
| **SMOTE** | Yes (adds synthetic minority) | No | Low-dim tabular, small minority count | Noise in high dims; leakage if outside CV |
| **Focal Loss** | No (loss only) | No | Deep learning / object detection | Extra hyperparameter ($\gamma$) |

## 9. Real-World Usage
- **Fraud & Anomaly Detection:** Combines **cost-sensitive thresholding** (or `scale_pos_weight`), PR-AUC evaluation, and **EasyEnsemble** (bagging multiple undersampled majority subsets with all minority samples).
- **Object Detection (RetinaNet):** Uses **Focal Loss** because 99.9% of image anchor boxes are background ("no object").

## 10. Common Misconceptions
1. **"You MUST balance the dataset with SMOTE for every imbalanced problem."** — False! Modern GBDTs and Logistic Regression with well-tuned thresholds often outperform SMOTE, and recent studies show SMOTE rarely beats proper class weighting + threshold tuning on calibrated models.
2. **"Apply SMOTE to the whole dataset before train-test split."** — False! That causes severe data leakage and inflates CV scores.
3. **"Class-weighted models output true probabilities."** — False! Upweighting positives by $99\times$ shifts predicted probabilities dramatically upward; if you need true risk probabilities (e.g., expected dollar loss), recalibrate with Platt scaling or Isotonic regression (or don't resample and just tune the threshold!).

## 11. Quick Revision
- Never evaluate imbalanced data with **Accuracy**; use **PR-AUC**, **F1 / $F_\beta$**, **Recall@Precision**, or **expected cost**.
- **Threshold tuning** preserves probability calibration; **class weights** and **resampling** distort it.
- Always run **SMOTE / undersampling strictly inside training folds** (`imblearn.pipeline.Pipeline`).
- Never oversample or undersample the **validation or test sets**.
- **1-Minute Spoken Interview Answer:** "On imbalanced data, accuracy is misleading because predicting the majority class gives high accuracy with zero minority recall. First, I switch to appropriate metrics like PR-AUC, F1, or business cost. Second, before touching the data, I often train a well-calibrated model as-is and tune the decision threshold to match the precision-recall or cost trade-off—since tuning the threshold preserves probability calibration. If the model still under-predicts minority patterns, I use class weights (like `scale_pos_weight` in XGBoost) or resampling like SMOTE and undersampling, always encapsulated inside each training fold of cross-validation so the validation and test sets remain at the true production distribution."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Why is Accuracy a bad metric for imbalanced datasets?</summary>

- **Concise Answer (2–5 sentences):** When 99% of samples are negative, a trivial model that predicts negative for every input achieves 99% accuracy while achieving 0% recall on the minority class we actually care about. Better metrics are Precision, Recall, $F_1$/$F_\beta$, and Precision-Recall AUC (PR-AUC).
- **Go Deeper:** Even ROC-AUC can look deceptively high on extreme imbalance (e.g., 10,000 negatives vs. 10 positives) because FPR = FP / 10,000 stays tiny even with 200 false positives; PR-AUC focuses directly on minority precision.
- **Likely Follow-Up:** *When is Accuracy actually fine?* — When classes are roughly balanced (e.g., 50/50) and FP and FN carry equal cost.
- **Common Trap:** Reporting "99.5% accuracy!" in an interview for a fraud or disease detection problem.
</details>

<details>
<summary>2. [Basic] What does `class_weight='balanced'` do mathematically?</summary>

- **Concise Answer (2–5 sentences):** It assigns each class $c$ a weight inversely proportional to its frequency: $w_c = \frac{N}{K \cdot N_c}$, where $N$ is total samples, $K$ is number of classes, and $N_c$ is samples in class $c$. This scales the loss contribution of minority mistakes upward so total loss is balanced across classes.
- **Go Deeper:** In binary classification ($K=2$), if $N_0=900, N_1=100$, then $w_0 = 1000/1800 = 0.556$ and $w_1 = 1000/200 = 5.0$ (ratio 9:1).
- **Likely Follow-Up:** *How does this affect predicted probabilities?* — It shifts predicted probabilities toward 0.5+ for positives; you must recalibrate if you need true calibrated probabilities.
- **Common Trap:** Thinking `class_weight='balanced'` duplicates rows in memory—it only reweights the loss function.
</details>

<details>
<summary>3. [Intermediate] Explain how SMOTE works and when it can hurt performance.</summary>

- **Concise Answer (2–5 sentences):** SMOTE selects a minority example, finds its $k$ nearest minority neighbors, and creates synthetic examples along the line segments connecting them. It can hurt in high-dimensional spaces (where Euclidean neighbors aren't meaningful), when minority points overlap heavily with majority points (creating noisy border points), or when applied before CV splitting (leakage).
- **Go Deeper:** Variants like **Borderline-SMOTE** and **ADASYN** focus synthetic generation near the decision boundary, while **SMOTE-ENN** cleans overlapping majority/minority points afterward.
- **Likely Follow-Up:** *Does SMOTE work natively on categorical features?* — Standard SMOTE uses Euclidean interpolation and fails on categoricals; use **SMOTENC** (SMOTE for Nominal and Continuous) instead.
- **Common Trap:** Applying SMOTE to a 10,000-column sparse TF-IDF matrix or before `train_test_split`.
</details>

<details>
<summary>4. [Intermediate] When is Threshold Tuning better than Resampling or Class Weighting?</summary>

- **Concise Answer (2–5 sentences):** Threshold tuning is better whenever your model already separates the classes well (good ranking/AUC) and you need **calibrated probabilities** (e.g., for expected value = $P(\text{fraud}) \times \text{amount}$). Unlike resampling or class weights, moving the classification threshold from 0.5 to 0.05 leaves the underlying probability estimates completely undistorted.
- **Go Deeper:** For Logistic Regression, changing class weights mostly shifts the intercept (equivalent to shifting the threshold!), though with L2 regularisation it can slightly change feature weights too.
- **Likely Follow-Up:** *How do you pick the optimal threshold?* — On a validation set, sweep thresholds to maximize $F_\beta$, meet a Precision/Recall constraint, or minimize expected cost.
- **Common Trap:** Tuning the threshold on the test set or using default `0.5` on imbalanced problems.
</details>

<details>
<summary>5. [Intermediate] What is the difference between Oversampling and Undersampling, and when is Undersampling preferred?</summary>

- **Concise Answer (2–5 sentences):** Oversampling increases minority examples (via duplication or SMOTE), keeping all majority data at the cost of slower training and potential overfitting. Undersampling removes majority examples, speeding up training at the cost of discarding data. Undersampling is preferred on massive datasets (e.g., 50M majority rows, 500k minority rows) where you still have plenty of data after downsampling.
- **Go Deeper:** You can also use **EasyEnsemble**—train 10 models, each on all minority rows + a different random subset of majority rows, and average them so zero majority data is wasted.
- **Likely Follow-Up:** *Should you ever undersample the test set?* — Never; test evaluation must reflect real-world class priors.
- **Common Trap:** Random undersampling when you only have 1,000 total rows—you'll starve the model of data.
</details>

<details>
<summary>6. [Advanced] How does Focal Loss address severe class imbalance in Deep Learning?</summary>

- **Concise Answer (2–5 sentences):** Standard cross-entropy lets millions of easy, well-classified majority examples overwhelm the gradient. Focal Loss multiplies cross-entropy by $(1 - p_t)^\gamma$ (with $\gamma > 0$, typically $2$): when an example is already confidently right ($p_t = 0.99$), $(1-0.99)^2 = 0.0001$ crushes its loss, focusing gradients on hard, misclassified minority examples.
- **Go Deeper:** Often combined with an $\alpha$ class-balancing factor: $\text{FL}(p_t) = -\alpha_t (1 - p_t)^\gamma \log(p_t)$.
- **Likely Follow-Up:** *What happens if there is heavy label noise with Focal Loss?* — Since Focal Loss focuses on hard/misclassified examples, noisy mislabeled points get high gradients and can destabilize training!
- **Common Trap:** Using Focal Loss with $\gamma = 0$ thinking it's active—at $\gamma = 0$, it reduces to standard cross-entropy.
</details>

<details>
<summary>7. [Advanced] If you train on a 1:10 undersampled dataset (true prior 1:100), how do you recalibrate predicted probabilities back to the true prior?</summary>

- **Concise Answer (2–5 sentences):** Using Bayes' prior-shift correction (log-odds offset): $\text{logit}(p_{\text{true}}) = \text{logit}(p_{\text{sampled}}) - \log\left(\frac{\pi_{\text{sampled}} / (1 - \pi_{\text{sampled}})}{\pi_{\text{true}} / (1 - \pi_{\text{true}})}\right)$. Subtracting the log-odds ratio of the sampling rate analytically restores true calibrated probabilities without retraining.
- **Go Deeper:** Alternatively, fit Platt Scaling or Isotonic Regression on an **un-resampled** validation set.
- **Likely Follow-Up:** *Why does this matter in ad-tech CTR prediction?* — Ad auctions multiply `pCTR * bid`, so uncalibrated probabilities cause massive overbidding!
- **Common Trap:** Using raw probabilities from a 50/50 undersampled model directly in expected-value calculations.
</details>

<details>
<summary>8. [Advanced] When is Anomaly Detection (One-Class) better than Supervised Imbalanced Classification?</summary>

- **Concise Answer (2–5 sentences):** Use unsupervised/one-class anomaly detection (Isolation Forest, Autoencoders, One-Class SVM) when positive/fraud examples are extremely rare (e.g., $< 10$ labeled positives), unlabeled, or constantly mutating into brand-new attack patterns that historical labels don't cover. When you have hundreds+ of labeled positives representing recurring patterns, supervised GBDT with imbalance handling almost always beats unsupervised anomaly detection.
- **Go Deeper:** Many production fraud systems combine both: a supervised GBDT for known fraud patterns + an unsupervised anomaly score as a feature or fallback detector.
- **Likely Follow-Up:** *Why do supervised models usually beat anomaly detection when labels exist?* — Anomaly detection flags *any* rare event (like a legitimate billionaire buying a yacht), whereas supervised learning learns which rare patterns are actually fraudulent.
- **Common Trap:** Jumping to Isolation Forest when you already have 5,000 labeled fraud cases.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** A dataset has 19,600 negative and 400 positive training samples ($N=20,000$). Compute `class_weight='balanced'` for classes `0` and `1`, and XGBoost's `scale_pos_weight`.

<details>
<summary>Solution 1</summary>

- $w_0 = \frac{20000}{2 \times 19600} \approx 0.5102$.
- $w_1 = \frac{20000}{2 \times 400} = 25.0$.
- `scale_pos_weight` $= 19600 / 400 = 49.0$.
</details>

**Problem 2:** A colleague runs `SMOTE().fit_resample(X, y)` and then `cross_val_score(RandomForestClassifier(), X_res, y_res, cv=5)`, getting F1 = 0.96, while production F1 is 0.42. Explain why and how to fix it.

<details>
<summary>Solution 2</summary>

SMOTE was applied *before* CV splitting, so synthetic points interpolated from validation-fold minority neighbors leaked into training folds. Fix by using `imblearn.pipeline.Pipeline([('smote', SMOTE()), ('rf', RandomForestClassifier())])` inside `cross_val_score` so SMOTE runs only on each training fold.
</details>

## 14. Further Reading
- [imbalanced-learn Documentation](https://imbalanced-learn.org/stable/)
- [Lin et al. (2017) — Focal Loss for Dense Object Detection](https://arxiv.org/abs/1708.02002)

---
**Navigation:** [Previous: Feature Engineering & Selection](./02-feature-engineering-and-selection.md) | [Module Index](./README.md) | [Next: Dimensionality Reduction & PCA](./04-dimensionality-reduction-pca.md)
