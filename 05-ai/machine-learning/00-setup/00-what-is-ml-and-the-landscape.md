# What Is Machine Learning and the Landscape

> Machine Learning (ML) learns decision rules directly from data rather than hard-coding `if/else` logic; this note maps where classical tabular ML shines versus deep learning and rules engines.

| Metadata | Value |
| :--- | :--- |
| **Level** | Beginner |
| **Prerequisites** | [Module Index](./README.md) |
| **Time to Read** | 12 minutes |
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
- **Definition:** Traditional software maps inputs to outputs using human-written rules (`program(x) -> y`). Machine Learning inverts this: given historical pairs `(x, y)` (or `x` alone), an optimisation algorithm discovers a parameterised function `f_theta(x) -> y_hat` that generalises to unseen inputs.
- **Problem Statement:** Human-authored heuristics collapse when signals interact non-linearly across dozens of features (fraud scoring, churn prediction, demand forecasting, credit risk). Rules also rot silently as distributions shift.
- **Real-World Relevance:** In production engineering, ~80% of business-critical ML workloads run on structured/tabular data (databases, event logs, feature stores) where tree ensembles (`XGBoost`, `LightGBM`, `RandomForest`) and linear models outperform deep neural networks on accuracy-per-dollar, latency, and auditability.

---

## 2. Core Concepts
- **Key Terms & Invariants:**
  - **AI (Artificial Intelligence):** Broad umbrella for systems exhibiting intelligent behaviour (search, planning, symbolic logic, ML).
  - **ML (Machine Learning):** Statistical pattern extraction from data via optimisation.
  - **DL (Deep Learning):** Subset of ML using multi-layer neural networks (`PyTorch`) for unstructured modalities (vision, audio, text, graphs).
  - **Classical / Tabular ML:** Linear models, SVMs, k-NN, Naive Bayes, Decision Trees, Random Forests, Gradient Boosted Decision Trees (GBDTs), clustering, and dimensionality reduction.
  - **Foundation / GenAI Models:** Pre-trained large transformers adapted via prompting, RAG, or fine-tuning (`05-ai/langchain/`, `05-ai/rag/`).
- **Mental Model:** Think of **rules** as a hand-drawn map, **classical ML** as a surveyor fitting elevation contours to tabular GPS measurements, and **deep learning** as a camera-and-lidar stack that first has to learn what a road looks like from raw pixels.

---

## 3. How It Works Internally

```mermaid
flowchart LR
    A[Raw Domain Problem] --> B{Data Modality?}
    B -->|Deterministic rules suffice| C[Rule Engine / SQL]
    B -->|Tabular / Structured| D[Classical ML: Linear, Tree, GBDT]
    B -->|Images, Audio, Raw Text| E[Deep Learning / Pretrained LLM]
    D --> F[Predict + Calibrate + Monitor]
    E --> F
```

1. **Representation vs. Feature Engineering:** Classical ML relies on domain-informed columns (ratios, aggregations, lags, encodings). Deep learning learns hierarchical representations end-to-end from raw tensors.
2. **Inductive Bias:** Linear models assume additive linear boundaries; trees assume axis-aligned rectangular splits; k-NN assumes local smoothness in feature space. Choosing the right inductive bias is why small-to-medium tabular datasets favour classical ML.

---

## 4. Interfaces & Abstractions
- In this track, every model family shares a single scikit-learn-compatible estimator contract (`fit(X, y)`, `predict(X)`, `predict_proba(X)` or `transform(X)`), wrapped once in `ml_toolkit`:
  - Toolkit overview: [04 Toolkit Installation and Overview](./04-toolkit-installation-and-overview.md)
  - Core theory companion: [`../../../07-cs-fundamentals/machine-learning-core/00-foundations/README.md`](../../../07-cs-fundamentals/machine-learning-core/00-foundations/README.md)

---

## 5. Minimal Verified Example
> **Setup:** Conceptual landscape check — no Python execution required here; runnable toolkit code starts in [04 Toolkit Installation and Overview](./04-toolkit-installation-and-overview.md).

```text
Decision Checklist for a New Problem:
1. Can 5–10 deterministic SQL/Python rules solve 95% of cases? -> Do NOT use ML.
2. Is the data a table (rows = entities, cols = features) with < 10M rows? -> Classical ML (Linear/GBDT).
3. Is the input raw text, images, audio, or video? -> Deep Learning / Pretrained Foundation Model.
```

---

## 6. Edge Cases & Pitfalls

| Pitfall / Mistake | Why It Happens | Symptom / Failure | Fix |
| :--- | :--- | :--- | :--- |
| Using Deep Learning on 5,000 tabular rows | Hype-driven architecture choice | Overfits severely, slow training, brittle tuning | Start with Ridge/LogisticRegression, then GBDT |
| Using ML when deterministic rules work | Treating ML as a hammer | Unnecessary infra, drift monitoring burden | Ship a rule/SQL baseline first |
| Ignoring data generation process | Assuming iid rows when data is time-ordered | Inflated offline metrics, production collapse | Frame temporal splits upfront |
| Conflating prediction with causation | Correlation learned by `f(x)` mistaken for treatment effect | Wrong policy interventions | Use causal inference / A/B tests for interventions |

---

## 7. Best Practices
- Always build a non-ML or trivial baseline (majority class, global mean, simple heuristic) before training any model.
- Match model complexity to data size and signal-to-noise ratio.
- Keep tabular pipelines deterministic, versioned, and inspectable (`ml_toolkit`).

---

## 8. When to Use & Comparison

| Option | Best For | Avoid When | Trade-Off |
| :--- | :--- | :--- | :--- |
| **Rule Engine / Heuristics** | Known invariants, regulatory thresholds, < 100 cases | High-dimensional interactions, shifting patterns | Zero training data needed; brittle to maintain at scale |
| **Classical Tabular ML** | Structured tables, 500–10M rows, strict latency/explainability | Raw pixels, audio, long-form text | Fast, interpretable, strong accuracy; needs feature engineering |
| **Deep Learning / LLMs** | Unstructured modalities, massive corpora, semantic tasks | Small tabular datasets, tight CPU-only latency budgets | Learns features automatically; high compute & opacity |

---

## 9. Production Notes (Caching, Queues & Observability)
- **Caching:** Cache idempotent feature lookups and deterministic batch predictions in Redis with schema-versioned keys.
- **Background Work:** Offload batch scoring, drift checks, and retraining jobs to async worker queues.
- **Telemetry:** Log model version, feature schema hash, prediction distribution, and p95/p99 latency from day one.

---

## 10. Interview Questions

<details>
<summary>1. [Basic] When should you NOT use Machine Learning?</summary>

- **Concise Answer:** Avoid ML when the problem is deterministic, easily expressed in a few maintainable rules, lacks historical ground-truth labels (with no proxy), or has a tiny error tolerance where formal verification is required.
- **Go Deeper:** ML introduces data pipelines, label-delay risks, concept drift, and probabilistic errors; if a 20-line SQL query achieves 99% accuracy, ML adds negative ROI.
- **Common Trap:** Proposing a neural network or GBDT without first asking whether a heuristic or lookup table solves the business need.
</details>

<details>
<summary>2. [Intermediate] Why do tree ensembles (XGBoost/LightGBM) usually beat MLPs on tabular data?</summary>

- **Concise Answer:** Tree ensembles naturally handle unscaled heterogeneous features, missing values, irregular axis-aligned decision boundaries, and uninformative columns, whereas standard MLPs struggle with rotational invariance and uninformative features on small-to-medium tables.
- **Go Deeper:** Tabular data often has sharp threshold effects (e.g., `age < 25` or `debt_to_income > 0.43`) that trees isolate in a few splits, while smooth neural activations expend capacity approximating step functions.
- **Common Trap:** Claiming deep learning always wins with enough data; on structured tables, GBDTs remain competitive even at millions of rows.
</details>

<details>
<summary>3. [Intermediate] What is the difference between prediction and causal inference in ML?</summary>

- **Concise Answer:** Prediction estimates `P(Y | X = x)` (observational association), while causal inference estimates `P(Y | do(X = x))` (the effect of an active intervention).
- **Go Deeper:** A churn model may learn that "calling support" predicts churn, so suppressing support calls would look good to a naive predictor while actually increasing churn.
- **Common Trap:** Using feature importance (e.g., SHAP) to prescribe business actions as if features were causal levers.
</details>

---

## 11. Practice Exercises

<details>
<summary>Exercise 1: Classify Five Real-World Problems</summary>

- **Task:** For each problem, choose **Rules**, **Classical Tabular ML**, or **Deep Learning/LLM**, and state why:
  1. Validating whether an uploaded invoice PDF date is in the future.
  2. Predicting 30-day loan default from 40 credit-bureau columns.
  3. Classifying skin-lesion dermatology photographs.
  4. Flagging anomalous API latency spikes across 200 microservice metrics.
  5. Summarising 50-page legal contracts.
- **Solution:**
  ```text
  1. Rules (deterministic date comparison).
  2. Classical Tabular ML (structured columns, auditability -> LogisticRegression / GBDT).
  3. Deep Learning (raw image pixels -> CNN / Vision Transformer).
  4. Classical Tabular ML (Isolation Forest / statistical thresholds on tabular telemetry).
  5. Deep Learning / LLM (unstructured long-form text).
  ```
</details>

---

## 12. Summary & Cheat Sheet
- Use **Rules** for deterministic logic; **Classical ML** for structured tables; **Deep Learning/LLMs** for unstructured modalities.
- Always compare against a trivial baseline before celebrating model metrics.
- Predictive accuracy does not imply causal validity.

---

## 13. Further Reading
- [scikit-learn: Choosing the Right Estimator](https://scikit-learn.org/stable/machine_learning_map.html)
- [CS Fundamentals: Machine Learning Core](../../../07-cs-fundamentals/machine-learning-core/README.md)

---

**Navigation:** [Prev: Module Index](./README.md) | [Module Index](./README.md) | [Next: 01 Workflow & Problem Framing](./01-workflow-and-problem-framing.md)
