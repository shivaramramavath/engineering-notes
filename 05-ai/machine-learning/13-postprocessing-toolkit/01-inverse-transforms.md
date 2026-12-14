# 01. Inverse Transforms

> When targets are transformed before training (log-scaling skewed prices or integer-encoding string classes), predictions must be inverted back into domain units before evaluation or serving.

| Metadata | Value |
| :--- | :--- |
| **Level** | Beginner |
| **Prerequisites** | [00-predictions-to-outputs](./00-predictions-to-outputs.md), [03-preprocessing-toolkit](../03-preprocessing-toolkit/README.md) |
| **Time to Read** | 12 minutes |
| **Status** | Complete |
| **Version Baseline** | Python `3.14.0`, scikit-learn `1.9.1`, NumPy `2.4.6` |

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
- **Definition:** An inverse transform maps model predictions from the *training target space* (e.g., $\log(1 + y)$ or `{0, 1, 2}`) back to the *original domain* (e.g., USD or `['churn', 'retained', 'upsell']`).
- **Problem Statement:** Right-skewed regression targets (house prices, latency, revenue) are commonly trained on $z = \log(1 + y)$ so MSE optimizes relative error. Similarly, classifiers require integer class IDs. Returning $z = 6.91$ or class `2` to a user is meaningless—and evaluating RMSE in log-space hides dollar-scale errors.
- **Real-World Relevance:** Real estate pricing, demand forecasting, LTV prediction, and multi-class intent routing all require exact inverse mapping at serving time.

---

## 2. Core Concepts
- **Key Terms & Invariants:**
  - **`log1p` / `expm1` pair:** $\text{log1p}(y) = \ln(1 + y)$ handles $y = 0$ safely; its exact inverse is $\text{expm1}(z) = e^z - 1$.
  - **Jensen's Inequality (Retransformation Bias):** If $\hat{z} = \mathbb{E}[\ln(1 + y) \mid X]$, then $e^{\hat{z}} - 1$ estimates the **median** (assuming symmetric log-residuals), *not* the **mean** $\mathbb{E}[y \mid X]$. Because $\exp(\cdot)$ is convex, $\mathbb{E}[e^Z] > e^{\mathbb{E}[Z]}$.
  - **Duan's Smearing Estimator:** To recover an unbiased conditional mean when log-residuals $\epsilon_i = z_i - \hat{z}_i$ are i.i.d. (not necessarily normal), multiply by the smearing factor $\frac{1}{n}\sum_{i=1}^n e^{\epsilon_i}$:
    $$\hat{y}_{\text{mean}} = \left(\frac{1}{n}\sum_{i=1}^n e^{\epsilon_i}\right) e^{\hat{z}} - 1$$
  - **Label Decoding:** `LabelEncoder.inverse_transform` maps integer predictions back to canonical string labels using the exact `classes_` array learned during training.

---

## 3. How It Works Internally

```mermaid
flowchart LR
    A["Raw Target y"] -->|"np.log1p(y)"| B["Train Model in Log Space"]
    B -->|"predict(X_new)"| C["z_hat (Log Prediction)"]
    C -->|"inverse_log_transform (expm1)"| D["Median-Scale y_hat"]
    C -->|"Duan Smearing / exp(z + sigma^2/2)"| E["Mean-Scale y_hat"]
```

For classification:
1. During preprocessing, `LabelEncoder.fit(y_train)` sorts unique labels lexicographically and assigns `0, 1, ..., K-1`.
2. At inference, `decode_labels(encoded, encoder)` indexes `encoder.classes_[encoded]`, returning a NumPy array of original string/object labels.

---

## 4. Interfaces & Abstractions
- **Toolkit Helpers:** [`ml_toolkit/postprocess.py`](./00-predictions-to-outputs.md#2-verified-toolkit-implementation)
  - `inverse_log_transform(y_log: np.ndarray) -> np.ndarray` (wraps `np.expm1`)
  - `decode_labels(encoded: np.ndarray, encoder: LabelEncoder) -> np.ndarray`
- **Alternative in scikit-learn:** `TransformedTargetRegressor(regressor=..., func=np.log1p, inverse_func=np.expm1)` automates forward/inverse target transforms inside a single estimator.

---

## 5. Minimal Verified Example
> **Setup:** Uses `inverse_log_transform` and `decode_labels` from [`ml_toolkit/postprocess.py`](./00-predictions-to-outputs.md#2-verified-toolkit-implementation).

```python
import numpy as np
from sklearn.preprocessing import LabelEncoder
from ml_toolkit.postprocess import decode_labels, inverse_log_transform

y_log = np.log1p(np.array([100.0, 250.0, 1000.0]))
y_rec = inverse_log_transform(y_log)

le = LabelEncoder().fit(["churn", "retained", "upsell"])
decoded = decode_labels(np.array([0, 2, 1]), le)
print(np.round(y_rec, 2).tolist(), decoded.tolist())
```

**Observed Output (scratch-verified):**
```text
[100.0, 250.0, 1000.0] ['churn', 'upsell', 'retained']
```

---

## 6. Edge Cases & Pitfalls

| Pitfall / Mistake | Why It Happens | Symptom / Failure | Fix |
| :--- | :--- | :--- | :--- |
| **Overflow in `np.expm1`** | Unconstrained linear model predicts huge `z_hat` (e.g., `> 709` in float64) | `inf` predictions or `RuntimeWarning: overflow` | Clip `y_log` to reasonable domain bounds before `expm1` |
| **Under-predicting totals on `log1p` targets** | Jensen's inequality: `expm1(E[log(y)])` estimates median, not mean | Sum of predicted revenues is systematically 10–30% too low | Apply Duan's smearing factor or $\exp(\hat{z} + \hat{\sigma}^2 / 2)$ |
| **Refitting `LabelEncoder` on test/prod** | Creating a new `LabelEncoder()` at inference | Label mapping scrambles (`0` becomes `'upsell'` instead of `'churn'`) | Persist the fitted `LabelEncoder` with the model |
| **Evaluating metrics in log space only** | Forgetting to invert before `root_mean_squared_error` | Looks accurate on log scale while dollar errors explode on high values | Always compute business metrics after `inverse_log_transform` |

---

## 7. Best Practices
- Pair `np.log1p` with `np.expm1` (never `np.log` / `np.exp` when zeros are possible).
- Decide explicitly whether the business needs the **conditional median** (`expm1`) or **conditional mean** (Duan's smearing).
- Prefer `TransformedTargetRegressor` when you want scikit-learn pipelines to handle target inversion automatically, or call `inverse_log_transform` explicitly when you also need log-space residuals (e.g., for conformal intervals).

---

## 8. When to Use & Comparison

| Option | Best For | Avoid When | Trade-Off |
| :--- | :--- | :--- | :--- |
| **`inverse_log_transform` (`expm1`)** | Median-scale point predictions, multiplicative error | Sum/total revenue forecasting without smearing | Simple & exact inverse; underestimates mean |
| **Duan's Smearing** | Unbiased mean recovery on non-normal log residuals | Heteroscedastic residuals (variance depends on $X$) | Unbiased mean; requires storing training residual factor |
| **`TransformedTargetRegressor`** | End-to-end sklearn pipelines | Custom multi-step postprocessing on raw log outputs | Clean API; hides intermediate log-space predictions |

---

## 9. Production Notes (Caching, Queues & Observability)
- **Caching:** Stateless `expm1` and `LabelEncoder` lookups add negligible latency (< 0.1 ms) and can be run inline.
- **Telemetry:** Log both `y_pred_log` and `y_pred_domain` so sudden `inf` or clipping events trigger alerts immediately.

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Why use `np.log1p` and `np.expm1` instead of `np.log` and `np.exp`?</summary>

- **Concise Answer:** `np.log1p(y)` computes $\ln(1 + y)$, which is defined at $y = 0$ ($\ln(1) = 0$) and numerically accurate for small $y$ near zero. `np.expm1(z)` computes $e^z - 1$ as its exact inverse without catastrophic cancellation when $z \approx 0$.
- **Go Deeper:** For $y = 10^{-15}$, `np.log(1 + y)` loses precision in float64 because `1 + y` rounds to `1.0`, whereas `np.log1p(y)` preserves full precision.
- **Common Trap:** Mixing `np.log1p` during training with `np.exp` during inference, introducing a $+1$ offset on every prediction.
</details>

<details>
<summary>2. [Intermediate] Why does `expm1(y_log_pred)` systematically underpredict the total sum of a target like revenue?</summary>

- **Concise Answer:** Because $\exp(\cdot)$ is strictly convex, Jensen's inequality guarantees $\mathbb{E}[e^Z] > e^{\mathbb{E}[Z]}$ whenever $\text{Var}(Z) > 0$. `expm1(E[log(1+y)|X])` estimates the conditional median (for symmetric errors), not the conditional mean.
- **Go Deeper:** Under normal log-residuals with variance $\sigma^2$, the mean correction is $e^{\hat{z} + \sigma^2 / 2} - 1$. Without normality, use Duan's smearing estimator $\frac{1}{n}\sum e^{\epsilon_i}$.
- **Common Trap:** Assuming a model is "broken" when total predicted revenue is lower than actual total revenue, even though log-RMSE is optimal.
</details>

<details>
<summary>3. [Intermediate] What breaks if you fit a fresh `LabelEncoder` on validation or inference data?</summary>

- **Concise Answer:** `LabelEncoder` assigns integers based on the sorted unique classes present in the input. If a split is missing a class or introduces a new one, integer IDs shift silently, corrupting predictions and metrics.
- **Go Deeper:** In production, use `OrdinalEncoder(handle_unknown="use_encoded_value", unknown_value=-1)` for features, and persist the training-fitted `LabelEncoder` for target decoding.
- **Common Trap:** Passing unseen string labels to `LabelEncoder.transform` in production without catching `ValueError`.
</details>

---

## 11. Practice Exercises

<details>
<summary>Exercise 1: Quantifying Jensen's Gap</summary>

- **Task:** Simulate `z = np.random.normal(loc=5.0, scale=0.8, size=10000)` and compare `np.expm1(z.mean())` vs `np.expm1(z).mean()`. Explain the difference.
- **Solution:**
```text
expm1(z.mean()) is ~147.4 (median), whereas expm1(z).mean() is ~203.4 (mean).
The factor exp(0.8^2 / 2) = exp(0.32) ≈ 1.377 explains the ~38% gap.
```
</details>

---

## 12. Summary & Cheat Sheet
- `inverse_log_transform(y_log)` = `np.expm1(y_log)`.
- `decode_labels(encoded, encoder)` = `np.asarray(encoder.inverse_transform(encoded))`.
- `expm1` recovers the **median**; multiply by Duan's smearing factor to recover the **mean**.
- Always persist `LabelEncoder` alongside the model.

---

## 13. Further Reading
- [scikit-learn: `TransformedTargetRegressor`](https://scikit-learn.org/stable/modules/generated/sklearn.compose.TransformedTargetRegressor.html)
- [NumPy: `expm1`](https://numpy.org/doc/stable/reference/generated/numpy.expm1.html)

---

**Navigation:** [Prev: 00-predictions-to-outputs](./00-predictions-to-outputs.md) | [Module Index](./README.md) | [Next: 02-probability-calibration](./02-probability-calibration.md)
