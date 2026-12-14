# Loss Functions and Optimisation Intuition

> A loss function defines **what "wrong" costs**, and an optimiser defines **how parameters move downhill** to minimise that cost.

| Metadata | Value |
| :--- | :--- |
| **Level** | Beginner |
| **Prerequisites** | [02 Overfitting, Underfitting & Regularisation](./02-overfitting-underfitting-regularisation.md) |
| **Time to Read** | 15 minutes |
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
- **Definition:** A **loss function** `L(y, y_hat)` scores a single prediction's error; the **cost (objective) function** averages loss over the dataset plus any regularisation term. An **optimiser** (closed-form normal equations, L-BFGS, SGD, Adam) searches parameter space `theta` for the minimum.
- **Problem Statement:** We cannot directly optimise discrete accuracy or rank metrics (0/1 loss has zero gradient everywhere), so we minimise smooth **surrogate losses** (LogLoss, Hinge). Choosing the wrong surrogate (e.g., MSE for classification or heavy-tailed outliers) misaligns training with evaluation.
- **Real-World Relevance:** Knowing why MSE predicts the conditional **mean** while MAE predicts the conditional **median**, or why LogLoss explodes on overconfident wrong predictions, prevents silent model failures.

---

## 2. Core Concepts
- **Regression Losses:**
  - **MSE (L2 Loss):** `(y - y_hat)²`. Smooth, strictly convex; penalises outliers quadratically; optimal constant prediction is the **mean**.
  - **MAE (L1 Loss):** `|y - y_hat|`. Robust to outliers; non-differentiable at 0 (subgradient); optimal constant prediction is the **median**.
  - **Huber Loss:** Quadratic (`0.5 * e²`) for `|e| <= delta`, linear (`delta * (|e| - 0.5 * delta)`) for `|e| > delta`—combines MSE's smoothness near 0 with MAE's outlier robustness.
- **Classification Losses:**
  - **Binary Cross-Entropy (LogLoss):** `-[y * log(p) + (1 - y) * log(1 - p)]`. Strictly proper scoring rule; produces well-calibrated probabilities.
  - **Hinge Loss:** `max(0, 1 - y * score)` with `y in {-1, +1}`. Used by SVMs; focuses only on margin violations (`y * score < 1`), ignoring confident correct points.
- **Optimisers:**
  - **Closed-Form (`OLS`, `Ridge`):** Exact matrix solve `O(p³)` (or Cholesky/SVD); no learning rate needed, impractical when `p` is huge.
  - **Batch GD / L-BFGS:** Uses full dataset per step; L-BFGS uses approximate curvature (Hessian) for fast convergence on medium tabular datasets (`LogisticRegression` default).
  - **Mini-batch SGD / Adam:** Estimates gradient on small batches (`32–256` rows); scales to millions of rows and non-convex deep networks.

---

## 3. How It Works Internally

```mermaid
flowchart LR
    A[Init Parameters theta_0] --> B[Compute Loss & Gradient g = grad L]
    B --> C[Update: theta_new = theta - lr * step_direction]
    C --> D{Converged / Max Steps?}
    D -->|No| B
    D -->|Yes| E[Return Optimal theta*]
```

1. **Convex vs. Non-Convex:** Linear/Ridge/Logistic/SVM losses are **convex** (one global minimum; any local minimum is global). Tree splits (greedy) and Neural Networks (non-convex) have many local optima/saddle points.
2. **Learning Rate (`eta`):** Too small -> crawls and hits `max_iter`; too large -> overshoots the valley and diverges.

---

## 4. Interfaces & Abstractions
- **Theory Companion:** [`../../../07-cs-fundamentals/machine-learning-core/05-optimisation/README.md`](../../../07-cs-fundamentals/machine-learning-core/05-optimisation/README.md)
- **Applied Usage:** `loss=` / `solver=` parameters in `04-regression-models/` (`HuberRegressor`, `SGDRegressor`) and `05-classification-models/` (`LogisticRegression`, `SGDClassifier`).

---

## 5. Minimal Worked Numeric Example
1. **MSE vs. MAE on Outliers:** Consider true targets `y = [10, 12, 100]` (one outlier `100`):
   - **Mean** = `(10 + 12 + 100) / 3 = 40.67` (MSE minimiser—pulled heavily by `100`).
   - **Median** = `12.0` (MAE minimiser—unaffected by `100`).
2. **One Step of Gradient Descent:** Minimise `L(w) = (w - 3)²` starting at `w_0 = 0` with learning rate `lr = 0.2`:
   - Gradient `dL/dw = 2 * (w - 3)`. At `w_0 = 0`, gradient = `-6`.
   - Update: `w_1 = 0 - 0.2 * (-6) = 1.2`.
   - Step 2 at `w_1 = 1.2`: gradient = `2 * (1.2 - 3) = -3.6`, so `w_2 = 1.2 - 0.2 * (-3.6) = 1.92` (converging steadily toward `w* = 3`).

---

## 6. Edge Cases & Pitfalls

| Pitfall / Mistake | Why It Happens | Symptom / Failure | Fix |
| :--- | :--- | :--- | :--- |
| Using MSE for binary classification | Treating `0/1` as continuous | Non-convexity for sigmoid, poor probabilities, outlier sensitivity | Use LogLoss (Binary Cross-Entropy) |
| Unscaled features with Gradient Descent | Elongated, ill-conditioned loss contours | Zig-zagging gradients, `ConvergenceWarning` | Standardise features before GD/L-BFGS |
| Predicting `p = 0.0` or `1.0` in LogLoss | Overconfident wrong prediction | `-log(0) = infinity` | Clip probabilities (`1e-15`) and regularise |
| Leaving `max_iter` too low for `LogisticRegression` | Default `max_iter=100` on unscaled/large data | `ConvergenceWarning: lbfgs failed to converge` | Scale features and increase `max_iter` |

---

## 7. Best Practices
- Use **MSE** when large errors are genuinely disproportionately worse and outliers are cleaned; use **Huber** or **MAE** when heavy-tailed outliers exist.
- Use **LogLoss** whenever calibrated probability outputs are required.
- Always check convergence status (`n_iter_ < max_iter`) for iterative solvers.

---

## 8. When to Use & Comparison

| Loss / Optimiser | Best For | Avoid When | Trade-Off |
| :--- | :--- | :--- | :--- |
| **MSE** | Gaussian noise, clean regression targets | Heavy-tailed outliers | Smooth & fast; outlier-sensitive |
| **Huber / MAE** | Noisy targets with extreme outliers | Need exact variance/mean estimation | Outlier-robust; MAE has non-smooth kink at 0 |
| **LogLoss** | Calibrated binary/multiclass probabilities | Only hard margin separation needed | Properly calibrated; sensitive to mislabelled outliers |
| **L-BFGS / Closed-Form** | Tabular data `< 100k` rows, `< 10k` features | Millions of rows or streaming data | Fast, no lr tuning; memory `O(p²)` |
| **SGD / Adam** | Large datasets, online learning, neural nets | Small convex tabular problems | Scales to `O(1)` memory per batch; needs lr tuning |

---

## 9. Production Notes (Caching, Queues & Observability)
- **Caching:** Pre-compute loss/calibration curves offline; online serving only runs forward inference.
- **Background Work:** Iterative `SGD`/`Adam` training runs belong in background worker/GPU queues with checkpointing.
- **Telemetry:** Log training loss per epoch/iteration and flag `ConvergenceWarning` as a pipeline failure in CI.

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Why does MSE pull predictions toward outliers while MAE does not?</summary>

- **Concise Answer:** MSE squares residuals (`e²`), so an error of `100` contributes `10,000` to the loss and a gradient proportional to `2 * e`, whereas MAE (`|e|`) has constant gradient magnitude `±1` regardless of how extreme the outlier is.
- **Go Deeper:** Consequently, the constant that minimises MSE is the sample **mean**, while the constant that minimises MAE is the sample **median**.
- **Common Trap:** Using MSE on skewed targets like house prices or claim amounts without log-transforming or switching to Huber/MAE.
</details>

<details>
<summary>2. [Intermediate] Why is feature scaling critical for Gradient Descent but irrelevant for closed-form OLS?</summary>

- **Concise Answer:** Unscaled features stretch the loss surface into narrow, elongated ellipses; Gradient Descent oscillates across the steep walls and crawls along the shallow valley, whereas closed-form OLS (`(X^T X)^{-1} X^T y`) solves the linear system directly in one step (up to numerical precision).
- **Go Deeper:** The condition number of `X^T X` (ratio of largest to smallest eigenvalue) governs GD's convergence rate; standardisation brings eigenvalues closer together.
- **Common Trap:** Assuming `LogisticRegression` (which uses L-BFGS, an iterative optimiser) doesn't need scaling just because it's a linear model.
</details>

<details>
<summary>3. [Advanced] Why is LogLoss preferred over 0/1 loss and MSE for classification?</summary>

- **Concise Answer:** 0/1 loss is piecewise flat with zero gradient almost everywhere (unoptimisable by gradient methods), and MSE with sigmoid is non-convex with vanishing gradients when predictions are saturated and wrong; LogLoss is convex in linear logits and strictly proper, guaranteeing calibrated probabilities at the optimum.
- **Go Deeper:** In LogLoss, the gradient with respect to logit `z` simplifies cleanly to `(p - y) * x`, so larger errors produce proportionally larger updates with no saturation.
- **Common Trap:** Saying MSE is invalid because it's "only for regression"—it's actually used as Brier score for calibration evaluation, just poor for training sigmoids.
</details>

---

## 11. Practice Exercises

<details>
<summary>Exercise 1: Compute LogLoss & Gradient Step</summary>

- **Task:** For a single binary example with `y = 1` and predicted probability `p = 0.2`, compute: (1) Binary Cross-Entropy loss (natural log), and (2) the gradient with respect to the logit `z` (`dL/dz = p - y`).
- **Solution:** (1) `LogLoss = -ln(0.2) ≈ 1.609`; (2) `dL/dz = 0.2 - 1 = -0.8` (pushing `z` upward to raise `p`).
</details>

---

## 12. Summary & Cheat Sheet
- **MSE** -> Mean (smooth, outlier-sensitive); **MAE** -> Median (robust); **Huber** -> Hybrid.
- **LogLoss** -> Calibrated probabilities; **Hinge** -> Max-margin classification.
- **Convexity** guarantees a single global minimum; **feature scaling** keeps gradient steps well-conditioned.

---

## 13. Further Reading
- [CS Fundamentals: Loss Functions & Optimisation](../../../07-cs-fundamentals/machine-learning-core/05-optimisation/README.md)
- [Boyd & Vandenberghe — Convex Optimization](https://web.stanford.edu/~boyd/cvxbook/)

---

**Navigation:** [Prev: 02 Overfitting, Underfitting & Regularisation](./02-overfitting-underfitting-regularisation.md) | [Module Index](./README.md) | [Next: 04 Probability & Statistics Refresher](./04-probability-and-statistics-refresher.md)
