# Types of Learning

> Every ML problem falls into a learning paradigm defined by **what supervision signal is available**—explicit labels, raw structure, partial labels, or delayed environment rewards.

| Metadata | Value |
| :--- | :--- |
| **Level** | Beginner |
| **Prerequisites** | [Module 00 Setup](../00-setup/README.md) |
| **Time to Read** | 12 minutes |
| **Status** | Complete |
| **Version Baseline** | Theory-only (track-wide) |

---

## Table of Contents
1. [What & Why](#1-what--why)
2. [Core Concepts](#2-core-concepts)
3. [How It Works Internally](#3-how-it-works-internally)
4. [Interfaces & Abstractions](#4-interfaces--abstractions)
5. [Minimal Worked Numeric Example](#5-minimal-worked-numeric-example)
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
- **Definition:** Learning paradigms categorise ML algorithms by the feedback signal used to update model parameters: paired input-output examples (supervised), input structure alone (unsupervised), mixed labelled/unlabelled pools (semi-supervised), pretext tasks generated from data itself (self-supervised), or trial-and-error rewards from an environment (reinforcement).
- **Problem Statement:** Misidentifying the learning paradigm wastes months—for example, forcing supervised classification when no reliable labels exist, or using unsupervised clustering when a small labelled sample would support supervised learning.
- **Real-World Relevance:** Roughly 85% of enterprise tabular ML is **supervised**, 10% is **unsupervised** (segmentation, anomaly detection, PCA), and the remainder spans **recommenders**, **time-series**, and **reinforcement learning**.

---

## 2. Core Concepts
- **Supervised Learning:** Given pairs `(x_i, y_i)`, learn `f(x) -> y_hat` minimising a loss `L(y, y_hat)`. Splits into **Regression** (`y` continuous) and **Classification** (`y` discrete).
- **Unsupervised Learning:** Given only `X`, discover latent structure—clusters (`k-Means`, `DBSCAN`), density/anomalies (`IsolationForest`), or low-dimensional manifolds (`PCA`, `UMAP`).
- **Semi-Supervised Learning:** Combine a small labelled set `D_L` with a large unlabelled set `D_U` (via pseudo-labelling or consistency regularisation) when labelling is expensive.
- **Self-Supervised Learning:** Create supervisory targets automatically from the input itself (e.g., masked token prediction in LLMs, masked tabular feature reconstruction).
- **Reinforcement Learning (RL):** An agent observes state `s_t`, takes action `a_t`, receives scalar reward `r_t`, and transitions to `s_{t+1}`, optimising expected cumulative discounted return `G_t`.

---

## 3. How It Works Internally

```mermaid
flowchart TD
    A[Available Feedback Signal?] --> B{Explicit Labels y?}
    B -->|All rows| C[Supervised: Regression / Classification]
    B -->|Few rows + many unlabelled| D[Semi-Supervised / Active Learning]
    B -->|No labels| E{Sequential Actions & Rewards?}
    E -->|No| F[Unsupervised: Clustering / Dim Reduction / Anomaly]
    E -->|Yes| G[Reinforcement Learning: MDP / Policy / Value]
```

1. **Supervision Density:** Supervised learning receives dense per-row feedback; RL receives sparse, delayed, action-dependent feedback where credit assignment across time is the core challenge.
2. **Evaluation Difference:** Supervised models are evaluated against held-out ground truth `y`; unsupervised models rely on internal geometry metrics (Silhouette, reconstruction error) or downstream task lift.

---

## 4. Interfaces & Abstractions
- **Theory Companion:** [`../../../07-cs-fundamentals/machine-learning-core/README.md`](../../../07-cs-fundamentals/machine-learning-core/README.md)
- **Track Mapping:** Supervised (`04-regression-models/`, `05-classification-models/`), Unsupervised (`06-clustering-models/`, `07-dimensionality-reduction-models/`, `08-anomaly-detection-models/`), RL (`12-reinforcement-learning-models/`).

---

## 5. Minimal Worked Numeric Example
Consider 4 customer accounts described by `(monthly_spend, support_tickets)`:

| Account | `monthly_spend` | `support_tickets` | Supervised Label (`churned`) | Unsupervised Cluster (`k=2`) |
| :---: | :---: | :---: | :---: | :---: |
| A | $120 | 0 | `0` (Retained) | Cluster 1 (High-spend, low-ticket) |
| B | $110 | 1 | `0` (Retained) | Cluster 1 (High-spend, low-ticket) |
| C | $25 | 5 | `1` (Churned) | Cluster 2 (Low-spend, high-ticket) |
| D | $30 | 4 | *(unlabelled)* | Cluster 2 (Low-spend, high-ticket) |

- **Supervised** trains only on A, B, C (where `churned` is known) to predict `P(churn | spend, tickets)` for D.
- **Unsupervised** ignores `churned` completely and groups `{A, B}` vs. `{C, D}` by Euclidean proximity.
- **Semi-Supervised** uses `{A, B, C}` to assign a high-confidence pseudo-label `churned = 1` to D, then retrains on all 4 rows.

---

## 6. Edge Cases & Pitfalls

| Pitfall / Mistake | Why It Happens | Symptom / Failure | Fix |
| :--- | :--- | :--- | :--- |
| Using clustering as a substitute for classification | Labels exist or can be cheaply sampled | Clusters don't align with business classes | Label 200–500 rows and train a supervised baseline |
| Applying RL to static contextual problems | Confusing multi-step MDP with single-step bandits | High variance, slow convergence | Use contextual bandits or supervised uplift |
| Pseudo-labelling noisy predictions | Low confidence threshold in semi-supervised loop | Confirmation bias amplifies early errors | Pseudo-label only high-confidence (`>= 0.95`) predictions |
| Ignoring selection bias in logged feedback | Treating observed clicks as random labels | Model reinforces existing UI/policy bias | Use inverse propensity weighting or randomised exploration |

---

## 7. Best Practices
- Default to **supervised learning** whenever reliable ground-truth labels can be collected.
- Use **active learning** (labelling the most uncertain points first) before complex semi-supervised pipelines.
- Pair unsupervised anomaly/clustering outputs with human-in-the-loop validation or downstream supervised checks.

---

## 8. When to Use & Comparison

| Paradigm | Best For | Avoid When | Trade-Off |
| :--- | :--- | :--- | :--- |
| **Supervised** | Clear historical targets (`price`, `fraud`, `churn`) | Labels are impossible or prohibitively costly | Highest accuracy; requires labelled data |
| **Unsupervised** | Exploratory segmentation, compression, novel anomalies | You have a specific target variable to predict | Zero labels needed; harder to validate objectively |
| **Semi-Supervised** | 100 labelled + 100,000 unlabelled rows | Unlabelled distribution differs from labelled | Amplifies small label budgets; risks error propagation |
| **Reinforcement** | Sequential control, robotics, dynamic pricing policies | Static one-shot predictions | Optimises long-term reward; sample-inefficient |

---

## 9. Production Notes (Caching, Queues & Observability)
- **Caching:** Cache unsupervised cluster centroids and embedding projections in memory/Redis for sub-millisecond assignment.
- **Background Work:** Run pseudo-labelling and human-annotation queues asynchronously.
- **Telemetry:** Track label coverage rate, pseudo-label acceptance rate, and cluster-drift proportions.

---

## 10. Interview Questions

<details>
<summary>1. [Basic] How does unsupervised learning differ from supervised learning in evaluation?</summary>

- **Concise Answer:** Supervised learning evaluates predictions directly against known ground-truth labels `y` (RMSE, F1, AUC), whereas unsupervised learning has no `y` and relies on intrinsic geometric metrics (Silhouette score, inertia, explained variance) or downstream task utility.
- **Go Deeper:** Intrinsic metrics can be gamed (e.g., increasing `k` in k-Means always lowers inertia), so production clustering must be validated against business KPIs or cluster stability.
- **Common Trap:** Comparing k-Means inertia across different `k` values without penalising complexity (elbow/BIC/Silhouette).
</details>

<details>
<summary>2. [Intermediate] What is the difference between semi-supervised learning and self-supervised learning?</summary>

- **Concise Answer:** Semi-supervised learning uses a mix of human-labelled and unlabelled data to solve a specific target task, whereas self-supervised learning generates synthetic targets directly from unlabelled data (pretext tasks) to learn general representations.
- **Go Deeper:** Modern foundation models pre-train with self-supervision (next-token prediction) and then fine-tune with supervised or RL feedback.
- **Common Trap:** Using the two terms interchangeably when discussing pseudo-labelling vs. masked pre-training.
</details>

<details>
<summary>3. [Intermediate] When should you choose a contextual bandit over full Reinforcement Learning?</summary>

- **Concise Answer:** Choose a contextual bandit when each action yields an immediate reward without affecting future state transitions (e.g., ad placement, email subject line), and reserve full RL for sequential problems where actions change future states.
- **Go Deeper:** Contextual bandits avoid the credit-assignment variance of multi-step MDPs (discount factor `gamma = 0`), converging orders of magnitude faster.
- **Common Trap:** Modelling stateless recommendation clicks as a full MDP.
</details>

---

## 11. Practice Exercises

<details>
<summary>Exercise 1: Map Four Business Scenarios to Learning Paradigms</summary>

- **Task:** Identify the learning paradigm for: (1) Predicting house sale price from square footage; (2) Grouping 1M shoppers with no target column; (3) Classifying 50,000 support emails when only 300 are tagged; (4) Learning a warehouse robot's navigation policy.
- **Solution:** (1) Supervised Regression; (2) Unsupervised Clustering; (3) Semi-Supervised (or Active Learning) Classification; (4) Reinforcement Learning.
</details>

---

## 12. Summary & Cheat Sheet
- **Supervised:** `(X, y)` -> Regression / Classification.
- **Unsupervised:** `X` -> Clustering / Dimensionality Reduction / Anomaly Detection.
- **Semi-Supervised:** Small `D_L` + large `D_U`.
- **Self-Supervised:** Pretext labels derived from `X` itself.
- **Reinforcement:** `(state, action, reward, next_state)` sequential optimisation.

---

## 13. Further Reading
- [CS Fundamentals: Foundations of ML](../../../07-cs-fundamentals/machine-learning-core/00-foundations/README.md)
- [scikit-learn User Guide](https://scikit-learn.org/stable/user_guide.html)

---

**Navigation:** [Prev: Module Index](./README.md) | [Module Index](./README.md) | [Next: 01 Bias-Variance Tradeoff](./01-bias-variance-tradeoff.md)
