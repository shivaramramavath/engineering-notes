# Recursion Limits & Termination (Dual-Language Framework Note)

> Guard cyclic LangGraph workflows against infinite loops using `recursion_limit` / `recursionLimit`, `GraphRecursionError`, and graceful step-budget termination (`RemainingSteps` in Python, explicit step counters in TypeScript).

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangGraph |
| **Level** | Intermediate |
| **Prerequisites** | [`../00-setup/02-setup-python.md`](../00-setup/02-setup-python.md), [`../00-setup/03-setup-typescript.md`](../00-setup/03-setup-typescript.md), [`./05-command-and-send.md`](./05-command-and-send.md) |
| **Time to Read** | 15–20 minutes |
| **Status** | Complete |
| **Python Baseline** | `langgraph >= 1.3.3`, Python 3.12+ (verified on 3.14.0) |
| **TypeScript Baseline** | `@langchain/langgraph >= 1.8.0`, Node 22+ (verified on Node 24.11.1) |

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
- **What It Is:** Every LangGraph execution advances in discrete Pregel **supersteps** (one or more parallel nodes running per step). `recursion_limit` (Python) / `recursionLimit` (TypeScript) caps the maximum number of supersteps a single `invoke` / `stream` call can execute (default `25`). When the cap is exceeded without reaching `END`, LangGraph raises `GraphRecursionError`.
- **Why It Exists:** Agentic and evaluator-optimizer graphs intentionally contain cycles (e.g., `agent -> tools -> agent`). Without a superstep ceiling and a graceful exit path, a stuck tool call or oscillating prompt loops forever, burning tokens and compute.
- **Graceful Termination (`RemainingSteps` vs Step Counters):** Raising `GraphRecursionError` aborts the run without returning a final state. In Python, adding `remaining_steps: RemainingSteps` (a managed channel from `langgraph.managed`) lets a node inspect how many supersteps remain before the limit and route cleanly to `END` or a fallback summary node. In TypeScript (`@langchain/langgraph 1.8.0`), `RemainingSteps` is not exported, so you achieve the same graceful exit with an explicit step counter + `maxSteps` budget in state or runtime context.
- **Setup Reference:** Environment setup and shared provider interfaces live in [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

---

## 2. Architecture & Flow

```mermaid
flowchart TD
    S(["START"]) --> W["worker node"]
    W --> C{"Step budget / RemainingSteps > threshold?"}
    C -- "Yes (continue)" --> W
    C -- "No (graceful stop)" --> E(["END: return partial/summary state"])
    W -- "Unbounded loop exceeds recursion_limit" --> ERR["GraphRecursionError raised"]
```

---

## 3. Python Implementation
> **Setup:** Uses local Python `langgraph 1.3.3` with zero external LLM calls.

```python
from typing import Annotated, Literal
from typing_extensions import TypedDict
from operator import add

from langgraph.graph import StateGraph, START, END
from langgraph.errors import GraphRecursionError
from langgraph.managed import RemainingSteps


class LoopState(TypedDict):
    count: Annotated[int, add]
    remaining_steps: RemainingSteps
    status: str


def worker(state: LoopState) -> dict:
    # Gracefully stop if fewer than 3 supersteps remain
    if state["remaining_steps"] <= 2:
        return {"count": 0, "status": "stopped_gracefully"}
    return {"count": 1, "status": "running"}


def route(state: LoopState) -> Literal["worker", "__end__"]:
    if state["status"] == "stopped_gracefully":
        return END
    return "worker"


builder = StateGraph(LoopState)
builder.add_node("worker", worker)
builder.add_edge(START, "worker")
builder.add_conditional_edges("worker", route)
graph = builder.compile()

# 1. With RemainingSteps check: terminates cleanly before GraphRecursionError
res = graph.invoke({"count": 0, "status": "running"}, {"recursion_limit": 6})
print("Graceful stop:", res)

# 2. Without RemainingSteps check: hits GraphRecursionError
class UnsafeState(TypedDict):
    count: Annotated[int, add]

unsafe = StateGraph(UnsafeState)
unsafe.add_node("loop", lambda s: {"count": 1})
unsafe.add_edge(START, "loop")
unsafe.add_edge("loop", "loop")
unsafe_graph = unsafe.compile()

try:
    unsafe_graph.invoke({"count": 0}, {"recursion_limit": 4})
except GraphRecursionError as exc:
    print("Caught GraphRecursionError:", type(exc).__name__, str(exc).splitlines()[0])
```

**Observed Output (Python, scratch-verified):**
```text
Graceful stop: {'count': 3, 'status': 'stopped_gracefully'}
Caught GraphRecursionError: GraphRecursionError Recursion limit of 4 reached without hitting a stop condition. You can increase the limit by setting the `recursion_limit` config key.
```

---

## 4. TypeScript Implementation
> **Setup:** Uses `@langchain/langgraph 1.8.0` in `E:\Learning\LG-scratch\ts\`.

```typescript
import { StateGraph, Annotation, START, END, GraphRecursionError } from "@langchain/langgraph";

const LoopState = Annotation.Root({
  count: Annotation<number>({
    reducer: (a, b) => a + b,
    default: () => 0,
  }),
  maxSteps: Annotation<number>({
    reducer: (_a, b) => b,
    default: () => 3,
  }),
  status: Annotation<string>({
    reducer: (_a, b) => b,
    default: () => "running",
  }),
});

const safeGraph = new StateGraph(LoopState)
  .addNode("worker", (state) => {
    if (state.count + 1 >= state.maxSteps) {
      return { count: 1, status: "stopped_gracefully" };
    }
    return { count: 1, status: "running" };
  })
  .addEdge(START, "worker")
  .addConditionalEdges("worker", (state) =>
    state.status === "stopped_gracefully" ? END : "worker"
  )
  .compile();

// 1. Explicit step budget check: terminates cleanly before recursionLimit
const res = await safeGraph.invoke(
  { count: 0, maxSteps: 3, status: "running" },
  { recursionLimit: 6 }
);
console.log("Graceful stop:", JSON.stringify(res));

// 2. Unbounded cycle: hits GraphRecursionError
const UnsafeState = Annotation.Root({
  count: Annotation<number>({ reducer: (a, b) => a + b, default: () => 0 }),
});

const unsafeGraph = new StateGraph(UnsafeState)
  .addNode("loop", () => ({ count: 1 }))
  .addEdge(START, "loop")
  .addEdge("loop", "loop")
  .compile();

try {
  await unsafeGraph.invoke({ count: 0 }, { recursionLimit: 4 });
} catch (err) {
  if (err instanceof GraphRecursionError) {
    console.log("Caught GraphRecursionError:", err.name, err.message.split("\n")[0]);
  } else {
    throw err;
  }
}
```

**Observed Output (TypeScript, scratch-verified):**
```text
Graceful stop: {"count":3,"maxSteps":3,"status":"stopped_gracefully"}
Caught GraphRecursionError: GraphRecursionError Recursion limit of 4 reached without hitting a stop condition. You can increase the limit by setting the "recursionLimit" config key.
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Config Key** | `{"recursion_limit": 25}` | `{ recursionLimit: 25 }` | Snake-case vs camelCase; default is `25` in both |
| **Exception Class** | `from langgraph.errors import GraphRecursionError` | `import { GraphRecursionError } from "@langchain/langgraph"` | Both raise when superstep count exceeds limit |
| **Managed Step Budget** | `RemainingSteps` (`langgraph.managed`) | Not exported in `@langchain/langgraph 1.8.0` | **Partial parity:** use an explicit `steps` / `maxSteps` state channel or `context` field in TS |
| **Checkpointer Interaction** | `GraphRecursionError` halts before final `END` | Same | Earlier supersteps remain checkpointed if a checkpointer is attached |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Termination Policy:** Keep step budgets (`max_steps`, `recursion_limit`) in runtime configuration or `context_schema` (`09-config-and-runtime-context.md`) rather than hard-coding constants inside nodes, so tests can run tight limits (`recursion_limit=4`) while production workflows tune per-tenant budgets.
- **Checkpoints & Recovery:** When a graph is compiled with a checkpointer (`03-persistence-and-memory/`), each completed superstep is persisted before the next step runs. Even if `GraphRecursionError` fires, prior supersteps are inspectable via `get_state` / `getState` and `get_state_history` / `getStateHistory`.
- **Caching:** Do not rely on `CachePolicy` to prevent infinite loops—cached nodes still advance supersteps and count toward `recursion_limit`.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Leaving cyclic graphs at default `recursion_limit=25` without a stop condition | Both | Runaway token spend or sudden `GraphRecursionError` crash | Always set an explicit `recursion_limit` / `recursionLimit` and a graceful exit branch |
| Confusing node count with superstep count | Both | Limit triggers earlier than expected when subgraphs or parallel branches run | Remember `recursion_limit` counts **Pregel supersteps**, not individual node calls |
| Checking `remaining_steps == 0` in Python | Python | `GraphRecursionError` fires before the node gets a chance to route to `END` | Check `remaining_steps <= 2` so the node + `END` transition can finish |
| Importing `RemainingSteps` in TypeScript | TypeScript | Module/export not found in `@langchain/langgraph 1.8.0` | Track an explicit `stepCount` / `maxSteps` reducer in `Annotation.Root` |

---

## 8. When to Use (and When NOT to Use)
- **Use `recursion_limit` / `recursionLimit` When:** Every time you compile or invoke a graph with cycles (agent loops, retry-with-critique loops, reflection).
- **Use `RemainingSteps` / Step Budgets When:** The user expects a best-effort answer or structured partial result instead of a 500 error when the loop budget runs out.
- **Avoid Over-Inflating `recursion_limit` When:** A graph hits `25` steps unexpectedly—debug the routing condition first rather than blindly raising the limit to `200`.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] What does `recursion_limit` actually count in LangGraph?</summary>

- **Concise Answer:** It caps the maximum number of **Pregel supersteps** (not individual tool calls or LLM tokens) in a single graph invocation; the default is `25`.
- **Go Deeper:** In a fan-out step where 4 parallel nodes run simultaneously, that entire parallel wave counts as **1 superstep**. Conversely, a subgraph or `agent -> tools -> agent` cycle increments the superstep counter on every hop.
- **Common Trap:** Assuming `recursion_limit=10` allows 10 `agent -> tools` iterations; each `agent -> tools -> agent` round-trip is **2 supersteps**, so 10 supersteps only allows ~5 tool-calling rounds.
</details>

<details>
<summary>2. [Intermediate] How do you return a graceful fallback answer instead of crashing with `GraphRecursionError`?</summary>

- **Concise Answer:** Monitor the remaining step budget inside the looping node (`RemainingSteps` in Python, or an explicit step counter in TypeScript) and transition to `END` or a `summarize` node before the limit is reached.
- **Go Deeper:** In Python, `RemainingSteps` is a managed value injected into state automatically (`remaining_steps <= 2` gives enough headroom for the current node to emit a final message and transition to `END`).
- **Common Trap:** Catching `GraphRecursionError` outside `graph.invoke()` without a checkpointer—you lose the intermediate state accumulated during the loop unless you inspect the checkpointer or return early from inside the graph.
</details>

<details>
<summary>3. [Advanced] Why does `recursion_limit` still matter if your graph has a checkpointer and `interrupt()`?</summary>

- **Concise Answer:** Each `invoke` / `Command(resume=...)` call runs up to `recursion_limit` supersteps for that invocation; if a resumed run enters an unintended cycle, it still needs the superstep cap to fail safely without exhausting server workers.
- **Go Deeper:** In production, combine `recursion_limit` with node timeouts (`TimeoutPolicy` / `runTimeout`) and `RemainingSteps` so both infinite loops and hung external API calls are bounded.
- **Common Trap:** Storing non-serializable loop counters or timers in state—always keep state JSON/msgpack-serializable (`LANGGRAPH_STRICT_MSGPACK=true`).
</details>

---

## 10. Further Reading
- [LangGraph Python Docs](https://langchain-ai.github.io/langgraph/)
- [LangGraph JS/TS Docs](https://langchain-ai.github.io/langgraphjs/)
- [LangChain / LangGraph Docs](https://docs.langchain.com/)

---

**Navigation:** [Prev: Command & Send](./05-command-and-send.md) | [Module Index](./README.md) | [Next: Node Retries & Error Handling](./07-node-retries-and-error-handling.md)
