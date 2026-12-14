# Permutation Importance (`ml_toolkit/explain.py`)

> Held-out, model-agnostic feature importance via shuffling, paired with `ml_toolkit/explain.py` and a clear breakdown of MDI vs. permutation importance on correlated features.

| Metadata | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [Module 14: Evaluation Toolkit](../14-evaluation-toolkit/README.md), [Module 03: Model Registry](../03-model-registry/README.md) |
| **Time to Read** | 15 minutes |
| **Status** | Complete (scratch-verified) |
| **Version Baseline** | Python 3.14.0, scikit-learn 1.9.1, NumPy 2.4.6 |

---

## Table of Contents
1. [What & Why](#1-what--why)
2. [Core Concepts](#2-core-concepts)
3. [How It Works Internally](#3-how-it-works-internally)
4. [Interfaces & Abstractions (`ml_toolkit/explain.py`)](#4-interfaces--abstractions-ml_toolkitexplainpy)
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
- **Definition:** Permutation importance measures how much a fitted model's held-out evaluation score $s$ drops when the values of a single feature column $j$ are randomly shuffled across rows, breaking its relationship with the target $y$ and all other features.
- **Problem Statement:** Tree-based **Mean Decrease in Impurity (MDI)** (`estimator.feature_importances_`) is computed on the *training* set and systematically inflates high-cardinality numerical or continuous features—even pure random noise—because they offer more split points to memorize training noise.
- **Real-World Relevance:** Production feature pruning, leakage detection (if an ID or post-outcome column tops permutation importance, you have data leakage), and stakeholder feature-ranking reports all require held-out, metric-aligned importance.

---

## 2. Core Concepts
- **Key Terms & Invariants:**

| Concept | Definition | Key Property |
| :--- | :--- | :--- |
| **Baseline Score ($s$)** | Model score on unperturbed held-out $(X_{\text{val}}, y_{\text{val}})$ | Computed once before shuffling |
| **Permuted Score ($s_{k, j}$)** | Score after shuffling column $j$ on repeat $k \in \{1, \dots, K\}$ | Preserves marginal distribution $P(X_j)$, breaks $P(y \mid X_j)$ |
| **Importance ($I_j$)** | $\frac{1}{K} \sum_{k=1}^{K} (s - s_{k, j})$ | Negative values mean shuffling *improved* validation score (noise feature) |
| **MDI (Gini / Impurity)** | Sum of weighted training impurity reductions across all tree splits on feature $j$ | Fast ($O(1)$ post-fit), but training-only and biased toward high cardinality |

- **Mental Model:** Think of permutation importance as a controlled ablation test on a finished model: instead of retraining $p$ times without feature $j$ (leave-one-covariate-out), you blindfold the model to feature $j$ by replacing it with random draws from its own marginal distribution.

---

## 3. How It Works Internally
1. Compute baseline validation score $s = \text{score}(f, X, y)$.
2. For each feature $j \in \{1, \dots, p\}$ and repeat $k \in \{1, \dots, n_{\text{repeats}}\}$:
   - Copy $X$ and permute column $j$ using a seeded RNG (`seed`).
   - Score $s_{k, j} = \text{score}(f, \tilde{X}^{(j, k)}, y)$.
   - Record drop $d_{k, j} = s - s_{k, j}$.
3. Aggregate mean and standard deviation across repeats (`importances_mean`, `importances_std`).

```mermaid
flowchart LR
    A["Fitted Estimator + Held-out (X, y)"] --> B["Baseline Score s"]
    B --> C["Loop feature j = 1..p"]
    C --> D["Shuffle column j (n_repeats)"]
    D --> E["Compute permuted score s_kj"]
    E --> F["Importance = mean(s - s_kj), std(s - s_kj)"]
```

### MDI vs. Permutation Importance on Correlated Features
When two features $X_0$ and $X_2$ are strongly correlated (e.g., $X_2 \approx 0.98 X_0 + \epsilon$):
- **MDI:** Splits credit across both features during tree construction, often giving both artificially moderate-to-high impurity reductions (and inflating whichever has slightly more unique values).
- **Permutation Importance:** Because $X_0$ and $X_2$ carry redundant signal, shuffling $X_0$ alone still leaves $X_2$ intact for the model to rely on—so **both** features can show *artificially depressed* permutation importance (splitting or masking their true combined contribution).
- **Fix:** Group correlated features via hierarchical clustering on Spearman rank correlation (or drop/combine redundant features) before interpreting permutation importance.

---

## 4. Interfaces & Abstractions (`ml_toolkit/explain.py`)
All explainability helpers in this track live in `ml_toolkit/explain.py` (verified in `E:\Learning\ML-scratch` with `ruff`, `mypy`, and `pytest`). Both functions accept any scikit-learn-compatible estimator (`Any`) and return structured results without duplicating boilerplate.

```python
# ml_toolkit/explain.py
from __future__ import annotations

from typing import Any

import numpy as np
from sklearn.inspection import PartialDependenceDisplay, permutation_importance


def compute_permutation_importance(
    estimator: Any,
    X: Any,
    y: Any,
    *,
    n_repeats: int = 5,
    seed: int = 42,
) -> dict[str, np.ndarray]:
    res = permutation_importance(estimator, X, y, n_repeats=n_repeats, random_state=seed)
    return {
        "importances_mean": res.importances_mean,
        "importances_std": res.importances_std,
    }


def compute_pdp_values(estimator: Any, X: Any, features: list[int]) -> Any:
    return PartialDependenceDisplay.from_estimator(estimator, X, features=features)
```

---

## 5. Minimal Verified Example
> **Setup:** Calls `compute_permutation_importance` from `ml_toolkit/explain.py` on a `RandomForestClassifier` where feature `2` is a near-duplicate of informative feature `0` (`X[:, 2] = 0.98 * X[:, 0] + noise`).

```python
# verify_explain_perm.py
import numpy as np
from sklearn.datasets import make_classification
from sklearn.ensemble import RandomForestClassifier
from sklearn.model_selection import train_test_split
from ml_toolkit.explain import compute_permutation_importance

X, y = make_classification(n_samples=200, n_features=4, n_informative=2, random_state=42)
X[:, 2] = X[:, 0] * 0.98 + np.random.default_rng(42).normal(0, 0.05, size=200)
X_tr, X_te, y_tr, y_te = train_test_split(X, y, test_size=0.3, random_state=42)

clf = RandomForestClassifier(n_estimators=50, random_state=42).fit(X_tr, y_tr)
res = compute_permutation_importance(clf, X_te, y_te, n_repeats=5, seed=42)
print("MDI:", np.round(clf.feature_importances_, 4))
print("Perm mean:", np.round(res["importances_mean"], 4))
print("Perm std:", np.round(res["importances_std"], 4))
```

**Observed Output (scratch-verified):**
```text
MDI: [0.3433 0.1237 0.3764 0.1566]
Perm mean: [0.2    0.0367 0.14   0.04  ]
Perm std: [0.0459 0.0267 0.0523 0.0271]
```
Notice how MDI assigns noisy/redundant features (`1`, `3`) `0.1237` and `0.1566` on the training set, whereas held-out permutation importance drops them to `0.0367` and `0.0400` (with large relative standard deviations), while splitting the correlated pair `(0, 2)` across `0.20` and `0.14`.

---

## 6. Edge Cases & Pitfalls

| Pitfall / Mistake | Why It Happens | Symptom / Failure | Fix |
| :--- | :--- | :--- | :--- |
| **Running on `X_train` instead of `X_test`** | Overfit models memorize training noise | Noise features appear highly important | Always pass held-out validation/test data to `compute_permutation_importance` |
| **Ignoring correlated features** | Redundant feature masks drop when partner is shuffled | Crucial correlated features rank near zero | Cluster features (Spearman correlation) and keep one representative or permute groups |
| **Permuting inside a `Pipeline` vs. raw features** | Shuffling pre-encoded columns splits one-hot categorical importance across levels | Categorical importance fragmented into $k$ dummy columns | Pass the full `Pipeline` and raw `DataFrame` to `permutation_importance` so whole categorical columns are shuffled |
| **Too few repeats (`n_repeats=1`)** | Single random shuffle has high variance on small test sets | Unstable feature rankings across seeds | Use `n_repeats >= 5` (10–30 for small validation sets) and inspect `importances_std` |

---

## 7. Best Practices
- Always compute permutation importance on **held-out data** (`X_val` or `X_test`), never on `X_train`.
- Pass a **complete `Pipeline`** (preprocessing + estimator) when your dataset has categorical or multi-column transformers so shuffling operates on raw business features.
- Inspect `importances_std` alongside `importances_mean`: any feature whose `mean - 2 * std <= 0` is indistinguishable from noise on that split.
- Check for **collinearity first** (variance inflation factor or Spearman clustering) so correlated pairs are not mistakenly pruned as "unimportant".

---

## 8. When to Use & Comparison

| Option | Best For | Avoid When | Trade-Off |
| :--- | :--- | :--- | :--- |
| **Permutation Importance** | Model-agnostic, held-out global ranking tied to any metric | Features are heavily collinear without grouping; need per-row local explanations | $O(p \cdot n_{\text{repeats}})$ predict calls; splits/masks correlated credit |
| **Tree MDI (`feature_importances_`)** | Zero-cost quick sanity check on tree ensembles with low-cardinality features | High-cardinality features, continuous noise, or overfit trees | Instant, but training-set only and cardinality-biased |
| **SHAP (`mean(|phi_i|)`)** | Consistent global + local attributions | Need metric-specific drop (e.g., PR-AUC drop) | Satisfies game-theoretic consistency; slower for non-tree models |

---

## 9. Production Notes (Caching, Queues & Observability)
- **Caching:** Store computed permutation importance dictionaries alongside model evaluation artifacts in your experiment registry; there is no reason to recompute them per request.
- **Background Work:** Run `compute_permutation_importance` in a post-training CI/CD evaluation job (with `n_jobs=-1` when calling `sklearn.inspection.permutation_importance` directly on large datasets).
- **Telemetry:** Track top-10 feature importance ranks across retraining cycles; sudden rank inversions (especially an ID or timestamp jumping to #1) signal upstream schema drift or target leakage.

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Why should permutation importance be computed on held-out test data rather than training data?</summary>

- **Concise Answer:** On training data, an overfit model can rely on pure noise features to memorize labels, so shuffling those noise features degrades training accuracy and makes them look important. Held-out data measures whether shuffling a feature actually harms *generalization*.
- **Go Deeper:** A feature that has high training importance and zero/negative test importance is a classic signature of overfitting.
- **Common Trap:** Reporting `clf.feature_importances_` (MDI) or training-set permutation importance in a feature-selection pipeline, which keeps noisy features.
</details>

<details>
<summary>2. [Intermediate] Why does tree MDI bias toward high-cardinality features, and how does permutation importance solve this?</summary>

- **Concise Answer:** MDI sums training impurity reductions across all splits; high-cardinality continuous or ID-like features offer far more candidate split thresholds, giving greedy tree builders more chances to reduce training impurity by chance. Permutation importance evaluates score drop on held-out data, where memorizing noise does not help.
- **Go Deeper:** Even a random uniform float column can rank above a binary signal feature in MDI.
- **Common Trap:** Assuming `RandomForestClassifier.feature_importances_` is an unbiased measure of predictive power.
</details>

<details>
<summary>3. [Intermediate] What happens to permutation importance when two features are strongly correlated?</summary>

- **Concise Answer:** Both features can show artificially low permutation importance. When you shuffle feature A, the model still has access to correlated feature B, so the validation score drops far less than if the underlying signal were truly removed.
- **Go Deeper:** In linear models, collinearity splits weights; in trees, random feature subsampling (`max_features`) splits splits across A and B, and permutation importance underestimates both.
- **Common Trap:** Dropping both correlated features because both have low permutation importance, destroying model performance.
</details>

<details>
<summary>4. [Advanced] Why can permutation importance create unrealistic out-of-distribution samples?</summary>

- **Concise Answer:** Shuffling column $j$ independently breaks its joint distribution with all other columns $X_{-j}$, evaluating the model on impossible combinations (e.g., `age=5, income=250k`).
- **Go Deeper:** Conditional permutation importance (permuting $X_j$ within strata of correlated features) mitigates this at higher computational cost.
- **Common Trap:** Treating permutation importance as causal feature effect rather than sensitivity of the fitted function $f(x)$ under marginal perturbation.
</details>

<details>
<summary>5. [Basic] What does a negative permutation importance value mean?</summary>

- **Concise Answer:** It means shuffling that feature slightly *improved* the held-out validation score by chance—indicating the feature carries no useful generalization signal (or is hurting generalization) on that split.
- **Go Deeper:** Check `importances_mean` relative to `importances_std`; small negative values within noise are expected for irrelevant features.
- **Common Trap:** Interpreting a negative value as "the feature is negatively correlated with the target" (directionality is not what permutation importance measures).
</details>

---

## 11. Practice Exercises

<details>
<summary>Exercise 1: Detect Overfit Noise Features with `compute_permutation_importance`</summary>

- **Task:** Given a `RandomForestClassifier` with `max_depth=None` trained on 100 rows and 20 features (only 2 informative), compare `clf.feature_importances_` vs. `compute_permutation_importance(clf, X_test, y_test)`. What pattern do you expect?
- **Solution:**
```text
MDI (feature_importances_) will spread non-zero importance across many of the 18 noise features used to overfit the 100 training rows.
Held-out permutation importance will concentrate positive mean drops on the 2 informative features, while the 18 noise features cluster near 0 (or slightly negative) with std >= |mean|.
```
</details>

---

## 12. Summary & Cheat Sheet
- **Toolkit Call:** `compute_permutation_importance(estimator, X_test, y_test, n_repeats=5, seed=42)`.
- **Always:** Evaluate on held-out data; pass full `Pipeline` for raw-column importance; inspect `importances_std`.
- **Correlated Features:** Both MDI and permutation importance distort correlated pairs—cluster correlated features before pruning.

---

## 13. Further Reading
- [scikit-learn User Guide: Permutation Feature Importance](https://scikit-learn.org/stable/modules/permutation_importance.html)
- [Breiman (2001): Random Forests (Permutation Importance & OOB)](https://link.springer.com/article/10.1023/A:1010933404324)

---

**Navigation:** [Prev: Module Index](./README.md) | [Module Index](./README.md) | [Next: 01 SHAP](./01-shap.md)
