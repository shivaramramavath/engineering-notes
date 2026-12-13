# Random Forest and Bagging

> **Summary:** Variance-reducing ensemble methods that train many independent decision trees on bootstrap samples of the data (and random feature subsets in Random Forests) and average or majority-vote their predictions.

| Attribute | Details |
| :--- | :--- |
| **Subject** | ML Core |
| **Level** | Intermediate |
| **Prerequisites** | [Decision Trees](./05-decision-trees.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 20–25 min |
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
**Bagging (Bootstrap Aggregating)** trains $B$ base learners (typically unpruned decision trees) in **parallel**, each on a different bootstrap sample (sampling $n$ rows with replacement), and combines them via majority vote (classification) or averaging (regression). **Random Forest** extends bagging by also sampling a random subset of $m$ features (`max_features`, typically $\sqrt{d}$ for classification or $d/3$ for regression) at **every split**, decorrelating the trees.

---

## 2. Why It Exists
A single deep decision tree has low bias but **very high variance**—it overfits noise and changes drastically if a few rows are altered. Averaging $B$ low-bias, high-variance trees cancels out individual errors and slashes variance without increasing bias.

---

## 3. Intuition & Analogy
Imagine asking 100 doctors to diagnose a patient. If all 100 doctors read the exact same textbook and look at the exact same dominant symptom first, they will all make the same mistake (correlated trees in plain bagging). Instead, if you give each doctor a slightly different patient history subset (bootstrapping) and force each doctor at every step to consider only a random handful of lab tests (feature subsampling), their mistakes become independent—and their majority vote is far more accurate than any single expert.

---

## 4. How It Works

```mermaid
flowchart LR
    A["Training Data (n samples, d features)"] --> B1["Bootstrap Sample 1"]
    A --> B2["Bootstrap Sample 2"]
    A --> B3["Bootstrap Sample B"]
    B1 --> T1["Tree 1 (random m features per split)"]
    B2 --> T2["Tree 2 (random m features per split)"]
    B3 --> T3["Tree B (random m features per split)"]
    T1 --> C["Aggregate: Majority Vote or Mean"]
    T2 --> C
    T3 --> C
```

### Step-by-Step Mechanics
1. **Bootstrap Sampling:** For each tree $b = 1, \dots, B$, draw $n$ samples **with replacement** from the training set. On average, each bootstrap sample contains $\approx 63.2\%$ unique rows; the remaining $\approx 36.8\%$ are **Out-of-Bag (OOB)** samples.
2. **Feature Subsampling (Random Forest):** At each split node in each tree, consider only $m \approx \sqrt{d}$ (classification) or $m \approx d/3$ (regression) randomly chosen features instead of all $d$ features.
3. **Parallel Training:** Trees are grown deep (low bias) independently in parallel.
4. **Aggregation & OOB Error:**
   - **Inference:** Average predicted probabilities/values across all $B$ trees.
   - **OOB Validation:** Evaluate each training sample $i$ using only the $\approx 36.8\%$ of trees that did *not* see $i$ during training—giving a free, unbiased validation estimate.

---

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Bootstrap Sample** | Random sample of size $n$ drawn *with replacement* from the original $n$-row dataset. |
| **Out-of-Bag (OOB) Samples** | The $\approx 36.8\%$ of training rows omitted from a given tree's bootstrap sample. |
| **Tree Decorrelation** | Reducing pairwise correlation $\rho$ between trees via random feature subsampling (`max_features`). |
| **Variance of Average** | $\rho\sigma^2 + \frac{1-\rho}{B}\sigma^2$; shows why reducing $\rho$ is crucial as $B$ grows. |
| **Extra-Trees (Extremely Randomized Trees)** | Variant that picks split thresholds *randomly* for the $m$ candidate features, further reducing variance and training time. |

---

## 6. Worked Example / Numerical
Suppose a single unpruned decision tree has prediction variance $\sigma^2 = 1.0$.

1. **Why OOB is $\approx 36.8\%$:**
   Probability a specific row is *not* picked in 1 draw is $1 - \frac{1}{n}$. Across $n$ independent draws:
   $$\lim_{n \to \infty} \left(1 - \frac{1}{n}\right)^n = e^{-1} \approx \mathbf{0.3679} \text{ (36.8\%)}$$

2. **Variance Reduction with $B = 100$ Trees:**
   The variance of the average of $B$ identically distributed trees with pairwise correlation $\rho$ is:
   $$\text{Var}\left(\frac{1}{B}\sum_{b=1}^B T_b\right) = \rho\sigma^2 + \frac{1 - \rho}{B}\sigma^2$$
   - **Plain Bagging ($\rho = 0.60$):**
     $$\text{Var} = 0.60(1.0) + \frac{0.40}{100}(1.0) = 0.600 + 0.004 = \mathbf{0.604}$$
   - **Random Forest ($\rho = 0.15$ via `max_features`):**
     $$\text{Var} = 0.15(1.0) + \frac{0.85}{100}(1.0) = 0.150 + 0.0085 = \mathbf{0.1585}$$
   *(Decorrelating trees cuts ensemble variance nearly 4x further than plain bagging!)*

---

## 7. Advantages, Disadvantages & Trade-Offs
- **Advantages:**
  - Strong out-of-the-box accuracy on tabular data with minimal hyperparameter tuning.
  - Robust to outliers, noise, and irrelevant features; **no feature scaling needed**.
  - Embarrassingly parallel training; free **OOB error** estimate.
- **Disadvantages:**
  - Large memory footprint and slower inference than a single tree or linear model when $B$ is large.
  - Loses single-tree white-box interpretability (requires SHAP or permutation importance).
  - **Cannot extrapolate** in regression (still bounded by min/max training targets).
- **Trade-Offs:**
  - Increasing `n_estimators` ($B$) reduces variance and **never overfits** (error plateaus, though compute/memory grows).

---

## 8. Comparison Table
| Aspect | Single Decision Tree | Bagging | Random Forest | Extra-Trees |
| :--- | :--- | :--- | :--- | :--- |
| **Data Sampling** | Full dataset | Bootstrap ($63.2\%$) | Bootstrap ($63.2\%$) | Full dataset (default) |
| **Feature Subsampling** | No (all $d$) | No (all $d$) | Yes ($\sqrt{d}$ per split) | Yes ($\sqrt{d}$ per split) |
| **Split Thresholds** | Optimal greedy | Optimal greedy | Optimal greedy | **Random thresholds** |
| **Tree Correlation $\rho$** | N/A | High | Low | Very low |
| **Variance** | Very high | Moderate | Low | Very low (slightly higher bias) |

---

## 9. Real-World Usage
- **Tabular Classification & Regression Baseline:** Standard first strong non-linear benchmark on structured business, healthcare, and fraud datasets.
- **Feature Importance Screening:** Ranking informative features via permutation importance before building downstream models.

---

## 10. Common Misconceptions
- **"Adding more trees (`n_estimators`) to a Random Forest causes overfitting."** False. By the Law of Large Numbers, averaging more i.i.d./decorrelated trees converges to a fixed generalization error ($\rho \sigma^2$) and does *not* overfit—unlike Boosting, where too many trees *can* overfit.
- **"Random Forest reduces bias."** False. Bagging/Random Forest primarily reduces **variance**; its bias is roughly equal to (or slightly higher than, due to `max_features`) a single unpruned tree.
- **"Gini / Mean Decrease in Impurity (MDI) feature importance is unbiased."** False. MDI is biased toward high-cardinality and continuous features; use **Permutation Importance** or **SHAP** on a validation set instead.

---

## 11. Quick Revision
- **Bagging** = Bootstrap samples + parallel trees + average/vote $\rightarrow$ reduces **variance**.
- **Random Forest** = Bagging + random `max_features` ($\sqrt{d}$) at every split $\rightarrow$ **decorrelates trees** ($\downarrow \rho$).
- **OOB samples** ($\approx 36.8\%$ per tree) provide a built-in validation estimate.
- Increasing `n_estimators` does **not** cause overfitting in Random Forests.
- Still **scale-invariant** and **cannot extrapolate** in regression.
- **1-Minute Spoken Interview Answer:** "Bagging reduces the high variance of individual decision trees by training many deep trees in parallel on different bootstrap samples—each containing about 63.2% of the data—and averaging their predictions. Random Forest improves on plain bagging by also sampling a random subset of features at every split, typically $\sqrt{d}$ for classification. This decorrelates the trees so a single dominant feature doesn't make every tree look the same, dropping ensemble variance from $\rho\sigma^2 + \frac{1-\rho}{B}\sigma^2$ much further. Random Forests don't need feature scaling, give a free Out-of-Bag validation score from the remaining 36.8% of samples, and don't overfit simply by adding more trees."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the difference between Bagging and Random Forest?</summary>

- **Concise Answer (2–5 sentences):** Bagging trains multiple trees on bootstrap samples of rows, considering all $d$ features at every split. Random Forest adds **feature subsampling** (`max_features`, e.g., $\sqrt{d}$) at each split, which decorrelates the trees so strong predictors don't dominate every tree identically.
- **Go Deeper:** In `scikit-learn`, `BaggingClassifier` with `max_features=1.0` is plain bagging; `RandomForestClassifier` defaults to `max_features='sqrt'`.
- **Likely Follow-Up:** When does Random Forest reduce to Bagging? *Answer:* When `max_features=1.0` (all $d$ features considered at every split).
- **Common Trap:** Saying Random Forest samples features once per *tree* rather than once per *split* (sampling per split is standard and works better).
</details>

<details>
<summary>2. [Basic] What is Out-of-Bag (OOB) error, and why is it approximately 36.8%?</summary>

- **Concise Answer (2–5 sentences):** In each bootstrap sample of size $n$ drawn with replacement, the probability a specific row is never selected is $(1 - 1/n)^n \approx e^{-1} \approx 36.8\%$. These left-out rows are Out-of-Bag (OOB) samples for that tree. Evaluating each row using only the trees that didn't train on it yields an unbiased OOB validation score without needing a separate validation split.
- **Go Deeper:** OOB error behaves similarly to $k$-fold cross-validation as $B$ becomes large.
- **Likely Follow-Up:** Can OOB replace cross-validation completely? *Answer:* It's great for quick estimates, but for hyperparameter tuning or comparing against non-bagged models, k-fold CV on identical folds is cleaner.
- **Common Trap:** Thinking OOB samples are drawn as a separate fixed holdout set before training starts.
</details>

<details>
<summary>3. [Basic] Does Random Forest reduce bias or variance?</summary>

- **Concise Answer (2–5 sentences):** Random Forest primarily reduces **variance** by averaging many decorrelated, low-bias (deep) trees. It does not reduce bias—in fact, restricting `max_features` can slightly *increase* individual tree bias, which is more than offset by the large variance drop.
- **Go Deeper:** By contrast, **Boosting** (like XGBoost) starts with high-bias shallow trees and sequentially reduces **bias** (and variance via shrinkage).
- **Likely Follow-Up:** Why do we grow trees deep in Random Forest instead of using shallow stumps? *Answer:* Because bagging only reduces variance, base learners need to have low bias already.
- **Common Trap:** Claiming Random Forest reduces both bias and variance equally.
</details>

<details>
<summary>4. [Intermediate] Why doesn't adding more trees (`n_estimators`) overfit a Random Forest?</summary>

- **Concise Answer (2–5 sentences):** Because each tree is trained independently on a random bootstrap sample, the ensemble prediction is a sample average of identically distributed trees. As $B \to \infty$, the variance term $\frac{1-\rho}{B}\sigma^2 \to 0$ and the generalization error converges to a fixed limit $\rho\sigma^2$ rather than increasing.
- **Go Deeper:** Overfitting in a Random Forest comes from *tree complexity* (e.g., `max_depth=None` on noisy data with small `n_estimators` or high `max_features`), not from increasing `n_estimators`.
- **Likely Follow-Up:** Does the same hold for Gradient Boosting? *Answer:* No! In boosting, each tree fits the residuals of previous trees, so too many trees will memorize training noise and overfit.
- **Common Trap:** Assuming all tree ensembles overfit as `n_estimators` grows.
</details>

<details>
<summary>5. [Intermediate] Why is default impurity-based (MDI) feature importance unreliable, and what should you use instead?</summary>

- **Concise Answer (2–5 sentences):** Mean Decrease in Impurity (MDI) sums Gini/Entropy reductions on the *training* set, which artificially inflates the importance of continuous or high-cardinality features (more candidate split points = more chances to reduce training impurity by luck). Instead, use **Permutation Importance** on a validation set or **SHAP (TreeSHAP)** values.
- **Go Deeper:** Even Permutation Importance has a caveat: if two features are highly correlated, permuting one barely drops accuracy because the trees use the correlated twin, splitting importance between them.
- **Likely Follow-Up:** How does Permutation Importance work? *Answer:* Shuffle one feature column in the validation set and measure the drop in validation metric.
- **Common Trap:** Reporting `feature_importances_` directly without mentioning cardinality bias or correlated-feature dilution.
</details>

<details>
<summary>6. [Intermediate] How does Random Forest handle missing values and imbalanced classes?</summary>

- **Concise Answer (2–5 sentences):** Standard `scikit-learn` `RandomForest` requires imputing missing values beforehand (though modern histogram/XGBoost/LightGBM trees learn optimal default split directions for `NaN`). For imbalanced classes, use `class_weight='balanced'` or `'balanced_subsample'` (which weights minority-class errors higher in Gini), or tune the predicted probability threshold.
- **Go Deeper:** `balanced_subsample` recomputes class weights for each individual bootstrap sample, which is slightly more accurate than global `balanced`.
- **Likely Follow-Up:** Does `class_weight='balanced'` distort predicted probabilities? *Answer:* Yes, it shifts `predict_proba` upward for the minority class.
- **Common Trap:** Assuming `RandomForestClassifier` handles `NaN` natively in all libraries.
</details>

<details>
<summary>7. [Advanced] Derive or explain the ensemble variance formula $\rho\sigma^2 + \frac{1-\rho}{B}\sigma^2$.</summary>

- **Concise Answer (2–5 sentences):** For $B$ identically distributed random variables $T_b$ each with variance $\sigma^2$ and pairwise correlation $\rho$, $\text{Var}\left(\frac{1}{B}\sum T_b\right) = \frac{1}{B^2}\left(\sum_{b=1}^B \text{Var}(T_b) + \sum_{b \ne c} \text{Cov}(T_b, T_c)\right) = \frac{1}{B^2}(B\sigma^2 + B(B-1)\rho\sigma^2) = \rho\sigma^2 + \frac{1-\rho}{B}\sigma^2$. As $B \to \infty$, the second term vanishes, leaving $\rho\sigma^2$ as the irreducible floor—proving why feature subsampling (lowering $\rho$) is essential.
- **Go Deeper:** Notice that if $\rho = 0$ (completely uncorrelated), variance drops as $\sigma^2 / B$; if $\rho = 1$ (identical trees), averaging gives zero benefit.
- **Likely Follow-Up:** What happens if `max_features` is set too small (e.g., `1`)? *Answer:* $\rho$ drops, but individual tree variance $\sigma^2$ and bias shoot up because trees are forced to split on useless features.
- **Common Trap:** Forgetting the $\rho\sigma^2$ floor and claiming variance goes to $0$ as $B \to \infty$.
</details>

<details>
<summary>8. [Advanced] Compare Random Forest and Extra-Trees (Extremely Randomized Trees).</summary>

- **Concise Answer (2–5 sentences):** Both sample `max_features` at each split, but Random Forest uses bootstrap samples and searches for the **optimal** split threshold per candidate feature, whereas Extra-Trees typically uses the full dataset and picks split thresholds **completely at random**, choosing the best among those random thresholds. Extra-Trees is faster to train and has lower variance (smoother boundaries), at the cost of slightly higher bias.
- **Go Deeper:** Extra-Trees often shines on noisy tabular datasets where optimal threshold search overfits local noise.
- **Likely Follow-Up:** Which is faster to train, Random Forest or Extra-Trees? *Answer:* Extra-Trees, because it skips sorting/evaluating all thresholds.
- **Common Trap:** Thinking Extra-Trees picks both the feature *and* the split purely randomly without checking Gini/MSE at all (it still picks the best among the $m$ random splits).
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** A dataset has $d = 64$ features. What is the typical `max_features` for a Random Forest Classifier vs. Regressor?
- **Solution:** Classifier: $\sqrt{64} = 8$. Regressor: $64 / 3 \approx 21$ (though `scikit-learn` now defaults to `1.0` for regression and `'sqrt'` for classification; ISLR recommends $d/3$ for regression).

**Problem 2:** If $B = 50$, $\sigma^2 = 0.8$, and $\rho = 0.2$, what is the ensemble variance?
- **Solution:** $\text{Var} = 0.2(0.8) + \frac{0.8}{50}(0.8) = 0.16 + 0.0128 = 0.1728$.

---

## 14. Further Reading
- [Scikit-Learn Ensemble Methods (Bagging & Random Forests)](https://scikit-learn.org/stable/modules/ensemble.html)
- [Breiman (2001) — Random Forests](https://link.springer.com/article/10.1023/A:1010933404324)
- [ISLR — Chapter 8.2: Bagging, Random Forests, Boosting](https://www.statlearning.com/)

---
**Navigation:** [Previous: Decision Trees](./05-decision-trees.md) | [Module Index](./README.md) | [Next: Boosting, Gradient Boosting & XGBoost](./07-boosting-gradient-boosting-xgboost.md)
