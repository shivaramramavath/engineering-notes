# Checkpointers (Dual-Language Framework Note)

> Persist graph state after every Pregel superstep using `InMemorySaver`/`MemorySaver`, `SqliteSaver`, `PostgresSaver`, or `RedisSaver`, enabling thread continuity, crash recovery, and human-in-the-loop interrupts in Python and TypeScript.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangGraph |
| **Level** | Beginner |
| **Prerequisites** | [`./README.md`](./README.md), [`../00-setup/02-setup-python.md`](../00-setup/02-setup-python.md), [`../00-setup/03-setup-typescript.md`](../00-setup/03-setup-typescript.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete (`InMemorySaver`/`MemorySaver` & `SqliteSaver` scratch-verified; `PostgresSaver` & `RedisSaver` unverified — requires external service) |
| **Python Baseline** | `langgraph >= 1.0`, `langgraph-checkpoint-sqlite >= 3.0`, Python 3.12+ |
| **TypeScript Baseline** | `@langchain/langgraph >= 1.0`, `@langchain/langgraph-checkpoint-sqlite >= 1.0`, Node 22 LTS, TS 5.x |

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
- **What It Is:** A **checkpointer** (`BaseCheckpointSaver`) is a persistence adapter passed to `compile(checkpointer=...)` / `compile({ checkpointer })`. At the end of every Pregel superstep, LangGraph serializes the current graph state, pending writes, and next-node pointers into a `Checkpoint` keyed by `(thread_id, checkpoint_ns, checkpoint_id)`.
- **Why It Exists:** Without a checkpointer, `StateGraph` is stateless across invocations—every `invoke` starts from scratch, crashes lose all progress, and `interrupt()` cannot pause and resume a workflow.
- **Backend Tiering:**
  - **`InMemorySaver` (Python) / `MemorySaver` (TS):** Ephemeral dict/Map in process RAM. Ideal for unit tests and local prototyping.
  - **`SqliteSaver` / `AsyncSqliteSaver`:** Single-file SQLite database (`:memory:` or disk path). Ideal for local CLI tools, single-node apps, and integration tests.
  - **`PostgresSaver` / `AsyncPostgresSaver`:** Production multi-instance relational store with connection pooling (`psycopg` / `pg`).
  - **`RedisSaver`:** Low-latency in-memory + persistent store (requires Redis 8.0+ or Redis Stack with RedisJSON + RediSearch).
- **Serialization Security (`LANGGRAPH_STRICT_MSGPACK=true`):** LangGraph's `JsonPlusSerializer` uses MessagePack/JSON. Setting `LANGGRAPH_STRICT_MSGPACK=true` in production restricts deserialization to safe primitive/registered types and blocks arbitrary object instantiation.
- **Setup Reference:** Package installation and environment configuration live in [`../00-setup/02-setup-python.md`](../00-setup/02-setup-python.md) and [`../00-setup/03-setup-typescript.md`](../00-setup/03-setup-typescript.md).

---

## 2. Architecture & Flow

```mermaid
sequenceDiagram
    participant App as Application
    participant Graph as Compiled StateGraph
    participant Ser as JsonPlusSerializer (strict msgpack)
    participant CP as Checkpointer (Memory / SQLite / Postgres / Redis)

    App->>Graph: invoke(input, { configurable: { thread_id: "t-1" } })
    Graph->>CP: getTuple("t-1") — load latest checkpoint
    CP-->>Graph: StateSnapshot (or None if new thread)
    loop Each Pregel Superstep
        Graph->>Graph: Execute active node(s) & apply reducers
        Graph->>Ser: Serialize state + channel versions
        Graph->>CP: put(checkpoint, metadata) + putWrites(pending)
    end
    Graph-->>App: Final state (checkpoint_id persisted)
```

---

## 3. Python Implementation
> **Setup:** Uses packages installed in [`../00-setup/02-setup-python.md`](../00-setup/02-setup-python.md).

```python
import os

os.environ["LANGGRAPH_STRICT_MSGPACK"] = "true"

from typing import TypedDict
from langgraph.graph import StateGraph, START, END
from langgraph.checkpoint.memory import InMemorySaver
from langgraph.checkpoint.sqlite import SqliteSaver


class CounterState(TypedDict):
    user: str
    count: int


def increment(state: CounterState) -> dict:
    return {"count": state["count"] + 1}


builder = StateGraph(CounterState)
builder.add_node("increment", increment)
builder.add_edge(START, "increment")
builder.add_edge("increment", END)

# 1. InMemorySaver (dev / unit tests)
mem_app = builder.compile(checkpointer=InMemorySaver())
mem_cfg = {"configurable": {"thread_id": "mem-1"}}
mem_res = mem_app.invoke({"user": "alice", "count": 0}, mem_cfg)
mem_snap = mem_app.get_state(mem_cfg)
print("InMemorySaver result:", mem_res)
print("InMemorySaver checkpoint_id:", mem_snap.config["configurable"]["checkpoint_id"])

# 2. SqliteSaver (durable local disk / single-process)
with SqliteSaver.from_conn_string(":memory:") as sqlite_saver:
    sql_app = builder.compile(checkpointer=sqlite_saver)
    sql_cfg = {"configurable": {"thread_id": "sql-1"}}
    sql_app.invoke({"user": "bob", "count": 10}, sql_cfg)
    sql_res = sql_app.invoke({"user": "bob", "count": 20}, sql_cfg)
    sql_snap = sql_app.get_state(sql_cfg)
    print("SqliteSaver result:", sql_res)
    print("SqliteSaver next:", sql_snap.next)
    print("SqliteSaver checkpoint_id:", sql_snap.config["configurable"]["checkpoint_id"])
```

**Observed Output (Python, scratch-verified):**
```text
InMemorySaver result: {'user': 'alice', 'count': 1}
InMemorySaver checkpoint_id: 1f1f7aa4-58ed-638e-8001-e957a3d07b02
SqliteSaver result: {'user': 'bob', 'count': 21}
SqliteSaver next: ()
SqliteSaver checkpoint_id: 1f1f7aa4-593e-6d72-8004-47c765a84a4a
```

### Production Checkpointers (`PostgresSaver` & `RedisSaver`) — Reference Snippet
```python
# Requires running PostgreSQL or Redis Stack (8.0+ / RedisJSON + RediSearch)
from langgraph.checkpoint.postgres import PostgresSaver
from langgraph.checkpoint.redis import RedisSaver

with PostgresSaver.from_conn_string("postgresql://user:pass@localhost:5432/langgraph") as pg:
    pg.setup()  # Idempotent: creates checkpoint tables on first boot
    pg_app = builder.compile(checkpointer=pg)

with RedisSaver.from_conn_string("redis://localhost:6379") as rds:
    rds.setup()  # Creates RediSearch indexes
    rds_app = builder.compile(checkpointer=rds)
```

**Observed Output (Python, PostgresSaver / RedisSaver):**
```text
unverified (requires external service)
```

---

## 4. TypeScript Implementation
> **Setup:** Uses packages installed in [`../00-setup/03-setup-typescript.md`](../00-setup/03-setup-typescript.md).

```typescript
import { Annotation, StateGraph, START, END, MemorySaver } from "@langchain/langgraph";
import { SqliteSaver } from "@langchain/langgraph-checkpoint-sqlite";

const CounterState = Annotation.Root({
  user: Annotation<string>(),
  count: Annotation<number>(),
});

const increment = (state: typeof CounterState.State) => ({
  count: state.count + 1,
});

const builder = new StateGraph(CounterState)
  .addNode("increment", increment)
  .addEdge(START, "increment")
  .addEdge("increment", END);

// 1. MemorySaver (dev / unit tests)
const memApp = builder.compile({ checkpointer: new MemorySaver() });
const memCfg = { configurable: { thread_id: "mem-1" } };
const memRes = await memApp.invoke({ user: "alice", count: 0 }, memCfg);
const memSnap = await memApp.getState(memCfg);
console.log("MemorySaver result:", memRes);
console.log("MemorySaver checkpoint_id:", memSnap.config.configurable?.checkpoint_id);

// 2. SqliteSaver (durable local disk / single-process)
const sqliteSaver = SqliteSaver.fromConnString(":memory:");
const sqlApp = builder.compile({ checkpointer: sqliteSaver });
const sqlCfg = { configurable: { thread_id: "sql-1" } };
await sqlApp.invoke({ user: "bob", count: 10 }, sqlCfg);
const sqlRes = await sqlApp.invoke({ user: "bob", count: 20 }, sqlCfg);
const sqlSnap = await sqlApp.getState(sqlCfg);
console.log("SqliteSaver result:", sqlRes);
console.log("SqliteSaver next:", sqlSnap.next);
console.log("SqliteSaver checkpoint_id:", sqlSnap.config.configurable?.checkpoint_id);
```

**Observed Output (TypeScript, scratch-verified):**
```text
MemorySaver result: { user: 'alice', count: 1 }
MemorySaver checkpoint_id: 1f1f7aa5-4874-6c10-8001-9fe5979ca35c
SqliteSaver result: { user: 'bob', count: 21 }
SqliteSaver next: []
SqliteSaver checkpoint_id: 1f1f7aa5-4999-6b90-8004-df08474d42b9
```

### Production Checkpointer (`PostgresSaver`) — Reference Snippet
```typescript
// Requires running PostgreSQL instance
import { PostgresSaver } from "@langchain/langgraph-checkpoint-postgres";

const pgSaver = PostgresSaver.fromConnString("postgresql://user:pass@localhost:5432/langgraph");
await pgSaver.setup(); // Creates checkpoint tables if missing
const pgApp = builder.compile({ checkpointer: pgSaver });
```

**Observed Output (TypeScript, PostgresSaver):**
```text
unverified (requires external service)
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **In-Memory Class** | `InMemorySaver` (`langgraph.checkpoint.memory`) | `MemorySaver` (`@langchain/langgraph`) | Different class name (`InMemorySaver` vs `MemorySaver`). |
| **SQLite Lifecycle** | Context manager `with SqliteSaver.from_conn_string(...) as saver:` | Direct return `SqliteSaver.fromConnString(...)` (sync) | In Python, closing the context manager closes the SQLite connection. |
| **Async SQLite / Postgres** | Separate `AsyncSqliteSaver` / `AsyncPostgresSaver` | Single `PostgresSaver` / `SqliteSaver` with async methods | Python requires `Async*` variants when calling `.ainvoke()` / `.astream()`. |
| **Redis Checkpointer** | `langgraph-checkpoint-redis` (`RedisSaver`) | `@langchain/langgraph-checkpoint-redis` | Both require Redis 8.0+ or Redis Stack (RedisJSON + RediSearch). |
| **Feature Parity** | Full | Full (`MemorySaver`, `SqliteSaver`, `PostgresSaver`) | Identical checkpoint tuple model (`thread_id`, `checkpoint_ns`, `checkpoint_id`). |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** All checkpointers implement `BaseCheckpointSaver` (Python `langgraph.checkpoint.base.BaseCheckpointSaver`, TS `@langchain/langgraph-checkpoint` `BaseCheckpointSaver`). Inject the checkpointer via a factory function (`build_graph(checkpointer: BaseCheckpointSaver)`) so unit tests pass `InMemorySaver`/`MemorySaver` and production passes `PostgresSaver`.
- **Caching & Queues:** Do not use a checkpointer as a general-purpose LLM response cache—use `CachePolicy` with `InMemoryCache` or Redis cache for node-level caching, and Redis-backed queues for async side effects (trace export, evals).

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Omitting `thread_id` when a checkpointer is attached | Both | `ValueError: Checkpointer requires one or more of the following 'configurable' keys: thread_id` | Always pass `{"configurable": {"thread_id": "..."}}` on every `invoke`/`stream`. |
| Using sync `SqliteSaver` with `ainvoke()` | Python | `NotImplementedError` on async checkpoint methods | Use `AsyncSqliteSaver` / `AsyncPostgresSaver` for async graph execution. |
| Storing non-serializable objects (DB clients, sockets) in state | Both | `TypeError` / msgpack serialization failure | Store only JSON/msgpack-serializable data; inject clients via `RunnableConfig` / runtime context. |
| Skipping `LANGGRAPH_STRICT_MSGPACK=true` in production | Python | Broad msgpack type deserialization surface | Set `LANGGRAPH_STRICT_MSGPACK=true` in production environments. |
| Forgetting `.setup()` on first `PostgresSaver` / `RedisSaver` boot | Both | `relation "checkpoints" does not exist` | Call `saver.setup()` / `await saver.setup()` during app startup or migration. |

---

## 8. When to Use (and When NOT to Use)
- **Use When:**
  - You need multi-turn conversation memory, human-in-the-loop `interrupt()`/`resume`, crash recovery, or time-travel debugging.
- **Avoid / Simplify When:**
  - Your graph is a single-shot stateless pipeline (e.g., batch classification) with no interrupts or multi-turn state—compile without a checkpointer to avoid serialization and storage overhead.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] What does a LangGraph checkpointer save, and when does it write?</summary>

- **Concise Answer:** It saves a `Checkpoint` (state channel values, channel versions, and pending writes) keyed by `thread_id` and `checkpoint_id` at the end of every Pregel superstep.
- **Go Deeper:** Writing per superstep (rather than only at graph end) is what enables mid-graph `interrupt()` pauses and crash recovery without re-running completed upstream nodes.
- **Common Trap:** Assuming checkpoints are only written when `END` is reached—if a node crashes in superstep 3, supersteps 1 and 2 are already persisted.
</details>

<details>
<summary>2. [Intermediate] Why does Python have both `SqliteSaver` and `AsyncSqliteSaver`?</summary>

- **Concise Answer:** `SqliteSaver` wraps synchronous `sqlite3`, whereas `AsyncSqliteSaver` wraps `aiosqlite` so `.ainvoke()` and `.astream()` do not block the asyncio event loop.
- **Go Deeper:** Calling `.ainvoke()` with a sync `SqliteSaver` raises `NotImplementedError` because the sync saver does not implement `aget_tuple` / `aput`.
- **Common Trap:** Using `InMemorySaver` in tests (which implements both sync and async) and only discovering the sync/async mismatch when switching to `SqliteSaver` or `PostgresSaver` in staging.
</details>

<details>
<summary>3. [Advanced] Why should you set `LANGGRAPH_STRICT_MSGPACK=true` in production?</summary>

- **Concise Answer:** It restricts `JsonPlusSerializer` msgpack deserialization to safe, explicitly allowed types, preventing untrusted or tampered checkpoint payloads from instantiating arbitrary Python objects.
- **Go Deeper:** In strict mode, state must consist of standard primitives, collections, and registered LangChain/Pydantic types; custom non-serializable classes are rejected early.
- **Common Trap:** Putting arbitrary custom classes or runtime handles into state during local dev and hitting serialization errors once strict mode is enabled.
</details>

---

## 10. Further Reading
- [Official Python Persistence Docs](https://langchain-ai.github.io/langgraph/concepts/persistence/)
- [Official TypeScript/JS Persistence Docs](https://langchain-ai.github.io/langgraphjs/concepts/persistence/)

---

**Navigation:** [Prev: Module Index](./README.md) | [Module Index](./README.md) | [Next: Threads and Multi-Tenancy](./01-threads-and-multi-tenancy.md)
