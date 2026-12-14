# Subgraphs & State Mapping (Dual-Language Framework Note)

> Compose modular LangGraph workflows by embedding compiled child graphs directly when state schemas are shared, or behind thin wrapper nodes when subgraphs own private internal state.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangGraph (`langgraph 1.3.3` / `@langchain/langgraph 1.8.0`) |
| **Level** | Intermediate |
| **Prerequisites** | [`../01-core/README.md`](../01-core/README.md), [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md) |
| **Time to Read** | 15–20 minutes |
| **Status** | Complete |
| **Python Baseline** | `langgraph 1.3.3`, Python `3.14.0` |
| **TypeScript Baseline** | `@langchain/langgraph ^1.8.0`, Node `v24.11.1` |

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
- **What It Is:** A subgraph is a compiled `StateGraph` added as a node inside a parent `StateGraph`.
- **Two Integration Modes:**
  1. **Shared State Schema:** Parent and child share keys (e.g., `text`, `summary`, `trace`). You pass the compiled subgraph directly to `add_node("summarizer", child)` / `.addNode("summarizer", child)`. LangGraph automatically propagates checkpointer persistence and streaming events into the child.
  2. **Private Subgraph Schema + Wrapper Node:** The child graph defines private keys (e.g., `raw_text`, `token_count`, `score`) that should not pollute parent state. A wrapper node translates parent state -> child input, invokes the compiled child, and maps child output -> parent state updates.
- **Why It Exists:** Large agentic systems become unreadable as a single flat graph. Subgraphs let teams develop, unit-test, and version specialized pipelines independently while keeping parent state minimal and serializable.
- **Setup Reference:** Provider interfaces, fake/mock models, and environment setup live once in [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

---

## 2. Architecture & Flow

```mermaid
flowchart LR
    S((START)) --> Sum["summarizer (Shared Schema Subgraph)"]
    subgraph SharedChild["Shared State Subgraph"]
        SumNode["summarize"]
    end
    Sum --> Wrap["scorer (Wrapper Node)"]
    subgraph PrivateChild["Private Schema Subgraph"]
        Tok["count_tokens"] --> Score["compute_score"]
    end
    Wrap -. "maps Parent -> Private -> Parent" .-> Tok
    Wrap --> E((END))
```

---

## 3. Python Implementation
> **Setup:** Uses standard `StateGraph` primitives; swap any LLM call behind `ChatProvider` from [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

```python
from typing import Annotated, TypedDict
import operator
from langgraph.graph import StateGraph, START, END


# 1. Shared state schema (parent & child share keys directly)
class ParentState(TypedDict):
    text: str
    summary: str
    quality_score: float
    trace: Annotated[list[str], operator.add]


def build_shared_summarizer():
    sub = StateGraph(ParentState)

    def summarize_node(state: ParentState) -> dict:
        words = state["text"].split()
        short = " ".join(words[:6]) + ("..." if len(words) > 6 else "")
        return {"summary": short, "trace": ["shared_sub:summarize"]}

    sub.add_node("summarize", summarize_node)
    sub.add_edge(START, "summarize")
    sub.add_edge("summarize", END)
    return sub.compile()


# 2. Private subgraph schema (isolated keys, mapped via wrapper node)
class ScoringPrivateState(TypedDict):
    raw_text: str
    token_count: int
    score: float


def build_private_scorer():
    sub = StateGraph(ScoringPrivateState)

    def count_tokens(state: ScoringPrivateState) -> dict:
        return {"token_count": len(state["raw_text"].split())}

    def compute_score(state: ScoringPrivateState) -> dict:
        score = min(1.0, round(state["token_count"] / 10.0, 2))
        return {"score": score}

    sub.add_node("count_tokens", count_tokens)
    sub.add_node("compute_score", compute_score)
    sub.add_edge(START, "count_tokens")
    sub.add_edge("count_tokens", "compute_score")
    sub.add_edge("compute_score", END)
    return sub.compile()


def build_parent_graph():
    shared_summarizer = build_shared_summarizer()
    private_scorer = build_private_scorer()

    def scorer_wrapper(state: ParentState) -> dict:
        # Map parent state -> private subgraph input
        sub_out = private_scorer.invoke({"raw_text": state["text"]})
        # Map private subgraph output -> parent state
        return {
            "quality_score": sub_out["score"],
            "trace": [f"wrapper:scorer(tokens={sub_out['token_count']})"],
        }

    parent = StateGraph(ParentState)
    parent.add_node("summarizer", shared_summarizer)
    parent.add_node("scorer", scorer_wrapper)
    parent.add_edge(START, "summarizer")
    parent.add_edge("summarizer", "scorer")
    parent.add_edge("scorer", END)
    return parent.compile()


if __name__ == "__main__":
    graph = build_parent_graph()
    result = graph.invoke(
        {
            "text": "LangGraph subgraphs isolate private state behind clean wrapper boundaries",
            "summary": "",
            "quality_score": 0.0,
            "trace": [],
        }
    )
    print("summary:", result["summary"])
    print("quality_score:", result["quality_score"])
    print("trace:", result["trace"])
```

**Observed Output (Python, scratch-verified):**
```text
summary: LangGraph subgraphs isolate private state behind...
quality_score: 0.9
trace: ['shared_sub:summarize', 'wrapper:scorer(tokens=9)']
```

---

## 4. TypeScript Implementation
> **Setup:** Equivalent `Annotation.Root` schemas; run with Node 22+ `--experimental-strip-types` or `tsc`.

```typescript
import { Annotation, StateGraph, START, END } from "@langchain/langgraph";

// 1. Shared state schema (parent & child share keys directly)
const ParentState = Annotation.Root({
  text: Annotation<string>(),
  summary: Annotation<string>(),
  qualityScore: Annotation<number>(),
  trace: Annotation<string[]>({
    reducer: (prev, next) => prev.concat(next),
    default: () => [],
  }),
});

function buildSharedSummarizer() {
  return new StateGraph(ParentState)
    .addNode("summarize", (state) => {
      const words = state.text.split(/\s+/);
      const short =
        words.slice(0, 6).join(" ") + (words.length > 6 ? "..." : "");
      return { summary: short, trace: ["shared_sub:summarize"] };
    })
    .addEdge(START, "summarize")
    .addEdge("summarize", END)
    .compile();
}

// 2. Private subgraph schema (isolated keys, mapped via wrapper node)
const ScoringPrivateState = Annotation.Root({
  rawText: Annotation<string>(),
  tokenCount: Annotation<number>(),
  score: Annotation<number>(),
});

function buildPrivateScorer() {
  return new StateGraph(ScoringPrivateState)
    .addNode("countTokens", (state) => ({
      tokenCount: state.rawText.trim().split(/\s+/).length,
    }))
    .addNode("computeScore", (state) => ({
      score: Math.min(1.0, Number((state.tokenCount / 10).toFixed(2))),
    }))
    .addEdge(START, "countTokens")
    .addEdge("countTokens", "computeScore")
    .addEdge("computeScore", END)
    .compile();
}

function buildParentGraph() {
  const sharedSummarizer = buildSharedSummarizer();
  const privateScorer = buildPrivateScorer();

  const scorerWrapper = async (state: typeof ParentState.State) => {
    const subOut = await privateScorer.invoke({ rawText: state.text });
    return {
      qualityScore: subOut.score,
      trace: [`wrapper:scorer(tokens=${subOut.tokenCount})`],
    };
  };

  return new StateGraph(ParentState)
    .addNode("summarizer", sharedSummarizer)
    .addNode("scorer", scorerWrapper)
    .addEdge(START, "summarizer")
    .addEdge("summarizer", "scorer")
    .addEdge("scorer", END)
    .compile();
}

const graph = buildParentGraph();
const result = await graph.invoke({
  text: "LangGraph subgraphs isolate private state behind clean wrapper boundaries",
  summary: "",
  qualityScore: 0,
  trace: [],
});
console.log("summary:", result.summary);
console.log("qualityScore:", result.qualityScore);
console.log("trace:", result.trace);
```

**Observed Output (TypeScript, scratch-verified):**
```text
summary: LangGraph subgraphs isolate private state behind...
qualityScore: 0.9
trace: [ 'shared_sub:summarize', 'wrapper:scorer(tokens=9)' ]
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **State Definition** | `TypedDict` / Pydantic `BaseModel` | `Annotation.Root({...})` / Zod | TS reducers are inline `{ reducer, default }`; Python uses `Annotated[T, reducer]`. |
| **Subgraph Invocation** | `sub.invoke(...)` (sync) or `await sub.ainvoke(...)` | `await sub.invoke(...)` (always async) | TS wrapper nodes must be `async` when calling `sub.invoke`. |
| **Streaming Subgraphs** | `graph.stream(..., subgraphs=True)` | `graph.stream(..., { subgraphs: true })` | Direct `add_node` subgraphs stream automatically; wrapper-invoked subgraphs require `subgraphs=True` + shared config propagation. |
| **Feature Parity** | Full | Full | Both support shared-state `add_node` and private-state wrapper nodes. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Expose compiled subgraphs behind factory functions (`build_shared_summarizer()`, `build_private_scorer()`) that accept `ChatProvider` or `Retriever` interfaces rather than instantiating models inside nodes.
- **Checkpointer & Serialization:** Compile only the **top-level** parent graph with a checkpointer when subgraphs are stateless or use shared state—LangGraph propagates checkpoint namespaces automatically. Keep all state fields JSON/msgpack-serializable and enable `LANGGRAPH_STRICT_MSGPACK=true` in production.
- **Caching:** Attach `CachePolicy` to expensive deterministic subgraphs or cache model/embedding calls in Redis at the provider boundary.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Returning full parent state from a shared-schema subgraph | Both | Reducers like `operator.add` / `concat` duplicate existing list items | Return **only** the delta keys updated by the subgraph node. |
| Passing a checkpointer to both parent and child unnecessarily | Both | Confusing checkpoint isolation or unexpected state reuse across runs | Compile child with `checkpointer=None` (default) unless the child explicitly needs independent cross-thread memory. |
| Calling `interrupt()` inside a wrapper-invoked subgraph without idempotency | Both | On `Command(resume=...)`, the wrapper node **re-executes from its start**, re-running pre-interrupt code | Wrap side effects before `interrupt()` in `@task` / `task`, or attach the subgraph directly via `add_node` with shared state. |
| Leaking private intermediate keys into `ParentState` | Both | Bloated checkpoints and accidental key collisions | Use a private `ScoringPrivateState` + wrapper node to project only `quality_score`. |

---

## 8. When to Use (and When NOT to Use)
- **Use When:**
  - A workflow has distinct domain phases (research, scoring, compliance) owned by different teams or tested independently.
  - You want to prevent intermediate scratchpad keys from polluting the parent state.
- **Avoid / Simplify When:**
  - A single node function or linear 2-step chain suffices—extra subgraphs add indirection without clarity.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] What is the difference between adding a compiled subgraph directly to `add_node` vs calling it inside a wrapper node?</summary>

- **Concise Answer:** Direct `add_node("child", compiled_sub)` requires at least one shared state key between parent and child and automatically propagates checkpointers and `subgraphs=True` streaming. A wrapper node lets parent and child have completely disjoint schemas by translating inputs/outputs explicitly.
- **Go Deeper:** Direct `add_node` also preserves LangGraph's step-level resumability across `interrupt()` inside the child without re-invoking a wrapper function from scratch.
- **Common Trap:** Returning the entire `state` dict from a shared-schema subgraph node, which causes list reducers (`operator.add`) to double-append existing items.
</details>

<details>
<summary>2. [Intermediate] How does `interrupt()` + `Command(resume=...)` behave when used inside a subgraph?</summary>

- **Concise Answer:** When resumed with `Command(resume=...)`, the interrupted node **re-executes from its start**. If the subgraph was added directly via `add_node`, only the interrupted child node re-executes; if invoked inside a wrapper node, the wrapper node re-executes from its start.
- **Go Deeper:** Never place non-idempotent side effects (e.g., charging a card, sending an email) before `interrupt()` without wrapping them in `@task` / `task` or using idempotency keys.
- **Common Trap:** Compiling a child subgraph with its own `InMemorySaver` when the parent already has a checkpointer, expecting them to share the same `thread_id` namespace automatically.
</details>

<details>
<summary>3. [Advanced] How do you keep subgraph state clean and safe for production checkpointing?</summary>

- **Concise Answer:** Keep state strictly JSON/msgpack-serializable (primitives, lists, dicts, LangChain messages), strip large raw payloads inside wrapper nodes, and set `LANGGRAPH_STRICT_MSGPACK=true`.
- **Go Deeper:** Never store DB connections, HTTP clients, or API keys in state; inject them via closures/factories or `RunnableConfig["configurable"]`.
- **Common Trap:** Storing raw embeddings or multi-megabyte HTML documents in parent state instead of keeping them in a private subgraph or external store referenced by ID.
</details>

---

## 10. Further Reading
- [LangGraph Python Docs](https://langchain-ai.github.io/langgraph/)
- [LangGraph JS/TS Docs](https://langchain-ai.github.io/langgraphjs/)
- [LangChain / LangGraph Docs](https://docs.langchain.com/)

---

**Navigation:** [Prev: Module Index](./README.md) | [Module Index](./README.md) | [Next: Supervisor Multi-Agent](./01-supervisor-multi-agent.md)
