# Cross-Validation Pitfalls

> **Summary:** Cross-validation silently produces wildly optimistic generalization estimates when folds violate temporal ordering, entity independence, preprocessing isolation, or nested tuning separation.

| Attribute | Details |
| :--- | :--- |
| **Subject** | ML Core |
| **Level** | Intermediate |
| **Prerequisites** | [03-train-validation-test-and-cross-validation.md](../00-foundations/03-train-validation-test-and-cross-validation.md), [06-data-leakage.md](../00-foundations/06-data-leakage.md) |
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
**Cross-Validation Pitfalls** are subtle methodological errors where $k$-fold CV runs cleanly without raising software exceptions, yet reports an **unrealistically high score** (or high variance) that fails to hold on unseen production data. The five classic pitfalls are:
1. **Preprocessing / Feature Selection Before CV** (leakage across folds).
2. **Random Shuffling on Time-Series Data** (future-to-past leakage).
3. **Ignoring Entity Groups / Repeated Measures** (same patient/user in train and val).
4. **Hyperparameter Overfitting ("Winner's Curse")** (reporting the max CV score across hundreds of configs without Nested CV or a locked test set).
5. **Pooling Predictions Across Folds Incorrectly for ROC-AUC** (or unstratified folds on rare classes).

## 2. Why It Exists
Standard `KFold` assumes all rows are **Independent and Identically Distributed (IID)** and that zero information crosses fold boundaries. Real-world data routinely violates IID (time series, repeated users, hierarchical clusters), and notebook workflows routinely violate fold isolation (scaling or SMOTE outside `Pipeline`).

## 3. Intuition & Analogy
Imagine testing if a medical student can diagnose **new patients**:
- **Group Leakage:** You put 5 X-rays of Patient #42 in the study guide and 1 X-ray of Patient #42 on the exam—the student recognizes the patient's ribs rather than the disease!
- **Time-Series Leakage:** You let the student read Tuesday's stock prices to "predict" Monday's close.
- **Preprocessing Leakage:** You normalize exam scores using the class average *including* the final exam before studying.

## 4. How It Works
```mermaid
flowchart TD
    Data[Dataset] --> Q1{Time-Dependent?}
    Q1 -->|Yes| TS[Use TimeSeriesSplit + Purge/Embargo Gap]
    Q1 -->|No| Q2{Repeated Entities / Groups?}
    Q2 -->|Yes| Grp[Use GroupKFold or StratifiedGroupKFold]
    Q2 -->|No| Q3{Imbalanced Classification?}
    Q3 -->|Yes| Strat[Use StratifiedKFold]
    Q3 -->|No| KF[Standard KFold]
    TS & Grp & Strat & KF --> Pipe[Wrap Scaling/Imputing/SMOTE/Selection in Pipeline]
```

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **IID Assumption** | Assumption that samples are independent and drawn from the same stationary distribution. |
| **Purging & Embargoing** | Dropping training samples near the train-val time boundary whose rolling/lagged labels or features overlap with the validation window. |
| **Winner's Curse (CV Overfitting)** | Optimistic bias from selecting the best of many hyperparameter trials on the same CV folds. |
| **Out-of-Fold (OOF) Predictions** | Validation predictions collected across all $k$ folds; useful for stacking and threshold tuning, *with caveats for AUC*. |

## 6. Worked Example / Numerical
Suppose you evaluate **1,000 random hyperparameter configs** on a small 100-sample dataset using 5-fold CV, where the true accuracy of every config is `0.70` (with CV std $= 0.045$):
- By pure luck, the maximum of 1,000 normal draws $\mathcal{N}(0.70, 0.045^2)$ is roughly $0.70 + 3.24 \times 0.045 \approx \mathbf{0.846}$ (**84.6%**)!
- When you deploy that "best" config to a locked test set, accuracy drops back to **70.0%**—a 14.6% illusion caused purely by **multiple-testing / Winner's Curse** on small CV folds!
- **Fix:** Either evaluate the selected config once on a locked **Test Set**, or use **Nested CV** (outer loop measures unbiased generalization of the tuning process).

## 7. Advantages, Disadvantages & Trade-Offs
- **Proper Grouped / Temporal / Nested CV:** Gives honest, production-faithful error estimates; requires more careful pipeline code (`Pipeline`, `StratifiedGroupKFold`, `TimeSeriesSplit`) and extra compute (especially Nested CV).

## 8. Comparison Table
| Pitfall | Symptom | Root Cause | Fix |
| :--- | :--- | :--- | :--- |
| **Global Preprocessing** | CV = 0.94, Prod = 0.65 | Scaler/PCA/SMOTE/SelectKBest fit before CV | Wrap inside `Pipeline` |
| **Time-Series Shuffle** | CV = 0.95, Live Forecast = 0.55 | Future rows predict past rows | `TimeSeriesSplit` + embargo gap |
| **Entity / Group Split** | CV = 0.92, New-User Test = 0.68 | Same user/patient in train & val | `GroupKFold` / `StratifiedGroupKFold` |
| **Hyperparam Overfitting** | CV = 0.85, Test = 0.70 | Hundreds of tuning trials on same CV | Locked Test Set or Nested CV |
| **Unstratified Rare Class** | Huge fold-to-fold std (0.20–0.90) | Some folds get 0–1 positives | `StratifiedKFold` |

## 9. Real-World Usage
- **Algorithmic Trading / Finance (López de Prado):** Uses **Purged Group Time-Series CV** with an embargo gap so multi-day return labels don't overlap across train/test boundaries.
- **Clinical AI:** Always splits by `hospital_site` or `patient_id` (`GroupKFold`) to prove generalization to unseen hospitals and patients.

## 10. Common Misconceptions
1. **"More folds ($k=20$) always gives a better CV estimate."** — Not necessarily; on small datasets, large $k$ makes training folds nearly identical, increasing variance of the CV mean, and shrinks validation fold size (bad for AUC/Precision).
2. **"Averaging fold AUCs and computing AUC on pooled OOF predictions are identical."** — False! Pooled OOF AUC can differ (and drop) if different fold models have unaligned probability scales (e.g., Fold 1 outputs `[0.1, 0.3]` while Fold 2 outputs `[0.6, 0.9]`).
3. **"Setting `shuffle=False` in `KFold` makes it valid for time series."** — False! Fold 1 validates on the *oldest* 20% while training on the *future* 80%!

## 11. Quick Revision
- Never run scaling, imputation, feature selection, or SMOTE **outside** CV folds (`Pipeline` is mandatory).
- Never use `KFold` (even with `shuffle=False`) on **time series**—use `TimeSeriesSplit` (+ embargo if lagged targets overlap).
- Use `GroupKFold` / `StratifiedGroupKFold` whenever rows share an entity (patient, user, session).
- Guard against **Winner's Curse** (tuning bias) with a locked test set or **Nested CV**.
- **1-Minute Spoken Interview Answer:** "Cross-validation can look great while hiding severe evaluation bugs. The biggest pitfalls are fitting preprocessing like scalers, feature selection, or SMOTE before splitting rather than inside a Pipeline; randomly shuffling time-series data—or even using unshuffled KFold—which leaks future patterns into the past; splitting correlated rows from the same user or patient across train and validation instead of using GroupKFold; and overfitting the validation folds through hundreds of hyperparameter trials without a locked test set or Nested CV."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Why is `KFold(shuffle=False)` still wrong for time-series data?</summary>

- **Concise Answer (2–5 sentences):** In `KFold(shuffle=False)`, Fold 1 uses the earliest 20% of dates as the validation set and trains on the *later* 80% of dates—training on the future to predict the past. `TimeSeriesSplit` ensures every validation fold comes strictly *after* its corresponding training fold.
- **Go Deeper:** Furthermore, Fold 2 trains on data both *before* and *after* Fold 2's validation window, interpolating the future into the past.
- **Likely Follow-Up:** *What is a purge/embargo gap in time-series CV?* — Leaving a time buffer between train end and validation start when rolling features or multi-step target windows span across the split boundary.
- **Common Trap:** Thinking `shuffle=False` turns `KFold` into temporal validation.
</details>

<details>
<summary>2. [Basic] What goes wrong if you run `SelectKBest` on `(X, y)` before calling `cross_val_score`?</summary>

- **Concise Answer (2–5 sentences):** `SelectKBest` sees the labels `y` of all samples—including future validation folds—when picking the top $k$ features. On pure random noise with many features, it will pick features that happen to correlate with validation labels by chance, inflating CV accuracy dramatically.
- **Go Deeper:** Hastie, Tibshirani & Friedman famously demonstrate this: on pure random noise ($p=5000, n=50$), selecting the top 100 features before CV yields ~3% CV error instead of the true 50% random error!
- **Likely Follow-Up:** *How do you fix it?* — Put `SelectKBest` inside a `Pipeline` so selection runs independently on each training fold.
- **Common Trap:** Doing "one quick correlation filter with `y`" in EDA before setting up CV.
</details>

<details>
<summary>3. [Intermediate] Explain the difference between averaging per-fold ROC-AUCs vs. computing ROC-AUC on concatenated Out-of-Fold (OOF) predictions.</summary>

- **Concise Answer (2–5 sentences):** Averaging per-fold AUCs evaluates ranking *within* each fold independently. Concatenating OOF predictions and computing one global AUC compares scores *across* different fold models—which breaks if one fold model outputs slightly higher raw probabilities than another (miscalibrated relative shifts), artificially lowering global OOF AUC.
- **Go Deeper:** Conversely, in LOOCV ($k=n$), per-fold AUC is undefined (only 1 sample per fold!), so you *must* pool OOF predictions—just ensure models are calibrated.
- **Likely Follow-Up:** *Why can't you compute ROC-AUC on a fold with only 1 class?* — ROC-AUC requires at least one positive and one negative sample; `StratifiedKFold` prevents single-class folds.
- **Common Trap:** Reporting OOF AUC when fold models have uncalibrated score offsets (like uncalibrated SVMs).
</details>

<details>
<summary>4. [Intermediate] How does hyperparameter tuning cause "Winner's Curse" in CV, and how does Nested CV solve it?</summary>

- **Concise Answer (2–5 sentences):** Every time you evaluate a hyperparameter configuration on CV and pick the maximum score, you select partially for configurations that got lucky on those specific folds. Nested CV runs an inner CV loop to pick hyperparameters and an outer CV loop to evaluate the *entire tuning procedure* on untouched outer folds, removing this optimistic bias.
- **Go Deeper:** Alternatively, if your dataset is large enough, keep a strictly untouched **Test Set** and only tune on Train+CV.
- **Likely Follow-Up:** *If Nested CV trains 5 outer $\times$ 4 inner = 20 pipelines per config, which model do you deploy?* — None of the 20; you run the inner tuning procedure on 100% of the data to train the final production model.
- **Common Trap:** Reporting the best `GridSearchCV.best_score_` as an unbiased test estimate.
</details>

<details>
<summary>5. [Intermediate] Why should `StratifiedKFold` be used for classification, and what if you also have groups?</summary>

- **Concise Answer (2–5 sentences):** `StratifiedKFold` preserves class proportions in every fold, reducing score variance and preventing folds with zero minority samples. If you also have entity groups (e.g., multiple rows per user), use `StratifiedGroupKFold`, which keeps all rows of a group together while approximating class balance across folds.
- **Go Deeper:** Note that `StratifiedGroupKFold` may not achieve *exact* stratification if group sizes or group label distributions vary widely, so check fold class counts!
- **Likely Follow-Up:** *What if one giant group has 50% of all positives?* — `StratifiedGroupKFold` will put that group in one fold, creating imbalance across folds; you may need to inspect or rebalance group-level sampling.
- **Common Trap:** Using `GroupKFold` without stratification on a 2% positive dataset and getting a fold with 0 positives.
</details>

<details>
<summary>6. [Advanced] In financial or IoT time series, why is `TimeSeriesSplit` alone sometimes still leaky without an embargo gap?</summary>

- **Concise Answer (2–5 sentences):** If your target is a 7-day forward return (or your features use 7-day rolling averages), observations right at the end of the training window have targets/features that overlap temporally with the first 7 days of the validation window. Adding a **purge/embargo gap** of $\ge 7$ days between train end and validation start eliminates this overlap.
- **Go Deeper:** Marcos López de Prado formalizes this as **Purged & Embargoed CV** in *Advances in Financial Machine Learning*.
- **Likely Follow-Up:** *What if you use lag features ($t-1, t-7$) computed globally before `TimeSeriesSplit`?* — Lag features only look backward, so they don't leak future, *except* `dropna()` or global scaling on them can still leak if done outside the pipeline.
- **Common Trap:** Assuming chronological splitting automatically guarantees zero temporal overlap.
</details>

<details>
<summary>7. [Advanced] Why can small validation folds in LOOCV or high-$k$ CV distort Precision-Recall or ROC-AUC?</summary>

- **Concise Answer (2–5 sentences):** Non-linear, rank-based, or ratio metrics (like ROC-AUC, PR-AUC, and $F_1$) are biased or undefined on tiny folds—e.g., if a fold has only 2 positive samples, ROC-AUC jumps in coarse steps of `0.5` and PR-AUC has huge variance. For such metrics, $k=5$ or $k=10$ (with sufficient positives per fold) is far more reliable than high-$k$ or LOOCV.
- **Go Deeper:** By contrast, linear/additive metrics like MSE or Accuracy average cleanly across tiny folds without small-sample ratio bias.
- **Likely Follow-Up:** *How many positives should each validation fold ideally have?* — At least 20–30+ positives per fold for stable PR/ROC curves; otherwise use fewer folds or repeated stratified CV.
- **Common Trap:** Using 10-fold CV when you only have 15 total positive samples (only 1–2 positives per fold!).
</details>

<details>
<summary>8. [Advanced] What is Repeated $k$-Fold CV, and when is it useful?</summary>

- **Concise Answer (2–5 sentences):** Repeated $k$-Fold CV runs $k$-fold CV multiple times (e.g., 5 repeats of 5-fold CV = 25 evaluations) with different random shuffles each time and averages all scores. It reduces the variance introduced by a single arbitrary fold partition on small, noisy tabular datasets.
- **Go Deeper:** Note that the 25 fold scores are *not* independent, so standard error formulas assuming $n=25$ independent samples underestimate uncertainty (use Nadeau-Bengio corrected t-tests when comparing two models).
- **Likely Follow-Up:** *Can you use Repeated K-Fold on time series?* — No! Shuffling destroys temporal order.
- **Common Trap:** Running a naive paired t-test across 25 repeated CV scores and claiming $p < 0.001$ significance.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** A dataset has 40 positive samples and 960 negative samples across 200 users (5 rows per user). You want 5-fold CV. Identify two pitfalls if you use `KFold(n_splits=5, shuffle=True)`.

<details>
<summary>Solution 1</summary>

1. **Group Leakage:** Rows from the same user get split across train and validation folds.
2. **Unstratified Class Imbalance:** With only 40 positives, random folds could have wildly uneven positive counts.
**Fix:** Use `StratifiedGroupKFold(n_splits=5)`.
</details>

**Problem 2:** You run 500 random hyperparameter combinations on 5-fold CV and pick the winner with CV F1 = 0.88. Why is 0.88 likely an overestimate, and how do you get an honest final number?

<details>
<summary>Solution 2</summary>

**Winner's Curse (multiple-testing bias):** Picking the max of 500 noisy CV scores selects for lucky fold splits. Get an honest estimate by evaluating the final retrained model **once** on a locked **Test Set** (or using **Nested CV**).
</details>

## 14. Further Reading
- [scikit-learn — Nested vs. Non-Nested Cross-Validation](https://scikit-learn.org/stable/auto_examples/model_selection/plot_nested_cross_validation_iris.html)
- [Hastie, Tibshirani, Friedman — ESL Ch. 7.10 (The Wrong and Right Way to Do Cross-Validation)](https://hastie.su.domains/ElemStatLearn/)

---
**Navigation:** [Previous: Threshold Selection & Cost Matrices](./03-threshold-selection.md) | [Module Index](./README.md) | [Next: A/B Testing Basics](./05-a-b-testing-basics.md)
