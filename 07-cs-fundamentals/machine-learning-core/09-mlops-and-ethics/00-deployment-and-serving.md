# Deployment & Serving

> **Summary:** ML deployment and serving encompass the architectures, registries, and rollout strategies used to deliver reliable, low-latency predictions in production without training-serving skew.

| Attribute | Details |
| :--- | :--- |
| **Subject** | ML Core |
| **Level** | Intermediate |
| **Prerequisites** | [00-foundations](../00-foundations/README.md), [04-evaluation](../04-evaluation/README.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 25–30 min |
| **Status** | Complete |

---

## Table of Contents
- [1. What It Is](#1-what-it-is)
- [2. Why It Exists](#2-why-it-exists)
- [3. Intuition & Analogy](#3-intuition--analogy)
- [4. How It Works](#4-how-it-works)
- [5. Key Terms](#5-key-terms)
- [6. Worked Example / Numerical](#6-worked-example--numerical)
- [7. Advantages, Disadvantages & Trade-Offs](#7-advantages-disadvantages--trade-offs)
- [8. Comparison Table](#8-comparison-table)
- [9. Real-World Usage](#9-real-world-usage)
- [10. Common Misconceptions](#10-common-misconceptions)
- [11. Quick Revision](#11-quick-revision)
- [12. Interview Questions with Answers](#12-interview-questions-with-answers)
- [13. Practice Problems with Solutions](#13-practice-problems-with-solutions)
- [14. Further Reading](#14-further-reading)

---

## 1. What It Is

**Model deployment and serving** is the engineering discipline of packaging a trained ML model, its preprocessing logic, and its runtime dependencies into a reproducible service that produces predictions for downstream applications. It spans:
- **Inference Patterns:** Batch (offline scheduled), Online (synchronous REST/gRPC), and Streaming (event-driven).
- **Artifact & Feature Governance:** Model Registry (versioning, lineage, stage promotion) and Feature Store (consistent offline/online feature computation).
- **Safe Rollout Strategies:** Shadow, Canary, and Blue-Green deployments to validate production behaviour before full cutover.

---

## 2. Why It Exists

A model that achieves 0.95 AUC in a Jupyter notebook delivers zero business value until it serves real traffic reliably. Production introduces challenges absent in offline training:
1. **Training-Serving Skew:** Differences between how features are computed during training vs. inference silently degrade accuracy.
2. **Latency vs. Cost SLAs:** Real-time fraud or search ranking requires sub-50 ms p99 latency, whereas churn scoring can run overnight.
3. **Blast Radius Control:** Pushing a broken model binary or schema mismatch directly to 100% of users can cause immediate revenue loss or outages.

---

## 3. Intuition & Analogy

Think of a restaurant kitchen:
- **Batch Serving** is catering: you cook 1,000 meals overnight, box them up, and deliver them at noon. Highest throughput per dollar, zero wait at serving time, but you cannot customise a dish on the spot.
- **Online Serving** is cooking to order: a customer walks in, states preferences (real-time context), and receives a fresh dish in minutes—higher cost per dish and strict latency pressure.
- **Shadow Deployment** is having a new apprentice cook every order in parallel without serving their plates to customers, comparing their dishes against the head chef's until they are trusted.

---

## 4. How It Works

### End-to-End Serving & Rollout Architecture

```mermaid
flowchart LR
    Reg["Model Registry (Staging -> Prod)"] --> Router["Traffic Router / API Gateway"]
    FS["Feature Store (Online Low-Latency)"] --> Router
    Router -->|"95% Traffic"| Prod["v1 Production Model"]
    Router -->|"5% Traffic (Canary)"| Canary["v2 Canary Model"]
    Router -.->|"100% Mirrored (Shadow)"| Shadow["v2 Shadow Model (Logged Only)"]
```

### Key Serving Patterns
1. **Batch Inference:** Scheduled jobs (Spark, Airflow, dbt) read a snapshot of features, score millions of rows in bulk, and write predictions to a database or cache (e.g., Redis/DynamoDB) for fast key-value lookup.
2. **Online (Real-Time) Inference:** A stateless microservice (e.g., Triton, TorchServe, FastAPI/ONNX Runtime) receives an HTTP/gRPC request, fetches real-time features from an online Feature Store, runs forward pass, and returns predictions synchronously.
3. **Streaming Inference:** Event consumers (Kafka + Flink) score events continuously as they arrive, enabling near-real-time reactions without synchronous client blocking.

### Safe Rollout Strategies
- **Shadow (Dark Launch):** Mirror live production requests to the new model asynchronously; discard or log its predictions without returning them to users. Zero user impact, validates latency, memory, and output distribution.
- **Canary Rollout:** Route a small slice (e.g., 1% -> 5% -> 25% -> 100%) of live traffic to the new model while monitoring error rates, p99 latency, and business KPIs.
- **Blue-Green Deployment:** Maintain two identical environments (Blue = current, Green = new). Switch the load balancer atomically once Green passes smoke tests, enabling instant rollback.
- **Multi-Armed Bandits / A/B Testing:** Split users randomly to measure causal business impact (CTR, conversion) rather than just technical health.

---

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **Training-Serving Skew** | Discrepancy between feature values or preprocessing logic in training vs. production serving. |
| **Model Registry** | Centralised store tracking model binaries, hyperparameters, training data lineage, metrics, and lifecycle stages (`Staging`, `Production`, `Archived`). |
| **Feature Store** | Dual-layer system (offline warehouse + online low-latency key-value store) ensuring identical feature definitions in training and serving. |
| **Dynamic Batching** | Grouping concurrent incoming online requests into a mini-batch on the GPU/CPU for higher throughput within a latency budget. |
| **Quantisation / Distillation** | Model compression techniques (e.g., FP32 -> INT8) that reduce memory footprint and inference latency with minimal accuracy loss. |
| **p99 Latency** | The 99th percentile response time—99% of requests finish faster than this threshold. |

---

## 6. Worked Example / Numerical

### Capacity Planning for Online Serving
Suppose an e-commerce recommendation service must handle **10,000 requests/second (RPS)** at peak, with a **p99 latency SLA of 50 ms**.
Benchmarking a single model container (1 GPU / 4 vCPUs) shows:
- Sustainable throughput per replica: **250 RPS** at **p99 = 35 ms** (including 10 ms network/feature-lookup overhead).
- Required operational headroom: **20%** (for traffic spikes and rolling restarts).

Compute the minimum number of replicas:
$$\text{Base Replicas} = \frac{10{,}000}{250} = 40$$
$$\text{With 20\% Headroom} = \lceil 40 \times 1.20 \rceil = \lceil 48 \rceil = 48 \text{ replicas}$$

If instead this workload were **non-real-time** (e.g., daily email recommendations for 5M users), batch scoring at 5,000 rows/sec on 4 workers (20,000 rows/sec total) finishes in $\frac{5{,}000{,}000}{20{,}000} = 250 \text{ seconds} \approx 4.2 \text{ minutes}$, eliminating 24/7 GPU serving costs.

---

## 7. Advantages, Disadvantages & Trade-Offs

| Pattern | Advantages | Disadvantages / Trade-Offs |
| :--- | :--- | :--- |
| **Batch** | High throughput, low cost, simple retry/recovery, easy to pre-compute joins. | Stale predictions; cannot use real-time session context. |
| **Online** | Fresh predictions using live context; no wasted compute on inactive users. | Strict latency SLAs, complex autoscaling, higher infra cost, cascading failure risk. |
| **Shadow** | Zero user-facing risk; tests real production payloads and latency. | Doubles compute cost during shadow phase; cannot measure user-interaction feedback (e.g., clicks). |
| **Canary** | Measures real user impact on small blast radius; gradual confidence. | Requires sticky routing and careful metric segmentation; slower full rollout. |

---

## 8. Comparison Table

| Dimension | Batch Inference | Online Inference | Streaming Inference |
| :--- | :--- | :--- | :--- |
| **Trigger** | Cron / Schedule | Synchronous API call | Event arrival (Kafka/PubSub) |
| **Latency** | Hours to days | Milliseconds (10–200 ms) | Seconds (sub-second to a few sec) |
| **Cost Profile** | Pay only during job run | 24/7 provisioned + autoscaling | Continuous stream workers |
| **Freshness** | Snapshot at job time | Real-time request context | Near-real-time |
| **Best For** | Daily churn scores, email campaigns | Fraud check at checkout, search ranking | Real-time anomaly alerts, dynamic pricing |

---

## 9. Real-World Usage

- **Fraud Detection at Checkout:** Online serving (p99 < 50 ms) reading recent card velocity features from an online Feature Store (Redis/Feast) before approving a transaction.
- **Pre-Computed Recommendations:** Batch inference computes top-100 item candidates per user nightly into a key-value store, while a lightweight online ranker re-scores them with live cart context.
- **LLM / Deep Learning Serving:** Uses dynamic batching, KV-cache, and INT8/FP8 quantisation on Triton/vLLM to maximise GPU utilisation under strict time-to-first-token SLAs.

---

## 10. Common Misconceptions

1. **"Serialising only the model weights (e.g., `model.pkl`) is enough for deployment."**
   - *Reality:* You must bundle exact preprocessing pipelines (scalers, encoders, tokenisers) and pin library versions; otherwise, training-serving skew or runtime crashes occur.
2. **"Shadow deployment tells you whether the new model improves business KPIs like CTR."**
   - *Reality:* Shadow predictions are never shown to users, so you only observe technical health and prediction differences—not user reactions. Use Canary / A/B testing for causal KPIs.
3. **"Online serving is always better than batch serving."**
   - *Reality:* If predictions do not depend on sub-minute context and the entity set is bounded, batch + key-value cache is cheaper, simpler, and has near-zero serving latency.

---

## 11. Quick Revision

- **Batch vs. Online:** Batch wins on cost/throughput for bounded entities without live context; online wins when real-time context is required.
- **Training-Serving Skew:** Prevented by Feature Stores, unified preprocessing pipelines (e.g., `sklearn.Pipeline`, ONNX), and schema validation.
- **Model Registry:** Tracks version, lineage, metrics, and lifecycle stage (`Staging` -> `Production`).
- **Rollout Ladder:** Offline eval -> Shadow (zero user risk) -> Canary (small traffic slice) -> Blue-Green / Full rollout.
- **1-Minute Spoken Interview Answer:** "Deploying an ML model safely means choosing the right serving pattern and preventing training-serving skew. If predictions don't need live session context, batch scoring into a low-latency cache is cheapest and most reliable; otherwise, we use an online microservice backed by an online feature store and dynamic batching to meet p99 latency SLAs. To avoid breaking production, we promote versioned artifacts from a model registry through a staged rollout: first shadow testing to verify latency and output distributions with zero user impact, then a canary rollout on a small traffic percentage to validate business KPIs before scaling to 100%."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] When should you choose batch inference over real-time online inference?</summary>

- **Concise Answer (2–5 sentences):** Choose batch inference when predictions do not depend on real-time user context, the number of entities to score is bounded, and staleness of hours or a day is acceptable. Batch scoring is far cheaper, handles complex joins easily, and serves downstream apps with sub-millisecond cache lookups.
- **Go Deeper:** For example, nightly customer churn scoring or email marketing propensity only needs daily updates. Online inference becomes necessary when inputs arrive unpredictably (e.g., user search queries, checkout fraud) or rely on sub-second behavioural features.
- **Likely Follow-Up:** *Can you combine both?* Yes—a hybrid "two-stage" architecture uses batch jobs for heavy candidate generation and a fast online model for real-time re-ranking.
- **Common Trap:** Assuming batch means "slow for the user"—if batch results are written to Redis, the user-facing lookup is actually faster than running a live model!
</details>

<details>
<summary>2. [Basic] What is training-serving skew, and how do you prevent it?</summary>

- **Concise Answer (2–5 sentences):** Training-serving skew occurs when the feature distribution or transformation logic at inference time differs from what the model saw during training, causing silent accuracy drops. It is prevented by sharing one codebase/pipeline for preprocessing, using a Feature Store for consistent offline/online features, and logging production features to compare against training baselines.
- **Go Deeper:** Common causes include: (1) re-implementing Python pandas logic in Java/Go for serving, (2) data leakage in training features unavailable at serving time, and (3) missing-value imputation using global training stats that drift.
- **Likely Follow-Up:** *How do you detect it?* Log sampled serving feature vectors and run distribution checks (PSI/KS) against the training feature set, plus validate schema/ranges at the API boundary.
- **Common Trap:** Confusing training-serving skew (a bug/mismatch in pipelines) with external data drift (the real world changing over time).
</details>

<details>
<summary>3. [Intermediate] Compare Shadow, Canary, and Blue-Green deployments.</summary>

- **Concise Answer (2–5 sentences):** Shadow deployment mirrors live traffic to the new model asynchronously without returning its predictions to users, validating latency and stability with zero risk. Canary routes a small percentage of real users (e.g., 1–5%) to the new model to test live KPIs. Blue-Green runs two full environments and switches 100% of traffic atomically for instant rollback.
- **Go Deeper:** In practice, teams often combine them: Shadow first to catch crashes, memory leaks, and extreme score shifts; then Canary to verify business metrics and error rates; and Blue-Green infrastructure underneath to allow instant traffic cutback.
- **Likely Follow-Up:** *What is the main limitation of shadow testing?* It doubles inference compute during the test and cannot measure user-dependent outcomes (e.g., whether users click a new recommendation).
- **Common Trap:** Thinking Canary and A/B testing are identical—Canary focuses on operational safety and regression detection on a small slice, whereas A/B testing uses statistical power calculations to measure causal business lift.
</details>

<details>
<summary>4. [Intermediate] What role does a Model Registry play in MLOps?</summary>

- **Concise Answer (2–5 sentences):** A Model Registry is a versioned repository that stores trained model artifacts alongside their metadata: training code commit, dataset version, hyperparameters, evaluation metrics, and lifecycle stage (Staging, Production, Archived). It enables reproducibility, auditability, and automated CI/CD promotion gates.
- **Go Deeper:** Without a registry, teams lose track of which exact data and preprocessing pipeline produced `model_v3_final_FINAL.pkl`. Tools like MLflow, Weights & Biases, or SageMaker Model Registry enforce approval workflows before a model can be pulled by serving containers.
- **Likely Follow-Up:** *What should be stored alongside the model weights?* The exact preprocessing pipeline, input/output schema signature, and environment lockfile (`requirements.txt`/container digest).
- **Common Trap:** Treating Git alone as a model registry—Git is built for source code, not large binary weights and experiment lineage.
</details>

<details>
<summary>5. [Intermediate] How can you reduce online inference latency for a heavy neural network without changing the hardware?</summary>

- **Concise Answer (2–5 sentences):** You can apply model compression (quantisation from FP32 to INT8/FP16, pruning, or knowledge distillation into a smaller student model), export to an optimised runtime (ONNX Runtime, TensorRT), and enable dynamic batching or response caching for frequent queries.
- **Go Deeper:** Quantisation often cuts memory bandwidth and latency by 2–4x with <1% accuracy drop. For tabular/tree models, converting scikit-learn/XGBoost models to ONNX or compiled C++ runtimes (e.g., Treelite) eliminates Python overhead.
- **Likely Follow-Up:** *Why does dynamic batching help throughput more than single-request latency?* Batching amortises kernel launch and memory transfer overhead across multiple requests, slightly increasing wait time (e.g., 2–5 ms) in exchange for much higher RPS.
- **Common Trap:** Optimising the model forward pass before profiling—often 60%+ of serving latency is network I/O, JSON serialisation, or slow feature-store lookups.
</details>

<details>
<summary>6. [Intermediate] What is a Feature Store, and when is it worth the operational complexity?</summary>

- **Concise Answer (2–5 sentences):** A Feature Store is a centralised platform that computes, stores, and serves ML features consistently across an offline store (for training/batch) and an online low-latency store (for real-time inference). It is worth the complexity when multiple models reuse the same real-time aggregations (e.g., "user's 1-hour transaction count") and training-serving skew is a major risk.
- **Go Deeper:** It also solves **point-in-time correctness** during training data generation—preventing future leakage when joining historical event tables.
- **Likely Follow-Up:** *When is a Feature Store overkill?* For a single small team running one batch model with simple SQL transforms.
- **Common Trap:** Thinking a Feature Store replaces a data warehouse—it sits on top of warehouses/streams to serve ML-specific offline/online access patterns.
</details>

<details>
<summary>7. [Advanced] You deploy a new recommendation model as a 5% canary. Technical metrics (latency, 5xx errors) look great, but average order value drops by 12%. What could be happening?</summary>

- **Concise Answer (2–5 sentences):** Passing technical SLAs does not guarantee model quality—possible causes include training-serving skew (e.g., a swapped feature column or unscaled input), a feedback/objective mismatch (optimising clicks on cheap items instead of revenue), or a non-representative 5% traffic slice (e.g., bot traffic or a single region).
- **Go Deeper:** First, check feature distributions and prediction score histograms between control and canary to rule out skew. Next, verify randomisation (user-level sticky bucketing vs. request-level) and inspect segment-level metrics before rolling back.
- **Likely Follow-Up:** *How do you automate rollback for such silent failures?* Define automated canary analysis (ACA) gates on business/proxy metrics (e.g., prediction mean/variance bounds, CTR guardrails), not just HTTP 500s.
- **Common Trap:** Only monitoring system metrics (CPU, memory, HTTP status) in ML rollouts—ML models fail silently by returning HTTP 200 with garbage predictions.
</details>

<details>
<summary>8. [Advanced] How do you handle stateful or session-dependent features in a stateless online serving microservice?</summary>

- **Concise Answer (2–5 sentences):** Keep the model serving container stateless and externalise state into a low-latency online store (like Redis or DynamoDB) updated asynchronously by a streaming pipeline (like Kafka + Flink). Alternatively, pass recent session events directly in the inference request payload from the client/API gateway.
- **Go Deeper:** Passing recent clicks in the request payload avoids extra database round-trips and eliminates stale-read race conditions, while streaming into Redis handles longer rolling windows (e.g., 24-hour user aggregates).
- **Likely Follow-Up:** *What happens if the online feature store times out?* Implement graceful degradation: fall back to cached/default feature values or a simpler baseline model rather than failing the user request.
- **Common Trap:** Storing user session state in the local memory of serving pods—autoscaling and load-balanced requests will hit different pods and lose state.
</details>

---

## 13. Practice Problems with Solutions

### Problem 1: Choosing Serving Architecture
Design the serving architecture for two use cases:
1. **Use Case A:** Monthly credit-limit review for 2 million existing cardholders.
2. **Use Case B:** Real-time autocomplete query suggestions as a user types in a search bar (p99 < 30 ms).

<details>
<summary>Solution</summary>

- **Use Case A:** **Batch Inference.** Entities are fixed (2M cardholders), updates happen monthly, and latency is irrelevant. Run a scheduled Spark/Python job, log predictions to a warehouse, and expose results to internal underwriting systems.
- **Use Case B:** **Online Serving + Prefix Cache.** Requires <30 ms p99 latency on unpredictable user input. Use a lightweight, quantised model (or trie + fast neural scorer) behind an API gateway, with aggressive Redis/in-memory caching for popular prefixes and dynamic batching if GPU-backed.

</details>

### Problem 2: Rollout Plan
You trained a new fraud-detection model (`v2`) that improved offline PR-AUC by +4%. Describe a safe 3-step rollout plan to replace `v1`.

<details>
<summary>Solution</summary>

1. **Shadow Mode (100% mirrored traffic, 3–7 days):** Verify `v2` handles peak RPS within the 50 ms p99 SLA, has no memory leaks, and produces a calibrated score distribution close to `v1` without extreme spikes.
2. **Canary Rollout (1% -> 5% -> 25%, sticky by user/merchant):** Compare chargeback rates, false-positive decline rates, and customer support tickets against `v1` using automated guardrail alerts.
3. **Full Cutover (Blue-Green switch to 100%):** Keep `v1` warm for 24–48 hours for instant rollback, then archive `v1` in the Model Registry.

</details>

---

## 14. Further Reading
- [Google Cloud: MLOps Continuous Delivery and Automation Pipelines](https://cloud.google.com/architecture/mlops-continuous-delivery-and-automation-pipelines-in-machine-learning)
- [Made With ML: MLOps Course](https://madewithml.com/)
- [Martin Fowler: Continuous Delivery for Machine Learning (CD4ML)](https://martinfowler.com/articles/cd4ml.html)

---
**Navigation:** [Previous: —](./README.md) | [Module Index](./README.md) | [Next: Monitoring & Drift](./01-monitoring-and-drift.md)
