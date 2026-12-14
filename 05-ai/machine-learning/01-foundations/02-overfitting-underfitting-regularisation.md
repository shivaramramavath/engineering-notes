# Overfitting, Underfitting, and Regularisation

> Regularisation penalises unnecessary model complexity so that models capture true underlying patterns without memorising training-set noise.

| Metadata | Value |
| :--- | :--- |
| **Level** | Beginner |
| **Prerequisites** | [01 Bias-Variance Tradeoff](./01-bias-variance-tradeoff.md) |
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
- **Definition:**
  - **Underfitting:** Model capacity is too low (or regularisation too strong) to represent the true relationship, failing on both training and validation data.
  - **Overfitting:** Model capacity is too high relative to sample size, fitting random noise and failing to generalise to unseen data.
  - **Regularisation:** Any constraint or penalty added to the objective (`Loss + lambda * Penalty(w)`) or training procedure (early stopping, pruning, dropout) that restricts effective capacity.
- **Problem Statement:** Real-world tables contain correlated features, measurement noise, and finite rows. Unconstrained optimisation will exploit tiny spurious correlations to drive training loss down at the expense of live accuracy.
- **Real-World Relevance:** `Ridge`, `Lasso`, `ElasticNet`, `LogisticRegression(C=...)`, `SVC(C=...)`, `XGBoost(reg_alpha, reg_lambda, max_depth)`, and neural network `weight_decay`/`dropout` all rely on regularisation to ship reliable models.

---

## 2. Core Concepts
- **L2 Regularisation (Ridge):** Adds `lambda * sum(w_j²)`. Shrinks all weights smoothly toward zero (never exactly zero unless a feature is zero), stabilising correlated features.
- **L1 Regularisation (Lasso):** Adds `lambda * sum(|w_j|)`. Produces sparse models by driving weak/redundant weights to **exact zero** (built-in feature selection).
- **ElasticNet:** Combines both: `lambda * (rho * L1 + (1 - rho) * L2)`, balancing sparsity with grouped-feature stability.
- **Structural / Algorithmic Regularisation:** Tree `max_depth`, `min_samples_leaf`, `ccp_alpha` (cost-complexity pruning), GBDT `learning_rate` (shrinkage) + `subsample`, and iterative **early stopping** on validation loss.
- **Mental Model:** L2 is a **smooth rubber band** pulling weights toward the origin equally from all directions (circle constraint); L1 is a **diamond constraint** whose sharp corners sit on the coordinate axes, snapping small weights to exact zero.

---

## 3. How It Works Internally

```mermaid
flowchart LR
    A[Total Objective J = Data Loss + lambda * Penalty] --> B{lambda = 0?}
    B -->|Yes| C[Unconstrained Fit -> Risk of Overfitting]
    B -->|Moderate| D[Shrunk Weights -> Best Generalisation]
    B -->|Too Large| E[Near-Zero Weights -> Underfitting]
```

1. **Bayesian Equivalence:** L2 regularisation corresponds to a **Gaussian prior** (`N(0, tau²)`) on weights `w` under MAP estimation; L1 corresponds to a **Laplace prior** (sharper peak at 0, heavier tails).
2. **Scale Sensitivity:** Because `w_j` multiplies `x_j`, rescaling `x_j` by `10` shrinks `w_j` by `10`, changing its penalty contribution (`w_j²` drops by `100x`). Therefore, **features must be standardised** before applying L1/L2 penalties.

---

## 4. Interfaces & Abstractions
- **Theory Companion:** [`../../../07-cs-fundamentals/machine-learning-core/README.md`](../../../07-cs-fundamentals/machine-learning-core/README.md)
- **Model Cards & Preprocessing:** [`../04-regression-models/README.md`](../04-regression-models/README.md) (`Ridge`, `Lasso`, `ElasticNet`) and [`../02-preprocessing-toolkit/README.md`](../02-preprocessing-toolkit/README.md) (`StandardScaler`).

---

## 5. Minimal Worked Numeric Example
Suppose a linear model has two candidate weight vectors achieving nearly identical Data Loss (SSE) on training data:

| Candidate | `w_1` | `w_2` | Data Loss (SSE) | L2 Penalty (`w_1² + w_2²`) | Total Objective (`lambda = 0.5`) | L1 Penalty (`|w_1| + |w_2|`) | Total Objective (`lambda = 0.5`) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Unregularised (Large Weights)** | `10.0` | `-9.8` | `1.00` | `100 + 96.04 = 196.04` | `1.00 + 98.02 = 99.02` | `10.0 + 9.8 = 19.8` | `1.00 + 9.90 = 10.90` |
| **Shrunk (Balanced)** | `1.0` | `0.8` | `1.40` | `1.00 + 0.64 = 1.64` | `1.40 + 0.82 = 2.22` | `1.0 + 0.8 = 1.8` | `1.40 + 0.90 = 2.30` |
| **Sparse (L1-preferred)** | `1.5` | `0.0` | `1.45` | `2.25 + 0.00 = 2.25` | `1.45 + 1.125 = 2.575` | `1.5 + 0.0 = 1.5` | `1.45 + 0.75 = 2.20` |

- Under **L2**, the Balanced vector wins (`2.22 < 2.575`), sharing weight across correlated features.
- Under **L1**, the Sparse vector wins (`2.20 < 2.30`), eliminating `w_2` completely.

---

## 6. Edge Cases & Pitfalls

| Pitfall / Mistake | Why It Happens | Symptom / Failure | Fix |
| :--- | :--- | :--- | :--- |
| Applying L1/L2 without feature scaling | Features have different units (meters vs. km) | Large-unit features get penalised unfairly | Standardise features (`StandardScaler`) inside `Pipeline` |
| Regularising the intercept (`bias` term) `w_0` | Penalising baseline offset | Systematic shift / bias in predictions | Exclude intercept `w_0` from penalty (default in scikit-learn) |
| Confusing `C` vs. `alpha` convention | `Ridge(alpha)` vs. `LogisticRegression(C)` / `SVC(C)` | Increasing `C` *weakens* regularisation (`C = 1/lambda`) | Check whether parameter multiplies penalty (`alpha`) or data loss (`C`) |
| Using Lasso on highly correlated feature groups | Lasso arbitrarily picks one and zeros the rest | Unstable selected feature set across CV folds | Use `ElasticNet` (`L1 + L2`) |

---

## 7. Best Practices
- Always scale numeric features before L1/L2 regularisation.
- Tune `alpha` (or `C`) on a logarithmic grid (e.g., `1e-4, 1e-3, ..., 1e3`) via cross-validation.
- For tree ensembles, regularise via `max_depth`, `min_samples_leaf`, `subsample`, and `early_stopping_rounds`.

---

## 8. When to Use & Comparison

| Technique | Best For | Avoid When | Trade-Off |
| :--- | :--- | :--- | :--- |
| **L2 (Ridge)** | Multicollinear features, dense signal | Need automatic sparse feature selection | Keeps all features; shrinks correlated weights together |
| **L1 (Lasso)** | High-dimensional sparse signal (`p >> n`) | Features are strongly correlated in groups | Automatic feature selection; unstable among collinear pairs |
| **ElasticNet** | Correlated groups + desire for sparsity | Tight tuning budget (`2` hyperparameters: `alpha`, `l1_ratio`) | Best of L1 & L2; extra hyperparameter |
| **Early Stopping** | Iterative models (GBDT, Neural Nets) | Closed-form solvers (`Ridge`, `OLS`) | Free regularisation via val curve; requires a clean val split |

---

## 9. Production Notes (Caching, Queues & Observability)
- **Caching:** L1-sparse models reduce inference-time feature-store lookups (zero-weight columns need not be fetched).
- **Background Work:** Sweep regularisation grids (`alpha` / `C`) in async tuning workers (`15-tuning-and-selection/`).
- **Telemetry:** Monitor weight norms and non-zero feature counts across periodic retrains.

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Why does L1 regularisation produce exact zeros while L2 only shrinks weights near zero?</summary>

- **Concise Answer:** Geometrically, the L1 constraint region is a diamond with sharp corners on the coordinate axes, so elliptical loss contours typically touch a corner first (setting one weight to 0). Algebraically, L1's subgradient has constant magnitude `±lambda` near 0, whereas L2's gradient `2 * lambda * w` vanishes as `w -> 0`.
- **Go Deeper:** Even when `w` is tiny (`0.001`), L1 still pushes it toward 0 with full force `lambda`, whereas L2 exerts almost zero pull (`0.002 * lambda`).
- **Common Trap:** Saying L1 "drops features because it has a larger penalty"—for `|w| < 1`, `|w| > w²`, which is why small weights are driven to 0.
</details>

<details>
<summary>2. [Intermediate] Why shouldn't you regularise the intercept (bias) term?</summary>

- **Concise Answer:** The intercept captures the baseline mean of the target `y` when features are zero; penalising it shifts all predictions toward zero, creating systematic bias that depends on target centering.
- **Go Deeper:** In `Ridge`, centering `y` and `X` makes the intercept equal `mean(y)` analytically, independent of `alpha`.
- **Common Trap:** Forgetting to exclude `w_0` when implementing custom gradient descent with L2 weight decay.
</details>

<details>
<summary>3. [Intermediate] In scikit-learn's `LogisticRegression`, what happens when you increase `C` from `0.1` to `100`?</summary>

- **Concise Answer:** Regularisation becomes *weaker* because `C = 1 / lambda` multiplies the data-loss term rather than the penalty term, allowing larger weights and higher variance.
- **Go Deeper:** `C -> infinity` approaches unregularised maximum-likelihood logistic regression (which can diverge to infinite weights on linearly separable data!).
- **Common Trap:** Confusing `C` with `alpha` and increasing `C` expecting *stronger* regularisation.
</details>

---

## 11. Practice Exercises

<details>
<summary>Exercise 1: Choose the Right Regulariser</summary>

- **Task:** You have 500 financial ratios where groups of 5–10 ratios measure nearly the same liquidity concept, and only ~20 ratios truly matter. Should you use Ridge, Lasso, or ElasticNet? Why?
- **Solution:** **ElasticNet**. Pure Lasso will arbitrarily pick 1 ratio from each correlated group and drop the others (unstable across folds); pure Ridge will keep all 500 noisy ratios. ElasticNet encourages group selection while still zeroing out irrelevant groups.
</details>

---

## 12. Summary & Cheat Sheet
- **Underfit** = too simple -> lower regularisation, add features/capacity.
- **Overfit** = too complex -> increase regularisation, prune, early-stop, add data.
- **L2 (`alpha`↑ / `C`↓):** shrinks all weights, handles collinearity.
- **L1 (`alpha`↑ / `C`↓):** drives weak weights to exact `0` (feature selection).
- Always standardise features before L1/L2 penalties.

---

## 13. Further Reading
- [scikit-learn: Linear Models & Regularisation](https://scikit-learn.org/stable/modules/linear_model.html)
- [CS Fundamentals: L1/L2 Regularisation](../../../07-cs-fundamentals/machine-learning-core/05-optimisation/README.md)

---

**Navigation:** [Prev: 01 Bias-Variance Tradeoff](./01-bias-variance-tradeoff.md) | [Module Index](./README.md) | [Next: 03 Loss Functions & Optimisation Intuition](./03-loss-functions-and-optimisation-intuition.md)
