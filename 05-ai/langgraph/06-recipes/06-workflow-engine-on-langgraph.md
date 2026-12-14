# Workflow Engine on LangGraph (Production Pattern Recipe)

> Compile declarative JSON/dict workflow specifications (`tool`, `condition`, and `llm` steps) dynamically into a checkpointed LangGraph `StateGraph` with `Command(goto=...)` routing.

| Metadata | Value |
| :--- | :--- |
| **Track** | langgraph |
| **Level** | Advanced |
| **Prerequisites** | [Provider Interface](../00-setup/04-provider-interface-and-fake-model.md), [Patterns Module](../04-patterns/README.md) |
| **Time to Implement** | 30–40 minutes |
| **Status** | Complete (Python & TypeScript verified offline) |

---

## Table of Contents
1. [Problem & Goal](#1-problem--goal)
2. [Architecture Diagram](#2-architecture-diagram)
3. [Components & Interfaces Used](#3-components--interfaces-used)
4. [Step-by-Step Implementation](#4-step-by-step-implementation)
5. [Verification & Expected Output](#5-verification--expected-output)
6. [Failure Modes, Retries & Fallbacks](#6-failure-modes-retries--fallbacks)
7. [Performance, Cost & Caching](#7-performance-cost--caching)
8. [Related Recipes & Further Reading](#8-related-recipes--further-reading)

---

## 1. Problem & Goal
- **Scenario:** Product teams want to define and version customer workflows in JSON/YAML without deploying new Python or TypeScript graph code for every rule change.
- **Success Criteria:** A compiler function (`compile_workflow` / `compileWorkflow`) that validates a declarative spec, registers nodes dynamically, routes via `Command(goto=...)`, and runs under `InMemorySaver` / `MemorySaver` with `recursion_limit`.

---

## 2. Architecture Diagram

```mermaid
flowchart LR
    START((START)) --> Fetch["fetch_order (tool)"]
    Fetch --> Cond{"check_vip (condition)"}
    Cond -->|tier == vip| Vip["vip_llm (llm)"]
    Cond -->|else| Std["standard_llm (llm)"]
    Vip --> END((END))
    Std --> END
```

---

## 3. Components & Interfaces Used
- **Shared Setup & Provider Port:** `ChatProvider` / `FakeChatProvider` from [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).
- **Primitives:** Dynamic `StateGraph.add_node` / `addNode`, `Command(goto=..., update=...)`, `InMemorySaver` / `MemorySaver`.

---

## 4. Step-by-Step Implementation

### Python Implementation

```python
from __future__ import annotations

import operator
from typing import Annotated, Callable, TypedDict

from langchain_core.messages import HumanMessage
from langgraph.checkpoint.memory import InMemorySaver
from langgraph.graph import END, START, StateGraph
from langgraph.types import Command


class WorkflowState(TypedDict):
    ctx: dict
    trace: Annotated[list[str], operator.add]
    output: str


def compile_workflow(
    spec: dict,
    provider: ChatProvider,
    tools: dict[str, Callable[[dict], dict]],
    checkpointer: InMemorySaver,
):
    model = provider.get_chat_model()
    builder = StateGraph(WorkflowState)

    for step_id, cfg in spec["steps"].items():
        step_type = cfg["type"]

        if step_type == "tool":
            tool_fn = tools[cfg["tool"]]
            next_step = END if cfg["next"] == "END" else cfg["next"]

            def make_tool_node(fn=tool_fn, sid=step_id, nxt=next_step):
                def _node(state: WorkflowState) -> Command:
                    updated = {**state["ctx"], **fn(state["ctx"])}
                    return Command(update={"ctx": updated, "trace": [sid]}, goto=nxt)
                return _node

            builder.add_node(step_id, make_tool_node())

        elif step_type == "condition":
            def make_cond_node(c=cfg, sid=step_id):
                def _node(state: WorkflowState) -> Command:
                    matched = state["ctx"].get(c["field"]) == c["equals"]
                    target = c["if_true"] if matched else c["if_false"]
                    nxt = END if target == "END" else target
                    return Command(update={"trace": [f"{sid}->{target}"]}, goto=nxt)
                return _node

            builder.add_node(step_id, make_cond_node())

        elif step_type == "llm":
            next_step = END if cfg["next"] == "END" else cfg["next"]

            def make_llm_node(tmpl=cfg["prompt"], sid=step_id, nxt=next_step):
                def _node(state: WorkflowState) -> Command:
                    prompt = tmpl.format(**state["ctx"])
                    reply = model.invoke([HumanMessage(content=prompt)])
                    return Command(
                        update={"output": str(reply.content), "trace": [sid]},
                        goto=nxt,
                    )
                return _node

            builder.add_node(step_id, make_llm_node())

    builder.add_edge(START, spec["entry"])
    return builder.compile(checkpointer=checkpointer)
```

### TypeScript Implementation

```typescript
import { HumanMessage } from "@langchain/core/messages";
import { Annotation, Command, END, MemorySaver, START, StateGraph } from "@langchain/langgraph";

type StepSpec =
  | { type: "tool"; tool: string; next: string }
  | { type: "condition"; field: string; equals: unknown; ifTrue: string; ifFalse: string }
  | { type: "llm"; prompt: string; next: string };

interface WorkflowSpec {
  entry: string;
  steps: Record<string, StepSpec>;
}

const WorkflowState = Annotation.Root({
  ctx: Annotation<Record<string, unknown>>({ reducer: (_, y) => y, default: () => ({}) }),
  trace: Annotation<string[]>({ reducer: (x, y) => x.concat(y), default: () => [] }),
  output: Annotation<string>({ reducer: (_, y) => y, default: () => "" }),
});

export function compileWorkflow(
  spec: WorkflowSpec,
  provider: ChatProvider,
  tools: Record<string, (ctx: Record<string, unknown>) => Record<string, unknown>>,
  checkpointer: MemorySaver,
) {
  const model = provider.getChatModel();
  const builder = new StateGraph(WorkflowState);

  for (const [stepId, cfg] of Object.entries(spec.steps)) {
    if (cfg.type === "tool") {
      const toolFn = tools[cfg.tool];
      const nextStep = cfg.next === "END" ? END : cfg.next;
      builder.addNode(
        stepId,
        async (state: typeof WorkflowState.State) => {
          const updated = { ...state.ctx, ...toolFn(state.ctx) };
          return new Command({ update: { ctx: updated, trace: [stepId] }, goto: nextStep });
        },
        { ends: [nextStep] },
      );
    } else if (cfg.type === "condition") {
      const trueTarget = cfg.ifTrue === "END" ? END : cfg.ifTrue;
      const falseTarget = cfg.ifFalse === "END" ? END : cfg.ifFalse;
      builder.addNode(
        stepId,
        async (state: typeof WorkflowState.State) => {
          const matched = state.ctx[cfg.field] === cfg.equals;
          const label = matched ? cfg.ifTrue : cfg.ifFalse;
          const target = matched ? trueTarget : falseTarget;
          return new Command({ update: { trace: [`${stepId}->${label}`] }, goto: target });
        },
        { ends: [trueTarget, falseTarget] },
      );
    } else if (cfg.type === "llm") {
      const nextStep = cfg.next === "END" ? END : cfg.next;
      builder.addNode(
        stepId,
        async (state: typeof WorkflowState.State) => {
          const prompt = cfg.prompt.replace(
            /\{(\w+)\}/g,
            (_, k) => String(state.ctx[k] ?? ""),
          );
          const reply = await model.invoke([new HumanMessage(prompt)]);
          return new Command({
            update: { output: String(reply.content), trace: [stepId] },
            goto: nextStep,
          });
        },
        { ends: [nextStep] },
      );
    }
  }

  builder.addEdge(START, spec.entry as any);
  return builder.compile({ checkpointer });
}
```

---

## 5. Verification & Expected Output

**Python (scratch-verified):**
```text
VIP trace: ['fetch_order', 'check_vip->vip_llm', 'vip_llm'] | output: Priority courier assigned for VIP-1.
STD trace: ['fetch_order', 'check_vip->standard_llm', 'standard_llm'] | output: Standard shipping scheduled for ORD-2.
```

**TypeScript (scratch-verified):**
```text
VIP trace: ["fetch_order","check_vip->vip_llm","vip_llm"] | output: Priority courier assigned for VIP-1.
STD trace: ["fetch_order","check_vip->standard_llm","standard_llm"] | output: Standard shipping scheduled for ORD-2.
```

---

## 6. Failure Modes, Retries & Fallbacks

| Failure Mode | Impact | Mitigation |
| :--- | :--- | :--- |
| Cyclic spec without exit | Infinite loop | Enforce `recursion_limit` / `recursionLimit` and validate DAGs at compile time |
| Unknown `tool` name in spec | Runtime `KeyError` | Validate `spec` against an explicit tool allowlist before `compile()` |
| Closure variable capture bug (Python) | All nodes run last step | Bind loop variables as default arguments (`fn=tool_fn, sid=step_id`) |

---

## 7. Performance, Cost & Caching
- **Compiled Graph Caching:** Cache the compiled `StateGraph` by `sha256(json.dumps(spec))` so incoming requests reuse the compiled runtime instead of rebuilding per request.
- **State Hygiene:** Keep `ctx` strictly JSON/msgpack-serializable and enable `LANGGRAPH_STRICT_MSGPACK=true`.

---

## 8. Related Recipes & Further Reading
- [Long-Running Job Agent with Redis Queue](./04-long-running-job-agent-with-redis-queue.md)
- [LangGraph Python Docs](https://langchain-ai.github.io/langgraph/)
- [LangGraph JS/TS Docs](https://langchain-ai.github.io/langgraphjs/)

---

**Navigation:** [Prev: Code Review Assistant](./05-code-review-assistant.md) | [Module Index](./README.md) | [Next: 07 — Interview Prep](../07-interview/README.md)
