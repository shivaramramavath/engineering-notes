# Data Leakage

> **Summary:** Data leakage occurs when information from outside the training dataset (such as test-set statistics or future target outcomes) inadvertently enters the model-building process, producing artificially high offline metrics that collapse in production.

| Attribute | Details |
| :--- | :--- |
| **Subject** | ML Core |
| **Level** | Intermediate |
| **Prerequisites** | [03-train-validation-test-and-cross-validation.md](./03-train-validation-test-and-cross-validation.md) |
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
**Data Leakage** is the accidental use of information during training or feature engineering that would not be legitimately available at prediction time in production. It takes two main forms:
1. **Target Leakage (Temporal / Causal Leakage):** A feature directly or indirectly encodes the target outcome after the prediction timestamp (e.g., using `total_hospital_bill` or `discharge_diagnosis` to predict `readmission` at admission time).
2. **Train-Test Contamination (Preprocessing Leakage):** Fitting scalers, imputers, encoders, SMOTE, or feature selectors on the entire dataset *before* splitting into train and validation/test sets.

## 2. Why It Exists
Data leakage rarely causes code crashes—instead, it silently rewards you with 99% validation accuracy! It happens easily in real SQL warehouses (where tables get updated in place after an event) and in notebooks (where engineers run `StandardScaler().fit_transform(X)` before `train_test_split`).

## 3. Intuition & Analogy
Imagine predicting **whether a student will pass a final exam** using features collected at the start of the semester—and accidentally including the column `graduation_gown_ordered` (which only happens *after* passing). Your model gets 99.8% accuracy in offline testing, then fails completely on Day 1 of the semester because no freshman has ordered a gown yet.

## 4. How It Works
```mermaid
flowchart LR
    subgraph Bad["Leaky Pipeline (WRONG)"]
        X1[Full Data X] --> S1[Fit Scaler/Imputer on ALL X]
        S1 --> Sp1[Split Train / Test]
        Sp1 --> M1[Optimistic Val Score -> Fails in Prod]
    end
    subgraph Good["Leak-Free Pipeline (RIGHT)"]
        X2[Full Data X] --> Sp2[Split Train / Test FIRST]
        Sp2 --> Tr[Train]
        Sp2 --> Te[Test]
        Tr --> S2[Fit Pipeline on Train ONLY]
        S2 --> TrT[Transform Train]
        S2 --> TeT[Transform Test with Train Stats]
    end
```

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Target Leakage** | Feature created after the prediction time or directly derived from the target label. |
| **Train-Test Contamination** | Information from validation/test rows influencing training transformations (scaling, PCA, oversampling). |
| **Point-in-Time Correctness** | Ensuring every feature in a training row reflects only what was known *at or before* that row's prediction timestamp. |
| **Duplicate / Group Leakage** | Near-identical rows or multiple observations from the same entity appearing in both train and test. |
| **Pipeline Encapsulation** | Wrapping all preprocessing + model steps in a `Pipeline` so `.fit()` runs strictly inside each CV fold. |

## 6. Worked Example / Numerical
Suppose we have 4 training+test samples with feature $x = [10, 20, 30, 1000]$ (where `1000` is an outlier in the test set):
- **Leaky Scaling (fit on all 4):** Mean = $265$, Std $\approx 490.07$. Training point `10` becomes $(10 - 265)/490.07 = -0.52$. The model now "knows" an extreme outlier `1000` exists in the test set!
- **Leak-Free Scaling (fit on train `[10, 20, 30]` only):** Mean = $20$, Std = $10$. Training points become `[-1.0, 0.0, +1.0]`. Test point `1000` is transformed using *train* stats to $(1000 - 20)/10 = +98.0$, faithfully reflecting an out-of-range test anomaly.

Similarly, if you apply **SMOTE** oversampling *before* 5-fold CV, synthetic minority points created from test-adjacent neighbors appear in training, inflating CV F1 from e.g. `0.65` to `0.94` while true test F1 stays `0.65`.

## 7. Advantages, Disadvantages & Trade-Offs
- **Strict `Pipeline` + Point-in-Time Joins:** Eliminates leakage and ensures training-serving parity; requires disciplined engineering (e.g., Feature Stores or `ASOF` joins) and slightly more code than ad-hoc notebook scripts.

## 8. Comparison Table
| Leakage Type | Example | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| **Target Leakage** | Using `churn_reason` to predict `churn` | Unrealistically high AUC (0.99+), top feature makes no causal sense | Audit feature timestamps; drop post-event columns |
| **Preprocessing Leakage** | `fit_transform(X)` before `train_test_split` | Inflated CV score; drops on true holdout | Put scaler/imputer/PCA inside `sklearn.pipeline.Pipeline` |
| **Oversampling Leakage** | Running SMOTE before CV | Minor class memorized across folds | Run SMOTE inside each CV training fold (`imblearn.pipeline`) |
| **Group / Duplicate Leakage** | Same user or duplicated images in train & test | Model memorizes user ID/background | Deduplicate first; use `GroupKFold` |

## 9. Real-World Usage
- **Healthcare:** Predicting sepsis from EHR logs—must exclude billing codes or lab orders triggered *after* a doctor already suspected sepsis.
- **Finance / Fraud:** Must use point-in-time feature snapshots (`WHERE event_time <= tx_time`) so updated `account_status = 'frozen'` doesn't leak into historical transaction rows.

## 10. Common Misconceptions
1. **"Preprocessing leakage (like scaling before splitting) is harmless because it doesn't use $y$."** — False! While milder than target leakage, it still leaks test distribution stats (and if you use target encoding or supervised feature selection before splitting, it leaks $y$ directly!).
2. **"High feature importance means a feature is great."** — Actually, suspiciously dominant feature importance is the #1 red flag for target leakage!
3. **"Removing the ID column prevents group leakage."** — False! Even without `patient_id`, the model memorizes patient-specific vitals/voice/background if the same patient is in both train and test.

## 11. Quick Revision
- **Two main types:** Target (temporal/causal) leakage and Train-Test contamination.
- **Golden rule:** Split data **first**, then fit all transformers (scalers, imputers, PCA, target encoders, SMOTE) on **training folds only**.
- Use **`Pipeline`** inside CV so each fold fits transformers independently.
- Enforce **point-in-time correctness** in SQL/feature joins.
- Suspiciously high offline AUC (>0.98 on hard problems) = check for leakage immediately!
- **1-Minute Spoken Interview Answer:** "Data leakage happens when information unavailable at prediction time sneaks into training, causing inflated offline metrics that fail in production. There are two main types: target leakage, such as including post-event columns like discharge notes when predicting hospital readmission, and train-test contamination, such as fitting scalers, imputers, or SMOTE on the entire dataset before splitting. To prevent it, I split data first—chronologically for time series or grouped by entity when needed—encapsulate all preprocessing inside a scikit-learn Pipeline so transformers fit only on training folds, and audit top feature importances for suspiciously predictive signals."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the difference between Target Leakage and Train-Test Contamination?</summary>

- **Concise Answer (2–5 sentences):** Target leakage occurs when a feature includes information generated *after* the target event or directly proxies the label (e.g., `refund_amount` when predicting `order_returned`). Train-test contamination happens when test-set rows influence training preprocessing (e.g., computing global mean/std or running feature selection before splitting).
- **Go Deeper:** Target leakage is usually catastrophic (model breaks completely in production); preprocessing leakage gives a smaller but still misleadingly optimistic CV boost.
- **Likely Follow-Up:** *Which one is worse?* — Target leakage, especially when the leaky column is `NULL` or unavailable at live inference time.
- **Common Trap:** Thinking leakage only happens if you accidentally include the `y` column in `X`.
</details>

<details>
<summary>2. [Basic] Why must `StandardScaler` or `SimpleImputer` be fit only on the training set?</summary>

- **Concise Answer (2–5 sentences):** Fitting a scaler or imputer computes statistics (mean, standard deviation, median) from the data. If computed on the full dataset, test-set values shift those statistics and leak distribution information into the training features.
- **Go Deeper:** Using `sklearn.pipeline.Pipeline` automates this: `pipeline.fit(X_train, y_train)` fits the scaler on `X_train` and `pipeline.predict(X_test)` applies `X_train`'s mean/std to `X_test`.
- **Likely Follow-Up:** *What if you run 5-fold CV?* — The `Pipeline` must be passed into `cross_val_score`, so each of the 5 folds fits its own scaler on 4/5 of the data.
- **Common Trap:** Fitting the scaler on `X_train_val` once, then running 5-fold CV on the already-scaled `X_train_val`—that still leaks across CV folds!
</details>

<details>
<summary>3. [Intermediate] How do you detect Data Leakage in an existing project?</summary>

- **Concise Answer (2–5 sentences):** Red flags include suspiciously high offline performance (e.g., 0.99 AUC on noisy human behavior), a huge drop between offline CV and live shadow/production metrics, and a single feature with abnormally high feature importance or correlation with the target.
- **Go Deeper:** Audit the top 10 most important features by asking: *"At the exact millisecond of prediction, is this value guaranteed to exist and be immutable?"*
- **Likely Follow-Up:** *What if a feature is a proxy like `assigned_case_worker_id`?* — If a special case worker is only assigned *after* fraud is confirmed, that ID leaks the label.
- **Common Trap:** Celebrating a 0.995 AUC without questioning whether the task is actually that predictable.
</details>

<details>
<summary>4. [Intermediate] Why is running SMOTE before Cross-Validation a classic leakage bug?</summary>

- **Concise Answer (2–5 sentences):** SMOTE generates synthetic minority samples by interpolating between nearby minority points. If applied before splitting, a synthetic point in the training fold may be interpolated directly from a real minority point sitting in the validation fold—allowing the model to memorize validation neighbors.
- **Go Deeper:** Always use `imblearn.pipeline.Pipeline` so SMOTE runs *only* on the training portion of each fold, leaving validation folds completely untouched and at the real class distribution.
- **Likely Follow-Up:** *Should validation/test sets ever be oversampled?* — Never! Evaluate on the true, imbalanced distribution.
- **Common Trap:** Applying SMOTE to the whole dataset "to balance it" before doing `train_test_split`.
</details>

<details>
<summary>5. [Intermediate] Explain "Point-in-Time Correctness" in SQL feature pipelines.</summary>

- **Concise Answer (2–5 sentences):** Point-in-time correctness means every training row's features are reconstructed as they existed at that row's prediction timestamp $t$, ignoring any updates or events after $t$. Without it, mutable database tables (like `user_tier` updated months later) overwrite historical state with future outcomes.
- **Go Deeper:** Feature stores and SQL `ASOF JOIN`s solve this by joining the latest feature record where `feature_timestamp <= prediction_timestamp`.
- **Likely Follow-Up:** *Give an example of mutable table leakage.* — Joining `users.is_churned` or `users.current_plan` (overwritten when they downgraded) to a session from 6 months ago.
- **Common Trap:** Running `SELECT * FROM users JOIN events` without temporal range filters.
</details>

<details>
<summary>6. [Intermediate] How can Target Encoding cause severe data leakage?</summary>

- **Concise Answer (2–5 sentences):** Target encoding replaces a category (e.g., `zip_code`) with the mean target value for that category. If computed on the whole dataset (or even inside `X_train` without out-of-fold smoothing), rare categories encode their own exact label, letting the model memorize training targets.
- **Go Deeper:** Safe target encoding uses **out-of-fold encoding** (computing category means from the *other* folds) plus **smoothing** toward the global prior mean.
- **Likely Follow-Up:** *What happens to an unseen category in the test set?* — It falls back to the global training target mean.
- **Common Trap:** Using `groupby('cat')['y'].mean()` on the full dataframe before splitting.
</details>

<details>
<summary>7. [Advanced] How does duplicate or near-duplicate data (e.g., augmented images) cause leakage?</summary>

- **Concise Answer (2–5 sentences):** If you augment or oversample images (rotations, crops) before splitting, near-identical copies of the same original photo land in both train and test. The model memorizes the background/lighting of that photo and scores artificially high on test.
- **Go Deeper:** The same happens in NLP with near-duplicate web scrapes or code repositories; deduplication (e.g., MinHash/LSH or perceptual hashing) must happen *before* splitting.
- **Likely Follow-Up:** *How do you fix this if you already have multiple photos of the same object?* — Group by `object_id` or `source_id` using `GroupKFold`.
- **Common Trap:** Augmenting a dataset on disk first, then randomly splitting the augmented folder 80/20.
</details>

<details>
<summary>8. [Advanced] Can Exploratory Data Analysis (EDA) itself cause subtle data leakage?</summary>

- **Concise Answer (2–5 sentences):** Yes—if you inspect the test set during EDA to decide which features to drop, which outliers to clip, or which model family to try, your human modeling decisions have leaked test-set information ("human-in-the-loop overfitting").
- **Go Deeper:** Best practice is to lock the test set immediately after splitting and perform all EDA strictly on the training set.
- **Likely Follow-Up:** *What if you discover a data-formatting bug in the test set at the very end?* — Fix deterministic schema/parsing bugs uniformly in the shared pipeline, not by tuning thresholds on test.
- **Common Trap:** Running `df.describe()` and `df.corr()` on the entire dataset before splitting.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** Identify the leakage in each snippet:
1. `X_scaled = StandardScaler().fit_transform(X); X_train, X_test = train_test_split(X_scaled)`
2. Predicting `loan_default` using `number_of_collection_calls_sent`.

<details>
<summary>Solution 1</summary>

1. **Train-Test Contamination:** `StandardScaler` was fit on both train and test data before splitting.
2. **Target Leakage:** Collection calls happen *after* a borrower is already delinquent/defaulting, not at loan origination time.
</details>

**Problem 2:** How do you fix `SelectKBest(k=10).fit_transform(X, y)` followed by `cross_val_score(LogisticRegression(), X_selected, y, cv=5)`?

<details>
<summary>Solution 2</summary>

Wrap both inside a `Pipeline`:
`pipe = Pipeline([('select', SelectKBest(k=10)), ('clf', LogisticRegression())])`
`cross_val_score(pipe, X, y, cv=5)` — now feature selection runs independently inside each training fold.
</details>

## 14. Further Reading
- [scikit-learn — Common Pitfalls and Recommended Practices (Data Leakage)](https://scikit-learn.org/stable/common_pitfalls.html#data-leakage)
- [Kaufman et al. (2012) — Leakage in Data Mining: Formulation, Detection, and Avoidance](https://www.cs.umb.edu/~ding/classes/480_697/papers/p556-kaufman.pdf)

---
**Navigation:** [Previous: Overfitting, Underfitting & Regularisation](./05-overfitting-and-underfitting-and-regularisation.md) | [Module Index](./README.md) | Next: —
