# Visualising & Debugging Graphs (Dual-Language Framework Note)

> Inspect graph topology (including nested subgraphs) with `get_graph(xray=True).draw_mermaid()` / `getGraphAsync({ xray: true })` and trace every Pregel superstep with `stream_mode="debug"` / `streamMode: "debug"`.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangGraph |
| **Level** | Beginner |
| **Prerequisites** | [`../00-setup/02-setup-python.md`](../00-setup/02-setup-python.md), [`../00-setup/03-setup-typescript.md`](../00-setup/03-setup-typescript.md), [`./09-config-and-runtime-context.md`](./09-config-and-runtime-context.md) |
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
- **Static Topology Inspection (`draw_mermaid` + `xray=True`):** Before running a single LLM call, `graph.get_graph()` (Python) / `await graph.getGraphAsync()` (TypeScript) extracts the compiled `DrawableGraph` and renders it as a Mermaid flowchart via `.draw_mermaid()` / `.drawMermaid()`. By default, a compiled subgraph appears as a single opaque node; passing `xray=True` / `{ xray: true }` (or an integer depth) expands nested subgraphs into Mermaid `subgraph ... end` blocks.
- **Runtime Execution Tracing (`debug` Stream Mode):** Streaming with `stream_mode="debug"` (Python) or `{ streamMode: "debug" }` (TypeScript) emits structured Pregel lifecycle events for every superstep:
  - `type: "task"` — node scheduled to run, with `step`, `payload.name`, `payload.input`, and `payload.triggers`.
  - `type: "task_result"` — node finished, with `step`, `payload.name`, `payload.result`, and `payload.interrupts`.
- **Setup Reference:** Environment setup and shared provider interfaces live in [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

---

## 2. Architecture & Flow

```mermaid
flowchart TD
    S(["START"]) -->|"debug: step=1 task"| P["preprocess subgraph"]
    subgraph preprocess
        C["clean"] --> T["tag"]
    end
    P -->|"debug: step=1 task_result"| F["finalize"]
    F -->|"debug: step=2 task / task_result"| E(["END"])
```

---

## 3. Python Implementation
> **Setup:** Uses `get_graph(xray=True).draw_mermaid()` and `stream_mode="debug"` in `langgraph 1.3.3`.

```python
from typing_extensions import TypedDict
from langgraph.graph import StateGraph, START, END


class SubState(TypedDict):
    text: str


sub_builder = StateGraph(SubState)
sub_builder.add_node("clean", lambda s: {"text": s["text"].strip().lower()})
sub_builder.add_node("tag", lambda s: {"text": f"[tagged] {s['text']}"})
sub_builder.add_edge(START, "clean")
sub_builder.add_edge("clean", "tag")
sub_builder.add_edge("tag", END)
subgraph = sub_builder.compile()

parent_builder = StateGraph(SubState)
parent_builder.add_node("preprocess", subgraph)
parent_builder.add_node("finalize", lambda s: {"text": s["text"] + "!"})
parent_builder.add_edge(START, "preprocess")
parent_builder.add_edge("preprocess", "finalize")
parent_builder.add_edge("finalize", END)
graph = parent_builder.compile()

print("=== Mermaid (xray=True) ===")
print(graph.get_graph(xray=True).draw_mermaid().strip())

print("=== Debug Stream ===")
for event in graph.stream({"text": "  Hello LangGraph  "}, stream_mode="debug"):
    print(f"step={event['step']} type={event['type']} node={event['payload'].get('name')}")
```

**Observed Output (Python, scratch-verified):**
```text
=== Mermaid (xray=True) ===
---
config:
  flowchart:
    curve: linear
---
graph TD;
	__start__([<p>__start__</p>]):::first
	finalize(finalize)
	__end__([<p>__end__</p>]):::last
	__start__ --> preprocess\3aclean;
	preprocess\3atag --> finalize;
	finalize --> __end__;
	subgraph preprocess
	preprocess\3aclean(clean)
	preprocess\3atag(tag)
	preprocess\3aclean --> preprocess\3atag;
	end
	classDef default fill:#f2f0ff,line-height:1.2
	classDef first fill-opacity:0
	classDef last fill:#bfb6fc
=== Debug Stream ===
step=1 type=task node=preprocess
step=1 type=task_result node=preprocess
step=2 type=task node=finalize
step=2 type=task_result node=finalize
```

---

## 4. TypeScript Implementation
> **Setup:** Uses `getGraphAsync({ xray: true }).drawMermaid()` and `streamMode: "debug"` in `@langchain/langgraph 1.8.0`.

```typescript
import { StateGraph, Annotation, START, END } from "@langchain/langgraph";

const SubState = Annotation.Root({
  text: Annotation<string>(),
});

const subgraph = new StateGraph(SubState)
  .addNode("clean", (s) => ({ text: s.text.trim().toLowerCase() }))
  .addNode("tag", (s) => ({ text: `[tagged] ${s.text}` }))
  .addEdge(START, "clean")
  .addEdge("clean", "tag")
  .addEdge("tag", END)
  .compile();

const graph = new StateGraph(SubState)
  .addNode("preprocess", subgraph)
  .addNode("finalize", (s) => ({ text: `${s.text}!` }))
  .addEdge(START, "preprocess")
  .addEdge("preprocess", "finalize")
  .addEdge("finalize", END)
  .compile();

console.log("=== Mermaid (xray: true) ===");
const drawable = await graph.getGraphAsync({ xray: true });
console.log(drawable.drawMermaid().trim());

console.log("=== Debug Stream ===");
for await (const event of await graph.stream(
  { text: "  Hello LangGraph  " },
  { streamMode: "debug" }
)) {
  const payload = event.payload as { name?: string };
  console.log(`step=${event.step} type=${event.type} node=${payload?.name}`);
}
```

**Observed Output (TypeScript, scratch-verified):**
```text
=== Mermaid (xray: true) ===
%%{init: {'flowchart': {'curve': 'linear'}}}%%
graph TD;
	__start__([<p>__start__</p>]):::first
	preprocess_clean(clean)
	preprocess_tag(tag)
	finalize(finalize)
	__end__([<p>__end__</p>]):::last
	__start__ --> preprocess_clean;
	finalize --> __end__;
	preprocess_tag --> finalize;
	subgraph preprocess
	preprocess_clean --> preprocess_tag;
	end
	classDef default fill:#f2f0ff,line-height:1.2;
	classDef first fill-opacity:0;
	classDef last fill:#bfb6fc;
=== Debug Stream ===
step=1 type=task node=preprocess
step=1 type=task_result node=preprocess
step=2 type=task node=finalize
step=2 type=task_result node=finalize
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Graph Extraction** | `graph.get_graph(xray=True)` (sync) or `await graph.aget_graph(xray=True)` | `await graph.getGraphAsync({ xray: true })` (async) | TS uses async `getGraphAsync` when subgraphs/dynamic graphs are inspected |
| **Mermaid Export** | `.draw_mermaid()` / `.draw_mermaid_png()` | `.drawMermaid()` / `.drawMermaidPng()` | Both emit standard Mermaid `graph TD` syntax |
| **Debug Stream Mode** | `stream_mode="debug"` (or `["updates", "debug"]`) | `{ streamMode: "debug" }` (or `["updates", "debug"]`) | Full parity on `task` and `task_result` events |
| **Feature Parity** | Full | Full | Identical superstep tracing and subgraph `xray` expansion |

---

## 6. Interfaces, Swappability & Caching
- **CI/CD Diagram Snapshots:** Export `draw_mermaid()` / `drawMermaid()` in unit tests or build scripts to verify graph topology changes in PR diffs without needing external rendering services.
- **Debug Stream Filtering:** In production, avoid forwarding raw `debug` stream payloads (which contain full state inputs/outputs) directly to end-user browsers—log them server-side or export to OpenTelemetry/LangSmith, and stream `updates` or `messages` to clients.
- **Subgraph Inspection:** Pass `subgraphs=True` (Python) / `subgraphs: true` (TS) alongside `stream_mode="debug"` when you also want `task` / `task_result` events from *inside* nested subgraphs.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Calling `get_graph()` without `xray=True` on nested workflows | Both | Subgraphs appear as single black-box nodes | Pass `xray=True` / `{ xray: true }` (or integer depth like `2`) |
| Expecting `draw_mermaid()` to show `Command(goto=...)` dynamic edges automatically | Both | Dynamic `Command` targets are missing from the diagram | Pass `ends=[...]` (Python) / `{ ends: [...] }` (TS) to `add_node` / `addNode` so LangGraph knows all possible destinations |
| Calling `draw_mermaid_png()` in air-gapped CI without local renderer | Python | Network error reaching `mermaid.ink` API | Use `draw_mermaid()` (pure text) or `MermaidDrawMethod.PYPPETEER` / local Mermaid CLI |
| Streaming `debug` mode to untrusted frontend clients | Both | Leaks internal prompts, tool payloads, and state keys | Restrict client streams to `messages` / `custom` / sanitized `updates` |

---

## 8. When to Use (and When NOT to Use)
- **Use `draw_mermaid(xray=True)` When:** Reviewing complex multi-agent or subgraph topologies in docs, PRs, or architecture reviews.
- **Use `stream_mode="debug"` When:** Diagnosing unexpected routing, `defer=True` fan-in timing, or `GraphRecursionError` superstep counts locally or in tests.
- **Avoid `stream_mode="debug"` When:** Serving production end-user SSE streams (high payload overhead and internal state exposure).

---

## 9. Interview Questions

<details>
<summary>1. [Basic] What does `xray=True` do in `graph.get_graph(xray=True)`?</summary>

- **Concise Answer:** It recursively expands compiled subgraphs inside the parent graph so their internal nodes and edges appear inside Mermaid `subgraph ... end` blocks instead of a single opaque node.
- **Go Deeper:** You can also pass an integer (e.g., `xray=1`) to limit expansion depth when graphs have deeply nested subgraphs.
- **Common Trap:** Using `Command(goto=...)` without declaring `ends=[...]` on the node—`draw_mermaid()` cannot infer dynamic `Command` edges from Python/TS function bodies alone.
</details>

<details>
<summary>2. [Intermediate] What event types does `stream_mode="debug"` emit, and how do they help debug `defer=True` or `RetryPolicy`?</summary>

- **Concise Answer:** It emits `task` (when a node is scheduled in a superstep) and `task_result` (when it finishes, including state updates and interrupts), tagged with the exact `step` number.
- **Go Deeper:** Comparing `step` numbers reveals whether parallel branches ran in the same superstep and confirms that a `defer=True` fan-in node only fired once in the final superstep.
- **Common Trap:** Confusing `stream_mode="debug"` (Pregel task lifecycle) with `stream_mode="updates"` (only node state diffs).
</details>

<details>
<summary>3. [Advanced] Why does `draw_mermaid()` sometimes omit conditional edges from a node that returns `Command(goto=...)`?</summary>

- **Concise Answer:** Because `Command(goto=...)` determines its target dynamically at runtime inside the node function; static graph inspection cannot execute the node to discover targets unless you declare `ends={...}` / `ends=[...]` in `add_node` / `addNode`.
- **Go Deeper:** Declaring `ends` also improves TypeScript type-checking (`StrictNodeAction`) and validates that every `Command(goto=...)` target actually exists in the graph.
- **Common Trap:** Assuming `draw_mermaid()` parses AST/control flow inside node functions.
</details>

---

## 10. Further Reading
- [LangGraph Python Docs](https://langchain-ai.github.io/langgraph/)
- [LangGraph JS/TS Docs](https://langchain-ai.github.io/langgraphjs/)
- [LangChain / LangGraph Docs](https://docs.langchain.com/)

---

**Navigation:** [Prev: Config & Runtime Context](./09-config-and-runtime-context.md) | [Module Index](./README.md) | [Next: Agents Module](../02-agents/README.md)
