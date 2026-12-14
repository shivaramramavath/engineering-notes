# Serving & SSE Streaming Boundaries (Dual-Language Framework Note)

> Exposing LangChain runnables and agents over HTTP using Server-Sent Events (SSE) behind a thin, framework-agnostic service boundary.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangChain (`langchain-core` / `@langchain/core`) |
| **Level** | Intermediate |
| **Prerequisites** | [04-provider-interface-and-fake-model.md](../00-setup/04-provider-interface-and-fake-model.md), [01-core/README.md](../01-core/README.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete |
| **Python Baseline** | `langchain-core >= 1.9.4`, Python `3.12+` |
| **TypeScript Baseline** | `@langchain/core >= 1.5.4`, Node `22 LTS`, TS `5.x+` |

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
- **What It Is:** A thin HTTP/SSE transport layer that translates incoming HTTP requests into `ChatService` calls, streams `astream` / `.stream()` (or `astream_events` v2) chunks as `text/event-stream` frames, and propagates client disconnects cleanly.
- **Why It Exists:** Coupling FastAPI, Express, or Hono route handlers directly to prompts, retrievers, or `create_agent` makes business logic untestable without an HTTP server and causes resource leaks when clients close tabs mid-stream.
- **Setup Reference:** Provider interfaces (`ChatProvider`), fake models, and `MODEL_NAME` env loading live once in [04-provider-interface-and-fake-model.md](../00-setup/04-provider-interface-and-fake-model.md) and [00-setup/README.md](../00-setup/README.md).
- **Related Capabilities:** Compose streaming chains from [01-core/README.md](../01-core/README.md), RAG pipelines from [02-retrieval/README.md](../02-retrieval/README.md), tool-calling agents from [03-agents-and-tools/README.md](../03-agents-and-tools/README.md), and `thread_id` persistence from [04-memory/README.md](../04-memory/README.md).

---

## 2. Architecture & Flow

```mermaid
sequenceDiagram
    participant Client as Browser / Client
    participant Proxy as Reverse Proxy (Nginx / CDN)
    participant HTTP as Thin HTTP Route
    participant Svc as ChatService Interface
    participant LC as LangChain Runnable / Agent

    Client->>Proxy: POST /chat/stream (Accept: text/event-stream)
    Proxy->>HTTP: Forward request + X-Request-Id
    HTTP->>Svc: stream_sse(prompt, thread_id, signal)
    Svc->>LC: astream() / stream() with configurable.thread_id
    loop Token / Event Chunks
        LC-->>Svc: AIMessageChunk
        Svc-->>HTTP: "data: {\"type\":\"token\",\"text\":\"...\"}\n\n"
        HTTP-->>Client: Flush SSE frame
    end
    Client--xHTTP: Disconnect (AbortSignal / CancelledError)
    HTTP--xLC: Cancel upstream provider stream
```

---

## 3. Python Implementation
> **Setup:** Imports shared `BaseChatModel` and `FakeListChatModel` per [04-provider-interface-and-fake-model.md](../00-setup/04-provider-interface-and-fake-model.md).

```python
import asyncio
import json
from collections.abc import AsyncIterator
from typing import Protocol

from langchain_core.language_models.chat_models import BaseChatModel
from langchain_core.language_models.fake_chat_models import FakeListChatModel
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.runnables import RunnableConfig


class ChatService(Protocol):
    def stream_sse(self, prompt: str, thread_id: str) -> AsyncIterator[str]: ...


class LangChainChatService:
    def __init__(self, model: BaseChatModel) -> None:
        self._chain = ChatPromptTemplate.from_messages([("human", "{input}")]) | model

    async def stream_sse(self, prompt: str, thread_id: str) -> AsyncIterator[str]:
        config: RunnableConfig = {"configurable": {"thread_id": thread_id}}
        async for chunk in self._chain.astream({"input": prompt}, config=config):
            text = getattr(chunk, "content", "")
            if text:
                payload = json.dumps({"type": "token", "text": text})
                yield f"data: {payload}\n\n"
        yield f"data: {json.dumps({'type': 'done'})}\n\n"


# Thin FastAPI adapter (reference boundary; FastAPI not required to test the service):
# @app.post("/chat/stream")
# async def chat_stream(req: ChatRequest, svc: ChatService = Depends(get_chat_service)):
#     return StreamingResponse(
#         svc.stream_sse(req.prompt, req.thread_id),
#         media_type="text/event-stream",
#         headers={"Cache-Control": "no-cache", "X-Accel-Buffering": "no"},
#     )

async def main() -> None:
    svc = LangChainChatService(FakeListChatModel(responses=["Hello from SSE!"]))
    async for frame in svc.stream_sse("Hi", "thread-42"):
        print(frame.strip())

asyncio.run(main())
```

**Observed Output (Python, scratch-verified):**
```text
data: {"type": "token", "text": "H"}
data: {"type": "token", "text": "e"}
data: {"type": "token", "text": "l"}
data: {"type": "token", "text": "l"}
data: {"type": "token", "text": "o"}
data: {"type": "token", "text": " "}
data: {"type": "token", "text": "f"}
data: {"type": "token", "text": "r"}
data: {"type": "token", "text": "o"}
data: {"type": "token", "text": "m"}
data: {"type": "token", "text": " "}
data: {"type": "token", "text": "S"}
data: {"type": "token", "text": "S"}
data: {"type": "token", "text": "E"}
data: {"type": "token", "text": "!"}
data: {"type": "done"}
```

---

## 4. TypeScript Implementation
> **Setup:** Imports shared `BaseChatModel` and `FakeListChatModel` per [04-provider-interface-and-fake-model.md](../00-setup/04-provider-interface-and-fake-model.md).

```typescript
import { FakeListChatModel } from "@langchain/core/utils/testing";
import { ChatPromptTemplate } from "@langchain/core/prompts";
import type { BaseChatModel } from "@langchain/core/language_models/chat_models";

interface ChatService {
  streamSSE(prompt: string, threadId: string, signal?: AbortSignal): AsyncGenerator<string>;
}

class LangChainChatService implements ChatService {
  private chain;
  constructor(model: BaseChatModel) {
    this.chain = ChatPromptTemplate.fromMessages([["human", "{input}"]]).pipe(model);
  }

  async *streamSSE(prompt: string, threadId: string, signal?: AbortSignal): AsyncGenerator<string> {
    const stream = await this.chain.stream(
      { input: prompt },
      { configurable: { thread_id: threadId }, signal }
    );
    for await (const chunk of stream) {
      if (chunk.content) {
        yield `data: ${JSON.stringify({ type: "token", text: chunk.content })}\n\n`;
      }
    }
    yield `data: ${JSON.stringify({ type: "done" })}\n\n`;
  }
}

// Thin Web/Fetch adapter (works in Hono, Next.js Route Handlers, or Node HTTP):
// const encoder = new TextEncoder();
// return new Response(new ReadableStream({
//   async start(controller) {
//     for await (const frame of svc.streamSSE(prompt, threadId, req.signal)) {
//       controller.enqueue(encoder.encode(frame));
//     }
//     controller.close();
//   }
// }), { headers: { "Content-Type": "text/event-stream", "Cache-Control": "no-cache" } });

const svc = new LangChainChatService(new FakeListChatModel({ responses: ["Hello from SSE!"] }));
for await (const frame of svc.streamSSE("Hi", "thread-42")) {
  console.log(frame.trim());
}
```

**Observed Output (TypeScript, scratch-verified):**
```text
data: {"type":"token","text":"H"}
data: {"type":"token","text":"e"}
data: {"type":"token","text":"l"}
data: {"type":"token","text":"l"}
data: {"type":"token","text":"o"}
data: {"type":"token","text":" "}
data: {"type":"token","text":"f"}
data: {"type":"token","text":"r"}
data: {"type":"token","text":"o"}
data: {"type":"token","text":"m"}
data: {"type":"token","text":" "}
data: {"type":"token","text":"S"}
data: {"type":"token","text":"S"}
data: {"type":"token","text":"E"}
data: {"type":"token","text":"!"}
data: {"type":"done"}
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Streaming API** | `chain.astream(...)` / `chain.astream_events(..., version="v2")` | `chain.stream(...)` / `chain.streamEvents(..., { version: "v2" })` | Always pass `version="v2"` when streaming intermediate tool/agent events. |
| **Cancellation** | `asyncio.CancelledError` / `request.is_disconnected()` | `AbortSignal` (`req.signal` passed in `RunnableConfig`) | Uncancelled streams continue burning provider tokens after client disconnect. |
| **HTTP Adapter** | FastAPI `StreamingResponse` / Starlette `EventSourceResponse` | Web `ReadableStream` (Hono / Next.js) or Node `ServerResponse` | Keep HTTP framework imports strictly in the route layer, never in `ChatService`. |
| **Feature Parity** | Full | Full | Identical SSE framing (`data: ...\n\n`) works across both runtimes. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Route handlers depend only on `ChatService` (`Protocol` in Python, `interface` in TypeScript). Swapping a single-turn chain for a LangGraph `create_agent` or a fake test implementation requires zero HTTP route changes.
- **Caching & Queues:** For identical deterministic queries, check a Redis response cache *before* opening an SSE stream (or replay cached tokens). Emit post-stream analytics, feedback, and trace exports onto a Redis queue rather than blocking the final `done` frame.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Reverse proxy buffers SSE | Both | Client sees nothing for 10s, then all tokens at once | Set `Cache-Control: no-cache` and `X-Accel-Buffering: no` on SSE responses. |
| Blocking sync `.invoke()` in async route | Python | Event loop stalls; concurrent requests freeze | Use `astream()` / `ainvoke()` inside `async def` handlers. |
| Dropping `req.signal` on stream | TypeScript | Provider billing continues after user closes tab | Pass `{ signal: req.signal }` in `RunnableConfig` and handle `AbortError`. |
| Unbounded JSON error leaks in SSE | Both | Raw stack traces or API keys sent to browser | Catch exceptions inside the generator and emit `{"type":"error","code":"..."}` safely. |

---

## 8. When to Use (and When NOT to Use)
- **Use When:** Building interactive chat UIs, copilot sidebars, or agent progress feeds where time-to-first-token (TTFT) matters.
- **Avoid / Simplify When:** Running batch extraction, webhooks, or structured JSON pipelines where the consumer cannot act until the full payload arrives—use standard `POST` JSON or async job queues instead.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why use Server-Sent Events (SSE) instead of WebSockets for LLM token streaming?</summary>

- **Concise Answer:** LLM token streaming is unidirectional (server to client) over standard HTTP/1.1 or HTTP/2, making SSE simpler to load-balance, proxy, and authenticate than stateful WebSockets.
- **Go Deeper:** User turns are short `POST` requests while responses stream over `text/event-stream`. SSE also works seamlessly with standard HTTP headers, TLS termination, and CDN/edge runtimes.
- **Common Trap:** Using `GET` with query parameters for long prompts—URL length limits and proxy access logs will truncate or leak user prompts. Use `POST` returning `text/event-stream` (via `fetch` + `ReadableStream` on the client).
</details>

<details>
<summary>2. [Intermediate] How do you prevent wasted LLM token spend when a user cancels or closes the browser mid-stream?</summary>

- **Concise Answer:** Propagate the HTTP request's cancellation signal (`AbortSignal` in TS, `asyncio.CancelledError` / disconnect check in Python) into `RunnableConfig` so the underlying provider HTTP request aborts immediately.
- **Go Deeper:** In Node/Web runtimes, pass `signal: req.signal` to `.stream()`. In FastAPI/Starlette, wrap `astream()` with disconnect polling or ASGI cancellation handling, and clean up checkpointer locks in `finally`.
- **Common Trap:** Buffering the entire `astream()` into a list before returning `StreamingResponse`, which defeats both TTFT and early cancellation.
</details>

<details>
<summary>3. [Advanced] How do you stream both final tokens and tool-call status updates from a LangGraph agent over SSE?</summary>

- **Concise Answer:** Use `astream_events(..., version="v2")` (Python) or `streamEvents(..., { version: "v2" })` (TS) and filter by `event` type (`on_chat_model_stream` for tokens, `on_tool_start` / `on_tool_end` for tool progress) into typed SSE frames.
- **Go Deeper:** Map internal LangChain events to a stable, versioned client protocol (`token`, `tool_status`, `done`, `error`) inside `ChatService` so frontend clients are never coupled to LangChain's internal event schema.
- **Common Trap:** Forwarding raw `astream_events` payloads directly to the browser—this leaks internal prompt templates, tool arguments, and metadata.
</details>

---

## 10. Further Reading
- [LangChain Python Docs — Streaming](https://python.langchain.com/docs/introduction/)
- [LangChain TypeScript Docs — Streaming](https://js.langchain.com/docs/introduction/)
- [LangChain v1 Docs](https://docs.langchain.com/)

---

**Navigation:** [Prev: Security & Prompt Injection](./05-security-and-prompt-injection.md) | [Module Index](./README.md) | [Next: Observability with OpenTelemetry](./07-observability-with-opentelemetry.md)
