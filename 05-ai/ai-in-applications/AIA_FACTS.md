# AI in Applications Verified Facts (`AIA_FACTS.md`)

> Verified ecosystem facts (verified 2026-12-14) + reused baseline facts from `ML_FACTS.md`, `LC_FACTS.md`, `LG_FACTS.md`, and `LI_FACTS.md`.

## 1. Web, Queue & Bridging Baseline
- **FastAPI + Uvicorn:** Native SSE via `StreamingResponse(..., media_type="text/event-stream", headers={"Cache-Control": "no-cache", "X-Accel-Buffering": "no"})` or `EventSourceResponse`.
- **Express:** Manual `Content-Type: text/event-stream`, `Cache-Control: no-cache`, `Connection: keep-alive` with `req.on("close", ...)` cleanup.
- **NestJS:** Declarative `@Sse()` with RxJS `Observable<MessageEvent>` or web-standard `ReadableStream`.
- **Next.js App Router:** `export const dynamic = "force-dynamic"` + web `ReadableStream` returned immediately in `new Response(stream, ...)`.
- **Queues & OTel Propagation:**
  - TypeScript: **BullMQ** (`bullmq-otel` / `opentelemetry-instrumentation-bullmq`) propagates `TraceContext` across queue boundaries.
  - Python: **Celery** (`opentelemetry-instrumentation-celery`) or **arq** (explicit `traceparent` injection in job dict).
- **OpenTelemetry GenAI Semantic Conventions:** `open-telemetry/semantic-conventions-genai` (`gen_ai.operation.name`, `gen_ai.provider.name`, `gen_ai.request.model`, `gen_ai.response.model`, `gen_ai.usage.input_tokens`, `gen_ai.usage.output_tokens`, `gen_ai.agent.name`, `execute_tool`).
- **Bridging & ONNX:**
  - `onnxruntime` / `onnxruntime-node`: `v1.31.1` / `v1.32.0`
  - `openapi-typescript`: `v7.13.0`
  - `@grpc/grpc-js`: `v1.14.7`
- **Security (OWASP LLM Top 10 2025/2026):** `LLM01:2026` Prompt Injection, `LLM03:2026` Excessive Agency (moved up from `LLM06:2025`) — mitigate via least-privilege parameterized tools, scoped per-user tokens, strict `<untrusted_context>` isolation, HITL approvals on state-changing actions, and deterministic argument validation.
