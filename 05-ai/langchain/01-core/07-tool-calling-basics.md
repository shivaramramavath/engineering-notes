# Tool Calling Basics (`@tool` / `tool()`, `bind_tools`) (Dual-Language Framework Note)

> Define typed tools, bind their schemas to a chat model, and inspect structured `tool_calls` payloads on `AIMessage`.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangChain |
| **Level** | Beginner |
| **Prerequisites** | [Provider Interface & Fake Model](../00-setup/04-provider-interface-and-fake-model.md), [Output Parsers](./06-output-parsers.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete |
| **Python Baseline** | `langchain-core >= 1.9.4`, Python 3.12+ |
| **TypeScript Baseline** | `@langchain/core >= 1.5.4`, `zod >= 3.23`, Node 22 LTS, TS 5.x |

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
- **What It Is:** Tool calling lets a chat model emit structured function-invocation requests (`tool_calls`) instead of—or alongside—plain text. LangChain's `@tool` (Python) and `tool()` (TypeScript) wrap functions with JSON schemas derived from type hints/docstrings or Zod, and `.bind_tools()` / `.bindTools()` attaches those schemas to model requests.
- **Why It Exists:** Models cannot execute code or query databases directly; `bind_tools` / `bindTools` gives the model a typed contract so your application (or `create_agent` / `createAgent`) can safely validate arguments, run the tool, and return a `ToolMessage` with matching `tool_call_id`.
- **Setup Reference:** Provider interfaces, fake/mock models, and env setup live once in [Provider Interface & Fake Model](../00-setup/04-provider-interface-and-fake-model.md).

---

## 2. Architecture & Flow

```mermaid
sequenceDiagram
    participant App as Application
    participant Model as Chat Model (bind_tools)
    participant Tool as Registered Tool
    App->>Tool: Define with @tool / tool()
    App->>Model: invoke(prompt) with bound schemas
    Model-->>App: AIMessage(tool_calls=[{name, args, id}])
    App->>Tool: invoke(tool_call.args)
    Tool-->>App: Tool result string / artifact
```

---

## 3. Python Implementation
> **Setup:** Uses shared fake model pattern from [Provider Interface & Fake Model](../00-setup/04-provider-interface-and-fake-model.md).

```python
from typing import Any
from langchain_core.language_models.fake_chat_models import GenericFakeChatModel
from langchain_core.messages import AIMessage
from langchain_core.tools import tool

@tool
def get_weather(city: str) -> str:
    """Return current weather for a city."""
    return f"Sunny in {city}"

class FakeToolChatModel(GenericFakeChatModel):
    def bind_tools(self, tools: Any, **kwargs: Any) -> Any:
        return self

tool_msg = AIMessage(
    content="",
    tool_calls=[{"name": "get_weather", "args": {"city": "Tokyo"}, "id": "call_1", "type": "tool_call"}],
)
fake_tool_llm = FakeToolChatModel(messages=iter([tool_msg])).bind_tools([get_weather])
ai_resp = fake_tool_llm.invoke("Weather in Tokyo?")

print("tool_calls:", ai_resp.tool_calls)
print("tool_result:", get_weather.invoke(ai_resp.tool_calls[0]["args"]))
```

**Observed Output (Python, scratch-verified):**
```text
tool_calls: [{'name': 'get_weather', 'args': {'city': 'Tokyo'}, 'id': 'call_1', 'type': 'tool_call'}]
tool_result: Sunny in Tokyo
```

---

## 4. TypeScript Implementation
> **Setup:** Uses shared fake model pattern from [Provider Interface & Fake Model](../00-setup/04-provider-interface-and-fake-model.md).

```typescript
import { FakeListChatModel } from "@langchain/core/utils/testing";
import { AIMessage } from "@langchain/core/messages";
import { tool } from "@langchain/core/tools";
import { z } from "zod";

const getWeather = tool(
  async ({ city }: { city: string }) => `Sunny in ${city}`,
  {
    name: "get_weather",
    description: "Return current weather for a city.",
    schema: z.object({ city: z.string() }),
  }
);

class FakeToolChatModel extends FakeListChatModel {
  bindTools(_tools: unknown[]) {
    return this;
  }
  override async invoke(_input: unknown): Promise<AIMessage> {
    return new AIMessage({
      content: "",
      tool_calls: [
        { name: "get_weather", args: { city: "Tokyo" }, id: "call_1", type: "tool_call" },
      ],
    });
  }
}

const fakeToolLlm = new FakeToolChatModel({ responses: [] }).bindTools([getWeather]);
const aiResp = await fakeToolLlm.invoke("Weather in Tokyo?");
console.log("tool_calls:", aiResp.tool_calls);
const toolResult = await getWeather.invoke(aiResp.tool_calls![0].args as { city: string });
console.log("tool_result:", toolResult);
```

**Observed Output (TypeScript, scratch-verified):**
```text
tool_calls: [
  {
    name: 'get_weather',
    args: { city: 'Tokyo' },
    id: 'call_1',
    type: 'tool_call'
  }
]
tool_result: Sunny in Tokyo
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Tool Definition** | `@tool` decorator on function | `tool(fn, { name, description, schema })` | Python infers schema from type hints + docstring; TS requires explicit Zod schema |
| **Binding Method** | `model.bind_tools([...])` | `model.bindTools([...])` | Snake_case vs camelCase |
| **Payload Inspection** | `ai_msg.tool_calls` (list of dicts) | `aiMsg.tool_calls` (optional array) | Same standardized keys: `name`, `args`, `id`, `type` |
| **Feature Parity** | Full | Full | Both support `tool_choice` and parallel tool calls |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Expose a model factory (`Protocol` in Python, `interface` in TypeScript) that returns a tool-capable `BaseChatModel` so switching providers or injecting `FakeToolChatModel` in tests requires zero changes to tool definitions or callers.
- **Caching & Queues:** Cache deterministic, read-only tool outputs (e.g., weather, currency, catalog lookups) in Redis by `(tool_name, canonical_args_hash)` with a short TTL. Push side-effecting tool requests (emails, webhooks, billing writes) onto a Redis-backed queue with idempotency keys (`tool_call_id`).

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Missing or vague tool docstring / description | Both | Model picks wrong tool or hallucinates argument values | Write concise action-oriented descriptions and `Field(description=...)` / `.describe()` |
| Expecting `bind_tools` to execute tools automatically | Both | App stops after receiving `AIMessage(content="", tool_calls=[...])` | `bind_tools` only requests calls; execute tools in a loop or use `create_agent` / `createAgent` |
| Omitting `tool_call_id` when returning `ToolMessage` | Both | Provider API rejects follow-up turn with 400 error | Always pass `tool_call_id=tc["id"]` (or pass the `ToolCall` directly to `tool.invoke(tc)`) |
| Mutating `FakeListChatModel` without `bindTools` | TypeScript | `TypeError: model.bindTools is not a function` in unit tests | Subclass `FakeListChatModel` with a `bindTools` stub as shown above |

---

## 8. When to Use (and When NOT to Use)
- **Use When:**
  - The model needs to decide *whether* and *which* external action/query to invoke based on user intent.
  - You want standardized `tool_calls` payloads across OpenAI, Anthropic, and Gemini.
- **Avoid / Simplify When:**
  - You always want a single structured JSON response with no external execution—use `.with_structured_output()` / `.withStructuredOutput()` (see [Structured Output](./05-structured-output.md)).
  - You need a full multi-step tool loop with retries and state—use `create_agent` / `createAgent` instead of hand-rolling the loop.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] What does .bind_tools() actually do, and does it execute the tool?</summary>

- **Concise Answer:** `.bind_tools()` / `.bindTools()` returns a new `Runnable` that passes the tool JSON schemas to the model API on every call; it does **not** execute the tools.
- **Go Deeper:** The model responds with `AIMessage.tool_calls`, and your application (or an agent runtime like `create_agent`) is responsible for invoking the matching tool and feeding back a `ToolMessage`.
- **Common Trap:** Assuming `model.bind_tools([fn]).invoke(...)` returns the tool's return value instead of an `AIMessage`.
</details>

<details>
<summary>2. [Intermediate] What fields are guaranteed in LangChain's normalized tool_calls payload?</summary>

- **Concise Answer:** Each entry in `AIMessage.tool_calls` has `name` (tool name), `args` (parsed argument dict/object), `id` (unique call ID), and `type` (`"tool_call"`).
- **Go Deeper:** Providers originally returned different wire formats (OpenAI `function_call`, Anthropic `tool_use` blocks); LangChain normalizes them into `tool_calls` and surfaces malformed JSON separately in `invalid_tool_calls`.
- **Common Trap:** Reading `additional_kwargs["tool_calls"]` (provider-specific raw payload) instead of `msg.tool_calls`.
</details>

<details>
<summary>3. [Advanced] How do you handle parallel tool calls safely in production?</summary>

- **Concise Answer:** Execute independent `tool_calls` concurrently (`asyncio.gather` / `Promise.all`), map each result back to its exact `tool_call_id` in a `ToolMessage`, and enforce idempotency for mutating tools.
- **Go Deeper:** If one tool fails, return an error `ToolMessage` with the same `tool_call_id` rather than crashing the whole turn—otherwise the conversation history becomes invalid for the next model call.
- **Common Trap:** Dropping a `tool_call_id` when a tool raises an exception, causing the next provider call to fail schema validation.
</details>

---

## 10. Further Reading
- [Python LangChain Docs](https://python.langchain.com/docs/introduction/)
- [TypeScript LangChain Docs](https://js.langchain.com/docs/introduction/)
- [LangChain v1 Docs](https://docs.langchain.com/)

---

**Navigation:** [Prev: Output Parsers](./06-output-parsers.md) | [Module Index](./README.md) | [Next: Streaming and Events](./08-streaming-and-events.md)
