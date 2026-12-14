# Evaluating Agent Trajectories (Dual-Language Framework Note)

> Assert *how* an agent reached its answer—not just the final string—by capturing `stream_mode="updates"` to validate node-visit sequences, tool-call names/arguments, and final-state invariants.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangGraph (`langgraph 1.3.3` / `@langchain/langgraph 1.8.0`) |
| **Level** | Intermediate |
| **Prerequisites** | [`./00-testing-graphs.md`](./00-testing-graphs.md) |
| **Time to Read** | 20–25 minutes |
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
- **What It Is:** Trajectory evaluation inspects the ordered execution trace of a LangGraph run: (1) **node-visit sequence** (`["agent", "tools", "agent"]`), (2) **tool-call matching** (exact or subset match on tool `name` and `args`), and (3) **final-state invariants** (e.g., `resolved == True`, `steps <= max_steps`, no error flags).
- **Why It Exists:** Two runs can produce the same final text while one wasted 6 redundant tool calls or bypassed a validation node. Trajectory assertions catch routing regressions, tool-argument drift, and runaway loops early.
- **Setup Reference:** Fake/live model injection lives in [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

---

## 2. Architecture & Flow

```mermaid
sequenceDiagram
    participant Eval as Trajectory Evaluator
    participant Graph as Compiled StateGraph
    participant Stream as stream_mode="updates"

    Eval->>Graph: stream(input, { stream_mode: "updates", recursion_limit: 10 })
    Graph-->>Stream: { "agent": { messages: [AIMessage(tool_calls)], steps: 1 } }
    Stream-->>Eval: Record node="agent", tool_calls=[lookup_order]
    Graph-->>Stream: { "tools": { messages: [ToolMessage] } }
    Stream-->>Eval: Record node="tools"
    Graph-->>Stream: { "agent": { messages: [AIMessage], steps: 2, resolved: true } }
    Stream-->>Eval: Assert trajectory, tool calls & final-state invariants
```

---

## 3. Python Implementation
> **Setup:** Uses deterministic `AIMessage(tool_calls=...)` stubs; see [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

```python
from __future__ import annotations

import operator
from typing import Annotated, TypedDict

from langchain_core.messages import AIMessage, BaseMessage, HumanMessage, ToolMessage
from langgraph.graph import END, START, StateGraph


class AgentState(TypedDict):
    messages: Annotated[list[BaseMessage], operator.add]
    steps: int
    resolved: bool


def agent_node(state: AgentState) -> dict:
    step = state["steps"] + 1
    if step == 1:
        ai_msg = AIMessage(
            content="",
            tool_calls=[{"id": "call_1", "name": "lookup_order", "args": {"order_id": "ORD-42"}}],
        )
        return {"messages": [ai_msg], "steps": step}
    return {"messages": [AIMessage(content="Order ORD-42 is shipped.")], "steps": step, "resolved": True}


def tool_node(state: AgentState) -> dict:
    last = state["messages"][-1]
    outputs = []
    for tc in getattr(last, "tool_calls", []):
        outputs.append(
            ToolMessage(
                content=f'{{"order_id": "{tc["args"]["order_id"]}", "status": "shipped"}}',
                tool_call_id=tc["id"],
            )
        )
    return {"messages": outputs}


def route_after_agent(state: AgentState) -> str:
    last = state["messages"][-1]
    if getattr(last, "tool_calls", None):
        return "tools"
    return END


builder = StateGraph(AgentState)
builder.add_node("agent", agent_node)
builder.add_node("tools", tool_node)
builder.add_edge(START, "agent")
builder.add_conditional_edges("agent", route_after_agent, {"tools": "tools", END: END})
builder.add_edge("tools", "agent")
graph = builder.compile()

visited_nodes: list[str] = []
observed_tool_calls: list[dict] = []
final_state: dict = {}

for chunk in graph.stream(
    {"messages": [HumanMessage(content="Where is ORD-42?")], "steps": 0, "resolved": False},
    stream_mode="updates",
    config={"recursion_limit": 10},
):
    for node_name, update in chunk.items():
        visited_nodes.append(node_name)
        for msg in update.get("messages", []):
            if isinstance(msg, AIMessage) and msg.tool_calls:
                observed_tool_calls.extend(msg.tool_calls)
        final_state.update(update)

# Trajectory & invariant assertions
assert visited_nodes == ["agent", "tools", "agent"], f"Unexpected trajectory: {visited_nodes}"
assert [(tc["name"], tc["args"]) for tc in observed_tool_calls] == [
    ("lookup_order", {"order_id": "ORD-42"})
]
assert final_state["resolved"] is True
assert final_state["steps"] <= 5

print("Trajectory:", visited_nodes)
print("Tool calls:", [(tc["name"], tc["args"]) for tc in observed_tool_calls])
print("Invariants passed: resolved=", final_state["resolved"], "steps=", final_state["steps"])
```

**Observed Output (Python, scratch-verified):**
```text
Trajectory: ['agent', 'tools', 'agent']
Tool calls: [('lookup_order', {'order_id': 'ORD-42'})]
Invariants passed: resolved= True steps= 2
```

---

## 4. TypeScript Implementation
> **Setup:** Uses deterministic `AIMessage({ tool_calls })` stubs; see [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

```typescript
import { AIMessage, BaseMessage, HumanMessage, ToolMessage } from "@langchain/core/messages";
import { Annotation, END, START, StateGraph } from "@langchain/langgraph";
import assert from "node:assert/strict";

const AgentState = Annotation.Root({
  messages: Annotation<BaseMessage[]>({
    reducer: (prev, next) => prev.concat(next),
    default: () => [],
  }),
  steps: Annotation<number>({ reducer: (_, next) => next, default: () => 0 }),
  resolved: Annotation<boolean>({ reducer: (_, next) => next, default: () => false }),
});

const agentNode = (state: typeof AgentState.State) => {
  const step = state.steps + 1;
  if (step === 1) {
    const aiMsg = new AIMessage({
      content: "",
      tool_calls: [{ id: "call_1", name: "lookup_order", args: { order_id: "ORD-42" } }],
    });
    return { messages: [aiMsg], steps: step };
  }
  return { messages: [new AIMessage("Order ORD-42 is shipped.")], steps: step, resolved: true };
};

const toolNode = (state: typeof AgentState.State) => {
  const last = state.messages[state.messages.length - 1] as AIMessage;
  const outputs = (last.tool_calls ?? []).map(
    (tc) =>
      new ToolMessage({
        content: JSON.stringify({ order_id: tc.args.order_id, status: "shipped" }),
        tool_call_id: tc.id ?? "call_1",
      })
  );
  return { messages: outputs };
};

const routeAfterAgent = (state: typeof AgentState.State) => {
  const last = state.messages[state.messages.length - 1] as AIMessage;
  return last.tool_calls?.length ? "tools" : END;
};

const graph = new StateGraph(AgentState)
  .addNode("agent", agentNode)
  .addNode("tools", toolNode)
  .addEdge(START, "agent")
  .addConditionalEdges("agent", routeAfterAgent, { tools: "tools", [END]: END })
  .addEdge("tools", "agent")
  .compile();

const visitedNodes: string[] = [];
const observedToolCalls: Array<{ name: string; args: Record<string, unknown> }> = [];
const finalState: Record<string, unknown> = {};

const stream = await graph.stream(
  { messages: [new HumanMessage("Where is ORD-42?")] },
  { streamMode: "updates", recursionLimit: 10 }
);

for await (const chunk of stream) {
  for (const [nodeName, update] of Object.entries(chunk)) {
    visitedNodes.push(nodeName);
    const msgs = (update as { messages?: BaseMessage[] }).messages ?? [];
    for (const msg of msgs) {
      if (msg instanceof AIMessage && msg.tool_calls?.length) {
        for (const tc of msg.tool_calls) {
          observedToolCalls.push({ name: tc.name, args: tc.args });
        }
      }
    }
    Object.assign(finalState, update);
  }
}

assert.deepEqual(visitedNodes, ["agent", "tools", "agent"]);
assert.deepEqual(observedToolCalls, [{ name: "lookup_order", args: { order_id: "ORD-42" } }]);
assert.equal(finalState.resolved, true);
assert.ok((finalState.steps as number) <= 5);

console.log("Trajectory:", visitedNodes);
console.log("Tool calls:", observedToolCalls);
console.log("Invariants passed: resolved=", finalState.resolved, "steps=", finalState.steps);
```

**Observed Output (TypeScript, scratch-verified):**
```text
Trajectory: [ 'agent', 'tools', 'agent' ]
Tool calls: [ { name: 'lookup_order', args: { order_id: 'ORD-42' } } ]
Invariants passed: resolved= true steps= 2
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Stream Mode Option** | `stream_mode="updates"` | `{ streamMode: "updates" }` | `snake_case` in Python, `camelCase` in TS. |
| **Recursion Guard** | `config={"recursion_limit": 10}` | `{ recursionLimit: 10 }` | Always set on cyclic agent graphs to cap runaway loops. |
| **Tool Call Shape** | `msg.tool_calls` (list of dicts) | `msg.tool_calls` (array of `{ name, args, id }`) | Both normalize provider tool calls onto `AIMessage.tool_calls`. |
| **Feature Parity** | Full | Full | Identical trajectory and tool-call extraction via `updates` stream. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Extract a `TrajectoryEvaluator` interface (`evaluate(dataset_case) -> TrajectoryReport`) so the same assertions run against offline `FakeListChatModel` runs in PR CI and live `MODEL_NAME` runs in nightly evals.
- **Caching & Queues:** Cache live-model eval responses in Redis (keyed by prompt + model version) or offload batch trajectory scoring to a background worker queue.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Using `final_state.update(update)` naively on reducer fields like `messages` | Both | Overwrites `messages` with only the last node's delta instead of the full list | Read `graph.get_state(config).values` (with checkpointer) or accumulate `messages` with `extend`/`concat`. |
| Asserting strict trajectory order when parallel fan-out (`Send`) is used | Both | Flaky test failures because parallel branches may emit updates in any order | Assert set membership (`set(visited)`) or unordered multiset matching for parallel supersteps. |
| Ignoring `tool_calls` `args` and checking only tool `name` | Both | Agent calls the right tool with malformed or empty arguments and still passes | Assert both `name` and expected `args` keys/values. |
| Evaluating only final text | Both | Hides excessive looping, wasted tokens, or skipped safety nodes | Always assert `steps <= max_steps` and required intermediate node visits. |

---

## 8. When to Use (and When NOT to Use)
- **Use When:** Evaluating multi-step tool-calling agents, routers, or compliance workflows where *which* tools/nodes ran and in *what* order matters as much as the final answer.
- **Avoid / Simplify When:** Running a single-shot prompt-to-JSON call with no tools or branches—a standard unit test on the parsed output schema is simpler.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why is final-output evaluation insufficient for tool-calling agents?</summary>

- **Concise Answer:** An agent can arrive at a plausible final answer while calling the wrong tools, retrying excessively, or bypassing a guardrail node. Trajectory evals verify the execution path, tool arguments, and step bounds.
- **Go Deeper:** In production, trajectory regressions directly impact cost (extra LLM turns) and safety (skipped validation nodes).
- **Common Trap:** Relying solely on LLM-as-judge over the final response text.
</details>

<details>
<summary>2. [Intermediate] Which LangGraph stream mode is best for capturing node-visit trajectories, and why?</summary>

- **Concise Answer:** `stream_mode="updates"` (`streamMode: "updates"` in TS), because each yielded chunk is keyed by the exact node name that just completed and contains only that node's state delta.
- **Go Deeper:** `stream_mode="values"` emits the entire merged state after each superstep without telling you which node produced the delta.
- **Common Trap:** Using `stream_mode="values"` and trying to infer which node ran by diffing state dictionaries.
</details>

<details>
<summary>3. [Advanced] How should trajectory assertions handle non-deterministic ordering in live LLM or parallel `Send` runs?</summary>

- **Concise Answer:** Distinguish **strict sequence** assertions (for linear/mandatory gates like `guardrail -> tools`), **unordered/subset** assertions (for parallel `Send` branches or independent tool calls), and **invariant** assertions (`steps <= budget`, `all_required_tools_called`).
- **Go Deeper:** Pair structural trajectory assertions with `recursion_limit` so any unexpected loop fails fast with a clear `GraphRecursionError`.
- **Common Trap:** Writing brittle exact-list assertions for parallel branches that legitimately complete in varying order.
</details>

---

## 10. Further Reading
- [LangGraph Python Streaming & Updates](https://langchain-ai.github.io/langgraph/concepts/streaming/)
- [LangGraph JS/TS Docs](https://langchain-ai.github.io/langgraphjs/)

---

**Navigation:** [Prev: Testing Graphs](./00-testing-graphs.md) | [Module Index](./README.md) | [Next: Observability and Tracing](./02-observability-and-tracing.md)
