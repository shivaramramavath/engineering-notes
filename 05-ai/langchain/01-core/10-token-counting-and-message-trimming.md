# Token Counting and Message Trimming (`trim_messages` / `trimMessages`) (Dual-Language Framework Note)

> Keep conversation histories within context-window budgets using `trim_messages` / `trimMessages`, approximate token counters, `include_system`, and `allow_partial`.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangChain |
| **Level** | Intermediate |
| **Prerequisites** | [Provider Interface & Fake Model](../00-setup/04-provider-interface-and-fake-model.md), [Multimodal Inputs](./09-multimodal-inputs.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete |
| **Python Baseline** | `langchain-core >= 1.9.4`, Python 3.12+ |
| **TypeScript Baseline** | `@langchain/core >= 1.5.4`, Node 22 LTS, TS 5.x |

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
- **What It Is:** `trim_messages` (Python) and `trimMessages` (TypeScript) slice a message list to fit `max_tokens` / `maxTokens` while preserving valid conversation structure (`SystemMessage` pinned first, valid `HumanMessage` start, intact `AIMessage`–`ToolMessage` pairs).
- **Why It Exists:** Naive `messages[-10:]` slicing breaks LLM APIs when it drops the `SystemMessage`, starts a turn on an `AIMessage` or orphaned `ToolMessage`, or exceeds token limits due to a single huge message.
- **Key Options:**
  - `strategy="last"`: Keep the most recent messages (most common for chat).
  - `token_counter` / `tokenCounter`: Either `count_tokens_approximately` (fast, zero-network heuristic), a model's `get_num_tokens_from_messages` / `getNumTokens`, or `len` (count messages).
  - `include_system=True` / `includeSystem: true`: Always retain the leading `SystemMessage` before trimming remaining turns.
  - `allow_partial=False` / `allowPartial: false`: Drop whole messages rather than truncating a message mid-sentence (set `True` only when a single huge message must fit).
  - `start_on="human"` / `startOn: "human"`: Ensure the trimmed window (after system) begins on a `HumanMessage`.
- **Setup Reference:** Provider interfaces, fake/mock models, and env setup live once in [Provider Interface & Fake Model](../00-setup/04-provider-interface-and-fake-model.md).

---

## 2. Architecture & Flow

```mermaid
flowchart TD
    Hist["Full History: System + Human/AI/Tool Turns"] --> Trim["trim_messages / trimMessages"]
    Trim --> Sys{"include_system = True?"}
    Sys -->|Yes| Pin["Pin SystemMessage"]
    Sys -->|No| Slice["Slice by strategy='last'"]
    Pin --> Slice
    Slice --> Valid["Enforce start_on='human' & allow_partial=False"]
    Valid --> Model["Send Bounded Messages to Chat Model"]
```

---

## 3. Python Implementation
> **Setup:** Uses shared fake model pattern from [Provider Interface & Fake Model](../00-setup/04-provider-interface-and-fake-model.md).

```python
from langchain_core.messages import AIMessage, HumanMessage, SystemMessage
from langchain_core.messages.utils import count_tokens_approximately, trim_messages

history = [
    SystemMessage(content="You are concise."),
    HumanMessage(content="First question about caching strategies in Redis."),
    AIMessage(content="Use TTLs and cache-aside."),
    HumanMessage(content="Second question: how to handle invalidation?"),
    AIMessage(content="Publish invalidation events or version keys."),
]

trimmed = trim_messages(
    history,
    strategy="last",
    token_counter=count_tokens_approximately,
    max_tokens=45,
    start_on="human",
    include_system=True,
    allow_partial=False,
)

print("Trimmed count:", len(trimmed), "| Roles:", [m.type for m in trimmed])
```

**Observed Output (Python, scratch-verified):**
```text
Trimmed count: 3 | Roles: ['system', 'human', 'ai']
```

---

## 4. TypeScript Implementation
> **Setup:** Uses shared fake model pattern from [Provider Interface & Fake Model](../00-setup/04-provider-interface-and-fake-model.md).

```typescript
import {
  AIMessage,
  BaseMessage,
  HumanMessage,
  SystemMessage,
  trimMessages,
} from "@langchain/core/messages";

const history = [
  new SystemMessage("You are concise."),
  new HumanMessage("First question about caching strategies in Redis."),
  new AIMessage("Use TTLs and cache-aside."),
  new HumanMessage("Second question: how to handle invalidation?"),
  new AIMessage("Publish invalidation events or version keys."),
];

const approxCounter = (msgs: BaseMessage[]) =>
  msgs.reduce((sum, m) => sum + Math.ceil(String(m.content).length / 4) + 4, 0);

const trimmed = await trimMessages(history, {
  strategy: "last",
  tokenCounter: approxCounter,
  maxTokens: 45,
  startOn: "human",
  includeSystem: true,
  allowPartial: false,
});

console.log(
  "Trimmed count:",
  trimmed.length,
  "| Roles:",
  trimmed.map((m) => m.type)
);
```

**Observed Output (TypeScript, scratch-verified):**
```text
Trimmed count: 3 | Roles: [ 'system', 'human', 'ai' ]
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Execution** | Synchronous `trim_messages(...)` | Async `await trimMessages(...)` | TS always returns a `Promise` |
| **Built-in Approx Counter** | `count_tokens_approximately` in `langchain_core.messages.utils` | Custom function (or `model` / `tiktoken` wrapper) | TS `trimMessages` accepts `(msgs) => number` or a `BaseChatModel` |
| **Option Naming** | `max_tokens`, `include_system`, `allow_partial`, `start_on` | `maxTokens`, `includeSystem`, `allowPartial`, `startOn` | Snake_case vs camelCase |
| **Feature Parity** | Full | Full | Both support `Runnable` piping via `trim_messages(...)` / `trimMessages(...)` |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Wrap token counting behind a `TokenCounter` port (`Protocol` in Python, `interface` in TypeScript) so tests use fast approximate counting (`~4 chars/token`) while production can swap in provider-exact tokenizers if needed.
- **Caching & Queues:** Store full un-trimmed conversation history in LangGraph checkpointers or Redis (by `thread_id`), and run `trim_messages` / `trimMessages` only as a read-time view before invoking the model. Offload long-term summarization (`SummarizationMiddleware`) to a Redis-backed async job when threads exceed thresholds.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Splitting an `AIMessage(tool_calls)` from its `ToolMessage` | Both | Provider API rejects request with orphaned `tool_call_id` error | Use `start_on="human"` / `startOn: "human"` (or `ends_on`) so tool turns aren't severed |
| Using `allow_partial=True` on JSON/tool messages | Both | Truncated JSON or broken message structure | Keep `allow_partial=False` / `allowPartial: false` for structured/tool turns |
| Calling provider remote token-count API on every turn | Both | Adds 100–300ms latency before every LLM call | Use `count_tokens_approximately` (or local `tiktoken`) with a safety margin (e.g., 85% of context limit) |
| Forgetting `await` on `trimMessages` | TypeScript | Passes a `Promise` instead of `BaseMessage[]` to `model.invoke` | Always `await trimMessages(...)` in TypeScript |

---

## 8. When to Use (and When NOT to Use)
- **Use When:**
  - Every multi-turn chat or agent workflow that must stay under a model's context window and latency/cost budget.
  - You want deterministic, zero-LLM-cost sliding-window trimming before model calls.
- **Avoid / Simplify When:**
  - Single-turn stateless prompts—no history to trim.
  - Dropping older turns loses critical facts—pair trimming with `SummarizationMiddleware` / `summarizationMiddleware` instead of pure sliding-window drops.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why is trim_messages safer than slicing history[-N:]?</summary>

- **Concise Answer:** Naive `[-N:]` slicing can drop the `SystemMessage`, start on an `AIMessage` or orphaned `ToolMessage` (which provider APIs reject), and ignore wildly varying message lengths.
- **Go Deeper:** `trim_messages` / `trimMessages` enforces `include_system=True`, `start_on="human"`, and token-budget bounds rather than raw message count.
- **Common Trap:** Using `[-10:]` in a tool-calling agent and crashing whenever a single `ToolMessage` contains 20k tokens of search output.
</details>

<details>
<summary>2. [Intermediate] When would you set allow_partial=True vs allow_partial=False?</summary>

- **Concise Answer:** Keep `allow_partial=False` (default) so whole messages are dropped cleanly; set `allow_partial=True` only when a single oversized `HumanMessage` or `SystemMessage` would otherwise leave zero messages fitting `max_tokens`.
- **Go Deeper:** With `allow_partial=False` and a 500-token `max_tokens`, a 600-token user message gets dropped completely, returning an empty list (or just the system message).
- **Common Trap:** Enabling `allow_partial=True` without testing how it behaves on multimodal or tool messages.
</details>

<details>
<summary>3. [Advanced] Why prefer count_tokens_approximately over exact remote tokenization in hot paths?</summary>

- **Concise Answer:** Approximate local counting (`~4 chars/token` + per-message overhead) runs in microseconds with zero network calls, whereas remote token-count endpoints add an extra round-trip per turn.
- **Go Deeper:** Reserve a 10–15% safety buffer in `max_tokens` (and account for `tool_calls` schemas, which also consume prompt tokens) so approximate counting never overflows the provider's hard limit.
- **Common Trap:** Setting `max_tokens` equal to the model's exact context limit without leaving room for system prompts, bound tool schemas, and completion tokens (`max_output_tokens`).
</details>

---

## 10. Further Reading
- [Python LangChain Docs](https://python.langchain.com/docs/introduction/)
- [TypeScript LangChain Docs](https://js.langchain.com/docs/introduction/)
- [LangChain v1 Docs](https://docs.langchain.com/)

---

**Navigation:** [Prev: Multimodal Inputs](./09-multimodal-inputs.md) | [Module Index](./README.md) | [Next: Caching LLM Calls](./11-caching-llm-calls.md)
