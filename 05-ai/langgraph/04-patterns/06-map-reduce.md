# Map-Reduce with `Send` and Deferred Fan-In (Dual-Language Framework Note)

> Dynamic fan-out using `Send(node, payload)` to spawn parallel worker branches over runtime-sized lists, paired with state reducers and `defer=True` / `{ defer: true }` to wait for all branches before reducing.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangGraph (`langgraph 1.3.3` / `@langchain/langgraph 1.8.0`) |
| **Level** | Intermediate |
| **Prerequisites** | [`../00-setup/02-setup-python.md`](../00-setup/02-setup-python.md), [`../00-setup/03-setup-typescript.md`](../00-setup/03-setup-typescript.md), [`../01-core/03-reducers-and-state-updates.md`](../01-core/03-reducers-and-state-updates.md) |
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
- **What It Is:** A conditional edge returns a list of `Send(target_node, worker_payload)` objects—one per item in a dynamic list. Each worker runs in parallel with its own private input payload and writes its result into a shared reducer field (e.g., `operator.add` / `concat`). A downstream reduce node marked `defer=True` (`{ defer: true }` in TS) waits until every parallel branch completes before running once.
- **Why It Exists:** Static graph edges cannot express fan-out when the number of items (documents, search queries, sub-tasks) is only known at runtime.
- **Setup Reference:** Provider interfaces, fake/mock models, and env setup live once in [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

---

## 2. Architecture & Flow

```mermaid
flowchart LR
    S(["START"]) -->|"fan_out_docs returns [Send(...), ...]"| W1["summarize_doc (Doc 0)"]
    S --> W2["summarize_doc (Doc 1)"]
    S --> W3["summarize_doc (Doc 2)"]
    W1 -->|"reducer: append"| R["reduce_summaries (defer=True)"]
    W2 -->|"reducer: append"| R
    W3 -->|"reducer: append"| R
    R --> E(["END"])
```

---

## 3. Python Implementation
> **Setup:** Uses packages installed in [`../00-setup/02-setup-python.md`](../00-setup/02-setup-python.md).

```python
import operator
from typing import Annotated, TypedDict
from langgraph.graph import StateGraph, START, END
from langgraph.types import Send


class OverallState(TypedDict):
    documents: list[str]
    summaries: Annotated[list[str], operator.add]
    final_report: str


class WorkerInput(TypedDict):
    doc: str
    index: int


def fan_out_docs(state: OverallState) -> list[Send]:
    return [
        Send("summarize_doc", {"doc": doc, "index": idx})
        for idx, doc in enumerate(state["documents"])
    ]


def summarize_doc(state: WorkerInput) -> dict:
    # Deterministic stub summarization
    words = state["doc"].split()
    snippet = " ".join(words[:4])
    return {"summaries": [f"[Doc {state['index']}] {snippet}... ({len(words)} words)"]}


def reduce_summaries(state: OverallState) -> dict:
    joined = " | ".join(sorted(state["summaries"]))
    return {"final_report": f"Compiled {len(state['summaries'])} docs: {joined}"}


builder = StateGraph(OverallState)
builder.add_node("summarize_doc", summarize_doc)
# defer=True ensures reduce_summaries runs once after all Send branches finish
builder.add_node("reduce_summaries", reduce_summaries, defer=True)

builder.add_conditional_edges(START, fan_out_docs, ["summarize_doc"])
builder.add_edge("summarize_doc", "reduce_summaries")
builder.add_edge("reduce_summaries", END)

graph = builder.compile()
result = graph.invoke({
    "documents": [
        "LangGraph supports dynamic fan-out using Send payloads.",
        "Reducers merge parallel worker outputs safely into state.",
        "Deferred nodes wait until all parallel branches complete.",
    ],
    "summaries": [],
    "final_report": "",
})
print("Summaries count:", len(result["summaries"]))
print("Final Report:", result["final_report"])
```

**Observed Output (Python, scratch-verified):**
```text
Summaries count: 3
Final Report: Compiled 3 docs: [Doc 0] LangGraph supports dynamic fan-out... (7 words) | [Doc 1] Reducers merge parallel worker... (8 words) | [Doc 2] Deferred nodes wait until... (8 words)
```

---

## 4. TypeScript Implementation
> **Setup:** Uses packages installed in [`../00-setup/03-setup-typescript.md`](../00-setup/03-setup-typescript.md).

```typescript
import { Annotation, StateGraph, START, END, Send } from "@langchain/langgraph";

const OverallState = Annotation.Root({
  documents: Annotation<string[]>(),
  summaries: Annotation<string[]>({
    reducer: (prev, next) => prev.concat(next),
    default: () => [],
  }),
  finalReport: Annotation<string>(),
});

interface WorkerInput {
  doc: string;
  index: number;
}

const fanOutDocs = (state: typeof OverallState.State) => {
  return state.documents.map(
    (doc, index) => new Send("summarizeDoc", { doc, index }),
  );
};

const summarizeDoc = async (state: WorkerInput) => {
  const words = state.doc.split(/\s+/);
  const snippet = words.slice(0, 4).join(" ");
  return {
    summaries: [`[Doc ${state.index}] ${snippet}... (${words.length} words)`],
  };
};

const reduceSummaries = async (state: typeof OverallState.State) => {
  const joined = [...state.summaries].sort().join(" | ");
  return {
    finalReport: `Compiled ${state.summaries.length} docs: ${joined}`,
  };
};

const graph = new StateGraph(OverallState)
  .addNode("summarizeDoc", summarizeDoc)
  .addNode("reduceSummaries", reduceSummaries, { defer: true })
  .addConditionalEdges(START, fanOutDocs, ["summarizeDoc"])
  .addEdge("summarizeDoc", "reduceSummaries")
  .addEdge("reduceSummaries", END)
  .compile();

const result = await graph.invoke({
  documents: [
    "LangGraph supports dynamic fan-out using Send payloads.",
    "Reducers merge parallel worker outputs safely into state.",
    "Deferred nodes wait until all parallel branches complete.",
  ],
  summaries: [],
  finalReport: "",
});

console.log("Summaries count:", result.summaries.length);
console.log("Final Report:", result.finalReport);
```

**Observed Output (TypeScript, scratch-verified):**
```text
Summaries count: 3
Final Report: Compiled 3 docs: [Doc 0] LangGraph supports dynamic fan-out... (7 words) | [Doc 1] Reducers merge parallel worker... (8 words) | [Doc 2] Deferred nodes wait until... (8 words)
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **`Send` Construction** | `Send("node", payload)` | `new Send("node", payload)` | `new` keyword required in TS. |
| **List Reducer** | `Annotated[list[str], operator.add]` | `Annotation<string[]>({ reducer: (a, b) => a.concat(b), default: () => [] })` | Without a reducer, parallel workers overwrite each other and throw `InvalidUpdateError`. |
| **Deferred Fan-In** | `add_node("reduce", fn, defer=True)` | `addNode("reduce", fn, { defer: true })` | Ensures the reducer runs once after all upstream parallel tasks finish. |
| **Feature Parity** | Full | Full | Identical Pregel superstep barrier behavior. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Inject a `ChatProvider` (`Protocol` / `interface`) into the worker node so each map branch can run against a fake stub in unit tests or a real model (`MODEL_NAME` env var) in production.
- **Caching & Queues:** Attach `CachePolicy` to the map worker node keyed by document hash so unchanged documents are skipped on re-runs. For very large batches (1,000+ items), dispatch workers via a Redis queue rather than spawning thousands of in-process `Send` branches in a single superstep.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Missing reducer on shared output key | Both | `InvalidUpdateError` when two `Send` workers write to the same key | Use `Annotated[list[...], operator.add]` (Py) or `reducer` (TS). |
| Empty `documents` list in `fan_out_docs` | Both | Conditional edge returns `[]` and graph ends or skips reduce unexpectedly | Guard for empty input and route to `reduce_summaries` or `END` explicitly. |
| Assuming worker completion order | Both | Non-deterministic order in `summaries` | Include `index` in worker output and sort in `reduce_summaries`. |
| Omitting `defer=True` on multi-hop branches | Both | Reduce node triggers prematurely when one branch finishes earlier than a deeper branch | Set `defer=True` / `{ defer: true }` on the fan-in node. |

---

## 8. When to Use (and When NOT to Use)
- **Use When:** You need to process a runtime-variable list of items (documents, search sub-queries, multi-file diffs) in parallel and merge their results before continuing.
- **Avoid / Simplify When:** The fan-out branches are fixed and known at compile time (use static parallel edges instead), or items have strict sequential dependencies.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why does <code>Send</code> require a reducer on the target state field?</summary>

- **Concise Answer:** Because all `Send` workers execute in the same superstep and write back to the parent state concurrently; without a reducer, LangGraph raises an update conflict (`InvalidUpdateError`).
- **Go Deeper:** A reducer like `operator.add` or `prev.concat(next)` defines a deterministic merge rule for concurrent updates.
- **Common Trap:** Trying to mutate a shared list in-place inside workers instead of returning `{"summaries": [item]}`.
</details>

<details>
<summary>2. [Intermediate] What does <code>defer=True</code> / <code>{ defer: true }</code> do on a fan-in node?</summary>

- **Concise Answer:** It postpones execution of the fan-in node until all pending upstream parallel branches (including multi-step sub-branches) have completed.
- **Go Deeper:** Without `defer=True`, if Branch A takes 1 step and Branch B takes 3 steps, the reduce node could execute prematurely after Branch A finishes.
- **Common Trap:** Assuming all parallel branches always have identical depth.
</details>

<details>
<summary>3. [Advanced] How does <code>Send</code> interact with `max_concurrency` and rate limits?</summary>

- **Concise Answer:** `Send` launches all items in the same superstep up to `config={"max_concurrency": N}` / `{ maxConcurrency: N }`.
- **Go Deeper:** Setting `max_concurrency` prevents hitting LLM provider RPM/TPM limits when fanning out over dozens of items.
- **Common Trap:** Fanning out 500 `Send` tasks without `max_concurrency`, causing immediate `429 Too Many Requests` failures.
</details>

---

## 10. Further Reading
- [LangGraph Python Docs](https://langchain-ai.github.io/langgraph/)
- [LangGraph JS/TS Docs](https://langchain-ai.github.io/langgraphjs/)
- [LangChain / LangGraph Docs](https://docs.langchain.com/)

---

**Navigation:** [Prev: Evaluator-Optimizer](./05-evaluator-optimizer.md) | [Module Index](./README.md) | [Next: Router & Guardrail Nodes](./07-router-and-guardrail-nodes.md)
