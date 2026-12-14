# Nodes and Edges (Dual-Language Framework Note)

> Wire `START`, `END`, `add_node`, and `add_edge` in Python and TypeScript, and understand LangGraph's Pregel superstep execution model for parallel fan-out and barrier synchronization.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangGraph |
| **Level** | Beginner |
| **Prerequisites** | [`../00-setup/README.md`](../00-setup/README.md) |
| **Time to Read** | 15–20 minutes |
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
- **What It Is:**
  - **Nodes** (`add_node` / `addNode`) are pure or async functions that accept the current state and return a partial state update dict/object.
  - **Edges** (`add_edge` / `addEdge`) connect `START`, node names, and `END` to define fixed control-flow transitions.
  - **Supersteps (Pregel Model):** LangGraph executes graphs in discrete **supersteps**. All nodes active in the current superstep run in parallel against the same state snapshot; their updates are applied via channel reducers at the superstep barrier before the next superstep's downstream nodes see the updated state.
- **Why It Exists:** Parallel fan-out (`START -> fetch_docs`, `START -> fetch_profile`) and fan-in (`fetch_docs -> synthesize`, `fetch_profile -> synthesize`) happen automatically with deterministic state merging and automatic checkpointing at every superstep boundary.
- **Setup Reference:** Provider interfaces, fake/mock models, and env setup live once in [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

---

## 2. Architecture & Flow

```mermaid
flowchart TD
    S(("START")) -->|"Superstep 1"| A["fetch_docs"]
    S -->|"Superstep 1"| B["fetch_profile"]
    A -->|"Superstep 2 (join)"| C["synthesize"]
    B -->|"Superstep 2 (join)"| C
    C --> E(("END"))
```

---

## 3. Python Implementation
> **Setup:** Uses deterministic node functions and `stream_mode="updates"`; see [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

```python
import operator
from typing import Annotated, TypedDict
from langgraph.graph import StateGraph, START, END


class SuperstepState(TypedDict):
    query: str
    sources: Annotated[list[str], operator.add]
    summary: str


def fetch_docs(state: SuperstepState) -> dict:
    return {"sources": [f"docs({state['query']})"]}


def fetch_profile(state: SuperstepState) -> dict:
    return {"sources": ["profile(tier=pro)"]}


def synthesize(state: SuperstepState) -> dict:
    return {"summary": " + ".join(state["sources"])}


app = (
    StateGraph(SuperstepState)
    .add_node("fetch_docs", fetch_docs)
    .add_node("fetch_profile", fetch_profile)
    .add_node("synthesize", synthesize)
    .add_edge(START, "fetch_docs")
    .add_edge(START, "fetch_profile")
    .add_edge("fetch_docs", "synthesize")
    .add_edge("fetch_profile", "synthesize")
    .add_edge("synthesize", END)
    .compile()
)

if __name__ == "__main__":
    for idx, update in enumerate(
        app.stream({"query": "pregel", "sources": []}, stream_mode="updates"), start=1
    ):
        print(f"Update {idx}: {update}")
```

**Observed Output (Python, scratch-verified):**
```text
Update 1: {'fetch_docs': {'sources': ['docs(pregel)']}}
Update 2: {'fetch_profile': {'sources': ['profile(tier=pro)']}}
Update 3: {'synthesize': {'summary': 'docs(pregel) + profile(tier=pro)'}}
```

---

## 4. TypeScript Implementation
> **Setup:** Uses deterministic node functions and `{ streamMode: "updates" }`; see [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

```typescript
import { Annotation, StateGraph, START, END } from "@langchain/langgraph";

const SuperstepState = Annotation.Root({
  query: Annotation<string>(),
  sources: Annotation<string[]>({
    reducer: (x, y) => x.concat(y),
    default: () => [],
  }),
  summary: Annotation<string>(),
});

const fetchDocs = (state: typeof SuperstepState.State) => ({
  sources: [`docs(${state.query})`],
});

const fetchProfile = () => ({
  sources: ["profile(tier=pro)"],
});

const synthesize = (state: typeof SuperstepState.State) => ({
  summary: state.sources.join(" + "),
});

const app = new StateGraph(SuperstepState)
  .addNode("fetchDocs", fetchDocs)
  .addNode("fetchProfile", fetchProfile)
  .addNode("synthesize", synthesize)
  .addEdge(START, "fetchDocs")
  .addEdge(START, "fetchProfile")
  .addEdge("fetchDocs", "synthesize")
  .addEdge("fetchProfile", "synthesize")
  .addEdge("synthesize", END)
  .compile();

let idx = 1;
for await (const update of await app.stream(
  { query: "pregel", sources: [] },
  { streamMode: "updates" }
)) {
  console.log(`Update ${idx++}:`, update);
}
```

**Observed Output (TypeScript, scratch-verified):**
```text
Update 1: { fetchDocs: { sources: [ 'docs(pregel)' ] } }
Update 2: { fetchProfile: { sources: [ 'profile(tier=pro)' ] } }
Update 3: { synthesize: { summary: 'docs(pregel) + profile(tier=pro)' } }
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Graph Construction** | `.add_node(name, fn)` / `.add_edge(a, b)` | `.addNode(name, fn)` / `.addEdge(a, b)` | TS builder is fluent and returns narrowed type for node names |
| **Entry/Exit Sentinels** | `START`, `END` from `langgraph.graph` | `START`, `END` from `@langchain/langgraph` | Full parity |
| **Streaming Updates** | `app.stream(input, stream_mode="updates")` | `await app.stream(input, { streamMode: "updates" })` | TS `.stream()` returns a Promise of an `AsyncIterable` |
| **Sync vs Async Nodes** | Supports both `def` and `async def` | Supports sync functions and `async` functions | Use `async` / `astream` in production servers for non-blocking I/O |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Nodes should be thin orchestrators that call injected `Protocol` (Python) or `interface` (TypeScript) adapters for LLMs, retrievers, and APIs, returning plain serializable state updates.
- **Superstep Caching & Side Effects:** Because LangGraph checkpoints at every superstep boundary, if `fetch_profile` fails after `fetch_docs` succeeds, resuming with a checkpointer only retries the failed superstep. For expensive node computations, attach `CachePolicy` / Redis caching; for async side effects (trace export, evals), push jobs to a Redis queue.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Returning the entire `state` dict from a node (`return state`) | Both | Triggers unnecessary reducer runs (e.g., duplicating `sources`!) | Return **only** the keys this node changed: `return {"summary": ...}` |
| Assuming `fetch_docs` can read updates written by `fetch_profile` in the same superstep | Both | `fetch_docs` sees old state because both run against the pre-superstep snapshot | Place dependent nodes in subsequent supersteps (`add_edge("fetch_profile", "fetch_docs")`) |
| Registering a node with `add_node` but never connecting it to `START` or another node | Both | Node is unreachable and never executes | Verify topology with `app.get_graph().draw_mermaid()` |
| Forgetting `await` before `app.stream(...)` in TypeScript | TypeScript | `TypeError: app.stream(...) is not async iterable` | Always `await app.stream(...)` before `for await...of` |

---

## 8. When to Use (and When NOT to Use)
- **Use `add_edge` Fan-Out/Fan-In When:** You have fixed parallel branches (e.g., retrieve from vector DB + SQL + user profile concurrently) that merge into a synthesis step.
- **Avoid Static `add_edge` When:** The next node depends on runtime state (use `add_conditional_edges` or `Command`) or the number of parallel branches is dynamic (use `Send`).

---

## 9. Interview Questions

<details>
<summary>1. [Basic] What does a LangGraph node return, and why shouldn't it return the full state?</summary>

- **Concise Answer:** A node returns a partial state update containing only the keys it modified. Returning the full state causes list/message reducers (like `operator.add` or `add_messages`) to re-process unchanged values and can cause `InvalidUpdateError` on parallel branches.
- **Go Deeper:** Partial updates also keep checkpoint diffs and `stream_mode="updates"` payloads minimal and readable.
- **Common Trap:** Writing `state["summary"] = "..."; return state` out of habit from non-graph pipelines.
</details>

<details>
<summary>2. [Intermediate] How does LangGraph's Pregel superstep model handle parallel nodes?</summary>

- **Concise Answer:** All nodes triggered in the same superstep execute concurrently against the exact same immutable state snapshot from the end of the previous superstep; their updates are buffered and applied via reducers at the superstep barrier.
- **Go Deeper:** If any node in a superstep throws an exception, the superstep fails atomically—the partial updates from sibling nodes in that superstep are not committed to the next checkpoint.
- **Common Trap:** Expecting two parallel nodes in Superstep 1 to see each other's writes before Superstep 2.
</details>

<details>
<summary>3. [Advanced] What happens if two parallel paths reach a join node (`synthesize`) at different depths (e.g., 1 hop vs 2 hops)?</summary>

- **Concise Answer:** With standard `add_edge`, `synthesize` is triggered as soon as any incoming edge fires, which can cause it to run twice (once after hop 1, once after hop 2). To wait for all upstream paths, use a **deferred node** (`defer=True`).
- **Go Deeper:** Equal-depth fan-out/fan-in (both 1 hop, as in this note) joins in a single superstep automatically; asymmetric depths require `defer=True` (covered in `07-node-caching-and-deferred-nodes.md`).
- **Common Trap:** Building an asymmetric diamond graph and wondering why the join node executes twice.
</details>

---

## 10. Further Reading
- [LangGraph Python Docs](https://langchain-ai.github.io/langgraph/)
- [LangGraph JS/TS Docs](https://langchain-ai.github.io/langgraphjs/)
- [LangChain & LangGraph Documentation](https://docs.langchain.com/)

---

**Navigation:** [Prev: Reducers in Depth](./02-reducers-in-depth.md) | [Module Index](./README.md) | [Next: Conditional Edges and Loops](./04-conditional-edges-and-loops.md)
