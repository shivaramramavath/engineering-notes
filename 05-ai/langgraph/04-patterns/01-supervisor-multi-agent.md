# Supervisor Multi-Agent (Dual-Language Framework Note)

> Coordinate specialized worker nodes from a central `supervisor` node using `Command(goto=..., update=...)` (`new Command({ goto, update })` in TypeScript) with explicit `recursion_limit` bounds.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangGraph (`langgraph 1.3.3` / `@langchain/langgraph 1.8.0`) |
| **Level** | Intermediate |
| **Prerequisites** | [`./00-subgraphs-and-state-mapping.md`](./00-subgraphs-and-state-mapping.md), [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md) |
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
- **What It Is:** A hub-and-spoke multi-agent architecture where a central `supervisor` node inspects shared state, decides which worker (`researcher`, `writer`, or `END`) runs next, and updates state in a single `Command(goto=..., update=...)` return value. Workers complete their task and return `Command(goto="supervisor", update=...)`.
- **Why It Exists:** Separating routing logic (`supervisor`) from domain execution (`researcher`, `writer`) keeps each worker focused, allows dynamic multi-step plans, and eliminates separate conditional-edge boilerplate.
- **Bounded Execution:** Because `supervisor <-> worker` forms a cycle, always enforce **both** an in-state `step_count` guard and LangGraph's `recursion_limit` / `recursionLimit` config.
- **Setup Reference:** Provider interfaces and fake models live in [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

---

## 2. Architecture & Flow

```mermaid
flowchart TD
    S((START)) --> Sup["supervisor<br/>Command(goto, update)"]
    Sup -- "goto='researcher'" --> Res["researcher<br/>Command(goto='supervisor')"]
    Sup -- "goto='writer'" --> Wri["writer<br/>Command(goto='supervisor')"]
    Res --> Sup
    Wri --> Sup
    Sup -- "goto=END / step >= max" --> E((END))
```

---

## 3. Python Implementation
> **Setup:** Injects `SupervisorRouter` (`Protocol`) with a deterministic `FakeSupervisorRouter` stub—no hardcoded model IDs.

```python
from typing import Annotated, Literal, Protocol, TypedDict
import operator
from langgraph.graph import StateGraph, START, END
from langgraph.types import Command


class SupervisorRouter(Protocol):
    def decide(self, task: str, facts: list[str], draft: str, step: int) -> str: ...


class FakeSupervisorRouter:
    """Deterministic stub simulating supervisor LLM routing."""

    def decide(self, task: str, facts: list[str], draft: str, step: int) -> str:
        if step >= 4:
            return "FINISH"
        if not facts:
            return "researcher"
        if not draft:
            return "writer"
        return "FINISH"


class TeamState(TypedDict):
    task: str
    facts: Annotated[list[str], operator.add]
    draft: str
    step_count: int
    trace: Annotated[list[str], operator.add]


def build_supervisor_graph(router: SupervisorRouter):
    def supervisor(
        state: TeamState,
    ) -> Command[Literal["researcher", "writer", "__end__"]]:
        nxt = router.decide(
            state["task"], state["facts"], state["draft"], state["step_count"]
        )
        goto: Literal["researcher", "writer", "__end__"] = (
            END if nxt == "FINISH" else nxt  # type: ignore[assignment]
        )
        return Command(
            goto=goto,
            update={
                "step_count": state["step_count"] + 1,
                "trace": [f"supervisor->{nxt}"],
            },
        )

    def researcher(state: TeamState) -> Command[Literal["supervisor"]]:
        fact = f"Fact for '{state['task']}': LangGraph Command combines state update + routing."
        return Command(
            goto="supervisor",
            update={"facts": [fact], "trace": ["researcher:done"]},
        )

    def writer(state: TeamState) -> Command[Literal["supervisor"]]:
        draft = f"Brief on {state['task']}: " + " ".join(state["facts"])
        return Command(
            goto="supervisor",
            update={"draft": draft, "trace": ["writer:done"]},
        )

    builder = StateGraph(TeamState)
    builder.add_node("supervisor", supervisor)
    builder.add_node("researcher", researcher)
    builder.add_node("writer", writer)
    builder.add_edge(START, "supervisor")
    return builder.compile()


if __name__ == "__main__":
    graph = build_supervisor_graph(FakeSupervisorRouter())
    out = graph.invoke(
        {"task": "Command routing", "facts": [], "draft": "", "step_count": 0, "trace": []},
        config={"recursion_limit": 10},
    )
    print("draft:", out["draft"])
    print("steps:", out["step_count"])
    print("trace:", out["trace"])
```

**Observed Output (Python, scratch-verified):**
```text
draft: Brief on Command routing: Fact for 'Command routing': LangGraph Command combines state update + routing.
steps: 3
trace: ['supervisor->researcher', 'researcher:done', 'supervisor->writer', 'writer:done', 'supervisor->FINISH']
```

---

## 4. TypeScript Implementation
> **Setup:** Uses `new Command({ goto, update })` and explicit `{ ends: [...] }` metadata on nodes for graph validation and visualization.

```typescript
import { Annotation, Command, StateGraph, START, END } from "@langchain/langgraph";

interface SupervisorRouter {
  decide(task: string, facts: string[], draft: string, step: number): string;
}

class FakeSupervisorRouter implements SupervisorRouter {
  decide(_task: string, facts: string[], draft: string, step: number): string {
    if (step >= 4) return "FINISH";
    if (facts.length === 0) return "researcher";
    if (!draft) return "writer";
    return "FINISH";
  }
}

const TeamState = Annotation.Root({
  task: Annotation<string>(),
  facts: Annotation<string[]>({
    reducer: (prev, next) => prev.concat(next),
    default: () => [],
  }),
  draft: Annotation<string>(),
  stepCount: Annotation<number>(),
  trace: Annotation<string[]>({
    reducer: (prev, next) => prev.concat(next),
    default: () => [],
  }),
});

function buildSupervisorGraph(router: SupervisorRouter) {
  const supervisor = (state: typeof TeamState.State) => {
    const nxt = router.decide(state.task, state.facts, state.draft, state.stepCount);
    const goto = nxt === "FINISH" ? END : nxt;
    return new Command({
      goto,
      update: {
        stepCount: state.stepCount + 1,
        trace: [`supervisor->${nxt}`],
      },
    });
  };

  const researcher = (state: typeof TeamState.State) => {
    const fact = `Fact for '${state.task}': LangGraph Command combines state update + routing.`;
    return new Command({
      goto: "supervisor",
      update: { facts: [fact], trace: ["researcher:done"] },
    });
  };

  const writer = (state: typeof TeamState.State) => {
    const draft = `Brief on ${state.task}: ${state.facts.join(" ")}`;
    return new Command({
      goto: "supervisor",
      update: { draft, trace: ["writer:done"] },
    });
  };

  return new StateGraph(TeamState)
    .addNode("supervisor", supervisor, { ends: ["researcher", "writer", END] })
    .addNode("researcher", researcher, { ends: ["supervisor"] })
    .addNode("writer", writer, { ends: ["supervisor"] })
    .addEdge(START, "supervisor")
    .compile();
}

const graph = buildSupervisorGraph(new FakeSupervisorRouter());
const out = await graph.invoke(
  { task: "Command routing", facts: [], draft: "", stepCount: 0, trace: [] },
  { recursionLimit: 10 }
);
console.log("draft:", out.draft);
console.log("steps:", out.stepCount);
console.log("trace:", out.trace);
```

**Observed Output (TypeScript, scratch-verified):**
```text
draft: Brief on Command routing: Fact for 'Command routing': LangGraph Command combines state update + routing.
steps: 3
trace: [
  'supervisor->researcher',
  'researcher:done',
  'supervisor->writer',
  'writer:done',
  'supervisor->FINISH'
]
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Allowed Targets Hint** | Return type `Command[Literal["researcher", "writer", "__end__"]]` | `.addNode("supervisor", fn, { ends: ["researcher", "writer", END] })` | TS requires `{ ends: [...] }` on `addNode` for static graph rendering and validation; Python reads the `Command[Literal[...]]` type hint. |
| **Recursion Config Key** | `config={"recursion_limit": 10}` | `{ recursionLimit: 10 }` | Snake case in Python vs camelCase in TS. |
| **Command Constructor** | `Command(goto=..., update=...)` | `new Command({ goto, update })` | Identical runtime semantics. |
| **Feature Parity** | Full | Full | Both support dynamic `Command` routing + state updates in one atomic step. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Keep the supervisor's routing decision behind `SupervisorRouter` (`Protocol` / `interface`). In production, swap `FakeSupervisorRouter` for a structured-output LLM adapter (`with_structured_output` / `withStructuredOutput`) configured via `MODEL_NAME`.
- **Checkpointing & Serialization:** When attaching a checkpointer (`SqliteSaver`, `PostgresSaver`) for long-running supervisor loops or `interrupt()` approval gates, keep `TeamState` JSON/msgpack-serializable and set `LANGGRAPH_STRICT_MSGPACK=true`.
- **Async Offloading:** Push trace exports and evaluation scoring onto Redis-backed queues rather than blocking the `supervisor` node.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Omitting `recursion_limit` / `recursionLimit` | Both | Infinite `supervisor <-> worker` loop if the LLM keeps picking the same worker | Always pass `recursion_limit` / `recursionLimit` AND enforce an in-state `step_count` cap that forces `END`. |
| Mixing `add_edge("supervisor", "worker")` with `Command(goto=...)` | Both | Duplicate or unintended node execution | Let `Command` own the outgoing transitions; only wire `START -> supervisor`. |
| Omitting `{ ends: [...] }` in TS | TypeScript | Graph visualization/Mermaid export misses dynamic `Command` edges | Always declare `{ ends: [...] }` on nodes returning `Command`. |
| Putting non-idempotent side effects before `interrupt()` in a worker | Both | Resuming via `Command(resume=...)` re-executes the worker from its start, duplicating side effects | Wrap side effects in `@task` / `task` or guard with idempotency keys. |

---

## 8. When to Use (and When NOT to Use)
- **Use When:**
  - Multiple specialized workers share a central goal and the next worker depends on intermediate results.
  - You want centralized observability, budgeting (`step_count`), and policy enforcement in one node.
- **Avoid / Simplify When:**
  - The execution order is always fixed (`researcher -> writer`): use static `add_edge` instead of a supervisor LLM call.
  - Agents need direct back-and-forth without central mediation: use a Swarm ([`02-swarm-and-handoffs.md`](./02-swarm-and-handoffs.md)).

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why use `Command(goto=..., update=...)` instead of `add_conditional_edges` for a supervisor?</summary>

- **Concise Answer:** `Command` lets the supervisor node update state (e.g., `step_count`, `trace`, or routing rationale) and select the next node in a single atomic return value, avoiding a separate routing function that re-reads state.
- **Go Deeper:** `Command` also unifies normal routing with human-in-the-loop resume (`Command(resume=...)`) and parent-graph jumps (`graph=Command.PARENT`).
- **Common Trap:** Adding static `add_edge` lines out of the supervisor alongside `Command`, which causes extra unwanted transitions.
</details>

<details>
<summary>2. [Intermediate] How do `step_count` and `recursion_limit` work together?</summary>

- **Concise Answer:** `recursion_limit` (default 25 in LangGraph) is a hard runtime safety net that raises `GraphRecursionError` if exceeded, whereas an in-state `step_count` check lets the supervisor gracefully route to `END` with a partial/fallback response before hitting the hard error.
- **Go Deeper:** In supervisor loops, each round-trip (`supervisor -> worker -> supervisor`) consumes 2 supersteps. Set `recursion_limit >= 2 * max_steps + 2`.
- **Common Trap:** Relying only on the LLM to output `"FINISH"` without a deterministic `step >= max_steps` override.
</details>

<details>
<summary>3. [Advanced] How would you add human approval before the `writer` publishes a draft?</summary>

- **Concise Answer:** Call `interrupt({"draft": state["draft"]})` inside a `review` node (or at the start of a dedicated approval node) compiled with a checkpointer, and resume via `Command(resume=approved_value)`.
- **Go Deeper:** Remember that resuming via `Command(resume=...)` re-executes the interrupted node from its start—keep the `review` node pure or wrap any pre-interrupt side effect in `@task` / `task`.
- **Common Trap:** Putting `interrupt()` in a node after a non-idempotent API call without `@task` / idempotency keys.
</details>

---

## 10. Further Reading
- [LangGraph Python Docs](https://langchain-ai.github.io/langgraph/)
- [LangGraph JS/TS Docs](https://langchain-ai.github.io/langgraphjs/)
- [LangChain / LangGraph Docs](https://docs.langchain.com/)

---

**Navigation:** [Prev: Subgraphs & State Mapping](./00-subgraphs-and-state-mapping.md) | [Module Index](./README.md) | [Next: Swarm & Handoffs](./02-swarm-and-handoffs.md)
