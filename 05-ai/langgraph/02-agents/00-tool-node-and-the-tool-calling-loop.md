# ToolNode & the Tool-Calling Loop (Dual-Language Framework Note)

> Wire a cyclic tool-calling agent in Python and TypeScript using `ToolNode` and `tools_condition` / `toolsCondition` to execute `AIMessage.tool_calls` and append `ToolMessage` results back into graph state.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangGraph (`langgraph 1.3.3` / `@langchain/langgraph 1.8.0`) |
| **Level** | Beginner–Intermediate |
| **Prerequisites** | [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md), [`../01-core/04-conditional-edges-and-loops.md`](../01-core/04-conditional-edges-and-loops.md) |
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
- **What It Is:** `ToolNode` is a prebuilt LangGraph node that inspects the latest `AIMessage` in `state["messages"]` (`state.messages` in TS), executes every requested entry in `tool_calls` (in parallel when multiple calls are emitted), and returns one `ToolMessage` per `tool_call_id`. `tools_condition` (Python) / `toolsCondition` (TS) is a prebuilt conditional edge function that routes to `"tools"` when `tool_calls` is non-empty and to `END` otherwise.
- **Why It Exists:** Without `ToolNode`, every developer would hand-write tool-name dispatch, argument validation, parallel execution, `tool_call_id` correlation, and tool-error serialization into `ToolMessage`s.
- **Setup Reference:** Provider interfaces, fake/mock models, and `MODEL_NAME` setup live in [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

---

## 2. Architecture & Flow

```mermaid
flowchart LR
    S(["START"]) --> Agent["agent node (model.bind_tools)"]
    Agent -->|"tools_condition: has tool_calls"| Tools["ToolNode (executes tool_calls)"]
    Tools -->|"returns ToolMessage(s)"| Agent
    Agent -->|"tools_condition: no tool_calls"| E(["END"])
```

---

## 3. Python Implementation
> **Setup:** Uses `GenericFakeChatModel` pattern from [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

```python
from typing import Any
from langchain_core.language_models.fake_chat_models import GenericFakeChatModel
from langchain_core.messages import AIMessage, HumanMessage
from langchain_core.tools import tool
from langgraph.graph import START, MessagesState, StateGraph
from langgraph.prebuilt import ToolNode, tools_condition


class FakeToolModel(GenericFakeChatModel):
    def bind_tools(self, tools: Any, **kwargs: Any) -> "FakeToolModel":
        return self


@tool
def lookup_stock(ticker: str) -> str:
    """Return a deterministic mock price for a stock ticker."""
    prices = {"ACME": "142.50 USD", "GLOBEX": "88.10 USD"}
    return prices.get(ticker.upper(), "UNKNOWN")


model = FakeToolModel(
    messages=iter([
        AIMessage(
            content="",
            tool_calls=[
                {
                    "name": "lookup_stock",
                    "args": {"ticker": "ACME"},
                    "id": "call_1",
                    "type": "tool_call",
                }
            ],
        ),
        AIMessage(content="ACME is currently trading at 142.50 USD."),
    ])
).bind_tools([lookup_stock])


def call_model(state: MessagesState) -> dict[str, list]:
    return {"messages": [model.invoke(state["messages"])]}


graph = (
    StateGraph(MessagesState)
    .add_node("agent", call_model)
    .add_node("tools", ToolNode([lookup_stock]))
    .add_edge(START, "agent")
    .add_conditional_edges("agent", tools_condition)
    .add_edge("tools", "agent")
    .compile()
)

result = graph.invoke(
    {"messages": [HumanMessage(content="Price of ACME?")]},
    config={"recursion_limit": 10},
)
print("message_types:", [type(m).__name__ for m in result["messages"]])
print("tool_output:", result["messages"][2].content)
print("final_answer:", result["messages"][-1].content)
```

**Observed Output (Python, scratch-verified):**
```text
message_types: ['HumanMessage', 'AIMessage', 'ToolMessage', 'AIMessage']
tool_output: 142.50 USD
final_answer: ACME is currently trading at 142.50 USD.
```

---

## 4. TypeScript Implementation
> **Setup:** Uses `BaseChatModel` stub pattern from [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

```typescript
import { z } from "zod";
import { tool } from "@langchain/core/tools";
import { BaseChatModel } from "@langchain/core/language_models/chat_models";
import { AIMessage, HumanMessage, type BaseMessage } from "@langchain/core/messages";
import type { ChatResult } from "@langchain/core/outputs";
import { MessagesAnnotation, START, StateGraph } from "@langchain/langgraph";
import { ToolNode, toolsCondition } from "@langchain/langgraph/prebuilt";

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

const lookupStock = tool(
  async ({ ticker }: { ticker: string }) => {
    const prices: Record<string, string> = {
      ACME: "142.50 USD",
      GLOBEX: "88.10 USD",
    };
    return prices[ticker.toUpperCase()] ?? "UNKNOWN";
  },
  {
    name: "lookup_stock",
    description: "Return a deterministic mock price for a stock ticker.",
    schema: z.object({ ticker: z.string() }),
  }
);

const model = new FakeToolModel([
  new AIMessage({
    content: "",
    tool_calls: [{ name: "lookup_stock", args: { ticker: "ACME" }, id: "call_1", type: "tool_call" }],
  }),
  new AIMessage("ACME is currently trading at 142.50 USD."),
]).bindTools();

const callModel = async (state: typeof MessagesAnnotation.State) => ({
  messages: [await model.invoke(state.messages)],
});

const graph = new StateGraph(MessagesAnnotation)
  .addNode("agent", callModel)
  .addNode("tools", new ToolNode([lookupStock]))
  .addEdge(START, "agent")
  .addConditionalEdges("agent", toolsCondition)
  .addEdge("tools", "agent")
  .compile();

const result = await graph.invoke(
  { messages: [new HumanMessage("Price of ACME?")] },
  { recursionLimit: 10 }
);
console.log("message_types:", result.messages.map((m) => m.getType()));
console.log("tool_output:", result.messages[2].content);
console.log("final_answer:", result.messages[result.messages.length - 1].content);
```

**Observed Output (TypeScript, scratch-verified):**
```text
message_types: [ 'human', 'ai', 'tool', 'ai' ]
tool_output: 142.50 USD
final_answer: ACME is currently trading at 142.50 USD.
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Prebuilt Imports** | `from langgraph.prebuilt import ToolNode, tools_condition` | `import { ToolNode, toolsCondition } from "@langchain/langgraph/prebuilt"` | Exact functional parity; camelCase in TS. |
| **Default Message State** | `MessagesState` (or `add_messages` reducer) | `MessagesAnnotation` (or `messagesStateReducer`) | Both default the message list key to `"messages"`. |
| **Tool Definition** | `@tool` decorator with type hints + docstring | `tool(fn, { name, description, schema: z.object(...) })` | TS requires explicit Zod schema; Python infers from type annotations. |
| **Error Handling** | `ToolNode(tools, handle_tool_errors=True)` (default) | `new ToolNode(tools, { handleToolErrors: true })` (default) | Both convert tool exceptions into `ToolMessage`s so the LLM can self-correct. |
| **Feature Parity** | Full | Full | Parallel tool calls, `Command` returns from tools, and custom message keys (`messages_key`) work in both. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Inject `ChatProvider` (`Protocol` in Python, `interface` in TS) into your graph builder so `model.bind_tools(tools)` / `model.bindTools(tools)` works identically with `FakeToolModel` in unit tests and `ChatOpenAI` / `ChatAnthropic` (selected via `MODEL_NAME`) in production.
- **Caching & Queues:** Wrap expensive read-only tools (e.g., external API lookups) with Redis caching keyed by `(tool_name, normalized_args)` or LangGraph's `CachePolicy` on pure deterministic nodes; offload non-blocking side effects (audit logs, notifications) to a Redis-backed queue.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Tool node name doesn't match `"tools"` | Both | `tools_condition` / `toolsCondition` routes to `"tools"`, raising missing-node error | Name the `ToolNode` `"tools"`, or pass an explicit path map `{ tools: "my_tools", __end__: END }`. |
| Missing `recursion_limit` / `recursionLimit` | Both | Infinite tool-call loop hits default 25-step limit unexpectedly | Always set `recursion_limit` / `recursionLimit` in `config` and add a step budget if needed. |
| Forgetting `bind_tools` / `bindTools` | Both | Live model outputs plain text instead of structured `tool_calls` | Always bind the exact same tool list passed to `ToolNode` onto the model. |
| Swallowing `tool_call_id` in custom tool wrappers | Both | Provider API rejects subsequent `AIMessage` history (`tool_call_id` mismatch) | Let `ToolNode` construct `ToolMessage`s, or preserve `tool_call_id` and `name` when returning `Command`. |

---

## 8. When to Use (and When NOT to Use)
- **Use When:** You want full control over the `StateGraph` topology (custom pre/post-processing nodes, budgets, or branching) while delegating tool dispatch and `ToolMessage` formatting to `ToolNode`.
- **Avoid / Simplify When:** A standard ReAct loop with middleware suffices—use `create_agent` / `createAgent` instead (see [`./01-prebuilt-vs-custom-agents.md`](./01-prebuilt-vs-custom-agents.md)).

---

## 9. Interview Questions

<details>
<summary>1. [Basic] What does `tools_condition` / `toolsCondition` check, and where does it route?</summary>

- **Concise Answer:** It inspects the last message in `messages`; if it is an `AIMessage` with a non-empty `tool_calls` list, it returns `"tools"`, otherwise it returns `END` (`"__end__"`).
- **Go Deeper:** You can pass a custom `messages_key` if your state stores conversation history under a key other than `"messages"`.
- **Common Trap:** Naming your `ToolNode` something like `"execute_tools"` without providing a conditional edge mapping `{ "tools": "execute_tools", "__end__": END }`.
</details>

<details>
<summary>2. [Intermediate] How does `ToolNode` handle an `AIMessage` containing multiple `tool_calls`?</summary>

- **Concise Answer:** `ToolNode` executes all requested tool calls concurrently (via `ThreadPoolExecutor` / `asyncio.gather` in Python, `Promise.all` in TS) and returns a list of `ToolMessage`s in matching order, each correlated by `tool_call_id`.
- **Go Deeper:** Because `add_messages` / `messagesStateReducer` appends lists, all `ToolMessage`s are added in one superstep before returning to the `agent` node.
- **Common Trap:** Mutating shared non-thread-safe state across parallel tool calls.
</details>

<details>
<summary>3. [Advanced] Why does `ToolNode` catch tool exceptions by default (`handle_tool_errors=True`), and when should you disable it?</summary>

- **Concise Answer:** Catching tool errors and returning them as `ToolMessage(content="Error: ...", status="error")` lets the LLM see the failure (e.g., bad argument format) and self-correct on the next turn instead of crashing the graph.
- **Go Deeper:** Disable `handle_tool_errors` (or pass a custom error handler) when a failure indicates an unrecoverable infrastructure outage (e.g., DB down) that should trigger LangGraph's `RetryPolicy` or fail fast.
- **Common Trap:** Letting `handle_tool_errors=True` mask authentication/403 bugs while the LLM burns tokens retrying invalid credentials.
</details>

---

## 10. Further Reading
- [LangGraph Python Docs](https://langchain-ai.github.io/langgraph/)
- [LangGraph JS/TS Docs](https://langchain-ai.github.io/langgraphjs/)
- [LangChain / LangGraph Docs](https://docs.langchain.com/)

---

**Navigation:** [Prev: Agents Module](./README.md) | [Module Index](./README.md) | [Next: Prebuilt vs Custom Agents](./01-prebuilt-vs-custom-agents.md)
