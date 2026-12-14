# ML Workflow and Problem Framing

> Most ML project failures happen before a single line of model code is written: framing the wrong target, optimising a metric misaligned with business cost, or ignoring label latency.

| Metadata | Value |
| :--- | :--- |
| **Level** | Beginner |
| **Prerequisites** | [00 What Is ML](./00-what-is-ml-and-the-landscape.md) |
| **Time to Read** | 15 minutes |
| **Status** | Complete |
| **Version Baseline** | Python `3.14.0`, scikit-learn `1.9.1` |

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
- **Definition:** Problem framing translates an open-ended product goal ("reduce customer churn") into a concrete mathematical formulation: prediction entity, horizon, target variable `y`, feature snapshot time `t_0`, offline proxy metric, and online decision action.
- **Problem Statement:** Jumping straight to `model.fit(X, y)` without framing leads to data leakage (using future columns), unactionable predictions (predicting churn *after* cancellation), or optimising ROC-AUC when the business only actions the top 5% highest-risk accounts.
- **Real-World Relevance:** Every stage in `ml_toolkit` (`data_io` -> `splits` -> `preprocess` -> `pipeline` -> `evaluate` -> `postprocess` -> `persist` -> `monitor`) maps directly to one step of the production ML lifecycle.

---

## 2. Core Concepts
- **Key Terms & Invariants:**
  - **Unit of Prediction:** What one row represents (user-day, transaction, SKU-week).
  - **Prediction Horizon & Observation Window:** Features are computed strictly before `t_0`; the label is observed in `(t_0, t_0 + H]`.
  - **Offline vs. Online Metrics:** Offline metrics (RMSE, PR-AUC, LogLoss) measure model quality on held-out data; online metrics (revenue lift, manual-review load, SLA latency) measure business impact.
  - **Baseline Hierarchy:** (1) Dummy/prior baseline -> (2) Domain heuristic -> (3) Simple linear/tree model -> (4) Tuned ensemble.
- **Mental Model:** Frame the **decision** first, then the **prediction** that feeds the decision, then the **data** available at decision time.

---

## 3. How It Works Internally

```mermaid
flowchart LR
    A[1. Business Goal & Decision] --> B[2. Task & Target Definition]
    B --> C[3. Data Audit & Split Strategy]
    C --> D[4. Dummy + Simple Baseline]
    D --> E[5. Iterative Feature & Model Tuning]
    E --> F[6. Postprocessing & Thresholding]
    F --> G[7. Persist, Serve & Monitor Drift]
    G -.->|Feedback / Drift| C
```

1. **Task Mapping:** Continuous numeric target -> Regression (`04-regression-models/`); discrete categories -> Classification (`05-classification-models/`); unlabelled structure -> Clustering/Dim-Reduction (`06`/`07`); rare outliers -> Anomaly Detection (`08`); ordered timestamps -> Time Series (`10`).
2. **Constraint Gathering:** Record latency SLA (e.g., `< 20 ms` online vs. nightly batch), interpretability/regulatory requirements (e.g., adverse-action reason codes), and class imbalance ratio.

---

## 4. Interfaces & Abstractions
- `ml_toolkit.config.ColumnRoles` formalises the framing contract in code:
  - `numeric`, `categorical`, `text`, `datetime_col`, `target`, `group_col`
- See [04 Toolkit Installation and Overview](./04-toolkit-installation-and-overview.md) and [`../02-preprocessing-toolkit/README.md`](../02-preprocessing-toolkit/README.md).

---

## 5. Minimal Verified Example
> **Setup:** Worked problem-framing specification for a B2B SaaS churn-prevention system.

```text
Business Goal:     Reduce monthly subscription cancellations by triggering proactive CSM outreach.
Unit of Prediction: Active account at month-end snapshot t_0.
Target (y):        1 if account cancels within (t_0, t_0 + 30 days], else 0.
Features (X):      Usage counts, support tickets, billing tenure computed <= t_0.
Split Strategy:    Temporal split (train: months 1..9, val: month 10, test: months 11..12) + group_col=account_id.
Action Constraint: CSM team can only call 100 accounts/week -> Optimise Precision@100 and PR-AUC.
Baseline:          LogisticRegression on 5 summary usage features.
```

---

## 6. Edge Cases & Pitfalls

| Pitfall / Mistake | Why It Happens | Symptom / Failure | Fix |
| :--- | :--- | :--- | :--- |
| Optimising accuracy on 99:1 imbalanced data | Default metric reflex | 99% accuracy from predicting all-zero; 0% recall | Use PR-AUC, F1, or cost-weighted threshold |
| Ignoring label delay | Training on recent rows whose outcomes haven't matured | Systematic under-prediction of positives | Enforce maturity buffer `now - H` before labelling |
| Train/serving skew in feature timestamps | Offline table joins latest state instead of point-in-time `t_0` | High offline AUC, degraded live AUC | Enforce point-in-time feature snapshots |
| Unbounded scope ("build an AI for X") | No decision owner or SLA defined | Model never ships past notebook | Define decision action + owner before coding |

---

## 7. Best Practices
- Write a 1-page framing spec (entity, horizon, `t_0`, split rule, primary metric, baseline) before touching hyperparameters.
- Always pair a **model metric** (e.g., LogLoss for calibration) with a **business metric** (e.g., Recall@Top-K).
- Reserve the final test set for a single end-of-project evaluation; iterate on CV or a dedicated validation split.

---

## 8. When to Use & Comparison

| Framing Choice | Best For | Avoid When | Trade-Off |
| :--- | :--- | :--- | :--- |
| **Binary Classification** | Yes/No action above a risk threshold | Rank order matters more than calibrated probability, or cost varies by amount | Simple thresholding; loses severity magnitude |
| **Regression** | Continuous quantities (price, duration, demand) | Target is bounded categories or heavily censored | Directly models magnitude; sensitive to outliers |
| **Ranking / Top-K** | Fixed human review capacity (fraud queue, outreach) | Every item needs an absolute probability | Maximises budget efficiency; less interpretable globally |

---

## 9. Production Notes (Caching, Queues & Observability)
- **Caching:** Pre-compute batch scores when decisions happen on a schedule (daily/weekly); cache real-time feature vectors in Redis.
- **Background Work:** Asynchronous label-collection jobs join delayed ground truth (`t_0 + H`) back to logged predictions.
- **Telemetry:** Track prediction volume, score percentiles, feature missingness, and delayed-label ground-truth metrics.

---

## 10. Interview Questions

<details>
<summary>1. [Basic] How do you choose the right evaluation metric during problem framing?</summary>

- **Concise Answer:** Start from the business decision and error asymmetry: use RMSE/MAE for continuous errors, LogLoss/Brier when calibrated probabilities matter, PR-AUC or Precision@K for rare events with capped review capacity, and ROC-AUC for general ranking across thresholds.
- **Go Deeper:** In fraud or medical screening, false negatives cost orders of magnitude more than false positives, so threshold-tuned recall at fixed precision (or expected cost) beats raw accuracy.
- **Common Trap:** Reporting accuracy on imbalanced datasets or optimising RMSE when percentage error (MAPE/RMSLE) matches business impact.
</details>

<details>
<summary>2. [Intermediate] What is label latency (delayed feedback) and how do you handle it?</summary>

- **Concise Answer:** Label latency is the gap between prediction time `t_0` and when the true outcome `y` is known (e.g., 30-day default or 90-day churn). You handle it by excluding immature rows (`t_0 > now - H`) from training labels.
- **Go Deeper:** Including immature rows with `y=0` biases the model downward on recent cohorts. Alternatively, survival analysis or censored-loss formulations can use partial follow-up.
- **Common Trap:** Retraining nightly on yesterday's transactions and treating unpaid-yet-not-due invoices as non-defaults.
</details>

<details>
<summary>3. [Advanced] Why might a model with higher offline ROC-AUC perform worse in production?</summary>

- **Concise Answer:** Causes include data leakage in offline features, non-stationary distribution shift, misaligned metric (ROC-AUC vs. calibration or top-decile precision), or feedback loops where past model actions altered the observed population.
- **Go Deeper:** If a credit model rejects risky applicants, you never observe their true repayment outcome (selection bias / reject inference), distorting future retraining sets.
- **Common Trap:** Blaming the algorithm family instead of auditing the split strategy and feature timestamps.
</details>

---

## 11. Practice Exercises

<details>
<summary>Exercise 1: Frame an E-Commerce Return Prediction Problem</summary>

- **Task:** An e-commerce team wants to flag orders likely to be returned before shipping to offer sizing guidance. Define: (a) unit of prediction, (b) `t_0`, (c) target `y`, (d) two leaky features to avoid, and (e) primary metric.
- **Solution:**
  ```text
  (a) Unit: Individual order-line item at checkout.
  (b) t_0: Moment of checkout completion (before warehouse dispatch).
  (c) Target y: 1 if item is returned within 30 days of delivery, else 0.
  (d) Leaky features to avoid: shipping_carrier_delay, customer_support_return_ticket_count.
  (e) Primary metric: PR-AUC + Precision at chosen intervention rate (calibration via LogLoss).
  ```
</details>

---

## 12. Summary & Cheat Sheet
- Frame **decision -> target -> `t_0` -> split -> metric -> baseline** before modelling.
- Always enforce point-in-time feature boundaries (`<= t_0`) and label maturity (`<= now - H`).
- Align offline metrics with operational capacity and asymmetric error costs.

---

## 13. Further Reading
- [Google ML Rules of Thumb](https://developers.google.com/machine-learning/guides/rules-of-ml)
- [CS Fundamentals: ML Workflow](../../../07-cs-fundamentals/machine-learning-core/00-foundations/README.md)

---

**Navigation:** [Prev: 00 What Is ML](./00-what-is-ml-and-the-landscape.md) | [Module Index](./README.md) | [Next: 02 Environment & Project Layout](./02-environment-and-project-layout.md)
