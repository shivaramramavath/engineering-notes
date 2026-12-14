# Dev Tooling & Visualisation (Dual-Language Framework Note)

> Inspecting compiled LangGraph topologies with `draw_mermaid()`, `draw_ascii()`, TypeScript `getGraphAsync().drawMermaid()`, and the `langgraph dev` CLI.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangGraph (`langgraph 1.3.3` / `@langchain/langgraph 1.8.0`) |
| **Level** | Beginner |
| **Prerequisites** | [04-provider-interface-and-fake-model.md](./04-provider-interface-and-fake-model.md) |
| **Time to Read** | 12–15 minutes |
| **Status** | Complete (CLI server `langgraph dev` unverified: requires external service) |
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
- **What It Is:** Compiled LangGraph graphs expose a drawable representation (`get_graph()` in Python, `await getGraphAsync()` in TypeScript) that exports Mermaid syntax, ASCII art (Python + `grandalf`), or PNGs, alongside the `langgraph dev` CLI for local Studio inspection.
- **Why It Exists:** Conditional edges, `Command(goto=...)`, and subgraphs can create unexpected cycles or unreachable nodes. Rendering the compiled graph catches wiring mistakes before running a single LLM call.
- **Setup Reference:** Uses `build_chat_graph` / `buildChatGraph` from [04-provider-interface-and-fake-model.md](./04-provider-interface-and-fake-model.md).

---

## 2. Architecture & Flow

```mermaid
flowchart LR
    Compiled["CompiledStateGraph"] --> Py["Python: graph.get_graph(xray=True)"]
    Compiled --> Ts["TS: await graph.getGraphAsync({ xray: true })"]
    Py --> Mermaid["draw_mermaid() -> Mermaid text"]
    Py --> Ascii["draw_ascii() -> Terminal ASCII (needs grandalf)"]
    Ts --> TsMermaid["drawMermaid() -> Mermaid text"]
    Compiled --> Dev["langgraph.json + langgraph dev -> Local Studio UI"]
```

---

## 3. Python Implementation
> **Setup:** Uses `build_chat_graph` and `FakeChatProvider` from [04-provider-interface-and-fake-model.md](./04-provider-interface-and-fake-model.md).

```python
# Export Mermaid diagram (zero extra dependencies)
mermaid_src = graph.get_graph().draw_mermaid()
print(mermaid_src)

# Optional: ASCII terminal diagram (requires `pip install grandalf`)
# print(graph.get_graph().draw_ascii())

# Optional: Expand nested subgraphs with xray=True
# print(graph.get_graph(xray=True).draw_mermaid())
```

**Observed Output (Python, scratch-verified):**
```text
---
config:
  flowchart:
    curve: linear
---
graph TD;
	__start__([<p>__start__</p>]):::first
	model(model)
	__end__([<p>__end__</p>]):::last
	__start__ --> model;
	model --> __end__;
	classDef default fill:#f2f0ff,line-height:1.2
	classDef first fill-opacity:0
	classDef last fill:#bfb6fc
```

> **Note on `draw_ascii()` (scratch-verified error without `grandalf`):**
> Calling `graph.get_graph().draw_ascii()` without `grandalf` installed raises:
> `ImportError: Install grandalf to draw graphs: pip install grandalf.`

---

## 4. TypeScript Implementation
> **Setup:** Uses `buildChatGraph` and `FakeChatProvider` from [04-provider-interface-and-fake-model.md](./04-provider-interface-and-fake-model.md).

```typescript
// Async graph inspection (supports nested subgraphs via { xray: true })
const drawable = await graph.getGraphAsync();
console.log(drawable.drawMermaid());
```

**Observed Output (TypeScript, scratch-verified):**
```text
%%{init: {'flowchart': {'curve': 'linear'}}}%%
graph TD;
	__start__([<p>__start__</p>]):::first
	model(model)
	__end__([<p>__end__</p>]):::last
	__start__ --> model;
	model --> __end__;
	classDef default fill:#f2f0ff,line-height:1.2;
	classDef first fill-opacity:0;
	classDef last fill:#bfb6fc;
```

### `langgraph dev` CLI & `langgraph.json` (Local Studio)
For interactive step-by-step debugging, state inspection, and time-travel in LangGraph Studio:

```json
{
  "dependencies": ["."],
  "graphs": {
    "chat_agent": "./src/graph.py:graph"
  },
  "env": ".env"
}
```

```bash
# Python: pip install -U "langgraph-cli[inmem]"
langgraph dev

# TypeScript: npx @langchain/langgraph-cli dev
```

*(Status: `langgraph dev` server startup is unverified in this workspace because it requires an external local server process and browser Studio connection.)*

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Graph Extractor** | `graph.get_graph(xray=...)` (sync) | `await graph.getGraphAsync({ xray })` (async) | TS requires `await` |
| **Mermaid Export** | `.draw_mermaid()` | `.drawMermaid()` | Both work with zero extra dependencies |
| **ASCII Export** | `.draw_ascii()` (requires `grandalf`) | Not built-in | Use `drawMermaid()` in TS |
| **Local Dev Server** | `langgraph dev` (`langgraph-cli[inmem]`) | `npx @langchain/langgraph-cli dev` | Both read `langgraph.json` |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Visualizing a graph built with `FakeChatProvider` produces the **exact same topology** as one built with a live model provider—making CI topology snapshot tests fast and free.
- **Caching & Queues:** In `langgraph dev`, in-memory checkpointing is used for rapid iteration; in production, swap to `PostgresSaver` / `RedisSaver` and offload trace export to background queues.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Calling `draw_ascii()` without `grandalf` | Python | `ImportError: Install grandalf to draw graphs` | Install `grandalf` or use `draw_mermaid()` |
| Dynamic `Command(goto=...)` edges missing from diagram | Both | Mermaid diagram omits runtime `Command` targets | Declare `ends=[...]` on `add_node` / `addNode` so static visualization knows all possible targets |
| Omitting `xray=True` / `{ xray: true }` on subgraphs | Both | Subgraph renders as a single opaque box | Pass `xray=True` / `{ xray: true }` to expand nested nodes |
| Confusing `langgraph dev` with production hosting | Both | In-memory state lost on restart | `langgraph dev` is for local debugging only; production uses `PostgresSaver` or licensed `langgraph-api` |

---

## 8. When to Use (and When NOT to Use)
- **Use `draw_mermaid()` When:** Reviewing PRs, documenting architectures in Markdown, or asserting graph topology in CI tests.
- **Use `langgraph dev` When:** Interactively stepping through `interrupt()` / time-travel checkpoints locally.
- **Avoid When:** Shipping production traffic—never run `langgraph dev` in production.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why might a node using `Command(goto=...)` not show its outgoing edges in `draw_mermaid()`?</summary>

- **Concise Answer:** `Command` determines the next node dynamically at runtime, so the static graph builder cannot infer outgoing edges unless you declare `ends=[...]` (or `ends: [...]` in TS) when registering the node.
- **Go Deeper:** Declaring `ends` only documents possible targets for visualization and validation; it does not force those edges to be taken unconditionally.
- **Common Trap:** Assuming `draw_mermaid()` executes the graph to discover edges.
</details>

<details>
<summary>2. [Intermediate] How do you inspect nodes inside a compiled subgraph during visualization?</summary>

- **Concise Answer:** Pass `xray=True` to `graph.get_graph(xray=True)` in Python, or `{ xray: true }` to `await graph.getGraphAsync({ xray: true })` in TypeScript.
- **Go Deeper:** You can also pass an integer depth to `xray` to control how many levels of nested subgraphs are expanded.
- **Common Trap:** Forgetting `await` on `getGraphAsync()` in TypeScript.
</details>

<details>
<summary>3. [Advanced] How can you use `draw_mermaid()` in automated CI tests?</summary>

- **Concise Answer:** Compile the graph with `FakeChatProvider`, call `draw_mermaid()`, and snapshot-test the Mermaid string in `pytest` or `vitest` to catch accidental edge or node regressions without making any LLM calls.
- **Go Deeper:** Snapshot testing the Mermaid output ensures refactors don't silently drop a guardrail or approval node.
- **Common Trap:** Only testing `graph.invoke()` on the happy path and missing dead-end branches.
</details>

---

## 10. Further Reading
- [LangGraph Python Docs](https://langchain-ai.github.io/langgraph/)
- [LangGraph JS/TS Docs](https://langchain-ai.github.io/langgraphjs/)
- [LangGraph Platform / CLI Docs](https://docs.langchain.com/)

---

**Navigation:** [Prev: 04 Provider Interface & Fake Model](./04-provider-interface-and-fake-model.md) | [Module Index](./README.md) | [Next: 06 Python vs TypeScript Parity Table](./06-python-vs-typescript-parity-table.md)
