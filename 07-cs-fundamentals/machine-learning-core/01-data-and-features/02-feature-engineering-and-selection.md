# Feature Engineering & Selection

> **Summary:** Feature engineering creates informative representations from raw inputs using domain knowledge and transformations, while feature selection removes redundant or noisy features via Filter, Wrapper, or Embedded methods to improve generalization, speed, and interpretability.

| Attribute | Details |
| :--- | :--- |
| **Subject** | ML Core |
| **Level** | Intermediate |
| **Prerequisites** | [01-scaling-and-encoding.md](./01-scaling-and-encoding.md) |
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
- **Feature Engineering:** Transforming raw data into predictive signals—e.g., ratios (`debt_to_income`), polynomial/interaction terms ($x_1 x_2$), log transforms (`log1p`), datetime decomposition (`hour`, `is_weekend`, cyclical `sin/cos`), and rolling window aggregations (`tx_count_last_24h`).
- **Feature Selection:** Choosing a subset of the most relevant features using three families:
  1. **Filter Methods:** Model-agnostic statistical scores (Pearson correlation, Mutual Information, Chi-squared, ANOVA F-test, Variance Threshold).
  2. **Wrapper Methods:** Search over feature subsets by training and evaluating an actual model (Forward/Backward Selection, Recursive Feature Elimination — RFE).
  3. **Embedded Methods:** Selection built directly into model training (Lasso L1 zeroing weights, Tree/GBDT split importance, Permutation Importance).

## 2. Why It Exists
"Applied machine learning is basically feature engineering" (Andrew Ng). Even strong algorithms struggle if the signal is buried in raw ratios or timestamps (e.g., a linear model cannot learn `BMI = weight / height^2` from raw `weight` and `height` alone). Conversely, feeding 500 noisy or collinear features causes the **curse of dimensionality**, overfitting, and slow inference.

## 3. Intuition & Analogy
- **Feature Engineering:** Giving a chef pre-chopped, seasoned ingredients instead of whole raw coconuts and unpeeled garlic—even a basic cook can now make a great dish.
- **Feature Selection:** Packing a carry-on suitcase—removing duplicate shirts and dead weight so you travel faster without losing essentials.

## 4. How It Works
```mermaid
flowchart LR
    Raw[Raw Features] --> FE[Feature Engineering: Ratios, Logs, Lags, Cyclical]
    FE --> FS{Feature Selection}
    FS -->|Fast Pre-filter| Filter[Filter: Corr, MI, Variance]
    FS -->|Model-Driven| Embedded[Embedded: L1 Lasso, GBDT Importance]
    FS -->|Exhaustive Subset| Wrapper[Wrapper: RFE / Forward Selection]
    Filter & Embedded & Wrapper --> Final[Compact Feature Set -> Train]
```

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Interaction Feature** | Product or ratio combining two+ features (e.g., `price_per_sqft = price / sqft`). |
| **Cyclical Encoding** | Mapping periodic features (hour 0–23, month 1–12) to $(\sin(2\pi t/T), \cos(2\pi t/T))$ so 23:00 is close to 00:00. |
| **Filter Method** | Ranks features using statistical tests independent of any downstream ML model. |
| **Wrapper Method (RFE)** | Recursively trains a model and prunes the weakest features until $k$ remain. |
| **Embedded Method** | Performs feature selection as part of optimization (e.g., L1 penalty or tree splits). |
| **Permutation Importance** | Measures drop in validation score when a single feature column is randomly shuffled. |

## 6. Worked Example / Numerical
Suppose we predict **house price** from `price_raw`? No—from `total_rooms`, `bedrooms`, `area_sqft`, and `hour_listed` ($0..23$):
1. **Ratio Feature:** `bedrooms_per_room = bedrooms / total_rooms` (a 4-bedroom house with 5 rooms is very different from a 4-bedroom mansion with 20 rooms).
2. **Cyclical Time:** `hour = 23` and `hour = 0` are 1 hour apart, not 23! Using $T=24$:
   - At $t=0$: $\sin(0)=0.00,\ \cos(0)=1.00$.
   - At $t=23$: $\sin(2\pi \cdot 23/24) \approx -0.259,\ \cos(2\pi \cdot 23/24) \approx 0.966$.
   - Euclidean distance between `23:00` and `00:00` is now tiny ($\approx 0.26$), matching reality.
3. **Log Transform:** For right-skewed `area_sqft`, `log1p(area_sqft)` compresses extreme mansions and stabilizes linear regression residuals.

## 7. Advantages, Disadvantages & Trade-Offs
- **Filter Methods:** $O(p)$ super fast, zero overfitting to a specific model; ignores feature interactions (two individually weak features can be strong together, e.g., XOR).
- **Wrapper Methods (RFE):** Captures feature interactions and model-specific utility; $O(p^2)$ or exponential compute cost and high risk of overfitting to validation folds.
- **Embedded Methods:** Best balance of accuracy and speed; importance rankings can be biased (e.g., tree impurity importance favors high-cardinality numeric features).

## 8. Comparison Table
| Selection Family | Model-Dependent? | Captures Interactions? | Compute Cost | Examples |
| :--- | :---: | :---: | :---: | :--- |
| **Filter** | No | No (mostly univariate) | Very Low | Pearson Corr, Mutual Info, Chi-2, VIF |
| **Wrapper** | Yes | Yes | High | RFE, Forward/Backward Stepwise |
| **Embedded** | Yes | Yes | Medium | L1 (Lasso), Ridge/Tree Importance, Boruta |

## 9. Real-World Usage
- **Fraud Detection:** Real-time **velocity features** (`tx_count_last_10m`, `distinct_merchants_24h`, `amount_vs_user_90d_avg`) engineered in streaming engines (Flink/Feast) drive most of the model's lift.
- **Recommender Systems:** Cross-features (`user_age_bucket x item_category`) and historical CTR aggregations.

## 10. Common Misconceptions
1. **"Pearson correlation = 0 means the feature is useless."** — False! Pearson correlation only measures *linear* relationships; a parabolic $y = x^2$ centered at 0 has Pearson correlation $0$ while being 100% deterministic! Use **Mutual Information** or tree importance to detect non-linear signal.
2. **"High tree impurity (Gini) importance means the feature generalizes well."** — False; impurity importance is computed on *training* data and inflates high-cardinality continuous/ID features. Use **Permutation Importance** on the *validation* set instead.
3. **"Collinear features hurt prediction accuracy in all models."** — Multicollinearity destabilizes *linear model coefficients* and interpretability, but tree ensembles and L2-regularized models predict fine despite correlated features.

## 11. Quick Revision
- **Engineering:** Ratios, differences, log transforms (`log1p`), cyclical (`sin`/`cos`), rolling aggregations.
- **Filter:** Fast, univariate (Correlation, MI, Chi-2) — misses interactions.
- **Wrapper:** Slow, trains models on subsets (RFE) — captures interactions, risks overfitting.
- **Embedded:** Built into training (L1 Lasso, Tree splits).
- Prefer **Permutation Importance on validation data** over training Gini importance.
- **1-Minute Spoken Interview Answer:** "Feature engineering transforms raw columns into domain-meaningful signals—like ratios, log transforms for skewed distributions, cyclical sin/cos encodings for time, and rolling window aggregations—which often gives bigger gains than switching algorithms. For feature selection, we have three families: Filter methods like Mutual Information or correlation are fast pre-filters but miss feature interactions; Wrapper methods like RFE evaluate subsets directly with a model, capturing interactions at higher compute cost; and Embedded methods like L1 Lasso or tree-based importance select features during training. In practice, I combine domain features, a fast filter for zero-variance/redundant columns, and validation-set permutation importance to prune noisy features."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Compare Filter, Wrapper, and Embedded feature selection methods.</summary>

- **Concise Answer (2–5 sentences):** Filter methods rank features using statistical metrics (correlation, mutual information, chi-square) before modeling—they are fast but ignore feature interactions. Wrapper methods (like RFE) train a model repeatedly on different feature subsets—accurate but computationally expensive. Embedded methods (like L1 Lasso or tree split importance) perform selection natively during model training, balancing speed and interaction awareness.
- **Go Deeper:** In practice, a pipeline often uses a cheap Filter first (drop constant/near-duplicate features), then an Embedded method or RFE on the remaining candidates.
- **Likely Follow-Up:** *Which method is least likely to overfit?* — Filter methods (especially unsupervised variance filters), though any supervised selection must still run inside CV folds.
- **Common Trap:** Running supervised Filter selection (`SelectKBest` with $y$) *before* splitting train/test—that leaks labels!
</details>

<details>
<summary>2. [Basic] Why can Pearson correlation miss a strong predictive feature?</summary>

- **Concise Answer (2–5 sentences):** Pearson correlation only measures **linear** monotonic association between $X$ and $Y$. If the true relationship is non-linear (e.g., $Y = X^2$ over $[-10, 10]$, or a U-shaped age-vs-risk curve), Pearson correlation can be near zero even though $X$ strongly predicts $Y$.
- **Go Deeper:** **Mutual Information (MI)** measures *any* statistical dependency (linear or non-linear) between $X$ and $Y$.
- **Likely Follow-Up:** *What is the downside of Mutual Information?* — MI estimation on continuous variables is sensitive to binning/$k$-NN parameters and requires more samples.
- **Common Trap:** Dropping any feature with `|corr(X, y)| < 0.05` before trying a non-linear model like XGBoost.
</details>

<details>
<summary>3. [Intermediate] Why is Permutation Importance on a validation set better than Decision Tree Gini/MDI importance?</summary>

- **Concise Answer (2–5 sentences):** Default tree impurity importance (Mean Decrease in Impurity / Gini) is computed on the *training* set and systematically biases toward high-cardinality continuous features (which offer more split points to memorize noise). Permutation importance shuffles one feature at a time on a *held-out validation set* and measures the actual drop in validation metric, reflecting true generalization utility.
- **Go Deeper:** One caveat of permutation importance: if two features are strongly correlated (e.g., `weight_kg` and `weight_lbs`), shuffling one alone may show near-zero drop because the other compensates!
- **Likely Follow-Up:** *How do you handle correlated features in permutation importance?* — Group correlated features and permute them together, or drop redundant duplicates first.
- **Common Trap:** Reporting training-set `feature_importances_` as proof that a noisy ID column is predictive.
</details>

<details>
<summary>4. [Intermediate] Why encode `hour_of_day` (0–23) with `sin` and `cos` instead of leaving it as an integer?</summary>

- **Concise Answer (2–5 sentences):** As a raw integer, `23` and `0` appear maximally far apart ($|23 - 0| = 23$) even though 11 PM and midnight are adjacent. Encoding `sin(2π * hour / 24)` and `cos(2π * hour / 24)` maps hours onto a circle where 23:00 and 00:00 are close neighbors, helping linear, distance, and neural models.
- **Go Deeper:** You need *both* `sin` and `cos`—using only `sin` maps 6 AM and 6 PM (Wait: 0 AM and 12 PM both have `sin = 0`) to the same value!
- **Likely Follow-Up:** *Do Decision Trees need sin/cos cyclical encoding?* — Less so, since trees can isolate `[0, 1]` and `[22, 23]` with two splits, though cyclical features can still reduce tree depth.
- **Common Trap:** Using only `sin` without `cos`, creating ambiguous collisions.
</details>

<details>
<summary>5. [Intermediate] How do you detect and handle multicollinearity (correlated features)?</summary>

- **Concise Answer (2–5 sentences):** Detect multicollinearity using pairwise correlation heatmaps or **Variance Inflation Factor (VIF)** ($\text{VIF}_j = \frac{1}{1 - R_j^2}$, where $>5$ or $>10$ signals high collinearity). Handle it by dropping one of the redundant features, combining them (e.g., PCA), or using L2/Elastic Net regularisation.
- **Go Deeper:** Multicollinearity inflates the variance of linear regression coefficients, making weights flip signs unpredictably even if overall $R^2$ remains high.
- **Likely Follow-Up:** *Does multicollinearity break Random Forest or XGBoost predictions?* — Prediction accuracy usually stays fine, though feature importance gets split across the correlated twins.
- **Common Trap:** Removing collinear features when using PCA—PCA already orthogonalizes them!
</details>

<details>
<summary>6. [Intermediate] Explain Recursive Feature Elimination (RFE).</summary>

- **Concise Answer (2–5 sentences):** RFE is a wrapper method that trains an estimator (e.g., Logistic Regression or Random Forest) on all $p$ features, ranks features by coefficients or importances, removes the weakest feature(s), and repeats recursively until the desired number of features remains.
- **Go Deeper:** `RFECV` uses cross-validation to automatically pick the optimal number of features rather than hard-coding $k$.
- **Likely Follow-Up:** *What happens if features aren't scaled before RFE with Logistic Regression?* — Features with smaller scales get larger coefficients and are falsely kept, while large-scale features get tiny coefficients and are falsely eliminated!
- **Common Trap:** Running RFE on the entire dataset before CV splitting.
</details>

<details>
<summary>7. [Advanced] Why do Tree models struggle with simple linear ratios or diagonal boundaries, and how does feature engineering fix it?</summary>

- **Concise Answer (2–5 sentences):** Decision trees make **axis-aligned splits** ($x_1 > t_1$, $x_2 > t_2$). To approximate a diagonal boundary like $x_1 - x_2 > 0$ or a ratio $x_1 / x_2 > c$, a tree must build a deep staircase of many splits, wasting data and increasing variance. Explicitly engineering `x1 - x2` or `x1 / x2` lets the tree capture the exact boundary in a single split.
- **Go Deeper:** This is why domain-specific ratios (`debt / income`, `clicks / impressions`) remain crucial even when using XGBoost.
- **Likely Follow-Up:** *Do neural networks have the same axis-aligned limitation?* — No, linear layers ($w^Tx + b$) naturally form arbitrary oblique hyperplanes, though explicit ratios still speed up learning on small tabular data.
- **Common Trap:** Assuming GBDT automatically discovers arbitrary ratios effortlessly on small datasets.
</details>

<details>
<summary>8. [Advanced] What is the Curse of Dimensionality in feature engineering?</summary>

- **Concise Answer (2–5 sentences):** As the number of features $p$ grows, the volume of the feature space grows exponentially, making training data sparse and causing pairwise Euclidean distances between points to converge toward each other. Models then easily overfit noise unless the number of training samples grows exponentially or irrelevant features are pruned/regularized.
- **Go Deeper:** Specifically, in high dimensions $k$-NN loses local neighborhood meaning, and polynomial feature expansion ($O(p^d)$) explodes memory and variance.
- **Likely Follow-Up:** *How do you fight the curse of dimensionality?* — Feature selection, L1/L2 regularisation, PCA/dimensionality reduction, or collecting more data.
- **Common Trap:** Generating hundreds of polynomial interaction features without regularisation or CV validation.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** You have `tx_amount` (heavily right-skewed, range $\$1$ to $\$100,000$) and `account_balance` ($\$0$ to $\$500,000$). Propose two engineered features for fraud detection.

<details>
<summary>Solution 1</summary>

1. `log1p(tx_amount)` to compress extreme skew for linear/neural models.
2. `tx_to_balance_ratio = tx_amount / (account_balance + 1e-5)` to capture whether a single transaction drains the entire account.
</details>

**Problem 2:** After training a Random Forest, `user_id` (10,000 unique integers) has the highest Gini importance, yet removing it barely changes validation AUC. Why?

<details>
<summary>Solution 2</summary>

Gini/MDI importance is computed on the training set and is biased toward high-cardinality features (`user_id` offers thousands of split points to memorize training noise). Validation-set Permutation Importance would correctly show near-zero importance.
</details>

## 14. Further Reading
- [scikit-learn — Feature Selection](https://scikit-learn.org/stable/modules/feature_selection.html)
- [scikit-learn — Permutation Feature Importance](https://scikit-learn.org/stable/modules/permutation_importance.html)

---
**Navigation:** [Previous: Feature Scaling & Categorical Encoding](./01-scaling-and-encoding.md) | [Module Index](./README.md) | [Next: Handling Imbalanced Data](./03-imbalanced-data.md)
