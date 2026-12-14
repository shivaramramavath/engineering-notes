# Retraining Triggers & Safe Rollouts

> Decide when to retrain models—scheduled, drift-triggered, or performance-triggered—and promote candidates safely using offline champion/challenger gates, shadow deployments, and canary rollouts.

| Metadata | Value |
| :--- | :--- |
| **Level** | Intermediate to Advanced |
| **Prerequisites** | [04: Drift Monitoring](./04-drift-monitoring.md), [02: Serving with FastAPI (Pointer)](./02-serving-with-fastapi-pointer.md) |
| **Time to Read** | 15 minutes |
| **Status** | Complete |
| **Version Baseline** | Python 3.14.0, `ml_toolkit` lifecycle architecture |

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
- **Definition:** **Retraining triggers** are automated or human-in-the-loop policies that initiate a new training run when a model ages, inputs drift, or business metrics degrade. **Safe rollouts** (shadow and canary deployments) validate the newly trained candidate against live production traffic before full cutover.
- **Problem Statement:** Retraining on a blind cron schedule wastes compute when data is stable and reacts too slowly when sudden shifts occur; conversely, auto-promoting every retrained model directly to 100% traffic risks shipping a poisoned, miscalibrated, or latency-regressed artifact.
- **Real-World Relevance:** Mature ML teams combine **scheduled retraining** (baseline freshness) with **drift/performance triggers** (rapid response) behind strict **champion/challenger promotion gates**.

---

## 2. Core Concepts
- **Key Terms & Invariants:**
  - **Scheduled Retraining:** Fixed cadence (daily, weekly, monthly) aligned with seasonality and label arrival latency. Simple, predictable, easy to audit.
  - **Drift-Triggered Retraining:** Initiated when `ml_toolkit/monitor.py` flags sustained covariate/prediction shift (e.g., `PSI >= 0.25` on top features for 3 consecutive windows) *after* passing data-quality (`missing_rate_delta`) checks.
  - **Performance-Triggered Retraining:** Initiated when delayed ground-truth labels arrive and offline/online metrics (PR-AUC, RMSE, calibration ECE) breach an SLA threshold.
  - **Shadow Deployment (Dark Launch):** Both `champion` (`v1.0.0`) and `challenger` (`v1.1.0`) score 100% of live requests; only `champion` responses are returned to users, while `challenger` predictions, latencies, and errors are logged asynchronously.
  - **Canary Rollout:** Route a small, increasing percentage of live traffic (e.g., 5% → 25% → 100%) to the `challenger` while monitoring business KPIs, error rates, and p99 latency with instant automated rollback.
- **Mental Model:** Retraining triggers are the *smoke detector*; offline evaluation gates are the *bench test*; shadow deployment is a *dress rehearsal* with zero user blast radius; canary rollout is a *gradual dimmer switch*.

---

## 3. How It Works Internally
A closed-loop ML lifecycle connects monitoring alerts to gated retraining, shadow validation, and progressive canary promotion.

```mermaid
flowchart LR
    MON["Monitoring (PSI / KS / Delayed Metrics)"] -->|"Trigger + Data Quality OK"| TRN["Retrain Pipeline + Persist (vNext)"]
    TRN --> GATE{"Offline Champion vs Challenger Gate?"}
    GATE -- "Fail" --> STOP["Abort & Alert ML Owner"]
    GATE -- "Pass" --> SHD["Shadow Deployment (0% User Impact)"]
    SHD -->|"Latency & Score Parity OK"| CAN["Canary Rollout (5% -> 25% -> 100%)"]
    CAN -->|"KPI Regression"| RB["Instant Rollback to Champion"]
```

1. **Trigger Evaluation:** Verify `missing_rate_delta` is within bounds before triggering retraining—never retrain on a broken upstream ETL feed.
2. **Offline Champion/Challenger Gate:** Evaluate both `champion` and `challenger` on the **same recent holdout window** using `ml_toolkit/evaluate.py` ([Module 14](../14-evaluation-toolkit/README.md)); require statistically significant improvement or non-inferiority plus calibration/fairness checks.
3. **Shadow → Canary:** Deploy `challenger` in shadow mode to verify memory, p99 latency, and prediction distribution under real traffic, then step through canary traffic splits (see [`10-model-versioning-and-deployment.md`](../../../03-backend/fastapi/16-ai-and-ml-serving/10-model-versioning-and-deployment.md)).

---

## 4. Interfaces & Abstractions
- **Monitoring Trigger Source:** `population_stability_index`, `ks_drift_check`, `missing_rate_delta` from [`04-drift-monitoring.md`](./04-drift-monitoring.md).
- **Artifact & Registry Contract:** `save_artifact` + `ModelMetadata` from [`00-saving-and-loading-safely.md`](./00-saving-and-loading-safely.md).
- **Routing & Rollout Implementation:** Handled at the FastAPI / ingress layer in [`03-backend/fastapi/16-ai-and-ml-serving/10-model-versioning-and-deployment.md`](../../../03-backend/fastapi/16-ai-and-ml-serving/10-model-versioning-and-deployment.md).

---

## 5. Minimal Verified Example
> **Setup:** Demonstrates a deterministic offline champion-vs-challenger promotion gate comparing `ModelMetadata` metrics before allowing shadow/canary rollout.

```python
from ml_toolkit.persist import ModelMetadata

def should_promote_challenger(
    champion: ModelMetadata,
    challenger: ModelMetadata,
    *,
    metric_name: str = "roc_auc",
    min_delta: float = 0.005,
) -> bool:
    champ_score = champion.metrics[metric_name]
    chal_score = challenger.metrics[metric_name]
    return (chal_score - champ_score) >= min_delta

champ = ModelMetadata("churn", "v1.0.0", "2026-12-01T00:00:00Z", {"roc_auc": 0.880})
chal = ModelMetadata("churn", "v1.1.0", "2026-12-14T00:00:00Z", {"roc_auc": 0.892})
print("Promote to shadow:", should_promote_challenger(champ, chal))
```

**Observed Output (scratch-verified pattern):**
```text
Promote to shadow: True
```

---

## 6. Edge Cases & Pitfalls

| Pitfall / Mistake | Why It Happens | Symptom / Failure | Fix |
| :--- | :--- | :--- | :--- |
| **Retraining on broken upstream data** | Drift trigger fires because a feature turned 50% `NaN` | New model learns on corrupted data and overwrites healthy champion | Gate retraining on `abs(missing_rate_delta) < threshold` and schema checks first |
| **Feedback-loop / selection bias** | Only positive-predicted items receive labels (e.g., approved loans, shown ads) | Model reinforces its own blind spots over successive retrains | Maintain a small randomized exploration/holdout slice or use propensity-weighted evaluation |
| **Shadow traffic blocking user latency** | Running challenger synchronously inside the HTTP request before returning champion | User p99 latency doubles during shadow test | Execute shadow inference asynchronously (fire-and-forget task or Redis queue) |
| **Sticky-session violation in canary** | Routing the same user randomly to `v1.0` on page 1 and `v1.1` on page 2 | Inconsistent UX and contaminated A/B metrics | Hash `user_id` / `entity_id` modulo 100 for deterministic canary bucketing |

---

## 7. Best Practices
- **Cooldown & Rate-Limiting on Triggers:** Enforce a minimum cooldown (e.g., 24h) and require consecutive drift windows before auto-triggering training to prevent thrashing on transient spikes.
- **Keep a Rolling Training Window + Seasonality Coverage:** When retraining, ensure the training window spans full weekly/monthly cycles (or weights recent data without erasing rare seasonal patterns).
- **One-Click / Automated Rollback:** Keep the previous `champion` artifact warm in object storage (and its Redis cache keys version-isolated) so rollback takes seconds, not a full retrain.

---

## 8. When to Use & Comparison

| Trigger / Rollout Strategy | Best For | Avoid When | Trade-Off |
| :--- | :--- | :--- | :--- |
| **Scheduled Retraining** | Predictable domains with steady seasonality (weekly/monthly) | Rapidly shifting fraud/adversarial domains | Simple & cheap; slow to react to sudden shocks |
| **Drift-Triggered Retraining** | Unlabeled or long-label-delay domains needing fast adaptation | High-noise features without data-quality gating | Proactive; can over-trigger on benign shifts if thresholds are loose |
| **Performance-Triggered Retraining** | Fast-feedback domains (clicks, conversions, short-horizon errors) | 6–12 month label delays (e.g., long-term loan default) | Directly tied to business KPIs; blind during label delay |
| **Shadow Deployment** | Verifying runtime stability, latency, and score distribution safely | Measuring downstream user behavior change (since users don't see it) | Zero user risk; doubles inference compute during test |
| **Canary Rollout** | Measuring real KPI impact & gradual risk exposure | Unstable models that haven't passed offline + shadow checks | Real-world validation; small blast radius if misconfigured |

---

## 9. Production Notes (Caching, Queues & Observability)
- **Caching:** Version-namespace Redis prediction caches (`pred:{model}:{version}:{hash}`) so shadow/canary models never collide with champion cache entries.
- **Background Work:** Dispatch shadow scoring requests and retraining pipeline jobs via Redis-backed queues / workflow orchestrators so user-facing FastAPI workers remain dedicated to primary traffic.
- **Telemetry:** Track `retrain_trigger_reason` (`scheduled`, `psi_drift`, `perf_drop`), `canary_traffic_pct`, `champion_vs_challenger_score_diff`, and rollback counts.

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Compare scheduled, drift-triggered, and performance-triggered retraining.</summary>

- **Concise Answer:** Scheduled retraining runs on a fixed calendar cadence (e.g., weekly), drift-triggered retraining fires when input/prediction distributions shift (`PSI`/`KS`), and performance-triggered retraining fires when delayed ground-truth metrics degrade. Production systems often combine scheduled baselines with drift/performance guardrails.
- **Go Deeper:** In domains with long label delays (e.g., 90-day credit default), performance triggers lag by months, making drift triggers essential for early intervention.
- **Common Trap:** Relying solely on drift triggers without checking data quality first, which causes automated pipelines to retrain on broken ETL feeds.
</details>

<details>
<summary>2. [Intermediate] What is the difference between a shadow deployment and a canary rollout?</summary>

- **Concise Answer:** In a **shadow deployment**, the challenger scores live traffic in parallel, its predictions are logged for analysis, and the user only ever sees the champion's response (zero user blast radius). In a **canary rollout**, a small percentage of live users actually receive the challenger's predictions so you can measure real business/UX impact before ramping to 100%.
- **Go Deeper:** Shadow mode validates latency, memory, and score distributions; canary mode validates end-to-end product KPIs and user behavior.
- **Common Trap:** Running shadow inference synchronously on the critical HTTP path, which degrades user latency even though users don't see the shadow output.
</details>

<details>
<summary>3. [Advanced] Why can automated retraining fail silently due to feedback loops (selection bias)?</summary>

- **Concise Answer:** When a model's decisions determine which examples receive ground-truth labels (e.g., a fraud or credit model blocks transactions/loans, so you never observe outcomes for rejected cases), retraining solely on observed outcomes biases future models toward the champion's historical blind spots.
- **Go Deeper:** Mitigate this by routing a small randomized exploration slice (e.g., 1%–2% safe holdout) or using inverse propensity weighting during offline evaluation.
- **Common Trap:** Assuming more frequent retraining always improves accuracy without auditing label-collection bias.
</details>

---

## 11. Practice Exercises

<details>
<summary>Exercise 1: Design an End-to-End Promotion & Rollback Policy</summary>

- **Task:** Write a 4-stage promotion checklist for a weekly retrained `fraud_clf` model moving from training to 100% production traffic.
- **Solution:**
```text
1. Data & Drift Pre-Check: Confirm missing_rate_delta < 0.02 and schema valid on training window.
2. Offline Gate: Challenger beats Champion on recent holdout PR-AUC (or non-inferior within tolerance) + calibration ECE <= threshold.
3. Shadow Stage (24h): Challenger runs async on 100% traffic; verify p99 latency <= SLA, 0 errors, and expected score distribution.
4. Canary Stage (5% -> 25% -> 100%): Deterministic user_id bucketing; auto-rollback to Champion if error rate or false-positive rate breaches threshold.
```
</details>

---

## 12. Summary & Cheat Sheet
- **Combine triggers:** Scheduled for baseline freshness, drift (`ml_toolkit/monitor.py`) for fast unlabeled detection, and performance for ground-truth accountability.
- **Never retrain on broken data:** Gate triggers on `missing_rate_delta` and schema validation first.
- **Promote safely:** Offline champion/challenger gate → Async **Shadow** (0% user impact) → Deterministic **Canary** (5% → 25% → 100%) with instant rollback.

---

## 13. Further Reading
- [FastAPI Model Versioning & Rollout (Internal)](../../../03-backend/fastapi/16-ai-and-ml-serving/10-model-versioning-and-deployment.md)
- [Google Cloud: MLOps Continuous Delivery and Automation Pipelines](https://cloud.google.com/architecture/mlops-continuous-delivery-and-automation-pipelines-in-machine-learning)

---

**Navigation:** [Prev: Drift Monitoring](./04-drift-monitoring.md) | [Module Index](./README.md) | [Next: End-to-End Workflows](../18-workflows/README.md)
