# Decision Trees

> **Summary:** A non-parametric supervised algorithm that recursively partitions feature space using axis-aligned splits chosen to maximize node purity (via Gini Impurity, Entropy/Information Gain, or MSE reduction).

| Attribute | Details |
| :--- | :--- |
| **Subject** | ML Core |
| **Level** | Beginner |
| **Prerequisites** | [Support Vector Machines (SVM)](./04-svm.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 25–30 min |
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
A Decision Tree (commonly CART — Classification and Regression Trees) is a flowchart-like model where each **internal node** tests a single feature against a threshold ($x_j \le t$), each **branch** represents the outcome of the test, and each **leaf node** outputs a class prediction (majority class / class proportions) or continuous value (mean target of samples in that leaf).

---

## 2. Why It Exists
Linear models fail on non-linear interactions without manual feature engineering, while kNN and RBF-SVM require feature scaling and struggle with interpretability. Decision Trees naturally capture non-linear feature interactions, handle mixed numeric/categorical data without scaling, and produce human-readable rules—forming the building blocks of Random Forests and Gradient Boosted Trees.

---

## 3. Intuition & Analogy
Playing a game of **20 Questions**: to identify an animal quickly, you don't ask random trivia—you ask the question that splits the remaining possibilities into the cleanest, most informative halves ("Does it have feathers?" $\rightarrow$ "Can it fly?"). Each question narrows down the uncertainty until you reach a confident answer at a leaf.

---

## 4. How It Works

```mermaid
flowchart TD
    A["Start at Root with All n Samples"] --> B["For Each Feature j and Threshold t"]
    B --> C["Compute Impurity Reduction (Gini Gain / Info Gain / MSE)"]
    C --> D["Pick Greedy Best Split (j*, t*)"]
    D --> E{"Stopping Criterion Met? (pure / max_depth / min_samples)"}
    E -- "No" --> F["Split into Left & Right Child Nodes"]
    F --> B
    E -- "Yes" --> G["Create Leaf: Majority Class or Mean y"]
```

### Step-by-Step Mechanics (CART)
1. **Impurity Criteria (Classification):**
   - **Gini Impurity:** Probability of misclassifying a randomly chosen element if labeled randomly according to the node's class distribution:
     $$G = 1 - \sum_{k=1}^K p_k^2$$
     (Binary: $2p(1-p)$; max $= 0.5$ at $50/50$, min $= 0$ when pure.)
   - **Entropy:** Information-theoretic uncertainty:
     $$H = -\sum_{k=1}^K p_k \log_2(p_k)$$
     (Binary: max $= 1.0$ bit at $50/50$, min $= 0$ when pure.)
2. **Split Quality (Information Gain / Gini Gain):**
   $$\text{Gain} = I_{\text{parent}} - \left(\frac{n_L}{n} I_L + \frac{n_R}{n} I_R\right)$$
3. **Regression Criterion (Variance / MSE Reduction):**
   Minimize weighted MSE of children: $\frac{n_L}{n}\text{MSE}_L + \frac{n_R}{n}\text{MSE}_R$.
4. **Greedy Recursion & Pruning:**
   Finding the globally optimal tree is NP-complete, so CART splits greedily top-down. To prevent overfitting, apply **pre-pruning** (`max_depth`, `min_samples_split`, `min_samples_leaf`) or **post-pruning** (Cost-Complexity Pruning with `ccp_alpha`).

---

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Gini Impurity** | $1 - \sum p_k^2$; measures how often a randomly chosen sample would be mislabeled. |
| **Entropy** | $-\sum p_k \log_2 p_k$; measures disorder/uncertainty in bits. |
| **Information Gain** | Reduction in Entropy after splitting on a feature: $H_{\text{parent}} - H_{\text{weighted\_children}}$. |
| **CART** | Classification and Regression Trees; builds binary trees using Gini (classification) or MSE (regression). |
| **Pre-Pruning** | Halting tree growth early via `max_depth`, `min_samples_leaf`, or minimum impurity decrease. |
| **Post-Pruning (Cost-Complexity)** | Growing a full tree and pruning weak subtrees minimizing $R_\alpha(T) = R(T) + \alpha |T|$. |

---

## 6. Worked Example / Numerical
A dataset has **14 samples** at the root node: **9 Yes**, **5 No**. A candidate split on Feature $A$ produces:
- **Left child (8 samples):** 7 Yes, 1 No
- **Right child (6 samples):** 2 Yes, 4 No

Compute both **Gini Gain** and **Entropy / Information Gain** for this split.

### Part A: Gini Impurity & Gini Gain
1. **Root Gini:**
   $$G_{\text{root}} = 1 - \left(\frac{9}{14}\right)^2 - \left(\frac{5}{14}\right)^2 = 1 - 0.4133 - 0.1276 = 0.4592$$
2. **Child Ginis:**
   - $G_L = 1 - \left(\frac{7}{8}\right)^2 - \left(\frac{1}{8}\right)^2 = 1 - 0.7656 - 0.0156 = 0.2188$
   - $G_R = 1 - \left(\frac{2}{6}\right)^2 - \left(\frac{4}{6}\right)^2 = 1 - 0.1111 - 0.4444 = 0.4444$
3. **Weighted Split Gini & Gain:**
   $$G_{\text{split}} = \frac{8}{14}(0.2188) + \frac{6}{14}(0.4444) = 0.1250 + 0.1905 = 0.3155$$
   $$\text{Gini Gain} = 0.4592 - 0.3155 = \mathbf{0.1437}$$

### Part B: Entropy & Information Gain
1. **Root Entropy:**
   $$H_{\text{root}} = -\frac{9}{14}\log_2\left(\frac{9}{14}\right) - \frac{5}{14}\log_2\left(\frac{5}{14}\right) = 0.4098 + 0.5305 = 0.9403 \text{ bits}$$
2. **Child Entropies:**
   - $H_L = -\frac{7}{8}\log_2\left(\frac{7}{8}\right) - \frac{1}{8}\log_2\left(\frac{1}{8}\right) = 0.1686 + 0.3750 = 0.5436 \text{ bits}$
   - $H_R = -\frac{2}{6}\log_2\left(\frac{2}{6}\right) - \frac{4}{6}\log_2\left(\frac{4}{6}\right) = 0.5283 + 0.3900 = 0.9183 \text{ bits}$
3. **Weighted Split Entropy & Information Gain:**
   $$H_{\text{split}} = \frac{8}{14}(0.5436) + \frac{6}{14}(0.9183) = 0.3106 + 0.3936 = 0.7042 \text{ bits}$$
   $$\text{Information Gain} = 0.9403 - 0.7042 = \mathbf{0.2361 \text{ bits}}$$

---

## 7. Advantages, Disadvantages & Trade-Offs
- **Advantages:**
  - **Scale-invariant:** Monotonic transformations (scaling, log) of features do not change split orderings.
  - Naturally captures non-linearities and feature interactions.
  - Fast $O(\text{depth})$ inference and white-box interpretability for shallow trees.
- **Disadvantages:**
  - **High variance (unstable):** Small changes in training data can produce a completely different tree.
  - **Overfits easily:** An unpruned tree memorizes training data (100% accuracy, poor generalization).
  - **Axis-aligned splits only:** Diagonal boundaries require a "staircase" of many splits.
  - **Cannot extrapolate** in regression (predicts constant leaf means outside the training range).
- **Trade-Offs:**
  - Shallow trees (`max_depth=3`) have low variance and high interpretability, but high bias; deep trees have low bias and high variance (fixed by ensembling into Random Forests).

---

## 8. Comparison Table
| Aspect | Gini Impurity | Entropy (Info Gain) | Regression MSE |
| :--- | :--- | :--- | :--- |
| **Task** | Classification | Classification | Regression |
| **Range (Binary)** | $[0, 0.5]$ | $[0, 1.0]$ | $[0, \infty)$ |
| **Computation Cost** | Faster (no $\log_2$) | Slightly slower ($\log_2$) | Fast (variance) |
| **Practical Difference** | Very similar trees (~98% identical) | Slightly more balanced splits | Minimizes squared residuals |

---

## 9. Real-World Usage
- **Rule Extraction & Explainable Decisions:** Credit/loan pre-screening or medical triage where explicit `if-else` rules must be audited.
- **Building Block of Ensembles:** Rarely deployed alone in high-stakes tabular ML; instead used as the base learner inside Random Forests, XGBoost, and LightGBM.

---

## 10. Common Misconceptions
- **"Decision Trees require feature scaling."** False. Splits depend only on rank order ($x_j \le t$), so scaling or monotonic transformations leave the tree unchanged.
- **"Entropy produces much better trees than Gini."** False. In practice they yield nearly identical splits; Gini is the default in `scikit-learn` because it avoids computing logarithms.
- **"Decision Tree regression can predict trends beyond the training range."** False. A regression tree outputs the average $y$ of training samples in each leaf, so it **cannot extrapolate** above the maximum or below the minimum training target.

---

## 11. Quick Revision
- Recursively partitions feature space with axis-aligned splits ($x_j \le t$).
- Classification splits maximize purity using **Gini** ($1 - \sum p_k^2$) or **Entropy** ($-\sum p_k \log_2 p_k$); regression minimizes **MSE**.
- **No feature scaling needed**; handles non-linear interactions natively.
- Unpruned trees have **low bias, very high variance** (severe overfitting).
- Control overfitting via `max_depth`, `min_samples_leaf`, `ccp_alpha`, or by ensembling (Random Forest / GBDT).
- Regression trees **cannot extrapolate** outside training target bounds.
- **1-Minute Spoken Interview Answer:** "A Decision Tree is a non-parametric model that recursively splits data along single-feature thresholds to create pure leaf nodes, using Gini impurity or Information Gain for classification and MSE reduction for regression. Its biggest strengths are that it requires no feature scaling, handles non-linear feature interactions naturally, and is easy to interpret when shallow. Its main weaknesses are high variance—small data changes can alter the whole tree—and a tendency to overfit if left unpruned, plus regression trees cannot extrapolate beyond training target values. In practice, we control overfitting with pruning hyperparameters like `max_depth` and `min_samples_leaf`, or ensemble trees via Random Forests and Gradient Boosting."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Compare Gini Impurity and Entropy. When would you choose one over the other?</summary>

- **Concise Answer (2–5 sentences):** Both measure node impurity and reach $0$ for pure nodes and their maximum at a uniform split ($0.5$ for binary Gini, $1.0$ for binary Entropy). Gini is slightly faster to compute because it avoids logarithms, while Entropy can occasionally favor slightly more balanced splits. In practice, they produce virtually identical trees, so Gini is a fine default.
- **Go Deeper:** Notice $G = 1 - \sum p_k^2$ is the first-order Taylor approximation of $\frac{1}{2\ln 2} H(p)$ around uniform distributions.
- **Likely Follow-Up:** Does changing from Gini to Entropy affect feature scaling? *Answer:* Neither requires feature scaling.
- **Common Trap:** Claiming Entropy is always more accurate than Gini.
</details>

<details>
<summary>2. [Basic] Why don't Decision Trees require feature scaling?</summary>

- **Concise Answer (2–5 sentences):** Decision Trees evaluate splits on one feature at a time using threshold comparisons ($x_j \le t$), which depend only on the relative rank ordering of values. Multiplying a feature by 1,000 or applying a monotonic transform like $\log(x)$ preserves rank order, so the split structure and predictions remain identical.
- **Go Deeper:** The only exception is if you compute distance-based metrics elsewhere in a pipeline, or if extreme float overflow occurs.
- **Likely Follow-Up:** Are Random Forests and XGBoost also scale-invariant? *Answer:* Yes, for the exact same reason.
- **Common Trap:** Saying trees need scaling when mixing features of different units (e.g., age vs. income).
</details>

<details>
<summary>3. [Basic] How does a Decision Tree handle overfitting?</summary>

- **Concise Answer (2–5 sentences):** Left unconstrained, a tree grows until every leaf is pure, memorizing noise. We prevent overfitting via **pre-pruning** (capping `max_depth`, increasing `min_samples_split` or `min_samples_leaf`, setting `min_impurity_decrease`) or **post-pruning** (Cost-Complexity Pruning via `ccp_alpha`, which removes branches whose impurity reduction doesn't justify the added leaf).
- **Go Deeper:** Increasing `min_samples_leaf` is often more effective than `max_depth` alone because it prevents isolated 1-sample outlier leaves.
- **Likely Follow-Up:** What is the bias-variance effect of decreasing `max_depth`? *Answer:* Increases bias, decreases variance.
- **Common Trap:** Confusing pre-pruning with post-pruning (cost-complexity pruning).
</details>

<details>
<summary>4. [Intermediate] Why are Decision Trees biased toward high-cardinality features when using Information Gain?</summary>

- **Concise Answer (2–5 sentences):** A high-cardinality categorical feature (like `user_id` or `zip_code`) can partition a node into many tiny, nearly pure child nodes, yielding massive Information Gain even if the feature is pure noise. Gain Ratio (used in C4.5) fixes this by dividing Information Gain by the Split Information (entropy of the split sizes), and CART mitigates it by forcing binary splits.
- **Go Deeper:** Even in binary CART, a categorical feature with $K$ levels has $2^{K-1}-1$ possible binary subsets, creating a multiple-testing bias toward high-cardinality categories.
- **Likely Follow-Up:** How does scikit-learn's `DecisionTreeClassifier` handle categoricals? *Answer:* It requires numeric encoding (one-hot or ordinal); LightGBM/XGBoost have native optimal categorical partitioning.
- **Common Trap:** Forgetting that Gain Ratio was specifically invented to fix Information Gain's cardinality bias.
</details>

<details>
<summary>5. [Intermediate] Why can't a Decision Tree (or Random Forest) extrapolate in regression?</summary>

- **Concise Answer (2–5 sentences):** Every leaf node in a regression tree predicts the **mean** of the training target values that fell into that leaf. For any unseen test point—even one with $x = 10{,}000$ far outside the training range $[0, 100]$—it simply lands in the rightmost leaf and receives that leaf's constant training average.
- **Go Deeper:** This is why tree models fail on time-series with an upward trend unless the trend is detrended or modeled with a linear model first.
- **Likely Follow-Up:** How can you combine Linear Regression and Trees to fix this? *Answer:* Fit a linear trend model first and train a tree/GBDT on the residuals (or use linear-tree hybrids).
- **Common Trap:** Assuming XGBoost or Random Forest can extrapolate just because they are more powerful ensembles.
</details>

<details>
<summary>6. [Intermediate] What is the time complexity of training a balanced Decision Tree?</summary>

- **Concise Answer (2–5 sentences):** With $n$ samples and $d$ features, sorting each feature at the root takes $O(dn \log n)$, or if pre-sorted once, scanning thresholds across all nodes at each of the $O(\log n)$ depth levels takes $O(dn)$ per level—giving $O(dn \log n)$ total training time. Inference is $O(\text{depth})$, typically $O(\log n)$.
- **Go Deeper:** Modern GBDTs (XGBoost/LightGBM) use **histogram binning** (256 bins) to avoid sorting, reducing split finding from $O(n \log n)$ to $O(\text{bins})$.
- **Likely Follow-Up:** What is the worst-case depth of an unpruned tree? *Answer:* $O(n)$, making worst-case training $O(d n^2)$.
- **Common Trap:** Forgetting the feature count $d$ in the training complexity.
</details>

<details>
<summary>7. [Intermediate] Why do Decision Trees struggle with diagonal decision boundaries (e.g., $x_1 + x_2 > 0$)?</summary>

- **Concise Answer (2–5 sentences):** Standard CART trees only make **axis-aligned** splits ($x_j \le t$). Approximating a diagonal hyperplane requires a deep staircase of alternating $x_1$ and $x_2$ splits, which wastes tree depth, fragments data into small leaves, and increases variance.
- **Go Deeper:** Oblique decision trees allow linear combinations $\mathbf{w}^\top \mathbf{x} \le t$ at each node, though they are much more expensive to train.
- **Likely Follow-Up:** How can you help a standard tree on such data? *Answer:* Engineer the interaction/difference feature (e.g., $x_1 + x_2$) or rotate features via PCA.
- **Common Trap:** Thinking trees can represent any boundary with just 1 or 2 splits.
</details>

<details>
<summary>8. [Advanced] How does Cost-Complexity Pruning (`ccp_alpha`) work mathematically?</summary>

- **Concise Answer (2–5 sentences):** Cost-Complexity Pruning minimizes $R_\alpha(T) = R(T) + \alpha |T|$, where $R(T)$ is the total leaf impurity/error of tree $T$, $|T|$ is the number of leaves, and $\alpha \ge 0$ is the complexity penalty. Starting from a full tree, it iteratively computes the "weakest link" subtree whose per-leaf impurity reduction $\frac{R(t) - R(T_t)}{|T_t| - 1}$ is smallest, pruning subtrees whenever that ratio is below $\alpha$.
- **Go Deeper:** Sweeping $\alpha$ from $0$ to $\infty$ generates a finite sequence of nested subtrees, and the optimal $\alpha$ is selected via cross-validation.
- **Likely Follow-Up:** Why is post-pruning often better than pre-pruning? *Answer:* Pre-pruning can stop early before an XOR-like interaction (where a single split looks useless, but the *next* split is highly informative) is discovered.
- **Common Trap:** Thinking `ccp_alpha` caps `max_depth` directly rather than penalizing total leaf count $|T|$.
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** A node has 10 samples: 5 Class A, 5 Class B. What are its Gini Impurity and Entropy?
- **Solution:**
  - Gini $= 1 - 0.5^2 - 0.5^2 = 0.5$.
  - Entropy $= -0.5\log_2(0.5) - 0.5\log_2(0.5) = 1.0$ bit.

**Problem 2:** A regression node has targets $[2, 4, 6, 8]$. Splitting into Left $[2, 4]$ and Right $[6, 8]$, compute the MSE before and after the split.
- **Solution:**
  - Parent mean $= 5$; $\text{MSE}_{\text{parent}} = \frac{9 + 1 + 1 + 9}{4} = 5.0$.
  - Left mean $= 3$; $\text{MSE}_L = \frac{1 + 1}{2} = 1.0$. Right mean $= 7$; $\text{MSE}_R = 1.0$.
  - Weighted split MSE $= \frac{2}{4}(1.0) + \frac{2}{4}(1.0) = 1.0$ (MSE reduced by $4.0$).

---

## 14. Further Reading
- [Scikit-Learn Decision Trees Documentation](https://scikit-learn.org/stable/modules/tree.html)
- [ISLR — Chapter 8: Tree-Based Methods](https://www.statlearning.com/)
- [Breiman et al. (1984) — Classification and Regression Trees (CART)](https://www.routledge.com/Classification-and-Regression-Trees/Breiman-Friedman-Stone-Olshen/p/book/9780412048418)

---
**Navigation:** [Previous: Support Vector Machines (SVM)](./04-svm.md) | [Module Index](./README.md) | [Next: Random Forest & Bagging](./06-random-forest-and-bagging.md)
