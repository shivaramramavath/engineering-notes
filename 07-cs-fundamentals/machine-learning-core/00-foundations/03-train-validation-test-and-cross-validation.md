# Train / Validation / Test Splits & Cross-Validation

> **Summary:** Splitting data into Training, Validation, and Test sets prevents optimistic bias by separating parameter fitting, hyperparameter tuning, and final unbiased evaluation, while $k$-fold Cross-Validation maximizes data efficiency and reduces evaluation variance on smaller datasets.

| Attribute | Details |
| :--- | :--- |
| **Subject** | ML Core |
| **Level** | Beginner |
| **Prerequisites** | [02-ml-workflow.md](./02-ml-workflow.md) |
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
- **Training Set:** The subset used to fit model parameters (weights, tree splits).
- **Validation (Dev) Set:** The held-out subset used to compare models, tune hyperparameters, and trigger early stopping.
- **Test Set:** A strictly untouched holdout set evaluated **once** at the very end to estimate real-world generalization performance.
- **$k$-Fold Cross-Validation (CV):** A resampling procedure that partitions the training data into $k$ equal folds, trains $k$ separate models (each using $k-1$ folds for training and 1 fold for validation), and averages the $k$ validation scores.

## 2. Why It Exists
Evaluating a model on the same data it trained on rewards memorization (overfitting). Furthermore, if you tune hyperparameters repeatedly against a single test set, you indirectly leak test information into model selection ("overfitting the validation/test set"). A three-way split (or Train+CV + final Test) isolates final evaluation from tuning bias, and CV reduces the luck of a single random split.

## 3. Intuition & Analogy
Think of **preparing for a university final exam**:
- **Training Set:** Homework problems with solutions—you study these to learn.
- **Validation Set:** Practice mock exams—you take them repeatedly to adjust your study strategy (hyperparameters).
- **Test Set:** The actual proctored final exam—you only see it once; peeking at it early invalidates your grade.
- **$k$-Fold Cross-Validation:** Taking 5 different mock exams covering different 20% slices of the syllabus so your readiness score isn't skewed by one unusually easy or hard mock test.

## 4. How It Works
```mermaid
flowchart TD
    All[Full Dataset] --> TV[Train + Val: 80%]
    All --> Test[Test Set: 20% - Locked Until End]
    TV --> F1[Fold 1: Val | Train F2-F5]
    TV --> F2[Fold 2: Val | Train F1,F3-F5]
    TV --> F3[Fold 3: Val | Train F1-F2,F4-F5]
    TV --> F4[Fold 4: Val | Train F1-F3,F5]
    TV --> F5[Fold 5: Val | Train F1-F4]
    F1 & F2 & F3 & F4 & F5 --> Avg[Mean CV Score +/- Std]
    Avg -->|Select Best Hyperparams| Retrain[Retrain on Full 80% Train+Val]
    Retrain --> FinalEval[Evaluate Once on 20% Test Set]
```

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Holdout Split** | Single static partition into train/val/test (e.g., 70/15/15 or 80/10/10). |
| **Stratified $k$-Fold** | $k$-fold CV that preserves the exact class proportion in every fold (essential for imbalanced classification). |
| **Group $k$-Fold** | $k$-fold CV ensuring all samples from the same group (e.g., same patient or user ID) stay in the same fold. |
| **TimeSeriesSplit** | Expanding or rolling window validation where training folds always precede validation folds chronologically. |
| **LOOCV** | Leave-One-Out Cross-Validation: $k = n$ (each sample is its own validation fold). |
| **Nested CV** | Outer CV loop for unbiased error estimation + inner CV loop for hyperparameter tuning. |

## 6. Worked Example / Numerical
Suppose we have **1,000 samples** (900 negative, 100 positive = 10% positive rate):
1. **Initial Holdout:** Use Stratified Split to reserve **200 samples** (180 neg, 20 pos) as the locked **Test Set**, leaving **800 samples** (720 neg, 80 pos) for Train+CV.
2. **5-Fold Stratified CV on the 800 samples:**
   - Each fold has $800 / 5 = 160$ samples (**144 neg, 16 pos** — preserving 10% positive rate).
   - For hyperparameter config $C=1.0$, the 5 validation F1-scores are: `[0.72, 0.75, 0.70, 0.74, 0.74]`.
   - Mean CV F1 = $(0.72 + 0.75 + 0.70 + 0.74 + 0.74) / 5 = 0.730$, Std = $0.0179$.
3. **Final Model:** Select the winning config, retrain on **all 800 Train+CV samples**, and evaluate **once** on the 200 Test samples.

## 7. Advantages, Disadvantages & Trade-Offs
- **Single Holdout (Train/Val/Test):** Fast ($1\times$ training cost), ideal for huge datasets ($>1\text{M}$ rows) or expensive Deep Learning; high variance if dataset is small.
- **$k$-Fold CV ($k=5$ or $10$):** Uses every non-test sample for both training and validation, gives mean + variance of performance; costs $k\times$ compute.
- **LOOCV ($k=n$):** Nearly unbiased estimate of error; $n\times$ compute cost and surprisingly *high variance* because the $n$ training sets overlap by $(n-2)$ samples.

## 8. Comparison Table
| Strategy | Compute Cost | Bias / Variance of Estimate | When to Use |
| :--- | :--- | :--- | :--- |
| **Train/Val/Test Holdout** | $1\times$ | Higher variance on small data | Large datasets ($>100\text{k}$–$1\text{M}$), Deep Learning |
| **5-Fold / 10-Fold CV** | $5\times$ / $10\times$ | Low bias, low variance | Small-to-medium tabular datasets |
| **Stratified $k$-Fold** | $k\times$ | Preserves class balance | Classification (especially imbalanced) |
| **Group $k$-Fold** | $k\times$ | Prevents entity leakage | Repeated measures per user/patient/device |
| **TimeSeriesSplit** | $k\times$ | Respects temporal causality | Forecasting, stock/churn/sensor time series |

## 9. Real-World Usage
- **Tabular Competitions & Finance:** 5-fold or 10-fold Stratified/Group CV is standard for model selection and out-of-fold stacking.
- **Time Series (Retail Demand, Fraud):** Chronological splits (e.g., train Jan–Sep, val Oct, test Nov–Dec) to mirror production forecasting.
- **Deep Learning (LLMs / Vision):** Single large holdout split because $k$-fold training on GPUs for weeks is prohibitively expensive.

## 10. Common Misconceptions
1. **"You should randomly shuffle time-series data before $k$-fold CV."** — False! Shuffling lets future data leak into past training folds, wildly inflating validation accuracy.
2. **"After 5-fold CV, you average the 5 models' weights for production (or pick the best fold)."** — Usually you **retrain a fresh model on 100% of the Train+Val data** using the winning hyperparameters (or ensemble the 5 fold models at inference if compute allows).
3. **"60/20/20 is always the right split ratio."** — On 100M rows, 1% (1M rows) is plenty for validation and test; 98/1/1 is far better than wasting 40M rows!

## 11. Quick Revision
- **Train** fits weights; **Validation** tunes hyperparameters; **Test** estimates final generalization once.
- **$k$-Fold CV** ($k=5$ or $10$) averages performance across $k$ folds to reduce split luck.
- Use **Stratified** for imbalanced classes, **Group** for repeated entities, **TimeSeriesSplit** for temporal data.
- Never tune hyperparameters on the Test set.
- **Nested CV** separates hyperparameter tuning (inner loop) from unbiased evaluation (outer loop).
- **1-Minute Spoken Interview Answer:** "We split data into training, validation, and test sets so that parameter fitting, hyperparameter tuning, and final unbiased evaluation remain strictly separated. On small-to-medium datasets, a single validation split can be noisy, so we use $k$-fold cross-validation—typically 5 or 10 folds—to train and validate across all slices and report the mean and standard deviation. Depending on data structure, we use Stratified $k$-fold for imbalanced classes, Group $k$-fold when multiple rows belong to the same user or patient, and chronological splits for time series. Finally, we retrain with the best hyperparameters on the full non-test data and evaluate once on the locked test set."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Why do we need a validation set in addition to a training and test set?</summary>

- **Concise Answer (2–5 sentences):** If we use the test set repeatedly to select models and tune hyperparameters, we overfit our design choices to that test set, making its score optimistically biased. A separate validation set absorbs the tuning iterations so the test set remains a clean, single-use proxy for unseen production data.
- **Go Deeper:** Think of hyperparameter tuning as another form of learning—it consumes degrees of freedom from the validation set.
- **Likely Follow-Up:** *What if you have very little data—can you still have a validation set?* — Use $k$-fold CV on the training split to act as rotating validation folds, keeping a small final test holdout (or use Nested CV).
- **Common Trap:** Reporting the best validation score achieved after 200 tuning runs as your expected production accuracy.
</details>

<details>
<summary>2. [Basic] What is Stratified $k$-Fold Cross-Validation and when is it mandatory?</summary>

- **Concise Answer (2–5 sentences):** Stratified $k$-fold ensures each fold contains approximately the same percentage of samples of each target class as the full dataset. It is essential for classification with class imbalance or small datasets, where random splitting could leave a fold with zero minority-class examples.
- **Go Deeper:** In scikit-learn, `cross_val_score` defaults to `StratifiedKFold` for classifiers and standard `KFold` for regressors.
- **Likely Follow-Up:** *Can you stratify on a continuous regression target?* — Not directly, though you can bin the continuous target into quantiles and stratify on the bins.
- **Common Trap:** Using plain random $k$-fold on a 1% fraud dataset and getting folds with wildly different positive counts.
</details>

<details>
<summary>3. [Intermediate] How do you choose the value of $k$ in $k$-Fold Cross-Validation?</summary>

- **Concise Answer (2–5 sentences):** $k=5$ or $k=10$ is the standard sweet spot balancing bias, variance, and compute cost. Smaller $k$ (e.g., $k=2$) trains on less data (higher pessimistic bias), while $k=n$ (LOOCV) is $n\times$ slower and has high variance across folds because the training sets are nearly identical.
- **Go Deeper:** Kohavi (1995) empirically showed that 10-fold stratified CV gives the best bias-variance trade-off for model selection on many datasets.
- **Likely Follow-Up:** *Why does LOOCV have high variance?* — Because each of the $n$ models is trained on almost the exact same $n-1$ points, their errors are highly correlated, and averaging correlated quantities doesn't reduce variance much.
- **Common Trap:** Assuming larger $k$ always means lower variance of the CV estimate.
</details>

<details>
<summary>4. [Intermediate] When should you use Group $k$-Fold instead of standard $k$-Fold?</summary>

- **Concise Answer (2–5 sentences):** Use Group $k$-fold whenever multiple rows are correlated or belong to the same entity (e.g., multiple X-rays per patient, multiple sessions per user, or multiple clips per speaker). Standard $k$-fold would put the same patient in both train and validation, letting the model memorize patient-specific artifacts instead of generalizing to new patients.
- **Go Deeper:** If you also have class imbalance *and* groups, use `StratifiedGroupKFold`.
- **Likely Follow-Up:** *What happens in production if you didn't use Group $k$-fold?* — Validation accuracy looks great, but accuracy drops sharply on brand-new users/patients in production.
- **Common Trap:** Treating row-level independence as guaranteed when SQL joins create multiple rows per entity.
</details>

<details>
<summary>5. [Intermediate] Why is standard $k$-Fold CV invalid for time-series forecasting?</summary>

- **Concise Answer (2–5 sentences):** Standard $k$-fold shuffles observations, allowing future data points to train the model that predicts past data points—violating temporal causality and leaking future trends/seasonality. Instead, use chronological splits (`TimeSeriesSplit`) where training always precedes validation.
- **Go Deeper:** For financial or autocorrelated series, also add a **purge/embargo gap** between train and validation to avoid overlap in lagged/rolling-window features.
- **Likely Follow-Up:** *What is the difference between expanding-window and sliding-window time-series CV?* — Expanding keeps all history from $t_0$ to $t_k$; sliding uses a fixed recent window $[t_k - W, t_k]$ (better when old regimes are stale).
- **Common Trap:** Saying "just don't shuffle in KFold"—even without shuffling, Fold 1 validates on the *earliest* data while training on *future* folds 2–5!
</details>

<details>
<summary>6. [Advanced] What is Nested Cross-Validation, and when is it needed?</summary>

- **Concise Answer (2–5 sentences):** Nested CV uses an inner CV loop to tune hyperparameters and an outer CV loop to evaluate the tuned model on untouched outer folds. It is needed on small datasets when you cannot afford a separate locked test set and want an unbiased estimate of the *entire modeling + tuning pipeline*.
- **Go Deeper:** Note that Nested CV estimates generalization performance of the *procedure*; to deploy a final model, you still run the inner tuning procedure on the full dataset.
- **Likely Follow-Up:** *What is the computational cost of 5x3 Nested CV?* — $5 \times 3 = 15$ model trainings per hyperparameter configuration.
- **Common Trap:** Confusing Nested CV with regular $k$-fold CV—regular CV still leaks hyperparameter selection into the CV score if you report the max score across configs.
</details>

<details>
<summary>7. [Advanced] Should split proportions (like 80/20) stay fixed as dataset size grows to 10 million rows?</summary>

- **Concise Answer (2–5 sentences):** No. The absolute number of validation/test samples needed for a tight confidence interval depends on statistical power, not a fixed 20% of the data. With 10 million rows, 1% (100,000 rows) is already massive for validation and test, allowing 98% for training.
- **Go Deeper:** For example, with $n=10,000$ test samples and accuracy $p=0.90$, the standard error is $\sqrt{0.9 \times 0.1 / 10000} = 0.003$ ($\pm 0.6\%$ 95% CI), which is plenty precise.
- **Likely Follow-Up:** *When might 1% still not be enough?* — When evaluating rare classes (e.g., 0.01% positive rate) or many granular subgroups/slices.
- **Common Trap:** Blindly applying 80/10/10 to a 50M-row dataset and throwing away 10M training examples.
</details>

<details>
<summary>8. [Advanced] If you train 5 models in 5-fold CV, which model do you deploy to production?</summary>

- **Concise Answer (2–5 sentences):** Typically, you use CV only to choose the best architecture and hyperparameters, and then **retrain a single final model on 100% of the Train+Val data** with those hyperparameters. Alternatively, if inference latency allows, you can **ensemble (average) all 5 fold models**, which often improves generalization.
- **Go Deeper:** Never pick "Fold 3's model because Fold 3 had the highest score"—that score reflects Fold 3's validation slice being easier, not that Fold 3's model is superior.
- **Likely Follow-Up:** *What if you use early stopping (e.g., XGBoost/Neural Net) during CV?* — Take the average optimal number of epochs/trees across the 5 folds when retraining on full Train+Val, or ensemble the 5 fold models.
- **Common Trap:** Deploying only the "best fold" model and discarding 20% of your training data.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** You have a dataset of 50,000 medical audio recordings from 1,000 patients (50 recordings per patient), with 5% positive for a respiratory condition. Which CV strategy should you use?

<details>
<summary>Solution 1</summary>

Use **StratifiedGroupKFold** grouped by `patient_id` and stratified by the respiratory label, so no patient appears in both train and validation while maintaining the 5% positive rate per fold.
</details>

**Problem 2:** In 5-fold CV, a model gets accuracies `[0.80, 0.82, 0.78, 0.84, 0.81]`. Compute the mean CV accuracy and sample standard deviation.

<details>
<summary>Solution 2</summary>

- Mean = $(0.80 + 0.82 + 0.78 + 0.84 + 0.81) / 5 = 4.05 / 5 = 0.8100$ (81.0%).
- Deviations from 0.81: `[-0.01, +0.01, -0.03, +0.03, 0.00]`.
- Sum of squared deviations = $0.0001 + 0.0001 + 0.0009 + 0.0009 + 0 = 0.0020$.
- Sample variance ($n-1 = 4$) = $0.0020 / 4 = 0.0005$; Sample Std = $\sqrt{0.0005} \approx 0.0224$ (2.24%).
</details>

## 14. Further Reading
- [scikit-learn — Cross-validation: evaluating estimator performance](https://scikit-learn.org/stable/modules/cross_validation.html)
- [Kohavi (1995) — A Study of Cross-Validation and Bootstrap for Accuracy Estimation](https://robotics.stanford.edu/~ronnyk/accEst.pdf)

---
**Navigation:** [Previous: The End-to-End ML Workflow](./02-ml-workflow.md) | [Module Index](./README.md) | [Next: Bias-Variance Trade-Off](./04-bias-variance-tradeoff.md)
