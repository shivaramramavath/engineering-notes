# 05. Confidence and Prediction Intervals

> Point predictions hide uncertainty; split conformal prediction wraps *any* regressor with distribution-free, finite-sample prediction intervals guaranteed to cover $1 - \alpha$ of future outcomes under exchangeability.

| Metadata | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [00-predictions-to-outputs](./00-predictions-to-outputs.md), [05-regression-models](../05-regression-models/README.md) |
| **Time to Read** | 16 minutes |
| **Status** | Complete |
| **Version Baseline** | Python `3.14.0`, NumPy `2.4.6`, scikit-learn `1.9.1` |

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
  - A **confidence interval** quantifies uncertainty in an *estimated parameter* (e.g., $\mathbb{E}[Y \mid X]$).
  - A **prediction interval** $[L(X), U(X)]$ quantifies uncertainty for a *single future observation* $Y_{\text{new}}$, targeting $\mathbb{P}(Y_{\text{new}} \in [L(X), U(X)]) \ge 1 - \alpha$.
- **Problem Statement:** Tree ensembles, neural nets, and Ridge regression output only point estimates $\hat{y}$. Knowing a house is predicted at `\$400k` means very different things if the 90% interval is `[\$380k, \$420k]` vs. `[\$200k, \$600k]`.
- **Real-World Relevance:** Supply-chain safety stock, SLA latency budgets, ETA ranges, and automated underwriting approvals.

---

## 2. Core Concepts
- **Split Conformal Prediction:**
  1. Split data into **train**, **calibration**, and **test**.
  2. Fit any point regressor $\hat{f}$ on **train**.
  3. Compute absolute nonconformity residuals on **calibration**: $R_i = |y_i - \hat{f}(x_i)|$.
  4. Take the $(1 - \alpha)$ quantile $q$ of $\{R_i\}$.
  5. For any new point $x_{\text{new}}$, output $[\hat{f}(x_{\text{new}}) - q,\ \hat{f}(x_{\text{new}}) + q]$.
- **Exchangeability Guarantee:** As long as calibration and test points are exchangeable (e.g., i.i.d.), marginal coverage is mathematically guaranteed $\ge 1 - \alpha$ in finite samples—without assuming Gaussian errors!
- **Constant-Width Limitation:** Standard residual conformal intervals have constant width $2q$ for all $x$. For heteroscedastic data (variance grows with $\hat{y}$), use **Conformalized Quantile Regression (CQR)** or normalized residuals $|y_i - \hat{f}(x_i)| / \hat{\sigma}(x_i)$.

---

## 3. How It Works Internally

```mermaid
flowchart LR
    A["Train Split"] -->|"Fit Regressor"| B["Model f_hat"]
    C["Calibration Split"] -->|"|y_cal - f_hat(X_cal)|"| D["Nonconformity Residuals R"]
    D -->|"np.quantile(R, 1 - alpha)"| E["Radius q"]
    F["New Prediction y_new_pred"] -->|"y_new_pred +/- q"| G["(lower, upper) Interval"]
```

In `conformal_residual_interval(y_cal_true, y_cal_pred, y_new_pred, alpha=0.1)`:
1. Computes `np.abs(y_cal_true - y_cal_pred)`.
2. Extracts the `1.0 - alpha` quantile `q` (default `0.90` for 90% coverage).
3. Returns `(y_new_pred - q, y_new_pred + q)`.

---

## 4. Interfaces & Abstractions
- **Toolkit Helper:** `conformal_residual_interval(y_cal_true, y_cal_pred, y_new_pred, alpha=0.1) -> tuple[np.ndarray, np.ndarray]` in [`ml_toolkit/postprocess.py`](./00-predictions-to-outputs.md#2-verified-toolkit-implementation).
- **Output Integration:** Packs cleanly into `PredictionResponse(label=..., interval=(float(lo[i]), float(hi[i])))`.

---

## 5. Minimal Verified Example
> **Setup:** Uses `conformal_residual_interval` from [`ml_toolkit/postprocess.py`](./00-predictions-to-outputs.md#2-verified-toolkit-implementation).

```python
import numpy as np
from sklearn.datasets import make_regression
from sklearn.linear_model import Ridge
from sklearn.model_selection import train_test_split
from ml_toolkit.postprocess import conformal_residual_interval

X, y = make_regression(n_samples=400, n_features=5, noise=12.0, random_state=42)
X_tr, X_rest, y_tr, y_rest = train_test_split(X, y, test_size=0.4, random_state=42)
X_cal, X_te, y_cal, y_te = train_test_split(X_rest, y_rest, test_size=0.5, random_state=42)

reg = Ridge().fit(X_tr, y_tr)
lo, hi = conformal_residual_interval(y_cal, reg.predict(X_cal), reg.predict(X_te), alpha=0.1)
coverage = float(np.mean((y_te >= lo) & (y_te <= hi)))
print(round(coverage, 3), round(float(np.mean(hi - lo)), 2))
```

**Observed Output (scratch-verified):**
```text
0.875 37.16
```
*(With $N_{\text{cal}} = 80$, empirical test coverage `0.875` fluctuates closely around the `0.90` target; larger calibration sets tighten this variance.)*

---

## 6. Edge Cases & Pitfalls

| Pitfall / Mistake | Why It Happens | Symptom / Failure | Fix |
| :--- | :--- | :--- | :--- |
| **Using training residuals for `y_cal_pred`** | Model overfits training data | $q$ is tiny; test coverage collapses (e.g., 40% instead of 90%) | Always use a held-out calibration split |
| **Heteroscedastic targets (e.g., prices)** | Variance scales with $\hat{y}$ | Intervals are too wide for cheap items and too narrow for expensive items | Compute conformal intervals in `log1p` space then `expm1` both bounds, or use CQR |
| **Time-series distribution shift** | Exchangeability violated over time | Coverage drops during regime shifts | Use rolling/adaptive conformal calibration on recent residuals |
| **Tiny calibration set ($N_{\text{cal}} < 50$)** | High variance in empirical quantile | Unstable coverage across test batches | Keep $N_{\text{cal}} \ge 200$ (or use finite-sample `(n+1)(1-alpha)/n` quantile) |

---

## 7. Best Practices
- Combine `inverse_log_transform` with `conformal_residual_interval` by computing intervals in log-space (`[z - q, z + q]`) and applying `expm1` to both endpoints—this automatically yields asymmetric, heteroscedastic-aware intervals in original units!
- Monitor **empirical coverage** and **average interval width** on production ground truth.

---

## 8. When to Use & Comparison

| Method | Best For | Avoid When | Trade-Off |
| :--- | :--- | :--- | :--- |
| **Split Conformal (`conformal_residual_interval`)** | Model-agnostic, guaranteed coverage, fast | Strongly heteroscedastic data without log/scaling | Constant width $2q$; zero distributional assumptions |
| **Quantile Regression (`loss="quantile"`)** | Input-dependent (adaptive) widths | When you need strict finite-sample coverage guarantees | Adaptive width; requires training 2 extra models ($\alpha/2, 1-\alpha/2$) |
| **Conformalized Quantile Regression (CQR)** | Adaptive width + coverage guarantee | Simple homoscedastic tasks | Best of both worlds; slightly more complex |

---

## 9. Production Notes (Caching, Queues & Observability)
- **Inference Cost:** Zero extra model calls—just add/subtract the scalar `q` stored with the model artifact.
- **Observability:** Track rolling 7-day **coverage rate** (`mean((y_true >= lo) & (y_true <= hi))`); if coverage drifts below $1 - \alpha - 0.05$, trigger recalibration.

---

## 10. Interview Questions

<details>
<summary>1. [Basic] What is the difference between a confidence interval and a prediction interval?</summary>

- **Concise Answer:** A confidence interval bounds an unknown *population parameter* (like the conditional mean $\mathbb{E}[Y \mid X]$) and shrinks toward zero width as $N \to \infty$. A prediction interval bounds a *single future outcome* $Y_{\text{new}}$ and must account for both model uncertainty and irreducible noise $\epsilon$, so its width never shrinks to zero.
- **Go Deeper:** Production ML users almost always want a **prediction interval** (e.g., "delivery will arrive in 20–35 minutes").
- **Common Trap:** Reporting a standard error of the mean as a prediction interval, severely under-covering actual outcomes.
</details>

<details>
<summary>2. [Intermediate] What assumption does split conformal prediction require, and when does it fail?</summary>

- **Concise Answer:** Split conformal prediction requires **exchangeability** between calibration and test samples (a slightly weaker condition than i.i.d.). It fails under **distribution shift** (covariate shift, concept drift, or non-stationary time series).
- **Go Deeper:** Under covariate shift, weighted conformal prediction (reweighting calibration residuals by likelihood ratio $p_{\text{test}}(x)/p_{\text{cal}}(x)$) restores coverage.
- **Common Trap:** Assuming conformal prediction works out-of-the-box on non-stationary financial or demand time series without rolling recalibration.
</details>

---

## 11. Practice Exercises

<details>
<summary>Exercise 1: Heteroscedastic Intervals via Log-Space Conformal</summary>

- **Task:** Suppose `z_pred = 6.0` and log-space conformal radius `q = 0.2`. Compute the 90% prediction interval in original dollar units using `expm1`.
- **Solution:**
```text
lower = expm1(6.0 - 0.2) = expm1(5.8) ≈ 329.30
upper = expm1(6.0 + 0.2) = expm1(6.2) ≈ 491.75
Point (median) = expm1(6.0) ≈ 402.43. Notice the interval is asymmetric (+89.32 vs -73.13), matching right-skewed prices.
```
</details>

---

## 12. Summary & Cheat Sheet
- `conformal_residual_interval(y_cal_true, y_cal_pred, y_new_pred, alpha=0.1)` returns `(lower, upper)`.
- Requires a **held-out calibration split** (never training residuals).
- Guaranteed $\ge 1 - \alpha$ marginal coverage under exchangeability.
- For skewed/heteroscedastic targets, run conformal in `log1p` space and apply `expm1` to both bounds.

---

## 13. Further Reading
- [Angelopoulos & Bates: A Gentle Introduction to Conformal Prediction](https://arxiv.org/abs/2107.07511)
- [MAPIE (Model Agnostic Prediction Interval Estimator)](https://mapie.readthedocs.io/en/latest/)

---

**Navigation:** [Prev: 04-top-k-and-ranking-outputs](./04-top-k-and-ranking-outputs.md) | [Module Index](./README.md) | [Next: 06-cluster-profiling](./06-cluster-profiling.md)
