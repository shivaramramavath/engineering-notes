# Reducers in Depth (Dual-Language Framework Note)

> Control how LangGraph merges state updates from sequential and parallel nodes using `operator.add`, `add_messages` (`messagesStateReducer`), and custom reducer functions in Python and TypeScript.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangGraph |
| **Level** | Beginner |
| **Prerequisites** | [`../00-setup/README.md`](../00-setup/README.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete |
| **Python Baseline** | `langgraph >= 1.0`, Python 3.12+ |
| **TypeScript Baseline** | `@langchain/langgraph >= 1.0`, Node 22 LTS, TS 5.x |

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
- **What It Is:** By default, a state field uses a **Last-Write-Wins (overwrite)** channel: returning `{"score": 5}` replaces the old `score`. A **reducer** is a pure binary function `(existing_value, new_update) -> merged_value` attached to a state field that defines how updates are combined.
- **Why It Exists:** In LangGraph's Pregel superstep model, two parallel nodes in the same superstep cannot both overwrite the same list or counter without losing one update. Reducers (`operator.add` for lists, `add_messages` / `messagesStateReducer` for chat histories with ID-based edits/deletions, or custom functions like `keep_max`) make concurrent updates deterministic.
- **Setup Reference:** Provider interfaces, fake/mock models, and env setup live once in [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

---

## 2. Architecture & Flow

```mermaid
flowchart LR
    S0["Current State: logs=['init'], best=3"] --> N1["Node A returns logs=['a'], best=9"]
    S0 --> N2["Node B returns logs=['b'], best=5"]
    N1 --> R["Channel Reducers: operator.add / keep_max"]
    N2 --> R
    R --> S1["Next State: logs=['init','a','b'], best=9"]
```

---

## 3. Python Implementation
> **Setup:** Uses deterministic node updates; see [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

```python
import operator
from typing import Annotated, TypedDict
from langchain_core.messages import AnyMessage, HumanMessage, AIMessage, RemoveMessage
from langgraph.graph import StateGraph, START, END, add_messages


def keep_max(existing: int, update: int) -> int:
    return max(existing, update)


class ReducerState(TypedDict):
    logs: Annotated[list[str], operator.add]
    messages: Annotated[list[AnyMessage], add_messages]
    best_score: Annotated[int, keep_max]


def step_one(state: ReducerState) -> dict:
    return {
        "logs": ["step_one"],
        "messages": [AIMessage(id="m-ai", content="Draft v1")],
        "best_score": 9,
    }


def step_two(state: ReducerState) -> dict:
    # Overwrite m-ai by ID, remove m-human by ID, and propose a lower score (5 < 9)
    return {
        "logs": ["step_two"],
        "messages": [
            AIMessage(id="m-ai", content="Draft v2 (edited)"),
            RemoveMessage(id="m-human"),
        ],
        "best_score": 5,
    }


app = (
    StateGraph(ReducerState)
    .add_node("step_one", step_one)
    .add_node("step_two", step_two)
    .add_edge(START, "step_one")
    .add_edge("step_one", "step_two")
    .add_edge("step_two", END)
    .compile()
)

if __name__ == "__main__":
    result = app.invoke(
        {
            "logs": ["init"],
            "messages": [HumanMessage(id="m-human", content="Write a draft")],
            "best_score": 3,
        }
    )
    print("logs:", result["logs"])
    print("best_score:", result["best_score"])
    print("messages:", [(m.id, m.content) for m in result["messages"]])
```

**Observed Output (Python, scratch-verified):**
```text
logs: ['init', 'step_one', 'step_two']
best_score: 9
messages: [('m-ai', 'Draft v2 (edited)')]
```

---

## 4. TypeScript Implementation
> **Setup:** Uses deterministic node updates; see [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

```typescript
import {
  Annotation,
  StateGraph,
  START,
  END,
  messagesStateReducer,
} from "@langchain/langgraph";
import {
  BaseMessage,
  HumanMessage,
  AIMessage,
  RemoveMessage,
} from "@langchain/core/messages";

const ReducerState = Annotation.Root({
  logs: Annotation<string[]>({
    reducer: (existing, update) => existing.concat(update),
    default: () => [],
  }),
  messages: Annotation<BaseMessage[]>({
    reducer: messagesStateReducer,
    default: () => [],
  }),
  bestScore: Annotation<number>({
    reducer: (existing, update) => Math.max(existing, update),
    default: () => 0,
  }),
});

const stepOne = () => ({
  logs: ["stepOne"],
  messages: [new AIMessage({ id: "m-ai", content: "Draft v1" })],
  bestScore: 9,
});

const stepTwo = () => ({
  logs: ["stepTwo"],
  messages: [
    new AIMessage({ id: "m-ai", content: "Draft v2 (edited)" }),
    new RemoveMessage({ id: "m-human" }),
  ],
  bestScore: 5,
});

const app = new StateGraph(ReducerState)
  .addNode("stepOne", stepOne)
  .addNode("stepTwo", stepTwo)
  .addEdge(START, "stepOne")
  .addEdge("stepOne", "stepTwo")
  .addEdge("stepTwo", END)
  .compile();

const result = await app.invoke({
  logs: ["init"],
  messages: [new HumanMessage({ id: "m-human", content: "Write a draft" })],
  bestScore: 3,
});

console.log("logs:", result.logs);
console.log("bestScore:", result.bestScore);
console.log(
  "messages:",
  result.messages.map((m) => [m.id, m.content])
);
```

**Observed Output (TypeScript, scratch-verified):**
```text
logs: [ 'init', 'stepOne', 'stepTwo' ]
bestScore: 9
messages: [ [ 'm-ai', 'Draft v2 (edited)' ] ]
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Syntax** | `Annotated[T, reducer_fn]` | `Annotation<T>({ reducer, default })` | TS requires explicit `default: () => ...` when defining a reducer |
| **Built-in Message Reducer** | `add_messages` (or `MessagesState`) | `messagesStateReducer` (or `MessagesAnnotation`) | Full parity: both support ID-based upsert and `RemoveMessage` |
| **List Append** | `Annotated[list[str], operator.add]` | `reducer: (x, y) => x.concat(y)` | Returning a non-list item raises `TypeError` in both |
| **Commutativity** | Reducers apply in node registration/superstep order | Reducers apply in node registration/superstep order | For parallel nodes, prefer order-independent reducers (sets, maps, max) |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Keep domain aggregation logic (such as deduplicating retrieved documents by `doc_id` or merging evaluation scores) inside pure, unit-testable reducer functions rather than inside LLM-calling nodes.
- **Caching & State Growth:** Unbounded append reducers (`operator.add`, `add_messages`) grow checkpoint size on every turn. Pair `add_messages` with `RemoveMessage` trimming or store full transcripts in Redis/Postgres while keeping only a sliding window in graph state.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Returning a single string instead of `["item"]` to a list-append reducer | Both | `operator.add` concatenates characters or throws `TypeError` | Always return a list `["item"]` for list-append channels |
| Mutating `existing` in-place inside a custom reducer (`existing.append(...)`) | Both | Subtle aliasing bugs across checkpoints and time-travel | Keep reducers pure: return a new list/object (`existing + update` / `existing.concat(update)`) |
| Omitting `default: () => []` in TS `Annotation<T>({ reducer })` | TypeScript | Initial `existing` is `undefined`, causing `.concat` to throw | Always pair `reducer` with `default` in `Annotation<T>({ ... })` |
| Letting `messages` grow unbounded across 100+ turns | Both | Checkpointer payload bloats and hits model context limits | Trim old messages using `RemoveMessage(id=...)` or `REMOVE_ALL_MESSAGES` |

---

## 8. When to Use (and When NOT to Use)
- **Use `add_messages` / `messagesStateReducer` When:** Building conversational agents, tool-calling loops, or any graph where messages may be edited or deleted by ID.
- **Use Custom Reducers When:** Parallel nodes emit partial updates (metrics, tags, deduplicated docs) that must be merged deterministically.
- **Use Default Overwrite (No Reducer) When:** A field represents the current scalar status, latest draft, or single-writer output.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] How does `add_messages` differ from `operator.add` on a list of messages?</summary>

- **Concise Answer:** `operator.add` blindly appends every item, whereas `add_messages` (`messagesStateReducer` in TS) tracks message `id`s—overwriting an existing message with the same `id`, deleting messages via `RemoveMessage(id=...)`, and normalizing dict/tuple inputs into `BaseMessage` objects.
- **Go Deeper:** This makes it trivial to implement human-in-the-loop message editing or sliding-window context trimming without rewriting the whole list manually.
- **Common Trap:** Using `operator.add` on `messages` and then wondering why `RemoveMessage` is appended as a literal message instead of deleting anything.
</details>

<details>
<summary>2. [Intermediate] What happens when two parallel nodes in the same superstep update a field WITHOUT a reducer?</summary>

- **Concise Answer:** LangGraph raises `InvalidUpdateError` because a Last-Write-Wins channel cannot accept multiple concurrent writes in the same superstep.
- **Go Deeper:** Adding a reducer (or `BinaryOperatorAggregate` channel) tells Pregel how to fold multiple concurrent writes into a single deterministic value before the next superstep begins.
- **Common Trap:** Testing only sequential paths and hitting `InvalidUpdateError` in production when a fan-out branch runs in parallel.
</details>

<details>
<summary>3. [Advanced] Why must custom reducers be pure functions?</summary>

- **Concise Answer:** LangGraph checkpoints state between supersteps and replays/branches state during time-travel and `interrupt()`/`resume`; mutating `existing` in-place corrupts earlier in-memory snapshots and breaks deterministic replay.
- **Go Deeper:** Always return a new collection or copy (e.g., `{**existing, **update}` or `existing.concat(update)`) and avoid side effects or random/clock calls inside reducers.
- **Common Trap:** Writing `existing.extend(update); return existing` in Python, which mutates the prior state object in memory.
</details>

---

## 10. Further Reading
- [LangGraph Python Docs](https://langchain-ai.github.io/langgraph/)
- [LangGraph JS/TS Docs](https://langchain-ai.github.io/langgraphjs/)
- [LangChain & LangGraph Documentation](https://docs.langchain.com/)

---

**Navigation:** [Prev: State Schemas](./01-state-schemas.md) | [Module Index](./README.md) | [Next: Nodes and Edges](./03-nodes-and-edges.md)
