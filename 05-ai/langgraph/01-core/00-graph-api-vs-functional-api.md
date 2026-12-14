# Graph API vs Functional API (Dual-Language Framework Note)

> Choose between LangGraph's declarative `StateGraph` (Graph API) and imperative `@entrypoint`/`@task` (Functional API) in Python and TypeScript without losing checkpointing, streaming, or human-in-the-loop capabilities.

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
- **What It Is:** LangGraph provides two first-class authoring APIs over the same Pregel persistence runtime:
  - **Graph API (`StateGraph`):** You declare a shared typed state schema, register nodes (functions), and wire edges (`add_edge`, `add_conditional_edges`) or `Command` transitions.
  - **Functional API (`@entrypoint` / `@task` in Python; `entrypoint` / `task` in TypeScript):** You write standard control flow (`if`/`else`, `for`/`while`, `async`/`await`) inside an entrypoint function and wrap non-idempotent or expensive steps in `@task` / `task` so their results are checkpointed.
- **Why It Exists:** Not every workflow benefits from explicit node-and-edge boilerplate. Existing procedural codebases can adopt checkpointing, `interrupt()`, and replay via the Functional API, while complex multi-agent topologies and visualizable state machines benefit from `StateGraph`.
- **Setup Reference:** Provider interfaces, fake/mock models, and environment setup live once in [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

---

## 2. Architecture & Flow

```mermaid
flowchart TD
    In["Input + Config (thread_id)"] --> Choice{"Authoring API"}
    Choice -->|"Graph API"| SG["StateGraph: Shared State + Nodes + Edges"]
    Choice -->|"Functional API"| EP["entrypoint: Standard Control Flow + task()"]
    SG --> RT["LangGraph Pregel & Checkpointer Runtime"]
    EP --> RT
    RT --> Out["Checkpointed Output / Stream / Interrupt"]
```

---

## 3. Python Implementation
> **Setup:** Uses deterministic stubs and LangGraph's built-in `InMemorySaver`; see [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md) for swappable model interfaces.

```python
from typing import TypedDict
from langgraph.graph import StateGraph, START, END
from langgraph.func import entrypoint, task
from langgraph.checkpoint.memory import InMemorySaver


# 1. Graph API (StateGraph)
class DraftState(TypedDict):
    topic: str
    draft: str
    word_count: int


def make_draft(state: DraftState) -> dict:
    draft = f"Brief overview of {state['topic']}: nodes, edges, and state."
    return {"draft": draft}


def count_words(state: DraftState) -> dict:
    return {"word_count": len(state["draft"].split())}


builder = StateGraph(DraftState)
builder.add_node("make_draft", make_draft)
builder.add_node("count_words", count_words)
builder.add_edge(START, "make_draft")
builder.add_edge("make_draft", "count_words")
builder.add_edge("count_words", END)
graph_app = builder.compile()


# 2. Functional API (@entrypoint + @task)
@task
def generate_draft(topic: str) -> str:
    return f"Brief overview of {topic}: nodes, edges, and state."


@task
def compute_word_count(text: str) -> int:
    return len(text.split())


@entrypoint(checkpointer=InMemorySaver())
def functional_app(topic: str) -> dict:
    draft = generate_draft(topic).result()
    word_count = compute_word_count(draft).result()
    return {"topic": topic, "draft": draft, "word_count": word_count}


if __name__ == "__main__":
    g_res = graph_app.invoke({"topic": "LangGraph"})
    f_res = functional_app.invoke(
        "LangGraph", config={"configurable": {"thread_id": "fn-1"}}
    )
    print("Graph API:", g_res)
    print("Functional API:", f_res)
```

**Observed Output (Python, scratch-verified):**
```text
Graph API: {'topic': 'LangGraph', 'draft': 'Brief overview of LangGraph: nodes, edges, and state.', 'word_count': 8}
Functional API: {'topic': 'LangGraph', 'draft': 'Brief overview of LangGraph: nodes, edges, and state.', 'word_count': 8}
```

---

## 4. TypeScript Implementation
> **Setup:** Uses deterministic stubs and `MemorySaver`; see [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md) for swappable model interfaces.

```typescript
import {
  Annotation,
  StateGraph,
  START,
  END,
  entrypoint,
  task,
  MemorySaver,
} from "@langchain/langgraph";

// 1. Graph API (StateGraph)
const DraftState = Annotation.Root({
  topic: Annotation<string>(),
  draft: Annotation<string>(),
  wordCount: Annotation<number>(),
});

const makeDraft = (state: typeof DraftState.State) => ({
  draft: `Brief overview of ${state.topic}: nodes, edges, and state.`,
});

const countWords = (state: typeof DraftState.State) => ({
  wordCount: state.draft.split(/\s+/).length,
});

const graphApp = new StateGraph(DraftState)
  .addNode("makeDraft", makeDraft)
  .addNode("countWords", countWords)
  .addEdge(START, "makeDraft")
  .addEdge("makeDraft", "countWords")
  .addEdge("countWords", END)
  .compile();

// 2. Functional API (entrypoint + task)
const generateDraft = task("generateDraft", async (topic: string) => {
  return `Brief overview of ${topic}: nodes, edges, and state.`;
});

const computeWordCount = task("computeWordCount", async (text: string) => {
  return text.split(/\s+/).length;
});

const functionalApp = entrypoint(
  { name: "functionalApp", checkpointer: new MemorySaver() },
  async (topic: string) => {
    const draft = await generateDraft(topic);
    const wordCount = await computeWordCount(draft);
    return { topic, draft, wordCount };
  }
);

const gRes = await graphApp.invoke({ topic: "LangGraph" });
const fRes = await functionalApp.invoke("LangGraph", {
  configurable: { thread_id: "fn-1" },
});
console.log("Graph API:", gRes);
console.log("Functional API:", fRes);
```

**Observed Output (TypeScript, scratch-verified):**
```text
Graph API: {
  topic: 'LangGraph',
  draft: 'Brief overview of LangGraph: nodes, edges, and state.',
  wordCount: 8
}
Functional API: {
  topic: 'LangGraph',
  draft: 'Brief overview of LangGraph: nodes, edges, and state.',
  wordCount: 8
}
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Graph API Import** | `from langgraph.graph import StateGraph, START, END` | `import { StateGraph, START, END } from "@langchain/langgraph"` | Full parity |
| **Functional API Import** | `from langgraph.func import entrypoint, task` | `import { entrypoint, task } from "@langchain/langgraph"` | TS exports both from root package |
| **Task Invocation** | Returns a future: `generate_draft(x).result()` | Returns a Promise: `await generateDraft(x)` | Forgetting `.result()` in Python passes a future object instead of the value |
| **Checkpointer Class** | `InMemorySaver` (`langgraph.checkpoint.memory`) | `MemorySaver` (`@langchain/langgraph`) | Naming difference only; same role |
| **Feature Parity** | Full | Full | Both support `entrypoint.final` / `entrypoint.final` & `interrupt()` |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Keep LLM calls, retrievers, and external tools behind a `Protocol` (Python) or `interface` (TypeScript) injected into nodes or `@task` / `task` functions rather than hard-coding SDK clients inside graph definitions.
- **Task-Level Caching & Side Effects:** In the Functional API, `@task` / `task` results are persisted by the checkpointer on the first run and replayed from the checkpoint on resume (e.g., after `interrupt()`), preventing duplicate LLM calls. For cross-thread response caching or async post-processing (evaluations, trace export), use Redis caches and Redis-backed queues.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Calling non-deterministic or side-effecting code directly inside `@entrypoint` without `@task` | Both | Side effect re-runs on `Command(resume=...)` because the entrypoint replays from the start | Wrap LLM calls, DB writes, and random/time reads inside `@task` / `task` |
| Forgetting `.result()` on a Python `@task` call | Python | Downstream code receives a `SyncAsyncFuture` instead of the return value | Always call `.result()` (or `await` in async entrypoints) |
| Passing non-serializable objects (DB pools, sockets) into `@task` arguments or returns | Both | Checkpointer serialization fails at runtime | Pass IDs/DTOs; enforce `LANGGRAPH_STRICT_MSGPACK=true` in production |
| Choosing `StateGraph` for a simple linear 2-step script | Both | Unnecessary state-schema and edge boilerplate | Use Functional API or plain SDK/LCEL when no graph topology is needed |

---

## 8. When to Use (and When NOT to Use)
- **Use Graph API (`StateGraph`) When:** You need explicit multi-agent topologies, parallel fan-out/fan-in supersteps, visualizable state machines, or shared state channels with custom reducers.
- **Use Functional API (`entrypoint`/`task`) When:** You already have procedural `if`/`for`/`async` logic and want LangGraph persistence, `interrupt()`/resume, and streaming without refactoring into nodes and edges.
- **Avoid Both When:** A single stateless LLM call with structured output suffices—use a direct model call instead.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] What is the core difference between LangGraph's Graph API and Functional API?</summary>

- **Concise Answer:** The Graph API (`StateGraph`) models workflows declaratively as nodes, edges, and a shared state schema, while the Functional API (`@entrypoint`/`@task`) uses standard imperative control flow (`if`, `for`, `await`) with checkpointed task boundaries.
- **Go Deeper:** Both compile onto the same Pregel-inspired persistence and streaming runtime, so both support `checkpointer`, `interrupt()`, `Command(resume=...)`, and streaming.
- **Common Trap:** Assuming the Functional API lacks checkpointing or human-in-the-loop support—it has full parity as long as a checkpointer is passed to `@entrypoint` / `entrypoint`.
</details>

<details>
<summary>2. [Intermediate] Why must side effects inside an `@entrypoint` be wrapped in `@task`?</summary>

- **Concise Answer:** When a workflow resumes from an `interrupt()` via `Command(resume=...)`, LangGraph re-executes the entrypoint (or interrupted node) from its start; `@task` results are memoized in the checkpointer so completed tasks are skipped on replay.
- **Go Deeper:** Unwrapped side effects (like charging a card or sending an email) would execute twice on resume. Wrapping them in `@task` / `task` ensures at-most-once execution per thread checkpoint.
- **Common Trap:** Placing an `http.post()` or `llm.invoke()` directly in the entrypoint body before `interrupt()`.
</details>

<details>
<summary>3. [Advanced] When would you migrate a Functional API workflow to `StateGraph`?</summary>

- **Concise Answer:** Migrate when the workflow grows into a multi-actor system needing shared reducers, dynamic `Send` fan-out/fan-in across heterogeneous nodes, or graph-level inspection/visualization in LangGraph Studio.
- **Go Deeper:** `StateGraph` also makes state transitions auditable per superstep via `stream_mode="updates"` and `get_state_history()`, which is cleaner than inspecting a single monolithic entrypoint frame when debugging complex cycles.
- **Common Trap:** Rewriting everything into `StateGraph` prematurely when a 30-line `entrypoint` with 3 `task`s is easier to maintain and test.
</details>

---

## 10. Further Reading
- [LangGraph Python Docs](https://langchain-ai.github.io/langgraph/)
- [LangGraph JS/TS Docs](https://langchain-ai.github.io/langgraphjs/)
- [LangChain & LangGraph Documentation](https://docs.langchain.com/)

---

**Navigation:** [Prev: Setup Module](../00-setup/README.md) | [Module Index](./README.md) | [Next: State Schemas](./01-state-schemas.md)
