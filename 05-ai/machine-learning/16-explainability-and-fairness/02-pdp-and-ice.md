# Partial Dependence Plots (PDP) & Individual Conditional Expectation (ICE)

> Visualizing marginal and per-instance feature-response curves with `compute_pdp_values`, while avoiding heterogeneity masking and out-of-distribution extrapolation.

| Metadata | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [00 Permutation Importance](./00-permutation-importance.md), [01 SHAP](./01-shap.md) |
| **Time to Read** | 14 minutes |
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
  - **Partial Dependence Plot (PDP):** Shows the *average* marginal effect of one or two target features $X_S$ on the predicted outcome by marginalizing over the remaining features $X_C$:
    $$\hat{f}_S(x_S) = \frac{1}{n} \sum_{i=1}^{n} \hat{f}(x_S, x_C^{(i)})$$
  - **Individual Conditional Expectation (ICE):** Plots the individual curve $\hat{f}(x_S, x_C^{(i)})$ for each sample $i$ separately instead of averaging them.
- **Problem Statement:** Feature importance rankings tell you *how much* a feature matters, not *how* predictions change as the feature increases (linear, monotonic, U-shaped, or thresholded).
- **Real-World Relevance:** Credit risk teams use PDP/ICE to verify monotonicity constraints (e.g., higher debt-to-income never lowers predicted default risk) and to spot non-linear tipping points in pricing or churn models.

---

## 2. Core Concepts
- **Key Terms & Invariants:**

| Term | Meaning | Diagnostic Power |
| :--- | :--- | :--- |
| **PDP Curve** | Mean of all ICE curves at each grid point $x_S$ | Shows global average trend; easy to read |
| **ICE Curves** | One curve per instance $i$ across the grid of $x_S$ | Reveals heterogeneous effects and interactions |
| **Centered ICE (c-ICE)** | Subtracts each curve's starting value $\hat{f}(x_S^{\min}, x_C^{(i)})$ | Isolates slope differences from baseline vertical offsets |
| **2D PDP** | Grid over $(X_a, X_b)$ | Visualizes pairwise feature interactions |

- **Mental Model:** Imagine taking 200 customers, forcing *every* customer's `interest_rate` to 3%, 4%, ..., 12% while keeping their other attributes fixed, and recording the model's predictions. Plotting all 200 trajectories gives ICE; averaging them at each rate gives the PDP.

---

## 3. How It Works Internally
```mermaid
flowchart LR
    A["Grid values for feature S (e.g., 5th–95th percentile)"] --> B["For each row i in X, overwrite X_i[S] = grid_val"]
    B --> C["Predict f_hat(grid_val, X_C^i)"]
    C --> D["Individual rows = ICE curves"]
    D --> E["Average across all n rows = PDP curve"]
```

1. **Averaging Masks Heterogeneous Effects:** Suppose half the population has a $+0.4$ slope with feature $X_1$ (when $X_2 = 1$) and the other half has a $-0.4$ slope (when $X_2 = 0$). Their average (the **PDP**) is a **flat horizontal line at 0**, falsely implying $X_1$ has no effect! Overlaying **ICE** curves immediately reveals the diverging slopes.
2. **Extrapolation Risk:** Because PDP/ICE overwrites $X_S$ across its full grid while holding $X_C^{(i)}$ fixed, it evaluates the model in **empty, unrealistic regions** of feature space whenever $X_S$ and $X_C$ are correlated (e.g., `sqft = 4000` paired with `bedrooms = 1`). Tree and neural models can behave unpredictably in sparse regions with zero training support.

---

## 4. Interfaces & Abstractions
- **Toolkit Helper:** `compute_pdp_values(estimator, X, features)` in [`ml_toolkit/explain.py`](./00-permutation-importance.md#4-interfaces--abstractions-ml_toolkitexplainpy) wraps `sklearn.inspection.PartialDependenceDisplay.from_estimator`.
- **Extending to ICE:** `PartialDependenceDisplay.from_estimator(..., kind="both")` (or `kind="individual"`) overlays ICE lines behind the average PDP curve; `centered=True` renders centered ICE.

---

## 5. Minimal Verified Example
> **Setup:** Uses `compute_pdp_values` from `ml_toolkit/explain.py` ([00 Permutation Importance](./00-permutation-importance.md)).

```python
# verify_pdp.py
from sklearn.datasets import make_classification
from sklearn.ensemble import RandomForestClassifier
from sklearn.model_selection import train_test_split
from ml_toolkit.explain import compute_pdp_values

X, y = make_classification(n_samples=200, n_features=4, n_informative=2, random_state=42)
X_tr, X_te, y_tr, y_te = train_test_split(X, y, test_size=0.3, random_state=42)

clf = RandomForestClassifier(n_estimators=50, random_state=42).fit(X_tr, y_tr)
pdp = compute_pdp_values(clf, X_te, features=[0, 1])
print("PDP grid0 len:", len(pdp.pd_results[0]["grid_values"][0]), "avg shape:", pdp.pd_results[0]["average"].shape)
```

**Observed Output (scratch-verified):**
```text
PDP grid0 len: 60 avg shape: (1, 60)
```

---

## 6. Edge Cases & Pitfalls

| Pitfall / Mistake | Why It Happens | Symptom / Failure | Fix |
| :--- | :--- | :--- | :--- |
| **Flat PDP hiding strong interaction** | Positive and negative ICE slopes cancel out in the mean | Feature appears irrelevant despite high importance | Plot `kind="both"` (PDP + ICE) or `centered=True` |
| **Correlated feature extrapolation** | Grid forces impossible $(X_S, X_C)$ pairs outside training manifold | Wild spikes or flat plateaus at grid extremes | Restrict `percentiles=(0.05, 0.95)`, inspect data rug ticks, or use **ALE** (Accumulated Local Effects) |
| **Runtime explosion on large $n$** | Complexity is $O(n \cdot G)$ model predictions for grid size $G$ | Slow plotting on 500k-row datasets | Subsample `X` (e.g., 1,000–2,000 stratified rows) before calling `compute_pdp_values` |
| **Reading PDP as causal** | PDP measures model response $\hat{f}$, not real-world intervention | Mistaking correlated proxy response for causal lever | Treat PDP/ICE strictly as model-behavior diagnostics |

---

## 7. Best Practices
- Always pair PDP with **ICE** (`kind="both"`) or **centered ICE** (`centered=True`) when checking for feature interactions.
- Display **rug plots** (deciles of the feature's actual distribution) on the x-axis so stakeholders see where data support is dense vs. extrapolated.
- Keep `percentiles=(0.05, 0.95)` (scikit-learn's default) to avoid extreme-outlier grid stretching.
- Subsample large test sets to ~1,000–2,000 rows for fast, clean ICE plots.

---

## 8. When to Use & Comparison

| Option | Best For | Avoid When | Trade-Off |
| :--- | :--- | :--- | :--- |
| **PDP** | Clean global average trend of 1–2 features | Strong interactions (heterogeneity) or heavy feature correlation | Easy to read, but hides cancelling effects and extrapolates |
| **ICE (and c-ICE)** | Detecting heterogeneous slopes and interactions | High-correlation extrapolation without support check | Reveals interactions, but visually cluttered if $n > 500$ without subsampling |
| **ALE (Accumulated Local Effects)** | Correlated tabular features where extrapolation breaks PDP | Need simple per-instance trajectories | Avoids out-of-distribution extrapolation, but integrates local windows (harder to explain) |
| **SHAP Dependence Plot** | Feature value vs. $\phi_i$ colored by top interacting feature | Need fixed-grid counterfactual curve | No synthetic grid extrapolation; shows observed data distribution directly |

---

## 9. Production Notes (Caching, Queues & Observability)
- **Caching:** Pre-compute PDP/ICE grid arrays (`grid_values`, `average`) during offline model validation and store them as JSON/SVG artifacts in your model registry.
- **Background Work:** Generate 1D/2D PDP reports asynchronously in post-training evaluation pipelines; never compute PDP grids on the inference hot path.
- **Telemetry:** Compare PDP curve shapes across model versions (e.g., monotonicity violations or sudden sign flips) as an automated model-governance gate.

---

## 10. Interview Questions

<details>
<summary>1. [Basic] How can a feature have high permutation importance yet a completely flat PDP curve?</summary>

- **Concise Answer:** When a feature has strong **heterogeneous (interaction) effects**—for example, increasing the prediction for half the samples and decreasing it by the same amount for the other half—averaging the ICE curves produces a flat PDP line near zero, even though the feature strongly drives predictions.
- **Go Deeper:** Plotting ICE (`kind="both"`) or centered ICE (`centered=True`) immediately exposes the diverging slopes.
- **Common Trap:** Concluding from a flat PDP alone that the feature is unused by the model.
</details>

<details>
<summary>2. [Intermediate] Why does PDP/ICE suffer from extrapolation risk on correlated features?</summary>

- **Concise Answer:** PDP holds all other features $X_C$ fixed while sweeping $X_S$ across its entire marginal range. When $X_S$ and $X_C$ are correlated, this creates synthetic combinations outside the training distribution where the model has never seen data and may output erratic predictions.
- **Go Deeper:** Accumulated Local Effects (ALE) fixes this by averaging differences over small conditional intervals $[z_{k-1}, z_k]$ rather than marginalizing over the whole dataset.
- **Common Trap:** Trusting PDP behavior at extreme tails where zero training samples exist.
</details>

<details>
<summary>3. [Intermediate] What is Centered ICE (c-ICE) and when is it better than standard ICE?</summary>

- **Concise Answer:** Centered ICE anchors every instance's curve to zero at the minimum grid point by subtracting $\hat{f}(x_S^{\min}, x_C^{(i)})$. It removes vertical baseline offsets caused by other features, making it much easier to compare slopes and spot interactions.
- **Go Deeper:** In standard ICE, wide vertical spread from other features can visually obscure whether all lines are parallel or diverging.
- **Common Trap:** Reading absolute predicted probabilities off a c-ICE y-axis (c-ICE shows *change* relative to the anchor point, not raw predictions).
</details>

<details>
<summary>4. [Basic] Why is `PartialDependenceDisplay` limited to 1 or 2 features at a time?</summary>

- **Concise Answer:** Humans cannot easily visualize 3D+ marginal surfaces, and the evaluation grid grows exponentially ($G^k$) with the number of features $k$.
- **Go Deeper:** 2D PDPs are ideal for inspecting a known top pairwise interaction discovered via SHAP or tree split co-occurrence.
- **Common Trap:** Running 2D PDPs on all $\binom{p}{2}$ pairs without filtering, wasting compute.
</details>

---

## 11. Practice Exercises

<details>
<summary>Exercise 1: Diagnose a Flat PDP Curve</summary>

- **Task:** Suppose $y = X_1 \cdot X_2$ where $X_1 \sim \text{Uniform}(-1, 1)$ and $X_2 \in \{-1, +1\}$ with equal probability. Sketch what the 1D PDP of $X_1$ looks like vs. the ICE curves of $X_1$.
- **Solution:**
```text
- ICE curves: Half the rows (X_2 = +1) have slope +1; the other half (X_2 = -1) have slope -1.
- 1D PDP: Mean of +X_1 and -X_1 is identically 0 across all X_1 (completely flat line).
- Takeaway: Always overlay ICE curves to detect cancelling interaction effects.
```
</details>

---

## 12. Summary & Cheat Sheet
- **Toolkit Call:** `compute_pdp_values(estimator, X_test, features=[0, 1])`.
- **PDP vs. ICE:** PDP = average trend; ICE = per-row curves (catches cancelling interactions).
- **Extrapolation Guard:** Use `percentiles=(0.05, 0.95)` and check rug ticks; switch to ALE or SHAP dependence under heavy collinearity.

---

## 13. Further Reading
- [scikit-learn User Guide: Partial Dependence and ICE Plots](https://scikit-learn.org/stable/modules/partial_dependence.html)
- [Molnar: Interpretable Machine Learning — PDP, ICE, and ALE](https://christophm.github.io/interpretable-ml-book/pdp.html)

---

**Navigation:** [Prev: 01 SHAP](./01-shap.md) | [Module Index](./README.md) | [Next: 03 Fairness Metrics and Checks](./03-fairness-metrics-and-checks.md)
