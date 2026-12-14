# Streaming and Events (`.stream()`, `.astream()`, `streamEvents` v2) (Dual-Language Framework Note)

> Stream tokens with `.stream()` / `.astream()`, aggregate `AIMessageChunk` deltas, and observe nested chain/tool lifecycles with `astream_events` / `streamEvents` v2.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangChain |
| **Level** | Intermediate |
| **Prerequisites** | [Provider Interface & Fake Model](../00-setup/04-provider-interface-and-fake-model.md), [Tool Calling Basics](./07-tool-calling-basics.md) |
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
- **What It Is:**
  - `.stream()` / `.astream()` yields incremental outputs (`AIMessageChunk`, `str`/`string`, or partial JSON) from the *final* `Runnable` in a pipeline.
  - `astream_events(..., version="v2")` (Python) and `.streamEvents(..., { version: "v2" })` (TypeScript) emit structured lifecycle events (`on_chat_model_stream`, `on_tool_start`, `on_chain_end`, etc.) across *every* step in a nested chain or agent.
  - **Chunk Aggregation:** `AIMessageChunk` objects are additive—combining them merges text `content`, `tool_call_chunks`, and `usage_metadata` into a complete message.
- **Why It Exists:** Token-by-token streaming cuts perceived latency (TTFT) from seconds to milliseconds, while `v2` event streams power real-time UIs that show tool execution status alongside streamed tokens.
- **Setup Reference:** Provider interfaces, fake/mock models, and env setup live once in [Provider Interface & Fake Model](../00-setup/04-provider-interface-and-fake-model.md).

---

## 2. Architecture & Flow

```mermaid
sequenceDiagram
    participant UI as Client / SSE Stream
    participant Chain as Runnable Pipeline
    participant Model as Chat Model
    UI->>Chain: astream_events / streamEvents (v2)
    Chain->>Model: stream(input)
    loop Per Token / Delta
        Model-->>Chain: AIMessageChunk
        Chain-->>UI: on_chat_model_stream (chunk)
    end
    Chain-->>UI: on_chain_end (final output)
```

---

## 3. Python Implementation
> **Setup:** Uses shared fake model pattern from [Provider Interface & Fake Model](../00-setup/04-provider-interface-and-fake-model.md).

```python
import asyncio
from langchain_core.language_models.fake_chat_models import GenericFakeChatModel
from langchain_core.messages import AIMessage
from langchain_core.output_parsers import StrOutputParser

async def main() -> None:
    # 1. Stream & aggregate AIMessageChunk objects with +
    fake_stream = GenericFakeChatModel(
        messages=iter([AIMessage(content="Streaming works in chunks")])
    )
    chunks = [c for c in fake_stream.stream("hello")]
    agg = chunks[0]
    for c in chunks[1:]:
        agg = agg + c
    print("Stream chunk count:", len(chunks), "| Aggregated:", repr(agg.content))

    # 2. Observe nested pipeline events with astream_events v2
    fake_events = GenericFakeChatModel(messages=iter([AIMessage(content="Event stream")]))
    chain = fake_events | StrOutputParser()
    events = []
    async for ev in chain.astream_events("hi", version="v2"):
        if ev["event"] in ("on_chat_model_stream", "on_chain_end"):
            events.append((ev["event"], ev["name"]))
    print("v2 events sample:", events[:3], "total:", len(events))

asyncio.run(main())
```

**Observed Output (Python, scratch-verified):**
```text
Stream chunk count: 7 | Aggregated: 'Streaming works in chunks'
v2 events sample: [('on_chat_model_stream', 'GenericFakeChatModel'), ('on_chat_model_stream', 'GenericFakeChatModel'), ('on_chat_model_stream', 'GenericFakeChatModel')] total: 4
```

---

## 4. TypeScript Implementation
> **Setup:** Uses shared fake model pattern from [Provider Interface & Fake Model](../00-setup/04-provider-interface-and-fake-model.md).

```typescript
import { FakeListChatModel } from "@langchain/core/utils/testing";
import { AIMessageChunk } from "@langchain/core/messages";
import { StringOutputParser } from "@langchain/core/output_parsers";

// 1. Stream & aggregate AIMessageChunk objects with .concat()
const fakeStream = new FakeListChatModel({ responses: ["Streaming works in chunks"] });
const chunks: AIMessageChunk[] = [];
for await (const chunk of await fakeStream.stream("hello")) {
  chunks.push(chunk);
}
const agg = chunks.reduce((acc, c) => acc.concat(c));
console.log("Stream chunk count:", chunks.length, "| Aggregated:", JSON.stringify(agg.content));

// 2. Observe nested pipeline events with streamEvents v2
const fakeEvents = new FakeListChatModel({ responses: ["Event stream"] });
const eventChain = fakeEvents.pipe(new StringOutputParser());
const events: Array<[string, string]> = [];
for await (const ev of eventChain.streamEvents("hi", { version: "v2" })) {
  if (ev.event === "on_chat_model_stream" || ev.event === "on_chain_end") {
    events.push([ev.event, ev.name]);
  }
}
console.log("v2 events sample:", events.slice(0, 3), "total:", events.length);
```

**Observed Output (TypeScript, scratch-verified):**
```text
Stream chunk count: 25 | Aggregated: "Streaming works in chunks"
v2 events sample: [
  [ 'on_chat_model_stream', 'FakeListChatModel' ],
  [ 'on_chat_model_stream', 'FakeListChatModel' ],
  [ 'on_chat_model_stream', 'FakeListChatModel' ]
] total: 13
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Sync vs Async Stream** | `.stream()` (sync) / `.astream()` (async) | `.stream()` (async `IterableReadableStream`) | Python separates sync/async; TS `.stream()` is always async |
| **Chunk Aggregation** | `agg = agg + chunk` (`__add__`) | `agg = acc.concat(chunk)` | Python overloads `+`; TS uses `.concat()` |
| **Events API** | `chain.astream_events(input, version="v2")` | `chain.streamEvents(input, { version: "v2" })` | Always specify `v2` (v1 is legacy and slower) |
| **Fake Model Chunking** | Word/space-sized chunks | Character-by-character chunks | Don't assert exact chunk count across Python & TS |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Define your LLM port to expose `stream(...) -> AsyncIterator[AIMessageChunk]` (Python) / `AsyncIterable<AIMessageChunk>` (TypeScript). Both real provider models and fake models implement this contract.
- **Caching & Queues:** For repeatable prompts, replay cached responses from Redis as synthetic chunks (or publish chunks to a Redis Pub/Sub / Streams channel) so SSE/WebSocket workers can decouple model streaming from client reconnects.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Calling `.stream()` inside an `async` Python web handler | Python | Blocks the asyncio event loop | Use `async for chunk in chain.astream(...)` |
| Omitting `version="v2"` in `astream_events` | Python | Uses deprecated v1 event format or raises deprecation warning | Always pass `version="v2"` |
| Joining only `chunk.content` strings manually | Both | Loses `tool_call_chunks` and `usage_metadata` | Aggregate `AIMessageChunk` via `+` (Python) or `.concat()` (TS) |
| Expecting `streamEvents` to filter automatically | Both | Noisy `on_chain_start`/`on_prompt_end` events flood UI | Filter by `ev.event` and `include_names` / `includeNames` / `tags` |

---

## 8. When to Use (and When NOT to Use)
- **Use When:**
  - Building interactive chat/UI experiences where Time-to-First-Token (TTFT) matters (`.stream()` / `.astream()`).
  - Building agent or multi-step pipelines where the UI needs tool-start/end indicators alongside LLM tokens (`streamEvents` v2).
- **Avoid / Simplify When:**
  - Running offline batch jobs, cron evaluations, or background queues—use `.invoke()` / `.batch()` for simpler error handling and retries.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why should you aggregate AIMessageChunk objects with + / .concat() instead of concatenating chunk.content?</summary>

- **Concise Answer:** `+` (Python) and `.concat()` (TypeScript) merge not just text `content`, but also `tool_call_chunks`, `response_metadata`, and `usage_metadata` into a valid combined message.
- **Go Deeper:** Tool-call arguments arrive as fragmented JSON string deltas across chunks; `.concat()` / `+` stitches them together so `tool_calls` can be parsed cleanly at the end of the stream.
- **Common Trap:** Manually doing `text += chunk.content` and missing tool calls or token-usage counts.
</details>

<details>
<summary>2. [Intermediate] When do you choose streamEvents v2 over .stream() / .astream()?</summary>

- **Concise Answer:** Choose `.stream()` / `.astream()` when you only need the final chain output; choose `streamEvents` v2 when you need visibility into intermediate steps (retriever results, tool calls, sub-chains) inside a nested `Runnable` or agent.
- **Go Deeper:** `v2` uses an async callback stream under the hood and supports `include_names`, `include_tags`, and `include_types` to avoid serializing unneeded payloads.
- **Common Trap:** Leaving `streamEvents` unfiltered and forwarding internal prompt-formatting events to end users.
</details>

<details>
<summary>3. [Advanced] How does streaming interact with a non-streaming Runnable step in the middle of a chain?</summary>

- **Concise Answer:** A non-streaming step buffers its upstream input before emitting a single output, temporarily pausing downstream streaming until it completes.
- **Go Deeper:** Custom `RunnableLambda` functions in Python can accept an `Iterator`/`AsyncIterator` (or use `astream` / `transform`) to stream through without buffering; in TypeScript, generator functions (`async function*`) preserve streaming.
- **Common Trap:** Wrapping a model call in a synchronous helper function that calls `.invoke()` internally, silently breaking end-to-end streaming.
</details>

---

## 10. Further Reading
- [Python LangChain Docs](https://python.langchain.com/docs/introduction/)
- [TypeScript LangChain Docs](https://js.langchain.com/docs/introduction/)
- [LangChain v1 Docs](https://docs.langchain.com/)

---

**Navigation:** [Prev: Tool Calling Basics](./07-tool-calling-basics.md) | [Module Index](./README.md) | [Next: Multimodal Inputs](./09-multimodal-inputs.md)
