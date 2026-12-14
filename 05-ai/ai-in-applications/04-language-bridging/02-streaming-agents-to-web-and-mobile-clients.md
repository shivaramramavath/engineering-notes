# Streaming Agents to Web and Mobile Clients (Language Bridging)

> Streams `AgentRunner` / `LLMClient` events to browsers and mobile apps over **Server-Sent Events (SSE)** or **WebSockets** across FastAPI (`StreamingResponse`), Express, NestJS (`@Sse`), and Next.js App Router (`ReadableStream` + `force-dynamic`), with clean disconnect cancellation.

| Metadata | Value |
| :--- | :--- |
| **Category** | Language Bridging |
| **Level** | Intermediate |
| **Tools Involved** | FastAPI `StreamingResponse` + Express + NestJS `@Sse()` + Next.js App Router `ReadableStream` + WebSockets |
| **Prerequisites** | [`../00-foundations/06-project-layout-fastapi.md`](../00-foundations/06-project-layout-fastapi.md), [`../00-foundations/07-project-layout-nestjs-and-nextjs.md`](../00-foundations/07-project-layout-nestjs-and-nextjs.md), [`../01-single-tool-patterns/04-langchain-chat-endpoint-with-streaming.md`](../01-single-tool-patterns/04-langchain-chat-endpoint-with-streaming.md) |
| **Time to Implement** | 30–45 minutes |
| **Status** | Complete (FastAPI SSE + Express SSE + Web `ReadableStream` cancellation verified; NestJS `@Sse` / Next.js runtime wrapper & WebSocket server marked unverified) |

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
- **Use SSE When:** Streaming unidirectional agent tokens, `tool_start`/`tool_end` status pills, and `final` payloads to web or mobile clients over standard HTTP/2 (`EventSource` or `fetch` stream).
- **Use WebSockets When:** The client needs **bidirectional** mid-stream control (voice/barge-in, live HITL approvals over the same socket, or mobile apps multiplexing chat + presence).
- **Avoid / Simplify When:** Total response time is <500 ms or the caller is a batch/webhook consumer—use a plain JSON endpoint or Redis queue ([`../01-single-tool-patterns/09-langgraph-long-running-agents-with-queues.md`](../01-single-tool-patterns/09-langgraph-long-running-agents-with-queues.md)).

---

## 2. Component-Choice & Role Table

| Component / Tool | Role in This Pattern | Why This Tool (Not an Alternative) | Swappable Port |
| :--- | :--- | :--- | :--- |
| **FastAPI `StreamingResponse`** | Python SSE emitter | Native async generator streaming + `request.is_disconnected()` | `AgentRunner` |
| **Express (`res.write`)** | Node.js SSE emitter | Explicit `req.on("close", ...)` -> `AbortController` propagation | `AgentRunner` |
| **NestJS `@Sse()`** | Declarative RxJS `Observable<MessageEvent>` SSE | Integrates with NestJS guards/DI and `finalize()` teardown | `AgentRunner` |
| **Next.js App Router (`ReadableStream`)** | Edge/BFF SSE proxy (`force-dynamic`) | Prevents static/route caching; `cancel()` aborts upstream fetch | `AgentRunner` |
| **Redis (Pub/Sub or Streams)** | Optional reconnect buffer | Replays missed events via `Last-Event-ID` on mobile reconnect | `Cache` / `Queue` |

---

## 3. Architecture & Data Flow

```mermaid
sequenceDiagram
    participant Client as Web / Mobile Client
    participant BFF as Next.js / Express / NestJS
    participant Py as FastAPI Agent Service
    participant Agent as AgentRunner Port

    Client->>BFF: GET/POST /v1/agents/stream (Accept: text/event-stream)
    BFF->>Py: Forward stream + AbortSignal + traceparent
    Py->>Agent: stream(AgentRequest)
    loop Every AgentEvent (token / tool_start / final)
        Agent-->>Py: AgentEvent
        Py-->>BFF: event: token\ndata: {...}\n\n
        BFF-->>Client: Flush SSE frame
    end
    Client--xBFF: Client disconnects / navigates away
    BFF--xPy: AbortSignal aborts upstream request
    Py->>Agent: request.is_disconnected() -> break & stop LLM tokens
```

---

## 4. Interfaces Used (Ports)
> Defined once in [`00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md) — never duplicated here.

- `AgentRunner` (`stream(request) -> AsyncIterable<AgentEvent>`)
- `LLMClient` (`stream(request) -> AsyncIterable<StreamChunk>`)
- `Tracer` (`startSpan` / `start_span`)

---

## 5. Python Implementation (FastAPI / Service Layer)
> **Wiring only:** Assumes `AgentRunner` port from `00-foundations/04-shared-interfaces`.

```python
# python/sse_agent_route.py
import json
from fastapi import FastAPI, Request
from fastapi.responses import StreamingResponse
from ports import AgentRequest, AgentRunner


def build_streaming_app(agent: AgentRunner) -> FastAPI:
    app = FastAPI()

    @app.get("/v1/agents/stream")
    async def stream_agent(
        request: Request, q: str, thread_id: str, tenant_id: str
    ) -> StreamingResponse:
        async def event_generator():
            req = AgentRequest(input=q, thread_id=thread_id, tenant_id=tenant_id)
            async for ev in agent.stream(req):
                if await request.is_disconnected():
                    break
                payload = json.dumps({"type": ev.type, "payload": ev.payload})
                yield f"event: {ev.type}\ndata: {payload}\n\n"
            yield "event: done\ndata: {}\n\n"

        return StreamingResponse(
            event_generator(),
            media_type="text/event-stream",
            headers={"Cache-Control": "no-cache", "X-Accel-Buffering": "no"},
        )

    return app
```

**Observed Output (scratch-verified with `httpx.ASGITransport` + `pytest`):**
```text
test_04_bridging.py::test_04_02_fastapi_sse_streaming[asyncio] PASSED    [100%]
```

---

## 6. TypeScript Implementation (NestJS / Express / Next.js)
> **Wiring only:** Covers Express, Web `ReadableStream` (Next.js App Router), and NestJS `@Sse()`.

1. **Express SSE with `AbortController` disconnect cleanup (verified):**
```typescript
// typescript/express_sse.ts
import express from "express";
import type { AgentRunner } from "./ports.js";

export function registerAgentSseRoute(app: express.Express, agent: AgentRunner): void {
  app.get("/v1/agents/stream", async (req, res) => {
    const ac = new AbortController();
    req.on("close", () => ac.abort());

    res.setHeader("Content-Type", "text/event-stream");
    res.setHeader("Cache-Control", "no-cache");
    res.setHeader("Connection", "keep-alive");
    res.flushHeaders?.();

    for await (const ev of agent.stream({
      input: String(req.query.q ?? ""),
      threadId: String(req.query.thread_id ?? "default"),
      tenantId: String(req.query.tenant_id ?? "default"),
    })) {
      if (ac.signal.aborted) break;
      res.write(`event: ${ev.type}\ndata: ${JSON.stringify(ev.payload)}\n\n`);
    }
    res.write("event: done\ndata: {}\n\n");
    res.end();
  });
}
```

2. **Next.js App Router `ReadableStream` with `force-dynamic` (`ReadableStream` cancel verified; Next.js runtime wrapper unverified):**
```typescript
// typescript/nextjs_route.ts (app/api/agents/stream/route.ts)
export const dynamic = "force-dynamic";

export function createAgentSseStream(
  agent: AgentRunner,
  agentReq: AgentRequest,
  signal: AbortSignal,
  onAbort: () => void,
): ReadableStream<Uint8Array> {
  const encoder = new TextEncoder();
  return new ReadableStream<Uint8Array>({
    async start(controller) {
      try {
        for await (const ev of agent.stream(agentReq)) {
          if (signal.aborted) break;
          controller.enqueue(
            encoder.encode(`event: ${ev.type}\ndata: ${JSON.stringify(ev.payload)}\n\n`),
          );
        }
        controller.enqueue(encoder.encode("event: done\ndata: {}\n\n"));
        controller.close();
      } catch (err) {
        controller.error(err);
      }
    },
    cancel() {
      onAbort();
    },
  });
}
```

3. **NestJS `@Sse()` & WebSocket Gateway (`unverified (requires @nestjs/common / ws)`):**
- **NestJS `@Sse("stream")`:** Bridge the `AsyncIterable<AgentEvent>` into an RxJS `Observable<MessageEvent>` and attach `finalize(() => ac.abort())` so client disconnects cancel the upstream `AgentRunner`.
- **WebSocket:** Use a WS gateway when mobile clients send `{ type: "cancel" }` or `{ type: "barge_in" }` frames mid-generation, and include a monotonically increasing `seq` per frame for resume on cellular handoff.

**Observed Output (scratch-verified with Vitest + `supertest` + Web `ReadableStream`):**
```text
 ✓ test_04_bridging.test.ts (4 tests) 150ms
```

---

## 7. Python vs TypeScript Differences & Language Bridging

| Concern | FastAPI (`StreamingResponse`) | Express | NestJS `@Sse()` | Next.js App Router |
| :--- | :--- | :--- | :--- | :--- |
| **Buffering Fix** | `X-Accel-Buffering: no` | `res.flushHeaders?.()` | `res` headers via interceptor | `export const dynamic = "force-dynamic"` |
| **Disconnect Hook** | `await request.is_disconnected()` | `req.on("close", ...)` | RxJS `Observable` teardown | `ReadableStream.cancel()` |
| **Upstream Proxy** | `httpx.AsyncClient.stream()` | `fetch(..., { signal })` | `fetch(..., { signal })` | `fetch(..., { signal })` |

---

## 8. Failure Modes, Retries & Guardrails

| Failure Mode | Impact | Mitigation / Guardrail |
| :--- | :--- | :--- |
| Reverse proxy (Nginx/ALB) buffers SSE | Client sees nothing until stream ends | Set `Cache-Control: no-cache`, `X-Accel-Buffering: no`, and 15 s `: ping\n\n` heartbeats |
| Client disconnects mid-stream | Orphaned LLM/agent continues burning tokens | Wire `req.on("close")` / `cancel()` -> `AbortController` -> `request.is_disconnected()` |
| Mobile backgrounding drops TCP socket | Partial answer lost on cellular switch | Emit `id: <seq>` on every SSE event and support `Last-Event-ID` replay from Redis |
| Mid-stream exception after `200 OK` | HTTP status cannot change after headers flush | Emit `event: error\ndata: {"code":"stream_failed"}\n\n` and close cleanly |

---

## 9. Test Plan & Contract Verification
- **SSE Frame & Header Tests:** Verify `Content-Type: text/event-stream`, `X-Accel-Buffering: no`, and `event: token` / `event: final` / `event: done` ordering in `pytest` (`httpx.ASGITransport`) and `vitest` (`supertest`).
- **Cancellation Tests:** Call `reader.cancel()` on `ReadableStream` and assert `AbortController.signal.aborted === true`.
- **Unverified Components:** NestJS `@Sse()` RxJS decorator wiring, Next.js runtime `route.ts` execution, and WebSocket gateway are marked unverified in scratch.

---

## 10. Observability, Caching & Cost Control
- **Telemetry:** Record `gen_ai.*` span attributes for time-to-first-token (TTFT), total stream duration, `finish_reason` (`stop` vs `cancelled`), and token usage emitted on the `final` event.
- **Cost Control:** Disconnect cancellation is the #1 streaming cost control—aborting the upstream LLM/agent immediately on client disconnect prevents paying for unconsumed output tokens.

---

## 11. Interview Questions

<details>
<summary>1. [Intermediate] Why do SSE streams often appear "stuck" behind Nginx or Next.js in production even when they work locally?</summary>

- **Concise Answer:** Reverse proxies buffer responses by default (`proxy_buffering on`) and Next.js may attempt static/route caching unless `export const dynamic = "force-dynamic"` is set.
- **Go Deeper:** Send `Cache-Control: no-cache`, `X-Accel-Buffering: no`, flush headers immediately, and emit periodic `: keepalive\n\n` comments every 15–20 s so idle proxies/CDNs do not reap the connection.
- **Common Trap:** Using `EventSource` in the browser when you need `POST` bodies or custom `Authorization` headers—native `EventSource` only supports `GET` without custom headers, so use `fetch()` + `ReadableStream` parsing on the client.
</details>

<details>
<summary>2. [Advanced] How do you handle mobile client reconnects without re-running the entire agent?</summary>

- **Concise Answer:** Assign each streamed event an incrementing `id:` (or sequence number), append emitted events to a short-lived Redis stream/list keyed by `run_id`, and replay missed events when the client reconnects with `Last-Event-ID`.
- **Go Deeper:** Decouple the agent execution into a background task/worker writing to Redis so a TCP drop never kills a stateful multi-step tool run unless the user explicitly sends a cancel request.
- **Common Trap:** Letting `Last-Event-ID` reconnects re-trigger non-idempotent tool calls from scratch.
</details>

---

## 12. Further Reading
- [`../01-single-tool-patterns/04-langchain-chat-endpoint-with-streaming.md`](../01-single-tool-patterns/04-langchain-chat-endpoint-with-streaming.md)
- [`../00-foundations/07-project-layout-nestjs-and-nextjs.md`](../00-foundations/07-project-layout-nestjs-and-nextjs.md)
- [MDN Server-Sent Events (`EventSource` & wire format)](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events)
- [Next.js Route Handlers & `dynamic = "force-dynamic"`](https://nextjs.org/docs/app/api-reference/file-conventions/route-segment-config#dynamic)

---

**Navigation:** [Prev: ONNX Runtime in Node: When and How](./01-onnx-runtime-in-node-when-and-how.md) | [Module Index](./README.md) | [Next: Shared Schemas: Pydantic and Zod](./03-shared-schemas-pydantic-and-zod.md)
