# Streaming, Interrupts & Pattern Chooser (Dual-Language Framework Note)

> Quick-reference tables and runnable dual-language examples for LangGraph streaming modes (`values`, `updates`, `messages`, `custom`, `debug`), `interrupt()` / `Command` replay rules, and multi-agent architecture selection.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangGraph (`langgraph 1.3.3` / `@langchain/langgraph ^1.8.0`) |
| **Level** | Intermediate |
| **Prerequisites** | [API Cheatsheet](./00-langgraph-api-cheatsheet.md), [Provider Interface](../00-setup/04-provider-interface-and-fake-model.md) |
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
- **What It Is:** Three decision tables you reach for daily when building production LangGraph apps:
  1. **Streaming Modes:** What payload each `stream_mode` / `streamMode` emits over SSE/WebSockets.
  2. **`interrupt()` / `Command` Replay Rules:** How durable pauses, node re-execution, and `Command` routing behave.
  3. **Multi-Agent Pattern Chooser:** Which graph topology fits a given latency, autonomy, and determinism budget.
- **Setup Reference:** Package installation, `.env` loading, and `FakeChatProvider` / `MODEL_NAME` setup live once in [`../00-setup/02-setup-python.md`](../00-setup/02-setup-python.md), [`../00-setup/03-setup-typescript.md`](../00-setup/03-setup-typescript.md), and [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

### Streaming Modes Reference

| Mode | Emitted Payload | Best Used For | Python / TS Notes |
| :--- | :--- | :--- | :--- |
| `values` | Full state snapshot after each superstep | UI state sync, debugging full state transitions | Pass `stream_mode="values"` / `streamMode: "values"` |
| `updates` | `{ nodeName: stateDelta }` + `__interrupt__` events | Lightweight progress bars, audit logs, HITL detection | Default choice for APIs; smallest diff payload |
| `messages` | `(AIMessageChunk, metadata)` tuples from LLM calls | Token-by-token chat streaming | Filter by `metadata["langgraph_node"]` / `metadata.langgraph_node` |
| `custom` | Arbitrary JSON payloads emitted inside a node | Tool progress, retrieval status, custom telemetry | Py: `get_stream_writer()(data)`; TS: `config.writer?.(data)` |
| `debug` | Detailed task start/result + checkpoint metadata | Local troubleshooting and trace inspection | Verbose; avoid sending raw `debug` frames to end users |

> **Tip:** Pass a list (`stream_mode=["updates", "custom"]` / `streamMode: ["updates", "custom"]`) to receive `(mode, chunk)` tuples in a single pass.

### `interrupt()` & `Command` Replay Rules

| Scenario | Behavior on Pause / Resume | Required Rule / Guardrail |
| :--- | :--- | :--- |
| **Single `interrupt(val)`** | Checkpointer saves state; graph returns `__interrupt__`. Resuming with `Command(resume=ans)` **re-executes the interrupted node from its start**, and `interrupt(val)` returns `ans`. | Never place non-idempotent side effects (DB writes, emails, charges) before `interrupt()` unless wrapped in `@task` / `task`. |
| **Multiple `interrupt()`s in one node** | Matched **by positional index** within that node's execution on each replay. | Never conditionally skip or reorder `interrupt()` calls inside the same node across replays. |
| **Resume + State Patch** | `Command(resume=ans, update={"reviewer": "alice"})` (Py) / `new Command({ resume: ans, update: ... })` (TS) | Applies `update` via reducers and resumes the interrupted node. |
| **Dynamic Routing (`goto`)** | `Command(update=..., goto="next_node")` jumps directly without separate conditional edges. | Declare possible targets via `destinations` / `ends` if you need static graph visualization. |
| **Subgraph -> Parent Jump** | `Command(update=..., goto="parent_node", graph=Command.PARENT)` (TS: `{ ..., graph: Command.PARENT }`). | Target node must exist in the parent graph; reducers run on parent state. |

### Multi-Agent Pattern Chooser

| Pattern | Topology / Mechanism | Choose When | Avoid When |
| :--- | :--- | :--- | :--- |
| **Prompt Chaining** | Linear `StateGraph` (`A -> B -> C`) | Fixed, deterministic multi-step pipeline | Steps vary dynamically per user input |
| **Router + Guardrail** | Conditional edge or `Command(goto=...)` classifier | Distinct intents need specialized prompts/tools | A single `create_agent` / `createAgent` with tools suffices |
| **Map-Reduce (`Send`)** | Dynamic `[Send("worker", x) ...]` + `defer=True` fan-in | Unknown-at-compile-time parallel batch work | Fixed 2–3 branches (use static parallel edges) |
| **Evaluator-Optimizer** | Bounded cycle (`generator -> evaluator -> generator/END`) | Output quality can be scored & iteratively refined | Latency budget allows only one LLM pass |
| **Supervisor** | Central coordinator delegates to worker subgraphs/agents | Centralized policy, budget, and final synthesis matter | Workers need low-latency direct peer handoffs |
| **Swarm / Handoff** | Peer agents return `Command(goto="peer_agent")` | Specialized agents hand off conversation ownership directly | Central audit/aggregation is required after every turn |

---

## 2. Architecture & Flow

```mermaid
sequenceDiagram
    participant Client
    participant Graph as Compiled StateGraph
    participant Node1 as step_one (custom writer)
    participant Gate as gate (interrupt)
    participant CP as Checkpointer

    Client->>Graph: stream(input, streamMode=["updates", "custom"])
    Graph->>Node1: Execute superstep 1
    Node1-->>Client: custom: { progress: "step_one_started" }
    Node1-->>Client: updates: { step_one: { step: "one" } }
    Graph->>Gate: Execute superstep 2
    Gate->>CP: Persist checkpoint at interrupt()
    Gate-->>Client: updates: { __interrupt__: [{ value: { ask: "Proceed?" } }] }
    Client->>Graph: invoke(Command(resume=true), thread_id)
    CP-->>Graph: Load checkpoint
    Graph->>Gate: Re-execute gate from start (interrupt returns true)
    Gate-->>Client: Final state { step: "approved", approved: true }
```

---

## 3. Python Implementation
> **Setup:** Uses the workspace in [`../00-setup/02-setup-python.md`](../00-setup/02-setup-python.md). State stays JSON/msgpack-serializable (`LANGGRAPH_STRICT_MSGPACK=true` in production).

```python
from typing import TypedDict
from langgraph.graph import StateGraph, START, END
from langgraph.types import Command, interrupt
from langgraph.checkpoint.memory import InMemorySaver
from langgraph.config import get_stream_writer


class S(TypedDict):
    step: str
    approved: bool


def step_one(state: S):
    writer = get_stream_writer()
    writer({"progress": "step_one_started"})
    return {"step": "one"}


def gate(state: S):
    # Re-executes from its start when resumed with Command(resume=...)
    ok = interrupt({"ask": "Proceed?"})
    return {"approved": bool(ok), "step": "approved" if ok else "rejected"}


builder = StateGraph(S)
builder.add_node("step_one", step_one)
builder.add_node("gate", gate)
builder.add_edge(START, "step_one")
builder.add_edge("step_one", "gate")
builder.add_edge("gate", END)

graph = builder.compile(checkpointer=InMemorySaver())
cfg = {"configurable": {"thread_id": "stream-py-1"}}

for mode, chunk in graph.stream(
    {"step": "init", "approved": False},
    cfg,
    stream_mode=["updates", "custom"],
):
    print(f"{mode}: {chunk}")

resumed = graph.invoke(Command(resume=True), cfg)
print("resumed:", resumed)
```

**Observed Output (Python, scratch-verified):**
```text
custom: {'progress': 'step_one_started'}
updates: {'step_one': {'step': 'one'}}
updates: {'__interrupt__': (Interrupt(value={'ask': 'Proceed?'}, id='362a42674c9673c00044764fd2375ddb', response_schema=None),)}
resumed: {'step': 'approved', 'approved': True}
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
  interrupt,
  MemorySaver,
  type LangGraphRunnableConfig,
} from "@langchain/langgraph";

const S = Annotation.Root({
  step: Annotation<string>,
  approved: Annotation<boolean>,
});

function stepOne(_state: typeof S.State, config: LangGraphRunnableConfig) {
  config.writer?.({ progress: "step_one_started" });
  return { step: "one" };
}

function gate(_state: typeof S.State) {
  // Re-executes from its start when resumed with new Command({ resume: ... })
  const ok = interrupt({ ask: "Proceed?" });
  return { approved: Boolean(ok), step: ok ? "approved" : "rejected" };
}

const graph = new StateGraph(S)
  .addNode("step_one", stepOne)
  .addNode("gate", gate)
  .addEdge(START, "step_one")
  .addEdge("step_one", "gate")
  .addEdge("gate", END)
  .compile({ checkpointer: new MemorySaver() });

const cfg = { configurable: { thread_id: "stream-ts-1" } };

for await (const [mode, chunk] of await graph.stream(
  { step: "init", approved: false },
  { ...cfg, streamMode: ["updates", "custom"] }
)) {
  console.log(`${mode}:`, chunk);
}

const resumed = await graph.invoke(new Command({ resume: true }), cfg);
console.log("resumed:", resumed);
```

**Observed Output (TypeScript, scratch-verified):**
```text
custom: { progress: 'step_one_started' }
updates: { step_one: { step: 'one' } }
updates: {
  __interrupt__: [ { id: '02f88cc221f7cc7744c8258f48db181f', value: [Object] } ]
}
resumed: { step: 'approved', approved: true }
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Stream Call** | `for mode, chunk in graph.stream(..., stream_mode=[...])` | `for await (const [mode, chunk] of await graph.stream(..., { streamMode: [...] }))` | TS `graph.stream(...)` returns a `Promise<AsyncIterable>` |
| **Custom Stream Writer** | `get_stream_writer()(payload)` from `langgraph.config` | `config.writer?.(payload)` via `LangGraphRunnableConfig` | TS passes writer on `config`; Python uses contextvar helper |
| **Interrupt Payload** | Tuple of `Interrupt` dataclasses | Array of `{ id, value }` objects | Same runtime semantics; different container types |
| **Feature Parity** | Full | Full | All 5 stream modes and `Command` / `interrupt` rules match |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Keep streaming transport (SSE, WebSocket, or queue consumer) decoupled from graph nodes—nodes only emit `custom` events or return state updates.
- **Caching & Queues:** For long-running background agents, run `graph.stream` inside a worker backed by Redis queues and persist checkpoints in `PostgresSaver` / `RedisSaver` with `LANGGRAPH_STRICT_MSGPACK=true`.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Reordering `interrupt()` calls inside a node | Both | Wrong resume value delivered to the wrong prompt | Keep `interrupt()` call order deterministic, or split into separate nodes |
| Forgetting `await` before `graph.stream(...)` in TS | TypeScript | `TypeError: graph.stream(...) is not async iterable` | Always write `for await (const x of await graph.stream(...))` |
| Streaming `values` for huge message histories | Both | High bandwidth and slow SSE serialization | Stream `updates` + `messages` (or `custom`) instead of full `values` |
| Using deprecated `create_react_agent` / `createReactAgent` | Both | Deprecation warnings and missing middleware hooks | Use `create_agent` / `createAgent` (`langchain`) or custom `StateGraph` |

---

## 8. When to Use (and When NOT to Use)
- **Use When:** Choosing a streaming protocol for an agent UI, designing human-in-the-loop approval gates, or selecting a multi-agent architecture.
- **Avoid / Simplify When:** Building a synchronous batch script with no UI or HITL—use `.invoke()` / `.ainvoke()` without streaming or `interrupt()`.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] When would you stream both "updates" and "custom" modes together?</summary>

- **Concise Answer:** Use `updates` to track node completion and `__interrupt__` pauses, and `custom` to emit fine-grained progress events (e.g., `"Fetching 3/10 docs"`) from inside a long-running node.
- **Go Deeper:** Combining modes in a single `stream_mode=["updates", "custom"]` call avoids running the graph twice and preserves causal ordering.
- **Common Trap:** Trying to emit progress by mutating state mid-node—state updates only emit after the node returns.
</details>

<details>
<summary>2. [Intermediate] How do you prevent duplicate side effects when resuming an interrupted node?</summary>

- **Concise Answer:** Because `Command(resume=...)` re-executes the interrupted node from its start, wrap any non-idempotent work before `interrupt()` in `@task` / `task`, or move side effects to a node *after* the interrupt gate.
- **Go Deeper:** `@task` / `task` results are recorded in the checkpointer, so on replay the cached task output is returned without re-running the side effect.
- **Common Trap:** Putting an API POST or email send directly above `interrupt()` inside a plain node.
</details>

<details>
<summary>3. [Advanced] When should you choose a Supervisor topology over Swarm/Handoff?</summary>

- **Concise Answer:** Choose Supervisor when you need centralized policy enforcement, budget/recursion control, or unified synthesis across multiple workers; choose Swarm/Handoff when specialized peer agents should own multi-turn user conversations directly via `Command(goto=...)`.
- **Go Deeper:** Supervisors add an extra coordinator hop per delegation, increasing latency, whereas Swarms reduce hops at the cost of decentralized routing logic.
- **Common Trap:** Building a Supervisor with only one worker—a single `create_agent` / `createAgent` with tools is simpler and faster.
</details>

---

## 10. Further Reading
- [LangGraph Python Docs](https://langchain-ai.github.io/langgraph/)
- [LangGraph JS/TS Docs](https://langchain-ai.github.io/langgraphjs/)
- [LangChain / LangGraph Docs](https://docs.langchain.com/)

---

**Navigation:** [Prev: LangGraph API Cheatsheet](./00-langgraph-api-cheatsheet.md) | [Module Index](./README.md) | [Next: Track Root](../README.md)
