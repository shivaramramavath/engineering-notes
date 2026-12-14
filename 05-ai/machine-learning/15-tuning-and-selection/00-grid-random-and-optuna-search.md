# Grid Search, Random Search, and Optuna TPE

> Systematically explore hyperparameter spaces using `ml_toolkit/tune.py` (`grid_tune`, `random_tune`) for small/medium grids and Tree-structured Parzen Estimators (Optuna) for high-dimensional conditional search spaces.

| Metadata | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [Module 03: Model Registry](../03-model-registry/README.md), [Cross-Validation Recipes](../14-evaluation-toolkit/02-cross-validation-recipes.md) |
| **Time to Read** | 15 minutes |
| **Status** | Complete (`ml_toolkit/tune.py` scratch-verified; Optuna 5.1.0 marked unverified — not installed in local scratch env) |
| **Version Baseline** | Python 3.14.0, scikit-learn 1.9.1, Optuna 5.1.0 (upstream) |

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
- **Definition:** Hyperparameter tuning searches over configuration values not learned from training gradients or split criteria (e.g., regularization strength `C`, `learning_rate`, `max_depth`) by evaluating candidate configurations on cross-validation folds.
- **Problem Statement:** Manual trial-and-error tuning is unrepeatable, misses interactions between parameters (such as `learning_rate` and `n_estimators`), and scales poorly beyond 2–3 knobs.
- **Real-World Relevance:** Production tabular pipelines rely on automated search wrapped around a `sklearn.pipeline.Pipeline` so preprocessing statistics (imputers, scalers, encoders) are refit cleanly inside every CV fold.

---

## 2. Core Concepts
- **Key Terms & Invariants:**

| Term | Meaning | Key Invariant |
| :--- | :--- | :--- |
| **Parameter Grid** | Cartesian product of discrete candidate lists | Cost grows exponentially: $\prod_i |P_i|$ |
| **Random Search** | Independent draws from distributions or lists (`n_iter` budget) | Covers continuous/log-scale ranges more efficiently than grids when only a few knobs matter |
| **TPE (Optuna)** | Sequential Bayesian optimization modeling $P(x \mid y < y^*)$ vs $P(x \mid y \ge y^*)$ | Adapts future trials toward promising regions; supports conditional branches and pruning |
| **Pipeline Prefixing** | Addressing estimator params inside a `Pipeline` via `<step>__<param>` | Required whenever preprocessing + model are tuned jointly |

- **Mental Model:** Grid search walks every intersection on a city map; random search drops `n_iter` darts uniformly across the map (hitting more distinct values along every axis); Optuna TPE reads the scores of past darts and concentrates new darts in the neighborhoods that scored highest.

---

## 3. How It Works Internally
1. **Grid Search (`GridSearchCV`):** Enumerates all combinations in `param_grid`, clones the estimator for each `(candidate, fold)` pair, fits on `train_fold`, scores on `val_fold`, averages scores across folds, and refits the best configuration on the full `X, y` (`refit=True` by default).
2. **Random Search (`RandomizedSearchCV`):** Samples `n_iter` candidates from `param_distributions` using `random_state=seed` (without replacement for finite lists, with replacement for `scipy.stats` distributions).
3. **Optuna TPE (`TPESampler`):** Splits completed trials into top quantile ("good", $l(x)$) and remaining ("bad", $g(x)$) using a threshold $y^*$, fits kernel density estimators to each, and picks the next candidate maximizing Expected Improvement proportional to $l(x) / g(x)$.

```mermaid
flowchart LR
    A["Search Space + CV Splitter"] --> B{"Search Strategy"}
    B -->|Exhaustive| C["GridSearchCV (grid_tune)"]
    B -->|Fixed Budget| D["RandomizedSearchCV (random_tune)"]
    B -->|Sequential Adaptive| E["Optuna TPE"]
    C --> F["Best Params + Refit Estimator"]
    D --> F
    E --> F
```

---

## 4. Interfaces & Abstractions
- Canonical tuning helpers live in `ml_toolkit/tune.py` (paired with [`ml_toolkit/model_zoo.py`](../03-model-registry/00-the-model-zoo-registry-and-defaults.md) and [`ml_toolkit/splits.py`](../14-evaluation-toolkit/02-cross-validation-recipes.md)).

```python
# ml_toolkit/tune.py
from __future__ import annotations

from typing import Any

import numpy as np
from sklearn.model_selection import GridSearchCV, RandomizedSearchCV, cross_val_score


def grid_tune(
    estimator: Any,
    param_grid: dict[str, list[Any]],
    X: Any,
    y: Any,
    *,
    cv: Any = 3,
    scoring: str | None = None,
) -> GridSearchCV:
    search = GridSearchCV(estimator, param_grid=param_grid, cv=cv, scoring=scoring, n_jobs=1)
    search.fit(X, y)
    return search


def random_tune(
    estimator: Any,
    param_distributions: dict[str, list[Any]],
    X: Any,
    y: Any,
    *,
    n_iter: int = 5,
    cv: Any = 3,
    seed: int = 42,
) -> RandomizedSearchCV:
    search = RandomizedSearchCV(
        estimator,
        param_distributions=param_distributions,
        n_iter=n_iter,
        cv=cv,
        random_state=seed,
        n_jobs=1,
    )
    search.fit(X, y)
    return search


def nested_cv_score(
    estimator: Any,
    param_grid: dict[str, list[Any]],
    X: Any,
    y: Any,
    *,
    inner_cv: int = 3,
    outer_cv: int = 3,
    scoring: str = "accuracy",
) -> tuple[float, float]:
    inner = GridSearchCV(estimator, param_grid=param_grid, cv=inner_cv, scoring=scoring)
    scores = cross_val_score(inner, X, y, cv=outer_cv, scoring=scoring)
    return float(np.mean(scores)), float(np.std(scores))
```

### Optuna 5.1.0 TPE Pattern (Unverified in Local Scratch Env)
> **Note:** `optuna` is not installed in the local scratch environment (`unverified (optuna not installed in local scratch env)`). The pattern below follows the official Optuna 5.1.0 API.

```python
# Optuna 5.1.0 TPE overview — unverified (optuna not installed in local scratch env)
import optuna
from sklearn.model_selection import cross_val_score


def run_optuna_study(X, y, n_trials: int = 30) -> optuna.Study:
    def objective(trial: optuna.Trial) -> float:
        c_val = trial.suggest_float("C", 1e-3, 100.0, log=True)
        est = get_model("logistic_regression", C=c_val)
        return float(cross_val_score(est, X, y, cv=5, scoring="roc_auc").mean())

    sampler = optuna.samplers.TPESampler(seed=42)
    study = optuna.create_study(direction="maximize", sampler=sampler)
    study.optimize(objective, n_trials=n_trials)
    return study
```

---

## 5. Minimal Verified Example
> **Setup:** Uses `get_model` from `ml_toolkit/model_zoo.py` and `grid_tune` / `random_tune` from `ml_toolkit/tune.py`.

```python
# scratch_tune_demo.py
from sklearn.datasets import make_classification
from sklearn.model_selection import train_test_split
from ml_toolkit.model_zoo import get_model
from ml_toolkit.tune import grid_tune, random_tune

X, y = make_classification(n_samples=300, n_features=10, n_informative=6, random_state=42)
X_tr, X_val, y_tr, y_val = train_test_split(X, y, test_size=0.2, stratify=y, random_state=42)

gs = grid_tune(get_model("logistic_regression"), {"C": [0.01, 0.1, 1.0, 10.0]}, X_tr, y_tr, cv=3, scoring="roc_auc")
print("grid_tune:", gs.best_params_, round(float(gs.best_score_), 4))

rs = random_tune(get_model("logistic_regression"), {"C": [0.01, 0.05, 0.1, 0.5, 1.0, 5.0, 10.0]}, X_tr, y_tr, n_iter=4, cv=3, seed=42)
print("random_tune:", rs.best_params_, round(float(rs.best_score_), 4))
```

**Observed Output (scratch-verified):**
```text
grid_tune: {'C': 10.0} 0.9233
random_tune: {'C': 5.0} 0.8625
```

---

## 6. Edge Cases & Pitfalls

| Pitfall / Mistake | Why It Happens | Symptom / Failure | Fix |
| :--- | :--- | :--- | :--- |
| **Tuning outside a `Pipeline`** | Scaling/imputing `X` before calling `grid_tune` | Data leakage from val folds into train folds; inflated CV score | Wrap preprocessor + estimator in `Pipeline` and tune `model__C` |
| **Linear spacing for scale params** | Passing `[0.1, 1.0, 2.0, ..., 10.0]` for `C` or `learning_rate` | Wastes trials on `[1..10]` while starving `[1e-4..1e-1]` | Use log-spaced grids `[1e-3, 1e-2, 1e-1, 1, 10]` or `log=True` in Optuna |
| **Unbounded grid explosion** | 5 params $\times$ 5 values $\times$ 5 folds = 15,625 fits | Runaway compute cost and memory pressure | Start with `random_tune` (`n_iter=20..50`) or Optuna TPE |
| **Using `best_score_` as final accuracy** | `best_score_` is the max over $K$ candidates on the same CV folds | Optimistic selection bias | Evaluate on held-out test set or use `nested_cv_score` |

---

## 7. Best Practices
- **Log-scale first, refine second:** Use `random_tune` or Optuna `log=True` over wide orders of magnitude, then run a tight `grid_tune` around the winning region.
- **Keep `n_jobs=1` inside nested parallelism:** Avoid oversubscribing CPU cores when the estimator (e.g., `XGBClassifier`, `RandomForestClassifier`) already parallelizes threads internally.
- **Pin `seed`:** Always pass `seed=42` (or `ProjectConfig.seed`) to `random_tune` and `TPESampler(seed=...)` for reproducible candidate sequences.
- **Match CV splitter to data:** Pass a `StratifiedKFold`, `GroupKFold`, or `TimeSeriesSplit` object from `get_cv_splitter` into `cv=` rather than relying on an integer when groups or time order exist.

---

## 8. When to Use & Comparison

| Option | Best For | Avoid When | Trade-Off |
| :--- | :--- | :--- | :--- |
| **`grid_tune` (`GridSearchCV`)** | 1–2 hyperparameters with 3–5 discrete values each | > 3 hyperparameters or continuous ranges | Exhaustive and deterministic, but exponential cost |
| **`random_tune` (`RandomizedSearchCV`)** | 3–6 hyperparameters, mixed scales, fixed compute budget | Exact exhaustive comparison of a tiny discrete set | Embarrassingly parallel; misses narrow optima if `n_iter` is too small |
| **Optuna TPE (`TPESampler`)** | Conditional spaces (e.g., choosing kernel or booster type), > 20 trials | < 10 trials (startup overhead offers little gain over random) | Sample-efficient and supports pruning, but sequential by default |

---

## 9. Production Notes (Caching, Queues & Observability)
- **Caching:** Cache expensive CV fold evaluations keyed by `(dataset_hash, pipeline_config_hash, cv_seed)` in Redis or an artifact store so crashed tuning jobs resume without recomputing completed trials.
- **Background Work:** Dispatch long-running Optuna studies to worker queues (e.g., Redis-backed Celery/RQ workers sharing an RDB/PostgreSQL Optuna storage backend) so API/notebook processes stay responsive.
- **Telemetry:** Log trial duration, memory peak, `best_params_`, and CV fold variance per study so regressions in search stability are caught early.

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Why does random search often beat grid search for the same trial budget?</summary>

- **Concise Answer:** When only a subset of hyperparameters strongly affects performance, a grid wastes budget testing identical values of the important parameter across combinations of unimportant ones. Random search evaluates `n_iter` distinct values along every axis simultaneously.
- **Go Deeper:** Bergstra & Bengio (2012) showed that if a function has low effective dimensionality (say 1–2 sensitive parameters out of 4), a $3 \times 3 \times 3 \times 3$ grid (81 trials) tests only 3 unique values per axis, whereas 81 random trials test 81 unique values per axis.
- **Common Trap:** Assuming random search is always better even for a tiny 1D or 2D discrete grid where exhaustive coverage is cheap.
</details>

<details>
<summary>2. [Intermediate] How does Optuna's TPE sampler differ from Gaussian Process Bayesian Optimization?</summary>

- **Concise Answer:** Gaussian Processes model $P(y \mid x)$ directly, which scales as $O(N^3)$ with the number of trials and struggles with categorical/conditional parameters. TPE models $P(x \mid y < y^*)$ and $P(x \mid y \ge y^*)$ using kernel density estimators, scaling linearly in trials and natively handling conditional search trees.
- **Go Deeper:** At each step, TPE maximizes $l(x)/g(x)$, which is equivalent to maximizing Expected Improvement under the quantile split $\gamma = P(y < y^*)$.
- **Common Trap:** Using TPE with fewer than ~10 trials—TPE defaults to random sampling for the first `n_startup_trials` (default 10) before fitting its density estimators.
</details>

<details>
<summary>3. [Advanced] Why should you pass a `Pipeline` rather than a bare estimator into `grid_tune`?</summary>

- **Concise Answer:** If scaling, imputation, or feature selection is run before `grid_tune`, statistics from validation folds leak into training folds during CV. Wrapping preprocessing and the estimator in a `Pipeline` ensures each CV fold fits transformers strictly on its training split.
- **Go Deeper:** Parameters of pipeline steps are addressed with double underscores (`preprocessor__num__imputer__strategy`, `model__C`), allowing joint tuning of preprocessing and model hyperparameters.
- **Common Trap:** Calling `fit_transform` on the full training matrix once and then tuning—this silently inflates CV scores, especially with target encoding or high-dimensional feature selection.
</details>

---

## 11. Practice Exercises

<details>
<summary>Exercise 1: Tune a Pipeline with `random_tune`</summary>

- **Task:** Build a `Pipeline` combining `build_preprocessor("numeric_scaled", roles)` and `get_model("ridge")`, then tune `model__alpha` over `[0.01, 0.1, 1.0, 10.0, 100.0]` using `random_tune(..., n_iter=3, seed=42)`.
- **Solution:**
```python
from ml_toolkit.pipeline import build_training_pipeline
from ml_toolkit.tune import random_tune

pipe = build_training_pipeline(build_preprocessor("numeric_scaled", roles), "ridge")
search = random_tune(pipe, {"model__alpha": [0.01, 0.1, 1.0, 10.0, 100.0]}, X_train, y_train, n_iter=3, seed=42)
best_pipe = search.best_estimator_
```
</details>

---

## 12. Summary & Cheat Sheet
- Use `grid_tune` for small (1–2 param) discrete grids; use `random_tune` for 3+ params or wide log-scale ranges.
- Use Optuna `TPESampler` for conditional spaces, pruning, or large budgets (> 20 trials).
- Always wrap preprocessing inside a `Pipeline` before tuning so CV folds never leak.
- Never report `search.best_score_` as your unbiased generalization metric—use a held-out test set or [`nested_cv_score`](./01-nested-cross-validation.md).

---

## 13. Further Reading
- [scikit-learn Tuning Hyperparameters Guide](https://scikit-learn.org/stable/modules/grid_search.html)
- [Optuna 5.1.0 Documentation](https://optuna.readthedocs.io/en/stable/)
- Bergstra & Bengio (2012), *Random Search for Hyper-Parameter Optimization* (JMLR)

---

**Navigation:** [Prev: Module Index](./README.md) | [Module Index](./README.md) | [Next: Nested Cross-Validation](./01-nested-cross-validation.md)
