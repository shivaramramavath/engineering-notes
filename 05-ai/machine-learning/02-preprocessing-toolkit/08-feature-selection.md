# 08 — Feature Selection

> Prune noisy, redundant, or leaking features using Filter, Wrapper, and Embedded selectors—strictly inside cross-validation to avoid selection bias.

| Metadata | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [07 — Feature Engineering](./07-feature-engineering.md) |
| **Time to Read** | 13 minutes |
| **Status** | Complete |
| **Version Baseline** | Python `3.14.0`, scikit-learn `1.9.1` |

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
- **Definition:** Feature selection identifies and retains the subset of input features that maximizes predictive signal while removing redundant, constant, or noisy columns.
- **Problem Statement:** Irrelevant features degrade distance-based models (curse of dimensionality in k-NN, K-Means), inflate variance in linear models, and increase training/inference latency and maintenance cost.
- **Real-World Relevance:** Fewer features mean faster inference, lower feature-store costs, simpler drift monitoring, and better interpretability.

---

## 2. Core Concepts
- **Key Terms & Invariants:**
  - **Filter Methods:** Score each feature independently of the downstream model (`VarianceThreshold`, `SelectKBest` with `f_classif`, `mutual_info_classif`, or correlation filtering). Fast, $O(d)$, but miss feature interactions.
  - **Wrapper Methods:** Search over feature subsets by repeatedly fitting a model (`RFE`, `RFECV`, `SequentialFeatureSelector`). Accurate, captures interactions, but $O(d^2)$ expensive.
  - **Embedded Methods:** Selection happens as part of model training (`Lasso` / L1 penalty driving weights to 0, or `SelectFromModel` using tree-based importances).
  - **Permutation Importance:** Measures drop in validation score when a single feature is shuffled (`compute_permutation_importance` in `ml_toolkit/explain.py`)—unbiased compared to impurity importance.

---

## 3. How It Works Internally
**Golden Rule:** Any supervised feature selector (`SelectKBest`, `RFE`, `SelectFromModel`) uses `y` during `.fit()`, so it **must** be placed inside the `Pipeline` / CV loop. Running `SelectKBest` on the full dataset before CV leaks test labels into feature choice!

```mermaid
flowchart LR
    A[Train Fold X, y] --> B[Preprocessor]
    B --> C[Feature Selector fit on Train Fold]
    C --> D[Estimator fit on Selected Features]
    E[Val Fold X] --> B
    B --> C
    C --> D
```

---

## 4. Interfaces & Abstractions
- `sklearn.feature_selection` (`VarianceThreshold`, `SelectKBest`, `RFE`, `SelectFromModel`) implements `.fit(X, y)` / `.transform(X)`, so any selector plugs directly into `sklearn.pipeline.Pipeline` between `build_preprocessor(...)` and the final estimator.
- Post-fit permutation importance is provided in `ml_toolkit/explain.py` (`compute_permutation_importance`).

---

## 5. Minimal Verified Example
> **Setup:** Demonstrates placing `SelectKBest` inside a `Pipeline` with `get_model("logistic_regression")` from `ml_toolkit`.

```python
from sklearn.feature_selection import SelectKBest, f_classif
from sklearn.pipeline import Pipeline
from ml_toolkit import get_model

pipe = Pipeline([("select", SelectKBest(f_classif, k=3)), ("clf", get_model("logistic_regression"))])
```

**Observed Output (verified API):**
```text
Pipeline([('select', SelectKBest(k=3)), ('clf', LogisticRegression(max_iter=1000, random_state=42))])
```

---

## 6. Edge Cases & Pitfalls

| Pitfall / Mistake | Why It Happens | Symptom / Failure | Fix |
| :--- | :--- | :--- | :--- |
| Running `SelectKBest(k=10)` before `cross_val_score` | Feature selection sees validation fold `y` | Artificially inflated CV score (selection bias) | Put `SelectKBest` inside `Pipeline` |
| Using `f_classif` / Pearson correlation for non-linear features | Measures only linear correlation | Drops strong non-linear features (e.g., $y = x^2$) | Use `mutual_info_classif` / `mutual_info_regression` or tree importance |
| Relying on `RandomForest.feature_importances_` (MDI) | Impurity-based importance is biased toward high-cardinality / continuous features | Noisy continuous IDs rank above true binary predictors | Use `compute_permutation_importance` on validation data |
| Dropping correlated features blindly before Lasso/Ridge | Removing one of two collinear features arbitrarily | May drop the cleaner/more reliable production sensor | Use Ridge (spreads weight) or domain knowledge |

---

## 7. Best Practices
- Always drop zero-variance columns first (`VarianceThreshold(0.0)`).
- Place supervised selectors (`SelectKBest`, `SelectFromModel`, `RFE`) **inside** `Pipeline` so CV scores remain honest.
- Validate any aggressive feature pruning against a baseline with all features—modern regularized models (`Ridge`, `XGBoost`, `LightGBM`) already handle moderate noise well.

---

## 8. When to Use & Comparison

| Method | Speed | Captures Interactions? | Best For |
| :--- | :--- | :--- | :--- |
| **`VarianceThreshold` / Filter (`SelectKBest`)** | Very fast | No (univariate) | High-dim text/genomics pruning ($d > 1,000$) |
| **Wrapper (`RFECV`, `SequentialFeatureSelector`)** | Slow | Yes | Small feature sets ($d < 50$) where minimal feature count matters |
| **Embedded (`Lasso` L1, `SelectFromModel`)** | Fast | Yes (if tree/L1) | Tabular pipelines balancing speed and multivariate selection |

---

## 9. Production Notes (Caching, Queues & Observability)
- **Caching:** Once a stable feature subset is validated across CV, freeze the reduced `ColumnRoles` in `ProjectConfig` so production pipelines don't even fetch unused columns from the feature store.
- **Background Work:** Run `RFECV` or `SequentialFeatureSelector` in async offline experimentation jobs—never in latency-sensitive paths.
- **Telemetry:** Track `selector.get_support()` across retraining runs; sudden churn in selected features indicates data drift.

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Why is running SelectKBest on the full dataset before cross-validation a form of data leakage?</summary>

- **Concise Answer:** Because `SelectKBest` uses the target `y` to score features. If it sees validation/test labels before splitting, it selects features that happened to correlate with noise in the test fold, making CV scores optimistically biased.
- **Go Deeper:** Hastie, Tibshirani & Friedman (*Elements of Statistical Learning*) show a classic example where pure random noise features yield near-zero CV error if `SelectKBest` is run before CV. Putting the selector inside `Pipeline` fixes it completely.
- **Common Trap:** Thinking "unsupervised" vs "supervised" doesn't matter—*supervised* selection (`f_classif`, `mutual_info`, `RFE`) must always happen inside each training fold.
</details>

<details>
<summary>2. [Intermediate] Why can impurity-based tree importance (MDI) mislead feature selection compared to permutation importance?</summary>

- **Concise Answer:** Mean Decrease in Impurity (MDI) is computed on the *training* set and systematically favors continuous or high-cardinality features because they offer more candidate split points to overfit noise. Permutation importance measures actual metric drop on a held-out *validation* set.
- **Go Deeper:** Even permutation importance can underestimate two **highly correlated** features (shuffling one lets the model lean on its twin), so correlated features should be evaluated together or pruned first.
- **Common Trap:** Dropping a feature because its MDI is low without checking permutation importance or collinearity.
</details>

---

## 11. Practice Exercises

<details>
<summary>Exercise 1: Fix a leaky feature selection workflow</summary>

- **Task:** Spot the bug in:
```python
X_sel = SelectKBest(f_classif, k=5).fit_transform(X, y)
run_cv_evaluation(get_model("ridge"), X_sel, y)
```
- **Solution:**
```python
# Fix: put SelectKBest inside Pipeline so each CV fold fits SelectKBest only on its training split
from sklearn.feature_selection import SelectKBest, f_regression
from sklearn.pipeline import Pipeline
pipe = Pipeline([("sel", SelectKBest(f_regression, k=5)), ("model", get_model("ridge"))])
run_cv_evaluation(pipe, X, y)
```
</details>

---

## 12. Summary & Cheat Sheet
- Filter (`VarianceThreshold`, `SelectKBest`) = fast univariate pruning.
- Wrapper (`RFE`, `SequentialFeatureSelector`) = accurate, expensive subset search.
- Embedded (L1/Lasso, `SelectFromModel`) = selection built into training.
- Always fit supervised selectors **inside** `Pipeline` / CV.

---

## 13. Further Reading
- [scikit-learn Feature Selection Guide](https://scikit-learn.org/stable/modules/feature_selection.html)

---

**Navigation:** [Prev: 07 — Feature Engineering](./07-feature-engineering.md) | [Module Index](./README.md) | [Next: 09 — Imbalanced Data](./09-imbalanced-data.md)
