# Prebuilt vs Custom Agents (`create_agent` / `createAgent` vs `StateGraph`) (Dual-Language Framework Note)

> Decide when to use LangChain's prebuilt `create_agent` / `createAgent` (which runs on LangGraph) versus building a custom `StateGraph` for explicit budgets, multi-stage routing, and domain state—and why `create_react_agent` / `createReactAgent` must not be used in new code.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangGraph (`langgraph 1.3.3` / `@langchain/langgraph 1.8.0`) + LangChain v1 |
| **Level** | Intermediate |
| **Prerequisites** | [`./00-tool-node-and-the-tool-calling-loop.md`](./00-tool-node-and-the-tool-calling-loop.md), [`../../langchain/03-agents-and-tools/01-agents-with-the-current-constructor.md`](../../langchain/03-agents-and-tools/01-agents-with-the-current-constructor.md) |
| **Time to Read** | 15–20 minutes |
| **Status** | Complete (custom `StateGraph` scratch-verified; `create_agent` cross-verified in LangChain track) |
| **Python Baseline** | `langgraph >= 1.3.3`, `langchain >= 1.6.0`, Python 3.12+ (verified on 3.14.0) |
| **TypeScript Baseline** | `@langchain/langgraph >= 1.8.0`, `langchain >= 1.6.11`, Node 22+ (verified on Node 24.11.1) |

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
- **What It Is:**
  - **Prebuilt (`create_agent` / `createAgent`):** Imported from `langchain.agents` (Python) or `"langchain"` (TS). Under the hood it compiles a LangGraph `StateGraph` with a model node, a `ToolNode`, `middleware` hooks, `context_schema`, and `response_format` strategies.
  - **Custom (`StateGraph`):** Directly defining your own typed state channels, nodes, `ToolNode`, and conditional routing edges when you need custom topology (e.g., hard tool-step budgets, deterministic pre-filters, or multi-model pipelines).
- **Deprecation Warning (`create_react_agent` / `createReactAgent`):** `langgraph.prebuilt.create_react_agent` (Python) and `@langchain/langgraph/prebuilt` `createReactAgent` (TS) are **deprecated** in LangGraph v1.x. Do **not** use them for new code—use `create_agent` / `createAgent` (documented in [`../../langchain/03-agents-and-tools/01-agents-with-the-current-constructor.md`](../../langchain/03-agents-and-tools/01-agents-with-the-current-constructor.md)) or a custom `StateGraph`.
- **Setup Reference:** Provider interfaces and fake models live in [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

---

## 2. Architecture & Flow

```mermaid
flowchart LR
    subgraph Prebuilt["create_agent / createAgent (Standard ReAct + Middleware)"]
        direction LR
        P_In["HumanMessage"] --> P_M["Model + Middleware"]
        P_M -->|tool_calls| P_T["ToolNode"]
        P_T --> P_M
        P_M -->|done| P_Out["AIMessage / structured_response"]
    end

    subgraph Custom["Custom StateGraph (Budgeted Agent)"]
        direction LR
        C_In["HumanMessage"] --> C_A["agent node"]
        C_A -->|"tools_calls & steps < max"| C_T["ToolNode"]
        C_T --> C_Count["count_tools (+1)"]
        C_Count --> C_A
        C_A -->|"steps >= max"| C_Stop["budget_exceeded -> END"]
        C_A -->|no tool_calls| C_End(["END"])
    end
```

---

## 3. Python Implementation
> **Setup:** Custom `StateGraph` with a hard `tool_steps` budget guard. For the equivalent `create_agent(...)` constructor, see [`../../langchain/03-agents-and-tools/01-agents-with-the-current-constructor.md`](../../langchain/03-agents-and-tools/01-agents-with-the-current-constructor.md).

```python
from typing import Annotated, Any, Literal, TypedDict
from langchain_core.language_models.fake_chat_models import GenericFakeChatModel
from langchain_core.messages import AIMessage, AnyMessage, HumanMessage
from langchain_core.tools import tool
from langgraph.graph import END, START, StateGraph, add_messages
from langgraph.prebuilt import ToolNode


class FakeToolModel(GenericFakeChatModel):
    def bind_tools(self, tools: Any, **kwargs: Any) -> "FakeToolModel":
        return self


@tool
def search_kb(query: str) -> str:
    """Search internal knowledge base."""
    return f"KB hit for '{query}': SLA is 99.9%."


class BudgetAgentState(TypedDict):
    messages: Annotated[list[AnyMessage], add_messages]
    tool_steps: int
    max_steps: int


model = FakeToolModel(
    messages=iter([
        AIMessage(
            content="",
            tool_calls=[{"name": "search_kb", "args": {"query": "SLA"}, "id": "c1", "type": "tool_call"}],
        ),
        AIMessage(
            content="",
            tool_calls=[{"name": "search_kb", "args": {"query": "uptime"}, "id": "c2", "type": "tool_call"}],
        ),
    ])
).bind_tools([search_kb])


def agent_node(state: BudgetAgentState) -> dict[str, Any]:
    return {"messages": [model.invoke(state["messages"])]}


def count_tools(state: BudgetAgentState) -> dict[str, int]:
    return {"tool_steps": state["tool_steps"] + 1}


def route_with_budget(state: BudgetAgentState) -> Literal["tools", "budget_exceeded", "__end__"]:
    last = state["messages"][-1]
    if isinstance(last, AIMessage) and last.tool_calls:
        if state["tool_steps"] >= state["max_steps"]:
            return "budget_exceeded"
        return "tools"
    return "__end__"


def budget_exceeded(state: BudgetAgentState) -> dict[str, list[AnyMessage]]:
    return {"messages": [AIMessage(content="Stopped: tool step budget reached.")]}


graph = (
    StateGraph(BudgetAgentState)
    .add_node("agent", agent_node)
    .add_node("tools", ToolNode([search_kb]))
    .add_node("count_tools", count_tools)
    .add_node("budget_exceeded", budget_exceeded)
    .add_edge(START, "agent")
    .add_conditional_edges("agent", route_with_budget)
    .add_edge("tools", "count_tools")
    .add_edge("count_tools", "agent")
    .add_edge("budget_exceeded", END)
    .compile()
)

res = graph.invoke(
    {"messages": [HumanMessage(content="Check SLA and uptime")], "tool_steps": 0, "max_steps": 1},
    config={"recursion_limit": 10},
)
print("tool_steps:", res["tool_steps"])
print("final_message:", res["messages"][-1].content)
```

**Observed Output (Python, scratch-verified):**
```text
tool_steps: 1
final_message: Stopped: tool step budget reached.
```

---

## 4. TypeScript Implementation
> **Setup:** Custom `StateGraph` with `Annotation.Root` budget state. For `createAgent(...)`, see [`../../langchain/03-agents-and-tools/01-agents-with-the-current-constructor.md`](../../langchain/03-agents-and-tools/01-agents-with-the-current-constructor.md).

```typescript
import { z } from "zod";
import { tool } from "@langchain/core/tools";
import { BaseChatModel } from "@langchain/core/language_models/chat_models";
import { AIMessage, HumanMessage, type BaseMessage } from "@langchain/core/messages";
import type { ChatResult } from "@langchain/core/outputs";
import { Annotation, END, messagesStateReducer, START, StateGraph } from "@langchain/langgraph";
import { ToolNode } from "@langchain/langgraph/prebuilt";

class FakeToolModel extends BaseChatModel {
  private responses: AIMessage[];
  private idx = 0;
  constructor(responses: AIMessage[]) {
    super({});
    this.responses = responses;
  }
  _llmType(): string {
    return "fake-tool-model";
  }
  bindTools(): this {
    return this;
  }
  async _generate(_messages: BaseMessage[]): Promise<ChatResult> {
    const msg = this.responses[this.idx++] ?? new AIMessage("done");
    return { generations: [{ text: String(msg.content), message: msg }] };
  }
}

const searchKb = tool(
  async ({ query }: { query: string }) => `KB hit for '${query}': SLA is 99.9%.`,
  {
    name: "search_kb",
    description: "Search internal knowledge base.",
    schema: z.object({ query: z.string() }),
  }
);

const BudgetState = Annotation.Root({
  messages: Annotation<BaseMessage[]>({
    reducer: messagesStateReducer,
    default: () => [],
  }),
  toolSteps: Annotation<number>({ reducer: (_x, y) => y, default: () => 0 }),
  maxSteps: Annotation<number>({ reducer: (_x, y) => y, default: () => 1 }),
});

const model = new FakeToolModel([
  new AIMessage({
    content: "",
    tool_calls: [{ name: "search_kb", args: { query: "SLA" }, id: "c1", type: "tool_call" }],
  }),
  new AIMessage({
    content: "",
    tool_calls: [{ name: "search_kb", args: { query: "uptime" }, id: "c2", type: "tool_call" }],
  }),
]).bindTools();

const agentNode = async (state: typeof BudgetState.State) => ({
  messages: [await model.invoke(state.messages)],
});

const countTools = (state: typeof BudgetState.State) => ({
  toolSteps: state.toolSteps + 1,
});

const routeWithBudget = (state: typeof BudgetState.State) => {
  const last = state.messages[state.messages.length - 1];
  if (last instanceof AIMessage && last.tool_calls?.length) {
    return state.toolSteps >= state.maxSteps ? "budget_exceeded" : "tools";
  }
  return END;
};

const budgetExceeded = () => ({
  messages: [new AIMessage("Stopped: tool step budget reached.")],
});

const graph = new StateGraph(BudgetState)
  .addNode("agent", agentNode)
  .addNode("tools", new ToolNode([searchKb]))
  .addNode("count_tools", countTools)
  .addNode("budget_exceeded", budgetExceeded)
  .addEdge(START, "agent")
  .addConditionalEdges("agent", routeWithBudget, ["tools", "budget_exceeded", END])
  .addEdge("tools", "count_tools")
  .addEdge("count_tools", "agent")
  .addEdge("budget_exceeded", END)
  .compile();

const res = await graph.invoke(
  { messages: [new HumanMessage("Check SLA and uptime")], toolSteps: 0, maxSteps: 1 },
  { recursionLimit: 10 }
);
console.log("tool_steps:", res.toolSteps);
console.log("final_message:", res.messages[res.messages.length - 1].content);
```

**Observed Output (TypeScript, scratch-verified):**
```text
tool_steps: 1
final_message: Stopped: tool step budget reached.
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Current Prebuilt** | `from langchain.agents import create_agent` | `import { createAgent } from "langchain"` | Both compile a LangGraph `StateGraph` under the hood. |
| **Deprecated Prebuilt** | `langgraph.prebuilt.create_react_agent` | `@langchain/langgraph/prebuilt` `createReactAgent` | Deprecated in v1.x; emits warnings and lacks `middleware`. |
| **Custom Graph Schema** | `TypedDict` or Pydantic `BaseModel` | `Annotation.Root` or Zod schema | Custom `StateGraph` has full parity in both languages. |
| **Conditional Edge Targets** | Inferred from `Literal[...]` return type or explicit dict | Third arg `["tools", "budget_exceeded", END]` recommended | TS `addConditionalEdges` needs the target list for `drawMermaid()` and strict typing. |
| **Feature Parity** | Full | Full | Checkpointers, interrupts, and streaming work identically on both prebuilt and custom graphs. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Both `create_agent` / `createAgent` and custom `StateGraph` accept any `BaseChatModel` via a `ChatProvider` interface (`Protocol` / TS `interface`), keeping vendor SDKs (`MODEL_NAME`) decoupled from graph logic.
- **Caching & Queues:** Prebuilt agents can attach caching middleware; custom `StateGraph`s can attach `CachePolicy` per node and push audit/eval events to a Redis queue from dedicated post-processing nodes.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Importing `create_react_agent` / `createReactAgent` | Both | Deprecation warnings; missing `middleware` and `context_schema` | Migrate to `langchain.agents.create_agent` / `createAgent` or a custom `StateGraph`. |
| Relying only on `recursion_limit` for tool budgets | Both | Raises `GraphRecursionError` instead of returning a graceful fallback message | Track `tool_steps` in state and route to a graceful `budget_exceeded` node. |
| Over-engineering a custom `StateGraph` for a basic ReAct bot | Both | Unnecessary boilerplate for standard prompt + tools + structured response | Start with `create_agent` / `createAgent`; eject to `StateGraph` only when topology demands it. |
| Forgetting `LANGGRAPH_STRICT_MSGPACK=true` with checkpointers | Both | Permissive deserialization of unexpected types in custom state | Keep state JSON/msgpack-serializable and enable `LANGGRAPH_STRICT_MSGPACK=true` in production. |

---

## 8. When to Use (and When NOT to Use)
- **Use `create_agent` / `createAgent` When:** You need a standard model <-> tools loop with system prompt, middleware (PII redaction, summarization, human-in-the-loop), and optional `response_format`.
- **Use Custom `StateGraph` When:** You need custom branching, deterministic pre/post-processing nodes, parallel `Send` fan-out, multi-model routing, or explicit step/cost budgets with graceful fallback nodes.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why is `create_react_agent` / `createReactAgent` deprecated in LangGraph v1.x?</summary>

- **Concise Answer:** It was superseded by `langchain.agents.create_agent` / `createAgent`, which still runs on LangGraph's `StateGraph` runtime but adds first-class `middleware`, `context_schema`, and `response_format` strategies.
- **Go Deeper:** `create_agent` returns a compiled LangGraph graph, so you still get `.invoke()`, `.stream()`, checkpointers, and `interrupt()` support.
- **Common Trap:** Thinking `create_agent` abandons LangGraph—it is built directly on top of LangGraph.
</details>

<details>
<summary>2. [Intermediate] When should you eject from `create_agent` / `createAgent` to a custom `StateGraph`?</summary>

- **Concise Answer:** When your workflow needs non-ReAct topology—such as deterministic routing before the LLM runs, parallel map-reduce (`Send`), multi-agent handoffs, or graceful fallback nodes when a step budget is hit.
- **Go Deeper:** You can also embed a `create_agent` compiled graph as a subgraph node inside a larger custom `StateGraph`.
- **Common Trap:** Rewriting a simple tool-calling loop in raw `StateGraph` when `create_agent` + a single middleware hook would be 10x simpler.
</details>

<details>
<summary>3. [Advanced] Why is a state-tracked `tool_steps` budget safer than `recursion_limit` alone?</summary>

- **Concise Answer:** Exceeding `recursion_limit` aborts execution with `GraphRecursionError`, whereas a state counter lets a conditional edge route to a `budget_exceeded` node that summarizes partial progress and returns a clean `AIMessage`.
- **Go Deeper:** Combine both: use `tool_steps` for business-level graceful degradation and `recursion_limit` as a hard safety net against buggy edges.
- **Common Trap:** Incrementing `tool_steps` inside the conditional router function instead of a node—routers must be pure and cannot mutate state.
</details>

---

## 10. Further Reading
- [LangGraph Python Docs](https://langchain-ai.github.io/langgraph/)
- [LangGraph JS/TS Docs](https://langchain-ai.github.io/langgraphjs/)
- [LangChain / LangGraph Docs](https://docs.langchain.com/)

---

**Navigation:** [Prev: ToolNode & Tool-Calling Loop](./00-tool-node-and-the-tool-calling-loop.md) | [Module Index](./README.md) | [Next: Streaming Modes](./02-streaming-modes.md)
