# 02: ML vs LLM vs RAG vs Agent Decision Guide

> A disciplined engineering framework for choosing between **deterministic rules**, **classical ML (`ml_toolkit`)**, **single-call LLMs**, **RAG**, and **multi-step Agents**—starting with the simplest, cheapest solution that meets your accuracy and latency SLA.

| Metadata | Value |
| :--- | :--- |
| **Level** | Beginner |
| **Prerequisites** | [`00-what-each-tool-is-for.md`](./00-what-each-tool-is-for.md), [`01-overlap-map-and-how-to-choose.md`](./01-overlap-map-and-how-to-choose.md) |
| **Time to Read** | 14 minutes |
| **Status** | Complete |
| **Version Baseline** | Cross-stack architecture guide (`Python` / `TypeScript`) |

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
- **Definition:** A **solution-tier decision guide** maps product requirements (data shape, latency budget, determinism, knowledge freshness, action autonomy) to the lowest-complexity AI/ML tier that solves the problem.
- **Problem Statement:** Defaulting to an autonomous LLM agent for every feature inflates latency (1–15s vs 5ms), explodes token spend, and introduces non-deterministic failure modes where a SQL query, regex, or gradient-boosted tree would be faster, cheaper, and more accurate.
- **Real-World Relevance:** The best production AI systems **cascade** from cheap/deterministic (rules -> small ML) to expensive/flexible (LLM -> RAG -> Agent), invoking each tier only when needed.

---

## 2. Core Concepts
The five solution tiers, ordered by increasing complexity, latency, and operational risk:

1. **Deterministic Rules / SQL / Regex:** Exact business logic, thresholds, schema validation, known lookups. Zero ML/LLM needed.
2. **Classical ML (`ml_toolkit` / ONNX):** Supervised or unsupervised models trained on structured/tabular features or fixed embeddings (e.g., LightGBM, Logistic Regression, Isolation Forest). Sub-10ms, calibrated, cheap.
3. **Single-Call LLM (Structured Output / Generation):** Summarization, classification without labeled training data, entity extraction, translation, tone rewriting—all context fits in one prompt.
4. **RAG (Retrieval-Augmented Generation):** Answers or generation grounded in private, changing, or large external corpora (docs, tickets, policies) with citations.
5. **Agent (Tool-Calling / Stateful Graph):** Dynamic multi-step planning, branching tool execution, iterative verification, or human-in-the-loop approvals where the exact sequence of steps cannot be hard-coded.

### When a Rule or Small ML Model Beats an LLM
A rule or small ML model (`ml_toolkit`) decisively beats an LLM when:
- **Inputs are tabular/numeric** (transaction amount, account age, click counts, sensor readings).
- **Latency budget is `< 50 ms`** (inline fraud scoring, real-time routing, ad/search ranking).
- **Calibrated probabilities are required** (e.g., `P(default) = 0.14` for expected-value thresholds).
- **Determinism & auditability are mandatory** (exact reproducibility, SHAP feature attributions, regulatory compliance).
- **Throughput is high and unit economics are tight** (millions of events/day where LLM token costs are prohibitive).

---

## 3. How It Works Internally
Follow this decision flowchart from top to bottom—stop at the first tier that satisfies the requirement:

```mermaid
flowchart TD
    S["New AI Feature Request"] --> R1{"Solvable with exact\nrules, SQL, or regex?"}
    R1 -->|Yes| T1["Tier 1: Deterministic Rules\n(0ms, 100% predictable)"]
    R1 -->|No| R2{"Tabular/numeric inputs\nwith labeled history or\n<50ms latency SLA?"}
    R2 -->|Yes| T2["Tier 2: Classical ML (ml_toolkit)\n(<10ms, calibrated, low cost)"]
    R2 -->|No| R3{"Needs private, large,\nor frequently updated docs?"}
    R3 -->|No| R4{"Single prompt -> output\n(extract, summarize, classify)?"}
    R4 -->|Yes| T3["Tier 3: Single-Call LLM\n(LangChain structured/streaming)"]
    R4 -->|No| T5["Tier 5: Agent / StateGraph\n(LangGraph / create_agent)"]
    R3 -->|Yes| R5{"Fixed retrieve -> generate\npipeline sufficient?"}
    R5 -->|Yes| T4["Tier 4: RAG Pipeline\n(LlamaIndex / Retriever + LLM)"]
    R5 -->|No, needs multi-step\ntools or HITL| T5
```

---

## 4. Interfaces & Abstractions
Each tier maps to specific ports in [`04-shared-interfaces-in-python-and-typescript.md`](./04-shared-interfaces-in-python-and-typescript.md):
- **Tier 2 (Classical ML):** `Predictor`, `FeatureExtractor`
- **Tier 3 (Single-Call LLM):** `LLMClient`
- **Tier 4 (RAG):** `Embedder`, `VectorStore`, `Retriever`, `Reranker`, `LLMClient`
- **Tier 5 (Agent):** `AgentRunner`, `Tool`, `LLMClient` (+ `Retriever` for agentic RAG)

---

## 5. Minimal Verified Example
A **tiered router** pattern combines Tier 1/2 with Tier 3/4 so most traffic never hits an expensive LLM:

```python
# application/tiered_router.py (illustrative routing pattern; ports in 04-shared-interfaces)
from typing import Protocol, Any

class Predictor(Protocol):
    def predict(self, features: dict[str, float]) -> dict[str, Any]: ...

class LLMClient(Protocol):
    async def generate(self, prompt: str) -> str: ...

class SupportRouter:
    def __init__(self, classifier: Predictor, llm: LLMClient) -> None:
        self._classifier = classifier
        self._llm = llm

    async def route(self, text: str, features: dict[str, float]) -> dict[str, Any]:
        # Tier 1: Deterministic rule
        if "password reset" in text.lower():
            return {"tier": "rule", "action": "send_reset_link"}
        # Tier 2: Fast ML classifier with confidence threshold
        pred = self._classifier.predict(features)
        if pred["confidence"] >= 0.90:
            return {"tier": "ml", "action": pred["label"], "confidence": pred["confidence"]}
        # Tier 3: Escalate ambiguous cases only to LLM
        reply = await self._llm.generate(f"Classify and draft reply: {text}")
        return {"tier": "llm", "action": "manual_or_draft", "reply": reply}
```

---

## 6. Edge Cases & Pitfalls

| Pitfall / Mistake | Why It Happens | Symptom / Failure | Fix |
| :--- | :--- | :--- | :--- |
| Using an Agent for a fixed 2-step workflow | "Agent" sounds more capable than a pipeline | Extra LLM planning round-trips, unpredictable tool calls | Replace with a deterministic pipeline (Retrieve -> Generate) |
| Using RAG when data is structured & relational | Dumping SQL tables into text chunks | Wrong aggregations ("how many orders last month?") | Use SQL / deterministic APIs (or Text-to-SQL with strict validation) |
| Using an LLM when `<20ms` SLA is required | Underestimating LLM TTFT (time-to-first-token) | API timeouts and cascading queue backlogs | Use `ml_toolkit` / ONNX (`<10ms`) or precompute in background |
| Skipping baseline rules before ML/LLM | Jumping straight to complex models | No baseline to prove the AI model actually adds lift | Always benchmark against a simple rule/heuristic baseline first |

---

## 7. Best Practices
- **Start at Tier 1 and climb only with evidence:** Prove why rules or classical ML fail before introducing an LLM, RAG, or an Agent.
- **Cascade tiers in production:** Use a fast ML classifier (`Predictor`) to handle 80–90% of high-confidence traffic and escalate only low-confidence edge cases to an LLM.
- **Separate retrieval from reasoning:** Even if you need an Agent later, build and evaluate the `Retriever` (Tier 4) independently first.

---

## 8. When to Use & Comparison

### Requirements-to-Solution Decision Table

| Requirement Profile | Recommended Tier | Primary Toolkit | Typical Latency | Determinism |
| :--- | :--- | :--- | :--- | :--- |
| Exact business rules, regex, SQL lookups | **Tier 1: Rules** | Plain Python / TS | `< 1 ms` | 100% deterministic |
| Tabular scoring, churn, fraud, anomaly, forecasting | **Tier 2: Classical ML** | `ml_toolkit` / ONNX | `1–20 ms` | Deterministic (given fixed model) |
| Unstructured extraction, summary, zero-shot classification | **Tier 3: Single-Call LLM** | LangChain (`LLMClient`) | `300–2000 ms` | Low variance at `temperature=0` |
| Q&A over private/changing docs with citations | **Tier 4: RAG** | LlamaIndex + `LLMClient` | `500–3000 ms` | Grounded in retrieved chunks |
| Dynamic multi-tool planning, retries, HITL approvals | **Tier 5: Agent** | LangGraph / `create_agent` | `2–30+ s` | Non-deterministic path (bounded by graph) |

---

## 9. Production Notes (Caching, Queues & Observability)
- **Caching:** Rules and Tier 2 ML predictions are cheap, but Tier 3/4 LLM and embedding calls should be cached in Redis (`Cache` port) to cut p95 latency and cost.
- **Background Work:** Tier 4 ingestion and Tier 5 long-running agents belong on Redis queues (`BullMQ` / `arq` / `Celery`) with `202 Accepted` + polling/SSE.
- **Telemetry:** Tag OTel spans with the tier used (`ai.tier = "rule" | "ml" | "llm" | "rag" | "agent"`) alongside `gen_ai.*` metrics so you can track escalation rates and cost per resolved request.

---

## 10. Interview Questions

<details>
<summary>1. [Basic] A product manager asks for an "AI Agent" to flag fraudulent credit card transactions in under 30ms. What do you recommend?</summary>

- **Concise Answer:** Recommend a **Tier 2 Classical ML model** (e.g., LightGBM or XGBoost via `ml_toolkit` or ONNX) combined with Tier 1 deterministic rules—not an LLM or Agent. An LLM call alone exceeds 30ms TTFT, cannot natively reason over raw tabular feature distributions as well as a GBDT, and costs far more per transaction.
- **Go Deeper:** You can still use an LLM/Agent *asynchronously* (Tier 5) in a background queue to draft investigation summaries for human fraud analysts after the real-time ML model flags a transaction.
- **Common Trap:** Trying to "optimize" an LLM prompt to meet a 30ms real-time scoring SLA.
</details>

<details>
<summary>2. [Intermediate] When should you use RAG (Tier 4) instead of fine-tuning an LLM (Tier 3)?</summary>

- **Concise Answer:** Use RAG when knowledge changes frequently, requires per-user/tenant access control (ACLs), or needs verifiable source citations. Fine-tuning is for teaching a model a consistent output style, domain tone, or specialized format—not for storing mutable facts.
- **Go Deeper:** In production, RAG also lets you delete or update a single document in the `VectorStore` immediately (crucial for GDPR/compliance), whereas unlearning facts from model weights is impractical.
- **Common Trap:** Assuming fine-tuning eliminates hallucinations or replaces retrieval for up-to-date enterprise data.
</details>

<details>
<summary>3. [Advanced] How does a ML-to-LLM cascade reduce both cost and error rates?</summary>

- **Concise Answer:** A fast, calibrated ML classifier (`Predictor`) handles clear high-confidence cases (e.g., `confidence >= 0.90` or `<= 0.10`) in `<10ms` for near-zero cost, routing only the ambiguous middle band to an LLM (`LLMClient`). This cuts LLM token spend by 70–90% while reserving LLM reasoning for genuinely hard edge cases.
- **Go Deeper:** Calibrating the ML model's probabilities (via Platt scaling or isotonic regression in `ml_toolkit`) is essential so the confidence threshold reflects true empirical accuracy.
- **Common Trap:** Using raw uncalibrated `predict_proba` scores from tree models or SVMs as a routing threshold.
</details>

---

## 11. Practice Exercises

<details>
<summary>Exercise 1: Classify Five Features by Tier</summary>

- **Task:** Assign each feature to Tier 1 (Rules), Tier 2 (Classical ML), Tier 3 (Single-Call LLM), Tier 4 (RAG), or Tier 5 (Agent):
  1. Validate that an uploaded invoice total equals `sum(line_items)`.
  2. Predict whether a SaaS trial user will convert in 14 days based on usage telemetry.
  3. Extract `{vendor, date, total}` JSON from an OCR'd receipt text.
  4. Answer employee questions about the current 2026 HR handbook with page citations.
  5. Investigate a production alert by querying metrics, checking recent deploys, and opening a draft PR/ticket for human approval.
- **Solution:**
```text
1. Tier 1 (Deterministic Rules) — exact arithmetic check.
2. Tier 2 (Classical ML)        — tabular telemetry classification.
3. Tier 3 (Single-Call LLM)     — structured extraction from unstructured text.
4. Tier 4 (RAG)                 — grounded Q&A over mutable policy docs with citations.
5. Tier 5 (Agent)               — dynamic multi-tool investigation + HITL approval.
```
</details>

---

## 12. Summary & Cheat Sheet
- **Climb the ladder only when needed:** Rules -> Classical ML -> Single-Call LLM -> RAG -> Agent.
- **Small ML beats LLMs** on tabular data, `<50ms` latency, calibrated probabilities, and high-volume unit economics.
- **RAG beats Agents** when the retrieval-then-generate path is fixed.
- **Cascade tiers** in production to get ML speed on common cases and LLM flexibility on edge cases.

---

## 13. Further Reading
- [Anthropic: Building Effective Agents (Workflows vs Agents)](https://www.anthropic.com/engineering/building-effective-agents)
- [Google Cloud: Rules of Machine Learning](https://developers.google.com/machine-learning/guides/rules-of-ml)
- [OpenAI: A Practical Guide to Building Agents](https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf)

---

**Navigation:** [Prev: Overlap Map & How to Choose](./01-overlap-map-and-how-to-choose.md) | [Module Index](./README.md) | [Next: Reference Architecture (Ports & Adapters)](./03-reference-architecture-ports-and-adapters.md)
