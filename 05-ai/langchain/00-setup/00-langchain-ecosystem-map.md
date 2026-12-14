# LangChain Ecosystem Map

> A language-neutral architectural map of LangChain v1.x packages (`core`, `langchain`, `langgraph`, `langsmith`, provider integrations, and MCP adapters) and how they compose in production.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangChain / LangGraph / LangSmith |
| **Level** | Beginner |
| **Prerequisites** | [Module Index](./README.md) |
| **Time to Read** | 15–20 minutes |
| **Status** | Complete |
| **Python Baseline** | `langchain 1.6.0`, `langchain-core 1.9.4`, `langgraph 1.3.3` |
| **TypeScript Baseline** | `langchain ^1.6.11`, `@langchain/core ^1.5.4`, `@langchain/langgraph ^1.8.0` |

---

## Table of Contents
1. [What & Why](#1-what--why)
2. [Core Packages & Responsibilities](#2-core-packages--responsibilities)
3. [Ecosystem Architecture Map](#3-ecosystem-architecture-map)
4. [Interfaces & Dependency Direction](#4-interfaces--dependency-direction)
5. [Edge Cases & Pitfalls](#5-edge-cases--pitfalls)
6. [When to Use Which Layer](#6-when-to-use-which-layer)
7. [Interview Questions](#7-interview-questions)
8. [Further Reading](#8-further-reading)

---

## 1. What & Why
- **Definition:** LangChain is not a single monolithic library; it is a layered ecosystem split into **interfaces/primitives** (`core`), **high-level agent & middleware orchestration** (`langchain`), **stateful graph execution & persistence** (`langgraph`), **provider integrations**, and **observability/evaluation** (`langsmith`).
- **Problem Statement:** Early LangChain versions bundled provider SDKs, prompts, chains, and vector stores into one heavy package, causing dependency conflicts and tight vendor lock-in.
- **Real-World Relevance:** Separating `core` abstractions from provider packages lets teams swap model vendors, run deterministic offline tests with fake models, and upgrade integrations independently.

---

## 2. Core Packages & Responsibilities

| Layer | Python Package | TypeScript Package | Responsibility |
| :--- | :--- | :--- | :--- |
| **Core Primitives** | `langchain-core` | `@langchain/core` | `Runnable` interface, LCEL pipe (`|` / `.pipe()`), messages (`content_blocks`), prompts, `BaseChatModel`, `Embeddings`, `Tool`, fake test models |
| **High-Level Agents** | `langchain` | `langchain` | `create_agent` / `createAgent`, `AgentMiddleware`, `init_chat_model` / `initChatModel`, high-level orchestration |
| **Stateful Graphs** | `langgraph` | `@langchain/langgraph` | Durable execution, cyclic graphs, checkpointers (`MemorySaver` / Postgres), `interrupt` / `Command(resume=...)` |
| **Provider Integrations** | `langchain-openai`, `langchain-anthropic`, etc. | `@langchain/openai`, `@langchain/anthropic`, etc. | Vendor-specific API adapters implementing `BaseChatModel` and `Embeddings` |
| **MCP Tooling** | `langchain-mcp-adapters` | `@langchain/mcp-adapters` | Model Context Protocol (MCP) client adapters converting external MCP servers into LangChain tools |
| **Community Integrations** | `langchain-community` | `@langchain/community` | Third-party loaders, vector stores, and tools not maintained in dedicated partner packages |
| **Observability & Eval** | `langsmith` | `langsmith` | Distributed tracing, prompt versioning, dataset evaluation, latency/token cost tracking |
| **Legacy Compatibility** | `langchain-classic` | *(not split; legacy exports deprecated)* | Deprecated `AgentExecutor`, `LLMChain`, `RetrievalQA`, and legacy memory classes |

---

## 3. Ecosystem Architecture Map

```mermaid
flowchart TB
    App["Application Code<br/>(Domain Logic & Port Interfaces)"]

    subgraph HighLevel["Orchestration & Agents"]
        LC["langchain<br/>(create_agent / createAgent, Middleware)"]
        LG["langgraph / @langchain/langgraph<br/>(StateGraph, Checkpointers, Interrupts)"]
    end

    subgraph Core["Contracts & Composition"]
        CorePkg["langchain-core / @langchain/core<br/>(Runnable, BaseChatModel, Embeddings, Messages, Tools)"]
    end

    subgraph Adapters["Swappable Adapters"]
        Prov["Provider Packages<br/>(OpenAI, Anthropic, Google, Ollama)"]
        MCP["MCP Adapters<br/>(langchain-mcp-adapters / @langchain/mcp-adapters)"]
        Fake["Fake / Test Models<br/>(FakeListChatModel, SyntheticEmbeddings)"]
        Store["Checkpointers & Vector Stores<br/>(Redis, Postgres, InMemory)"]
    end

    subgraph Ops["Observability & Caching"]
        LS["langsmith<br/>(Traces, Evals, Datasets)"]
        Redis["Redis<br/>(Response Cache & Async Queues)"]
    end

    App --> LC
    App --> LG
    LC --> LG
    LC --> CorePkg
    LG --> CorePkg
    Prov -.implements.-> CorePkg
    Fake -.implements.-> CorePkg
    MCP -.produces Tools.-> CorePkg
    Store -.implements.-> LG
    CorePkg -.traces.-> LS
    App -.caches / queues.-> Redis
```

---

## 4. Interfaces & Dependency Direction
- **Dependency Rule:** Application code and `langchain`/`langgraph` depend on `langchain-core` abstractions (`BaseChatModel`, `Embeddings`, `Runnable`), never on concrete vendor classes directly.
- **Swappability:** Wrapping `BaseChatModel` behind your own `ChatProvider` (`Protocol` in Python, `interface` in TypeScript — see [04-provider-interface-and-fake-model.md](./04-provider-interface-and-fake-model.md)) keeps vendor initialization isolated to one factory module.
- **Caching & Queues:** Keep LLM response caching and background ingestion/evaluation jobs in Redis outside the core prompt/agent graph so they can scale independently.

---

## 5. Edge Cases & Pitfalls

| Pitfall / Mistake | Why It Happens | Symptom / Failure | Fix |
| :--- | :--- | :--- | :--- |
| Importing `langchain-community` for core providers | Old blog posts reference `langchain.chat_models` | Deprecation warnings or missing v1 features | Use dedicated partner packages (`langchain-openai`, `@langchain/openai`) |
| Mixing `@langchain/core` major/minor versions in TS | Lockfile drift across `@langchain/*` packages | TypeScript `BaseChatModel` nominal/structural mismatch errors | Align `@langchain/core` and partner package ranges in `package.json` |
| Reaching for `langgraph` directly when `create_agent` suffices | Over-engineering simple tool-calling loops | Unnecessary boilerplate state schemas and edges | Start with `create_agent` / `createAgent`; drop to `StateGraph` only for custom routing |
| Skipping `langsmith` or structured callbacks in prod | Local prototypes print to stdout | Blind to token spikes, latency regressions, and tool failures | Enable LangSmith tracing or structured callback telemetry early |

---

## 6. When to Use Which Layer

| Layer | Best For | Avoid When |
| :--- | :--- | :--- |
| **Plain Provider SDK** | Single static prompt/response with no tools or state | You need provider swappability, streaming `Runnable`s, or tool loops |
| **`langchain-core` (`Runnable`)** | Deterministic pipelines, prompt + model + structured parser | You need multi-step cyclic tool execution or human-in-the-loop |
| **`langchain` (`create_agent`)** | Standard tool-calling agents with middleware (PII, summarization, HITL) | You need arbitrary custom graph topologies or parallel map-reduce branches |
| **`langgraph` (`StateGraph`)** | Custom multi-agent workflows, durable checkpoints, time-travel debugging | A 3-step linear chain or standard ReAct loop solves the problem |

---

## 7. Interview Questions

<details>
<summary>1. [Basic] Why did LangChain split into langchain-core, langchain, langgraph, and partner integration packages?</summary>

- **Concise Answer:** Splitting separates stable interfaces (`langchain-core`) from high-level agent orchestration (`langchain`), stateful runtime (`langgraph`), and vendor SDKs (`langchain-openai`, etc.). This prevents dependency bloat and lets teams upgrade or swap providers without rewriting application logic.
- **Go Deeper:** `langchain-core` defines `Runnable`, `BaseChatModel`, `Embeddings`, and message schemas; partner packages only depend on `core`.
- **Common Trap:** Candidates often describe `langgraph` as a separate competing framework rather than the stateful execution engine underneath `langchain` v1.x agents.
</details>

<details>
<summary>2. [Intermediate] What is the relationship between create_agent in langchain and StateGraph in langgraph?</summary>

- **Concise Answer:** In LangChain v1.x, `create_agent` (Python) and `createAgent` (TS) compile down to a LangGraph graph under the hood. They provide a batteries-included agent loop with middleware hooks while inheriting LangGraph checkpointers and `interrupt` support.
- **Go Deeper:** You can pass a LangGraph checkpointer (`InMemorySaver` / `MemorySaver` / Postgres) directly into `create_agent` for thread-scoped persistence.
- **Common Trap:** Confusing `create_agent` with the deprecated `AgentExecutor` or `langgraph.prebuilt.create_react_agent`.
</details>

<details>
<summary>3. [Advanced] How do you prevent vendor lock-in across the LangChain ecosystem in a large codebase?</summary>

- **Concise Answer:** Depend only on `langchain-core` types (`BaseChatModel`, `Embeddings`) behind application-level `Protocol` / `interface` boundaries, load `MODEL_NAME` from environment config, and use `init_chat_model` / `initChatModel` or a provider factory isolated to startup.
- **Go Deeper:** Pair this with fake models (`FakeListChatModel`, `GenericFakeChatModel`) in unit tests so CI never touches external APIs.
- **Common Trap:** Importing `ChatOpenAI` or provider-specific message kwargs across business logic files, which couples domain code to one vendor.
</details>

---

## 8. Further Reading
- [Python LangChain Docs](https://python.langchain.com/docs/introduction/)
- [TypeScript LangChain Docs](https://js.langchain.com/docs/introduction/)
- [LangChain v1 Docs & Migration](https://docs.langchain.com/)
- [LangSmith Docs](https://docs.smith.langchain.com/)
- [MCP Adapters (JS)](https://www.npmjs.com/package/@langchain/mcp-adapters)

---

**Navigation:** [Prev: Module Index](./README.md) | [Module Index](./README.md) | [Next: Versions & Migration Guide](./01-versions-and-migration-guide.md)
