# Drift Monitoring (`ml_toolkit/monitor.py`)

> Detect production covariate shift, missingness spikes, and concept drift early using Population Stability Index (PSI), Kolmogorov–Smirnov tests, and missing-rate deltas.

| Metadata | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [03: Batch Scoring](./03-batch-scoring.md), [Module 14: Evaluation Toolkit](../14-evaluation-toolkit/README.md) |
| **Time to Read** | 15 minutes |
| **Status** | Complete (`ml_toolkit/monitor.py` scratch-verified) |
| **Version Baseline** | Python 3.14.0, NumPy 2.4.6, SciPy 1.18.1 |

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
- **Definition:** **Drift monitoring** continuously compares live production inputs, prediction distributions, and delayed ground-truth labels against the training/validation reference baseline to detect when a model's assumptions no longer hold.
- **Problem Statement:** Unlike traditional software that crashes with a `500` error when broken, ML models fail **silently**: an upstream ETL bug turning a feature into `NaN`, a shift in customer demographics, or a change in macroeconomic conditions causes accuracy to decay for weeks before anyone notices.
- **Real-World Relevance:** Monitoring `P(X)` (features), `P(Ŷ)` (predictions), and missingness works **immediately without waiting for labels**, giving teams an early-warning system days or months before delayed ground truth (`Y`) arrives.

---

## 2. Core Concepts
- **Key Terms & Invariants:**
  - **Data Drift (Covariate Shift):** The input distribution $P(X)$ changes between training and production, while the true relationship $P(Y \mid X)$ remains unchanged. Example: younger users start signing up after a marketing campaign.
  - **Concept Drift:** The relationship $P(Y \mid X)$ itself changes—the same feature vector $X$ now maps to a different outcome $Y$. Example: inflation changes what income-to-debt ratio predicts loan default.
  - **Prediction Drift:** The model output distribution $P(\hat{Y})$ shifts, serving as a single-scalar proxy when monitoring dozens of features.
  - **Population Stability Index (PSI):** A symmetric divergence metric measuring how much a numeric feature's binned proportions shifted from `expected` (reference) to `actual` (production):
    - $\text{PSI} < 0.10$: No significant shift.
    - $0.10 \le \text{PSI} < 0.25$: Moderate shift (investigate).
    - $\text{PSI} \ge 0.25$: Significant shift (alert / consider retraining).
  - **Kolmogorov–Smirnov (`ks_2samp`) Test:** Non-parametric two-sample test comparing empirical CDFs of `expected` vs `actual`. Outputs `statistic` (max vertical CDF gap $\in [0, 1]$) and `pvalue`.
  - **Missing-Rate Delta:** `mean(isnan(actual)) - mean(isnan(expected))`—catches broken upstream pipelines (e.g., a sensor or API field silently returning `NULL`).
- **Mental Model:** Covariate shift means *the exam questions changed topic*; concept drift means *the grading rubric changed*. You can spot topic changes immediately by reading the questions (`X`), whereas rubric changes require seeing graded answers (`Y`).

---

## 3. How It Works Internally
`ml_toolkit/monitor.py` computes three complementary checks against a stored reference slice from training/validation.

```mermaid
flowchart LR
    REF["Reference Baseline (X_train / X_val)"] --> PSI["population_stability_index()"]
    REF --> KS["ks_drift_check()"]
    REF --> MIS["missing_rate_delta()"]
    ACT["Production Window (X_live)"] --> PSI
    ACT --> KS
    ACT --> MIS
    PSI --> ALT["Alert / Dashboard / Retrain Gate"]
    KS --> ALT
    MIS --> ALT
```

1. **`population_stability_index(expected, actual, *, bins=10, eps=1e-6)`:** Computes quantile bin edges on `expected`, extends outer edges to `[-inf, +inf]` so out-of-range production values are captured, computes normalized histograms, clips proportions at `eps` to avoid $\log(0)$, and sums $(\text{act} - \text{exp}) \cdot \ln(\text{act} / \text{exp})$.
2. **`ks_drift_check(expected, actual, alpha=0.05)`:** Calls `scipy.stats.ks_2samp` and flags `"drifted": pvalue < alpha`.
3. **`missing_rate_delta(expected, actual)`:** Computes the signed change in `NaN` fraction between production and reference.

---

## 4. Interfaces & Abstractions
- Toolkit module: `ml_toolkit/monitor.py` (verified in `E:\Learning\ML-scratch\`).

```python
# ml_toolkit/monitor.py
from __future__ import annotations

import numpy as np
from scipy.stats import ks_2samp


def population_stability_index(
    expected: np.ndarray,
    actual: np.ndarray,
    *,
    bins: int = 10,
    eps: float = 1e-6,
) -> float:
    edges = np.quantile(expected, np.linspace(0.0, 1.0, bins + 1))
    edges[0] = -np.inf
    edges[-1] = np.inf
    exp_counts = np.histogram(expected, bins=edges)[0] / max(len(expected), 1)
    act_counts = np.histogram(actual, bins=edges)[0] / max(len(actual), 1)
    exp_pct = np.clip(exp_counts, eps, None)
    act_pct = np.clip(act_counts, eps, None)
    return float(np.sum((act_pct - exp_pct) * np.log(act_pct / exp_pct)))


def ks_drift_check(expected: np.ndarray, actual: np.ndarray, alpha: float = 0.05) -> dict[str, float | bool]:
    res = ks_2samp(expected, actual)
    return {
        "statistic": float(res.statistic),
        "pvalue": float(res.pvalue),
        "drifted": bool(res.pvalue < alpha),
    }


def missing_rate_delta(expected: np.ndarray, actual: np.ndarray) -> float:
    return float(np.mean(np.isnan(actual)) - np.mean(np.isnan(expected)))
```

---

## 5. Minimal Verified Example
> **Setup:** Calls `population_stability_index`, `ks_drift_check`, and `missing_rate_delta` from `ml_toolkit/monitor.py`.

```python
import numpy as np
from ml_toolkit.monitor import ks_drift_check, missing_rate_delta, population_stability_index

rng = np.random.default_rng(42)
expected = rng.normal(0.0, 1.0, size=1000)
actual_shifted = rng.normal(0.8, 1.0, size=1000)

psi = population_stability_index(expected, actual_shifted)
ks = ks_drift_check(expected, actual_shifted)
miss_delta = missing_rate_delta(expected, actual_shifted)
print(f"PSI={psi:.3f}, KS={ks}, miss_delta={miss_delta:.3f}")
```

**Observed Output (scratch-verified pattern):**
```text
PSI > 0.25, KS={'statistic': ..., 'pvalue': < 0.05, 'drifted': True}, miss_delta=0.000
```

---

## 6. Edge Cases & Pitfalls

| Pitfall / Mistake | Why It Happens | Symptom / Failure | Fix |
| :--- | :--- | :--- | :--- |
| **Using KS p-value alone on huge $N$** | With $N = 1{,}000{,}000$, `ks_2samp` rejects $H_0$ ($p < 0.05$) for tiny, meaningless shifts | Constant false-positive pages/alerts | Gate on **effect size** (`PSI >= 0.25` or `KS statistic >= 0.10`), not p-value alone |
| **Duplicate quantile bin edges on discrete/zero-inflated features** | `np.quantile` produces repeated edges when >10% of values equal `0` | `np.histogram` raises `ValueError: bins must increase monotonically` or collapses bins | Deduplicate edges (`np.unique(edges)`) or track categorical/discrete frequencies separately |
| **Testing 100 features without multiple-testing awareness** | At $\alpha = 0.05$, ~5 out of 100 stable features trigger `pvalue < 0.05` by chance | Alert fatigue | Apply FDR/Bonferroni correction or require sustained drift across consecutive windows / top-$k$ important features |
| **Ignoring `NaN`s before PSI/KS** | `np.quantile` returns `NaN` if `expected` contains `NaN`s | PSI returns `NaN` and silently disables alerting | Always run `missing_rate_delta` first, then pass finite values (`arr[~np.isnan(arr)]`) to PSI/KS |

---

## 7. Best Practices
- **Weight Monitoring by Feature Importance:** Combine `ml_toolkit/monitor.py` with permutation/SHAP importance from [Module 16](../16-explainability-and-fairness/README.md)—a `0.30` PSI shift on your #1 feature matters far more than a `0.30` shift on a near-zero-importance feature.
- **Monitor Three Layers:** (1) Data quality (`missing_rate_delta`, schema/range), (2) Feature & prediction distributions (PSI/KS), and (3) Delayed ground-truth metrics (PR-AUC, RMSE, calibration) when labels arrive.
- **Store Reference Summaries, Not Raw Training Tables:** Save reference quantiles/histograms (or a fixed 10k-row stratified reference sample) alongside `ModelMetadata`.

---

## 8. When to Use & Comparison

| Check | Best For | Avoid When | Trade-Off |
| :--- | :--- | :--- | :--- |
| **`population_stability_index`** | Continuous features & prediction scores across any $N$ | Low-cardinality categoricals without custom binning | Scale-free effect size with industry-standard thresholds (`0.1`, `0.25`) |
| **`ks_drift_check`** | Medium sample sizes ($N \approx 100\text{--}10{,}000$) testing any distribution shape | Massive $N$ if alerting purely on `pvalue < 0.05` | Non-parametric, no binning needed; overly sensitive at huge $N$ |
| **`missing_rate_delta`** | Catching upstream ETL/API breakage immediately | Never—always run it first | Zero-cost, high-signal data-quality guardrail |

---

## 9. Production Notes (Caching, Queues & Observability)
- **Caching:** Cache reference feature histograms/quantiles in Redis or in-memory worker state so hourly drift jobs don't re-scan training Parquet files.
- **Background Work:** Offload live request feature logging to a Redis-backed queue (or Kafka/stream) and compute PSI/KS/missingness in scheduled 1-hour or 24-hour aggregation jobs—never compute `ks_2samp` on the HTTP serving path.
- **Telemetry:** Export `feature_psi{feature, model_version}`, `feature_missing_delta{feature, model_version}`, and `prediction_psi{model_version}` to Prometheus/Grafana.

---

## 10. Interview Questions

<details>
<summary>1. [Basic] What is the difference between data drift (covariate shift) and concept drift?</summary>

- **Concise Answer:** Data drift (covariate shift) means the input feature distribution $P(X)$ changes while the underlying target relationship $P(Y \mid X)$ stays the same. Concept drift means $P(Y \mid X)$ itself changes—the same inputs now correspond to different true outcomes.
- **Go Deeper:** Data drift can be detected immediately from unlabeled production features, whereas confirming concept drift requires delayed ground-truth labels $Y$ (or proxy outcome signals).
- **Common Trap:** Assuming a model is fine just because $P(X)$ hasn't drifted—macroeconomic or behavioral shifts can cause severe concept drift even when $P(X)$ looks stable.
</details>

<details>
<summary>2. [Intermediate] Why does the Kolmogorov–Smirnov p-value become misleading at large production sample sizes?</summary>

- **Concise Answer:** Statistical tests like `ks_2samp` measure evidence against the exact null hypothesis $F_{\text{exp}} = F_{\text{act}}$. With $10^5$–$10^6$ samples, even a negligible `0.005` shift in mean yields $p \ll 0.001$, triggering constant false alarms.
- **Go Deeper:** In production, pair hypothesis tests with effect-size metrics like **PSI** ($\ge 0.25$) or the raw **KS statistic** ($\sup_x |F_{\text{exp}}(x) - F_{\text{act}}(x)|$) rather than p-values alone.
- **Common Trap:** Setting `alpha = 0.05` on millions of daily rows and wondering why the drift pager fires every hour.
</details>

<details>
<summary>3. [Advanced] Why does `population_stability_index` set `edges[0] = -inf` and `edges[-1] = +inf`?</summary>

- **Concise Answer:** Quantile bin edges computed on `expected` are bounded by `min(expected)` and `max(expected)`. If production data drifts outside the historical range, finite edges would silently drop those out-of-range samples from `np.histogram`, hiding extreme drift. Extending the outer edges to $\pm\infty$ ensures every production sample is counted.
- **Go Deeper:** Clipping proportions at `eps = 1e-6` prevents division by zero and $\ln(0)$ when a bin has zero samples in either `expected` or `actual`.
- **Common Trap:** Computing quantile edges independently on `expected` and `actual`—bin edges must be fixed from `expected` so both histograms share the same coordinate grid.
</details>

---

## 11. Practice Exercises

<details>
<summary>Exercise 1: Diagnose a Silent Upstream ETL Failure</summary>

- **Task:** Production logs show `missing_rate_delta = +0.42` on `user_tenure_days`, while `PSI` on non-null values is `0.03`. What happened and what should your alerting pipeline do?
- **Solution:**
```text
1. Diagnosis: An upstream ETL/API change caused 42% of requests to arrive with missing `user_tenure_days`, while the remaining 58% look normal (hence low PSI on non-nulls).
2. Action: Page data engineering / block automated retraining (don't retrain on broken data!), and inspect fallback imputation impact on model predictions.
```
</details>

---

## 12. Summary & Cheat Sheet
- **Data drift** = $P(X)$ shifts; **Concept drift** = $P(Y \mid X)$ shifts; **Prediction drift** = $P(\hat{Y})$ shifts.
- **Use `ml_toolkit/monitor.py`:** `missing_rate_delta` (data quality), `population_stability_index` (effect size: `<0.1` OK, `0.1–0.25` warn, `>=0.25` alert), and `ks_drift_check` (non-parametric CDF check).
- **Never alert on KS p-value alone** at large $N$, and **always sanitize `NaN`s** before computing PSI/KS.

---

## 13. Further Reading
- [SciPy `ks_2samp` Documentation](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.ks_2samp.html)
- [Evidently AI: Data & Concept Drift Guide](https://www.evidentlyai.com/ml-in-production/data-drift)

---

**Navigation:** [Prev: Batch Scoring](./03-batch-scoring.md) | [Module Index](./README.md) | [Next: Retraining Triggers & Rollouts](./05-retraining-triggers.md)
