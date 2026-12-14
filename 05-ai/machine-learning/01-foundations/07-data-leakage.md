# Data Leakage

> Data leakage occurs whenever information from outside the training set—or from the future relative to prediction time `t_0`—leaks into features, preprocessing, or splits, producing **sky-high offline scores that collapse in production**.

| Metadata | Value |
| :--- | :--- |
| **Level** | Beginner |
| **Prerequisites** | [06 Evaluation Concepts](./06-evaluation-concepts.md) |
| **Time to Read** | 14 minutes |
| **Status** | Complete |
| **Version Baseline** | Theory-only (track-wide) |

---

## Table of Contents
1. [What & Why](#1-what--why)
2. [Core Concepts](#2-core-concepts)
3. [How It Works Internally](#3-how-it-works-internally)
4. [Interfaces & Abstractions](#4-interfaces--abstractions)
5. [Minimal Worked Numeric Example](#5-minimal-worked-numeric-example)
6. [Edge Cases & Pitfalls](#6-edge-cases--pitfalls)
7. [Best Practices](#7-best-practices)
8. [When to Use & Comparison](#8-when-to-use--comparison)
9. [Production Notes (Caching, Queues & Observability)](#9-production-notes-caching-queues--observability)
10. [Interview Questions](#10-interview-questions)
11. [Practice Exercises](#11-practice-exercises)
12. [Summary & Cheat Sheet](#12-summary--cheat-sheet)
13. [Further Reading](#13-further-reading)

---

## 1. What & Why
- **Definition:** Data leakage is any pathway where the model accesses signals during training or validation that would **not be legitimately available at inference time `t_0`**.
- **Problem Statement:** Leakage is the #1 cause of "99% AUC in notebook, 55% AUC in production." Because leaked features correlate strongly with the target, models latch onto them and ignore real predictive signals.
- **Real-World Relevance:** `ml_toolkit` prevents structural leakage by design: `splits.py` enforces group/time splits *before* `pipeline.py` fits `preprocess.py` transformers strictly inside training folds.

---

## 2. Core Concepts
Four main leakage taxonomy categories:
1. **Target (Future) Leakage:** A feature is recorded *after* `t_0` or is a direct consequence of the outcome (e.g., `loan_chargeoff_date`, `refund_issued_flag`, `hospital_discharge_notes` when predicting admission mortality).
2. **Preprocessing / Train-Test Contamination:** Computing global statistics (`StandardScaler` mean/std, `SimpleImputer` median, `TF-IDF` vocabulary, `TargetEncoder`, `SMOTE` oversampling, or feature selection) on the *combined* dataset before splitting.
3. **Group / Entity Leakage:** Multiple rows belong to the same user, patient, or session, and random splitting puts the same user in both train and test (model memorises user IDs/quirks rather than generalising to new users).
4. **Temporal Leakage:** Random shuffling on time-ordered data lets future market/seasonal regimes leak into past training folds.

---

## 3. How It Works Internally

```mermaid
flowchart LR
    A[Raw Dataset] --> B[1. Split FIRST: Time / Group / Stratified]
    B --> C[Train Fold]
    B --> D[Val / Test Fold]
    C --> E[2. Fit Imputer, Scaler, Encoder on Train ONLY]
    E --> F[3. Transform Train & Val/Test]
```

**Golden Invariant:** Anything that learns parameters from data (means, medians, category frequencies, PCA axes, SMOTE neighbours, feature-selection p-values, thresholds) **must** be `.fit()` strictly on the training split inside each CV fold.

---

## 4. Interfaces & Abstractions
- **Theory Companion:** [`../../../07-cs-fundamentals/machine-learning-core/00-foundations/README.md`](../../../07-cs-fundamentals/machine-learning-core/00-foundations/README.md)
- **Leak-Free Toolkit Implementation:** [`../02-preprocessing-toolkit/README.md`](../02-preprocessing-toolkit/README.md) (`splits.py`, `preprocess.py`) and [`../03-model-registry/README.md`](../03-model-registry/README.md) (`pipeline.py`).

---

## 5. Minimal Worked Numeric Example
**Preprocessing Contamination (Mean Imputation & Scaling):**
Suppose `Train = [10, 20, 30]` (true mean `20`, std `8.16`) and `Test = [100, NaN]`:
- **Leaky (fit on all 5 values `[10, 20, 30, 100]`):** Global mean = `(10 + 20 + 30 + 100) / 4 = 40`. `Test`'s `NaN` is imputed with `40`—using `100` from the test set itself!
- **Leak-Free (fit on Train only):** Train mean = `20`. `Test`'s `NaN` is imputed with `20`, and scaled using Train's `mean=20, std=8.16`, keeping `Test` 100% isolated from training statistics.

---

## 6. Edge Cases & Pitfalls

| Pitfall / Mistake | Why It Happens | Symptom / Failure | Fix |
| :--- | :--- | :--- | :--- |
| Running SMOTE before `train_test_split` | Oversampling minority rows globally | Synthetic test-near-duplicate rows in train -> fake `0.99` F1 | Apply resampling inside CV training fold only |
| Global feature selection (`SelectKBest` on full `X, y`) | Selecting top-K features before CV | Optimistically biased CV error | Put `SelectKBest` inside `Pipeline` |
| Duplicate or near-duplicate rows across train/test | Uncleaned log exports or data augmentation | Memorised duplicates inflate test score | Deduplicate by entity/content hash before splitting |
| Proxy IDs (`customer_id`, `row_index`, `timestamp`) | Monotonic IDs correlated with target drift | Model learns ID ranges instead of domain signal | Drop opaque IDs; use `group_col` in `GroupKFold` |

---

## 7. Best Practices
- **Split first, touch nothing before splitting.**
- Wrap *every* stateful transformation inside a `scikit-learn` `Pipeline` (`build_training_pipeline`).
- Audit top-importance features (`explain.py`): if a feature looks "too good to be true" (e.g., `0.99` single-feature AUC), suspect target leakage immediately.
- Use `TimeSeriesSplit` for temporal data and `GroupKFold` / `StratifiedGroupKFold` when rows cluster by entity.

---

## 8. When to Use & Comparison

| Split Strategy | Best For | Avoid When | Trade-Off |
| :--- | :--- | :--- | :--- |
| **StratifiedKFold** | Independent iid classification rows | Time-ordered or grouped rows | Preserves class balance; leaks across time/groups |
| **GroupKFold / StratifiedGroupKFold** | Multiple rows per user/patient/device | Purely iid rows with no entity grouping | Tests generalisation to unseen entities |
| **TimeSeriesSplit (Expanding/Sliding)** | Forecasting, churn, fraud over time | Non-temporal static cross-sections | Respects causality (`train < val`); smaller early folds |

---

## 9. Production Notes (Caching, Queues & Observability)
- **Caching:** Never cache global dataset statistics computed across future partitions; version feature tables with explicit `as_of_timestamp`.
- **Background Work:** Point-in-time (`ASOF`) joins in feature pipelines must run with strict `feature_ts <= event_ts` predicates.
- **Telemetry:** Alert if offline validation AUC jumps suspiciously (`> 0.98` on noisy human behaviour) or if live production AUC diverges sharply from offline CV.

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Why is fitting `StandardScaler` on the full dataset before splitting considered data leakage?</summary>

- **Concise Answer:** Because the global mean and standard deviation incorporate test-set values, leaking information about the test distribution's location and scale into the training pipeline (and worse, in `SimpleImputer` or `TargetEncoder`, leaking test labels/values directly).
- **Go Deeper:** Even when `StandardScaler` leakage causes only a small metric bump on large iid tables, `TargetEncoder`, `SMOTE`, or `SelectKBest` before splitting can inflate CV scores by 10–30 points.
- **Common Trap:** Saying "scaling is just linear rescaling so it doesn't matter"—it violates the strict separation rule and breaks reproducibility when test size = 1 row in production.
</details>

<details>
<summary>2. [Intermediate] How do you systematically detect target leakage during model development?</summary>

- **Concise Answer:** Inspect top permutation/SHAP feature importances for suspiciously dominant predictors, check feature creation timestamps against prediction time `t_0`, and verify whether any feature has missingness patterns or values only populated *after* the target event.
- **Go Deeper:** A classic red flag is a feature like `updated_at` or `account_status` that is overwritten in-place in the transactional DB rather than snapshotted at `t_0`.
- **Common Trap:** Celebrating a `0.99` validation AUC without auditing the top 5 features.
</details>

<details>
<summary>3. [Intermediate] What is the difference between `GroupKFold` and `TimeSeriesSplit`, and when do you need both?</summary>

- **Concise Answer:** `GroupKFold` prevents the same entity (user/patient) from appearing in both train and test, while `TimeSeriesSplit` prevents future timestamps from leaking into past training folds. When users generate events over time (e.g., fraud or churn), you need **temporal splitting** (train on past months, test on future months) or purged/embargoed group-time splits.
- **Go Deeper:** In financial/fraud data, a transaction at `t` might share a 30-day label window with `t + 15d`; an **embargo/purge gap** of `H` days between train and test prevents label-window overlap.
- **Common Trap:** Using random `KFold` on user-event logs.
</details>

---

## 11. Practice Exercises

<details>
<summary>Exercise 1: Spot Three Leaks in a Hospital Readmission Pipeline</summary>

- **Task:** A pipeline predicts 30-day hospital readmission using: (a) `discharge_summary_length`, (b) `StandardScaler` fit on the full CSV, and (c) `KFold(shuffle=True)` on a dataset where patients average 3 visits each. Identify all three leaks and their fixes.
- **Solution:** (a) Target/temporal leakage if `discharge_summary_length` is only known at discharge while prediction is needed at admission -> restrict features to admission-time `t_0`. (b) Preprocessing leakage -> put `StandardScaler` inside `Pipeline`. (c) Group + temporal leakage -> use `GroupKFold` by `patient_id` (and temporal split if drift exists).
</details>

---

## 12. Summary & Cheat Sheet
- **Split first**, **fit transformers inside CV folds**, **never peek at `> t_0`**.
- Match split to structure: **iid** -> `StratifiedKFold`; **entities** -> `GroupKFold`; **time** -> `TimeSeriesSplit`.
- Suspiciously high offline metrics (`> 0.98`) = audit for leakage first!

---

## 13. Further Reading
- [scikit-learn: Common Pitfalls — Data Leakage](https://scikit-learn.org/stable/common_pitfalls.html#data-leakage)
- [CS Fundamentals: Data Leakage](../../../07-cs-fundamentals/machine-learning-core/00-foundations/README.md)

---

**Navigation:** [Prev: 06 Evaluation Concepts](./06-evaluation-concepts.md) | [Module Index](./README.md) | [Next: 08 No Free Lunch & Model Selection](./08-no-free-lunch-and-model-selection.md)
