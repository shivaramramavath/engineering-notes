# LangGraph Ecosystem & When to Use It

> Choosing the right abstraction layer—plain provider SDK, LangChain `create_agent`, or custom LangGraph `StateGraph` / Functional API—and understanding the MIT core vs. source-available Platform boundary.

| Metadata | Value |
| :--- | :--- |
| **Level** | Beginner |
| **Prerequisites** | [LangChain 00-setup](../../langchain/00-setup/README.md) |
| **Time to Read** | 12–15 minutes |
| **Status** | Complete |
| **Version Baseline** | `langgraph 1.3.3` (Python `3.14.0`) / `@langchain/langgraph 1.8.0` (Node `24.11.1`) |

---

## Table of Contents
1. [What & Why](#1-what--why)
2. [Core Concepts](#2-core-concepts)
3. [How It Works Internally](#3-how-it-works-internally)
4. [Interfaces & Abstractions](#4-interfaces--abstractions)
5. [Decision Flow & Minimal Example](#5-decision-flow--minimal-example)
6. [Edge Cases & Pitfalls](#6-edge-cases--pitfalls)
7. [Best Practices](#7-best-practices)
8. [When to Use & Comparison](#8-when-to-use--comparison)
9. [Production Notes (Caching, Queues & Observability)](#9-production-notes-caching-queues--observability)
10. [Interview Questions](#10-interview-questions)
11. [Summary & Cheat Sheet](#11-summary--cheat-sheet)
12. [Further Reading](#12-further-reading)

---

## 1. What & Why
- **Definition:** LangGraph is a low-level, stateful orchestration runtime for cyclic, multi-actor, and long-running LLM workflows. It models execution as a Pregel-inspired superstep graph (`StateGraph`) or durable function (`@entrypoint` / `@task`) with built-in checkpointing, streaming, and human-in-the-loop interrupts.
- **Problem Statement:** Standard request/response chains and single-loop tool-calling agents break down when workflows need explicit branching, bounded retry loops, parallel map-reduce fan-out, pause/resume across hours or days, or time-travel debugging.
- **Real-World Relevance:** Production coding assistants, multi-step research pipelines, approval-gated financial/ops agents, and multi-agent supervisors rely on LangGraph's durable state persistence rather than ad-hoc `while` loops in application memory.

---

## 2. Core Concepts

| Layer | Package (Python / TS) | License | What It Owns |
| :--- | :--- | :--- | :--- |
| **Provider SDK / `langchain-core`** | `langchain-core` / `@langchain/core` | MIT | Messages, `BaseChatModel`, tools, runnables, structured output |
| **High-Level Agent** | `langchain.agents.create_agent` / `createAgent` | MIT | Standard ReAct/tool loop with `middleware` (runs on LangGraph under the hood) |
| **LangGraph Core** | `langgraph` / `@langchain/langgraph` | MIT | `StateGraph`, `Command`, `Send`, `interrupt`, `@entrypoint`/`@task`, `CachePolicy` |
| **Checkpointers** | `langgraph-checkpoint-{sqlite,postgres,redis}` | MIT | Durable state snapshots per `thread_id` and `checkpoint_id` |
| **LangGraph Platform / Server** | `langgraph-api` / LangGraph CLI | Elastic License 2.0 (source-available) | Managed/self-hosted HTTP server, cron, background runs, Studio UI (requires `LANGGRAPH_CLOUD_LICENSE_KEY` for self-hosted production) |

> **Key Architectural Fact:** You do **not** need LangGraph Platform to run LangGraph in production. Wrapping the MIT-licensed `langgraph` / `@langchain/langgraph` library inside FastAPI, Express, or a worker queue with `PostgresSaver` is 100% open source.

---

## 3. How It Works Internally

```mermaid
flowchart TD
    Q["New AI Feature / Workflow"] --> Q1{"Single LLM call or<br/>linear prompt -> parse?"}
    Q1 -- "Yes" --> SDK["Plain SDK or langchain-core<br/>(no graph needed)"]
    Q1 -- "No" --> Q2{"Standard tool-calling loop<br/>with optional middleware?"}
    Q2 -- "Yes" --> CA["LangChain create_agent / createAgent<br/>(built on LangGraph)"]
    Q2 -- "No" --> Q3{"Need custom routing, cycles,<br/>HITL interrupt, or map-reduce?"}
    Q3 -- "Yes (explicit topology)" --> SG["LangGraph StateGraph<br/>(nodes, edges, Command, Send)"]
    Q3 -- "Yes (code-first control flow)" --> FA["LangGraph Functional API<br/>(@entrypoint + @task)"]
```

---

## 4. Interfaces & Abstractions
- **Model Boundary:** Keep LLM calls behind `ChatProvider` (`Protocol` in Python, `interface` in TypeScript) as defined in [04-provider-interface-and-fake-model.md](./04-provider-interface-and-fake-model.md).
- **Persistence Boundary:** Keep state storage behind `BaseCheckpointSaver` (`InMemorySaver` / `MemorySaver` in tests, `SqliteSaver` locally, `PostgresSaver` / `RedisSaver` in production).

---

## 5. Decision Flow & Minimal Example

| Requirement | Recommended Choice | Why |
| :--- | :--- | :--- |
| Summarize one document or classify a ticket | Plain provider SDK or `ChatProvider` | Zero graph overhead; simplest to test and debug |
| Chatbot with 3–5 tools + PII/guardrail middleware | `langchain.agents.create_agent` / `createAgent` | Prebuilt loop with `middleware` hooks; still compiles to LangGraph |
| Approval gate before executing a refund/deploy | `StateGraph` + `interrupt()` + `Checkpointer` | Durable pause/resume across process restarts |
| Dynamic fan-out over N retrieved documents | `StateGraph` + `Send(node, payload)` | Parallel map-reduce with reducer aggregation |
| Existing procedural async function needing durability | Functional API (`@entrypoint` + `@task`) | Adds checkpointing and `interrupt()` without rewriting as a graph |

---

## 6. Edge Cases & Pitfalls

| Pitfall / Mistake | Why It Happens | Symptom / Failure | Fix |
| :--- | :--- | :--- | :--- |
| Using `StateGraph` for a single prompt | Over-engineering simple tasks | Unnecessary boilerplate and latency | Start with `ChatProvider` / LCEL; promote to `StateGraph` only when cycles or HITL appear |
| Confusing `langgraph` (MIT) with `langgraph-api` (ELv2) | Both share the LangGraph brand | Unexpected license key requirement in self-hosted Docker | Use MIT `langgraph` + FastAPI/Express + `PostgresSaver` unless you specifically want LangGraph Server |
| Unbounded cycles in custom graphs | Missing `recursion_limit` or stop condition | Infinite LLM billing loop until crash | Always set `recursion_limit` / `recursionLimit` and explicit step counters in state |
| Non-serializable objects in state | Storing DB pools, sockets, or class instances | `TypeError` / msgpack failure when checkpointing | Store IDs/primitives in state; inject clients via runtime config or closures |

---

## 7. Best Practices
- **Start Simple, Escalate Deliberately:** Plain SDK -> `create_agent` -> Functional API -> `StateGraph`.
- **Keep State Minimal & Serializable:** Only store what must survive a crash or be inspected across steps; enable `LANGGRAPH_STRICT_MSGPACK=true` in production.
- **Design for Re-execution:** Any node calling `interrupt()` re-executes from its start on resume; wrap non-idempotent side effects in `@task` / `task` or idempotency keys.

---

## 8. When to Use & Comparison

| Option | Best For | Avoid When | Trade-Off |
| :--- | :--- | :--- | :--- |
| **LangGraph `StateGraph`** | Explicit multi-step topologies, HITL, subgraphs, time-travel | Linear 1-step pipelines | More upfront schema/edge boilerplate for full control |
| **LangGraph Functional API** | Code-first loops/branches needing durable `@task`s | You need visual graph inspection of every branch | Less visual topology than `StateGraph`, simpler syntax |
| **LangChain `create_agent`** | Standard ReAct tool loop + `middleware` | Custom multi-agent routing or non-ReAct state machines | Fast to build, less granular edge control |
| **Plain SDK / `langchain-core`** | Single-turn extraction, classification, simple RAG | Multi-turn cyclic workflows or durable pause/resume | Zero orchestration overhead, no built-in persistence |

---

## 9. Production Notes (Caching, Queues & Observability)
- **Caching:** Use LangGraph's `CachePolicy` (`InMemoryCache` or Redis cache) for expensive deterministic nodes, and Redis for LLM/embedding response caching.
- **Background Work:** Offload non-blocking evaluations, trace exports, and document indexing to Redis-backed worker queues rather than blocking graph supersteps.
- **Telemetry:** Track per-node latency, superstep count, token cost, and `thread_id` / `checkpoint_id` correlation in LangSmith or OpenTelemetry.

---

## 10. Interview Questions

<details>
<summary>1. [Basic] When should you choose LangGraph `StateGraph` over LangChain's `create_agent`?</summary>

- **Concise Answer:** Use `create_agent` when your workflow is a standard model-calls-tools ReAct loop that can be customized via `middleware`. Use `StateGraph` when you need explicit control over routing, parallel fan-out (`Send`), multi-agent handoffs (`Command`), or custom deterministic steps alongside LLM nodes.
- **Go Deeper:** Under the hood, `create_agent` compiles down to a LangGraph graph, so both share the same checkpointer and `interrupt` runtime.
- **Common Trap:** Building a manual `StateGraph` with an agent node and a `ToolNode` just to run a standard tool loop—`create_agent` already handles that with less code.
</details>

<details>
<summary>2. [Intermediate] What is the licensing difference between `langgraph` and LangGraph Platform?</summary>

- **Concise Answer:** The core `langgraph` (Python) and `@langchain/langgraph` (TypeScript) libraries and their OSS checkpointers are MIT-licensed. The LangGraph Agent Server (`langgraph-api`) is source-available under Elastic License 2.0 and requires a `LANGGRAPH_CLOUD_LICENSE_KEY` for self-hosted production.
- **Go Deeper:** Teams that want 100% open-source production hosting wrap `langgraph` in their own FastAPI or Express service backed by `PostgresSaver` / `AsyncPostgresSaver`.
- **Common Trap:** Assuming you must pay for LangGraph Platform to use checkpointing or `interrupt()` in production.
</details>

<details>
<summary>3. [Advanced] Why does LangGraph use a Pregel-inspired superstep model instead of arbitrary async callbacks?</summary>

- **Concise Answer:** Supersteps create deterministic synchronization boundaries where parallel node outputs are merged via state reducers and atomically checkpointed. This makes crash recovery, time-travel replay, and `interrupt()`/`Command(resume=...)` possible without corrupting partial state.
- **Go Deeper:** Nodes in the same superstep read the same committed state snapshot and cannot see each other's writes until the superstep completes, eliminating race conditions on shared state keys.
- **Common Trap:** Mutating state dictionaries/arrays in place inside a node instead of returning partial updates—this bypasses reducers and breaks snapshot isolation.
</details>

---

## 11. Summary & Cheat Sheet
- **Plain SDK / `langchain-core`:** Single-turn or linear pipelines.
- **`create_agent` / `createAgent`:** Standard tool-calling loops with `middleware`.
- **`StateGraph` / Functional API:** Cyclic, multi-actor, parallel, or HITL workflows requiring durable checkpoints.
- **Licensing:** Core `langgraph` + checkpointers = MIT; `langgraph-api` server = Elastic License 2.0.

---

## 12. Further Reading
- [LangGraph Python Docs](https://langchain-ai.github.io/langgraph/)
- [LangGraph JS/TS Docs](https://langchain-ai.github.io/langgraphjs/)
- [LangChain & LangGraph Docs](https://docs.langchain.com/)

---

**Navigation:** [Prev: Module Index](./README.md) | [Module Index](./README.md) | [Next: 01 Versions & Migration](./01-versions-and-migration-guide.md)
