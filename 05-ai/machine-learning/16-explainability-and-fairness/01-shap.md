# SHAP (SHapley Additive exPlanations)

> Game-theoretic local and global feature attributions that decompose any individual prediction into additive feature contributions summing exactly to the difference from the baseline expectation.

| Metadata | Value |
| :--- | :--- |
| **Level** | Intermediate–Advanced |
| **Prerequisites** | [00 Permutation Importance](./00-permutation-importance.md), [Module 14: Evaluation Toolkit](../14-evaluation-toolkit/README.md) |
| **Time to Read** | 16 minutes |
| **Status** | Complete (`SHAP 0.54.1` live calls unverified: `shap` not installed in local scratch env) |
| **Version Baseline** | Python 3.14.0, SHAP 0.54.1 (upstream) |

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
- **Definition:** SHAP (Lundberg & Lee, 2017) assigns each feature $i \in \{1, \dots, p\}$ an attribution $\phi_i(x)$ for a specific prediction $f(x)$ using cooperative game theory's Shapley values, satisfying:
  $$\phi_0 + \sum_{i=1}^{p} \phi_i(x) = f(x)$$
  where $\phi_0 = \mathbb{E}[f(X)]$ is the expected model output over a background dataset.
- **Problem Statement:** Global metrics (like permutation importance) tell you which features matter *on average*, not *why* a specific loan application was declined or a patient was flagged high-risk. Heuristic local methods (like LIME) lack uniqueness and can violate consistency when a model changes.
- **Real-World Relevance:** Regulated domains (credit scoring, healthcare triage, insurance underwriting) require per-prediction adverse-action reason codes, and ML engineers use aggregated $|\phi_i|$ values to debug leakage and spurious correlations.

---

## 2. Core Concepts
- **Key Terms & Invariants:**

| Term / Axiom | Meaning | Why It Matters |
| :--- | :--- | :--- |
| **Local Accuracy (Additivity)** | $\phi_0 + \sum_{i=1}^p \phi_i(x) = f(x)$ | Guarantees attributions reconcile to the exact model output (in margin/log-odds or probability space). |
| **Missingness** | Absent features ($x_i$ not in coalition) get $\phi_i = 0$ | Prevents uninvolved features from receiving credit. |
| **Consistency** | If $f'$ increases feature $i$'s marginal contribution in all coalitions, $\phi_i(f') \ge \phi_i(f)$ | Fixes MDI's inconsistency bug where a feature used more strongly can get lower importance. |
| **Background Dataset** | Reference sample $X_{\text{bg}}$ used to marginalize "missing" features | Defines $\phi_0 = \mathbb{E}_{X_{\text{bg}}}[f(X)]$ and the reference distribution. |

- **Mental Model:** Imagine $p$ features as players collaborating to produce a payout $f(x) - \phi_0$. A feature's Shapley value $\phi_i$ is its **average marginal contribution** across all $p!$ possible orders in which features can join the coalition.

---

## 3. How It Works Internally
Exact Shapley computation requires evaluating $2^p$ feature subsets, which is exponential in $p$. SHAP provides model-specific fast paths and a model-agnostic approximation:

```mermaid
flowchart TD
    A[Trained Model f + Background X_bg] --> B{Model Family?}
    B -->|Linear / GLM| C["LinearSHAP: O(p) closed form"]
    B -->|Trees: RF / XGBoost / LightGBM| D["TreeSHAP: O(T * L * D^2) polynomial"]
    B -->|Any Black-Box f| E["KernelSHAP: weighted LIME regression"]
    C --> F["phi_0 + sum(phi_i) = f(x)"]
    D --> F
    E --> F
```

1. **LinearSHAP (`shap.LinearExplainer`):**
   - For a linear model $f(x) = w_0 + \sum_{i=1}^p w_i x_i$, assuming feature independence:
     $$\phi_i(x) = w_i (x_i - \mathbb{E}[X_i])$$
   - Runs in $O(p)$ time; with correlated features, `feature_perturbation="correlation_dependent"` accounts for covariance.
2. **TreeSHAP (`shap.TreeExplainer`):**
   - Exploits the recursive structure of decision trees to track the proportion of all subsets flowing down each branch simultaneously.
   - Reduces complexity from $O(T L 2^p)$ to $O(T L D^2)$ where $T$ is number of trees, $L$ is max leaves, and $D$ is max depth.
   - Two perturbation modes:
     - `tree_path_dependent` (default when `data=None`): estimates conditional expectations using node sample counts stored in the tree.
     - `interventional` (`data=X_bg`): breaks feature correlations by marginalizing over `X_bg`, matching causal intervention semantics.
3. **KernelSHAP (`shap.KernelExplainer`):**
   - Model-agnostic weighted linear regression on binary coalition masks $z' \in \{0, 1\}^p$ using the SHAP kernel weight:
     $$\pi_{x'}(z') = \frac{p - 1}{\binom{p}{|z'|} \, |z'| \, (p - |z'|)}$$
   - Slowest ($O(\text{nsamples} \cdot \text{predict cost})$) and introduces Monte Carlo variance, but works on any `predict` or `predict_proba` callable (e.g., SVMs, MLPs, ensembles).

---

## 4. Interfaces & Abstractions
- **Toolkit Boundary:** `ml_toolkit/explain.py` (documented in [00 Permutation Importance](./00-permutation-importance.md)) handles scikit-learn-native global explanations (`compute_permutation_importance`, `compute_pdp_values`).
- **SHAP Interface (`shap` 0.54.1):**
  - `shap.Explainer(model, masker)` is the unified factory that dispatches to `TreeExplainer`, `LinearExplainer`, or `ExactExplainer`/`PermutationExplainer`/`KernelExplainer` based on model type.
  - Returns a `shap.Explanation` object with `.values` (shape `(n_samples, p)` or `(n_samples, p, n_classes)`), `.base_values` ($\phi_0$), and `.data`.

---

## 5. Minimal Verified Example
> **Verification Note:** `shap 0.54.1` is **unverified (shap not installed in local scratch env)** per `ML_FACTS.md`. The snippet below follows the verified `shap 0.54.1` API; do not run it in `E:\Learning\ML-scratch` without installing `shap`.

```python
# shap_explainer_example.py (unverified: shap 0.54.1 not installed in local scratch env)
import numpy as np
import shap

# 1. TreeSHAP on a fitted tree ensemble (e.g., RandomForest / XGBoost / LightGBM)
tree_explainer = shap.TreeExplainer(fitted_tree_model, data=X_background)
shap_values = tree_explainer(X_test[:5])

# Verify additivity invariant: phi_0 + sum(phi_i) == f(x)
reconstructed = shap_values.base_values + shap_values.values.sum(axis=1)
assert np.allclose(reconstructed, fitted_tree_model.predict(X_test[:5]), atol=1e-5)

# 2. LinearSHAP on a fitted linear model
linear_explainer = shap.LinearExplainer(fitted_linear_model, X_background)
linear_shap = linear_explainer(X_test[:5])

# 3. KernelSHAP on any black-box callable (e.g., SVC with probability=True)
kernel_explainer = shap.KernelExplainer(fitted_svc.predict_proba, shap.sample(X_background, 50))
kernel_shap = kernel_explainer.shap_values(X_test[:5], nsamples=200)
```

**Observed Output:**
```text
unverified (shap not installed in local scratch env)
```

---

## 6. Edge Cases & Pitfalls

| Pitfall / Mistake | Why It Happens | Symptom / Failure | Fix |
| :--- | :--- | :--- | :--- |
| **Margin vs. probability mismatch** | `TreeExplainer` for XGBoost/LightGBM defaults to raw log-odds (`model_output="raw"`), not probabilities | `base_values + sum(values)` does not equal `predict_proba` | Check `model_output="probability"` (requires `data=X_bg`) or compare against `predict(..., output_margin=True)` |
| **Unrealistic coalitions with correlated features** | Interventional SHAP samples marginal $X_j$ independently of $X_i$ | Explanations attribute credit to impossible feature combinations (e.g., `pregnant=1, sex=male`) | Use `tree_path_dependent` for observational credit, or group correlated features |
| **Using full `X_train` as `KernelExplainer` background** | KernelSHAP evaluates the model `nsamples * len(X_bg)` times per instance | Explanation takes minutes per row | Summarize background with `shap.sample(X_train, 50)` or `shap.kmeans(X_train, 20)` |
| **Explaining uncalibrated scores as probabilities** | Tree ensembles output raw margins or uncalibrated scores | Stakeholders misread $\phi_i = +0.4$ as $+40\%$ probability | Calibrate first (see [Module 13: Postprocessing Toolkit](../13-postprocessing-toolkit/README.md)) or label units clearly |

---

## 7. Best Practices
- Always assert the additivity invariant (`base_values + values.sum(axis=1) == model_output`) in unit tests so margin vs. probability mismatches are caught immediately.
- Use `TreeExplainer` for tree models and `LinearExplainer` for linear models; reserve `KernelExplainer` strictly for non-tree, non-linear black-box models.
- Pass a representative, leak-free `X_background` (50–200 rows sampled from `X_train`) and store its summary alongside the model artifact for reproducible explanations.
- Report **global SHAP importance** as `np.abs(shap_values.values).mean(axis=0)` on a held-out validation/test set, not on training data.

---

## 8. When to Use & Comparison

| Option | Best For | Avoid When | Trade-Off |
| :--- | :--- | :--- | :--- |
| **TreeSHAP** | Exact, fast local & global attributions on RF/XGBoost/LightGBM | Non-tree models | Exact in $O(T L D^2)$; interventional vs. path-dependent semantics differ on correlated features |
| **LinearSHAP** | Closed-form attributions on Ridge/Lasso/LogisticRegression | Non-linear models | Instant $O(p)$, but requires `feature_perturbation` choice under collinearity |
| **KernelSHAP** | Any black-box model (`SVC`, `MLP`, custom ensembles) | High-dimensional data ($p > 100$) or strict latency SLAs | Model-agnostic, but slow and noisy without large `nsamples` |
| **Permutation Importance** | Fast global feature ranking tied to a chosen metric (ROC-AUC, RMSE) | Per-prediction local explanations | Zero local breakdown; splits credit among correlated features |

---

## 9. Production Notes (Caching, Queues & Observability)
- **Caching:** Cache background summaries (`shap.kmeans` centroids) at startup and cache `shap_values` for repeated entity IDs in Redis with a model-version-scoped key (`shap:<model_version>:<entity_hash>`).
- **Background Work:** Compute batch SHAP summaries and KernelSHAP explanations asynchronously via a worker queue; keep synchronous online inference focused on `predict_proba` unless regulatory SLAs require inline reason codes (where `TreeExplainer` typically adds <5 ms per row).
- **Telemetry:** Log explanation latency, `additivity_max_error`, and drift in mean $|\phi_i|$ across top-5 features to detect silent concept drift.

---

## 10. Interview Questions

<details>
<summary>1. [Basic] What does the SHAP additivity property mean mathematically and practically?</summary>

- **Concise Answer:** Additivity (local accuracy) states that for any instance $x$, the baseline prediction $\phi_0 = \mathbb{E}[f(X)]$ plus the sum of all feature SHAP values $\sum_{i=1}^p \phi_i(x)$ equals the model's exact prediction $f(x)$. Practically, it guarantees a complete, lossless accounting of why $f(x)$ deviated from the average prediction.
- **Go Deeper:** In binary classification, $f(x)$ is often the log-odds (margin) rather than probability, so $\phi_i$ are additive in log-odds space unless `model_output="probability"` is specified.
- **Common Trap:** Summing `shap_values` from a tree model and comparing them to `predict_proba(x)[:, 1]` instead of raw margins, causing an apparent additivity failure.
</details>

<details>
<summary>2. [Intermediate] How do TreeSHAP, LinearSHAP, and KernelSHAP differ in complexity and assumptions?</summary>

- **Concise Answer:** LinearSHAP computes $\phi_i = w_i(x_i - \mathbb{E}[X_i])$ in $O(p)$ time. TreeSHAP exploits tree structure to compute exact Shapley values in $O(T L D^2)$ polynomial time. KernelSHAP is model-agnostic and approximates Shapley values via weighted linear regression over sampled coalitions.
- **Go Deeper:** `TreeExplainer` supports `tree_path_dependent` (fast, uses training node counts, respects feature correlations along tree paths) and `interventional` (marginalizes over an explicit background dataset, breaking correlations).
- **Common Trap:** Using `KernelExplainer` on an XGBoost model—it is orders of magnitude slower and introduces sampling variance when `TreeExplainer` gives exact values.
</details>

<details>
<summary>3. [Intermediate] Why is TreeSHAP preferred over MDI (`feature_importances_`) for tree ensembles?</summary>

- **Concise Answer:** MDI measures training-set impurity reduction and is biased toward high-cardinality numerical features and suffers from inconsistency. SHAP satisfies consistency and local accuracy, and can be evaluated on held-out test data.
- **Go Deeper:** Consistency means that if a model changes so a feature contributes more in every coalition, its attribution cannot decrease—an axiom MDI violates.
- **Common Trap:** Computing SHAP on training data and claiming it reflects generalization importance; always compute global $|\phi_i|$ on held-out data.
</details>

<details>
<summary>4. [Advanced] What is the difference between interventional and observational (path-dependent) SHAP under correlated features?</summary>

- **Concise Answer:** Interventional SHAP breaks feature correlations by sampling absent features from their marginal distribution $P(X_S)$, attributing credit only to features the model explicitly uses. Observational/conditional SHAP samples from $P(X_S \mid X_{\bar{S}} = x_{\bar{S}})$, which can assign non-zero credit to an unused feature that is correlated with a used feature.
- **Go Deeper:** Interventional SHAP is true to the model ("what did the model's code actually read?"), whereas conditional SHAP is true to the data ("what information does this feature carry in the real world?").
- **Common Trap:** Using interventional SHAP on impossible out-of-distribution combinations without realizing it, or using conditional SHAP and assuming a zero-weight feature in the model will get $\phi_i = 0$.
</details>

<details>
<summary>5. [Advanced] How do you choose and size the background dataset for KernelSHAP in production?</summary>

- **Concise Answer:** Pass a representative sample of 50–200 rows (via `shap.sample` or `shap.kmeans` weighted centroids) drawn strictly from the training distribution. Larger backgrounds scale runtime linearly without meaningfully improving $\phi_0$ stability.
- **Go Deeper:** The choice of background defines the counterfactual baseline $\phi_0$; for example, in credit adverse action, using approved applicants as the background answers "why wasn't this applicant approved?" rather than "why are they different from the average applicant?".
- **Common Trap:** Passing the entire 100k-row training set to `KernelExplainer`, causing severe latency timeouts.
</details>

---

## 11. Practice Exercises

<details>
<summary>Exercise 1: Verify SHAP Additivity & Choose the Right Explainer</summary>

- **Task:** You have a `HistGradientBoostingClassifier` trained on 20 tabular features (200k rows) and an `MLPClassifier` trained on the same data. Which SHAP explainer should you use for each, and how do you unit-test that explanations match `predict_proba`?
- **Solution:**
```text
1. HistGradientBoostingClassifier -> shap.TreeExplainer(model, data=X_bg, model_output="probability").
2. MLPClassifier -> shap.KernelExplainer(model.predict_proba, shap.kmeans(X_train, 50)).
3. Unit test: assert np.allclose(exp.base_values + exp.values.sum(axis=1), model.predict_proba(X_test)[:, 1], atol=1e-4).
```
</details>

---

## 12. Summary & Cheat Sheet
- **Core Equation:** $\phi_0 + \sum_{i=1}^p \phi_i(x) = f(x)$ (exact additivity).
- **Explainer Selection:** `LinearExplainer` (linear) $\to$ `TreeExplainer` (trees) $\to$ `KernelExplainer` (black-box).
- **Global Importance:** Mean absolute SHAP $|\phi_i|$ over held-out test rows.
- **Watch Out:** Always align explanation space (raw log-odds vs. probability) and summarize background datasets for `KernelExplainer`.

---

## 13. Further Reading
- [SHAP Official Documentation (0.54.1)](https://shap.readthedocs.io/en/latest/)
- [Lundberg & Lee (2017): A Unified Approach to Interpreting Model Predictions](https://arxiv.org/abs/1705.07874)
- [Lundberg et al. (2020): From Local Explanations to Global Understanding with Explainable AI for Trees (TreeSHAP)](https://www.nature.com/articles/s42256-019-0138-9)

---

**Navigation:** [Prev: 00 Permutation Importance](./00-permutation-importance.md) | [Module Index](./README.md) | [Next: 02 PDP and ICE](./02-pdp-and-ice.md)
