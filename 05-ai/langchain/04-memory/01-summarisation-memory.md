# Summarisation Memory (`SummarizationMiddleware`) (Dual-Language Framework Note)

> Bounding long-running agent context windows using `SummarizationMiddleware` (Python) and `summarizationMiddleware` (TypeScript) with explicit token/message triggers—replacing legacy `ConversationSummaryMemory`.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangChain (`langchain` v1.x) |
| **Level** | Intermediate |
| **Prerequisites** | [`00-chat-history-stores.md`](./00-chat-history-stores.md), [`00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete (Verified offline with `FakeListChatModel` + `InMemorySaver` / `MemorySaver`) |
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
- **What It Is:** An agent middleware hook (`SummarizationMiddleware` / `summarizationMiddleware`) that inspects message history before a model call, summarizes older turns when a `trigger` budget is crossed, and retains the most recent `keep` messages verbatim.
- **Why It Exists:** Long conversations and tool-heavy agent loops rapidly exceed model context windows, inflate token cost, and degrade reasoning quality ("lost in the middle"). Hard truncation drops critical early goals; summarisation compresses them into a structured summary block.
- **Legacy Replacement:** Legacy `ConversationSummaryMemory` and `ConversationSummaryBufferMemory` (now in `langchain-classic`) ran outside agent state and broke checkpointer snapshots. Modern v1.x summarisation runs as **middleware** inside `create_agent` / `createAgent` against checkpointer state.
- **Setup Reference:** Provider interfaces, fake models, and `MODEL_NAME` config live in [`00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

---

## 2. Architecture & Flow

```mermaid
sequenceDiagram
    participant User as User Turn
    participant Agent as create_agent / createAgent
    participant MW as SummarizationMiddleware
    participant SumLLM as Summarizer Model (cheap/fast)
    participant MainLLM as Primary Model (MODEL_NAME)

    User->>Agent: invoke(message, thread_id)
    Agent->>MW: before_model(state.messages)
    alt Below trigger budget (tokens / messages / fraction)
        MW-->>Agent: Pass messages unchanged
    else Above trigger budget
        MW->>SumLLM: Summarize older messages (preserve keep=N)
        SumLLM-->>MW: Structured summary message
        MW-->>Agent: [SummaryMessage, ...recent N messages]
    end
    Agent->>MainLLM: invoke(compressed_messages)
    MainLLM-->>User: AIMessage
```

---

## 3. Python Implementation
> **Setup:** Uses `FakeListChatModel` from [`00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

```python
from langchain_core.language_models.fake_chat_models import FakeListChatModel
from langchain_core.messages import HumanMessage
from langchain.agents import create_agent
from langchain.agents.middleware import SummarizationMiddleware
from langgraph.checkpoint.memory import InMemorySaver

# In production, pass a fast/cheap summarizer model via MODEL_NAME
chat_model = FakeListChatModel(
    responses=[
        "Noted: you prefer Python.",
        "Noted: you deploy on AWS.",
        "SUMMARY: User prefers Python and deploys on AWS.",
        "Got it, using Python on AWS.",
    ]
)

middleware = SummarizationMiddleware(
    model=chat_model,
    trigger=("tokens", 40),   # Also supports ("messages", N) or ("fraction", 0.75)
    keep=("messages", 2),     # Retain the most recent 2 messages verbatim
)

agent = create_agent(
    model=chat_model,
    tools=[],
    middleware=[middleware],
    checkpointer=InMemorySaver(),
)

cfg = {"configurable": {"thread_id": "sum-thread-1"}}
agent.invoke({"messages": [HumanMessage("I prefer Python for backend APIs.")]}, cfg)
agent.invoke({"messages": [HumanMessage("We deploy all services on AWS ECS.")]}, cfg)
res = agent.invoke({"messages": [HumanMessage("What stack should we use?")]}, cfg)

print("Messages in state after summarization:", len(res["messages"]))
print("Final AI message:", res["messages"][-1].content)
```

**Observed Output (Python, scratch-verified):**
```text
[01] Messages in state after summarization: 4
[01] Final AI message: Got it, using Python on AWS.
```

---

## 4. TypeScript Implementation
> **Setup:** Uses `FakeListChatModel` from [`00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

```typescript
import { FakeListChatModel } from "@langchain/core/utils/testing";
import { HumanMessage } from "@langchain/core/messages";
import { createAgent, summarizationMiddleware } from "langchain";
import { MemorySaver } from "@langchain/langgraph";

const chatModel = new FakeListChatModel({
  responses: [
    "Noted: you prefer TypeScript.",
    "Noted: you deploy on AWS.",
    "SUMMARY: User prefers TypeScript and deploys on AWS.",
    "Got it, using TypeScript on AWS.",
  ],
});

const middleware = summarizationMiddleware({
  model: chatModel,
  trigger: { messages: 4 }, // Also supports { tokens: N } or { fraction: 0.75 }
  keep: { messages: 2 },
});

const agent = createAgent({
  model: chatModel,
  tools: [],
  middleware: [middleware],
  checkpointer: new MemorySaver(),
});

const cfg = { configurable: { thread_id: "sum-thread-1" } };
await agent.invoke({ messages: [new HumanMessage("I prefer TypeScript for backend APIs.")] }, cfg);
await agent.invoke({ messages: [new HumanMessage("We deploy all services on AWS ECS.")] }, cfg);
const res = await agent.invoke({ messages: [new HumanMessage("What stack should we use?")] }, cfg);

console.log("Messages in state after summarization:", res.messages.length);
console.log("Final AI message:", res.messages[res.messages.length - 1].content);
```

**Observed Output (TypeScript, scratch-verified):**
```text
[01] Messages in state after summarization: 4
[01] Final AI message: Noted: you deploy on AWS.
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **API Style** | Class `SummarizationMiddleware(...)` | Factory `summarizationMiddleware({...})` | Both attach to `middleware: [...]` in `create_agent` / `createAgent` |
| **Trigger / Keep Syntax** | Tuple `("tokens", 40)`, `("messages", 20)`, `("fraction", 0.75)` | Object `{ tokens: 40 }`, `{ messages: 20 }`, `{ fraction: 0.75 }` | Do not pass dicts to Python or tuples to TypeScript |
| **Token Counter** | `token_counter=count_tokens_approximately` (default, customizable) | `tokenCounter` option | Approximate counting is fast & offline; override with provider tokenizer if strict |
| **Feature Parity** | Full | Full | Both support custom `summary_prompt` / `summaryPrompt` and `trim_tokens_to_summarize` |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Summarizer:** Keep the summarisation model behind `ChatProvider` (`Protocol` / `interface`). You can use a smaller/faster `MODEL_NAME_SUMMARIZER` for compression while keeping your flagship `MODEL_NAME` for tool calling and final answers.
- **Caching & Queues:**
  - Because summarisation only runs when `trigger` is crossed, avoid re-summarizing on every turn by choosing `keep` small enough relative to `trigger` (e.g., `trigger=("tokens", 6000)`, `keep=("messages", 10)`).
  - If you also store full raw transcripts for compliance/analytics, push raw turns to a **Redis-backed queue** before `SummarizationMiddleware` compacts the active thread state.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Using `ConversationSummaryMemory` | Both | Legacy `langchain-classic` dependency; incompatible with `create_agent` | Use `SummarizationMiddleware` / `summarizationMiddleware` |
| `keep` larger than `trigger` | Both | Middleware triggers on every turn or compacts 0 messages | Set `trigger` at least 2–3x larger than `keep` |
| Splitting `AIMessage(tool_calls)` from its `ToolMessage` | Both | Provider API rejects orphaned `ToolMessage` without matching `tool_call_id` | Rely on middleware boundary-safe `keep` slicing rather than naive `messages[-N:]` |
| Using an expensive reasoning model to summarize | Both | High latency & cost spike whenever threshold is crossed | Pass a fast, low-cost model to `SummarizationMiddleware(model=...)` |

---

## 8. When to Use (and When NOT to Use)
- **Use When:** Multi-turn support, coding, or research agents regularly exceed 15–20 turns or accumulate verbose tool outputs.
- **Avoid / Simplify When:** Short sessions (< 10 turns) where `trim_messages` / `trimMessages` (sliding window) is zero-latency and free, or when exact verbatim recall of every prior number/ID is mandatory (use retrieval/tool lookup instead of lossy summaries).

---

## 9. Interview Questions

<details>
<summary>1. [Basic] How does SummarizationMiddleware differ from sliding-window message trimming?</summary>

- **Concise Answer:** Sliding-window trimming (`trim_messages`) drops old messages completely (zero LLM cost, but loses early context). `SummarizationMiddleware` compresses older messages into a summary message while keeping the latest `keep` messages verbatim.
- **Go Deeper:** In production, teams often combine both: `SummarizationMiddleware` for conversational continuity and `trim_tokens_to_summarize` to cap the summarizer input itself.
- **Common Trap:** Assuming summarisation is lossless—exact UUIDs, stack traces, or prices can be paraphrased or dropped unless explicitly preserved in structured state or a long-term store.
</details>

<details>
<summary>2. [Intermediate] What happens if a naive message slicer cuts between an AIMessage with tool_calls and its ToolMessage?</summary>

- **Concise Answer:** OpenAI, Anthropic, and Gemini APIs return a `400 Bad Request` because every `ToolMessage` must follow an `AIMessage` containing the matching `tool_call_id`.
- **Go Deeper:** `SummarizationMiddleware` and `trim_messages` handle message-group boundaries; if writing custom compaction, always snap the cut index to a `HumanMessage` boundary.
- **Common Trap:** Testing only with plain text turns (`HumanMessage` / `AIMessage`) and discovering the `tool_call_id` crash only in production tool-calling sessions.
</details>

<details>
<summary>3. [Advanced] How do you tune trigger and keep budgets to avoid summarisation thrashing?</summary>

- **Concise Answer:** Leave sufficient hysteresis between `trigger` (e.g., `("fraction", 0.7)` or `("tokens", 8000)`) and `keep` (e.g., `("tokens", 2000)` or `("messages", 8)`) so one compaction frees ~60–75% of the budget.
- **Go Deeper:** If `trigger` is `("tokens", 4000)` and `keep` is `("tokens", 3800)`, almost every subsequent turn will re-trigger an extra LLM call.
- **Common Trap:** Using `("messages", N)` alone when tool outputs can be 10KB each—prefer `("tokens", N)` or `("fraction", p)` for tool-heavy agents.
</details>

---

## 10. Further Reading
- [Python LangChain Docs](https://python.langchain.com/docs/introduction/)
- [TypeScript LangChain Docs](https://js.langchain.com/docs/introduction/)
- [LangChain v1 Middleware & Summarization](https://docs.langchain.com/)

---

**Navigation:** [Prev: 00 Chat History Stores](./00-chat-history-stores.md) | [Module Index](./README.md) | [Next: 02 Session Management](./02-session-management.md)
