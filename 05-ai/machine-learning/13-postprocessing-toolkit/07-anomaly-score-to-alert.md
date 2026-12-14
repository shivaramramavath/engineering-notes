# 07. Anomaly Score to Alert

> Unsupervised anomaly detectors output continuous normality or density scores; converting them into actionable alerts requires careful sign-convention handling, quantile cutoffs, and alert-fatigue controls.

| Metadata | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [00-predictions-to-outputs](./00-predictions-to-outputs.md), [12-anomaly-and-time-series](../08-anomaly-detection-models/README.md) |
| **Time to Read** | 14 minutes |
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
- **Definition:** Anomaly postprocessing maps continuous detector scores $s(x)$ into boolean alerts $\mathbb{I}[\text{alert}]$, severity tiers, and deduplicated incident tickets.
- **Problem Statement:** `IsolationForest`, `LocalOutlierFactor`, and `OneClassSVM` do not output calibrated probabilities of being anomalous—they output raw path-length or density scores where **lower = more anomalous**. Meanwhile, autoencoder reconstruction errors have **higher = more anomalous**. Shipping raw scores without a calibrated quantile cutoff or cooldown floods on-call engineers with false alarms.
- **Real-World Relevance:** Infrastructure/APM alerting, payment fraud, IoT predictive maintenance, and security intrusion detection.

---

## 2. Core Concepts
- **Score Sign Conventions (Critical!):**
  - **scikit-learn `score_samples(X)` / `decision_function(X)`:** Higher = more normal; **lower (more negative) = more anomalous**.
  - **Autoencoder / PCA Reconstruction Error (`||x - x_hat||^2`):** **Higher = more anomalous**.
- **Quantile Cutoff (`quantile_cutoff = 0.05`):** Flags the lowest 5% of scores (`scores <= np.quantile(scores, 0.05)`), directly capping alert volume to a reviewable budget.
- **Alert Fatigue Controls (Production):**
  - **Persistence / $M$-of-$N$:** Alert only if $M$ out of $N$ consecutive windows are anomalous.
  - **Hysteresis:** Trigger alert at score $\le q_{0.01}$, clear alert only when score recovers above $q_{0.05}$.
  - **Cooldown / Deduplication:** Suppress repeat alerts for the same entity within a TTL window.

---

## 3. How It Works Internally

```mermaid
flowchart LR
    A["IsolationForest.score_samples(X)"] --> B["Continuous Scores (lower = anomalous)"]
    B -->|"np.quantile(scores, 0.05)"| C["Threshold tau"]
    B -->|"scores <= tau"| D["Boolean Alert Mask"]
    D -->|"Cooldown / M-of-N"| E["PagerDuty / Ops Ticket"]
```

In `anomaly_alerts(scores, quantile_cutoff=0.05)`:
1. Computes `threshold = float(np.quantile(scores, quantile_cutoff))`.
2. Returns the boolean mask `scores <= threshold` (following scikit-learn's convention where lower scores are more anomalous).

---

## 4. Interfaces & Abstractions
- **Toolkit Helper:** `anomaly_alerts(scores: np.ndarray, quantile_cutoff: float = 0.05) -> np.ndarray` in [`ml_toolkit/postprocess.py`](./00-predictions-to-outputs.md#2-verified-toolkit-implementation).
- **Convention Note:** If using reconstruction error (higher = anomalous), negate the error (`-recon_error`) before passing to `anomaly_alerts`.

---

## 5. Minimal Verified Example
> **Setup:** Uses `anomaly_alerts` from [`ml_toolkit/postprocess.py`](./00-predictions-to-outputs.md#2-verified-toolkit-implementation).

```python
import numpy as np
from sklearn.datasets import make_classification
from sklearn.ensemble import IsolationForest
from sklearn.model_selection import train_test_split
from ml_toolkit.postprocess import anomaly_alerts

X, y = make_classification(n_samples=600, weights=[0.8, 0.2], random_state=42)
X_tr, X_te, _, _ = train_test_split(X, y, test_size=0.3, stratify=y, random_state=42)

iso = IsolationForest(contamination=0.05, random_state=42).fit(X_tr)
scores = iso.score_samples(X_te)
alerts = anomaly_alerts(scores, quantile_cutoff=0.05)

print(int(alerts.sum()), len(alerts), round(float(np.quantile(scores, 0.05)), 4))
```

**Observed Output (scratch-verified):**
```text
9 180 -0.4855
```

---

## 6. Edge Cases & Pitfalls

| Pitfall / Mistake | Why It Happens | Symptom / Failure | Fix |
| :--- | :--- | :--- | :--- |
| **Flipped sign convention** | Passing reconstruction error directly to `scores <= threshold` | Flags the 5% *most normal* points instead of anomalies! | Negate error (`-err`) or invert comparison (`err >= quantile(1 - alpha)`) |
| **Computing quantile on a tiny live batch** | Calling `anomaly_alerts` on a batch of 5 rows | Every batch always flags 1 row even if all 5 are normal | Compute `threshold` once on a **baseline calibration window** and freeze it |
| **Noisy single-point spikes** | Transient network blip | Pager fatigue from self-healing spikes | Require $M$-of-$N$ consecutive anomalies before paging |
| **Ignoring seasonality** | Traffic drops at 3 AM look "anomalous" to static detector | Nightly false-alarm storm | Detrend/deseasonalize or use time-of-day baseline quantiles |

---

## 7. Best Practices
- Compute the quantile threshold `tau` on a clean/representative **baseline window** (not a 10-row live micro-batch), then persist `tau` for streaming comparison.
- Pair boolean alerts with **top contributing features** (e.g., z-score per feature or SHAP) so on-call engineers know *why* an alert fired.
- Log human analyst feedback (`true_positive` / `false_positive`) to refine `quantile_cutoff` and transition to supervised/semi-supervised models over time.

---

## 8. When to Use & Comparison

| Alerting Rule | Best For | Avoid When | Trade-Off |
| :--- | :--- | :--- | :--- |
| **Quantile cutoff (`anomaly_alerts`)** | Fixed review capacity (e.g., top 5% or 1%) | Streaming single rows without baseline `tau` | Predictable alert volume; assumes fixed contamination rate |
| **Baseline `tau` + $M$-of-$N$** | Time-series / infrastructure monitoring | Instant single-event fraud blocking | Cuts transient false positives; adds $M$-step detection delay |
| **Severity Tiers ($q_{0.01}$ Page, $q_{0.05}$ Ticket)** | Multi-tier ops teams | Single binary action | Matches urgency to anomaly extremity |

---

## 9. Production Notes (Caching, Queues & Observability)
- **Queues:** Route non-urgent alerts (`0.01 < q <= 0.05`) to async ticket queues; reserve synchronous webhooks/paging for extreme scores (`<= q_0.01`).
- **Observability:** Track **alert rate per hour** and **analyst dismissal rate**; rising alert volume with constant baseline `tau` indicates global data drift.

---

## 10. Interview Questions

<details>
<summary>1. [Basic] What is the difference between `IsolationForest.score_samples()` and `predict()`?</summary>

- **Concise Answer:** `score_samples(X)` returns the continuous anomaly score (negative average path length; lower = more anomalous). `predict(X)` applies the `contamination` threshold learned during `fit()` and returns `-1` for anomalies and `+1` for inliers.
- **Go Deeper:** Using `score_samples` + `anomaly_alerts` lets you adjust the alert budget (`quantile_cutoff`) post-hoc without retraining the forest.
- **Common Trap:** Assuming `predict(X)` returns `1` for anomalies (`1` means *normal* inlier in scikit-learn outlier detectors; `-1` means *outlier*).
</details>

<details>
<summary>2. [Intermediate] Why is it dangerous to compute `np.quantile(scores, 0.05)` dynamically on each incoming micro-batch in production?</summary>

- **Concise Answer:** Quantile-per-batch forces *every* batch to flag 5% of its rows regardless of whether any anomalies exist—if an entire batch is normal, you create false positives; if an entire batch is under attack (100% anomalous), you miss 95% of the attack!
- **Go Deeper:** Always compute the threshold $\tau$ on a large, representative **reference calibration window** and compare incoming scores against that fixed $\tau$.
- **Common Trap:** Calling `anomaly_alerts(batch_scores)` on streaming batches of size 20.
</details>

---

## 11. Practice Exercises

<details>
<summary>Exercise 1: Adapting `anomaly_alerts` for Reconstruction Error</summary>

- **Task:** An autoencoder outputs MSE reconstruction errors `errors = np.array([0.01, 0.02, 0.03, 0.85, 0.02])`. How do you call `anomaly_alerts` so `0.85` is flagged?
- **Solution:**
```text
Pass negated errors: anomaly_alerts(-errors, quantile_cutoff=0.2)
-0.85 is the lowest value, so it falls below the 20th percentile and returns True at index 3.
```
</details>

---

## 12. Summary & Cheat Sheet
- `anomaly_alerts(scores, quantile_cutoff=0.05)` flags `scores <= np.quantile(scores, quantile_cutoff)`.
- scikit-learn detectors: **lower = more anomalous** (`-1` in `.predict()`). Reconstruction errors: **higher = more anomalous** (negate first).
- Freeze baseline threshold $\tau$ for streaming; add $M$-of-$N$ and cooldowns to prevent alert fatigue.

---

## 13. Further Reading
- [scikit-learn: Novelty and Outlier Detection](https://scikit-learn.org/stable/modules/outlier_detection.html)
- [scikit-learn: `IsolationForest`](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.IsolationForest.html)

---

**Navigation:** [Prev: 06-cluster-profiling](./06-cluster-profiling.md) | [Module Index](./README.md) | [Next: 08-forecast-postprocessing](./08-forecast-postprocessing.md)
