# Project Layout: NestJS & Next.js (`07-project-layout-nestjs-and-nextjs.md`)

> NestJS modular DI container using `InjectionToken` Symbols for swappable AI ports, paired with a Next.js App Router `ReadableStream` SSE boundary and `server-only` BFF isolation.

| Metadata | Value |
| :--- | :--- |
| **Module** | `00-foundations` |
| **Level** | Foundational / Production |
| **Tools Involved** | NestJS 11+, Next.js 15+/16 App Router, TypeScript, Zod, BullMQ, `ReadableStream` |
| **Prerequisites** | [04-shared-interfaces-in-python-and-typescript.md](./04-shared-interfaces-in-python-and-typescript.md), [05-fake-adapters-and-contract-tests.md](./05-fake-adapters-and-contract-tests.md) |
| **Status** | Complete (`ReadableStream` SSE + `AbortSignal` + token DI verified in Vitest; NestJS/Next.js framework runtime marked unverified) |

---

## Table of Contents
1. [NestJS Backend vs Next.js App Router BFF](#1-nestjs-backend-vs-nextjs-app-router-bff)
2. [Directory Trees & Layer Responsibilities](#2-directory-trees--layer-responsibilities)
3. [Architecture & Data Flow](#3-architecture--data-flow)
4. [Interfaces Used (Ports)](#4-interfaces-used-ports)
5. [TypeScript Implementation (NestJS DI Tokens + Next.js `ReadableStream` SSE)](#5-typescript-implementation-nestjs-di-tokens--nextjs-readablestream-sse)
6. [Failure Modes, Retries & Guardrails](#6-failure-modes-retries--guardrails)
7. [Test Plan & Contract Verification](#7-test-plan--contract-verification)
8. [Observability, Caching & Cost Control](#8-observability-caching--cost-control)
9. [Interview Questions](#9-interview-questions)
10. [Further Reading](#10-further-reading)

---

## 1. NestJS Backend vs Next.js App Router BFF

In TypeScript AI stacks, **NestJS** serves as the durable backend (DI modules, BullMQ workers, multi-provider adapters, Redis cache), while **Next.js App Router** acts as the **Backend-for-Frontend (BFF)**—enforcing user session auth, proxying or streaming SSE via web-standard `ReadableStream`, and keeping API keys out of `"use client"` bundles.

For framework fundamentals, see [`../../../03-backend/nestjs/README.md`](../../../03-backend/nestjs/README.md) and [`../../../02-frontend/nextjs/README.md`](../../../02-frontend/nextjs/README.md).

---

## 2. Directory Trees & Layer Responsibilities

### NestJS Backend (`apps/api/`)
```text
src/
├── ai/
│   ├── ai.module.ts          # Dynamic module wiring Symbol tokens -> real or fake adapters
│   ├── ai.tokens.ts          # Symbol("LLM_CLIENT"), Symbol("CACHE"), Symbol("QUEUE")
│   ├── ports/                # TypeScript interfaces (from 00-foundations/04)
│   ├── adapters/             # FakeLLMClient, OpenAILLMClient, RedisCache, BullMQQueue
│   ├── services/             # ChatService (@Injectable() injecting ports via @Inject)
│   ├── controllers/          # ChatController (@Sse() or Res() streaming)
│   └── workers/              # BullMQ @Processor() reusing ChatService
└── config/
    └── env.schema.ts         # Zod env validation (see 08-configuration-secrets-and-versioning.md)
```

### Next.js App Router BFF (`apps/web/`)
```text
src/
├── app/
│   ├── api/
│   │   └── chat/
│   │       └── route.ts      # export const dynamic = "force-dynamic" + ReadableStream SSE
│   └── (chat)/page.tsx       # Server Component shell + "use client" stream consumer
└── lib/
    └── ai-client.ts          # import "server-only" — auth check + upstream NestJS/FastAPI call
```

| Layer | Responsibility | Key Rule |
| :--- | :--- | :--- |
| **NestJS `ai.tokens.ts`** | `Symbol` DI tokens for ports | TypeScript `interface`s erase at runtime; always bind via `Symbol` |
| **NestJS `ai.module.ts`** | `useFactory` / `useClass` provider map | Swaps `Fake*` vs real adapters from validated `NODE_ENV` / `USE_FAKES` |
| **Next.js `route.ts`** | `ReadableStream` SSE boundary | Must set `dynamic = "force-dynamic"` and forward `req.signal` (`AbortSignal`) |
| **Next.js `lib/ai-client.ts`** | Server-only BFF fetch/stream | `import "server-only"` prevents accidental bundling into client JS |

---

## 3. Architecture & Data Flow

```mermaid
flowchart LR
    Browser["Browser ('use client')"] -->|"POST /api/chat"| NextRoute["Next.js app/api/chat/route.ts"]
    NextRoute -->|"ReadableStream + AbortSignal"| BFF["lib/ai-client.ts (server-only)"]
    BFF -->|"HTTP / SSE + x-request-id"| NestCtrl["NestJS ChatController"]
    NestCtrl --> NestSvc["ChatService (@Injectable)"]
    NestSvc -->|"@Inject(LLM_CLIENT)"| Token["Symbol('LLM_CLIENT')"]
    Token --> Adapter["OpenAIAdapter or FakeLLMClient"]
```

---

## 4. Interfaces Used (Ports)
> Defined once in [`04-shared-interfaces-in-python-and-typescript.md`](./04-shared-interfaces-in-python-and-typescript.md) — never duplicated here.

- `LLMClient`
- `Cache`
- `Queue` (BullMQ in NestJS)

---

## 5. TypeScript Implementation (NestJS DI Tokens + Next.js `ReadableStream` SSE)

### NestJS DI Module Tokens (*framework wiring; not executed in scratch*)
```typescript
// src/ai/ai.tokens.ts
export const AI_TOKENS = {
  LLM_CLIENT: Symbol("LLM_CLIENT"),
  CACHE: Symbol("CACHE"),
  MODEL_NAME: Symbol("MODEL_NAME"),
} as const;

// src/ai/ai.module.ts
import { Module } from "@nestjs/common";
import { AI_TOKENS } from "./ai.tokens";

@Module({
  providers: [
    {
      provide: AI_TOKENS.MODEL_NAME,
      useFactory: () => process.env.MODEL_NAME ?? "fake-llm-v1",
    },
    {
      provide: AI_TOKENS.LLM_CLIENT,
      useFactory: () =>
        process.env.USE_FAKES === "true" ? new FakeLLMClient() : new RealLLMClient(),
    },
    ChatService,
  ],
  exports: [ChatService],
})
export class AiModule {}
```

### Next.js App Router `ReadableStream` SSE Boundary (*stream & `AbortSignal` verified in Vitest*)
```typescript
// app/api/chat/route.ts
export const dynamic = "force-dynamic";

export async function POST(req: Request): Promise<Response> {
  const { prompt } = (await req.json()) as { prompt: string };
  const encoder = new TextEncoder();

  const stream = new ReadableStream<Uint8Array>({
    async start(controller) {
      try {
        for await (const chunk of llm.stream(prompt, model, req.signal)) {
          if (req.signal.aborted) break;
          controller.enqueue(encoder.encode(`data: ${JSON.stringify({ token: chunk })}\n\n`));
        }
        controller.enqueue(encoder.encode("data: [DONE]\n\n"));
        controller.close();
      } catch (err) {
        controller.error(err);
      }
    },
  });

  return new Response(stream, {
    headers: {
      "Content-Type": "text/event-stream; charset=utf-8",
      "Cache-Control": "no-cache, no-transform",
      Connection: "keep-alive",
    },
  });
}
```

**Observed Output (scratch-verified in `E:\Learning\AIA-scratch\ts\test_07_sse_di.test.ts` via Vitest):**
```text
 RUN  v5.1.2 E:/Learning/AIA-scratch/ts

 ✓ test_07_sse_di.test.ts (2 tests) 27ms
```

---

## 6. Failure Modes, Retries & Guardrails

| Failure Mode | Impact | Mitigation / Guardrail |
| :--- | :--- | :--- |
| Using TypeScript `interface` directly in NestJS `@Inject()` | Runtime DI error (interfaces erase at compile time) | Always bind ports via `Symbol` tokens (`AI_TOKENS.LLM_CLIENT`) |
| Missing `export const dynamic = "force-dynamic"` in Next.js | Cached/buffered empty or stale SSE response | Force dynamic rendering + `Cache-Control: no-cache, no-transform` |
| Client disconnects mid-stream without `AbortSignal` check | Upstream LLM keeps generating and billing tokens | Pass `req.signal` to `llm.stream(..., signal)` and break immediately |
| Importing server AI SDKs in `"use client"` components | Secret key leak + build failure | Guard server modules with `import "server-only"` |

---

## 7. Test Plan & Contract Verification
- **DI Token Resolution:** Test NestJS `TestingModule` (or `Map<symbol, unknown>` container) resolves `AI_TOKENS.LLM_CLIENT` to `FakeLLMClient` offline.
- **SSE Framing & Cancellation (`vitest`):** Assert `Content-Type: text/event-stream`, valid `data: {...}\n\n` frames ending in `data: [DONE]\n\n`, and immediate termination when `AbortController.abort()` fires.

---

## 8. Observability, Caching & Cost Control
- **Telemetry:** Propagate `traceparent` / `x-request-id` from Next.js `route.ts` into NestJS/FastAPI headers so browser-to-LLM spans link under one trace.
- **Caching & Queues:** Keep Redis `Cache` and BullMQ `Queue` inside NestJS (not Next.js serverless routes) so connection pools stay bounded.
- **Cost Control:** Cancel upstream LLM streams on `req.signal.aborted` to stop token generation when users close the tab.

---

## 9. Interview Questions

<details>
<summary>1. [Intermediate] Why does NestJS require <code>Symbol</code> or string injection tokens for TypeScript port interfaces?</summary>

- **Concise Answer:** TypeScript `interface`s are erased during transpilation to JavaScript, so NestJS's `Reflect.getMetadata` cannot see an interface at runtime.
- **Go Deeper:** Using `Symbol("LLM_CLIENT")` with `@Inject(AI_TOKENS.LLM_CLIENT)` preserves type safety at compile time while giving NestJS's DI container a concrete runtime key to swap `FakeLLMClient` for `OpenAILLMClient`.
- **Common Trap:** Changing a port from an `interface` to an `abstract class` just for DI couples your domain ports to NestJS metadata conventions instead of pure TS interfaces.
</details>

<details>
<summary>2. [Advanced] What happens if a Next.js App Router SSE handler omits <code>req.signal</code> propagation?</summary>

- **Concise Answer:** When the user navigates away or clicks "Stop generating," the browser closes the HTTP connection, but the Next.js server continues consuming and paying for the full upstream LLM stream until completion.
- **Go Deeper:** Passing `req.signal` into `fetch(..., { signal: req.signal })` or the `LLMClient.stream()` iterator aborts the upstream socket immediately on client disconnect.
- **Common Trap:** Only checking `controller.close()` in `cancel()` without aborting the upstream `fetch`/SDK iterator.
</details>

---

## 10. Further Reading
- [NestJS Track Index](../../../03-backend/nestjs/README.md)
- [Next.js Track Index](../../../02-frontend/nextjs/README.md)
- [Next.js Route Handlers & SSE](../../../02-frontend/nextjs/08-route-handlers-and-proxy/README.md)
- [Next.js AI Engineering Module](../../../02-frontend/nextjs/17-ai/README.md)

---

**Navigation:** [Prev: Project Layout (FastAPI)](./06-project-layout-fastapi.md) | [Module Index](./README.md) | [Next: Configuration, Secrets & Versioning](./08-configuration-secrets-and-versioning.md)
