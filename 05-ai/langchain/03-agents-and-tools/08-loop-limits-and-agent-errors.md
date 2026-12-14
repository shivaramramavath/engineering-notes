# Loop Limits & Agent Errors (Dual-Language Framework Note)

> Prevent runaway agent loops and unhandled tool crashes using `recursion_limit` / `recursionLimit`, `ToolErrorMiddleware`, `ToolCallLimitMiddleware`, and structured fallbacks.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangChain (`langchain`) + LangGraph (`langgraph` / `@langchain/langgraph`) |
| **Level** | Intermediate |
| **Prerequisites** | [Python Setup](../00-setup/02-setup-python.md), [TypeScript Setup](../00-setup/03-setup-typescript.md), [Memory & State](./07-memory-and-state-link-to-langgraph.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete (verified offline in `LC-scratch` with fake models) |
| **Python Baseline** | `langchain >= 1.6.0`, `langgraph >= 1.3.3`, Python 3.12+ |
| **TypeScript Baseline** | `langchain >= 1.6.11`, `@langchain/langgraph >= 1.8.0`, Node 22 LTS, TS 5.x |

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
- **What It Is:** Four complementary guardrails that keep an autonomous agent bounded, recoverable, and predictable in production:
  1. **`ToolErrorMiddleware` / `toolErrorMiddleware`:** Intercepts exceptions raised inside tools and converts them into a `ToolMessage` sent back to the model so the LLM can self-correct (e.g., fix arguments or pick a fallback tool) instead of crashing the graph.
  2. **`ToolCallLimitMiddleware` / `toolCallLimitMiddleware` (and `ModelCallLimitMiddleware`):** Enforces per-run (`run_limit` / `runLimit`) or per-thread (`thread_limit` / `threadLimit`) call budgets with graceful `exit_behavior="continue"` (forces a final answer) or `"error"`.
  3. **`recursion_limit` / `recursionLimit`:** LangGraph's hard ceiling on total graph supersteps (default `25`). When exceeded, LangGraph raises `GraphRecursionError`.
  4. **Structured Fallback:** Catch `GraphRecursionError` (or use `ModelFallbackMiddleware`) at the application boundary to return a deterministic, schema-valid degraded response.
- **Setup Reference:** Provider interfaces and fake models live once in [`00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

---

## 2. Architecture & Flow

```mermaid
flowchart TD
    Start["invoke(input, recursion_limit=N)"] --> Step{"Superstep <= N?"}
    Step -->|"No"| Recurse["Raise GraphRecursionError -> Structured Fallback"]
    Step -->|"Yes"| Model["Model Node (ModelCallLimitMiddleware)"]
    Model -->|"Tool Call"| Limit{"ToolCallLimitMiddleware"}
    Limit -->|"Exceeded (continue)"| StopMsg["Return limit ToolMessage -> Final Answer"]
    Limit -->|"Allowed"| ToolExec["Execute Tool (ToolErrorMiddleware)"]
    ToolExec -->|"Exception"| ErrMsg["on_error(exc, request) -> ToolMessage"]
    ToolExec -->|"Success"| OkMsg["ToolMessage -> Model"]
    ErrMsg --> Model
    OkMsg --> Model
    Model -->|"Final Text"| Done["Return Agent Response"]
```

---

## 3. Python Implementation
> **Setup:** Uses the shared fake-model pattern from [`00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

```python
from typing import Any

from langchain.agents import create_agent
from langchain.agents.middleware import ToolCallLimitMiddleware, ToolErrorMiddleware
from langchain_core.language_models.fake_chat_models import GenericFakeChatModel
from langchain_core.messages import AIMessage, ToolMessage
from langchain_core.tools import tool
from langgraph.errors import GraphRecursionError


class FakeToolChatModel(GenericFakeChatModel):
    def bind_tools(self, tools, **kwargs):
        return self


@tool
def flaky_lookup(item_id: str) -> str:
    """Lookup item that raises on bad input."""
    if item_id == "bad":
        raise RuntimeError("Upstream 503 for item 'bad'")
    return f"item:{item_id}=ok"


# 1) ToolErrorMiddleware: on_error receives (exc, request)
def handle_tool_error(exc: Exception, request: Any) -> str:
    return f"Handled tool error in {request.tool_call['name']}: {exc}. Try another item_id."


err_model = FakeToolChatModel(
    messages=iter([
        AIMessage(content="", tool_calls=[{"name": "flaky_lookup", "args": {"item_id": "bad"}, "id": "e1"}]),
        AIMessage(content="", tool_calls=[{"name": "flaky_lookup", "args": {"item_id": "good"}, "id": "e2"}]),
        AIMessage(content="Recovered: item:good=ok"),
    ])
)
err_agent = create_agent(
    err_model,
    [flaky_lookup],
    middleware=[ToolErrorMiddleware(on_error=handle_tool_error)],
)
res = err_agent.invoke({"messages": [("user", "Check bad then good")]})
print("ToolMessages:", [m.content for m in res["messages"] if isinstance(m, ToolMessage)])
print("Recovered final:", res["messages"][-1].content)

# 2) recursion_limit -> GraphRecursionError
loop_model = FakeToolChatModel(
    messages=iter([
        AIMessage(content="", tool_calls=[{"name": "flaky_lookup", "args": {"item_id": "good"}, "id": f"l{i}"}])
        for i in range(10)
    ])
)
loop_agent = create_agent(loop_model, [flaky_lookup])
try:
    loop_agent.invoke({"messages": [("user", "Loop forever")]}, config={"recursion_limit": 4})
except GraphRecursionError as exc:
    print("Caught GraphRecursionError:", type(exc).__name__)

# 3) ToolCallLimitMiddleware: graceful stop after run_limit
capped_model = FakeToolChatModel(
    messages=iter(
        [
            AIMessage(content="", tool_calls=[{"name": "flaky_lookup", "args": {"item_id": "good"}, "id": f"c{i}"}])
            for i in range(4)
        ]
        + [AIMessage(content="Stopped cleanly after tool limit.")]
    )
)
capped_agent = create_agent(
    capped_model,
    [flaky_lookup],
    middleware=[ToolCallLimitMiddleware(run_limit=1, exit_behavior="continue")],
)
capped_res = capped_agent.invoke({"messages": [("user", "Try many calls")]})
print("ToolCallLimitMiddleware final:", capped_res["messages"][-1].content)
```

**Observed Output (Python, scratch-verified):**
```text
ToolMessages: ["Handled tool error in flaky_lookup: Upstream 503 for item 'bad'. Try another item_id.", 'item:good=ok']
Recovered final: Recovered: item:good=ok
Caught GraphRecursionError: GraphRecursionError
ToolCallLimitMiddleware final: Stopped cleanly after tool limit.
```

---

## 4. TypeScript Implementation
> **Setup:** Uses `FakeToolCallingModel` from `langchain` following [`00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

```typescript
import {
  createAgent,
  FakeToolCallingModel,
  tool,
  toolCallLimitMiddleware,
  toolErrorMiddleware,
} from "langchain";
import { GraphRecursionError } from "@langchain/langgraph";
import { z } from "zod";

const flakyLookup = tool(
  async ({ itemId }) => {
    if (itemId === "bad") {
      throw new Error("Upstream 503 for item 'bad'");
    }
    return `item:${itemId}=ok`;
  },
  {
    name: "flaky_lookup",
    description: "Lookup item that throws on bad input.",
    schema: z.object({ itemId: z.string() }),
  }
);

// 1) toolErrorMiddleware
const errModel = new FakeToolCallingModel({
  toolCalls: [
    [{ name: "flaky_lookup", args: { itemId: "bad" }, id: "e1" }],
    [{ name: "flaky_lookup", args: { itemId: "good" }, id: "e2" }],
    [],
  ],
});
const errAgent = createAgent({
  model: errModel,
  tools: [flakyLookup],
  middleware: [
    toolErrorMiddleware({
      onError: (err, request) =>
        `Handled tool error in ${request.toolCall.name}: ${(err as Error).message}. Try another itemId.`,
    }),
  ],
});
const errRes = await errAgent.invoke({
  messages: [{ role: "user", content: "Check bad then good" }],
});
console.log(
  "ToolMessages:",
  errRes.messages.filter((m) => m.getType() === "tool").map((m) => m.content)
);

// 2) recursionLimit -> GraphRecursionError
const loopModel = new FakeToolCallingModel({
  toolCalls: Array.from({ length: 10 }, (_, i) => [
    { name: "flaky_lookup", args: { itemId: "good" }, id: `l${i}` },
  ]),
});
const loopAgent = createAgent({ model: loopModel, tools: [flakyLookup] });
try {
  await loopAgent.invoke(
    { messages: [{ role: "user", content: "Loop forever" }] },
    { recursionLimit: 4 }
  );
} catch (err) {
  if (err instanceof GraphRecursionError) {
    console.log("Caught GraphRecursionError:", err.name);
  }
}

// 3) toolCallLimitMiddleware
const cappedModel = new FakeToolCallingModel({
  toolCalls: [
    [{ name: "flaky_lookup", args: { itemId: "good" }, id: "c0" }],
    [{ name: "flaky_lookup", args: { itemId: "good" }, id: "c1" }],
    [],
  ],
});
const cappedAgent = createAgent({
  model: cappedModel,
  tools: [flakyLookup],
  middleware: [toolCallLimitMiddleware({ runLimit: 1, exitBehavior: "continue" })],
});
const cappedRes = await cappedAgent.invoke({
  messages: [{ role: "user", content: "Try many calls" }],
});
console.log(
  "toolCallLimitMiddleware final:",
  cappedRes.messages[cappedRes.messages.length - 1].content
);
```

**Observed Output (TypeScript, scratch-verified):**
```text
ToolMessages: [
  "Handled tool error in flaky_lookup: Upstream 503 for item 'bad'. Try another itemId.",
  'item:good=ok'
]
Caught GraphRecursionError: GraphRecursionError
toolCallLimitMiddleware final: Tool call limit exceeded. Do not make additional tool calls.
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Recursion Config Key** | `config={"recursion_limit": 4}` | `{ recursionLimit: 4 }` | Snake_case vs camelCase |
| **Tool Error Middleware** | `ToolErrorMiddleware(on_error=fn)` (`fn(exc, request)`) | `toolErrorMiddleware({ onError: fn })` (`fn(err, request)`) | Both pass `(error, request)`—single-arg handlers raise `TypeError` in Python |
| **Tool Call Limit** | `ToolCallLimitMiddleware(run_limit=1, exit_behavior="continue")` | `toolCallLimitMiddleware({ runLimit: 1, exitBehavior: "continue" })` | Both support `run` and `thread` limits |
| **Feature Parity** | Full | Full | Identical `GraphRecursionError` and middleware semantics |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Wrap agent invocation behind an `AgentRunner` `Protocol` (Python) or `interface` (TypeScript) that catches `GraphRecursionError` and returns a typed `AgentResult` (`ok: boolean`, `answer`, `fallback_reason`).
- **Caching & Queues:** Track per-tenant tool-call budgets and circuit-breaker state in Redis (incremented atomically via `INCR` + `EXPIRE`), and publish repeated `GraphRecursionError` traces to a Redis dead-letter queue for offline prompt/tool debugging.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Defining `on_error(exc)` with 1 arg in Python | Python | `TypeError: ... takes 1 positional argument but 2 were given` | Always accept `(exc, request)` in `ToolErrorMiddleware(on_error=...)` |
| Setting `recursion_limit` too low for multi-tool runs | Both | Legitimate 5-tool workflows fail prematurely | Count 2 supersteps per tool round-trip (model + tools) + 2; use `ToolCallLimitMiddleware` for finer caps |
| Returning raw stack traces in `ToolMessage` | Both | Leaks internal paths/SQL to LLM and wastes tokens | Return concise, actionable error hints (`"Invalid date format; expected YYYY-MM-DD"`) |
| Catching `GraphRecursionError` silently with `""` | Both | UI shows blank response | Return a structured fallback message with partial progress or escalation link |

---

## 8. When to Use (and When NOT to Use)
- **Use Always in Production:** Every `create_agent` / `createAgent` deployment should set `ToolErrorMiddleware`, a `ToolCallLimitMiddleware` (or `ModelCallLimitMiddleware`), and an explicit `recursion_limit` / `recursionLimit` with a `GraphRecursionError` handler.
- **Avoid / Simplify When:** You are running a deterministic linear chain (`RunnableSequence` with `.with_fallbacks()`) that has no agent loop—use [`01-core/15-errors-and-fallbacks.md`](../01-core/15-errors-and-fallbacks.md) instead.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] What is `recursion_limit` in LangGraph / LangChain agents, and what happens when it is hit?</summary>

- **Concise Answer:** It is the maximum number of graph supersteps allowed in a single `invoke`/`stream` call (default `25`); exceeding it raises `GraphRecursionError`.
- **Go Deeper:** Each ReAct cycle consumes 2 supersteps (model node + tool node), so a `recursion_limit` of `25` allows roughly 12 tool-calling rounds before halting.
- **Common Trap:** Assuming `recursion_limit` counts only LLM calls or only tool calls—it counts every node execution step in the compiled graph.
</details>

<details>
<summary>2. [Intermediate] How does `ToolErrorMiddleware` differ from `ToolRetryMiddleware`?</summary>

- **Concise Answer:** `ToolRetryMiddleware` automatically retries transient tool failures (e.g., network timeouts) with backoff, while `ToolErrorMiddleware` catches remaining exceptions and formats them into a `ToolMessage` for the LLM to reason about.
- **Go Deeper:** Compose them together: retry transient `503`s first, and if retries exhaust or a `400` validation error occurs, let `ToolErrorMiddleware` guide the model to fix its arguments.
- **Common Trap:** Retrying deterministic validation errors (like `ValueError` on bad SQL) instead of feeding the error back to the model via `ToolErrorMiddleware`.
</details>

<details>
<summary>3. [Advanced] How do you combine `ToolCallLimitMiddleware`, `recursion_limit`, and structured fallbacks for a production SLA?</summary>

- **Concise Answer:** Use `ToolCallLimitMiddleware(exit_behavior="continue")` as the soft budget so the model can still synthesize a final answer, and `recursion_limit` + `GraphRecursionError` catch as the hard circuit breaker returning a structured fallback.
- **Go Deeper:** Soft limits preserve user experience by letting the agent summarize partial findings; hard limits guarantee bounded latency and cost even if the model ignores instructions.
- **Common Trap:** Using `exit_behavior="error"` everywhere when a graceful partial summary is preferable.
</details>

---

## 10. Further Reading
- [Errors & Fallbacks (Core Chains)](../01-core/15-errors-and-fallbacks.md)
- [Official Python LangChain Docs](https://python.langchain.com/docs/introduction/)
- [Official TypeScript LangChain Docs](https://js.langchain.com/docs/introduction/)

---

**Navigation:** [Prev: Memory & State (Link to LangGraph)](./07-memory-and-state-link-to-langgraph.md) | [Module Index](./README.md) | [Next: Memory](../04-memory/README.md)
