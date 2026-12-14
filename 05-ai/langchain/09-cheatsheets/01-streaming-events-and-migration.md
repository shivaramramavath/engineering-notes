# Streaming, `stream_events` v2 & Legacy-to-v1 Migration (Dual-Language Framework Note)

> Reference guide for LangChain v1 streaming modes, `stream_events` v2 event contracts, and migrating legacy `AgentExecutor`, `LLMChain`, `RetrievalQA`, and `ConversationBufferMemory` codebases to `create_agent`, `Runnable`, `langchain-classic`, and LangGraph checkpointers.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangChain (`langchain`, `langchain-core` / `@langchain/core`, `langgraph` / `@langchain/langgraph`) |
| **Level** | Intermediate |
| **Prerequisites** | [04-provider-interface-and-fake-model.md](../00-setup/04-provider-interface-and-fake-model.md), [00-langchain-api-cheatsheet.md](./00-langchain-api-cheatsheet.md) |
| **Time to Read** | 15–20 minutes |
| **Status** | Complete |
| **Python Baseline** | `langchain 1.6.0`, `langchain-core 1.9.4`, `langgraph 1.3.3`, Python `3.14.0` |
| **TypeScript Baseline** | `langchain ^1.6.11`, `@langchain/core ^1.5.4`, `@langchain/langgraph ^1.8.0`, Node `v24.11.1` |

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
- **What It Is:** Two operational references in one place: (1) how to consume token-level and step-level streams via `.stream()` / `.astream()` and `.astream_events(..., version="v2")` / `.streamEvents(..., { version: "v2" })`, and (2) the exact v1 replacements for deprecated LangChain 0.x chains, agents, and memory classes.
- **Why It Exists:** UIs and API gateways need structured, filterable streaming events (`on_chat_model_stream`, `on_tool_start`, `on_tool_end`), while teams upgrading legacy codebases need a clear map from `AgentExecutor`/`LLMChain`/`RetrievalQA`/`ConversationBufferMemory` to v1 primitives.
- **Setup Reference:** Provider interfaces and offline fake models live in [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

### Streaming Methods & `stream_events` v2 Reference

| Event / Method | Emitted When / Purpose | Key Payload Fields |
| :--- | :--- | :--- |
| `.stream()` / `.astream()` | Simple chunk-by-chunk output of the final runnable/agent | `AIMessageChunk` (chains) or state updates / messages (`stream_mode` in agents) |
| `on_chain_start` / `on_chain_end` | Outer `Runnable` or prompt/graph step starts or finishes | `name`, `data.input`, `data.output`, `run_id` |
| `on_prompt_start` / `on_prompt_end` | `ChatPromptTemplate` formats messages | `data.input`, `data.output` |
| `on_chat_model_start` | Chat model receives formatted messages | `data.input` (`messages`) |
| `on_chat_model_stream` | Token/chunk arrives from the chat model | `data.chunk` (`AIMessageChunk` with `.content` / `.content_blocks`) |
| `on_chat_model_end` | Chat model finishes generation | `data.output` (`AIMessage`) |
| `on_tool_start` / `on_tool_end` | Tool invocation begins or returns | `name`, `data.input`, `data.output` |
| `on_retriever_start` / `on_retriever_end` | Vector/document retriever queries or returns docs | `data.input` (`query`), `data.output` (`documents`) |

### Legacy-to-v1 Migration Table

| Legacy Pattern (Deprecated) | v1 Replacement (Current) | Notes / Package |
| :--- | :--- | :--- |
| `AgentExecutor` / `initialize_agent` | `create_agent` (Py) / `createAgent` (TS) | Built on LangGraph; supports `middleware` & checkpointers |
| `langgraph.prebuilt.create_react_agent` | `create_agent` (Py) / `createAgent` (TS) | Moved into `langchain.agents` / `langchain` with middleware support |
| `LLMChain` | `prompt \| model` (Py) / `prompt.pipe(model)` (TS) | Standard `Runnable` composition in `langchain-core` / `@langchain/core` |
| `RetrievalQA` / `ConversationalRetrievalChain` | `Runnable` RAG chain or `create_agent` with retriever tool | Explicit prompt + retriever `Runnable` or tool-calling agent |
| `ConversationBufferMemory` / `ConversationSummaryMemory` | LangGraph Checkpointers (`InMemorySaver` / `MemorySaver` / Postgres) + `SummarizationMiddleware` | Pass `thread_id` in `configurable` config |
| Unmigrated legacy Python chains | `langchain-classic` | Temporary compatibility package in Python while migrating |

---

## 2. Architecture & Flow

```mermaid
flowchart TD
    Req["Client Request (thread_id)"] --> Agent["create_agent / createAgent"]
    Agent -->|"astream_events(version='v2')"| Bus["v2 Event Stream"]
    Bus -->|"on_chat_model_stream"| UI["Token Stream to UI / SSE"]
    Bus -->|"on_tool_start / on_tool_end"| Status["Tool Progress Indicator"]
    Bus -->|"on_chain_end"| Final["Final Persisted State"]
```

---

## 3. Python Implementation
> **Setup:** Uses the shared fake model pattern from [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

```python
import asyncio
from langchain_core.language_models.fake_chat_models import FakeListChatModel
from langchain_core.prompts import ChatPromptTemplate, MessagesPlaceholder

prompt = ChatPromptTemplate.from_messages([
    ("system", "You are concise."),
    MessagesPlaceholder("history"),
    ("human", "{question}"),
])
chain = prompt | FakeListChatModel(responses=["42"])


async def main() -> None:
    events: list[str] = []
    async for ev in chain.astream_events(
        {"history": [], "question": "stream"},
        version="v2",
    ):
        events.append(ev["event"])
    print("v2 events:", events)


asyncio.run(main())
```

**Observed Output (Python, scratch-verified):**
```text
v2 events: ['on_chain_start', 'on_prompt_start', 'on_prompt_end', 'on_chat_model_start', 'on_chat_model_stream', 'on_chain_stream', 'on_chat_model_stream', 'on_chain_stream', 'on_chat_model_end', 'on_chain_end']
```

---

## 4. TypeScript Implementation
> **Setup:** Uses the shared fake model pattern from [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

```typescript
import {
  ChatPromptTemplate,
  MessagesPlaceholder,
} from "@langchain/core/prompts";
import { FakeListChatModel } from "@langchain/core/utils/testing";

const prompt = ChatPromptTemplate.fromMessages([
  ["system", "You are concise."],
  new MessagesPlaceholder("history"),
  ["human", "{question}"],
]);
const chain = prompt.pipe(new FakeListChatModel({ responses: ["42"] }));

async function main() {
  const events: string[] = [];
  for await (const ev of chain.streamEvents(
    { history: [], question: "stream" },
    { version: "v2" }
  )) {
    events.push(ev.event);
  }
  console.log("v2 events:", JSON.stringify(events));
}

main().catch(console.error);
```

**Observed Output (TypeScript, scratch-verified on Node `v24.11.1`):**
```text
v2 events: ["on_chain_start","on_prompt_start","on_prompt_end","on_chat_model_start","on_chain_stream","on_chat_model_stream","on_chain_stream","on_chat_model_stream","on_chat_model_end","on_chain_end"]
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Event Stream Method** | `chain.astream_events(input, version="v2")` | `chain.streamEvents(input, { version: "v2" })` | Both require explicit `v2` option for standardized event payloads |
| **Async Iteration** | `async for ev in ...:` | `for await (const ev of ...)` | Both yield structured event objects with `event`, `name`, `data` |
| **Legacy Compat Package** | `langchain-classic` available for gradual migration | Migrate directly to `@langchain/core` `Runnable` & `langchain` `createAgent` | No `langchain-classic` equivalent needed in TS |
| **Feature Parity** | Full | Full | v2 event names (`on_chat_model_stream`, `on_tool_start`, etc.) are identical |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Keep the underlying model behind `ChatProvider` (`Protocol` in Python, `interface` in TypeScript) so streaming tests can run against `FakeListChatModel` without network calls.
- **Caching & Queues:** Avoid caching mid-stream chunks directly; instead, cache completed deterministic responses in Redis and push trace/analytics events from `on_chain_end` to a Redis-backed background queue.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Omitting `version="v2"` / `{ version: "v2" }` | Both | Deprecation warning or legacy v1 event schema | Always pass `version="v2"` (Py) or `{ version: "v2" }` (TS) |
| Forwarding every `v2` event raw to the browser | Both | Noisy SSE stream with internal `on_chain_stream` duplicates | Filter on `on_chat_model_stream` (tokens) and `on_tool_start`/`on_tool_end` (status) |
| Keeping `ConversationBufferMemory` in new v1 agents | Both | Incompatible with `create_agent` / `createAgent` state | Use a LangGraph checkpointer (`InMemorySaver` / `MemorySaver` / Postgres) with `thread_id` |
| Leaving `LLMChain` / `AgentExecutor` in production v1 code | Both | Missing middleware, checkpointer, and interrupt support | Migrate to `Runnable` pipes and `create_agent` / `createAgent` |

---

## 8. When to Use (and When NOT to Use)
- **Use When:** Building real-time UIs (SSE/WebSockets) that show both token streaming and tool-execution progress, or planning a migration from LangChain 0.x to v1.
- **Avoid / Simplify When:** You only need the final text or tokens from a single chain without tool/node lifecycle metadata—`.stream()` / `.astream()` is lighter than `stream_events` v2.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] When should you use `.stream()` vs `.astream_events(..., version="v2")`?</summary>

- **Concise Answer:** Use `.stream()` / `.astream()` when you only need the top-level output chunks; use `astream_events` / `streamEvents` v2 when you need fine-grained lifecycle events from nested models, prompts, retrievers, and tools.
- **Go Deeper:** In a multi-step agent, `v2` events let a UI display "Searching docs..." on `on_tool_start` while streaming final answer tokens on `on_chat_model_stream`.
- **Common Trap:** Forwarding unfiltered `on_chain_stream` events alongside `on_chat_model_stream`, causing duplicate text in the UI.
</details>

<details>
<summary>2. [Intermediate] How do you migrate `ConversationBufferMemory` and `AgentExecutor` to LangChain v1?</summary>

- **Concise Answer:** Replace `AgentExecutor` with `create_agent` / `createAgent`, and replace `ConversationBufferMemory` with a LangGraph checkpointer (`InMemorySaver` / `MemorySaver` / Postgres) keyed by `thread_id`.
- **Go Deeper:** If you previously used `ConversationSummaryMemory`, attach `SummarizationMiddleware` / `summarizationMiddleware` to `create_agent` / `createAgent`.
- **Common Trap:** Trying to pass legacy `Memory` objects into `create_agent` instead of configuring a checkpointer and `configurable.thread_id`.
</details>

<details>
<summary>3. [Advanced] Why does `stream_events` require `version="v2"`?</summary>

- **Concise Answer:** `v2` standardized the event schema, `run_id` hierarchy, and `data` payloads across Python and TypeScript, fixing inconsistencies in the legacy `v1` callback-based stream.
- **Go Deeper:** `v2` guarantees consistent `on_chat_model_stream` chunk structures and `tags`/`name` filtering across `Runnable`s and LangGraph agents.
- **Common Trap:** Omitting `version="v2"`, which can trigger deprecation errors or break downstream event parsers.
</details>

---

## 10. Further Reading
- [Official Python LangChain Docs](https://python.langchain.com/docs/introduction/)
- [Official TypeScript LangChain Docs](https://js.langchain.com/docs/introduction/)
- [LangChain v1 Migration & Middleware Docs](https://docs.langchain.com/)

---

**Navigation:** [Prev: LangChain API Cheatsheet](./00-langchain-api-cheatsheet.md) | [Module Index](./README.md) | [Next: LangChain Index](../README.md)
