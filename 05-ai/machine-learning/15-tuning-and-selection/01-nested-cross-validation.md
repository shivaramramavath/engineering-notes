# Nested Cross-Validation (`nested_cv_score`)

> Separate hyperparameter selection (inner CV) from generalization error estimation (outer CV) so your reported score is not inflated by winner's-curse selection bias.

| Metadata | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [Grid, Random & Optuna Search](./00-grid-random-and-optuna-search.md), [Cross-Validation Recipes](../14-evaluation-toolkit/02-cross-validation-recipes.md) |
| **Time to Read** | 12 minutes |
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
- **Definition:** Nested cross-validation runs two nested loops: an **inner CV loop** that tunes hyperparameters on each outer training fold, and an **outer CV loop** that evaluates the tuned estimator on unseen outer test folds.
- **Problem Statement:** Reporting `GridSearchCV.best_score_` as your model's expected production accuracy is biased upward because the same validation folds were used both to pick the winning hyperparameter and to score it ("selection bias" / "winner's curse").
- **Real-World Relevance:** Critical on small-to-medium datasets ($N < 5{,}000$) where holding out a single fixed test set leaves too little data or produces noisy estimates, and when comparing two model families fairly (e.g., tuned SVM vs. tuned GBDT).

---

## 2. Core Concepts
- **Key Terms & Invariants:**

| Term | Role | Invariant |
| :--- | :--- | :--- |
| **Inner CV** | Model selection (picks best hyperparameters) | Sees only `outer_train` |
| **Outer CV** | Model evaluation (estimates generalization score) | Outer test fold is never seen by inner search |
| **Selection Bias** | $\mathbb{E}[\max_k \hat{s}_k] > \max_k \mathbb{E}[\hat{s}_k]$ | Grows with number of tuned configurations and small $N$ |

- **Mental Model:** Inner CV is a practice tournament to pick each region's champion; outer CV is the championship match against an opponent the champion has never faced.

---

## 3. How It Works Internally
1. Outer CV splits `(X, y)` into `outer_cv` folds (e.g., 3 or 5).
2. For each outer fold $i$:
   - `outer_train` is passed to `GridSearchCV(..., cv=inner_cv)`.
   - `GridSearchCV` runs `inner_cv` folds over `param_grid`, selects `best_params_`, and refits on all of `outer_train`.
   - `cross_val_score` evaluates that refitted estimator on `outer_test`.
3. `nested_cv_score` returns `(mean(outer_scores), std(outer_scores))`. Note: nested CV produces an **unbiased performance estimate** of the tuning procedure, not a single final model—to deploy, run a final `grid_tune` / `random_tune` on all available training data.

```mermaid
flowchart TD
    D["Full Dataset (X, y)"] --> O["Outer CV Split (k_outer folds)"]
    O --> OTrain["Outer Train Fold"]
    O --> OTest["Outer Test Fold (Held Out)"]
    OTrain --> Inner["Inner CV (GridSearchCV, k_inner folds)"]
    Inner --> Best["Best Params Refit on Outer Train"]
    Best --> Eval["Score on Outer Test Fold"]
    OTest --> Eval
    Eval --> Agg["Mean & Std Across Outer Folds"]
```

---

## 4. Interfaces & Abstractions
- Implemented in [`ml_toolkit/tune.py`](./00-grid-random-and-optuna-search.md#4-interfaces--abstractions) as `nested_cv_score(estimator, param_grid, X, y, *, inner_cv=3, outer_cv=3, scoring="accuracy") -> tuple[float, float]`.
- Because `GridSearchCV` implements the standard scikit-learn estimator interface (`fit`, `predict`, `score`), `cross_val_score(inner, X, y, cv=outer_cv, scoring=scoring)` orchestrates the outer loop cleanly.

---

## 5. Minimal Verified Example
> **Setup:** Uses `get_model` from `ml_toolkit/model_zoo.py` and `nested_cv_score` from `ml_toolkit/tune.py`.

```python
# scratch_nested_cv_demo.py
from sklearn.datasets import make_classification
from ml_toolkit.model_zoo import get_model
from ml_toolkit.tune import nested_cv_score

X, y = make_classification(n_samples=300, n_features=10, n_informative=6, random_state=42)
ncv_mean, ncv_std = nested_cv_score(
    get_model("logistic_regression"),
    {"C": [0.01, 0.1, 1.0, 10.0]},
    X,
    y,
    inner_cv=3,
    outer_cv=3,
    scoring="roc_auc",
)
print("nested_cv_score:", round(ncv_mean, 4), round(ncv_std, 4))
```

**Observed Output (scratch-verified):**
```text
nested_cv_score: 0.9097 0.0166
```
*(Notice that on the same dataset in `00-grid-random-and-optuna-search.md`, non-nested `grid_tune.best_score_` reported `0.9233`, illustrating the ~1.4 percentage-point optimistic bias of non-nested tuning.)*

---

## 6. Edge Cases & Pitfalls

| Pitfall / Mistake | Why It Happens | Symptom / Failure | Fix |
| :--- | :--- | :--- | :--- |
| **Compute explosion** | Total fits = `outer_cv` $\times$ `inner_cv` $\times$ `len(grid)` | 5 $\times$ 5 $\times$ 100 = 2,500 fits | Keep `inner_cv=3`, `outer_cv=3..5`, or use `RandomizedSearchCV` inside |
| **Assuming nested CV returns a deployable model** | Outer folds each pick potentially different `best_params_` | Confusion over which model to serialize | Use nested CV for evaluation/comparison, then run one `grid_tune` on full train data for deployment |
| **Nested parallelism deadlock/thrashing** | Setting `n_jobs=-1` on both outer `cross_val_score` and inner `GridSearchCV` | CPU oversubscription and memory spikes | Set `n_jobs=1` on inner search and parallelize only the outer loop (or vice versa) |
| **Ignoring group/time structure** | Passing integer `cv=3` on grouped or temporal data | Leakage across outer or inner folds | Pass `GroupKFold` / `TimeSeriesSplit` objects to `cv=` |

---

## 7. Best Practices
- Use `nested_cv_score` whenever comparing two different model families that each require hyperparameter tuning (e.g., `SVC` vs. `HistGradientBoostingClassifier`).
- Inspect the `best_params_` chosen across outer folds (via `cross_validate(..., return_estimator=True)`) to check whether hyperparameter selection is stable or jumping wildly.
- For large datasets ($N > 50{,}000$), a single stratified train/val/test split is usually sufficient and far cheaper than nested CV.

---

## 8. When to Use & Comparison

| Option | Best For | Avoid When | Trade-Off |
| :--- | :--- | :--- | :--- |
| **Nested CV (`nested_cv_score`)** | Small/medium datasets ($N < 10{,}000$); fair comparison of tuned model families | Very large datasets or slow deep-learning models | Unbiased generalization estimate, $O(k_{\text{outer}} \cdot k_{\text{inner}} \cdot |\text{grid}|)$ cost |
| **Non-Nested CV + Holdout Test** | Large datasets where a 15–20% test set has low variance | Tiny datasets where a single test split is noisy | $k_{\text{outer}}\times$ faster; requires strict discipline never to re-tune after seeing test score |
| **Non-Nested CV Only** | Quick exploratory baselines | Reporting final benchmark numbers | Fast, but `best_score_` is optimistically biased |

---

## 9. Production Notes (Caching, Queues & Observability)
- **Caching:** Memoize outer-fold inner searches in Redis/disk (`joblib.Memory`) when comparing multiple scoring metrics on the same CV splits.
- **Background Work:** Dispatch each outer fold as an independent job on a Redis-backed worker queue; aggregate `(mean, std)` once all `outer_cv` jobs complete.
- **Telemetry:** Track both `outer_score_mean` and `outer_score_std`—high outer std signals unstable hyperparameter selection or insufficient data.

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Why is `GridSearchCV.best_score_` optimistically biased?</summary>

- **Concise Answer:** Selecting the maximum over many candidate configurations evaluated on the same CV folds exploits random noise in those folds. Because the winning score is a maximum of noisy estimates, its expectation exceeds the true generalization performance.
- **Go Deeper:** The bias increases with the number of hyperparameters tried and decreases as sample size $N$ grows.
- **Common Trap:** Thinking that because `GridSearchCV` already uses K-fold CV, its `best_score_` is immune to overfitting.
</details>

<details>
<summary>2. [Intermediate] Which model does nested CV output for production deployment?</summary>

- **Concise Answer:** Nested CV outputs an unbiased performance estimate (mean and std across outer folds), not a single production model, because each outer fold may select different hyperparameters. To deploy, run the same inner tuning procedure once on the full training dataset.
- **Go Deeper:** If outer folds pick wildly different hyperparameters, that indicates high variance in model selection and suggests simplifying the search grid or increasing regularization.
- **Common Trap:** Arbitrarily picking one of the outer fold estimators—that throws away $1/k_{\text{outer}}$ of the training data.
</details>

<details>
<summary>3. [Advanced] When is nested CV unnecessary?</summary>

- **Concise Answer:** When you have a large, representative held-out test set that is touched strictly once after all tuning is finished, or when dataset size makes $k_{\text{outer}} \times k_{\text{inner}}$ fits computationally prohibitive.
- **Go Deeper:** On 1M+ rows, a 3-way split (train / val / test) gives tight confidence intervals on the test set without needing nested folds.
- **Common Trap:** Re-using the "held-out" test set multiple times to adjust hyperparameters—once you do that, it becomes a validation set and you are back to needing nested CV or a fresh test set.
</details>

---

## 11. Practice Exercises

<details>
<summary>Exercise 1: Measure Selection Bias Empirically</summary>

- **Task:** On `make_classification(n_samples=150, n_features=20, random_state=42)`, compare `grid_tune(...).best_score_` against `nested_cv_score(...)` for `SVC` over `C=[0.1, 1.0, 10.0, 100.0]` and `gamma=[0.01, 0.1, 1.0]`.
- **Solution:**
```python
from sklearn.datasets import make_classification
from ml_toolkit.model_zoo import get_model
from ml_toolkit.tune import grid_tune, nested_cv_score

X, y = make_classification(n_samples=150, n_features=20, random_state=42)
grid = {"C": [0.1, 1.0, 10.0, 100.0], "gamma": [0.01, 0.1, 1.0]}
gs = grid_tune(get_model("svc"), grid, X, y, cv=3, scoring="accuracy")
ncv_mean, ncv_std = nested_cv_score(get_model("svc"), grid, X, y, inner_cv=3, outer_cv=3, scoring="accuracy")
print(f"Non-nested: {gs.best_score_:.4f} | Nested: {ncv_mean:.4f} +/- {ncv_std:.4f}")
```
</details>

---

## 12. Summary & Cheat Sheet
- `nested_cv_score` wraps `GridSearchCV` (inner) inside `cross_val_score` (outer) to eliminate hyperparameter selection bias.
- Use nested CV when comparing tuned model families or working with small/medium datasets.
- Never deploy an outer-fold model directly; re-run the tuning recipe on the full training set after estimating performance.

---

## 13. Further Reading
- [scikit-learn Nested vs Non-Nested Cross-Validation](https://scikit-learn.org/stable/auto_examples/model_selection/plot_nested_cross_validation_iris.html)
- Cawley & Talbot (2010), *On Over-fitting in Model Selection and Subsequent Selection Bias in Performance Evaluation* (JMLR)

---

**Navigation:** [Prev: Grid, Random & Optuna Search](./00-grid-random-and-optuna-search.md) | [Module Index](./README.md) | [Next: Early Stopping](./02-early-stopping.md)
