# Module 04: Language Bridging (`04-language-bridging/`)

> Production patterns for bridging **Python (FastAPI / ML / LangGraph / LlamaIndex)** and **TypeScript (Express / NestJS / Next.js)** backends—covering HTTP/gRPC/Redis bridges, in-process ONNX Runtime inference in Node.js, SSE/WebSocket agent streaming, shared Pydantic + Zod contracts, monorepo Docker Compose wiring, and when to stay in a single language.

---

## Prerequisites

Before reading this module, review the foundations and integration concerns:

- **Application Foundations:** [`../00-foundations/README.md`](../00-foundations/README.md) (especially [`04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md), [`05-fake-adapters-and-contract-tests.md`](../00-foundations/05-fake-adapters-and-contract-tests.md), [`06-project-layout-fastapi.md`](../00-foundations/06-project-layout-fastapi.md), and [`07-project-layout-nestjs-and-nextjs.md`](../00-foundations/07-project-layout-nestjs-and-nextjs.md))
- **Tool Tracks (Fundamentals):**
  - Classical ML & `ml_toolkit`: [`../../machine-learning/README.md`](../../machine-learning/README.md)
  - LangChain v1.x: [`../../langchain/README.md`](../../langchain/README.md)
  - LlamaIndex: [`../../llamaindex/README.md`](../../llamaindex/README.md)
  - LangGraph v1.x: [`../../langgraph/README.md`](../../langgraph/README.md)
- **Track Conventions & Verified Facts:** [`../AIA_CONVENTIONS.md`](../AIA_CONVENTIONS.md) | [`../AIA_FACTS.md`](../AIA_FACTS.md)

---

## Module Index (`00`–`05`)

| # | Note | Transport / Boundary | Focus | Link |
| :-: | :--- | :--- | :--- | :--- |
| **00** | **Python ML Service Called from a TS Backend** | HTTP / gRPC / Redis Queue | `Predictor` over REST + `openapi-typescript` v7.13.0, `@grpc/grpc-js`, `BullMQ`/`arq` | [`00-python-ml-service-called-from-a-typescript-backend.md`](./00-python-ml-service-called-from-a-typescript-backend.md) |
| **01** | **ONNX Runtime in Node: When & How** | In-Process (`onnxruntime-node`) | Export Python model to `.onnx`, run in Node `v1.31.1`, parity & skew checks | [`01-onnx-runtime-in-node-when-and-how.md`](./01-onnx-runtime-in-node-when-and-how.md) |
| **02** | **Streaming Agents to Web & Mobile Clients** | SSE & WebSocket | FastAPI `StreamingResponse`, Express, NestJS `@Sse`, Next.js `ReadableStream`, disconnect abort | [`02-streaming-agents-to-web-and-mobile-clients.md`](./02-streaming-agents-to-web-and-mobile-clients.md) |
| **03** | **Shared Schemas: Pydantic & Zod** | JSON Schema / Codegen | Single source of truth across Python Pydantic v2 and TypeScript Zod v4 | [`03-shared-schemas-pydantic-and-zod.md`](./03-shared-schemas-pydantic-and-zod.md) |
| **04** | **Monorepo & Docker Compose Layout** | Service Mesh / Local Dev | Multi-service `apps/web`, `services/api-ts`, `services/ml-py`, Redis, OTel collector | [`04-monorepo-and-docker-compose-layout.md`](./04-monorepo-and-docker-compose-layout.md) |
| **05** | **When to Stay in One Language** | Architecture Decision | Latency/ops cost of dual-runtime stacks vs pure-Python or pure-TS | [`05-when-to-stay-in-one-language.md`](./05-when-to-stay-in-one-language.md) |

---

**Navigation:** [Prev: Module 03 Integration Concerns](../03-integration-concerns/README.md) | [First Note: Python ML Service Called from a TS Backend](./00-python-ml-service-called-from-a-typescript-backend.md)
