# Agents with the Current Constructor (`create_agent` / `createAgent`) (Dual-Language Framework Note)

> Building tool-calling agents in LangChain v1.x with `create_agent` (Python) and `createAgent` (TypeScript), replacing deprecated `AgentExecutor` and `initialize_agent`.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangChain (`langchain`) + LangGraph runtime |
| **Level** | Beginner–Intermediate |
| **Prerequisites** | [00-tool-design-and-schemas.md](./00-tool-design-and-schemas.md), [../00-setup/04-provider-interface-and-fake-model.md](../00-setup/04-provider-interface-and-fake-model.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete |
| **Python Baseline** | `langchain 1.6.0`, `langgraph 1.3.3`, Python `3.14.0` |
| **TypeScript Baseline** | `langchain ^1.6.11`, `@langchain/langgraph ^1.8.0`, Node `v24.11.1` |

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
- **What It Is:** `create_agent` (Python) and `createAgent` (TypeScript) are LangChain v1.x's unified agent constructors. Under the hood, they compile a LangGraph `StateGraph` containing a model node, a tool-execution node, and middleware hooks.
- **Why It Exists:** Legacy `AgentExecutor` and `initialize_agent` relied on brittle string/ReAct prompt parsing and lacked native persistence, streaming, and human-in-the-loop interrupts. `create_agent` / `createAgent` also supersede `langgraph.prebuilt.create_react_agent` by adding first-class `middleware`, `context_schema`, and `response_format` strategies.
- **Legacy Deprecation Note:** `AgentExecutor`, `initialize_agent`, and `ConversationBufferMemory` are **deprecated** in LangChain v1.x (moved to `langchain-classic` in Python). Do not use them for new code.
- **Setup Reference:** Shared `MODEL_NAME` config and fake models live in [../00-setup/04-provider-interface-and-fake-model.md](../00-setup/04-provider-interface-and-fake-model.md).

---

## 2. Architecture & Flow

```mermaid
flowchart LR
    In["HumanMessage(s)"] --> Model["Model Node (ChatProvider + system_prompt)"]
    Model -->|has tool_calls| Tools["Tool Node (execute + ToolMessage)"]
    Tools --> Model
    Model -->|no tool_calls| Out["Final AIMessage / structured_response"]
```

---

## 3. Python Implementation
> **Setup:** Uses `FakeToolChatModel` pattern from [../00-setup/04-provider-interface-and-fake-model.md](../00-setup/04-provider-interface-and-fake-model.md).

```python
from dataclasses import dataclass
from typing import Any

from langchain.agents import create_agent
from langchain.tools import ToolRuntime, tool
from langchain_core.language_models.fake_chat_models import GenericFakeChatModel
from langchain_core.messages import AIMessage, HumanMessage


class FakeToolChatModel(GenericFakeChatModel):
    def bind_tools(self, tools: Any, **kwargs: Any) -> Any:
        return self


@dataclass
class UserContext:
    user_id: str


@tool
def get_weather(city: str, unit: str = "celsius", runtime: ToolRuntime[UserContext] = None) -> str:  # type: ignore[assignment]
    """Look up current weather for a city (read-only)."""
    uid = runtime.context.user_id if runtime and runtime.context else "anon"
    call_id = runtime.tool_call_id if runtime else "none"
    return f"[{uid} | {call_id}] {city}: 22 {unit}"


fake_llm = FakeToolChatModel(
    messages=iter([
        AIMessage(
            content="",
            tool_calls=[{"name": "get_weather", "args": {"city": "Tokyo", "unit": "celsius"}, "id": "call_weather_1", "type": "tool_call"}],
        ),
        AIMessage(content="It is currently 22 celsius in Tokyo."),
    ])
)

agent = create_agent(
    model=fake_llm,
    tools=[get_weather],
    system_prompt="You are a concise weather assistant.",
    context_schema=UserContext,
)
result = agent.invoke(
    {"messages": [HumanMessage(content="Weather in Tokyo?")]},
    context=UserContext(user_id="u_42"),
)
print("agent_msgs:", [type(m).__name__ for m in result["messages"]])
print("tool_msg:", result["messages"][2].content)
print("final_answer:", result["messages"][-1].content)
```

**Observed Output (Python, scratch-verified):**
```text
agent_msgs: ['HumanMessage', 'AIMessage', 'ToolMessage', 'AIMessage']
tool_msg: [u_42 | call_weather_1] Tokyo: 22 celsius
final_answer: It is currently 22 celsius in Tokyo.
```

---

## 4. TypeScript Implementation
> **Setup:** Uses `FakeToolCallingModel` from `langchain` (see [../00-setup/04-provider-interface-and-fake-model.md](../00-setup/04-provider-interface-and-fake-model.md)).

```typescript
import { createAgent, FakeToolCallingModel, HumanMessage, tool } from "langchain";
import { z } from "zod";

const getWeather = tool(
  async ({ city, unit }) => `${city}: 22 ${unit}`,
  {
    name: "get_weather",
    description: "Look up current weather for a city.",
    schema: z.object({
      city: z.string(),
      unit: z.string().default("celsius"),
    }),
  }
);

const fakeModel = new FakeToolCallingModel({
  toolCalls: [
    [{ name: "get_weather", args: { city: "Tokyo", unit: "celsius" }, id: "call_weather_1" }],
    [],
  ],
});

const agent = createAgent({
  model: fakeModel,
  tools: [getWeather],
  systemPrompt: "You are a concise weather assistant.",
});

const res = await agent.invoke({
  messages: [new HumanMessage("Weather in Tokyo?")],
});
console.log("ts_agent_msgs:", res.messages.map((m) => m.constructor.name));
console.log("ts_tool_msg:", res.messages[2]?.content);
console.log("ts_final_answer:", res.messages[res.messages.length - 1]?.content);
```

**Observed Output (TypeScript, scratch-verified):**
```text
ts_agent_msgs: [ 'HumanMessage', 'AIMessage', 'ToolMessage', 'AIMessage' ]
ts_tool_msg: Tokyo: 22 celsius
ts_final_answer: You are a concise weather assistant.-Weather in Tokyo?-You are a concise weather assistant.-Weather in Tokyo?-Tokyo: 22 celsius
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Package / Import** | `from langchain.agents import create_agent` | `import { createAgent } from "langchain"` | Both accept either a `MODEL_NAME` string or a `BaseChatModel` instance |
| **System Prompt** | `system_prompt="..."` | `systemPrompt="..."` | Accepts string or `SystemMessage` |
| **Runtime Context** | `context_schema=UserContext` + `context=...` | `contextSchema` + `context` in invoke options | Typed via dataclass/Pydantic (Py) or Zod/TS type (TS) |
| **Fake Tool Model** | `GenericFakeChatModel` subclass with `bind_tools` | Built-in `FakeToolCallingModel` from `langchain` | TS `FakeToolCallingModel` echoes prompt history once `toolCalls` array is exhausted |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Pass `provider.get_chat_model()` / `provider.getChatModel()` into `create_agent` / `createAgent` so production uses `MODEL_NAME` while tests inject `FakeToolChatModel` / `FakeToolCallingModel`.
- **Caching & Queues:** Cache deterministic read-only sub-tool calls in Redis rather than caching whole multi-turn agent state; enqueue async post-run evaluations or trace exports via Redis queues.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Using `AgentExecutor` or `initialize_agent` | Both | Deprecation warnings, missing `langchain-classic` imports, no middleware/HITL | Migrate to `create_agent` / `createAgent` |
| Passing `FakeListChatModel` without `bind_tools` | Python | `NotImplementedError` when `create_agent` binds tools | Subclass `GenericFakeChatModel` with `bind_tools` returning `self` |
| Missing recursion/call limits in prod | Both | Runaway tool-call loops burn tokens | Add `ModelCallLimitMiddleware` / `ToolCallLimitMiddleware` or `recursion_limit` |
| Mutating shared global state in tools | Both | Race conditions during parallel tool calls | Keep tools pure or scope state to `ToolRuntime` / thread checkpointer |

---

## 8. When to Use (and When NOT to Use)
- **Use When:** You need a standard ReAct-style tool-calling loop with middleware, structured output, or human-in-the-loop interrupts.
- **Avoid / Simplify When:** You have a fixed 2-step workflow (e.g., always retrieve then summarize) or complex custom branching—use a plain function/LCEL chain or explicit LangGraph `StateGraph`.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why did LangChain v1 replace AgentExecutor and initialize_agent with create_agent / createAgent?</summary>

- **Concise Answer:** `create_agent` / `createAgent` runs on LangGraph, giving native checkpointing, streaming, human-in-the-loop interrupts, and composable middleware instead of brittle prompt-parsed loops.
- **Go Deeper:** Legacy `AgentExecutor` lived in `langchain.agents` in v0.x and is now relegated to `langchain-classic`.
- **Common Trap:** Mixing `langchain-classic` memory classes (`ConversationBufferMemory`) with `create_agent` instead of using a LangGraph checkpointer (`InMemorySaver` / `MemorySaver`).
</details>

<details>
<summary>2. [Intermediate] What happens inside create_agent when a model returns an AIMessage with tool_calls?</summary>

- **Concise Answer:** The compiled LangGraph routes from the model node to the tool node, executes each tool (optionally in parallel), appends `ToolMessage` results to `messages`, and loops back to the model node until no `tool_calls` remain.
- **Go Deeper:** Middleware hooks (`before_model`, `after_model`, `wrap_tool_call`) wrap each transition without modifying graph topology.
- **Common Trap:** Forgetting that `ToolMessage.tool_call_id` must match `AIMessage.tool_calls[i]["id"]`.
</details>

<details>
<summary>3. [Advanced] How do you unit-test a create_agent workflow deterministically in CI?</summary>

- **Concise Answer:** Inject a fake chat model (`FakeToolChatModel` in Python or `FakeToolCallingModel` in TS) that emits scripted `tool_calls` followed by a final answer, and assert on `messages` and tool side effects.
- **Go Deeper:** Combine with `InMemorySaver` / `MemorySaver` to test multi-turn memory and interrupt/resume flows offline.
- **Common Trap:** Mocking `agent.invoke` itself, which skips testing tool schema binding, `ToolRuntime` injection, and middleware execution.
</details>

---

## 10. Further Reading
- [LangChain Python Agents Docs](https://python.langchain.com/docs/introduction/)
- [LangChain JS/TS Agents Docs](https://js.langchain.com/docs/introduction/)
- [LangChain v1 Migration Guide](https://docs.langchain.com/)

---

**Navigation:** [Prev: 00 Tool Design & Schemas](./00-tool-design-and-schemas.md) | [Module Index](./README.md) | [Next: 02 Middleware & Guardrails](./02-middleware-and-guardrails.md)
