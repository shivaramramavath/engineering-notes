# 15 — Common Preprocessing Mistakes

> Diagnose and eliminate the highest-impact preprocessing bugs in ML: fit-before-split leakage, target encoding without CV, SMOTE-before-CV, sparse centering, and train/serve skew.

| Metadata | Value |
| :--- | :--- |
| **Level** | Intermediate to Advanced |
| **Prerequisites** | [14 — Which Model Needs Which Preprocessing](./14-which-model-needs-which-preprocessing.md) |
| **Time to Read** | 15 minutes |
| **Status** | Complete |
| **Version Baseline** | Python `3.14.0`, scikit-learn `1.9.1` |

---

## Table of Contents
1. [What & Why](#1-what--why)
2. [Core Concepts](#2-core-concepts)
3. [How It Works Internally](#3-how-it-works-internally)
4. [The 10 Most Expensive Preprocessing Mistakes](#4-the-10-most-expensive-preprocessing-mistakes)
5. [Minimal Verified Example](#5-minimal-verified-example)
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
- **Definition:** Preprocessing bugs are silent structural errors where information from validation/test/future rows leaks into training, or where training and inference apply inconsistent transformations.
- **Problem Statement:** Unlike syntax errors, preprocessing leakage **does not raise exceptions**—it produces suspiciously great offline CV scores followed by catastrophic failure in production.
- **Real-World Relevance:** Mastering these failure modes is what separates reliable production ML engineers from notebook experimenters.

---

## 2. Core Concepts
- **Two Root Causes of Preprocessing Failure:**
  1. **Data Leakage:** Any statistic ($\mu$, $\sigma$, median, vocabulary, target encoding, synthetic SMOTE neighbors, feature selection scores) computed using validation, test, or future rows.
  2. **Train/Serve Skew:** Any transformation (`pd.get_dummies`, ad-hoc `fillna`, different image normalization, missing column ordering) that behaves differently at inference than during training.

---

## 3. How It Works Internally
The `ml_toolkit` architecture prevents both root causes structurally:

```mermaid
flowchart LR
    A[validate_schema] --> B[split_train_val_test / CV]
    B --> C["Pipeline(build_preprocessor + model)"]
    C --> D["fit() on Train Fold Only"]
    D --> E["save_artifact (1 Atomic File)"]
    E --> F["Production Inference (Zero Skew)"]
```

---

## 4. The 10 Most Expensive Preprocessing Mistakes

| # | Mistake | What Goes Wrong | Symptom | `ml_toolkit` / Sklearn Fix |
| :--- | :--- | :--- | :--- | :--- |
| 1 | **Fit-before-split** (`scaler.fit(X)` before `train_test_split`) | Test mean/std/median/vocab leaks into train | Optimistic CV/test scores | Split first (`split_train_val_test`), fit `Pipeline` on train only |
| 2 | **Target encoding without CV** (`df.groupby(cat)[y].mean()`) | Row's own `y` leaks into its encoded feature | Near-100% train accuracy on rare categories, test collapse | Use `TargetEncoder(cv=3)` (`"categorical_target_safe"`) inside `Pipeline` |
| 3 | **SMOTE / oversampling before CV** | Synthetic samples interpolate across train/val boundary | Fake high F1 in CV, poor test F1 | Resample strictly inside each train fold (or use `class_weight="balanced"`) |
| 4 | **Feature selection before CV** (`SelectKBest` on full `X, y`) | Selector sees validation labels | Selection bias inflates CV score | Put `SelectKBest` / `RFE` inside `Pipeline` |
| 5 | **Random `KFold` on time series** | Future rows train the model to predict past rows | Unrealistic backtest, production collapse | Sort chronologically + `get_cv_splitter("timeseries")` |
| 6 | **Random `KFold` on grouped entities** | Same `user_id` / `patient_id` in train and test | Model memorizes user IDs instead of generalizing | Use `get_cv_splitter("group")` with `groups=df[roles.group_col]` |
| 7 | **Using `pd.get_dummies()` in training** | No memory of training categories | Production crash when inference row has 1 category or unseen category | Use `OneHotEncoder(handle_unknown="ignore")` (`"categorical_onehot"`) |
| 8 | **Centering sparse matrices** (`StandardScaler()` on TF-IDF) | Subtracting mean densifies sparse matrix | `ValueError` or OOM crash | Use `MaxAbsScaler()`, `StandardScaler(with_mean=False)`, or `TruncatedSVD` |
| 9 | **Dropping rows with `NaN` / outliers at inference** | `dropna()` or `z < 3` filter in serving code | API refuses to score valid production requests | Impute (`SimpleImputer`) and clip bounds; never drop test/prod rows |
| 10 | **Using `rolling().mean()` without `.shift(1)`** | Window includes current target $y_t$ | Near-zero RMSE in dev, impossible at inference | Always `.shift(horizon).rolling(window).mean()` |

---

## 5. Minimal Verified Example
> **Setup:** Demonstrates the leakage-free `ml_toolkit` pattern (`build_training_pipeline` + `run_cv_evaluation`), verified in `E:\Learning\ML-scratch\tests\test_toolkit.py`.

```python
from ml_toolkit import ColumnRoles, build_preprocessor, build_training_pipeline, run_cv_evaluation

roles = ColumnRoles(numeric=("f0", "f1", "f2", "f3"))
pipe = build_training_pipeline(build_preprocessor("numeric_scaled", roles), "logistic_regression")
cv_summary = run_cv_evaluation(pipe, df[["f0", "f1", "f2", "f3"]], y, cv=3, scoring=["accuracy"])
```

**Observed Output (scratch-verified in `test_pipeline_eval_post_tune_explain_persist_monitor`):**
```text
{'test_accuracy_mean': > 0.7}  # StandardScaler and SimpleImputer are re-fit inside each of the 3 CV folds
```

---

## 6. Edge Cases & Pitfalls

| Pitfall / Mistake | Why It Happens | Symptom / Failure | Fix |
| :--- | :--- | :--- | :--- |
| Reusing a fitted `preprocessor` across CV folds | Calling `X_prep = prep.fit_transform(X)` once before `cross_val_score` | Fold-to-fold leakage of scalers/imputers | Pass the *unfitted* `Pipeline` to `run_cv_evaluation` |
| `remainder="passthrough"` with ID/target columns | Forgetting to drop `id` or `target` | Model learns `id` or `target` directly | Keep `remainder="drop"` (default in `build_preprocessor`) |

---

## 7. Best Practices
- **Audit checklist before trusting any CV score:**
  - Is `test_df` completely untouched until final evaluation?
  - Are all stateful transforms (`Imputer`, `Scaler`, `Encoder`, `TfidfVectorizer`, `SelectKBest`, `PCA`) inside `Pipeline`?
  - Does your CV splitter match entity (`group`) and time (`timeseries`) structure?
  - Can your serialized `Pipeline` score a single raw `1`-row DataFrame containing `NaN`s and unseen categories without crashing?

---

## 8. When to Use & Comparison

| Workflow | Leakage Risk | Train/Serve Skew Risk | Recommended? |
| :--- | :--- | :--- | :--- |
| **`ml_toolkit` (`validate_schema` + `split` + `Pipeline`)** | Minimal | Minimal (1 artifact) | **Yes — production standard** |
| **Ad-hoc notebook pandas transforms before `train_test_split`** | **High** | **High** | **No** |

---

## 9. Production Notes (Caching, Queues & Observability)
- **Caching:** Never cache preprocessed features across different train/val splits unless the cache is keyed by fold ID and fit-split hash.
- **Background Work:** Automate a "single-row inference smoke test" (with `NaN`s and unseen categories) in CI before deploying any serialized model artifact.
- **Telemetry:** Compare training feature distributions against production payloads (`ks_drift_check`, `population_stability_index`, `missing_rate_delta` in `ml_toolkit/monitor.py`).

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Why is calling StandardScaler().fit_transform(X) before train_test_split considered data leakage, even if it doesn't use y?</summary>

- **Concise Answer:** Because `StandardScaler` computes the mean and standard deviation using test-set rows. Even though `y` isn't used, the test set's feature distribution influences the transformation of training data, violating the rule that test data must remain completely unseen during training.
- **Go Deeper:** In small datasets or datasets with outliers/shifts, this unsupervised leakage can measurably bias model selection and threshold tuning. Putting `StandardScaler` inside `Pipeline` eliminates it at zero extra code cost.
- **Common Trap:** Thinking only leakage involving `y` matters ("it's just scaling `X`!").
</details>

<details>
<summary>2. [Intermediate] Your model gets 0.99 ROC-AUC in CV, 0.98 on test, and 0.52 in production. List 3 preprocessing bugs that can cause this.</summary>

- **Concise Answer:** (1) A target-proxy or post-event column leaked into `X` (e.g., `account_closed_date` when predicting churn). (2) `GroupKFold` or `TimeSeriesSplit` was omitted, so the same users or adjacent timestamps appeared in both train and test. (3) Train/serve skew—production sends raw units, BGR images, or differently formatted categories than offline training.
- **Go Deeper:** Notice how *both* CV and test can look great if the leakage happened before splitting (or if the leaky column exists in the historical export but isn't available at prediction time in production!).
- **Common Trap:** Blaming "concept drift" in production before checking for temporal/proxy leakage in the training export.
</details>

---

## 11. Practice Exercises

<details>
<summary>Exercise 1: Spot all 3 bugs in a broken preprocessing script</summary>

- **Task:** Identify the 3 bugs in:
```python
df["cat_enc"] = df.groupby("cat")["target"].transform("mean")
X_scaled = StandardScaler().fit_transform(df.drop(columns=["target"]))
X_tr, X_te, y_tr, y_te = train_test_split(X_scaled, df["target"], test_size=0.2)
```
- **Solution:**
```text
Bug 1: Naive target encoding on full df before splitting (target leakage from row's own y and test rows).
Bug 2: StandardScaler().fit_transform() on full X before train_test_split (unsupervised fit-before-split leakage).
Bug 3: Numeric encoding of "cat" + scaling outside a Pipeline means inference cannot transform raw strings consistently (train/serve skew).
Fix: Split first with split_train_val_test(), then wrap build_preprocessor("categorical_target_safe", roles) inside Pipeline.
```
</details>

---

## 12. Summary & Cheat Sheet
- **Split first, fit inside `Pipeline`:** Never fit any imputer, scaler, encoder, vectorizer, or selector before splitting.
- **Match CV to structure:** `stratified` for classes, `group` for entities, `timeseries` for time.
- **Keep `remainder="drop"` and `handle_unknown="ignore"`** so production never leaks or crashes.

---

## 13. Further Reading
- [scikit-learn Common Pitfalls and Recommended Practices](https://scikit-learn.org/stable/common_pitfalls.html)

---

**Navigation:** [Prev: 14 — Which Model Needs Which Preprocessing](./14-which-model-needs-which-preprocessing.md) | [Module Index](./README.md) | [Next: Module 03 — Modeling Toolkit](../03-modeling-toolkit/README.md)
