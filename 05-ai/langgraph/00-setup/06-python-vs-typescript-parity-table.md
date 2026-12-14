# Python vs TypeScript Parity Table (Dual-Language Framework Note)

> Side-by-side API and behavior parity reference for LangGraph v1.x across Python (`langgraph 1.3.3`) and TypeScript (`@langchain/langgraph 1.8.0`).

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangGraph (`langgraph 1.3.3` / `@langchain/langgraph 1.8.0`) |
| **Level** | Beginner – Intermediate |
| **Prerequisites** | [02-setup-python.md](./02-setup-python.md), [03-setup-typescript.md](./03-setup-typescript.md) |
| **Time to Read** | 15–20 minutes |
| **Status** | Complete (exports verified in scratch workspace; Postgres/Redis checkpointers unverified: require external services) |
| **Python Baseline** | `langgraph 1.3.3`, `langgraph-checkpoint 4.3.2`, Python `3.14.0` |
| **TypeScript Baseline** | `@langchain/langgraph ^1.8.0`, `@langchain/langgraph-checkpoint-sqlite ^1.1.1`, Node `v24.11.1` |

---

## Table of Contents
1. [Concept & Mental Model](#1-concept--mental-model)
2. [Architecture & Flow](#2-architecture--flow)
3. [Python Implementation (Core Imports & Signatures)](#3-python-implementation-core-imports--signatures)
4. [TypeScript Implementation (Core Imports & Signatures)](#4-typescript-implementation-core-imports--signatures)
5. [Python vs TypeScript Differences & Parity](#5-python-vs-typescript-differences--parity)
6. [Interfaces, Swappability & Caching](#6-interfaces-swappability--caching)
7. [Pitfalls & Best Practices](#7-pitfalls--best-practices)
8. [When to Use (and When NOT to Use)](#8-when-to-use-and-when-not-to-use)
9. [Interview Questions](#9-interview-questions)
10. [Further Reading](#10-further-reading)

---

## 1. Concept & Mental Model
- **What It Is:** LangGraph maintains near-1:1 conceptual and runtime parity between Python and TypeScript for `StateGraph`, `Command`, `Send`, `interrupt`, the Functional API (`entrypoint` / `task`), `CachePolicy`, deferred nodes, and checkpointers.
- **Why It Exists:** Teams often prototype in Python and serve in Node/TypeScript (or vice versa). Knowing the exact naming, import path, and schema-definition differences prevents subtle runtime bugs.
- **Critical Semantic Rule:** Across **both** languages, resuming an `interrupt(value)` via `Command(resume=...)` / `new Command({ resume })` **re-executes the interrupted node from its start**. Keep state JSON/msgpack-serializable and enable `LANGGRAPH_STRICT_MSGPACK=true` in production.

---

## 2. Architecture & Flow

```mermaid
flowchart LR
    SG["StateGraph / Functional API"] --> CF["Control Flow<br/>Command / Send / interrupt"]
    SG --> OPT["Execution Controls<br/>CachePolicy / defer=True / recursion_limit"]
    SG --> CK["Checkpointers<br/>Memory / SQLite / Postgres / Redis"]
    CK --> SEC["Serialization<br/>LANGGRAPH_STRICT_MSGPACK=true"]
```

---

## 3. Python Implementation (Core Imports & Signatures)
> **Setup:** Uses the Python workspace in [02-setup-python.md](./02-setup-python.md).

```python
from langgraph.cache.memory import InMemoryCache
from langgraph.checkpoint.memory import InMemorySaver
from langgraph.checkpoint.sqlite import SqliteSaver
from langgraph.func import entrypoint, task
from langgraph.graph import END, START, StateGraph
from langgraph.types import CachePolicy, Command, Send, interrupt

# State schema: TypedDict (with Annotated reducers) or Pydantic BaseModel
# Deferred node: builder.add_node("join", join_fn, defer=True)
# Cached node:   builder.add_node("fetch", fetch_fn, cache_policy=CachePolicy(ttl=60))
# Compile:       graph = builder.compile(checkpointer=InMemorySaver(), cache=InMemoryCache())
# Invoke:        graph.invoke(input_data, config={"configurable": {"thread_id": "t-1"}, "recursion_limit": 25})
```

**Observed Output (Python, scratch-verified import check):**
```text
PY_EXPORTS_OK
```

---

## 4. TypeScript Implementation (Core Imports & Signatures)
> **Setup:** Uses the TypeScript workspace in [03-setup-typescript.md](./03-setup-typescript.md).

```typescript
import {
  Annotation,
  Command,
  END,
  MemorySaver,
  Send,
  START,
  StateGraph,
  entrypoint,
  interrupt,
  task,
} from "@langchain/langgraph";
import { InMemoryCache } from "@langchain/langgraph-checkpoint";
import { SqliteSaver } from "@langchain/langgraph-checkpoint-sqlite";

// State schema: Annotation.Root({...}) or Zod schema
// Deferred node: .addNode("join", joinFn, { defer: true })
// Cached node:   .addNode("fetch", fetchFn, { cachePolicy: { ttl: 60 } })
// Compile:       const graph = builder.compile({ checkpointer: new MemorySaver(), cache: new InMemoryCache() });
// Invoke:        await graph.invoke(inputData, { configurable: { thread_id: "t-1" }, recursionLimit: 25 });
```

**Observed Output (TypeScript, scratch-verified export check):**
```text
TS_EXPORTS: [
  'StateGraph',
  'Annotation',
  'Command',
  'Send',
  'interrupt',
  'entrypoint',
  'task',
  'MemorySaver'
]
CKPT_EXPORTS: [ 'BaseCache', 'InMemoryCache' ]
```

---

## 5. Python vs TypeScript Differences & Parity

| Feature | Python (`langgraph`) | TypeScript (`@langchain/langgraph`) | Parity & Key Difference |
| :--- | :--- | :--- | :--- |
| **State Schema** | `TypedDict` (+ `Annotated` reducers) or Pydantic `BaseModel` | `Annotation.Root({...})` or Zod schema | Full parity; Python uses `operator.add`, TS uses `{ reducer, default }` |
| **`StateGraph` Builder** | `add_node`, `add_edge`, `add_conditional_edges` (snake_case) | `addNode`, `addEdge`, `addConditionalEdges` (camelCase) | Full parity; TS builder methods chain fluently |
| **`Command`** | `Command(update=..., goto=..., resume=...)` | `new Command({ update, goto, resume })` | Full parity; combines state update + routing or HITL resume |
| **`Send` (Map-Reduce)** | `Send("worker", payload)` | `new Send("worker", payload)` | Full parity; dynamic parallel fan-out |
| **`interrupt` & Resume** | `val = interrupt(payload)` + `Command(resume=...)` | `const val = interrupt(payload)` + `new Command({ resume })` | Full parity; **resuming re-executes the interrupted node from its start** |
| **Functional API** | `@entrypoint` & `@task` decorators (`langgraph.func`) | `entrypoint(...)` & `task(...)` wrappers (`@langchain/langgraph`) | Full parity; decorators in Python vs higher-order functions in TS |
| **Node Caching** | `CachePolicy(key_func=..., ttl=...)` + `InMemoryCache` (`langgraph.cache.memory`) | `{ cachePolicy: { keyFunc, ttl } }` + `InMemoryCache` (`@langchain/langgraph-checkpoint`) | Full parity; Redis cache also available for distributed workloads |
| **Deferred Nodes** | `add_node("n", fn, defer=True)` | `addNode("n", fn, { defer: true })` | Full parity; waits until all upstream parallel branches finish |
| **Dev/Test Checkpointer** | `InMemorySaver` (`langgraph.checkpoint.memory`) | `MemorySaver` (`@langchain/langgraph`) | Full parity; different class name (`InMemorySaver` vs `MemorySaver`) |
| **SQLite Checkpointer** | `SqliteSaver` / `AsyncSqliteSaver` (`langgraph-checkpoint-sqlite`) | `SqliteSaver` (`@langchain/langgraph-checkpoint-sqlite`) | Full parity; local file persistence |
| **Postgres Checkpointer** | `PostgresSaver` / `AsyncPostgresSaver` (`langgraph-checkpoint-postgres`) | `PostgresSaver` (`@langchain/langgraph-checkpoint-postgres`) | Full parity (unverified: requires external Postgres service) |
| **Redis Checkpointer** | `RedisSaver` (`langgraph-checkpoint-redis`) | `RedisSaver` (`@langchain/langgraph-checkpoint-redis`) | Full parity; requires Redis 8.0+ or Redis Stack (unverified: requires external Redis) |
| **Strict Msgpack** | `LANGGRAPH_STRICT_MSGPACK=true` | `LANGGRAPH_STRICT_MSGPACK=true` | Full parity; restricts msgpack deserialization types |
| **Recursion Limit** | `config={"recursion_limit": 25}` | `{ recursionLimit: 25 }` | Full parity; snake_case vs camelCase |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Keep LLM calls behind `ChatProvider` (`04-provider-interface-and-fake-model.md`) and swap checkpointers (`InMemorySaver`/`MemorySaver` -> `SqliteSaver` -> `PostgresSaver`/`RedisSaver`) at `compile()` time without touching node logic.
- **Caching & Queues:** Use `CachePolicy` (`InMemoryCache` in dev, Redis cache in prod) on pure/expensive nodes, and offload non-blocking evaluations or trace exports to Redis-backed queues.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Non-idempotent side effect before `interrupt()` | Both | Email/charge fires twice when `Command(resume=...)` re-executes the node from its start | Wrap side effects in `@task` / `task` or use idempotency keys |
| Importing `InMemoryCache` from `@langchain/langgraph` in TS | TypeScript | Module export not found | Import `InMemoryCache` from `@langchain/langgraph-checkpoint` |
| Using `MemorySaver` vs `InMemorySaver` | Both | `ImportError` when porting snippets | Python uses `InMemorySaver` (alias `MemorySaver` in older code); TS exports `MemorySaver` |
| Leaving `LANGGRAPH_STRICT_MSGPACK` unset in prod | Both | Permissive checkpoint deserialization | Set `LANGGRAPH_STRICT_MSGPACK=true` in production |

---

## 8. When to Use (and When NOT to Use)
- **Use This Reference When:** Porting a LangGraph workflow between Python and TypeScript, or choosing between `StateGraph` and Functional API (`@entrypoint` / `@task`).
- **Avoid / Simplify When:** You only need a single-turn LLM call—use `ChatProvider` directly without a graph.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] What happens to a node's execution when you resume an `interrupt()` with `Command(resume=...)`?</summary>

- **Concise Answer:** The interrupted node **re-executes from its very beginning**, not from the line after `interrupt()`. When execution reaches `interrupt()` again, LangGraph returns the `resume` value instead of pausing.
- **Go Deeper:** Any code placed before `interrupt()` (like a database write or API call) will run a second time unless wrapped in a `@task` / `task` (which replays its cached result) or guarded by an idempotency key.
- **Common Trap:** Assuming `interrupt()` behaves like a OS thread suspension or Python generator `yield` that resumes mid-function.
</details>

<details>
<summary>2. [Intermediate] What is the difference between `defer=True` on a node and normal edge fan-in?</summary>

- **Concise Answer:** A deferred node (`defer=True` / `{ defer: true }`) waits until **all** pending upstream parallel paths (including dynamic `Send` branches or multi-hop paths of unequal length) have completed before executing.
- **Go Deeper:** Without `defer=True`, a downstream join node can trigger prematurely as soon as the shortest parallel branch finishes.
- **Common Trap:** Using a regular edge from two branches of different lengths and wondering why the join node runs twice.
</details>

<details>
<summary>3. [Advanced] Why does `LANGGRAPH_STRICT_MSGPACK=true` matter in production checkpointers?</summary>

- **Concise Answer:** Checkpointers serialize and deserialize graph state using msgpack/JSON. Enabling `LANGGRAPH_STRICT_MSGPACK=true` restricts deserialization to an allowlisted set of safe primitive and LangChain types, preventing arbitrary object instantiation from tampered checkpoint payloads.
- **Go Deeper:** Keeping state strictly JSON/msgpack-serializable (no custom un-allowlisted classes, DB connections, or closures) also guarantees forward compatibility across deployments.
- **Common Trap:** Storing arbitrary Python/JS class instances in graph state, which breaks under strict msgpack mode.
</details>

---

## 10. Further Reading
- [LangGraph Python Docs](https://langchain-ai.github.io/langgraph/)
- [LangGraph JS/TS Docs](https://langchain-ai.github.io/langgraphjs/)
- [LangChain & LangGraph Docs](https://docs.langchain.com/)

---

**Navigation:** [Prev: 05 Dev Tooling & Visualisation](./05-dev-tooling-and-visualisation.md) | [Module Index](./README.md) | [Next: Module 01 Core](../01-core/README.md)
