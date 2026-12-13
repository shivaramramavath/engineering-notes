# Feature Scaling & Categorical Encoding

> **Summary:** Feature scaling normalizes numeric magnitudes so distance- and gradient-based models treat features equitably, while categorical encoding converts discrete text labels into numerical representations without injecting false ordering or leakage.

| Attribute | Details |
| :--- | :--- |
| **Subject** | ML Core |
| **Level** | Beginner |
| **Prerequisites** | [00-data-cleaning-and-missing-values.md](./00-data-cleaning-and-missing-values.md) |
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
- **Feature Scaling** transforms numerical features onto a comparable scale:
  - **Standardization (Z-score):** $x' = \frac{x - \mu}{\sigma}$ (zero mean, unit variance).
  - **Min-Max Normalization:** $x' = \frac{x - x_{\min}}{x_{\max} - x_{\min}}$ (maps to $[0, 1]$).
  - **Robust Scaling:** $x' = \frac{x - \text{median}}{\text{IQR}}$ (resistant to outliers).
- **Categorical Encoding** converts discrete categories into numbers:
  - **One-Hot Encoding (OHE):** Binary indicator column per category (drop 1 column for linear models to avoid multicollinearity).
  - **Ordinal Encoding:** Maps ordered categories (`Low < Med < High`) to integers (`0, 1, 2`).
  - **Target / Frequency / Embedding Encoding:** Maps high-cardinality categories (e.g., 10,000 zip codes) to out-of-fold target means, counts, or dense learned vectors.

## 2. Why It Exists
Without scaling, a feature like `annual_salary` ($0$–$200,000$) dominates Euclidean distance in $k$-NN/K-Means/SVM and causes elongated loss contours that slow gradient descent—while `age` ($18$–$80$) is ignored. Without proper encoding, assigning arbitrary integers (`Red=0, Green=1, Blue=2`) tricks linear models into assuming `Blue = 2 * Green` and `(Red + Blue) / 2 = Green`.

## 3. Intuition & Analogy
- **Scaling:** Comparing a sprinter's 100m time (in seconds: `10.5`) and jump distance (in millimeters: `8,500`)—raw numbers make jump distance look $800\times$ more important until you convert both to standard deviations from the mean.
- **Encoding:** Assigning jersey numbers to players (One-Hot: "is player #7 on the field?") vs. military ranks (Ordinal: Private < Sergeant < General).

## 4. How It Works
```mermaid
flowchart TD
    F[Feature Type] --> Num[Numeric]
    F --> Cat[Categorical]
    Num --> Mod{Model Family?}
    Mod -->|Trees: RF, XGBoost| NoScale[No Scaling Needed]
    Mod -->|Distance / GD / Reg / PCA| Scale{Outliers?}
    Scale -->|Many Outliers| Rob[RobustScaler / log1p]
    Scale -->|Bounded [0,1] Needed| MM[MinMaxScaler]
    Scale -->|Default| Std[StandardScaler]
    Cat --> Card{Ordered or High-Cardinality?}
    Card -->|Ordered| Ord[OrdinalEncoder]
    Card -->|Unordered, Low Card <15| OHE[OneHotEncoder]
    Card -->|High Card 100s-1000s| HighC[Out-of-Fold Target / Hash / Embeddings]
```

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **StandardScaler** | Centers features to $\mu = 0$ and scales to $\sigma = 1$. |
| **MinMaxScaler** | Rescales features linearly into $[0, 1]$; sensitive to outliers. |
| **RobustScaler** | Uses median and IQR ($Q_3 - Q_1$), ignoring extreme outliers. |
| **One-Hot Encoding** | Creates $K$ (or $K-1$) binary columns; avoids false ordinality. |
| **Dummy Variable Trap** | Perfect multicollinearity in unregularized linear regression when all $K$ one-hot columns + intercept are included. |
| **Target Encoding** | Replaces category $c$ with smoothed out-of-fold mean of target $y$ for category $c$. |

## 6. Worked Example / Numerical
Given training feature `x = [10, 20, 30, 40, 50]`:
- **Min-Max:** $x_{\min}=10, x_{\max}=50$. Value `20` $\to \frac{20 - 10}{50 - 10} = \frac{10}{40} = 0.25$.
- **StandardScaler:** $\mu = 30$, population $\sigma = \sqrt{\frac{400+100+0+100+400}{5}} = \sqrt{200} \approx 14.142$. Value `20` $\to \frac{20 - 30}{14.142} \approx -0.707$.
- **Test point `60`:** Using **training** stats, Min-Max gives $\frac{60-10}{40} = 1.25$ (note: can exceed $1.0$!), and Z-score gives $\frac{60-30}{14.142} = +2.121$.

## 7. Advantages, Disadvantages & Trade-Offs
- **StandardScaler:** Preserves outlier relative distances, works well with PCA/SVM/GD; doesn't bound outputs to $[0, 1]$.
- **MinMaxScaler:** Bounds training data to $[0, 1]$ (nice for image pixels or bounded NN inputs); a single extreme outlier crushes all normal points into $[0, 0.01]$.
- **One-Hot Encoding:** Exact, zero ordinal bias; explodes dimensionality on high-cardinality features ($10,000$ zip codes $\to 10,000$ sparse columns), hurting tree splits and memory.
- **Target Encoding:** Compact (1 column regardless of cardinality); high leakage/overfitting risk if not computed out-of-fold with smoothing.

## 8. Comparison Table
| Model Family | Needs Feature Scaling? | Preferred Categorical Encoding |
| :--- | :--- | :--- |
| **Linear / Logistic Regression** | **Yes** (especially with L1/L2) | One-Hot (`drop='first'` if unregularized) |
| **SVM / $k$-NN / K-Means / PCA** | **Yes** (distance/variance-based) | One-Hot or Embeddings (OHE can dilute distance if high-card) |
| **Neural Networks** | **Yes** (gradient stability) | One-Hot (low card) / Learned Embeddings (high card) |
| **Decision Trees / RF / XGBoost** | **No** (invariant to monotonic scaling) | Ordinal/Integer or Native Categorical (LightGBM/CatBoost) |

## 9. Real-World Usage
- **Image Processing:** Pixels `[0, 255]` are scaled via Min-Max (`/ 255.0`) or channel-wise standardization before CNNs/ViTs.
- **Ad-Tech / Click Prediction:** High-cardinality IDs (`user_id`, `ad_id`, `domain`) use **Feature Hashing** or **Embedding Tables** in deep nets, or **Ordered Target Statistics** in CatBoost.

## 10. Common Misconceptions
1. **"Tree models need StandardScaler."** — False; decision trees split on rank order ($x_j \le t$), which is invariant to linear or monotonic scaling.
2. **"Always use `drop='first'` with One-Hot Encoding."** — Only needed for *unregularized* linear regression (to avoid singular $X^TX$). For regularized models (Ridge/Lasso) or trees, keeping all $K$ columns is often better because dropping one makes that reference category behave differently under L1/L2 penalties!
3. **"Ordinal encoding is fine for `city = {NYC, LA, Chicago}` in Logistic Regression."** — False; that forces a linear model to assume `Chicago > LA > NYC`.

## 11. Quick Revision
- **StandardScaler** ($\mu=0, \sigma=1$) for most GD/SVM/PCA; **MinMaxScaler** ($[0,1]$) for bounded inputs; **RobustScaler** for outliers.
- **Trees do NOT need feature scaling.**
- **One-Hot** for unordered low-cardinality; **Ordinal** for true ordered categories; **Out-of-fold Target Encoding / Embeddings** for high-cardinality.
- Handle unseen test categories gracefully (`handle_unknown='ignore'`).
- Always fit scalers and encoders on **training data only**.
- **1-Minute Spoken Interview Answer:** "Feature scaling ensures features on different numerical ranges contribute fairly to distance metrics, PCA variance, regularisation penalties, and gradient descent convergence. We use StandardScaler by default, RobustScaler when outliers are present, and MinMaxScaler when bounded $[0,1]$ inputs are needed—while tree-based models like Random Forest and XGBoost don't need scaling at all. For categoricals, we use Ordinal Encoding only when categories have a natural order, One-Hot Encoding for low-cardinality unordered categories, and out-of-fold Target Encoding, Hashing, or Embeddings for high-cardinality features. Crucially, all scalers and encoders must be fit strictly on training folds inside a Pipeline to prevent leakage."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Which ML algorithms require feature scaling and which do not?</summary>

- **Concise Answer (2–5 sentences):** Distance-based algorithms ($k$-NN, $k$-Means, RBF SVM), variance-based algorithms (PCA), and gradient-descent / regularized parametric models (Linear/Logistic Regression with L1/L2, Neural Networks) require scaling. Tree-based models (Decision Trees, Random Forest, XGBoost, LightGBM) and Naive Bayes are invariant to monotonic feature scaling.
- **Go Deeper:** Even in Linear Regression *without* regularisation solved via OLS, predictions don't change with scaling, *but* gradient descent converges much faster when features are scaled because the loss surface becomes spherical rather than a narrow valley.
- **Likely Follow-Up:** *Does Cosine Similarity depend on feature scaling?* — Scaling *all* features by a constant doesn't change cosine similarity, *but* per-feature standardization changes the direction of vectors and therefore changes cosine similarity!
- **Common Trap:** Scaling features before Decision Trees unnecessarily, or forgetting to scale before PCA/SVM.
</details>

<details>
<summary>2. [Basic] When should you use RobustScaler instead of StandardScaler or MinMaxScaler?</summary>

- **Concise Answer (2–5 sentences):** Use `RobustScaler` (which subtracts the median and divides by the IQR) when the feature contains extreme outliers. Both `StandardScaler` (mean/std) and `MinMaxScaler` (min/max) are heavily skewed by single extreme outliers, compressing normal data points into a tiny range.
- **Go Deeper:** Notice that `RobustScaler` does not remove outliers—it keeps their relative scale while ensuring the bulk of normal points sit nicely around $[-1, 1]$.
- **Likely Follow-Up:** *What if a feature is heavily skewed even without isolated errors (e.g., income)?* — Apply `log1p(x)` first, then `StandardScaler`.
- **Common Trap:** Using `MinMaxScaler` on data with a single `999999` outlier—every normal point gets squashed near `0.0001`.
</details>

<details>
<summary>3. [Intermediate] What is the Dummy Variable Trap in One-Hot Encoding?</summary>

- **Concise Answer (2–5 sentences):** When a categorical variable with $K$ levels is one-hot encoded into $K$ binary columns, their sum is always $1$ at every row—making them linearly dependent with the model's intercept column. In unregularized linear/logistic regression, this creates perfect multicollinearity ($X^TX$ is singular).
- **Go Deeper:** Dropping one reference column (`drop='first'`) solves it for unregularized linear models. For Ridge/Lasso or trees, keeping all $K$ columns is usually preferred so no single category gets exempted from regularisation.
- **Likely Follow-Up:** *Does the Dummy Variable Trap break Decision Trees?* — No, trees don't invert $X^TX$.
- **Common Trap:** Dropping a column when using Ridge/Lasso and unknowingly penalizing the reference category asymmetrically.
</details>

<details>
<summary>4. [Intermediate] How do you handle high-cardinality categorical features (e.g., 50,000 zip codes)?</summary>

- **Concise Answer (2–5 sentences):** One-Hot Encoding creates 50,000 sparse columns, causing memory blowup and overfitting. Better options are **smoothed out-of-fold Target Encoding**, **Frequency/Count Encoding**, **Feature Hashing** (fixed-size hash buckets), or **learned Embedding layers** in neural networks.
- **Go Deeper:** Grouping rare categories (e.g., `< 0.1%` frequency) into an `"Other"` bucket before OHE also works well when only a few head categories matter.
- **Likely Follow-Up:** *What is the downside of Feature Hashing?* — Hash collisions can merge unrelated categories, reducing interpretability.
- **Common Trap:** Using `LabelEncoder` on high-cardinality categories and feeding the raw integers into a linear model or MLP.
</details>

<details>
<summary>5. [Intermediate] How does smoothed Target Encoding prevent overfitting on rare categories?</summary>

- **Concise Answer (2–5 sentences):** A category appearing only twice with both targets = `1` would get a raw target encoding of `1.0`, causing severe overfitting. Smoothed target encoding blends the category's target mean $\bar{y}_c$ with the global training target mean $\bar{y}$ using a smoothing weight $m$: $\frac{n_c \bar{y}_c + m \bar{y}}{n_c + m}$.
- **Go Deeper:** When $n_c$ is tiny, the encoding stays close to the global prior $\bar{y}$; when $n_c$ is large, it trusts the category mean $\bar{y}_c$. Plus, computing it **out-of-fold** prevents row-level target leakage.
- **Likely Follow-Up:** *What value does an unseen category get at test time?* — $n_c = 0$, so it smoothly defaults to $\bar{y}$.
- **Common Trap:** Computing target encoding on the entire training set in-fold without out-of-fold splitting.
</details>

<details>
<summary>6. [Intermediate] How do you handle unseen categories that appear in the test set or production?</summary>

- **Concise Answer (2–5 sentences):** Configure `OneHotEncoder(handle_unknown='ignore')` so unseen categories produce an all-zero vector instead of crashing, or map rare/unseen categories to an explicit `"Unknown"` / `"Other"` bucket during preprocessing. For target encoding, unseen categories fall back to the global training target mean.
- **Go Deeper:** In production, monitor the rate of `"Unknown"` hits—a spike indicates upstream schema changes or new product launches.
- **Likely Follow-Up:** *Why shouldn't you refit the OneHotEncoder on `X_train + X_test` just to see all categories?* — That leaks test knowledge and wouldn't work for future unseen production categories anyway.
- **Common Trap:** Using `pd.get_dummies()` separately on train and test dataframes, which produces misaligned columns when train and test have different categories!
</details>

<details>
<summary>7. [Advanced] Why does Feature Scaling accelerate Gradient Descent?</summary>

- **Concise Answer (2–5 sentences):** When features have vastly different scales, the loss function contours form narrow, elongated ellipses. Gradient descent oscillates back and forth across the steep narrow axis while inching slowly along the shallow axis, forcing a tiny learning rate; scaling makes contours roughly spherical so gradients point directly toward the minimum.
- **Go Deeper:** Mathematically, scaling reduces the **condition number** ($\lambda_{\max}/\lambda_{\min}$) of the Hessian $X^TX$, directly improving the convergence rate of first-order optimizers.
- **Likely Follow-Up:** *Do adaptive optimizers like Adam still benefit from feature scaling?* — Yes, especially at initialization and for weight decay / layer norms, though Adam is more forgiving than plain SGD.
- **Common Trap:** Thinking feature scaling changes the global optimum of unregularized OLS—it only changes the optimization path and speed (for regularized models, it *does* change the optimum!).
</details>

<details>
<summary>8. [Advanced] How does CatBoost encode categorical features natively without leakage?</summary>

- **Concise Answer (2–5 sentences):** CatBoost uses **Ordered Target Statistics**: it creates a random permutation of the training rows and computes each row's category target mean using *only the preceding rows* in the permutation (with prior smoothing), mimicking online streaming and eliminating target leakage.
- **Go Deeper:** It also dynamically combines pairs of categorical features during tree splits to capture high-order interactions.
- **Likely Follow-Up:** *How does LightGBM handle categoricals?* — It sorts categories by their target statistics at each split and finds the optimal subset partition in $O(K \log K)$ instead of $2^K$.
- **Common Trap:** One-hot encoding all categoricals before passing them to CatBoost or LightGBM—that actually slows them down and loses their native categorical split advantages.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** Given training values `[2, 4, 6, 8, 10]`, apply Min-Max scaling to `x = 7` and `x_test = 12`.

<details>
<summary>Solution 1</summary>

- $x_{\min} = 2, x_{\max} = 10$, range $= 8$.
- `x = 7` $\to (7 - 2) / 8 = 5/8 = 0.625$.
- `x_test = 12` $\to (12 - 2) / 8 = 10/8 = 1.25$ (exceeds 1.0 because test point is outside training range).
</details>

**Problem 2:** You have a dataset with `color` (Red, Green, Blue), `size` (S, M, L, XL), and `merchant_id` (12,000 unique IDs) going into a Logistic Regression model. Choose the best encoding for each.

<details>
<summary>Solution 2</summary>

- `color`: **One-Hot Encoding** (unordered, low cardinality).
- `size`: **Ordinal Encoding** (`S=0, M=1, L=2, XL=3` — naturally ordered).
- `merchant_id`: **Smoothed Out-of-Fold Target Encoding** (or Frequency/Hash Encoding) to avoid 12,000 sparse columns.
</details>

## 14. Further Reading
- [scikit-learn — Preprocessing Data (Scalers & Encoders)](https://scikit-learn.org/stable/modules/preprocessing.html)
- [CatBoost — Transforming Categorical Features](https://catboost.ai/en/docs/concepts/algorithm-main-stages_cat-to-numberic)

---
**Navigation:** [Previous: Data Cleaning & Missing Values](./00-data-cleaning-and-missing-values.md) | [Module Index](./README.md) | [Next: Feature Engineering & Selection](./02-feature-engineering-and-selection.md)
