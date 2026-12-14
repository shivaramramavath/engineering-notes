# Baselines and Sanity Checks (`DummyClassifier`, `DummyRegressor`)

> Always establish a zero-skill baseline before tuning real models so you can quantify actual lift, verify your metric pipeline, and catch data leakage early.

| Metadata | Value |
| :--- | :--- |
| **Level** | Beginner |
| **Prerequisites** | [`00-metrics-by-task.md`](./00-metrics-by-task.md) |
| **Time to Read** | 10 minutes |
| **Status** | Complete (scratch-verified) |
| **Version Baseline** | Python 3.14.0, scikit-learn 1.9.1, NumPy 2.4.6 |

---

## Table of Contents
1. [What & Why](#1-what--why)
2. [Core Concepts](#2-core-concepts)
3. [How It Works Internally](#3-how-it-works-internally)
4. [Interfaces & Abstractions](#4-interfaces--abstractions)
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
- **Definition:** A dummy baseline (`DummyClassifier` / `DummyRegressor`) ignores input features $X$ and predicts using only summary statistics of training targets $y_{\text{train}}$ (majority class, class priors, mean, or median).
- **Problem Statement:** Reporting "95% accuracy" or "RMSE = 9.2" without a baseline hides whether the model learned real signal or merely memorized a 95/5 class imbalance or small target variance.
- **Real-World Relevance:** In production ML pipelines, dummy baselines serve as automated sanity checks: any candidate model that fails to beat `DummyClassifier` or `DummyRegressor` on the primary metric is rejected immediately.

---

## 2. Core Concepts
- **`DummyClassifier` strategies:**
  - `most_frequent`: always predicts the majority class; `predict_proba` returns `[1.0, 0.0]` (or `[0.0, 1.0]`) for every sample.
  - `stratified`: samples predictions randomly from the training class distribution.
  - `prior`: predicts the majority class in `predict()`, but outputs empirical training class priors in `predict_proba()`.
  - `uniform`: predicts classes uniformly at random.
- **`DummyRegressor` strategies:**
  - `mean`: predicts $\bar{y}_{\text{train}}$ (minimizes training MSE; yields $R^2 \approx 0$ on test data).
  - `median`: predicts $\text{median}(y_{\text{train}})$ (minimizes training MAE).
  - `quantile`: predicts a specified quantile (e.g., `quantile=0.9`).
- **Random-Baseline AUC:**
  - **ROC-AUC** of any constant or random-ranking predictor is **`0.50`**.
  - **PR-AUC (`average_precision_score`)** of a random/constant predictor equals the **positive class prevalence** $\frac{P}{P + N}$ (e.g., `0.2167` when 21.7% of test labels are positive, NOT `0.50`).

---

## 3. How It Works Internally
`DummyClassifier` and `DummyRegressor` implement the standard scikit-learn estimator API (`fit`, `predict`, `predict_proba`), storing only `y_train` statistics during `fit(X, y)` and ignoring `X` at inference time.

```mermaid
flowchart LR
    A[X_train, y_train] --> B[Dummy.fit: ignore X, store y stats]
    B --> C[Dummy.predict / predict_proba on X_test]
    C --> D[evaluate_classification / evaluate_regression]
    D --> E[Baseline Floor: ROC-AUC=0.5, PR-AUC=prevalence, R2~0]
```

---

## 4. Interfaces & Abstractions
- Evaluation helpers: [`00-metrics-by-task.md`](./00-metrics-by-task.md) (`evaluate_classification`, `evaluate_regression`).
- Because `DummyClassifier` and `DummyRegressor` follow the scikit-learn estimator contract, they drop directly into `run_cv_evaluation` or any `Pipeline`.

---

## 5. Minimal Verified Example
> **Setup:** Evaluates `DummyClassifier(strategy="most_frequent")` and `DummyRegressor(strategy="mean")` using `evaluate_classification` and `evaluate_regression` from [`00-metrics-by-task.md`](./00-metrics-by-task.md).

```python
from sklearn.datasets import make_classification, make_regression
from sklearn.dummy import DummyClassifier, DummyRegressor
from sklearn.model_selection import train_test_split
from ml_toolkit.evaluate import evaluate_classification, evaluate_regression

Xc, yc = make_classification(n_samples=300, n_features=10, weights=[0.8, 0.2], random_state=42)
Xc_tr, Xc_te, yc_tr, yc_te = train_test_split(Xc, yc, test_size=0.2, stratify=yc, random_state=42)
d_clf = DummyClassifier(strategy="most_frequent").fit(Xc_tr, yc_tr)
print("DUMMY_CLF:", evaluate_classification(yc_te, d_clf.predict(Xc_te), d_clf.predict_proba(Xc_te)))

Xr, yr = make_regression(n_samples=200, n_features=5, noise=10.0, random_state=42)
Xr_tr, Xr_te, yr_tr, yr_te = train_test_split(Xr, yr, test_size=0.2, random_state=42)
d_reg = DummyRegressor(strategy="mean").fit(Xr_tr, yr_tr)
print("DUMMY_REG:", evaluate_regression(yr_te, d_reg.predict(Xr_te)))
```

**Observed Output (scratch-verified):**
```text
DUMMY_CLF: {'accuracy': 0.7833333333333333, 'precision_macro': 0.39166666666666666, 'recall_macro': 0.5, 'f1_macro': 0.4392523364485981, 'confusion_matrix': [[47, 0], [13, 0]], 'roc_auc': 0.5, 'pr_auc': 0.21666666666666667}
DUMMY_REG: {'rmse': 96.26180685819551, 'mae': 78.13220347618903, 'r2': -0.06821076717902796}
```

Notice how `pr_auc` is `0.2167` (`13 / 60`), matching the positive prevalence in `yc_te`, while `roc_auc` is `0.5`, and `DummyRegressor` yields `r2 = -0.068` (slightly negative because $\bar{y}_{\text{train}} \neq \bar{y}_{\text{test}}$).

---

## 6. Edge Cases & Pitfalls

| Pitfall / Mistake | Why It Happens | Symptom / Failure | Fix |
| :--- | :--- | :--- | :--- |
| Assuming PR-AUC random baseline is `0.50` | Confusing ROC-AUC (`0.50`) with PR-AUC (`prevalence`) | Thinking `pr_auc = 0.22` is worse than random on 5% positive data | Compare `pr_auc` against positive prevalence ($0.22 \gg 0.05$) |
| Using `DummyClassifier` on shuffled labels and still getting `ROC-AUC > 0.5` | Feature/target leakage or duplicate IDs across train and test | Sanity check passes when it shouldn't | Run a label-permutation sanity check to verify `ROC-AUC ~ 0.5` |
| Expecting `DummyRegressor` `r2 == 0.0` on test split | $R^2 = 0.0$ holds only when predicting $\bar{y}_{\text{test}}$, not $\bar{y}_{\text{train}}$ | Slightly negative `r2` (e.g., `-0.068`) on small test sets | Treat `r2 <= 0` as "no better than constant mean" |
| Comparing `DummyClassifier(most_frequent)` using accuracy alone | Majority class dominates accuracy | 99% dummy accuracy on 1% fraud data | Always compare on `f1_macro`, `roc_auc`, and `pr_auc` |

---

## 7. Best Practices
- Run `DummyClassifier(strategy="most_frequent")` (or `DummyRegressor(strategy="mean")` / `"median"`) as the very first row in every experiment table.
- Perform a **target-shuffling sanity check** on new pipelines: if a real model trained on randomly permuted `y_train` achieves `roc_auc > 0.55` on `y_test`, you have data leakage.
- In time series forecasting, also add a **persistence baseline** ($\hat{y}_t = y_{t-1}$), which is often much stronger than `DummyRegressor(strategy="mean")`.

---

## 8. When to Use & Comparison

| Baseline | Best For | Avoid When | Trade-Off |
| :--- | :--- | :--- | :--- |
| **`DummyClassifier(most_frequent)`** | Establishing accuracy / macro-F1 floor | Evaluating probability calibration | Zero recall on minority classes |
| **`DummyClassifier(prior)`** | Establishing log-loss / Brier score floor | Checking hard-label minority recall | Outputs calibrated marginal priors, not hard minority predictions |
| **`DummyRegressor(mean)`** | RMSE / $R^2$ baseline | Heavy-tailed targets where MAE is primary | Use `strategy="median"` when MAE is the primary metric |

---

## 9. Production Notes (Caching, Queues & Observability)
- **CI Gates:** Store the dummy baseline dictionary alongside your model registry metadata so automated deployment checks can assert `candidate_metric > baseline_metric + min_lift`.
- **Telemetry:** Track positive-class prevalence in production logs—if prevalence drifts, the PR-AUC baseline shifts with it, whereas the ROC-AUC baseline stays `0.50`.

---

## 10. Interview Questions

<details>
<summary>1. [Basic] What are the random-baseline values for ROC-AUC and PR-AUC?</summary>

- **Concise Answer:** A random or constant predictor always has an expected ROC-AUC of `0.50`, regardless of class balance. By contrast, its expected PR-AUC equals the positive-class prevalence $\frac{P}{P+N}$.
- **Go Deeper:** On a dataset with 1% positives, a `pr_auc` of `0.15` is 15x better than random, even though it looks small compared to `0.50`.
- **Common Trap:** Treating `0.50` as the random baseline for PR-AUC.
</details>

<details>
<summary>2. [Intermediate] Why can `DummyRegressor(strategy="mean")` produce a negative $R^2$ on the test set?</summary>

- **Concise Answer:** $R^2 = 1 - \frac{\sum (y_i - \hat{y}_i)^2}{\sum (y_i - \bar{y}_{\text{test}})^2}$ is zero only when $\hat{y}_i = \bar{y}_{\text{test}}$. Because `DummyRegressor` predicts $\bar{y}_{\text{train}}$, any sampling difference between $\bar{y}_{\text{train}}$ and $\bar{y}_{\text{test}}$ makes the numerator slightly larger than the denominator, yielding $R^2 < 0$.
- **Go Deeper:** Large negative $R^2$ on a dummy regressor signals distribution shift between train and test targets.
- **Common Trap:** Assuming $R^2$ is bounded below by `0`.
</details>

<details>
<summary>3. [Intermediate] How do you use a dummy/permutation check to detect data leakage?</summary>

- **Concise Answer:** Shuffle `y_train` randomly, fit your full pipeline, and evaluate on unshuffled `y_test`. A leak-free pipeline must drop to random-baseline performance (`roc_auc` near `0.50`, `r2` near or below `0.0`).
- **Go Deeper:** If the model still scores above chance, a feature correlates with `y_test` through an external leak (e.g., target-derived IDs or pre-split normalization).
- **Common Trap:** Shuffling both `y_train` and `y_test` together or forgetting to refit the preprocessor.
</details>

---

## 11. Practice Exercises

<details>
<summary>Exercise 1: Compute Expected Dummy Metrics by Hand</summary>

- **Task:** A binary test set has 950 negatives and 50 positives. What are the expected `accuracy`, `roc_auc`, and `pr_auc` of `DummyClassifier(strategy="most_frequent")`?
- **Solution:**
```text
- accuracy: 950 / 1000 = 0.95
- roc_auc: 0.50 (constant probability for all samples)
- pr_auc: 50 / 1000 = 0.05 (positive class prevalence)
```
</details>

---

## 12. Summary & Cheat Sheet
- Always run `DummyClassifier` / `DummyRegressor` before any real model.
- Random-baseline `roc_auc` = `0.50`; random-baseline `pr_auc` = positive prevalence.
- `DummyRegressor(mean)` targets RMSE/$R^2$; `DummyRegressor(median)` targets MAE.

---

## 13. Further Reading
- [scikit-learn Dummy Estimators](https://scikit-learn.org/stable/modules/model_evaluation.html#dummy-estimators)

---

**Navigation:** [Prev: Metrics by Task](./00-metrics-by-task.md) | [Module Index](./README.md) | [Next: Cross-Validation Recipes](./02-cross-validation-recipes.md)
