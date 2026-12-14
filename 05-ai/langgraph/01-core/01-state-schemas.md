# State Schemas (Dual-Language Framework Note)

> Define strongly typed state contracts in LangGraph using `TypedDict` / Pydantic `BaseModel` in Python and `Annotation.Root` / Zod in TypeScript, including separate input, output, and private internal schemas.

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
- **What It Is:** A state schema is the single source of truth for every channel (field) in a `StateGraph`—its type, default value, and update reducer. LangGraph also lets you split the graph's **public API** (`input_schema` / `output_schema` in Python; `input` / `output` in TS) from its **internal working state** (`OverallState`), keeping scratchpads and intermediate scores private.
- **Why It Exists:** Without explicit state boundaries, internal chain-of-thought fields, retry counters, and intermediate retrieval scores leak into caller responses, and malformed inputs fail deep inside a node instead of at the graph boundary.
- **Setup Reference:** Provider interfaces, fake/mock models, and env setup live once in [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

---

## 2. Architecture & Flow

```mermaid
flowchart LR
    Caller["Caller Input"] -->|"Validated against InputSchema"| In["Input Channels"]
    In --> Internal["OverallState (Input + Private + Output)"]
    Internal -->|"Nodes read/write private fields"| Internal
    Internal -->|"Filtered to OutputSchema"| Out["Caller Output"]
```

---

## 3. Python Implementation
> **Setup:** Uses `TypedDict` and Pydantic v2 `BaseModel` with deterministic node logic; see [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

```python
from typing import TypedDict
from pydantic import BaseModel, Field
from langgraph.graph import StateGraph, START, END


# 1. TypedDict with Input, Output, and Private internal state
class InputState(TypedDict):
    query: str


class OutputState(TypedDict):
    answer: str


class OverallState(TypedDict):
    query: str
    internal_score: float  # private: omitted from OutputState
    answer: str


def score_query(state: InputState) -> dict:
    score = min(1.0, len(state["query"]) / 20.0)
    return {"internal_score": score}


def format_answer(state: OverallState) -> OutputState:
    return {"answer": f"Answered '{state['query']}' (conf={state['internal_score']:.2f})"}


td_graph = (
    StateGraph(OverallState, input_schema=InputState, output_schema=OutputState)
    .add_node("score_query", score_query)
    .add_node("format_answer", format_answer)
    .add_edge(START, "score_query")
    .add_edge("score_query", "format_answer")
    .add_edge("format_answer", END)
    .compile()
)


# 2. Pydantic BaseModel state (runtime validation on input/updates)
class PydanticState(BaseModel):
    query: str
    retries: int = Field(default=0, ge=0, le=3)
    answer: str = ""


def validate_and_reply(state: PydanticState) -> dict:
    return {"answer": f"Validated '{state.query}' at retry={state.retries}"}


pyd_graph = (
    StateGraph(PydanticState)
    .add_node("reply", validate_and_reply)
    .add_edge(START, "reply")
    .add_edge("reply", END)
    .compile()
)

if __name__ == "__main__":
    print("TypedDict IO-filtered:", td_graph.invoke({"query": "state schemas"}))
    print("Pydantic validated:", pyd_graph.invoke({"query": "pydantic", "retries": 1}))
```

**Observed Output (Python, scratch-verified):**
```text
TypedDict IO-filtered: {'answer': "Answered 'state schemas' (conf=0.65)"}
Pydantic validated: {'query': 'pydantic', 'retries': 1, 'answer': "Validated 'pydantic' at retry=1"}
```

---

## 4. TypeScript Implementation
> **Setup:** Uses `Annotation.Root` and `zod` with deterministic node logic; see [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

```typescript
import { Annotation, StateGraph, START, END } from "@langchain/langgraph";
import { z } from "zod";

// 1. Annotation.Root with Input, Output, and Private state
const InputAnnotation = Annotation.Root({
  query: Annotation<string>(),
});

const OutputAnnotation = Annotation.Root({
  answer: Annotation<string>(),
});

const OverallAnnotation = Annotation.Root({
  ...InputAnnotation.spec,
  ...OutputAnnotation.spec,
  internalScore: Annotation<number>(), // private: omitted from OutputAnnotation
});

const scoreQuery = (state: typeof InputAnnotation.State) => ({
  internalScore: Math.min(1.0, state.query.length / 20),
});

const formatAnswer = (state: typeof OverallAnnotation.State) => ({
  answer: `Answered '${state.query}' (conf=${state.internalScore.toFixed(2)})`,
});

const annotationGraph = new StateGraph({
  input: InputAnnotation,
  output: OutputAnnotation,
  stateSchema: OverallAnnotation,
})
  .addNode("scoreQuery", scoreQuery)
  .addNode("formatAnswer", formatAnswer)
  .addEdge(START, "scoreQuery")
  .addEdge("scoreQuery", "formatAnswer")
  .addEdge("formatAnswer", END)
  .compile();

// 2. Zod schema state (runtime validation)
const ZodState = z.object({
  query: z.string(),
  retries: z.number().int().min(0).max(3).default(0),
  answer: z.string().default(""),
});

const zodGraph = new StateGraph(ZodState)
  .addNode("reply", (state) => ({
    answer: `Validated '${state.query}' at retry=${state.retries}`,
  }))
  .addEdge(START, "reply")
  .addEdge("reply", END)
  .compile();

console.log(
  "Annotation IO-filtered:",
  await annotationGraph.invoke({ query: "state schemas" })
);
console.log(
  "Zod validated:",
  await zodGraph.invoke({ query: "zod", retries: 1 })
);
```

**Observed Output (TypeScript, scratch-verified):**
```text
Annotation IO-filtered: { answer: "Answered 'state schemas' (conf=0.65)" }
Zod validated: { query: 'zod', retries: 1, answer: "Validated 'zod' at retry=1" }
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Default Schema Tool** | `TypedDict` (zero runtime overhead) | `Annotation.Root({...})` | `TypedDict` does not validate at runtime; `Annotation.Root` defines channels & reducers |
| **Runtime Validation** | Pydantic v2 `BaseModel` | `zod` (`z.object(...)`) | Pydantic validates on graph input and node updates; Zod validates at graph boundary |
| **IO Filtering** | `StateGraph(Overall, input_schema=In, output_schema=Out)` | `new StateGraph({ input: In, output: Out, stateSchema: Overall })` | Full parity for hiding private channels |
| **Node State Access** | `state["query"]` (`TypedDict`) or `state.query` (`BaseModel`) | `state.query` (`Annotation` & `Zod`) | Switching Python from `TypedDict` to `BaseModel` changes dict indexing to attribute access |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Keep domain DTOs and external API contracts decoupled from internal graph state by exposing `InputState`/`OutputState` at the graph boundary while adapters (`Protocol` in Python, `interface` in TypeScript) map domain results into private channels.
- **Serialization & Caching:** Every field in `OverallState` (including private fields) is checkpointed. Keep state purely JSON/msgpack-serializable (primitives, lists, dicts, `BaseModel`), never store live DB connections or secrets in state, and enable `LANGGRAPH_STRICT_MSGPACK=true` in production.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Storing DB clients, HTTP sessions, or API keys in state | Both | Checkpointer crashes with serialization error or leaks secrets into checkpoints | Pass config/clients via `RunnableConfig` / runtime context, not state |
| Using `TypedDict` when runtime bounds checking is required | Python | Out-of-range integers or missing keys fail late inside nodes | Use Pydantic `BaseModel` with `Field(...)` constraints |
| Returning `OutputState` fields from a node that aren't declared in `OverallState` | Both | Updates are silently dropped because no channel exists for that key | Ensure `OverallState` is a superset of `InputState` and `OutputState` |
| Mixing `state["key"]` dict syntax on a Pydantic `BaseModel` state | Python | `TypeError: 'PydanticState' object is not subscriptable` | Use attribute access (`state.key`) for `BaseModel` states |

---

## 8. When to Use (and When NOT to Use)
- **Use `TypedDict` / `Annotation.Root` When:** Performance matters and inputs are already validated at your HTTP/RPC boundary (e.g., FastAPI or Express/tRPC).
- **Use Pydantic `BaseModel` / Zod When:** You need runtime type coercion, defaults, or field-level validation (`ge`, `le`, regex) on graph inputs.
- **Use Separate `input_schema` / `output_schema` When:** Your graph tracks internal scratchpads, raw scores, or retry counts that callers should never see.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why does LangGraph separate `input_schema`, `output_schema`, and `state_schema` (`OverallState`)?</summary>

- **Concise Answer:** It lets a graph expose a clean public contract to callers while keeping intermediate working fields (like retry counters, scratchpads, or raw confidence scores) private inside the graph.
- **Go Deeper:** Nodes can still read and write private channels across supersteps, and the checkpointer still persists them for time-travel/debugging, while `invoke()` returns only the keys declared in `output_schema`.
- **Common Trap:** Forgetting to include `InputState` and `OutputState` keys inside `OverallState`—LangGraph only creates channels for keys present in the overall state schema.
</details>

<details>
<summary>2. [Intermediate] What happens at runtime if you use `TypedDict` vs Pydantic `BaseModel` in Python?</summary>

- **Concise Answer:** `TypedDict` provides static type-checking only with zero runtime validation, whereas `BaseModel` validates types, defaults, and `Field` constraints at runtime and passes a `BaseModel` instance to each node.
- **Go Deeper:** In Python, `BaseModel` state also means nodes receive `state.field` rather than `state["field"]`, though nodes can still return plain `dict` partial updates.
- **Common Trap:** Writing `state["field"]` in a node after migrating a schema from `TypedDict` to `BaseModel`, causing a `TypeError`.
</details>

<details>
<summary>3. [Advanced] Why should you avoid putting non-serializable objects (like a Postgres pool or `ChatModel`) into graph state?</summary>

- **Concise Answer:** LangGraph checkpoints the entire state after every superstep; non-serializable objects break checkpoint persistence and replay, and secrets in state get persisted to your database.
- **Go Deeper:** In production, setting `LANGGRAPH_STRICT_MSGPACK=true` enforces strict msgpack deserialization types, which rejects arbitrary Python/JS objects.
- **Common Trap:** Putting a `retriever` or `db_session` in `OverallState` because "it works in-memory without a checkpointer"—it immediately breaks when you add `SqliteSaver` or `PostgresSaver`.
</details>

---

## 10. Further Reading
- [LangGraph Python Docs](https://langchain-ai.github.io/langgraph/)
- [LangGraph JS/TS Docs](https://langchain-ai.github.io/langgraphjs/)
- [LangChain & LangGraph Documentation](https://docs.langchain.com/)

---

**Navigation:** [Prev: Graph API vs Functional API](./00-graph-api-vs-functional-api.md) | [Module Index](./README.md) | [Next: Reducers in Depth](./02-reducers-in-depth.md)
