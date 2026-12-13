# Data Cleaning & Missing Values

> **Summary:** Real-world datasets contain missing values, outliers, and duplicates; effective cleaning diagnoses the missingness mechanism (MCAR, MAR, MNAR), imputes missing entries strictly inside training folds, and handles outliers without discarding valid extreme events.

| Attribute | Details |
| :--- | :--- |
| **Subject** | ML Core |
| **Level** | Beginner |
| **Prerequisites** | [06-data-leakage.md](../00-foundations/06-data-leakage.md) |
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
**Data Cleaning** resolves schema errors, duplicates, inconsistent units, outliers, and missing values (`NaN`/`NULL`). Rubin's framework classifies missingness into three mechanisms:
1. **MCAR (Missing Completely At Random):** Missingness is independent of both observed and unobserved values (e.g., a sensor drops 2% of packets randomly).
2. **MAR (Missing At Random):** Missingness depends on *observed* variables, not the missing value itself (e.g., older respondents skip an app-usage question more often, but age is observed).
3. **MNAR (Missing Not At Random):** Missingness depends on the *unobserved value itself* (e.g., high-income earners refuse to report income, or a thermometer breaks above $100^\circ\text{C}$).

## 2. Why It Exists
Most classical algorithms (Linear/Logistic Regression, SVM, Neural Networks, PCA) crash or produce `NaN` gradients on missing values. Moreover, blindly dropping rows with missing data wastes training examples and introduces **selection bias** when data is MAR or MNAR.

## 3. Intuition & Analogy
Imagine grading a survey where some respondents left `salary` blank:
- **MCAR:** Coffee spilled randomly on 5% of forms.
- **MAR:** Students (whose `occupation = student` is known) left `salary` blank.
- **MNAR:** Billionaires left `salary` blank specifically *because* their salary is huge. Simply dropping blanks or filling with the average salary severely underestimates true wealth!

## 4. How It Works
```mermaid
flowchart TD
    MV[Missing Values Detected] --> Mech{Diagnose Mechanism}
    Mech -->|MCAR & Rare <5%| Drop[Safe to Drop or Simple Impute]
    Mech -->|MAR| ModelImp[KNN / MICE Iterative Imputer using observed X]
    Mech -->|MNAR| Flag[Impute + Add Binary Missingness Indicator Column]
    Drop & ModelImp & Flag --> Pipe[Fit Imputer Inside Train Fold ONLY]
```

**Outlier Handling:**
- Detect via **IQR rule** ($[Q_1 - 1.5\cdot\text{IQR},\ Q_3 + 1.5\cdot\text{IQR}]$) or **Z-score** ($|z| > 3$).
- Distinguish **data errors** (age = `-5` or `999`) from **true heavy-tailed events** (fraudulent `$50,000` transaction). Cap/winsorize errors or use `log1p` transforms; never blindly delete valid extreme targets.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **MCAR / MAR / MNAR** | Rubin's taxonomy describing whether missingness is purely random, explained by observed data, or explained by the missing value itself. |
| **Mean / Median Imputation** | Filling `NaN` with the training column mean (symmetric) or median (skewed/outliers). |
| **MICE (Iterative Imputer)** | Multivariate Imputation by Chained Equations: models each incomplete feature as a function of other features iteratively. |
| **Missingness Indicator** | Binary feature `col_is_missing` ($\in \{0, 1\}$) preserving the signal that a value was absent (crucial for MNAR). |
| **Winsorization** | Capping extreme values at chosen percentiles (e.g., 1st and 99th) instead of deleting rows. |

## 6. Worked Example / Numerical
Consider a training column `income = [30k, 40k, 50k, NaN, 500k]`:
1. **Mean of non-missing:** $(30 + 40 + 50 + 500) / 4 = 155\text{k}$ — heavily distorted by the `500k` outlier!
2. **Median of non-missing:** Middle of `[30k, 40k, 50k, 500k]` = $(40 + 50)/2 = 45\text{k}$ — far more representative.
3. **IQR Outlier Check on `[30, 40, 45, 50, 500]`:**
   - $Q_1 = 40$, $Q_3 = 50 \implies \text{IQR} = 10$.
   - Upper fence $= Q_3 + 1.5 \times 10 = 65$. `500k` is flagged as an extreme outlier; if valid, use `log1p(income)` or a tree model rather than deleting a real high earner.
4. **MNAR Flag:** Add `income_is_missing = [0, 0, 0, 1, 0]` so the model can learn if non-disclosure itself predicts default or churn.

## 7. Advantages, Disadvantages & Trade-Offs
- **Listwise Deletion (Dropping Rows):** Simple; destroys statistical power and biases MAR/MNAR datasets (and fails at inference time if a live user omits a field!).
- **Mean/Median/Mode Imputation:** Fast, $O(n)$, works well with missingness indicators; shrinks feature variance and ignores correlations between features.
- **KNN / MICE Imputation:** Preserves multivariate correlations; $O(n^2)$ or iterative cost, slow at real-time inference unless precomputed.
- **Native Tree Handling (XGBoost/LightGBM):** Learns the optimal default branch direction for `NaN` during splits—no imputation needed and handles MNAR naturally.

## 8. Comparison Table
| Method | Best For | Preserves Variance/Correlations? | Inference Speed | Leak Risk if Global? |
| :--- | :--- | :--- | :--- | :--- |
| **Drop Rows** | MCAR, tiny % missing | Yes (if MCAR) | Fails on missing live inputs | Low |
| **Median + Indicator** | Skewed numeric, MNAR | No (attenuates variance) | $O(1)$ instant | Yes (median leaks) |
| **Mode / `"Missing"`** | Categorical features | Preserves missingness as category | $O(1)$ instant | Yes (mode leaks) |
| **KNN / MICE** | MAR with correlated features | Yes (much better) | Slow ($O(n)$–$O(n^2)$) | Yes (fits on all $X$) |
| **XGBoost / LightGBM** | Tabular ML | Learns optimal split for `NaN` | Fast | None |

## 9. Real-World Usage
- **Credit Scoring:** Missing `credit_history_length` is MNAR (thin-file applicants)—banks keep a `"Missing"` indicator or use GBDT native `NaN` routing.
- **IoT / Healthcare:** Time-series vitals use **forward-fill** (`ffill`, never backward-fill `bfill` which leaks future measurements!) capped by a staleness window.

## 10. Common Misconceptions
1. **"Mean imputation is always fine."** — False; on skewed data (income, latency) or MNAR data, mean imputation distorts distributions and erases missingness signal.
2. **"Use backward-fill (`bfill`) in time series."** — False; `bfill` copies future values into the past, causing direct temporal leakage!
3. **"Drop any column with >30% missing values."** — Not automatically; if 70% missing is MNAR (e.g., `prior_bankruptcy_date` only populated for bankrupt users), that column's presence/absence is hugely predictive!

## 11. Quick Revision
- **MCAR** (purely random), **MAR** (depends on observed features), **MNAR** (depends on missing value itself).
- Use **median** over mean for skewed numeric features; add a **missingness indicator** for MNAR.
- Never use `bfill` on time series; use `ffill` only.
- Always fit imputers **inside training folds** to prevent leakage.
- Tree ensembles (XGBoost, LightGBM) handle `NaN` natively by learning default split directions.
- **1-Minute Spoken Interview Answer:** "First, I diagnose why data is missing—MCAR, MAR, or MNAR—because dropping rows on MAR or MNAR data introduces selection bias. For linear or neural models, I impute inside a scikit-learn Pipeline fit strictly on training folds: median for skewed numeric features, a separate 'Missing' category for categoricals, or MICE/KNN when features are strongly correlated, paired with a binary missingness indicator if missingness is informative (MNAR). For time series, I only forward-fill to avoid future leakage. Finally, for gradient boosted trees like XGBoost or LightGBM, they natively route missing values down the optimal branch without requiring manual imputation."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Explain the difference between MCAR, MAR, and MNAR with examples.</summary>

- **Concise Answer (2–5 sentences):** MCAR means missingness has zero relationship to any data (a random sensor glitch). MAR means missingness depends on *other observed* columns (men skip a depression survey question more often, and gender is recorded). MNAR means missingness depends on the *missing value itself* (people with very high debt skip the debt question).
- **Go Deeper:** You can test MCAR vs. MAR statistically (Little's MCAR test or predicting `is_missing` from other columns), but distinguishing MAR from MNAR requires domain knowledge because the missing values are unobserved.
- **Likely Follow-Up:** *Which mechanism is hardest to handle?* — MNAR, because observed data alone cannot fully reconstruct the missing distribution without an indicator or domain model.
- **Common Trap:** Confusing MAR ("random given observed variables") with MCAR ("unconditionally random").
</details>

<details>
<summary>2. [Basic] Why should you prefer Median over Mean imputation for many real-world numeric features?</summary>

- **Concise Answer (2–5 sentences):** Real-world numeric features like income, transaction amount, and session duration are heavily right-skewed with extreme outliers. The mean is pulled toward outliers, whereas the median is robust to extreme values and better represents a typical observation.
- **Go Deeper:** For example, 9 users earning $50k and 1 earning $10M gives a mean of $1.045M vs. a median of $50k.
- **Likely Follow-Up:** *What happens to feature variance after mean/median imputation?* — It artificially shrinks variance because many points collapse onto a single constant.
- **Common Trap:** Using mean imputation on integer IDs or discrete skewed counts without checking the distribution.
</details>

<details>
<summary>3. [Intermediate] When should you add a binary missingness indicator (`col_is_missing`)?</summary>

- **Concise Answer (2–5 sentences):** Add a missingness indicator whenever missingness is non-random (MAR/MNAR) and carries predictive signal—for instance, a blank `credit_score` or `lab_test_result` often means the user is new-to-credit or the doctor didn't order the test.
- **Go Deeper:** In scikit-learn, `SimpleImputer(add_indicator=True)` or `MissingIndicator` automates this cleanly inside a Pipeline.
- **Likely Follow-Up:** *Is a missingness indicator helpful for tree models?* — Less necessary for XGBoost/LightGBM (which route `NaN` natively), though still useful for `RandomForestClassifier` in older sklearn versions or linear/neural models.
- **Common Trap:** Adding indicators for columns that have 0% missing in train—if a column later has missing values in production, an all-zero training indicator has zero learned weight.
</details>

<details>
<summary>4. [Intermediate] How do XGBoost and LightGBM handle missing values natively?</summary>

- **Concise Answer (2–5 sentences):** During tree building, XGBoost and LightGBM learn the **optimal default direction** (left or right child) for missing values at every split by trying both directions on the training data and picking whichever maximizes gain. At inference time, any `NaN` simply follows the learned default branch.
- **Go Deeper:** This is called **sparsity-aware split finding** and treats missingness as informative without distorting feature distributions via constant imputation.
- **Likely Follow-Up:** *What if a feature had no `NaN`s at training time, but has `NaN` at test time?* — XGBoost routes it to the default direction (usually whichever side had more samples).
- **Common Trap:** Assuming all tree libraries do this—standard `sklearn.tree.DecisionTreeClassifier` historically required imputation (though newer `HistGradientBoostingClassifier` supports `NaN` natively).
</details>

<details>
<summary>5. [Intermediate] How should you handle outliers—should you always delete them?</summary>

- **Concise Answer (2–5 sentences):** Never blindly delete outliers. First check if an outlier is a **measurement/entry error** (e.g., `age = -5`, `height = 999 cm`)—fix or drop/impute those. If it is a **valid extreme observation** (e.g., a billionaire's income or a $50k fraud spike), keep it and use robust scaling (`RobustScaler`), log transforms (`log1p`), winsorization, or tree-based models.
- **Go Deeper:** In fraud or anomaly detection, outliers *are* the target class—deleting them destroys your task!
- **Likely Follow-Up:** *How does the IQR method define outliers?* — Values below $Q_1 - 1.5\cdot\text{IQR}$ or above $Q_3 + 1.5\cdot\text{IQR}$.
- **Common Trap:** Removing outliers from the *test set*—in production, outliers will arrive, so your test set must include them.
</details>

<details>
<summary>6. [Intermediate] Why is `bfill` (backward-fill) dangerous in time-series data cleaning?</summary>

- **Concise Answer (2–5 sentences):** Backward-fill replaces a missing value at time $t$ with a known value from future time $t+k$. That leaks future information into the past during training and is impossible to replicate in real-time production where future values haven't happened yet.
- **Go Deeper:** Always use `ffill` (forward-fill, carrying the last known observation forward), optionally paired with a `time_since_last_observation` feature.
- **Likely Follow-Up:** *What if the very first row in a time series is missing?* — Fall back to a training-set global default or drop the initial warm-up window.
- **Common Trap:** Using `df.interpolate(method='linear')` across the whole time series—linear interpolation also uses future points $t+1$ to fill $t$!
</details>

<details>
<summary>7. [Advanced] How does MICE (Iterative Imputation) work, and what are its risks?</summary>

- **Concise Answer (2–5 sentences):** MICE models each feature with missing values as a regression/classification target predicted from all other features in round-robin cycles until imputed values converge. Its risks include high computational cost at training and inference, sensitivity to collinearity, and target leakage if the target $y$ is accidentally included in the imputer's input matrix.
- **Go Deeper:** Because MICE relies on other features, if a test row has *many* features missing simultaneously, iterative imputation quality degrades.
- **Likely Follow-Up:** *Should the target $y$ be passed into `IterativeImputer`?* — No, never in predictive ML, because $y$ is unavailable at inference time.
- **Common Trap:** Assuming MICE works well when missingness is MNAR—MICE assumes MAR!
</details>

<details>
<summary>8. [Advanced] What happens in production if a previously never-missing column suddenly starts receiving `NULL`s?</summary>

- **Concise Answer (2–5 sentences):** Models without `NaN` support will crash (`ValueError`) unless defensive imputation is in place, while models with default imputers will silently shift predictions (training-serving skew). Production pipelines must enforce schema/null-rate monitoring and alert when `NULL` rates spike above baseline thresholds.
- **Go Deeper:** Always define a fallback imputation strategy in your serving pipeline even for columns that were 100% populated during training.
- **Likely Follow-Up:** *How do you monitor this?* — Track per-feature null percentages in data validation tools (e.g., Great Expectations, TFDV) before scoring.
- **Common Trap:** Dropping `NaN` rows during training without adding a runtime imputer for serving.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** Classify each missingness scenario as MCAR, MAR, or MNAR:
1. A blood-pressure cuff fails to record whenever a patient's systolic pressure exceeds 220 mmHg.
2. A web form hides the `spouse_name` field whenever `marital_status = 'Single'`.
3. A database backup randomly corrupted 1% of rows regardless of content.

<details>
<summary>Solution 1</summary>

1. **MNAR:** Missingness depends on the unobserved blood pressure value itself.
2. **MAR:** Missingness is completely explained by the *observed* `marital_status` column.
3. **MCAR:** Missingness is independent of all observed and unobserved values.
</details>

**Problem 2:** Given `prices = [10, 12, 14, 16, 1000]`, compute the mean vs. median imputation value and the IQR upper fence.

<details>
<summary>Solution 2</summary>

- Mean $= (10+12+14+16+1000)/5 = 210.4$ (distorted).
- Median $= 14$ (robust).
- $Q_1 = 12, Q_3 = 16 \implies \text{IQR} = 4 \implies \text{Upper Fence} = 16 + 1.5(4) = 22$. (`1000` is an extreme outlier).
</details>

## 14. Further Reading
- [scikit-learn — Imputation of Missing Values](https://scikit-learn.org/stable/modules/impute.html)
- [Rubin (1976) — Inference and Missing Data](https://academic.oup.com/biomet/article/63/3/581/270932)

---
**Navigation:** Previous: — | [Module Index](./README.md) | [Next: Feature Scaling & Categorical Encoding](./01-scaling-and-encoding.md)
