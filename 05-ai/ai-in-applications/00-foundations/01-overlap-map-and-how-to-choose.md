# 01: Overlap Map & How to Choose

> A practical comparison of overlapping capabilities across **LangChain**, **LlamaIndex**, and **LangGraph**—specifically **retrieval pipelines** and **agent/workflow orchestration**—so you pick one primary owner per concern instead of mixing redundant abstractions.

| Metadata | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [`00-what-each-tool-is-for.md`](./00-what-each-tool-is-for.md), [`../../langchain/README.md`](../../langchain/README.md), [`../../langgraph/README.md`](../../langgraph/README.md), [`../../llamaindex/README.md`](../../llamaindex/README.md) |
| **Time to Read** | 15 minutes |
| **Status** | Complete |
| **Version Baseline** | LangChain `1.x` / LangGraph `1.x` / LlamaIndex `0.12+` |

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
- **Definition:** An **overlap map** identifies where two or more AI frameworks offer competing APIs for the same job (e.g., RAG retrieval or agent loops) and establishes explicit selection criteria.
- **Problem Statement:** LangChain, LlamaIndex, and LangGraph have converged in feature scope: LangChain has retrievers and `create_agent`, LlamaIndex has `Workflow` and agent runners, and LangGraph can orchestrate RAG pipelines. Without clear ownership rules, teams end up with two vector-store wrappers, incompatible document types, and duplicated retry logic.
- **Real-World Relevance:** Choosing **one owner per layer** (e.g., LlamaIndex for ingestion/retrieval, LangGraph for stateful orchestration, LangChain for LLM I/O) keeps dependency graphs clean and makes adapter swaps straightforward.

---

## 2. Core Concepts
There are **two major overlap zones** in modern AI backends:

1. **Overlap Zone A — Retrieval & RAG:**
   - **LangChain Retrieval (`langchain_core.retrievers.BaseRetriever`):** Lightweight wrapper around vector stores, BM25, or custom search functions; great when retrieval is a simple step inside an LCEL chain or tool.
   - **LlamaIndex Retrieval (`VectorStoreIndex`, `QueryEngine`, `NodePostprocessor`):** Full data-centric framework with `IngestionPipeline`, hierarchical/parent-child node parsing, metadata filters, hybrid search fusion, and built-in reranking.
2. **Overlap Zone B — Agents & Orchestration:**
   - **LangChain `create_agent` / `createAgent` (`v1.x`):** High-level ReAct agent built on LangGraph with `AgentMiddleware` hooks (`before_model`, `after_model`, `wrap_tool_call`). Best for standard tool-calling loops.
   - **LangGraph `StateGraph`:** Explicit, low-level state machine with typed state reducers, conditional edges, cyclic retries, durable persistence (`BaseCheckpointSaver`), and `interrupt`/`Command` HITL.
   - **LlamaIndex `Workflow`:** Event-driven async Python/TS workflow engine (`@step` + typed `Event`s) optimized for multi-step RAG, parallel retrieval fan-out, and LlamaIndex-native pipelines.

---

## 3. How It Works Internally
Use the following decision flow to assign a single framework owner to each overlap zone:

```mermaid
flowchart TD
    Q1{"Need complex PDF/HTML parsing,\nhierarchical chunking, or\nhybrid + rerank retrieval?"}
    Q1 -->|Yes| LI_RET["Choose LlamaIndex\nbehind Retriever + Reranker ports"]
    Q1 -->|No, simple vector/SQL lookup| LC_RET["Choose LangChain BaseRetriever\nor direct pgvector adapter"]

    Q2{"Need durable checkpoints,\ncustom state reducers, or\nmulti-day HITL pause/resume?"}
    Q2 -->|Yes| LG_ORCH["Choose LangGraph StateGraph\nbehind AgentRunner port"]
    Q2 -->|No| Q3{"Standard ReAct tool loop\nwith middleware hooks?"}
    Q3 -->|Yes| LC_AG["Choose LangChain create_agent\nbehind AgentRunner port"]
    Q3 -->|No, event-driven RAG steps| LI_WF["Choose LlamaIndex Workflow\nbehind AgentRunner port"]
```

---

## 4. Interfaces & Abstractions
Regardless of which tool you pick in Zone A or Zone B, your Application Service only sees the shared ports defined in [`04-shared-interfaces-in-python-and-typescript.md`](./04-shared-interfaces-in-python-and-typescript.md):
- **Zone A (Retrieval):** `DocumentStore`, `Embedder`, `VectorStore`, `Retriever`, `Reranker`
- **Zone B (Orchestration):** `AgentRunner`, `Tool`, `LLMClient`

By programming to `Retriever` and `AgentRunner`, you can start with LangChain `create_agent` + a simple retriever and later swap in LlamaIndex + LangGraph without changing your FastAPI or NestJS controllers.

---

## 5. Minimal Verified Example
Illustrative adapter-selection configuration showing how a single `ApplicationContainer` wires Zone A and Zone B cleanly without leaking framework types:

```python
# config/container.py (illustrative wiring sketch; concrete adapters in 01-single-tool-patterns/)
from typing import Literal

RetrievalBackend = Literal["langchain_pgvector", "llamaindex_hybrid"]
AgentBackend = Literal["langchain_create_agent", "langgraph_stategraph", "llamaindex_workflow"]

def select_owners(
    needs_hierarchical_rag: bool,
    needs_durable_hitl: bool,
    is_standard_react_loop: bool,
) -> tuple[RetrievalBackend, AgentBackend]:
    retriever: RetrievalBackend = "llamaindex_hybrid" if needs_hierarchical_rag else "langchain_pgvector"
    if needs_durable_hitl:
        agent: AgentBackend = "langgraph_stategraph"
    elif is_standard_react_loop:
        agent = "langchain_create_agent"
    else:
        agent = "llamaindex_workflow"
    return retriever, agent
```

---

## 6. Edge Cases & Pitfalls

| Pitfall / Mistake | Why It Happens | Symptom / Failure | Fix |
| :--- | :--- | :--- | :--- |
| Running both LangChain and LlamaIndex vector-store wrappers on the same index | Different teams add features using their preferred library | Duplicate chunk metadata schemas, mismatched embeddings, double maintenance | Pick one `DocumentStore` + `VectorStore` owner per knowledge base |
| Using `create_agent` when custom state branching is needed | Trying to avoid learning `StateGraph` | Prompt bloat trying to force deterministic transitions | Switch to explicit LangGraph `StateGraph` edges |
| Using LlamaIndex `Workflow` for long-lived multi-day approvals without external persistence | Treating in-memory async `Event` loops as durable state | Pending workflows lost on pod restart | Use LangGraph with a Postgres/Redis checkpointer or a Redis queue (`BullMQ`/`arq`) |
| Mixing TypeScript and Python expectations for LlamaIndex `Workflow` | Assuming 1:1 API parity between Python and TS packages | Missing integrations or different event APIs in TS | Verify package parity (`AIA_FACTS.md`) or run Python service behind HTTP/queue |

---

## 7. Best Practices
- **One owner per concern:** Never wrap a LlamaIndex `QueryEngine` inside a LangChain `RetrievalQA` wrapper—expose it directly as a `Retriever` or `Tool` port.
- **Prefer the simplest orchestration that meets durability requirements:** Single LLM call -> `LLMClient`; standard tool loop -> LangChain `create_agent`; branching/HITL/durable state -> LangGraph `StateGraph`.
- **Keep TypeScript parity in mind:** LangChain (`langchain` / `@langchain/core`) and LangGraph (`@langchain/langgraph`) have strong Python + TS parity; for heavy LlamaIndex ingestion pipelines, a Python worker + Redis queue is often cleaner.

---

## 8. When to Use & Comparison

### Zone A: Retrieval & RAG
| Option | Best For | Avoid When | Trade-Off |
| :--- | :--- | :--- | :--- |
| **LlamaIndex (`VectorStoreIndex` + `IngestionPipeline`)** | Complex PDFs/tables, parent-child chunking, hybrid search + rerankers, multi-source ingestion | Simple single-table `pgvector` similarity lookup | Richest retrieval toolkit; larger dependency surface |
| **LangChain (`BaseRetriever`)** | Simple vector/BM25 retrieval inside LCEL or `create_agent` tools | Heavy ETL, hierarchical node trees, or multi-stage reranking | Minimal & composable; fewer out-of-the-box ingestion/node abstractions |

### Zone B: Agent & Workflow Orchestration
| Option | Best For | Avoid When | Trade-Off |
| :--- | :--- | :--- | :--- |
| **LangChain `create_agent` (`v1.x`)** | Standard ReAct tool-calling agents with `AgentMiddleware` | Custom multi-actor graphs, complex deterministic routing | Fastest to ship; less granular control than raw `StateGraph` |
| **LangGraph `StateGraph` (`v1.x`)** | Stateful cyclic workflows, HITL (`interrupt`/`Command`), durable checkpoints, time-travel | Simple 1-step prompt -> JSON extraction | Maximum control & durability; more boilerplate |
| **LlamaIndex `Workflow`** | Event-driven RAG pipelines (parallel retrieval, query rewriting, synthesis) | Multi-day durable state machines with human approvals | Clean async `@step` ergonomics; less mature durable checkpointing than LangGraph |

---

## 9. Production Notes (Caching, Queues & Observability)
- **Caching:** Regardless of whether LangChain or LlamaIndex owns retrieval, place Redis (`Cache` port) in front of `Embedder` and `Retriever` calls to avoid redundant embedding/vector round-trips.
- **Background Work:** Offload LlamaIndex `IngestionPipeline` runs and long-running LangGraph/Workflow executions to `BullMQ` (TS) or `arq`/`Celery` (Python).
- **Telemetry:** Standardize spans on OpenTelemetry `gen_ai.*` attributes (`gen_ai.operation.name`, `gen_ai.agent.name`, `execute_tool`) so traces remain uniform even if you swap `create_agent` for `StateGraph`.

---

## 10. Interview Questions

<details>
<summary>1. [Basic] What is the difference between LangChain `create_agent` and LangGraph `StateGraph`?</summary>

- **Concise Answer:** `create_agent` (LangChain v1.x) is a prebuilt ReAct tool-calling agent implemented on top of LangGraph, offering `AgentMiddleware` hooks for common guardrails and model/tool wrapping. `StateGraph` is LangGraph's lower-level primitive for defining custom state schemas, deterministic + conditional edges, and explicit HITL `interrupt` points.
- **Go Deeper:** Because `create_agent` compiles to a LangGraph graph, it still supports LangGraph checkpointers (`thread_id`) for conversation persistence.
- **Common Trap:** Confusing legacy `AgentExecutor` (deprecated in v1.x) with `create_agent`.
</details>

<details>
<summary>2. [Intermediate] When should you choose LlamaIndex for retrieval instead of LangChain's `BaseRetriever`?</summary>

- **Concise Answer:** Choose LlamaIndex when retrieval quality depends on ingestion and index structure—such as parsing complex PDFs, maintaining parent-child/hierarchical chunks, combining dense + sparse (BM25) search, or applying multi-stage node postprocessors/rerankers. Use LangChain's `BaseRetriever` (or a direct `pgvector` adapter) when you just need straightforward top-k similarity search.
- **Go Deeper:** You can use LlamaIndex for offline ingestion + online retrieval behind a `Retriever` port while still using LangGraph for agent orchestration.
- **Common Trap:** Duplicating chunking and metadata schemas across both frameworks in the same codebase.
</details>

<details>
<summary>3. [Advanced] How do you decide between LangGraph `StateGraph` and LlamaIndex `Workflow` for a multi-step RAG pipeline?</summary>

- **Concise Answer:** Use LlamaIndex `Workflow` when the flow is primarily an async event-driven RAG pipeline (e.g., query decomposition -> parallel sub-retrievers -> rerank -> synthesize) tightly coupled to LlamaIndex indices. Use LangGraph `StateGraph` when you need durable checkpointing across restarts, human-in-the-loop `interrupt`/`Command` pauses, or mixed deterministic/agentic business logic.
- **Go Deeper:** In TypeScript backends, LangGraph (`@langchain/langgraph`) also provides stronger parity with Python `StateGraph` patterns.
- **Common Trap:** Treating an in-memory event-driven workflow as durable across server restarts without an external checkpointer or queue.
</details>

---

## 11. Practice Exercises

<details>
<summary>Exercise 1: Resolve Framework Overlap</summary>

- **Task:** A team proposes using LangChain `RetrievalQA` (deprecated), LlamaIndex `VectorStoreIndex`, and LangGraph `StateGraph` all in the same FastAPI endpoint for a customer-support bot that needs hybrid PDF search and human approval before issuing refunds. Clean up the architecture.
- **Solution:**
```text
1. Remove LangChain RetrievalQA (deprecated in v1.x and redundant with LlamaIndex).
2. Assign LlamaIndex to Ingestion + Hybrid Retrieval behind the `Retriever` + `Reranker` ports.
3. Assign LangGraph `StateGraph` (with checkpointer + `interrupt`) to the refund-approval workflow behind `AgentRunner`.
4. Inject the `Retriever` port into the LangGraph retrieval node/tool so LangGraph never imports LlamaIndex types.
```
</details>

---

## 12. Summary & Cheat Sheet
- **Retrieval Owner:** LlamaIndex for complex parsing/hierarchical/hybrid RAG; LangChain `BaseRetriever` (or direct `VectorStore`) for simple top-k search.
- **Orchestration Owner:** LangChain `create_agent` for standard ReAct loops; LangGraph `StateGraph` for durable state, cycles, and HITL; LlamaIndex `Workflow` for event-driven RAG steps.
- **Rule of Thumb:** One owner per concern, hidden behind shared ports (`Retriever`, `AgentRunner`).

---

## 13. Further Reading
- [LangChain v1.x Agents (`create_agent`)](https://python.langchain.com/docs/concepts/agents/)
- [LangGraph Overview & Persistence](https://langchain-ai.github.io/langgraph/concepts/persistence/)
- [LlamaIndex Workflows](https://docs.llamaindex.ai/en/stable/module_guides/workflow/)

---

**Navigation:** [Prev: What Each Tool Is For](./00-what-each-tool-is-for.md) | [Module Index](./README.md) | [Next: ML vs LLM vs RAG vs Agent](./02-ml-vs-llm-vs-rag-vs-agent-decision-guide.md)
