# Command and Send (Dual-Language Framework Note)

> Combine state updates with dynamic routing using `Command(update=..., goto=...)` and implement dynamic map-reduce fan-out over variable-length lists using `Send(node, payload)` in Python and TypeScript.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangGraph |
| **Level** | Intermediate |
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
- **What It Is:**
  - **`Command(update=..., goto=...)` (`new Command({ update, goto })` in TS):** Returned directly from a node to **atomically update state AND specify the next node(s)**—eliminating separate conditional-edge routing functions. It also supports `graph=Command.PARENT` for parent-subgraph handoffs and `resume=...` for `interrupt()` resumption.
  - **`Send(node, payload)` (`new Send(node, payload)` in TS):** Returned from a conditional edge (or inside `Command(goto=[Send(...), ...])`) to **dynamically spawn N parallel invocations** of a target node, each with its own custom payload, whose outputs merge back into the main graph via reducers (Map-Reduce).
- **Why It Exists:** Static `add_edge` / `add_conditional_edges` cannot express "fan out to *k* workers where *k* is only known at runtime" (`Send`), and splitting "update state" from "route next" across a node + edge function creates redundant boilerplate (`Command`).
- **Setup Reference:** Provider interfaces, fake/mock models, and env setup live once in [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

---

## 2. Architecture & Flow

```mermaid
flowchart TD
    subgraph Cmd["Part A: Command(update, goto)"]
        G["gatekeeper"] -->|"Command(update, goto='process')"| P["process"]
        G -->|"Command(update, goto=END)"| E1(("END"))
    end

    subgraph Snd["Part B: Send(node, payload) Map-Reduce"]
        S2(("START")) -->|"fan_out returns [Send('worker', t1), Send('worker', t2), Send('worker', t3)]"| W1["worker (t1)"]
        S2 --> W2["worker (t2)"]
        S2 --> W3["worker (t3)"]
        W1 -->|"summaries reducer"| R["reduce"]
        W2 -->|"summaries reducer"| R
        W3 -->|"summaries reducer"| R
        R --> E2(("END"))
    end
```

---

## 3. Python Implementation
> **Setup:** Uses deterministic node logic for both `Command` and `Send`; see [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

```python
import operator
from typing import Annotated, Literal, TypedDict
from langgraph.graph import StateGraph, START, END
from langgraph.types import Command, Send


# Part A: Command(update=..., goto=...)
class GateState(TypedDict):
    query: str
    status: str


def gatekeeper(state: GateState) -> Command[Literal["process", END]]:
    if not state["query"].strip():
        return Command(update={"status": "rejected_empty"}, goto=END)
    return Command(update={"status": "accepted"}, goto="process")


def process(state: GateState) -> dict:
    return {"status": f"processed:{state['query']}"}


cmd_app = (
    StateGraph(GateState)
    .add_node("gatekeeper", gatekeeper)
    .add_node("process", process)
    .add_edge(START, "gatekeeper")
    .add_edge("process", END)
    .compile()
)


# Part B: Send(node, payload) dynamic map-reduce fan-out
class MapReduceState(TypedDict):
    topics: list[str]
    summaries: Annotated[list[str], operator.add]
    report: str


class WorkerPayload(TypedDict):
    topic: str


def fan_out(state: MapReduceState) -> list[Send]:
    return [Send("worker", {"topic": t}) for t in state["topics"]]


def worker(state: WorkerPayload) -> dict:
    return {"summaries": [f"[{state['topic'].upper()}]"]}


def reduce_summaries(state: MapReduceState) -> dict:
    return {"report": " | ".join(state["summaries"])}


send_app = (
    StateGraph(MapReduceState)
    .add_node("worker", worker)
    .add_node("reduce", reduce_summaries)
    .add_conditional_edges(START, fan_out, ["worker"])
    .add_edge("worker", "reduce")
    .add_edge("reduce", END)
    .compile()
)

if __name__ == "__main__":
    print("Command (empty):", cmd_app.invoke({"query": "  ", "status": ""}))
    print("Command (valid):", cmd_app.invoke({"query": "graphs", "status": ""}))
    print(
        "Send map-reduce:",
        send_app.invoke({"topics": ["graphs", "reducers", "routing"], "summaries": []}),
    )
```

**Observed Output (Python, scratch-verified):**
```text
Command (empty): {'query': '  ', 'status': 'rejected_empty'}
Command (valid): {'query': 'graphs', 'status': 'processed:graphs'}
Send map-reduce: {'topics': ['graphs', 'reducers', 'routing'], 'summaries': ['[GRAPHS]', '[REDUCERS]', '[ROUTING]'], 'report': '[GRAPHS] | [REDUCERS] | [ROUTING]'}
```

---

## 4. TypeScript Implementation
> **Setup:** Uses deterministic node logic for both `Command` and `Send`; see [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

```typescript
import {
  Annotation,
  StateGraph,
  START,
  END,
  Command,
  Send,
} from "@langchain/langgraph";

// Part A: new Command({ update, goto })
const GateState = Annotation.Root({
  query: Annotation<string>(),
  status: Annotation<string>(),
});

const gatekeeper = (state: typeof GateState.State) => {
  if (!state.query.trim()) {
    return new Command({ update: { status: "rejected_empty" }, goto: END });
  }
  return new Command({ update: { status: "accepted" }, goto: "process" });
};

const processNode = (state: typeof GateState.State) => ({
  status: `processed:${state.query}`,
});

const cmdApp = new StateGraph(GateState)
  .addNode("gatekeeper", gatekeeper, { ends: ["process", END] })
  .addNode("process", processNode)
  .addEdge(START, "gatekeeper")
  .addEdge("process", END)
  .compile();

// Part B: new Send(node, payload) dynamic map-reduce fan-out
const MapReduceState = Annotation.Root({
  topics: Annotation<string[]>(),
  summaries: Annotation<string[]>({
    reducer: (x, y) => x.concat(y),
    default: () => [],
  }),
  report: Annotation<string>(),
});

const fanOut = (state: typeof MapReduceState.State) =>
  state.topics.map((topic) => new Send("worker", { topic }));

const worker = (state: { topic: string }) => ({
  summaries: [`[${state.topic.toUpperCase()}]`],
});

const reduceSummaries = (state: typeof MapReduceState.State) => ({
  report: state.summaries.join(" | "),
});

const sendApp = new StateGraph(MapReduceState)
  .addNode("worker", worker)
  .addNode("reduce", reduceSummaries)
  .addConditionalEdges(START, fanOut, ["worker"])
  .addEdge("worker", "reduce")
  .addEdge("reduce", END)
  .compile();

console.log("Command (empty):", await cmdApp.invoke({ query: "  ", status: "" }));
console.log("Command (valid):", await cmdApp.invoke({ query: "graphs", status: "" }));
console.log(
  "Send map-reduce:",
  await sendApp.invoke({ topics: ["graphs", "reducers", "routing"], summaries: [] })
);
```

**Observed Output (TypeScript, scratch-verified):**
```text
Command (empty): { query: '  ', status: 'rejected_empty' }
Command (valid): { query: 'graphs', status: 'processed:graphs' }
Send map-reduce: {
  topics: [ 'graphs', 'reducers', 'routing' ],
  summaries: [ '[GRAPHS]', '[REDUCERS]', '[ROUTING]' ],
  report: '[GRAPHS] | [REDUCERS] | [ROUTING]'
}
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Imports** | `from langgraph.types import Command, Send` | `import { Command, Send } from "@langchain/langgraph"` | Full parity |
| **Static Graph Metadata (`ends`)** | `def node(state) -> Command[Literal["a", END]]:` | `.addNode("node", fn, { ends: ["a", END] })` | TS uses `{ ends: [...] }` option; Python uses `Command[Literal[...]]` |
| **Instantiation** | `Command(...)` / `Send(...)` | `new Command({...})` / `new Send(...)` | Must use `new` in TypeScript |
| **Feature Parity** | Full | Full | Both support `Command(goto=[Send(...), ...])` |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Keep worker logic inside an injected `Protocol` (Python) or `interface` (TypeScript) so `worker` nodes can be tested against fake models/retrievers before scaling out to parallel `Send` calls.
- **Caching & Concurrency Control:** In map-reduce `Send` fan-outs, 50 parallel workers can hit provider rate limits simultaneously. Pair `Send` with Redis response caching (to deduplicate identical worker payloads) and `max_concurrency` / `maxConcurrency` in `RunnableConfig` to bound parallel LLM calls.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Using `Send` without a reducer on the output channel (`summaries`) | Both | `InvalidUpdateError` when 2+ workers return updates in the same superstep | Always attach an append/merge reducer (`operator.add` / `concat`) to map-reduce target fields |
| Omitting `Command[Literal[...]]` (Python) or `{ ends: [...] }` (TS) | Both | `draw_mermaid()` shows `gatekeeper` as disconnected from `process`/`END` | Always declare possible `goto` targets via type annotation or `{ ends }` |
| Mixing `add_edge("gatekeeper", "process")` with `Command(goto=END)` | Both | `process` still runs even when `gatekeeper` returned `goto=END`! | Never add a static outgoing `add_edge` from a `Command`-routing node |
| Fanning out hundreds of `Send` workers without `max_concurrency` | Both | Provider `429 RateLimitError` across all parallel branches | Set `config={"max_concurrency": 5}` (`{ maxConcurrency: 5 }` in TS) |

---

## 8. When to Use (and When NOT to Use)
- **Use `Command` When:** A node needs to update state and route in one step, hand off between multi-agent nodes, or jump to a parent subgraph (`Command.PARENT`).
- **Use `Send` When:** You have a dynamic list of items (documents, sub-queries, sections) to process in parallel and reduce back into shared state.
- **Avoid `Command` When:** Every transition from a node is fixed—prefer plain `add_edge` so the graph topology is immediately obvious.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] What problem does `Send(node, payload)` solve that `add_edge` cannot?</summary>

- **Concise Answer:** `add_edge` only supports a fixed number of branches known at compile time, whereas `Send` dynamically fans out to *N* parallel instances of a node at runtime—each receiving its own isolated `payload`—and merges their results via reducers.
- **Go Deeper:** The `WorkerPayload` does not even need to match `MapReduceState`; each `worker` invocation only sees the `payload` passed to `Send`, while its return dict is merged into the main graph's channels.
- **Common Trap:** Forgetting to give `summaries` an append reducer, which causes `InvalidUpdateError` as soon as `len(topics) >= 2`.
</details>

<details>
<summary>2. [Intermediate] What happens if you combine a static `add_edge("gatekeeper", "process")` with `Command(goto=END)`?</summary>

- **Concise Answer:** Both edges trigger: `Command` routes to `END` and the static `add_edge` *also* schedules `process` in the next superstep.
- **Go Deeper:** `Command(goto=...)` is additive to static edges, not an override. Nodes that route via `Command` should not have static outgoing `add_edge` definitions.
- **Common Trap:** Leaving a leftover `add_edge` from an earlier refactor and wondering why a rejected path still executes.
</details>

<details>
<summary>3. [Advanced] How do you prevent a dynamic `Send` fan-out from overwhelming an LLM API or exceeding `recursion_limit`?</summary>

- **Concise Answer:** Bound concurrency with `max_concurrency` / `maxConcurrency` in `RunnableConfig`, and note that all `Send` workers spawned in the same fan-out execute within a **single** superstep (so 50 parallel `Send`s only count as 1 superstep toward `recursion_limit`).
- **Go Deeper:** For very large batches (100+ items), chunk payloads or offload heavy background processing to a Redis-backed worker queue rather than holding a single HTTP request open.
- **Common Trap:** Assuming 50 `Send` workers will hit the default `recursion_limit=25`—they run in 1 parallel superstep, not 50 sequential steps.
</details>

---

## 10. Further Reading
- [LangGraph Python Docs](https://langchain-ai.github.io/langgraph/)
- [LangGraph JS/TS Docs](https://langchain-ai.github.io/langgraphjs/)
- [LangChain & LangGraph Documentation](https://docs.langchain.com/)

---

**Navigation:** [Prev: Conditional Edges and Loops](./04-conditional-edges-and-loops.md) | [Module Index](./README.md) | [Next: Recursion Limits and Termination](./06-recursion-limits-and-termination.md)
