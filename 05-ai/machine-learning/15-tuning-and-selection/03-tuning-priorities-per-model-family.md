# Tuning Priorities per Model Family

> Focus your tuning budget on the 2–3 highest-leverage hyperparameters for Linear models, SVMs, Decision Trees, Random Forests, GBDTs, and MLPs instead of searching dozens of low-impact defaults.

| Metadata | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [Grid, Random & Optuna Search](./00-grid-random-and-optuna-search.md), [Module 03: Model Registry](../03-model-registry/README.md) |
| **Time to Read** | 12 minutes |
| **Status** | Complete (defaults verified against `E:\Learning\ML-scratch\registry_params.json`) |
| **Version Baseline** | Python 3.14.0, scikit-learn 1.9.1, XGBoost 3.4.1, LightGBM 4.7.0 |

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
- **Definition:** A model family's **tuning priority** ranks its hyperparameters by their impact on bias, variance, and generalization error.
- **Problem Statement:** Searching 8–12 parameters simultaneously causes combinatorial explosion and wastes trials on parameters that barely move the validation metric (e.g., `tol`, `splitter`, or `leaf_size`).
- **Real-World Relevance:** Experienced ML engineers achieve 95% of possible tuning gains in the first 15–30 trials by tuning only the top 2–3 structural/regularization knobs per family.

---

## 2. Core Concepts
- **Key Priority Table (Defaults Verified in `registry_params.json`):**

| Model Family | Tune First (Top 2–3) | Verified Default | Search Range | Primary Effect |
| :--- | :--- | :--- | :--- | :--- |
| **Linear (`Ridge`, `Lasso`, `ElasticNet`, `LogisticRegression`)** | `alpha` (Ridge/Lasso) or `C` (LogReg)<br>`l1_ratio` (ElasticNet)<br>`class_weight` (imbalanced LogReg) | `alpha=1.0`, `C=1.0`, `l1_ratio=0.5`, `class_weight=None` | `alpha` / `C`: `[1e-3..1e3]` (log)<br>`l1_ratio`: `[0.1, 0.5, 0.9]` | Controls L1/L2 regularization strength & sparsity |
| **SVM (`SVC`, `SVR`)** | `C`<br>`gamma` (for `kernel='rbf'`)<br>`kernel` | `C=1.0`, `gamma='scale'`, `kernel='rbf'` | `C`: `[0.1..100]` (log)<br>`gamma`: `[1e-3..1.0]` (log) | Margin softness vs. RBF locality (must scale features!) |
| **Decision Tree (`DecisionTree*`)** | `max_depth`<br>`min_samples_leaf`<br>`ccp_alpha` | `max_depth=None`, `min_samples_leaf=1`, `ccp_alpha=0.0` | `max_depth`: `[3..15]`<br>`min_samples_leaf`: `[1, 5, 20, 50]` | Caps tree depth/leaf size to prevent pure-leaf overfitting |
| **Random Forest (`RandomForest*`)** | `n_estimators`<br>`max_features`<br>`min_samples_leaf` / `max_depth` | `n_estimators=100`, `max_features='sqrt'` (clf) / `1.0` (reg), `min_samples_leaf=1` | `n_estimators`: `[100..500]`<br>`max_features`: `['sqrt', 0.3, 0.5, 1.0]` | Reduces variance; `max_features` decorrelates trees |
| **GBDT (`HistGradientBoosting*`, `XGB*`, `LGBM*`)** | `learning_rate` + `n_estimators`/`max_iter` (with early stopping)<br>`max_leaf_nodes` / `num_leaves` / `max_depth`<br>`min_samples_leaf` / `min_child_samples` + `reg_lambda` / `l2_regularization` | HGB: `learning_rate=0.1`, `max_leaf_nodes=31`, `min_samples_leaf=20`<br>LGBM: `learning_rate=0.1`, `num_leaves=31`, `min_child_samples=20` | `learning_rate`: `[0.02..0.15]`<br>`num_leaves`: `[15, 31, 63, 127]`<br>`min_samples_leaf`: `[10, 20, 50, 100]` | Balances step size vs. tree complexity and leaf regularization |
| **MLP (`MLPClassifier`)** | `hidden_layer_sizes`<br>`alpha` (L2)<br>`learning_rate_init` | `hidden_layer_sizes=(100,)`, `alpha=0.0001`, `learning_rate_init=0.001` | `hidden_layer_sizes`: `[(64,), (128, 64)]`<br>`alpha`: `[1e-4..1e-1]` (log)<br>`learning_rate_init`: `[1e-4..1e-2]` | Controls capacity, weight decay, and Adam step size (requires scaling!) |

---

## 3. How It Works Internally
1. **Capacity vs. Regularization Trade-off:** Every family has one primary **capacity** knob (e.g., `max_depth`, `num_leaves`, `hidden_layer_sizes`, `gamma`) and one primary **regularization** knob (e.g., `alpha`, `C`, `min_samples_leaf`, `l2_regularization`).
2. **Coupled Pairs:** In GBDT, `learning_rate` and `n_estimators` are inversely coupled—halving `learning_rate` roughly doubles the optimal number of trees. Always tune them together or fix `learning_rate` low and let early stopping pick `n_estimators`.

```mermaid
flowchart LR
    M["Model Family"] --> Cap["1. Capacity Knob (depth / leaves / width / gamma)"]
    M --> Reg["2. Regularization Knob (C / alpha / min_samples_leaf)"]
    M --> Step["3. Step Size / Budget (learning_rate + early_stopping)"]
    Cap --> Tune["2–3 Param Search Space"]
    Reg --> Tune
    Step --> Tune
```

---

## 4. Interfaces & Abstractions
- All baseline estimators and verified defaults are accessed through `get_model(name, **overrides)` in [`ml_toolkit/model_zoo.py`](../03-model-registry/00-the-model-zoo-registry-and-defaults.md).
- Tune them through `grid_tune` or `random_tune` in [`ml_toolkit/tune.py`](./00-grid-random-and-optuna-search.md) wrapped inside a `Pipeline`.

---

## 5. Minimal Verified Example
> **Setup:** Uses `get_model` and `random_tune` to tune only the top 2 knobs of `HistGradientBoostingClassifier`.

```python
# scratch_priority_tune.py
from sklearn.datasets import make_classification
from ml_toolkit.model_zoo import get_model
from ml_toolkit.tune import random_tune

X, y = make_classification(n_samples=300, n_features=10, n_informative=6, random_state=42)
search = random_tune(
    get_model("hist_gbc", max_iter=300, early_stopping=True, random_state=42),
    {
        "learning_rate": [0.03, 0.05, 0.1],
        "max_leaf_nodes": [15, 31, 63],
        "min_samples_leaf": [10, 20, 40],
    },
    X,
    y,
    n_iter=5,
    cv=3,
    seed=42,
)
print("best_params:", search.best_params_, "best_score:", round(float(search.best_score_), 4))
```

**Observed Output (scratch-verified):**
```text
best_params: {'min_samples_leaf': 10, 'max_leaf_nodes': 31, 'learning_rate': 0.1} best_score: 0.9033
```

---

## 6. Edge Cases & Pitfalls

| Pitfall / Mistake | Why It Happens | Symptom / Failure | Fix |
| :--- | :--- | :--- | :--- |
| **Tuning `SVC` or `MLP` on unscaled features** | Distance/gradient magnitude dominated by large-scale columns | `C` and `gamma` sweeps fail to converge or perform poorly | Always prepend `StandardScaler` (`numeric_scaled` recipe) |
| **Tuning `n_estimators` in Random Forest as a regularizer** | Confusing bagging with boosting | Wasting trials on `[50, 100, 200]`; more trees in RF do not overfit | Fix `n_estimators` high enough (e.g., 200–300) and tune `max_features` / `min_samples_leaf` |
| **Setting `num_leaves` high with `max_depth=-1` in LightGBM** | Leaf-wise growth builds deep asymmetric branches | Severe overfitting on small tabular datasets | Constrain `num_leaves` ($\le 2^{\text{max\_depth}} - 1$) and raise `min_child_samples` |
| **Confusing `alpha` vs `C` direction** | `alpha` multiplies penalty; `C` multiplies loss ($1/\lambda$) | Increasing `C` makes model *less* regularized, opposite of `alpha` | Remember: larger `alpha` = stronger regularization; larger `C` = weaker regularization |

---

## 7. Best Practices
- **Establish a default baseline first:** Always run `get_model(name)` with default hyperparameters and `evaluate_*` before tuning.
- **Scale before tuning distance/gradient models:** Linear, SVM, KNN, and MLP require `numeric_scaled`; tree/GBDT models do not.
- **Tune structure before subsampling in GBDT:** Tune `learning_rate`, `max_leaf_nodes`/`max_depth`, and `min_samples_leaf` first; only add `subsample` and `colsample_bytree` (`0.6`–`0.9`) if overfitting persists.

---

## 8. When to Use & Comparison

| Model Family | Tuning Sensitivity | Default Baseline Quality | Best Search Strategy |
| :--- | :--- | :--- | :--- |
| **Linear (`Ridge`, `LogisticRegression`)** | High on `alpha` / `C` | Strong on linear/sparse text | `grid_tune` on log-spaced `C` / `alpha` |
| **SVM (`SVC`, `SVR`)** | Very high on `(C, gamma)` | Often poor without tuning | `random_tune` or log-grid on `C` $\times$ `gamma` |
| **Random Forest** | Low–Moderate | Very strong out of the box | `random_tune` on `max_features`, `min_samples_leaf` |
| **GBDT (HGB / XGB / LGBM)** | Moderate–High | Strong out of the box | Early stopping + `random_tune` / Optuna TPE |
| **MLP** | High (`lr`, `alpha`, architecture) | Sensitive to scaling & LR | `random_tune` / Optuna with `early_stopping=True` |

---

## 9. Production Notes (Caching, Queues & Observability)
- **Caching:** Store family-specific search templates (parameter ranges) in versioned config rather than hardcoding magic lists in training scripts.
- **Background Work:** Run heavy `SVC` / `MLP` / `GBDT` sweeps on worker queues; keep fast `Ridge` / `LogisticRegression` sweeps synchronous for rapid baselines.
- **Telemetry:** Log parameter importance (e.g., fANOVA or correlation between each hyperparameter and CV score) to prune uninformative axes in future runs.

---

## 10. Interview Questions

<details>
<summary>1. [Basic] What is the difference in regularization direction between `Ridge(alpha=...)` and `LogisticRegression(C=...)`?</summary>

- **Concise Answer:** In `Ridge` and `Lasso`, `alpha` is the penalty multiplier $\lambda$, so increasing `alpha` increases regularization. In `LogisticRegression` and `SVC`, `C = 1/\lambda`, so increasing `C` *decreases* regularization and allows the model to fit training data more closely.
- **Go Deeper:** At `C -> inf`, `LogisticRegression` approaches unregularized MLE; at `C -> 0`, weights shrink toward zero.
- **Common Trap:** Sweeping `C` from `1` to `100` thinking it adds more regularization when a model is overfitting.
</details>

<details>
<summary>2. [Intermediate] Why does increasing `n_estimators` in Random Forest rarely cause overfitting, unlike in Gradient Boosting?</summary>

- **Concise Answer:** Random Forest trains independent trees on bootstrap samples and averages them, which reduces variance without increasing bias as `n_estimators` grows. Gradient Boosting fits each new tree sequentially to the residuals of previous trees, so too many trees eventually fit training noise.
- **Go Deeper:** In Random Forest, overfitting is controlled by `max_depth`, `min_samples_leaf`, and `max_features`—not by stopping `n_estimators` early.
- **Common Trap:** Spending tuning budget searching `n_estimators=[50, 100, 150]` for Random Forest instead of fixing `n_estimators=300` and tuning `max_features`.
</details>

<details>
<summary>3. [Advanced] How do `num_leaves` and `max_depth` interact in LightGBM vs. XGBoost?</summary>

- **Concise Answer:** LightGBM grows trees leaf-wise (picking the single leaf with highest loss reduction), governed primarily by `num_leaves` (default `31`). XGBoost defaults to depth-wise growth (`max_depth=6`), where a full binary tree has up to $2^{\text{max\_depth}}$ leaves.
- **Go Deeper:** If you set `max_depth` in LightGBM without lowering `num_leaves`, leaf-wise growth can still create skewed, deep-looking branches up to `num_leaves`; keep `num_leaves < 2**max_depth`.
- **Common Trap:** Copying `max_depth=6` from XGBoost into LightGBM while leaving `num_leaves=31`—if `num_leaves=31` is the tighter cap, `max_depth=6` ($2^6=64$) has almost no effect.
</details>

---

## 11. Practice Exercises

<details>
<summary>Exercise 1: Design a 12-Trial `random_tune` Space for `SVC`</summary>

- **Task:** Write a `param_distributions` dict for `SVC` (wrapped in a scaled `Pipeline`) that explores `model__C` and `model__gamma` across 4 orders of magnitude.
- **Solution:**
```python
param_distributions = {
    "model__C": [0.01, 0.1, 1.0, 10.0, 100.0],
    "model__gamma": [0.001, 0.01, 0.1, 1.0, "scale"],
}
```
</details>

---

## 12. Summary & Cheat Sheet
- **Linear:** `alpha` / `C`, `l1_ratio` (ElasticNet), `class_weight`.
- **SVM:** `C`, `gamma`, `kernel` (always scale!).
- **Trees:** `max_depth`, `min_samples_leaf`, `ccp_alpha`.
- **Random Forest:** `max_features`, `min_samples_leaf`, `max_depth` (set `n_estimators` high enough).
- **GBDT:** `learning_rate` + early stopping, `max_leaf_nodes`/`num_leaves`/`max_depth`, `min_samples_leaf`/`min_child_samples`.
- **MLP:** `hidden_layer_sizes`, `alpha`, `learning_rate_init` (always scale!).

---

## 13. Further Reading
- [scikit-learn User Guide: Ensemble Methods](https://scikit-learn.org/stable/modules/ensemble.html)
- [LightGBM Parameters Tuning Guide](https://lightgbm.readthedocs.io/en/latest/Parameters-Tuning.html)

---

**Navigation:** [Prev: Early Stopping](./02-early-stopping.md) | [Module Index](./README.md) | [Next: Experiment Tracking](./04-experiment-tracking.md)
