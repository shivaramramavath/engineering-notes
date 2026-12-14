# 00: What Each Tool Is For (`ml_toolkit`, LangChain, LangGraph, LlamaIndex)

> Clear role boundaries for the four core AI/ML toolkits used in production backends—what each tool excels at, where it sits in your application architecture, and what it is explicitly **not** designed to replace.

| Metadata | Value |
| :--- | :--- |
| **Level** | Beginner |
| **Prerequisites** | [`../../machine-learning/README.md`](../../machine-learning/README.md), [`../../langchain/README.md`](../../langchain/README.md), [`../../langgraph/README.md`](../../langgraph/README.md), [`../../llamaindex/README.md`](../../llamaindex/README.md) |
| **Time to Read** | 12 minutes |
| **Status** | Complete |
| **Version Baseline** | Python `3.14` / Node `24` / LangChain `1.x` / LangGraph `1.x` / LlamaIndex `0.12+` |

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
- **Definition:** Production AI applications rarely rely on a single library. Instead, they compose four specialized toolkits—**Classical ML (`ml_toolkit`)**, **LangChain**, **LangGraph**, and **LlamaIndex**—behind clean application ports.
- **Problem Statement:** Teams frequently misuse one tool for another's job (e.g., prompting an LLM to predict tabular churn instead of training a GBDT, or building a multi-day human-approval workflow in a stateless LCEL chain). That causes high latency, unpredictable costs, and brittle state management.
- **Real-World Relevance:** Assigning each toolkit to its native strength keeps p95 latency low, makes unit testing deterministic, and prevents vendor or framework lock-in inside your HTTP/queue handlers.

---

## 2. Core Concepts

| Toolkit | Primary Role | Core Strengths | What It Is **NOT** |
| :--- | :--- | :--- | :--- |
| **Classical ML (`ml_toolkit`)** | Numeric/tabular prediction, classification, clustering, anomaly detection, forecasting | Sub-10ms inference, deterministic outputs, calibrated probabilities, SHAP explainability, low cost | Not a generative text engine, not an unstructured document Q&A system, not a multi-step tool orchestrator |
| **LangChain (`v1.x`)** | Composable LLM I/O, structured extraction, tool calling, single-loop agents (`create_agent` / `createAgent`) | Provider-agnostic `BaseChatModel`, Pydantic/Zod structured output, LCEL composition, `AgentMiddleware` | Not a durable long-running state machine, not a full document-ingestion ETL pipeline, not a replacement for tabular ML |
| **LangGraph (`v1.x`)** | Stateful, cyclic, durable multi-step agent & workflow orchestration | Explicit `StateGraph`, durable checkpointing (`thread_id`), human-in-the-loop (`interrupt`/`Command`), time-travel & replay | Not a prompt-templating library, not a document parser/chunker, not a low-latency tabular scorer |
| **LlamaIndex** | Data-centric RAG, document ingestion, indexing, hybrid retrieval, and event-driven `Workflow`s | Rich connectors/parsers, hierarchical/parent-child indexing, query engines, rerankers, structured `Workflow` steps | Not a general-purpose HTTP web framework, not a classical tabular ML trainer, not a replacement for explicit graph checkpointing when complex branching/replay is primary |

- **Mental Model:**
  - **`ml_toolkit`** is your **fast statistical calculator** (numbers in, calibrated scores/labels out).
  - **LangChain** is your **LLM adapter & single-turn/short-loop toolkit** (prompts, schemas, tools, streaming).
  - **LangGraph** is your **durable workflow state machine** (explicit state, cycles, checkpoints, human approvals).
  - **LlamaIndex** is your **knowledge & retrieval engine** (ingest, chunk, index, retrieve, rerank).

---

## 3. How It Works Internally
In a well-structured backend, your HTTP/queue handlers never import `sklearn`, `langchain_core`, `langgraph`, or `llama_index` directly. Application services depend on **ports**, and each toolkit lives inside an **adapter**:

```mermaid
flowchart LR
    API["HTTP / Queue Handler"] --> SVC["Application Service"]
    SVC --> P1["Predictor Port"]
    SVC --> P2["LLMClient Port"]
    SVC --> P3["Retriever Port"]
    SVC --> P4["AgentRunner Port"]
    P1 --> A1["ml_toolkit Adapter (Python / ONNX)"]
    P2 --> A2["LangChain Adapter (ChatModel / Structured)"]
    P3 --> A3["LlamaIndex Adapter (Index / Reranker)"]
    P4 --> A4["LangGraph Adapter (StateGraph / Checkpointer)"]
```

---

## 4. Interfaces & Abstractions
- Each toolkit maps cleanly to one or more of the 13 shared ports defined in [`04-shared-interfaces-in-python-and-typescript.md`](./04-shared-interfaces-in-python-and-typescript.md):
  - `ml_toolkit` -> `Predictor`, `FeatureExtractor`
  - LangChain -> `LLMClient`, `Tool`, `AgentRunner` (for simple `create_agent` loops)
  - LangGraph -> `AgentRunner` (for stateful/HITL `StateGraph` workflows)
  - LlamaIndex -> `DocumentStore`, `Embedder`, `VectorStore`, `Retriever`, `Reranker`
- For tool internals, see:
  - [`../../machine-learning/README.md`](../../machine-learning/README.md)
  - [`../../langchain/README.md`](../../langchain/README.md)
  - [`../../langgraph/README.md`](../../langgraph/README.md)
  - [`../../llamaindex/README.md`](../../llamaindex/README.md)

---

## 5. Minimal Verified Example
Below is an illustrative Python boundary sketch showing how a single Application Service coordinates all four toolkits through ports without importing any vendor SDK:

```python
# application/triage_service.py (illustrative boundary sketch; ports defined in 04-shared-interfaces)
from typing import Protocol, Any

class Predictor(Protocol):
    def predict(self, features: dict[str, float]) -> dict[str, Any]: ...

class Retriever(Protocol):
    async def retrieve(self, query: str, top_k: int = 5) -> list[dict[str, Any]]: ...

class AgentRunner(Protocol):
    async def run(self, thread_id: str, input_data: dict[str, Any]) -> dict[str, Any]: ...

class TriageService:
    def __init__(self, scorer: Predictor, kb: Retriever, agent: AgentRunner) -> None:
        self._scorer = scorer      # ml_toolkit adapter
        self._kb = kb              # LlamaIndex adapter
        self._agent = agent        # LangGraph / LangChain adapter

    async def handle_ticket(self, thread_id: str, text: str, metrics: dict[str, float]) -> dict[str, Any]:
        risk = self._scorer.predict(metrics)
        docs = await self._kb.retrieve(text, top_k=3)
        return await self._agent.run(thread_id, {"text": text, "risk": risk, "docs": docs})
```

> **Note:** Concrete implementations and verified contract tests for all 13 ports live in [`04-shared-interfaces-in-python-and-typescript.md`](./04-shared-interfaces-in-python-and-typescript.md) and [`05-fake-adapters-and-contract-tests.md`](./05-fake-adapters-and-contract-tests.md).

---

## 6. Edge Cases & Pitfalls

| Pitfall / Mistake | Why It Happens | Symptom / Failure | Fix |
| :--- | :--- | :--- | :--- |
| Using an LLM for tabular scoring | Teams default to prompts for every prediction task | 500–2000ms latency, uncalibrated scores, high token cost | Use `ml_toolkit` behind `Predictor` for tabular/numeric predictions |
| Putting multi-turn HITL state in LCEL | LCEL chains are stateless pipelines | Lost approvals on server restart; fragile ad-hoc DB code | Use LangGraph `StateGraph` with a persistent checkpointer |
| Hand-rolling PDF/HTML chunking in LangChain routes | Ignoring LlamaIndex's ingestion/indexing abstractions | Poor recall on tables/headers; duplicated ETL scripts | Isolate ingestion/indexing behind `DocumentStore` + `Retriever` (LlamaIndex) |
| Importing LangChain/LangGraph types into FastAPI/NestJS DTOs | Coupling API layer to framework objects (`AIMessage`, `Document`) | Breaking upgrades when framework schemas change | Map framework outputs to domain DTOs inside the adapter |

---

## 7. Best Practices
- **Match the tool to the data shape:** Structured numeric/categorical rows -> `ml_toolkit`; unstructured documents -> LlamaIndex; LLM I/O & structured extraction -> LangChain; cyclic/HITL workflows -> LangGraph.
- **Keep adapters thin:** Adapters translate between your domain DTOs and the underlying library; business rules stay in the Application Service.
- **Separate Python ML from TypeScript backends:** If your primary API is NestJS/Next.js, run `ml_toolkit` behind a Python microservice or export to `onnxruntime-node` rather than rewriting ML training in JS.

---

## 8. When to Use & Comparison

| Option | Best For | Avoid When | Trade-Off |
| :--- | :--- | :--- | :--- |
| **`ml_toolkit` (Classical ML)** | Tabular classification/regression, anomaly detection, forecasting, routing | Task requires open-ended natural language generation | Requires labeled training data & feature engineering; yields <10ms deterministic inference |
| **LangChain (`v1.x`)** | Structured extraction, single-turn RAG chains, streaming chat, simple `create_agent` loops | Long-running stateful workflows needing pause/resume or heavy ETL ingestion | Fast to wire; less built-in state-machine control than LangGraph |
| **LangGraph (`v1.x`)** | Multi-step agents, cyclic retries, human-in-the-loop approvals, durable checkpointing | Simple 1-step prompt -> JSON extraction | Explicit state schema & graph wiring overhead; unmatched control & debuggability |
| **LlamaIndex** | Complex document parsing, hybrid/hierarchical retrieval, query-engine pipelines | Purely transactional/tabular workflows with no unstructured knowledge base | Rich retrieval abstractions; heavier dependency footprint if you only need a single LLM call |

---

## 9. Production Notes (Caching, Queues & Observability)
- **Caching:** Cache `Embedder`, `Retriever`, and deterministic `LLMClient` / `Predictor` outputs in Redis (`Cache` port) keyed by normalized input + `MODEL_NAME` / `INDEX_VERSION`.
- **Background Work:** Offload document ingestion (LlamaIndex), batch ML scoring (`ml_toolkit`), and long-running agent runs (LangGraph) to Redis-backed queues (`BullMQ` in TypeScript; `arq` or `Celery` in Python).
- **Telemetry:** Emit OpenTelemetry `gen_ai.*` attributes (`gen_ai.operation.name`, `gen_ai.provider.name`, `gen_ai.request.model`, `gen_ai.usage.input_tokens`, `gen_ai.usage.output_tokens`) across every adapter boundary so latency and cost are comparable across tools.

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Why shouldn't you use an LLM (via LangChain) for every prediction problem in an application?</summary>

- **Concise Answer:** LLMs are non-deterministic, slow (hundreds of milliseconds to seconds), and expensive per request. For structured tabular problems like churn, fraud, or latency-sensitive routing, classical ML models (`ml_toolkit`) run in milliseconds, produce calibrated probabilities, and cost orders of magnitude less.
- **Go Deeper:** Classical ML also gives exact feature attribution (e.g., SHAP values) and predictable regression testing without prompt drift.
- **Common Trap:** Assuming an LLM with few-shot examples in the prompt matches a calibrated GBDT trained on historical tabular data.
</details>

<details>
<summary>2. [Intermediate] When does a LangChain `create_agent` loop stop being enough, requiring LangGraph directly?</summary>

- **Concise Answer:** `create_agent` is built on LangGraph under the hood and handles standard ReAct tool-calling loops well. You drop down to an explicit LangGraph `StateGraph` when you need custom state fields, deterministic routing between nodes, multi-agent handoffs, or custom human-in-the-loop `interrupt` / `Command` flows.
- **Go Deeper:** Explicit `StateGraph` nodes also let you mix non-LLM steps (like an `ml_toolkit` `Predictor` node or SQL validation) deterministically with LLM nodes.
- **Common Trap:** Trying to force complex branching business logic into system prompts instead of deterministic graph edges.
</details>

<details>
<summary>3. [Advanced] How do you combine LlamaIndex and LangGraph in one backend without creating tight coupling?</summary>

- **Concise Answer:** Expose LlamaIndex's retrieval/reranking pipeline behind a shared `Retriever` (and `Reranker`) port, and inject that port into the LangGraph `AgentRunner` adapter or tool node. Neither the HTTP layer nor the graph state needs to store LlamaIndex-specific `NodeWithScore` objects.
- **Go Deeper:** Mapping `NodeWithScore` to a plain `RetrievedChunk` DTO (`id`, `text`, `score`, `metadata`) lets you swap LlamaIndex for a raw `pgvector` or LangChain retriever later with zero changes to graph logic.
- **Common Trap:** Storing framework-specific document/node classes inside LangGraph's serialized checkpoint state, which breaks JSON/msgpack checkpointing and upgrades.
</details>

---

## 11. Practice Exercises

<details>
<summary>Exercise 1: Map Components to Toolkits</summary>

- **Task:** You are building an **Insurance Claims Triage Backend** with four requirements: (a) predict claim fraud probability from 25 numeric/categorical fields in <20ms, (b) parse 50-page PDF policy manuals and retrieve relevant clauses, (c) extract structured claim entities from user emails, and (d) pause for a human adjuster's approval before issuing payouts over $5,000. Map each requirement to its toolkit and port.
- **Solution:**
```text
(a) Fraud probability (<20ms, tabular) -> ml_toolkit behind Predictor port
(b) PDF parsing & clause retrieval     -> LlamaIndex behind DocumentStore + Retriever (+ Reranker) ports
(c) Structured entity extraction       -> LangChain (with_structured_output / Zod) behind LLMClient port
(d) Pause/resume human approval        -> LangGraph (StateGraph + interrupt/Command) behind AgentRunner port
```
</details>

---

## 12. Summary & Cheat Sheet
- **`ml_toolkit`**: Tabular/numeric predictions, anomaly detection, forecasting, calibrated probabilities (<10ms).
- **LangChain `v1.x`**: Provider-agnostic LLM calls, structured outputs, streaming, tools, simple `create_agent` loops.
- **LangGraph `v1.x`**: Stateful cyclic graphs, durable checkpoints, HITL `interrupt`/`Command`, deterministic + LLM hybrid nodes.
- **LlamaIndex**: Document ingestion, chunking, indexing, hybrid retrieval, reranking, event-driven `Workflow`s.

---

## 13. Further Reading
- [LangChain Documentation (v1.x)](https://python.langchain.com/docs/introduction/)
- [LangGraph Documentation](https://langchain-ai.github.io/langgraph/)
- [LlamaIndex Documentation](https://docs.llamaindex.ai/en/stable/)
- [scikit-learn User Guide](https://scikit-learn.org/stable/user_guide.html)

---

**Navigation:** [Module Index](./README.md) | [Next: Overlap Map & How to Choose](./01-overlap-map-and-how-to-choose.md)
