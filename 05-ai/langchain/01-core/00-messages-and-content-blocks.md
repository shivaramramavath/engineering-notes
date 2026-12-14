# Messages & Content Blocks (Dual-Language Framework Note)

> Standard role-typed message objects (`SystemMessage`, `HumanMessage`, `AIMessage`, `ToolMessage`) and normalized multimodal `content_blocks` / `contentBlocks` across Python and TypeScript.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangChain (`langchain-core` / `@langchain/core`) |
| **Level** | Beginner |
| **Prerequisites** | [`../00-setup/README.md`](../00-setup/README.md), [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md) |
| **Time to Read** | 15–20 minutes |
| **Status** | Complete |
| **Python Baseline** | `langchain-core >= 1.9.4`, Python 3.12+ |
| **TypeScript Baseline** | `@langchain/core >= 1.5.4`, Node 22 LTS / 24, TS 5.x+ |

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
- **What It Is:** Chat models operate on ordered lists of typed messages rather than raw strings. The four core roles are:
  - `SystemMessage`: Behavioral instructions, constraints, and persona for the model.
  - `HumanMessage`: End-user input (plain text or multimodal blocks like images/audio/files).
  - `AIMessage`: Model output, including text, reasoning, and structured `tool_calls`.
  - `ToolMessage`: Execution result of a specific tool call, correlated back to `AIMessage.tool_calls` via `tool_call_id`.
- **Why It Exists:** Every LLM vendor (OpenAI, Anthropic, Google) encodes roles, tool calls, and multimodal parts differently on the wire. LangChain v1.x normalizes these into unified message classes and exposes a standard `content_blocks` (Python) / `contentBlocks` (TypeScript) view so downstream code never parses provider-specific payloads.
- **Setup Reference:** Provider interfaces, fake/mock models, and env setup live once in [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

---

## 2. Architecture & Flow

```mermaid
sequenceDiagram
    participant App as Application
    participant Msg as Normalized Messages
    participant Model as Chat Model Adapter
    App->>Msg: Build [SystemMessage, HumanMessage]
    Msg->>Model: Translate to provider wire format
    Model-->>Msg: AIMessage (text + tool_calls + content_blocks)
    App->>Msg: Append ToolMessage(tool_call_id)
    Msg-->>App: Consistent content_blocks across providers
```

---

## 3. Python Implementation
> **Setup:** Uses shared fake model conventions from [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

```python
from langchain_core.messages import AIMessage, HumanMessage, SystemMessage, ToolMessage

sys_msg = SystemMessage(content="You are a concise code reviewer.")
human_msg = HumanMessage(
    content=[
        {"type": "text", "text": "Review this snippet:"},
        {"type": "image", "url": "https://example.com/arch.png"},
    ]
)
ai_msg = AIMessage(
    content="Calling linter tool.",
    tool_calls=[{"name": "run_lint", "args": {"target": "app.py"}, "id": "call_1"}],
)
tool_msg = ToolMessage(content="0 errors", tool_call_id="call_1", name="run_lint")

print("roles:", [m.type for m in (sys_msg, human_msg, ai_msg, tool_msg)])
print("human content_blocks:", human_msg.content_blocks)
print("ai content_blocks:", ai_msg.content_blocks)
```

**Observed Output (Python, scratch-verified):**
```text
roles: ['system', 'human', 'ai', 'tool']
human content_blocks: [{'type': 'text', 'text': 'Review this snippet:'}, {'type': 'image', 'url': 'https://example.com/arch.png'}]
ai content_blocks: [{'type': 'text', 'text': 'Calling linter tool.'}, {'type': 'tool_call', 'id': 'call_1', 'name': 'run_lint', 'args': {'target': 'app.py'}}]
```

---

## 4. TypeScript Implementation
> **Setup:** Uses shared fake model conventions from [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

```typescript
import { AIMessage, HumanMessage, SystemMessage, ToolMessage } from "@langchain/core/messages";

const sysMsg = new SystemMessage("You are a concise code reviewer.");
const humanMsg = new HumanMessage({
  content: [
    { type: "text", text: "Review this snippet:" },
    { type: "image", url: "https://example.com/arch.png" },
  ],
});
const aiMsg = new AIMessage({
  content: "Calling linter tool.",
  tool_calls: [{ name: "run_lint", args: { target: "app.ts" }, id: "call_1" }],
});
const toolMsg = new ToolMessage({
  content: "0 errors",
  tool_call_id: "call_1",
  name: "run_lint",
});

console.log("roles:", [sysMsg.type, humanMsg.type, aiMsg.type, toolMsg.type]);
console.log("human contentBlocks:", humanMsg.contentBlocks);
console.log("ai contentBlocks:", aiMsg.contentBlocks);
```

**Observed Output (TypeScript, scratch-verified):**
```text
roles: [ 'system', 'human', 'ai', 'tool' ]
human contentBlocks: [
  { type: 'text', text: 'Review this snippet:' },
  { type: 'image', url: 'https://example.com/arch.png' }
]
ai contentBlocks: [
  { type: 'text', text: 'Calling linter tool.' },
  {
    type: 'tool_call',
    id: 'call_1',
    name: 'run_lint',
    args: { target: 'app.ts' }
  }
]
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Package / Import** | `from langchain_core.messages import ...` | `import { ... } from "@langchain/core/messages"` | Identical class names (`SystemMessage`, `HumanMessage`, `AIMessage`, `ToolMessage`). |
| **Normalized Blocks Property** | `msg.content_blocks` (`snake_case`) | `msg.contentBlocks` (`camelCase`) | Accessing `.content_blocks` in TS returns `undefined`; always use `contentBlocks`. |
| **Constructor Signature** | `HumanMessage(content="...")` | `new HumanMessage("...")` or `new HumanMessage({ content: ... })` | TS accepts either a string shorthand or an options object. |
| **Feature Parity** | Full | Full | Both normalize `text`, `image`, `tool_call`, and reasoning blocks identically. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Keep domain services decoupled from LangChain message classes at API boundaries by mapping to/from lightweight DTOs behind a `Protocol` (Python) or `interface` (TypeScript) (see [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md)).
- **Caching & Queues:** Serialize messages with `model_dump()` / `toDict()` before storing conversation transcripts in Redis, and push message-audit events onto a Redis-backed queue for asynchronous evaluation.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Assuming `msg.content` is always a `str` / `string` | Both | `TypeError` or `[object Object]` when multimodal or reasoning blocks are returned | Read `msg.content_blocks` / `msg.contentBlocks` and filter by `block["type"] == "text"` / `block.type === "text"`. |
| Missing `tool_call_id` on `ToolMessage` | Both | Provider API rejects conversation with 400 error (unmatched tool response) | Always copy `id` from `ai_msg.tool_calls[i]["id"]` into `ToolMessage(..., tool_call_id=...)`. |
| Using `content_blocks` in TypeScript | TypeScript | Property is `undefined` at runtime | Use `msg.contentBlocks` (`camelCase`). |
| Mutating shared message lists in-place | Both | History leaks across concurrent requests | Create a new list/array per request (`[*history, new_msg]` / `[...history, newMsg]`). |

---

## 8. When to Use (and When NOT to Use)
- **Use When:** Building any multi-turn chat, tool-calling loop, or multimodal workflow where roles, tool call IDs, and provider-agnostic content blocks matter.
- **Avoid / Simplify When:** Passing a single static prompt in a one-off script where a plain string input to `.invoke("...")` suffices (LangChain wraps strings into `HumanMessage` automatically).

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why does ToolMessage require a tool_call_id?</summary>

- **Concise Answer:** An `AIMessage` can emit multiple parallel `tool_calls`, each with a unique `id`. `ToolMessage.tool_call_id` pairs each tool execution result with the exact call that requested it.
- **Go Deeper:** Providers like OpenAI and Anthropic validate that every `tool_call` in an assistant turn is followed by a matching `ToolMessage` before another user or assistant turn.
- **Common Trap:** Hard-coding `"call_1"` instead of reading the generated `id` from `ai_msg.tool_calls`.
</details>

<details>
<summary>2. [Intermediate] How do content_blocks / contentBlocks solve multimodal portability?</summary>

- **Concise Answer:** They provide a standardized list of typed dictionaries/objects (`text`, `image`, `tool_call`, etc.) regardless of whether the underlying provider uses Anthropic blocks, OpenAI parts, or Gemini parts.
- **Go Deeper:** In LangChain v1.x, `content` may hold raw provider structures or a plain string, while `content_blocks` / `contentBlocks` normalizes them on read.
- **Common Trap:** Calling `.lower()` or string methods directly on `msg.content` without checking if `content` is a list of blocks.
</details>

<details>
<summary>3. [Advanced] How should you serialize LangChain messages for Redis or Postgres storage?</summary>

- **Concise Answer:** Use LangChain's serialization helpers (`messages_to_dict` / `messages_from_dict` in Python, `mapChatMessagesToStoredMessages` / `mapStoredMessagesToChatMessages` in TS) rather than raw `pickle` or ad-hoc JSON.
- **Go Deeper:** Standardized message serialization preserves `tool_calls`, `tool_call_id`, `additional_kwargs`, and `usage_metadata` across service restarts and language boundaries.
- **Common Trap:** Storing only `{ role, content }` strings and losing `tool_calls`, which breaks mid-agent conversation resume.
</details>

---

## 10. Further Reading
- [Official Python LangChain Docs](https://python.langchain.com/docs/introduction/)
- [Official TypeScript LangChain Docs](https://js.langchain.com/docs/introduction/)

---

**Navigation:** [Prev: 00-setup](../00-setup/README.md) | [Module Index](./README.md) | [Next: 01 Chat Models & Providers](./01-chat-models-and-providers.md)
