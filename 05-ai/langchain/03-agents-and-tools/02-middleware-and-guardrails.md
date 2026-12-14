# Middleware & Guardrails (`AgentMiddleware`, PII, Summarization, Tool Errors) (Dual-Language Framework Note)

> Composable agent lifecycle hooks in Python and TypeScript using `AgentMiddleware` / `createMiddleware`, `SummarizationMiddleware`, `PIIMiddleware` / `piiMiddleware` (replacing `piiRedactionMiddleware`), and `ToolErrorMiddleware`.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangChain (`langchain`) |
| **Level** | Intermediate |
| **Prerequisites** | [01-agents-with-the-current-constructor.md](./01-agents-with-the-current-constructor.md) |
| **Time to Read** | 25–30 minutes |
| **Status** | Complete |
| **Python Baseline** | `langchain 1.6.0`, Python `3.14.0` |
| **TypeScript Baseline** | `langchain ^1.6.11`, Node `v24.11.1` |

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
- **What It Is:** Middleware is an ordered stack of lifecycle interceptors passed to `create_agent(..., middleware=[...])` / `createAgent({ ..., middleware: [...] })`. Built-in middleware handles PII redaction, conversation summarization, tool error recovery, rate/call limits, and human-in-the-loop approvals.
- **Why It Exists:** Without middleware, cross-cutting guardrails (redacting emails before the LLM sees them, catching tool exceptions without crashing the graph, summarizing long histories) leak into every tool and prompt. Middleware isolates them cleanly.
- **Setup Reference:** Shared fake models and environment setup live in [../00-setup/04-provider-interface-and-fake-model.md](../00-setup/04-provider-interface-and-fake-model.md).

---

## 2. Architecture & Flow

```mermaid
flowchart LR
    In["Input Messages"] --> PII["PIIMiddleware / piiMiddleware"]
    PII --> Sum["SummarizationMiddleware"]
    Sum --> BM["Custom before_model / beforeModel"]
    BM --> LLM["Model Call"]
    LLM -->|tool_calls| WTC["wrap_tool_call / wrapToolCall + ToolErrorMiddleware"]
    WTC --> Tool["Tool Execution"]
    Tool -->|ToolMessage| BM
    LLM -->|final| Out["Output"]
```

---

## 3. Python Implementation
> **Setup:** Uses `FakeToolChatModel` pattern from [../00-setup/04-provider-interface-and-fake-model.md](../00-setup/04-provider-interface-and-fake-model.md).

```python
from typing import Any

from langchain.agents import create_agent
from langchain.agents.middleware import (
    AgentMiddleware,
    AgentState,
    PIIMiddleware,
    SummarizationMiddleware,
    ToolCallRequest,
    ToolErrorMiddleware,
)
from langchain.tools import ToolException, tool
from langchain_core.language_models.fake_chat_models import GenericFakeChatModel
from langchain_core.messages import AIMessage, HumanMessage


class FakeToolChatModel(GenericFakeChatModel):
    def bind_tools(self, tools: Any, **kwargs: Any) -> Any:
        return self


class AuditMiddleware(AgentMiddleware):
    def before_model(self, state: AgentState, runtime: Any) -> dict[str, Any] | None:
        print(f"[Audit] before_model msg_count={len(state['messages'])}")
        return None

    def wrap_tool_call(self, request: ToolCallRequest, handler: Any) -> Any:
        print(f"[Audit] wrap_tool_call tool={request.tool_call['name']}")
        return handler(request)


@tool
def risky_lookup(item_id: str) -> str:
    """Simulate a failing downstream API call."""
    raise ToolException(f"Downstream timeout for {item_id}")


fake_llm = FakeToolChatModel(
    messages=iter([
        AIMessage(
            content="",
            tool_calls=[{"name": "risky_lookup", "args": {"item_id": "sku-9"}, "id": "call_risky_1", "type": "tool_call"}],
        ),
        AIMessage(content="Handled the tool failure safely."),
    ])
)

agent = create_agent(
    model=fake_llm,
    tools=[risky_lookup],
    middleware=[
        AuditMiddleware(),
        PIIMiddleware("email", strategy="redact", apply_to_input=True),
        ToolErrorMiddleware(on_error=lambda exc, req: f"Safe fallback ({req.tool_call['name']}): {exc}"),
    ],
)
res = agent.invoke({"messages": [HumanMessage(content="Contact alice@example.com for sku-9")]})
print("redacted_input:", res["messages"][0].content)
print("tool_error_msg:", res["messages"][2].content)
print("mw_final:", res["messages"][-1].content)

sum_mw = SummarizationMiddleware(
    model=FakeToolChatModel(messages=iter([AIMessage(content="Summary: user asked about Tokyo.")])),
    trigger=("messages", 10),
    keep=("messages", 4),
)
print("summarization_mw:", type(sum_mw).__name__, sum_mw.trigger, sum_mw.keep)
```

**Observed Output (Python, scratch-verified):**
```text
[Audit] before_model msg_count=1
[Audit] wrap_tool_call tool=risky_lookup
[Audit] before_model msg_count=3
redacted_input: Contact [REDACTED_EMAIL] for sku-9
tool_error_msg: Safe fallback (risky_lookup): Downstream timeout for sku-9
mw_final: Handled the tool failure safely.
summarization_mw: SummarizationMiddleware ('messages', 10) ('messages', 4)
```

---

## 4. TypeScript Implementation
> **Setup:** Uses `FakeToolCallingModel` from `langchain`. Note: in `langchain ^1.6.11`, `piiRedactionMiddleware` is deprecated in favor of `piiMiddleware`.

```typescript
import {
  createAgent,
  createMiddleware,
  FakeToolCallingModel,
  HumanMessage,
  piiMiddleware,
  summarizationMiddleware,
  tool,
  toolErrorMiddleware,
} from "langchain";
import { z } from "zod";

const auditMiddleware = createMiddleware({
  name: "AuditMiddleware",
  beforeModel: (state) => {
    console.log(`[TS Audit] beforeModel msg_count=${state.messages.length}`);
  },
  wrapToolCall: async (request, handler) => {
    console.log(`[TS Audit] wrapToolCall tool=${request.toolCall.name}`);
    return handler(request);
  },
});

const riskyLookup = tool(
  async ({ itemId }) => {
    throw new Error(`Downstream timeout for ${itemId}`);
  },
  {
    name: "risky_lookup",
    description: "Simulate a failing downstream API call.",
    schema: z.object({ itemId: z.string() }),
  }
);

const fakeModel = new FakeToolCallingModel({
  toolCalls: [
    [{ name: "risky_lookup", args: { itemId: "sku-9" }, id: "call_risky_1" }],
    [],
  ],
});

const agent = createAgent({
  model: fakeModel,
  tools: [riskyLookup],
  middleware: [
    auditMiddleware,
    piiMiddleware("email", { strategy: "redact", applyToInput: true }),
    toolErrorMiddleware({
      onError: (err, req) =>
        `Safe fallback (${req.toolCall.name}): ${(err as Error).message}`,
    }),
  ],
});

const res = await agent.invoke({
  messages: [new HumanMessage("Contact alice@example.com for sku-9")],
});
console.log("ts_redacted_input:", res.messages[0]?.content);
console.log("ts_tool_error_msg:", res.messages[2]?.content);

const sumMw = summarizationMiddleware({
  model: new FakeToolCallingModel({}),
  trigger: { messages: 10 },
  keep: { messages: 4 },
});
console.log("ts_summarization_mw:", sumMw.name);
```

**Observed Output (TypeScript, scratch-verified):**
```text
[TS Audit] beforeModel msg_count=1
[TS Audit] wrapToolCall tool=risky_lookup
[TS Audit] beforeModel msg_count=3
ts_redacted_input: Contact [REDACTED_EMAIL] for sku-9
ts_tool_error_msg: Safe fallback (risky_lookup): Downstream timeout for sku-9
ts_summarization_mw: SummarizationMiddleware
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Custom Middleware** | Subclass `AgentMiddleware` (or `@before_model`, `@wrap_tool_call` decorators) | `createMiddleware({ name, beforeModel, wrapToolCall, ... })` | Both compose in list order |
| **PII Redaction** | `PIIMiddleware("email", strategy="redact")` | `piiMiddleware("email", { strategy: "redact" })` | `piiRedactionMiddleware` in TS `1.6.11` logs a deprecation warning; prefer `piiMiddleware` |
| **Tool Error Handler** | `ToolErrorMiddleware(on_error=lambda exc, req: ...)` | `toolErrorMiddleware({ onError: (err, req) => ... })` | `on_error` / `onError` receives **two** arguments: `(error, request)` |
| **Summarization Trigger** | `trigger=("messages", 10), keep=("messages", 4)` | `trigger: { messages: 10 }, keep: { messages: 4 }` | Tuple syntax in Python vs object syntax in TypeScript |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Pass a lightweight `ChatProvider` model (configured via `MODEL_NAME`) into `SummarizationMiddleware` so summarization can use a cheaper/faster model than the main reasoning agent.
- **Caching & Queues:** Store PII redaction audit events and guardrail violations asynchronously in a Redis queue rather than blocking the agent response path; cache repeated summarization outputs or policy checks in Redis when appropriate.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| `on_error=lambda err: ...` (1 arg) | Python | `TypeError: <lambda>() takes 1 positional argument but 2 were given` | Always accept `(exc, request)` in `ToolErrorMiddleware.on_error` |
| Using `piiRedactionMiddleware` in new TS code | TypeScript | Console deprecation warning in `langchain 1.6.11` | Use `piiMiddleware("email", { strategy: "redact" })` |
| Wrong middleware ordering | Both | LLM sees raw PII before redaction runs | Place `PIIMiddleware` before logging/summarization/model hooks |
| Swallowing fatal auth errors in `ToolErrorMiddleware` | Both | Agent loops retrying an unrecoverable 401/403 | Filter `tools=[...]` or re-raise non-transient errors |

---

## 8. When to Use (and When NOT to Use)
- **Use When:** You need reusable, cross-cutting guardrails (PII masking, error sanitization, context compression, call limits) across multiple agents.
- **Avoid / Simplify When:** Logic is specific to a single tool's validation—handle it inside that tool's Pydantic/Zod schema or function body.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] What is the difference between before_model and wrap_tool_call middleware hooks?</summary>

- **Concise Answer:** `before_model` inspects or transforms agent state/messages right before an LLM call, while `wrap_tool_call` intercepts individual tool executions (around `handler(request)`) for logging, retries, or error fallback.
- **Go Deeper:** `wrap_tool_call` can short-circuit tool execution and return a `ToolMessage` directly without calling `handler(request)`.
- **Common Trap:** Trying to catch tool exceptions in `after_model`—tool execution happens in the tool node, so use `wrap_tool_call` / `ToolErrorMiddleware`.
</details>

<details>
<summary>2. [Intermediate] How does SummarizationMiddleware prevent context window overflow in long-running agents?</summary>

- **Concise Answer:** When message count or token count crosses `trigger`, it invokes a summarizer model on older messages and replaces them with a concise summary while preserving the most recent `keep` messages.
- **Go Deeper:** You can pass a smaller/cheaper model to `SummarizationMiddleware` than the primary agent model to cut latency and cost.
- **Common Trap:** Setting `keep` too small and losing the active `AIMessage(tool_calls=...)` / `ToolMessage` pair mid-turn.
</details>

<details>
<summary>3. [Advanced] Why does middleware ordering matter when combining PII redaction, auditing, and tool error handling?</summary>

- **Concise Answer:** Middleware executes in declared order: putting `PIIMiddleware` first ensures downstream audit logs, summarizers, and the LLM only ever see `[REDACTED_*]` tokens instead of raw secrets.
- **Go Deeper:** Similarly, placing `AuditMiddleware` outside `ToolErrorMiddleware` lets you log the original exception or the sanitized fallback depending on which wraps which.
- **Common Trap:** Enabling `apply_to_input=True` without `apply_to_tool_results=True` when external tools (CRM/DB) also return PII.
</details>

---

## 10. Further Reading
- [LangChain Python Middleware Docs](https://python.langchain.com/docs/introduction/)
- [LangChain JS/TS Middleware Docs](https://js.langchain.com/docs/introduction/)
- [LangChain v1 Middleware Reference](https://docs.langchain.com/)

---

**Navigation:** [Prev: 01 Agents with the Current Constructor](./01-agents-with-the-current-constructor.md) | [Module Index](./README.md) | [Next: 03 Human-in-the-Loop Basics](./03-human-in-the-loop-basics.md)
