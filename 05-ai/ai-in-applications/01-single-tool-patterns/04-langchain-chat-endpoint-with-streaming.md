# LangChain Chat Endpoint with Streaming (AI Integration Pattern)

> Stream LLM tokens over Server-Sent Events (SSE) using FastAPI `StreamingResponse` and Express / Next.js `ReadableStream`, with client-disconnect cancellation and bounded Redis session history.

| Metadata | Value |
| :--- | :--- |
| **Category** | Single-Tool Pattern |
| **Level** | Intermediate |
| **Tools Involved** | FastAPI (`StreamingResponse`) + Express / Next.js (`ReadableStream`) + LangChain (`astream` adapter) + Redis |
| **Prerequisites** | [Shared Interfaces](../00-foundations/04-shared-interfaces-in-python-and-typescript.md), [Project Layout: NestJS & Next.js](../00-foundations/07-project-layout-nestjs-and-nextjs.md), [LangChain Track](../../langchain/README.md) |
| **Time to Implement** | 30–40 minutes |
| **Status** | Complete (HTTP + SSE + abort tests verified offline with `FakeLLMClient`; live Redis/OTLP unverified — requires external service) |

---

## Table of Contents
1. [When to Use (and When NOT to Use)](#1-when-to-use-and-when-not-to-use)
2. [Component-Choice & Role Table](#2-component-choice--role-table)
3. [Architecture & Data Flow](#3-architecture--data-flow)
4. [Interfaces Used (Ports)](#4-interfaces-used-ports)
5. [Python Implementation (FastAPI / Service Layer)](#5-python-implementation-fastapi--service-layer)
6. [TypeScript Implementation (NestJS / Express / Next.js)](#6-typescript-implementation-nestjs--express--nextjs)
7. [Python vs TypeScript Differences & Language Bridging](#7-python-vs-typescript-differences--language-bridging)
8. [Failure Modes, Retries & Guardrails](#8-failure-modes-retries--guardrails)
9. [Test Plan & Contract Verification](#9-test-plan--contract-verification)
10. [Observability, Caching & Cost Control](#10-observability-caching--cost-control)
11. [Interview Questions](#11-interview-questions)
12. [Further Reading](#12-further-reading)

---

## 1. When to Use (and When NOT to Use)
- **Use When:** Users read conversational responses interactively in a UI where time-to-first-token (TTFT) under 500 ms matters more than waiting for the full completion.
- **Avoid / Simplify When:** The consumer is a background job, webhook, or strict JSON extractor (`03-langchain-structured-extraction-endpoint.md`), where a single non-streaming `POST` response is simpler and easier to validate.

---

## 2. Component-Choice & Role Table

| Component / Tool | Role in This Pattern | Why This Tool (Not an Alternative) | Swappable Port |
| :--- | :--- | :--- | :--- |
| **LangChain (`astream`)** | Token-by-token async generator behind `LLMClient.stream` | Normalizes provider SSE chunk formats; see [LangChain Memory](../../langchain/04-memory/README.md) | `LLMClient` |
| **FastAPI `StreamingResponse` / Web `ReadableStream`** | Server-Sent Events (`text/event-stream`) transport | Unidirectional server-to-client HTTP streaming works through standard CDNs/proxies without WebSocket state | — |
| **Redis** | Sliding-window session history (`chat:hist:v1:{tenant}:{session}`) | Sub-ms read/write per turn with automatic TTL expiry | `Cache` |
| **OpenTelemetry (`gen_ai.*`)** | Span covering full stream lifetime | Records `gen_ai.usage.*` from the final chunk and flags `stream.cancelled` on abort | `Tracer` |

---

## 3. Architecture & Data Flow

```mermaid
flowchart LR
    Client["Browser / Client"] -->|"POST /v1/chat/stream"| API["FastAPI / Express / Next.js"]
    API --> Service["StreamingChatService"]
    Service -->|"1. Load last N turns"| CachePort["Cache (Redis)"]
    Service -->|"2. stream(LLMRequest)"| LLMPort["LLMClient"]
    LLMPort -->|"StreamChunk"| Service
    Service -->|"event: token"| Client
    Client -.->|"Disconnect / AbortSignal"| Service
    Service -->|"3. Save full turn (only if completed)"| CachePort
```

---

## 4. Interfaces Used (Ports)
> Defined once in [`00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md) — never duplicated here.

- `LLMClient` (`stream(LLMRequest) -> AsyncIterator<StreamChunk>` / `AsyncIterable<StreamChunk>`)
- `Cache` (`get`, `set`)
- `Tracer` (`start_span` / `startSpan`)

---

## 5. Python Implementation (FastAPI / Service Layer)
> **Wiring only:** Assumes ports/fakes from `00-foundations/04-shared-interfaces` and `05-fake-adapters`.

```python
import json
from collections.abc import AsyncIterator, Awaitable, Callable
from fastapi import Depends, FastAPI, Request
from fastapi.responses import StreamingResponse
from pydantic import BaseModel, Field

from ports import Cache, LLMClient, LLMRequest, Message, Tracer


class ChatStreamRequest(BaseModel):
    tenant_id: str = Field(min_length=1)
    session_id: str = Field(min_length=1)
    message: str = Field(min_length=1, max_length=4000)


class StreamingChatService:
    MAX_HISTORY_MESSAGES = 10

    def __init__(
        self, llm: LLMClient, cache: Cache, tracer: Tracer, model_name: str
    ) -> None:
        self._llm = llm
        self._cache = cache
        self._tracer = tracer
        self._model = model_name

    def _history_key(self, tenant_id: str, session_id: str) -> str:
        return f"chat:hist:v1:{tenant_id}:{session_id}"

    async def load_history(self, tenant_id: str, session_id: str) -> list[Message]:
        raw = await self._cache.get(self._history_key(tenant_id, session_id))
        if not raw:
            return []
        return [Message(role=m["role"], content=m["content"]) for m in json.loads(raw)]

    async def save_history(
        self, tenant_id: str, session_id: str, messages: list[Message]
    ) -> None:
        trimmed = messages[-self.MAX_HISTORY_MESSAGES :]
        payload = json.dumps([{"role": m.role, "content": m.content} for m in trimmed])
        await self._cache.set(
            self._history_key(tenant_id, session_id), payload, ttl_seconds=3600
        )

    async def stream_sse(
        self,
        req: ChatStreamRequest,
        is_disconnected: Callable[[], Awaitable[bool]],
    ) -> AsyncIterator[str]:
        history = await self.load_history(req.tenant_id, req.session_id)
        messages = [
            Message(role="system", content="You are a concise support assistant."),
            *history,
            Message(role="user", content=req.message),
        ]
        llm_req = LLMRequest(
            messages=messages,
            model=self._model,
            metadata={"tenant_id": req.tenant_id, "session_id": req.session_id},
        )
        chunks: list[str] = []
        completed = False

        with self._tracer.start_span(
            "chat",
            {
                "gen_ai.operation.name": "chat",
                "gen_ai.request.model": self._model,
                "tenant.id": req.tenant_id,
            },
        ) as span:
            try:
                async for chunk in self._llm.stream(llm_req):
                    if await is_disconnected():
                        span.set_attribute("stream.cancelled", True)
                        return
                    if chunk.delta:
                        chunks.append(chunk.delta)
                        yield f"event: token\ndata: {json.dumps({'delta': chunk.delta})}\n\n"
                    if chunk.usage is not None:
                        span.set_attribute("gen_ai.usage.input_tokens", chunk.usage.input_tokens)
                        span.set_attribute("gen_ai.usage.output_tokens", chunk.usage.output_tokens)
                completed = True
                yield "event: done\ndata: {}\n\n"
            finally:
                if completed:
                    await self.save_history(
                        req.tenant_id,
                        req.session_id,
                        [
                            *history,
                            Message(role="user", content=req.message),
                            Message(role="assistant", content="".join(chunks)),
                        ],
                    )


def create_app(service: StreamingChatService) -> FastAPI:
    app = FastAPI()
    app.state.service = service

    def get_service(request: Request) -> StreamingChatService:
        return request.app.state.service

    @app.post("/v1/chat/stream")
    async def chat_stream(
        body: ChatStreamRequest,
        request: Request,
        svc: StreamingChatService = Depends(get_service),  # noqa: B008
    ) -> StreamingResponse:
        return StreamingResponse(
            svc.stream_sse(body, request.is_disconnected),
            media_type="text/event-stream",
            headers={"Cache-Control": "no-cache", "X-Accel-Buffering": "no"},
        )

    return app
```

**Observed Output (scratch-verified with `FakeLLMClient`, `InMemoryCache`, `InMemoryTracer`):**
```text
..\AIA-scratch\py\test_04_chat_streaming.py::test_chat_streaming_emits_sse_and_persists_history PASSED [ 57%]
..\AIA-scratch\py\test_04_chat_streaming.py::test_chat_streaming_disconnect_cancels_without_saving_partial PASSED [ 71%]
```

---

## 6. TypeScript Implementation (NestJS / Express / Next.js)
> **Wiring only:** Assumes ports/fakes from `00-foundations/04-shared-interfaces` and `05-fake-adapters`. `createSseStream` works directly in Next.js App Router (`export const dynamic = "force-dynamic"`) and Express.

```typescript
import express from "express";
import type { Cache, LLMClient, Message, Tracer } from "./ports.js";

export interface ChatStreamInput {
  tenantId: string;
  sessionId: string;
  message: string;
}

export class StreamingChatService {
  private static readonly MAX_HISTORY_MESSAGES = 10;

  constructor(
    private readonly llm: LLMClient,
    private readonly cache: Cache,
    private readonly tracer: Tracer,
    private readonly modelName: string,
  ) {}

  private historyKey(tenantId: string, sessionId: string): string {
    return `chat:hist:v1:${tenantId}:${sessionId}`;
  }

  async loadHistory(tenantId: string, sessionId: string): Promise<Message[]> {
    const raw = await this.cache.get(this.historyKey(tenantId, sessionId));
    return raw ? (JSON.parse(raw) as Message[]) : [];
  }

  async saveHistory(tenantId: string, sessionId: string, messages: Message[]): Promise<void> {
    const trimmed = messages.slice(-StreamingChatService.MAX_HISTORY_MESSAGES);
    await this.cache.set(this.historyKey(tenantId, sessionId), JSON.stringify(trimmed), 3600);
  }

  createSseStream(input: ChatStreamInput, signal?: AbortSignal): ReadableStream<Uint8Array> {
    const encoder = new TextEncoder();
    return new ReadableStream<Uint8Array>({
      start: async (controller) => {
        const history = await this.loadHistory(input.tenantId, input.sessionId);
        const messages: Message[] = [
          { role: "system", content: "You are a concise support assistant." },
          ...history,
          { role: "user", content: input.message },
        ];
        const span = this.tracer.startSpan("chat", {
          "gen_ai.operation.name": "chat",
          "gen_ai.request.model": this.modelName,
          "tenant.id": input.tenantId,
        });
        const chunks: string[] = [];
        let completed = false;
        try {
          for await (const chunk of this.llm.stream({
            messages,
            model: this.modelName,
            metadata: { tenant_id: input.tenantId, session_id: input.sessionId },
          })) {
            if (signal?.aborted) {
              span.setAttribute("stream.cancelled", true);
              controller.close();
              return;
            }
            if (chunk.delta) {
              chunks.push(chunk.delta);
              controller.enqueue(
                encoder.encode(`event: token\ndata: ${JSON.stringify({ delta: chunk.delta })}\n\n`),
              );
            }
            if (chunk.usage) {
              span.setAttribute("gen_ai.usage.input_tokens", chunk.usage.inputTokens);
              span.setAttribute("gen_ai.usage.output_tokens", chunk.usage.outputTokens);
            }
          }
          completed = true;
          controller.enqueue(encoder.encode("event: done\ndata: {}\n\n"));
          controller.close();
        } catch (err) {
          span.recordException(err);
          controller.error(err);
        } finally {
          if (completed) {
            await this.saveHistory(input.tenantId, input.sessionId, [
              ...history,
              { role: "user", content: input.message },
              { role: "assistant", content: chunks.join("") },
            ]);
          }
          span.end();
        }
      },
    });
  }
}

export function createStreamingApp(service: StreamingChatService): express.Express {
  const app = express();
  app.use(express.json());
  app.post("/v1/chat/stream", async (req, res) => {
    const ac = new AbortController();
    // Use res.on("close") guarded by !res.writableEnded; req.on("close") fires when body finishes
    res.on("close", () => {
      if (!res.writableEnded) ac.abort();
    });

    res.setHeader("Content-Type", "text/event-stream; charset=utf-8");
    res.setHeader("Cache-Control", "no-cache");
    res.setHeader("Connection", "keep-alive");

    const reader = service.createSseStream(req.body as ChatStreamInput, ac.signal).getReader();
    const decoder = new TextDecoder();
    while (true) {
      const { value, done } = await reader.read();
      if (done) break;
      res.write(decoder.decode(value));
    }
    res.end();
  });
  return app;
}
```

**Observed Output (scratch-verified with Vitest + Supertest + `tsc --noEmit`):**
```text
 ✓ test_04_chat_streaming.test.ts (2 tests) 101ms
```

---

## 7. Python vs TypeScript Differences & Language Bridging
- **Disconnect Detection:** FastAPI exposes `await request.is_disconnected()` inside the `StreamingResponse` generator. In Express, **never** attach `ac.abort()` to `req.on("close")` alone (Node fires it once the JSON body finishes reading); attach it to `res.on("close", () => { if (!res.writableEnded) ac.abort(); })`. In Next.js App Router, pass `request.signal` directly into `createSseStream`.
- **Proxy Buffering:** Nginx and some API gateways buffer small responses unless `X-Accel-Buffering: no` and `Cache-Control: no-cache` headers are set.

---

## 8. Failure Modes, Retries & Guardrails

| Failure Mode | Impact | Mitigation / Guardrail |
| :--- | :--- | :--- |
| **Client disconnects mid-stream** | Orphaned LLM generation burns tokens and writes truncated history | Poll `is_disconnected()` / check `AbortSignal`; persist to Redis only when `completed = True` |
| **Mid-stream provider error after HTTP 200** | Cannot change HTTP status code once headers are flushed | Emit `event: error` SSE frame with sanitized message and close cleanly |
| **Unbounded session history growth** | Context window overflow and rising input token cost | Slice history to `MAX_HISTORY_MESSAGES` (last 10 messages) before saving to Redis |
| **Cross-tenant session hijacking** | Tenant A reads Tenant B's chat history | Prefix Redis key with `tenant_id` (`chat:hist:v1:{tenant_id}:{session_id}`) |

---

## 9. Test Plan & Contract Verification
- **Contract Tests:** Verify `LLMClient.stream` yields `StreamChunk` deltas, emits `event: token` + `event: done`, persists multi-turn history, and skips persistence on disconnect.
- **Unit & HTTP Tests:** `pytest` + FastAPI `TestClient` (2/2 tests passed); `vitest` + `supertest` + `tsc --noEmit` (2/2 tests passed).

---

## 10. Observability, Caching & Cost Control
- **Telemetry:** Keep the OTel `chat` span open across the entire `async for` loop, attaching `gen_ai.usage.input_tokens`, `gen_ai.usage.output_tokens`, and `stream.cancelled` before closing in `finally`.
- **Caching & History:** Redis (`Cache` port) stores bounded session history with a 3600s TTL; live Redis is *unverified (requires external service)*.
- **Cost Control:** Sliding-window trimming (`MAX_HISTORY_MESSAGES = 10`) plus immediate upstream cancellation on client disconnect caps per-session token growth.

---

## 11. Interview Questions

<details>
<summary>1. [Intermediate] Why can't you return HTTP 502 if an LLM provider fails halfway through an SSE stream?</summary>

- **Concise Answer:** HTTP status `200 OK` and `Content-Type: text/event-stream` headers are already flushed to the client before the first token is sent.
- **Go Deeper:** Instead, emit a structured `event: error\ndata: {"code":"upstream_error"}\n\n` frame, close the stream, and avoid saving the partial assistant message to session history.
- **Common Trap:** Throwing an unhandled exception inside the generator, which leaves the client hanging until socket timeout.
</details>

<details>
<summary>2. [Advanced] Why did `req.on("close")` break SSE streaming in Express/Node, and what is the correct signal?</summary>

- **Concise Answer:** In Node.js HTTP servers, `req.on("close")` can fire as soon as the incoming request body is consumed, prematurely aborting the response stream.
- **Go Deeper:** Listen to `res.on("close", ...)` and check `!res.writableEnded` so you only trigger `AbortController.abort()` when the client actually disconnects before `res.end()`.
- **Common Trap:** Forgetting `!res.writableEnded`, which triggers false-positive cancellation metrics on every normal stream completion.
</details>

---

## 12. Further Reading
- [FastAPI StreamingResponse Docs](https://fastapi.tiangolo.com/advanced/custom-response/#streamingresponse)
- [Next.js Route Handlers: Streaming](https://nextjs.org/docs/app/building-your-application/routing/route-handlers#streaming)
- [Sibling Track: LangChain Memory](../../langchain/04-memory/README.md)
- [Foundation: Project Layout (NestJS & Next.js)](../00-foundations/07-project-layout-nestjs-and-nextjs.md)

---

**Navigation:** [Prev: LangChain Structured Extraction Endpoint](./03-langchain-structured-extraction-endpoint.md) | [Module Index](./README.md) | [Next: LangChain Tool-Calling Service](./05-langchain-tool-calling-service.md)
