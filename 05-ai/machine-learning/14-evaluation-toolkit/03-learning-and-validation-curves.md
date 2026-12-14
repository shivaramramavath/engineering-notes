# Learning and Validation Curves (Diagnosing High Bias vs High Variance)

> Separate underfitting (high bias) from overfitting (high variance) before collecting more data or tuning hyperparameters blindly.

| Metadata | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [`02-cross-validation-recipes.md`](./02-cross-validation-recipes.md) |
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
- **Definition:**
  - A **learning curve** plots training and CV validation scores as a function of **training set size** ($n$).
  - A **validation curve** plots training and CV validation scores as a function of a single **model hyperparameter** (e.g., `max_depth`, `C`, `alpha`).
- **Problem Statement:** When a model underperforms, teams often waste weeks collecting more labeled data when the real issue is high bias (the model is too simple to use even existing data), or adding features when the real issue is high variance.
- **Real-World Relevance:** Learning and validation curves turn "try random models" into a targeted diagnostic loop: fix bias by increasing capacity/features, or fix variance by adding data/regularization.

---

## 2. Core Concepts
- **High Bias (Underfitting):**
  - Both training score and validation score plateau at an unacceptably low level with a small gap between them.
  - Adding more training rows **does not help**; you need more expressive features, less regularization, or a higher-capacity model family.
- **High Variance (Overfitting):**
  - Training score is very high (often near `1.0`), while validation score is noticeably lower, leaving a large generalization gap.
  - Adding more training data, stronger regularization, or feature selection **helps** close the gap.
- **Sweet Spot (Good Fit):**
  - Validation score peaks near training score at an acceptable error floor before overfitting begins.

---

## 3. How It Works Internally
`learning_curve` subsamples training folds at increasing fractions (`train_sizes`) while keeping each CV validation fold fixed, whereas `validation_curve` sweeps `param_range` on full training folds.

```mermaid
flowchart TD
    A[Inspect Train vs Val Curve] --> B{Train Score High?}
    B -->|No: both Train & Val low| C[High Bias: add features, reduce regularization, bigger model]
    B -->|Yes| D{Large Train-Val Gap?}
    D -->|Yes| E[High Variance: more data, stronger regularization, pruning]
    D -->|No| F[Well-Fit Regime: deploy or fine-tune]
```

---

## 4. Interfaces & Abstractions
- Uses `sklearn.model_selection.learning_curve` and `validation_curve` with CV splitters from `get_cv_splitter` ([`02-cross-validation-recipes.md`](./02-cross-validation-recipes.md)).
- Always pass a `Pipeline` if preprocessing is required, so scaling/imputation fits only on each `train_size` subset.

---

## 5. Minimal Verified Example
> **Setup:** Compares a shallow tree (`max_depth=2`) via `learning_curve` and sweeps `max_depth` in `[1, 2, 4, 8, 16]` via `validation_curve` on the same imbalanced classification dataset.

```python
import numpy as np
from sklearn.datasets import make_classification
from sklearn.model_selection import learning_curve, validation_curve
from sklearn.tree import DecisionTreeClassifier

Xc, yc = make_classification(n_samples=300, n_features=10, weights=[0.8, 0.2], random_state=42)

_, tr_sc, val_sc = learning_curve(
    DecisionTreeClassifier(max_depth=2, random_state=42),
    Xc,
    yc,
    cv=5,
    scoring="f1_macro",
    train_sizes=np.linspace(0.2, 1.0, 5),
)
print("LC_TR:", np.round(tr_sc.mean(axis=1), 4).tolist(), "VAL:", np.round(val_sc.mean(axis=1), 4).tolist())

tr_vc, val_vc = validation_curve(
    DecisionTreeClassifier(random_state=42),
    Xc,
    yc,
    param_name="max_depth",
    param_range=[1, 2, 4, 8, 16],
    cv=5,
    scoring="f1_macro",
)
print("VC_TR:", np.round(tr_vc.mean(axis=1), 4).tolist(), "VAL:", np.round(val_vc.mean(axis=1), 4).tolist())
```

**Observed Output (scratch-verified):**
```text
LC_TR: [0.9481, 0.9309, 0.9321, 0.9426, 0.9491] VAL: [0.9038, 0.8989, 0.9146, 0.9238, 0.9375]
VC_TR: [0.9444, 0.9491, 0.9849, 1.0, 1.0] VAL: [0.9434, 0.9375, 0.9029, 0.8751, 0.8751]
```

Look at the validation curve (`max_depth` = `[1, 2, 4, 8, 16]`):
- At `max_depth=1, 2`, train (`0.944–0.949`) and validation (`0.938–0.943`) are close—low variance, strong generalization.
- At `max_depth=8, 16`, train hits `1.0` while validation drops to `0.8751`—classic **high variance (overfitting)**.

---

## 6. Edge Cases & Pitfalls

| Pitfall / Mistake | Why It Happens | Symptom / Failure | Fix |
| :--- | :--- | :--- | :--- |
| Sweeping `param_name="C"` on a `Pipeline` without prefix | `Pipeline` requires `<step_name>__<param>` | `ValueError: Invalid parameter C` | Use `param_name="clf__C"` |
| Using `train_sizes` too small for `StratifiedKFold` | Tiny subset may contain only 1 class | `ValueError: This solver needs samples of at least 2 classes` | Start `train_sizes` at `0.15` or `0.20` |
| Plotting accuracy instead of `f1_macro` or `neg_log_loss` on imbalanced data | Majority class masks underfitting | Curve looks flat and high even when minority recall is 0 | Pass `scoring="f1_macro"` or `"roc_auc"` |
| Ignoring `std` bands across CV folds | Mean curve alone hides fold instability | Over-interpreting noisy 1% bumps | Plot or inspect `val_sc.std(axis=1)` alongside the mean |

---

## 7. Best Practices
- Run a **learning curve** before launching an expensive data-collection effort: if `val_sc` has already plateaued near `tr_sc`, more rows will not move the needle.
- Use a **validation curve** on the top 1–2 complexity hyperparameters (`max_depth`, `C`, `alpha`, `n_estimators`) to locate the bias-variance crossover before running grid/random search in [Module 15: Tuning & Selection](../15-tuning-and-selection/README.md).
- Always use the same `cv` splitter (`get_cv_splitter`) and `scoring` metric as your final benchmark.

---

## 8. When to Use & Comparison

| Diagnostic Tool | Best For | Avoid When | Trade-Off |
| :--- | :--- | :--- | :--- |
| **`learning_curve`** | Deciding whether more training samples will help | Comparing 10+ hyperparameters simultaneously | Costs $k \times \text{len}(\text{train\_sizes})$ fits |
| **`validation_curve`** | Visualizing overfitting vs underfitting for 1 hyperparameter | Multi-parameter interactions (use `GridSearchCV` / Optuna) | 1D slice only; holds other hyperparameters fixed |

---

## 9. Production Notes (Caching, Queues & Observability)
- **Compute Cost:** Both `learning_curve` and `validation_curve` support `n_jobs=-1` for parallel fold evaluation.
- **Monitoring Analogy:** In production, periodically re-running a learning curve on fresh labeled slices shows whether concept drift is raising irreducible error (both train and val degrade) or sample scarcity is hurting a new segment.

---

## 10. Interview Questions

<details>
<summary>1. [Basic] How do you tell high bias apart from high variance on a learning curve?</summary>

- **Concise Answer:** High bias shows both training and validation scores converging to a low score with a small gap between them. High variance shows a high training score and a noticeably lower validation score, leaving a wide generalization gap.
- **Go Deeper:** In high variance, the validation curve typically slopes upward as `train_size` grows, meaning more data can still help.
- **Common Trap:** Recommending "collect more data" when the model is suffering from high bias.
</details>

<details>
<summary>2. [Intermediate] On a validation curve for `DecisionTreeClassifier(max_depth=...)`, what happens as `max_depth` increases from 1 to 16?</summary>

- **Concise Answer:** Training score increases monotonically toward `1.0`, while validation score rises initially (reducing bias) and then falls after the optimal depth (increasing variance).
- **Go Deeper:** In our verified run, `max_depth=1` gave `val=0.9434`, while `max_depth=8` gave `train=1.0` and `val=0.8751`.
- **Common Trap:** Selecting the hyperparameter value that maximizes training score instead of CV validation score.
</details>

<details>
<summary>3. [Intermediate] Can a model have both high bias and high variance?</summary>

- **Concise Answer:** Yes—for example, a model with misspecified features (high bias on the true signal) that also overfits noisy irrelevant features (high variance). On a learning curve, training score is mediocre and validation score is much worse.
- **Go Deeper:** Feature engineering or switching to a better inductive bias fixes the bias, while regularization/pruning trims the variance.
- **Common Trap:** Assuming bias and variance are mutually exclusive states.
</details>

---

## 11. Practice Exercises

<details>
<summary>Exercise 1: Diagnose & Prescribe</summary>

- **Task:** Your 5-fold learning curve at 20%, 50%, 100% of data shows `train_f1 = [0.71, 0.69, 0.68]` and `val_f1 = [0.65, 0.66, 0.67]`. Should you double the dataset size or increase model capacity?
- **Solution:**
```text
Increase model capacity / add better features (High Bias).
Train and validation F1 have already converged around 0.67–0.68 with a 0.01 gap, so doubling the dataset size will yield virtually zero gain.
```
</details>

---

## 12. Summary & Cheat Sheet
- **High bias:** low train + low val + small gap $\rightarrow$ more features, less regularization, richer model.
- **High variance:** high train + lower val + big gap $\rightarrow$ more data, stronger regularization, simpler model.
- Use `learning_curve` for sample-size diagnostics and `validation_curve` for 1D hyperparameter diagnostics.

---

## 13. Further Reading
- [scikit-learn Validation Curves](https://scikit-learn.org/stable/modules/learning_curve.html)

---

**Navigation:** [Prev: Cross-Validation Recipes](./02-cross-validation-recipes.md) | [Module Index](./README.md) | [Next: Statistical Comparison of Models](./04-statistical-comparison-of-models.md)
