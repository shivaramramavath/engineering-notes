# Choosing Components: Providers, Vector Stores & Frameworks (Dual-Language Framework Note)

> Architectural decision matrix for selecting LLM providers, vector stores, and orchestration frameworks (**LangChain** vs **LangGraph** vs **LlamaIndex**) based on latency, compliance, statefulness, and team constraints.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangChain / LangGraph / LlamaIndex |
| **Level** | Intermediate / Advanced |
| **Prerequisites** | [`./00-providers-quick-table.md`](./00-providers-quick-table.md), [`./01-vector-stores-quick-table.md`](./01-vector-stores-quick-table.md), [`./02-tools-and-toolkits-quick-table.md`](./02-tools-and-toolkits-quick-table.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete |
| **Python Baseline** | `langchain 1.6.0`, `langgraph 1.3.3`, Python `3.14.0` |
| **TypeScript Baseline** | `langchain ^1.6.11`, `@langchain/langgraph ^1.8.0`, Node `v24.11.1` |

---

## Table of Contents
1. [Concept & Mental Model](#1-concept--mental-model)
2. [Architecture & Flow](#2-architecture--flow)
3. [Python Implementation](#3-python-implementation)
4. [TypeScript Implementation](#4-typescript-implementation)
5. [Python vs TypeScript Differences & Parity](#5-python-vs-typescript-differences--parity)
6. [Interfaces, Swappability & Caching](#6-interfaces-swappability--caching)
7. [Pitfalls & Best Practices](#7-pitfalls--best-practices)
8. [When to Use (and When NOT to Use)](#8-when-to-use-and-when-not-to-use)
9. [Interview Questions](#9-interview-questions)
10. [Further Reading](#10-further-reading)

---

## 1. Concept & Mental Model
- **What It Is:** A structured decision framework that maps system requirements (data residency, statefulness, cyclic workflows, corpus size, TypeScript parity) to the smallest architecture that satisfies them.
- **Why It Exists:** Teams often over-engineer simple RAG pipelines with multi-agent graphs—or under-engineer stateful, human-in-the-loop workflows with linear chains.

### 1.1 Framework Decision Matrix: LangChain vs LangGraph vs LlamaIndex

| Dimension | **LangChain (`Runnable` / `create_agent`)** | **LangGraph (`StateGraph` + Checkpointers)** | **LlamaIndex** |
| :--- | :--- | :--- | :--- |
| **Primary Strength** | Composable prompts, structured output, tool calling, standard `create_agent` / `createAgent` loop + middleware | Explicit stateful graphs, cycles, branching, durable checkpoints, `interrupt` / `Command(resume=...)` | Document-heavy indexing, hierarchical/tree chunking, specialized RAG query engines |
| **Control Flow** | Linear DAGs (`|` / `.pipe()`) or standard ReAct tool loop | Arbitrary cyclic state machines, supervisor/multi-agent routing, human-in-the-loop | Indexing & retrieval pipelines, workflow event steps |
| **Persistence & HITL** | Uses LangGraph checkpointers under the hood in v1.x `create_agent` | First-class (`InMemorySaver`, Postgres checkpointer, time-travel replay) | Workflow context / external store |
| **TypeScript Parity** | Full parity (`langchain`, `@langchain/core`) | Full parity (`@langchain/langgraph`) | Smaller TS ecosystem (`llamaindex` TS) compared to Python |
| **Choose When** | Standard RAG, structured extraction, or single-loop tool-calling agents | Multi-step workflows with retries, approval gates, branching, or long-running state | Complex document parsing/indexing is the core bottleneck |

### 1.2 Provider & Vector Store Decision Matrix

| Axis | Pick This Option | When This Condition Holds |
| :--- | :--- | :--- |
| **Provider: Cloud API (`MODEL_NAME` via OpenAI / Anthropic / Google)** | Managed frontier models | Highest reasoning/tool-calling accuracy needed; data leaves VPC under BAA/enterprise terms |
| **Provider: Cloud VPC (`Azure OpenAI` / `AWS Bedrock`)** | Enterprise IAM & regional residency | Strict compliance (HIPAA, SOC2, VPC peering, IAM roles) |
| **Provider: Local (`Ollama`)** | Self-hosted `MODEL_NAME` | Air-gapped environments, zero per-token cost at high volume, or strict on-prem privacy |
| **Vector Store: `InMemoryVectorStore` / `LocalVectorStore`** | Ephemeral in-process | Unit tests, CI, `<10k` chunks |
| **Vector Store: `pgvector`** | PostgreSQL extension | Existing Postgres stack, transactional joins with app tables, `<10M` vectors |
| **Vector Store: `Qdrant` / `Pinecone`** | Dedicated vector engine | `10M+` vectors, native sparse+dense hybrid search, high QPS, or zero-ops managed scaling |

---

## 2. Architecture & Flow

```mermaid
flowchart TD
    Start["New AI Feature"] --> Q1{"Needs cycles, branching, or durable HITL?"}
    Q1 -- "Yes" --> LG["LangGraph (StateGraph + Checkpointer)"]
    Q1 -- "No" --> Q2{"Document-heavy indexing is the core problem?"}
    Q2 -- "Yes" --> LI["LlamaIndex (or LangChain + custom loaders)"]
    Q2 -- "No" --> LC["LangChain (Runnable / create_agent)"]
    LG --> Store{"Existing Postgres + SQL joins?"}
    LC --> Store
    Store -- "Yes" --> PG["pgvector"]
    Store -- "No" --> QD["Qdrant / Pinecone"]
```

---

## 3. Python Implementation
> **Setup:** Pure-Python decision resolver matching the shared configuration pattern (`MODEL_NAME` / `MODEL_PROVIDER`) in [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

```python
def select_stack(needs_cycles: bool, multi_tenant_sql: bool, air_gapped: bool) -> dict[str, str]:
    return {
        "framework": "LangGraph" if needs_cycles else "LangChain (create_agent / Runnable)",
        "vector_store": "pgvector" if multi_tenant_sql else "Qdrant",
        "provider": "Ollama (local MODEL_NAME)" if air_gapped else "Cloud Provider (MODEL_NAME env)",
    }


print("03:", select_stack(needs_cycles=True, multi_tenant_sql=True, air_gapped=False))
```

**Observed Output (Python, scratch-verified):**
```text
03: {'framework': 'LangGraph', 'vector_store': 'pgvector', 'provider': 'Cloud Provider (MODEL_NAME env)'}
```

---

## 4. TypeScript Implementation
> **Setup:** Mirrors the Python decision resolver using TypeScript strict types.

```typescript
function selectStack(opts: { needsCycles: boolean; multiTenantSql: boolean; airGapped: boolean }) {
  return {
    framework: opts.needsCycles ? "LangGraph" : "LangChain (createAgent / Runnable)",
    vectorStore: opts.multiTenantSql ? "pgvector" : "Qdrant",
    provider: opts.airGapped ? "Ollama (local MODEL_NAME)" : "Cloud Provider (MODEL_NAME env)",
  };
}

console.log("03:", selectStack({ needsCycles: true, multiTenantSql: true, airGapped: false }));
```

**Observed Output (TypeScript, scratch-verified):**
```text
03: {
  framework: 'LangGraph',
  vectorStore: 'pgvector',
  provider: 'Cloud Provider (MODEL_NAME env)'
}
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **LangChain & LangGraph** | Full v1.x parity (`langchain`, `langgraph`) | Full v1.x parity (`langchain`, `@langchain/langgraph`) | Teams sharing Node.js backends get full parity without a Python microservice |
| **LlamaIndex** | Rich ecosystem (`llama-index-*` integrations) | Smaller TS package surface | If your stack is TypeScript-first, LangChain + LangGraph is usually the stronger default |
| **Ecosystem Connectors** | Broadest community loaders & evals | Strong core + `@langchain/mcp-adapters` v2.x | Use MCP servers to bridge language-specific tools into either runtime |
| **Feature Parity** | Full across LangChain/LangGraph | Full across LangChain/LangGraph | Both support `create_agent` / `createAgent`, middleware, and checkpointers |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Because `ChatProvider` (`Protocol` / `interface`), `VectorStorePort` (`Protocol` / `interface`), and `BaseTool` sit behind clean abstractions, you can start with `LangChain` + `InMemory` + `FakeListChatModel` and upgrade to `LangGraph` + `pgvector` + `Bedrock` without rewriting domain logic.
- **Caching & Queues:** Regardless of framework, use Redis for semantic/exact response caching and Redis-backed queues for async ingestion, trace export, and offline evaluations.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Using LangGraph for a 2-step linear prompt | Both | Unnecessary state schema boilerplate | Use a simple `Runnable` pipe (`prompt \| model \| parser`) |
| Building a multi-agent loop for deterministic ETL | Both | High latency, non-deterministic failures | Keep deterministic steps in code; invoke LLMs only for ambiguous steps |
| Choosing a dedicated vector DB prematurely | Both | Extra infra to operate for `<100k` docs | Start with `pgvector` if you already run Postgres; migrate via `VectorStorePort` later |
| Mixing frameworks without a clear boundary | Both | Duplicated prompt/telemetry code | Standardize on one orchestration layer and one tracing backend (e.g., LangSmith) |

---

## 8. When to Use (and When NOT to Use)
- **Use LangChain (`Runnable` / `create_agent`):** Linear chains, structured extraction, standard RAG, and single-loop tool agents.
- **Use LangGraph:** Workflows requiring cycles, conditional branching, multi-actor handoffs, or durable human-in-the-loop pauses.
- **Use LlamaIndex:** Document-centric RAG where advanced hierarchical indexing is the primary requirement.
- **Avoid Any Framework When:** A single raw provider SDK call with zero tools, memory, or retrieval solves the problem in 10 lines.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] When should you choose LangChain over LangGraph, and vice versa?</summary>

- **Concise Answer:** Use LangChain (`Runnable` / `create_agent`) for linear pipelines and standard tool-calling loops; use LangGraph when you need explicit state machines, cycles, branching, or durable human-in-the-loop checkpoints.
- **Go Deeper:** In LangChain v1.x, `create_agent` / `createAgent` is built on top of LangGraph's runtime, so you get checkpointer and middleware support without hand-writing a `StateGraph` until you need custom graph topology.
- **Common Trap:** Hand-coding a multi-node `StateGraph` for a single-turn structured-output call.
</details>

<details>
<summary>2. [Intermediate] How do you design an AI system so you can swap from pgvector to Qdrant or from OpenAI to Bedrock later?</summary>

- **Concise Answer:** Place `ChatProvider`, `EmbeddingProvider`, and `VectorStorePort` behind `Protocol` (Python) or `interface` (TypeScript) boundaries, and drive model selection via `MODEL_NAME` and `MODEL_PROVIDER` env vars.
- **Go Deeper:** Keep vendor-specific filter DSLs inside the vector-store adapter, and note that swapping `EMBEDDING_MODEL_NAME` requires re-indexing vectors whereas swapping chat `MODEL_NAME` does not.
- **Common Trap:** Importing vendor classes or filter objects directly inside business logic and agent tools.
</details>

<details>
<summary>3. [Advanced] Compare LangChain + LangGraph vs LlamaIndex for an enterprise TypeScript + Python organization.</summary>

- **Concise Answer:** LangChain + LangGraph offers full v1.x parity across both Python and TypeScript plus durable stateful orchestration, whereas LlamaIndex excels at Python-first document indexing and retrieval abstractions.
- **Go Deeper:** Many teams standardize on LangGraph for agentic orchestration and telemetry while borrowing specialized parsers or MCP servers where needed.
- **Common Trap:** Adopting a Python-only framework pattern in a TypeScript-first product team without checking SDK parity.
</details>

---

## 10. Further Reading
- [Python LangChain Docs](https://python.langchain.com/docs/introduction/)
- [TypeScript LangChain Docs](https://js.langchain.com/docs/introduction/)
- [LangChain v1 Migration & Middleware](https://docs.langchain.com/)
- [LangSmith Docs](https://docs.smith.langchain.com/)

---

**Navigation:** [Prev: 02 Tools and Toolkits Quick Table](./02-tools-and-toolkits-quick-table.md) | [Module Index](./README.md) | [Next: 07-recipes](../07-recipes/README.md)
