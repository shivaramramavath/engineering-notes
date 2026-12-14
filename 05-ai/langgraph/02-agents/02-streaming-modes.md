# Streaming Modes (`values`, `updates`, `messages`, `custom`, `debug`) (Dual-Language Framework Note)

> Stream full state snapshots (`values`), per-node diffs (`updates`), LLM token chunks (`messages`), arbitrary node progress events (`custom`), and Pregel task traces (`debug`)—individually or simultaneously via multi-mode streaming.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangGraph (`langgraph 1.3.3` / `@langchain/langgraph 1.8.0`) |
| **Level** | Intermediate |
| **Prerequisites** | [`../01-core/03-nodes-and-edges.md`](../01-core/03-nodes-and-edges.md), [`./00-tool-node-and-the-tool-calling-loop.md`](./00-tool-node-and-the-tool-calling-loop.md) |
| **Time to Read** | 15–20 minutes |
| **Status** | Complete |
| **Python Baseline** | `langgraph >= 1.3.3`, `langchain-core >= 1.9.4`, Python 3.12+ (verified on 3.14.0) |
| **TypeScript Baseline** | `@langchain/langgraph >= 1.8.0`, `@langchain/core >= 1.5.4`, Node 22+ (verified on Node 24.11.1) |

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
- **What It Is:** LangGraph exposes five `stream_mode` (`streamMode` in TS) channels on `.stream()` / `.astream()`:
  1. `values`: Full state snapshot after each superstep.
  2. `updates`: Only the `{ node_name: state_diff }` emitted by each node as it finishes.
  3. `messages`: `(AIMessageChunk, metadata)` tuples streamed token-by-token from any LLM call inside any node (tagged with `langgraph_node`).
  4. `custom`: Arbitrary JSON-serializable payloads emitted mid-node via `get_stream_writer()` (Python) or `config.writer?.(...)` (TS).
  5. `debug`: Low-level Pregel `task` and `task_result` lifecycle events with step numbers.
- **Why It Exists:** Production UIs rarely want only one granularity—chat UIs need token streaming (`messages`) + tool progress bars (`custom`) + final state updates (`updates`) in a single pass (`stream_mode=["updates", "custom", "messages"]`).
- **Setup Reference:** Provider interfaces and fake models live in [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

---

## 2. Architecture & Flow

```mermaid
flowchart LR
    Node["worker node"] -->|"get_stream_writer() / config.writer()"| Custom["custom stream"]
    Node -->|"LLM token chunks"| Messages["messages stream: (chunk, meta)"]
    Node -->|"return diff"| Updates["updates stream: {worker: diff}"]
    Updates -->|"after superstep"| Values["values stream: full state"]
    Node -->|"Pregel lifecycle"| Debug["debug stream: task / task_result"]
```

---

## 3. Python Implementation
> **Setup:** Uses `FakeListChatModel` (see [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md)).

```python
from typing import Annotated, TypedDict
from langchain_core.language_models.fake_chat_models import FakeListChatModel
from langchain_core.messages import AnyMessage, HumanMessage
from langgraph.config import get_stream_writer
from langgraph.graph import END, START, StateGraph, add_messages


class StreamState(TypedDict):
    messages: Annotated[list[AnyMessage], add_messages]
    step_count: int


fake_llm = FakeListChatModel(responses=["Hello from streamed model!"])


def worker_node(state: StreamState) -> dict:
    writer = get_stream_writer()
    writer({"progress": "50%", "stage": "calling_llm"})
    reply = fake_llm.invoke(state["messages"])
    writer({"progress": "100%", "stage": "done"})
    return {"messages": [reply], "step_count": state["step_count"] + 1}


graph = (
    StateGraph(StreamState)
    .add_node("worker", worker_node)
    .add_edge(START, "worker")
    .add_edge("worker", END)
    .compile()
)

initial = {"messages": [HumanMessage(content="Hi")], "step_count": 0}

print("--- multi-mode stream (updates, custom, messages) ---")
for mode, chunk in graph.stream(initial, stream_mode=["updates", "custom", "messages"]):
    if mode == "messages":
        msg_chunk, meta = chunk
        print(f"messages: node={meta.get('langgraph_node')} content={msg_chunk.content!r}")
    elif mode == "custom":
        print(f"custom: {chunk}")
    elif mode == "updates":
        print(f"updates: keys={list(chunk.keys())} step_count={chunk['worker']['step_count']}")

values_chunks = list(graph.stream(initial, stream_mode="values"))
debug_chunks = list(graph.stream(initial, stream_mode="debug"))
print("values_count:", len(values_chunks), "final_msg_count:", len(values_chunks[-1]["messages"]))
print("debug_types:", [c["type"] for c in debug_chunks])
```

**Observed Output (Python, scratch-verified):**
```text
--- multi-mode stream (updates, custom, messages) ---
custom: {'progress': '50%', 'stage': 'calling_llm'}
messages: node=worker content='H'
messages: node=worker content='e'
messages: node=worker content='l'
messages: node=worker content='l'
messages: node=worker content='o'
messages: node=worker content=' '
messages: node=worker content='f'
messages: node=worker content='r'
messages: node=worker content='o'
messages: node=worker content='m'
messages: node=worker content=' '
messages: node=worker content='s'
messages: node=worker content='t'
messages: node=worker content='r'
messages: node=worker content='e'
messages: node=worker content='a'
messages: node=worker content='m'
messages: node=worker content='e'
messages: node=worker content='d'
messages: node=worker content=' '
messages: node=worker content='m'
messages: node=worker content='o'
messages: node=worker content='d'
messages: node=worker content='e'
messages: node=worker content='l'
messages: node=worker content='!'
custom: {'progress': '100%', 'stage': 'done'}
updates: keys=['worker'] step_count=1
values_count: 2 final_msg_count: 2
debug_types: ['task', 'task_result']
```

---

## 4. TypeScript Implementation
> **Setup:** Uses `BaseChatModel` stub (see [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md)).

```typescript
import { BaseChatModel } from "@langchain/core/language_models/chat_models";
import { AIMessage, HumanMessage, type BaseMessage } from "@langchain/core/messages";
import type { ChatResult } from "@langchain/core/outputs";
import {
  Annotation,
  END,
  messagesStateReducer,
  START,
  StateGraph,
  type LangGraphRunnableConfig,
} from "@langchain/langgraph";

class FakeStreamModel extends BaseChatModel {
  _llmType(): string {
    return "fake-stream-model";
  }
  async _generate(_messages: BaseMessage[]): Promise<ChatResult> {
    const msg = new AIMessage("Hello from streamed model!");
    return { generations: [{ text: String(msg.content), message: msg }] };
  }
}

const StreamState = Annotation.Root({
  messages: Annotation<BaseMessage[]>({
    reducer: messagesStateReducer,
    default: () => [],
  }),
  stepCount: Annotation<number>({ reducer: (_x, y) => y, default: () => 0 }),
});

const fakeLlm = new FakeStreamModel({});

const workerNode = async (
  state: typeof StreamState.State,
  config: LangGraphRunnableConfig
) => {
  config.writer?.({ progress: "50%", stage: "calling_llm" });
  const reply = await fakeLlm.invoke(state.messages);
  config.writer?.({ progress: "100%", stage: "done" });
  return { messages: [reply], stepCount: state.stepCount + 1 };
};

const graph = new StateGraph(StreamState)
  .addNode("worker", workerNode)
  .addEdge(START, "worker")
  .addEdge("worker", END)
  .compile();

const initial = { messages: [new HumanMessage("Hi")], stepCount: 0 };

console.log("--- multi-mode stream (updates, custom, messages) ---");
for await (const [mode, chunk] of await graph.stream(initial, {
  streamMode: ["updates", "custom", "messages"],
})) {
  if (mode === "messages") {
    const [msgChunk, meta] = chunk as [BaseMessage, Record<string, unknown>];
    console.log(`messages: node=${meta.langgraph_node} content=${JSON.stringify(msgChunk.content)}`);
  } else if (mode === "custom") {
    console.log("custom:", chunk);
  } else if (mode === "updates") {
    const u = chunk as Record<string, { stepCount: number }>;
    console.log(`updates: keys=${JSON.stringify(Object.keys(u))} stepCount=${u.worker.stepCount}`);
  }
}

const valuesChunks: unknown[] = [];
for await (const c of await graph.stream(initial, { streamMode: "values" })) {
  valuesChunks.push(c);
}
const debugChunks: Array<{ type: string }> = [];
for await (const c of await graph.stream(initial, { streamMode: "debug" })) {
  debugChunks.push(c as { type: string });
}
console.log("values_count:", valuesChunks.length);
console.log("debug_types:", debugChunks.map((c) => c.type));
```

**Observed Output (TypeScript, scratch-verified):**
```text
--- multi-mode stream (updates, custom, messages) ---
custom: { progress: '50%', stage: 'calling_llm' }
messages: node=worker content="Hello from streamed model!"
custom: { progress: '100%', stage: 'done' }
updates: keys=["worker"] stepCount=1
values_count: 2
debug_types: [ 'task', 'task_result' ]
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Stream Option** | `graph.stream(input, stream_mode=[...])` | `await graph.stream(input, { streamMode: [...] })` | Single mode yields `chunk`; list yields `(mode, chunk)` tuples. |
| **Custom Writer** | `from langgraph.config import get_stream_writer` | `config.writer?.(payload)` via `LangGraphRunnableConfig` | In Python, `get_stream_writer()` uses contextvars; in TS, pass `config`. |
| **Subgraph Streaming** | `subgraphs=True` adds `(namespace, mode, chunk)` | `subgraphs: true` adds `[namespace, mode, chunk]` | Essential for streaming tokens from nested agent subgraphs. |
| **Feature Parity** | Full | Full | All 5 modes and multi-mode arrays behave identically. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Streamed `messages` chunks work automatically for any `BaseChatModel` (fake or live via `MODEL_NAME`) because LangGraph hooks into LangChain's callback manager during `.invoke()` / `.stream()`.
- **Caching & Queues:** When serving SSE/WebSocket streams in production, filter out internal nodes using `meta.langgraph_node` (e.g., suppress internal router/grader tokens) and publish `debug` / trace payloads asynchronously via a Redis queue rather than sending them to the browser.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Streaming `"values"` for large state objects over SSE | Both | High bandwidth/latency as full message history is re-sent every step | Stream `"updates"` + `"messages"` instead of `"values"`. |
| Displaying tokens from internal grader/router LLM calls | Both | Internal JSON or `"PASS/FAIL"` leaks into user chat bubble | Filter `messages` chunks by `meta.langgraph_node`. |
| Calling `writer()` outside a LangGraph execution context | Python | `get_stream_writer()` returns a no-op or fails if tested standalone | Guard or inject writer; in TS use optional chaining `config.writer?.(...)`. |
| Expecting `stream_mode="messages"` to work with raw `openai` SDK | Both | No token chunks emitted in `messages` mode | Use LangChain `BaseChatModel` wrappers or emit manually via `custom` mode. |

---

## 8. When to Use (and When NOT to Use)
- **Use `messages` + `custom` + `updates` When:** Building interactive chat UIs that show live tokens, tool progress indicators, and final structured state updates.
- **Use `debug` When:** Diagnosing Pregel superstep scheduling locally or in tests (never expose `debug` to untrusted clients).
- **Avoid Streaming When:** Running batch/offline jobs where only the final state matters—use `.invoke()` / `.ainvoke()`.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] What is the difference between `stream_mode="values"` and `stream_mode="updates"`?</summary>

- **Concise Answer:** `values` emits the complete graph state after each superstep, whereas `updates` emits only the `{ node_name: partial_diff }` returned by each node.
- **Go Deeper:** In production SSE endpoints, `updates` is far more bandwidth-efficient when state contains large message histories or document lists.
- **Common Trap:** Assuming `updates` returns the merged state—it only returns what the node returned.
</details>

<details>
<summary>2. [Intermediate] How do you stream tokens from *only* the final-answer node when multiple nodes call LLMs?</summary>

- **Concise Answer:** Use `stream_mode="messages"`, which yields `(msg_chunk, metadata)` tuples, and filter on `metadata["langgraph_node"] == "responder"` (or tag the model with `tags=[...]`).
- **Go Deeper:** For nested subgraphs, enable `subgraphs=True` (`subgraphs: true` in TS) so the namespace tuple identifies which subgraph emitted the token.
- **Common Trap:** Forgetting that `messages` mode captures *every* `BaseChatModel` invocation inside the graph unless filtered.
</details>

<details>
<summary>3. [Advanced] When should you use `custom` stream mode instead of `updates`?</summary>

- **Concise Answer:** Use `custom` when you need to stream ephemeral progress (e.g., `"Fetched 3/10 pages"`, intermediate citations, or heartbeat events) *mid-node* without polluting persistent graph state or checkpointer snapshots.
- **Go Deeper:** Because `custom` events bypass state channels, they are not persisted in checkpoints, keeping `InMemorySaver` / `PostgresSaver` storage lean.
- **Common Trap:** Storing transient UI progress percentages in `StateGraph` channels, causing unnecessary checkpoint writes.
</details>

---

## 10. Further Reading
- [LangGraph Python Docs](https://langchain-ai.github.io/langgraph/)
- [LangGraph JS/TS Docs](https://langchain-ai.github.io/langgraphjs/)
- [LangChain / LangGraph Docs](https://docs.langchain.com/)

---

**Navigation:** [Prev: Prebuilt vs Custom Agents](./01-prebuilt-vs-custom-agents.md) | [Module Index](./README.md) | [Next: Structured Output in Graphs](./03-structured-output-in-graphs.md)
