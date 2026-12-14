# LangGraph API Cheatsheet (Dual-Language Framework Note)

> Side-by-side Python (`langgraph 1.3.3`) and TypeScript (`@langchain/langgraph ^1.8.0`) quick reference for `StateGraph`, `@entrypoint`/`@task`, `Command`, `Send`, `interrupt()`, checkpointers, `InMemoryStore`, `RetryPolicy`, `CachePolicy`, and `defer=True`.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangGraph (`langgraph 1.3.3` / `@langchain/langgraph ^1.8.0`) |
| **Level** | Intermediate |
| **Prerequisites** | [Python Setup](../00-setup/02-setup-python.md), [TypeScript Setup](../00-setup/03-setup-typescript.md), [Provider Interface](../00-setup/04-provider-interface-and-fake-model.md) |
| **Time to Read** | 15–20 minutes |
| **Status** | Complete |
| **Python Baseline** | `langgraph 1.3.3`, `langchain-core 1.9.4`, Python `3.14.0` |
| **TypeScript Baseline** | `@langchain/langgraph ^1.8.0`, `@langchain/core ^1.5.4`, Node `v24.11.1` |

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
- **What It Is:** A single-page API translation table and runnable reference pairing every core LangGraph v1.x primitive in Python and TypeScript:
  - **Graph API:** `StateGraph`, `START`/`END`, `add_node` / `addNode`, `add_edge` / `addEdge`, `add_conditional_edges` / `addConditionalEdges`, `defer=True` / `{ defer: true }`.
  - **Functional API:** `@entrypoint` + `@task` (Python `langgraph.func`) and `entrypoint` + `task` (TS `@langchain/langgraph`).
  - **Dynamic Control Flow:** `Send(node, payload)` for dynamic map-reduce fan-out, `Command(update=..., goto=..., resume=...)` for atomic state update + routing or HITL resume, and `interrupt(value)` for durable pauses.
  - **Persistence & Resilience:** Checkpointers (`InMemorySaver` / `MemorySaver`, `SqliteSaver`, `PostgresSaver`, `RedisSaver`), cross-thread `InMemoryStore`, `RetryPolicy`, and `CachePolicy` + `InMemoryCache`.
- **Why It Exists:** Polyglot teams frequently port agent graphs between Python backends and TypeScript/Node services. Having exact import paths, option casing (`snake_case` vs `camelCase`), and verified behavioral parity eliminates guesswork.
- **Setup Reference:** Package installation, `.env` loading, and `FakeChatProvider` / `MODEL_NAME` setup live once in [`../00-setup/02-setup-python.md`](../00-setup/02-setup-python.md), [`../00-setup/03-setup-typescript.md`](../00-setup/03-setup-typescript.md), and [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

### Side-by-Side API Quick Reference

| Primitive | Python (`langgraph 1.3.3`) | TypeScript (`@langchain/langgraph ^1.8.0`) | Notes |
| :--- | :--- | :--- | :--- |
| **State Schema** | `class S(TypedDict): ...` or `BaseModel` | `Annotation.Root({ ... })` or Zod | Use `Annotated[list, operator.add]` / `reducer` for fan-in |
| **Graph Builder** | `StateGraph(S)` | `new StateGraph(S)` | Compiled via `.compile(...)` |
| **Functional Entry** | `@entrypoint(checkpointer=...)` | `entrypoint({ name, checkpointer }, fn)` | Persists via checkpointer; tasks replay deterministically |
| **Functional Task** | `@task` -> `.result()` | `task("name", fn)` -> `await fn(...)` | Isolates non-idempotent side effects on resume |
| **Dynamic Fan-Out** | `Send("worker", payload)` | `new Send("worker", payload)` | Returned from conditional edge / routing fn |
| **Update + Route** | `Command(update=..., goto=...)` | `new Command({ update, goto })` | Combines state patch and next node(s) |
| **HITL Pause / Resume** | `interrupt(val)` + `Command(resume=ans)` | `interrupt(val)` + `new Command({ resume: ans })` | Resuming **re-executes the interrupted node from its start** |
| **Deferred Fan-In** | `add_node("join", fn, defer=True)` | `.addNode("join", fn, { defer: true })` | Waits until all upstream parallel branches finish |
| **Node Retry** | `RetryPolicy(max_attempts=2)` | `{ retryPolicy: { maxAttempts: 2 } }` | Passed to `add_node` / `.addNode` |
| **Node Cache** | `CachePolicy(ttl=60)` + `InMemoryCache()` | `{ cachePolicy: { ttl: 60 } }` + `new InMemoryCache()` | `InMemoryCache` from `@langchain/langgraph-checkpoint` in TS |
| **Checkpointer (Dev)** | `InMemorySaver()` | `new MemorySaver()` | Built-in; use `SqliteSaver` / `PostgresSaver` in prod |
| **Cross-Thread Store** | `InMemoryStore()` | `new InMemoryStore()` | Passed to `compile(store=...)` / `compile({ store })` |

---

## 2. Architecture & Flow

```mermaid
flowchart LR
    START(["START"]) -->|"fan_out() -> [Send]"| W1["worker (RetryPolicy + CachePolicy)"]
    START -->|"fan_out() -> [Send]"| W2["worker (RetryPolicy + CachePolicy)"]
    W1 -->|"reducer merges items"| J["join (defer=True + interrupt)"]
    W2 -->|"reducer merges items"| J
    J -->|"Command(resume=true)"| END(["END"])
```

---

## 3. Python Implementation
> **Setup:** Uses the workspace in [`../00-setup/02-setup-python.md`](../00-setup/02-setup-python.md). State stays JSON/msgpack-serializable (`LANGGRAPH_STRICT_MSGPACK=true` in production).

```python
from typing import Annotated, TypedDict
import operator
from langgraph.graph import StateGraph, START, END
from langgraph.func import entrypoint, task
from langgraph.types import Command, Send, interrupt, RetryPolicy, CachePolicy
from langgraph.checkpoint.memory import InMemorySaver
from langgraph.store.memory import InMemoryStore
from langgraph.cache.memory import InMemoryCache


class S(TypedDict):
    items: Annotated[list[str], operator.add]
    approved: bool


def fan_out(state: S):
    return [Send("worker", {"items": [x], "approved": False}) for x in ["a", "b"]]


def worker(state: S):
    return {"items": [f"done:{state['items'][0]}"]}


def join_node(state: S):
    # Note: on Command(resume=...), join_node re-executes from its start.
    ok = interrupt({"question": "Approve?", "count": len(state["items"])})
    return {"approved": bool(ok)}


builder = StateGraph(S)
builder.add_node(
    "worker",
    worker,
    retry_policy=RetryPolicy(max_attempts=2),
    cache_policy=CachePolicy(ttl=60),
)
builder.add_node("join", join_node, defer=True)
builder.add_conditional_edges(START, fan_out, ["worker"])
builder.add_edge("worker", "join")
builder.add_edge("join", END)

graph = builder.compile(
    checkpointer=InMemorySaver(),
    store=InMemoryStore(),
    cache=InMemoryCache(),
)

cfg = {"configurable": {"thread_id": "cs-py-1"}}
r1 = graph.invoke({"items": [], "approved": False}, cfg)
print("Paused:", "__interrupt__" in r1, r1["__interrupt__"][0].value)

r2 = graph.invoke(Command(resume=True), cfg)
print("Resumed:", r2["approved"], r2["items"])


@task
def double(x: int) -> int:
    return x * 2


@entrypoint(checkpointer=InMemorySaver())
def wf(n: int) -> int:
    return double(n).result()


print("Functional:", wf.invoke(21, {"configurable": {"thread_id": "fn-1"}}))
```

**Observed Output (Python, scratch-verified):**
```text
Paused: True {'question': 'Approve?', 'count': 2}
Resumed: True ['done:a', 'done:b']
Functional: 42
```

---

## 4. TypeScript Implementation
> **Setup:** Uses the workspace in [`../00-setup/03-setup-typescript.md`](../00-setup/03-setup-typescript.md).

```typescript
import {
  Annotation,
  StateGraph,
  START,
  END,
  Command,
  Send,
  interrupt,
  MemorySaver,
  InMemoryStore,
  entrypoint,
  task,
} from "@langchain/langgraph";
import { InMemoryCache } from "@langchain/langgraph-checkpoint";

const S = Annotation.Root({
  items: Annotation<string[]>({
    reducer: (a, b) => a.concat(b),
    default: () => [],
  }),
  approved: Annotation<boolean>({
    reducer: (_, b) => b,
    default: () => false,
  }),
});

function fanOut(_state: typeof S.State) {
  return ["a", "b"].map((x) => new Send("worker", { items: [x], approved: false }));
}

function worker(state: typeof S.State) {
  return { items: [`done:${state.items[0]}`] };
}

function joinNode(state: typeof S.State) {
  // Note: on new Command({ resume }), joinNode re-executes from its start.
  const ok = interrupt({ question: "Approve?", count: state.items.length });
  return { approved: Boolean(ok) };
}

const graph = new StateGraph(S)
  .addNode("worker", worker, {
    retryPolicy: { maxAttempts: 2 },
    cachePolicy: { ttl: 60 },
  })
  .addNode("join", joinNode, { defer: true })
  .addConditionalEdges(START, fanOut, ["worker"])
  .addEdge("worker", "join")
  .addEdge("join", END)
  .compile({
    checkpointer: new MemorySaver(),
    store: new InMemoryStore(),
    cache: new InMemoryCache(),
  });

const cfg = { configurable: { thread_id: "cs-ts-1" } };
const r1 = await graph.invoke({ items: [], approved: false }, cfg);
console.log("Paused:", "__interrupt__" in r1, (r1 as any).__interrupt__[0].value);

const r2 = await graph.invoke(new Command({ resume: true }), cfg);
console.log("Resumed:", r2.approved, r2.items);

const doubleTask = task("double", async (x: number) => x * 2);
const wf = entrypoint(
  { name: "wf", checkpointer: new MemorySaver() },
  async (n: number) => await doubleTask(n)
);
console.log("Functional:", await wf.invoke(21, { configurable: { thread_id: "fn-ts-1" } }));
```

**Observed Output (TypeScript, scratch-verified):**
```text
Paused: true { question: 'Approve?', count: 2 }
Resumed: true [ 'done:a', 'done:b' ]
Functional: 42
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Memory Checkpointer** | `InMemorySaver` (`langgraph.checkpoint.memory`) | `MemorySaver` (`@langchain/langgraph`) | Different class name for the same in-memory checkpointer |
| **Cache Class** | `InMemoryCache` (`langgraph.cache.memory`) | `InMemoryCache` (`@langchain/langgraph-checkpoint`) | TS imports `InMemoryCache` from the checkpoint package |
| **Node Options** | `retry_policy=RetryPolicy(...)`, `cache_policy=CachePolicy(...)`, `defer=True` | `{ retryPolicy: {...}, cachePolicy: {...}, defer: true }` | Python uses dataclasses; TS uses plain config objects |
| **Functional API** | `@entrypoint` / `@task` with `.result()` | `entrypoint({ name, ... }, fn)` / `task("name", fn)` with `await` | TS requires explicit string names for `entrypoint` and `task` |
| **Feature Parity** | Full | Full | All core graph, functional, store, cache, and HITL primitives match |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Keep LLM providers behind `ChatProvider` (`Protocol` in Python, `interface` in TS) and swap checkpointers (`InMemorySaver`/`MemorySaver` -> `SqliteSaver` -> `PostgresSaver` / `RedisSaver`) at `compile(...)` time without changing node code.
- **Caching & Queues:** Use `CachePolicy` + `InMemoryCache` (or Redis cache) for pure/deterministic nodes, and offload async side effects (evaluations, trace export, webhooks) to Redis-backed queues. Never store non-serializable clients or secrets in graph state; enable `LANGGRAPH_STRICT_MSGPACK=true` in production.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Non-idempotent side effect before `interrupt()` | Both | Email/DB write runs twice when `Command(resume=...)` re-executes the node from its start | Wrap side effects in `@task` / `task`, or place them in a separate node after `interrupt()` |
| Missing `checkpointer` with `interrupt()` | Both | Graph throws or cannot resume `thread_id` | Always pass a checkpointer to `.compile(...)` and supply `configurable.thread_id` |
| Unbounded cycles without `recursion_limit` | Both | Infinite loop until default limit (25) or runaway cost | Set `recursion_limit` / `recursionLimit` in `config` and enforce an explicit loop counter |
| Non-serializable objects in state | Both | Checkpointer serialization fails under `LANGGRAPH_STRICT_MSGPACK=true` | Keep state JSON/msgpack-serializable; pass DB/HTTP clients via runtime config or closures |

---

## 8. When to Use (and When NOT to Use)
- **Use When:** Building cyclic, multi-step, or human-in-the-loop agent workflows that need durable checkpoints, parallel fan-out (`Send`), or node-level retry/caching.
- **Avoid / Simplify When:** A single-turn LLM call or linear 2-step prompt chain suffices—use a plain SDK call or LangChain runnable instead.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] When should you choose @entrypoint/@task over StateGraph?</summary>

- **Concise Answer:** Use `StateGraph` when you want explicit visualizable nodes, edges, reducers, and multi-agent routing; use `@entrypoint`/`@task` when your workflow reads naturally as standard control flow (`if`/`for`/`try`) and you mainly need durable checkpointing and `interrupt()` replay.
- **Go Deeper:** Under the hood both compile to LangGraph's Pregel runtime, so both support checkpointers, streaming, and `interrupt()`.
- **Common Trap:** Mixing `StateGraph` reducers with `@entrypoint` expecting automatic message merging—functional workflows manage local variables directly.
</details>

<details>
<summary>2. [Intermediate] What happens inside a node when you resume an interrupt with Command(resume=...)?</summary>

- **Concise Answer:** LangGraph **re-executes the interrupted node from its start**; on replay, `interrupt(...)` returns the resume value instead of pausing.
- **Go Deeper:** Any code *before* `interrupt()` runs again on resume. If that code mutates external state (e.g., charges a card or sends an email), wrap it in a `@task` / `task` (whose result is cached in the checkpoint) or move it to a downstream node.
- **Common Trap:** Assuming execution resumes on the line immediately after `interrupt()` like a Python generator `yield`.
</details>

<details>
<summary>3. [Advanced] Why does defer=True exist when you already have a reducer?</summary>

- **Concise Answer:** A reducer merges state updates *within* a superstep, whereas `defer=True` delays executing a downstream fan-in node until **all** upstream parallel paths (even multi-hop branches of unequal depth) have finished.
- **Go Deeper:** Without `defer=True`, a downstream node connected to two branches of length 1 and length 3 would fire after step 1 and again after step 3.
- **Common Trap:** Expecting `defer=True` to work without an edge from the parallel branches to the join node.
</details>

---

## 10. Further Reading
- [LangGraph Python Docs](https://langchain-ai.github.io/langgraph/)
- [LangGraph JS/TS Docs](https://langchain-ai.github.io/langgraphjs/)
- [LangChain / LangGraph Docs](https://docs.langchain.com/)

---

**Navigation:** [Prev: Module Index](./README.md) | [Module Index](./README.md) | [Next: Streaming, Interrupts & Pattern Chooser](./01-streaming-interrupts-and-patterns.md)
