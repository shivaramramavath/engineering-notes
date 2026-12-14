# Conditional Edges and Loops (Dual-Language Framework Note)

> Implement dynamic branching and bounded retry/refinement cycles using `add_conditional_edges`, pure routing functions, and explicit `recursion_limit` / `recursionLimit` guards in Python and TypeScript.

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
- **What It Is:** `add_conditional_edges(source, path_fn, path_map)` (`addConditionalEdges` in TS) evaluates a pure **routing function** after `source` completes, using the updated state to pick the next node (or `END`). Because edges can point back to an earlier node, conditional edges are the classic way to build **agentic loops** (generate -> evaluate -> retry or finish).
- **Why It Exists:** Real LLM workflows—tool-calling loops, RAG self-correction, and evaluator-optimizer refinement—require cycles that terminate based on quality thresholds or bounded retry counts rather than fixed linear pipelines.
- **Setup Reference:** Provider interfaces, fake/mock models, and env setup live once in [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

---

## 2. Architecture & Flow

```mermaid
flowchart TD
    S(("START")) --> W["write_draft"]
    W --> E["evaluate_draft"]
    E --> R{"route_after_eval"}
    R -->|"retry (score < 8 and attempts < 3)"| W
    R -->|"done (score >= 8 or attempts >= 3)"| EndNode(("END"))
```

---

## 3. Python Implementation
> **Setup:** Uses deterministic draft/eval functions and explicit `recursion_limit`; see [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

```python
from typing import Literal, TypedDict
from langgraph.graph import StateGraph, START, END


class LoopState(TypedDict):
    topic: str
    draft: str
    attempts: int
    score: int


def write_draft(state: LoopState) -> dict:
    attempt = state["attempts"] + 1
    draft = f"{state['topic']} v{attempt}" + (" [detailed]" if attempt >= 3 else "")
    return {"draft": draft, "attempts": attempt}


def evaluate_draft(state: LoopState) -> dict:
    # Deterministic rubric: hits passing score (8) on attempt 2
    score = 4 + state["attempts"] * 2
    if score > 10:
        score = 10
    return {"score": score}


def route_after_eval(state: LoopState) -> Literal["retry", "done"]:
    if state["score"] >= 8 or state["attempts"] >= 3:
        return "done"
    return "retry"


app = (
    StateGraph(LoopState)
    .add_node("write_draft", write_draft)
    .add_node("evaluate_draft", evaluate_draft)
    .add_edge(START, "write_draft")
    .add_edge("write_draft", "evaluate_draft")
    .add_conditional_edges(
        "evaluate_draft",
        route_after_eval,
        {"retry": "write_draft", "done": END},
    )
    .compile()
)

if __name__ == "__main__":
    result = app.invoke(
        {"topic": "Conditional routing", "draft": "", "attempts": 0, "score": 0},
        config={"recursion_limit": 12},
    )
    print("Final state:", result)
```

**Observed Output (Python, scratch-verified):**
```text
Final state: {'topic': 'Conditional routing', 'draft': 'Conditional routing v2', 'attempts': 2, 'score': 8}
```

---

## 4. TypeScript Implementation
> **Setup:** Uses deterministic draft/eval functions and explicit `recursionLimit`; see [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

```typescript
import { Annotation, StateGraph, START, END } from "@langchain/langgraph";

const LoopState = Annotation.Root({
  topic: Annotation<string>(),
  draft: Annotation<string>(),
  attempts: Annotation<number>(),
  score: Annotation<number>(),
});

const writeDraft = (state: typeof LoopState.State) => {
  const attempts = state.attempts + 1;
  const draft =
    `${state.topic} v${attempts}` + (attempts >= 3 ? " [detailed]" : "");
  return { draft, attempts };
};

const evaluateDraft = (state: typeof LoopState.State) => {
  const score = Math.min(10, 4 + state.attempts * 2);
  return { score };
};

const routeAfterEval = (state: typeof LoopState.State): "retry" | "done" => {
  if (state.score >= 8 || state.attempts >= 3) {
    return "done";
  }
  return "retry";
};

const app = new StateGraph(LoopState)
  .addNode("writeDraft", writeDraft)
  .addNode("evaluateDraft", evaluateDraft)
  .addEdge(START, "writeDraft")
  .addEdge("writeDraft", "evaluateDraft")
  .addConditionalEdges("evaluateDraft", routeAfterEval, {
    retry: "writeDraft",
    done: END,
  })
  .compile();

const result = await app.invoke(
  { topic: "Conditional routing", draft: "", attempts: 0, score: 0 },
  { recursionLimit: 12 }
);
console.log("Final state:", result);
```

**Observed Output (TypeScript, scratch-verified):**
```text
Final state: {
  topic: 'Conditional routing',
  draft: 'Conditional routing v2',
  attempts: 2,
  score: 8
}
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Method Name** | `.add_conditional_edges(src, fn, map)` | `.addConditionalEdges(src, fn, map)` | Full parity |
| **Path Map Requirement** | Optional if `fn` returns `Literal[...]` node names, recommended for clarity | Optional if `fn` returns union of node names, recommended for clarity | Providing explicit `path_map` enables accurate Mermaid diagram rendering |
| **Recursion Guard** | `config={"recursion_limit": 12}` | `{ recursionLimit: 12 }` | Default is `25` in both; always set explicitly on cyclic graphs |
| **Multi-Branch Return** | Routing function can return `list[str]` for parallel conditional fan-out | Routing function can return `string[]` for parallel conditional fan-out | Full parity |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Keep the evaluator LLM/scorer behind a `Protocol` (Python) or `interface` (TypeScript) inside `evaluate_draft`, and keep `route_after_eval` a **pure, side-effect-free function** over `state` so routing can be unit-tested in milliseconds without any LLM calls.
- **Caching & Cost Control:** Bound every cycle with both a domain counter (`attempts >= 3`) and `recursion_limit` / `recursionLimit` to prevent runaway token spend. Offload async evaluation logging to a Redis queue.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Trying to mutate/update state inside the routing function | Both | Routing functions cannot return state updates; changes are ignored or cause type errors | Update `attempts` or `score` in a node, or use `Command(update=..., goto=...)` |
| Missing `attempts >= max_attempts` termination condition | Both | Graph loops until `GraphRecursionError` crashes the request | Always include a deterministic exit condition + explicit `recursion_limit` |
| Omitting `path_map` and `Literal[...]` return annotations | Python | `draw_mermaid()` cannot infer all possible edges from `evaluate_draft` | Pass an explicit `path_map` dict (`{"retry": "write_draft", "done": END}`) |
| Returning a key from `route_after_eval` not present in `path_map` | Both | Runtime `ValueError` / routing error when that branch is taken | Type the return as `Literal["retry", "done"]` / `"retry" | "done"` |

---

## 8. When to Use (and When NOT to Use)
- **Use `add_conditional_edges` When:** Routing logic depends only on current state and you want the routing table (`path_map`) declared centrally on the graph builder.
- **Use `Command(update=..., goto=...)` Instead When:** A node needs to **both** update state and decide the next node in one atomic step (covered in [`05-command-and-send.md`](./05-command-and-send.md)).

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Can a conditional edge's routing function update the graph state?</summary>

- **Concise Answer:** No. A routing function only reads state and returns a destination key (or list of keys / `Send` objects). If you need to update state and route in the same step, return `Command(update=..., goto=...)` from a node instead.
- **Go Deeper:** Keeping routing functions pure makes graph topology inspectable and trivial to unit-test.
- **Common Trap:** Trying to increment `state["attempts"] += 1` inside `route_after_eval`—the increment is never persisted to the next superstep.
</details>

<details>
<summary>2. [Intermediate] Why should you pass a `path_map` to `add_conditional_edges` even when the routing function returns node names directly?</summary>

- **Concise Answer:** An explicit `path_map` (or `Literal[...]` type hint in Python) lets LangGraph statically validate targets and render accurate edges in `get_graph().draw_mermaid()`.
- **Go Deeper:** It also decouples domain routing decisions (`"retry"`, `"done"`) from concrete node names, making refactors safer.
- **Common Trap:** Returning `"END"` (string) instead of the `END` sentinel (`"__end__"`) when omitting `path_map`.
</details>

<details>
<summary>3. [Advanced] How does `recursion_limit` interact with a bounded retry loop?</summary>

- **Concise Answer:** `recursion_limit` counts total supersteps (default `25`), not loop iterations. A 2-node loop (`write_draft -> evaluate_draft`) consumes 2 supersteps per iteration, so 3 iterations consume 6+ supersteps.
- **Go Deeper:** Always size `recursion_limit` to `(nodes_per_iteration * max_iterations) + overhead`, and handle graceful termination via `RemainingSteps` or an explicit `attempts` guard before hitting `GraphRecursionError`.
- **Common Trap:** Setting `recursion_limit=3` for a 3-attempt loop and hitting `GraphRecursionError` on attempt 2.
</details>

---

## 10. Further Reading
- [LangGraph Python Docs](https://langchain-ai.github.io/langgraph/)
- [LangGraph JS/TS Docs](https://langchain-ai.github.io/langgraphjs/)
- [LangChain & LangGraph Documentation](https://docs.langchain.com/)

---

**Navigation:** [Prev: Nodes and Edges](./03-nodes-and-edges.md) | [Module Index](./README.md) | [Next: Command and Send](./05-command-and-send.md)
