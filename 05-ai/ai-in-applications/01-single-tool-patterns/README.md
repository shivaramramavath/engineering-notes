# Module 01: Single-Tool Patterns (`01-single-tool-patterns/`)

> Production integration patterns for **one AI tool at a time**—classical ML (`ml_toolkit`/scikit-learn), LangChain v1.x, LlamaIndex, or LangGraph—wired into **Python (FastAPI)** and **TypeScript (Express / NestJS / Next.js)** backends using the 13 shared ports, Redis caching/queues, and OpenTelemetry `gen_ai.*` observability.

---

## Prerequisites

Before reading this module, review the foundations and tool-track fundamentals:

- **Application Foundations:** [`../00-foundations/README.md`](../00-foundations/README.md) (especially [`04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md) and [`05-fake-adapters-and-contract-tests.md`](../00-foundations/05-fake-adapters-and-contract-tests.md))
- **Tool Tracks (Fundamentals):**
  - Classical ML & `ml_toolkit`: [`../../machine-learning/README.md`](../../machine-learning/README.md)
  - LangChain v1.x: [`../../langchain/README.md`](../../langchain/README.md)
  - LlamaIndex: [`../../llamaindex/README.md`](../../llamaindex/README.md)
  - LangGraph v1.x: [`../../langgraph/README.md`](../../langgraph/README.md)
- **Track Conventions & Verified Facts:** [`../AIA_CONVENTIONS.md`](../AIA_CONVENTIONS.md) | [`../AIA_FACTS.md`](../AIA_FACTS.md)

---

## Module Index (`00`–`09`)

| # | Note | Tool & Execution Mode | Focus | Link |
| :-: | :--- | :--- | :--- | :--- |
| **00** | **ML Model as a Prediction API** | `ml_toolkit` / sklearn (Sync HTTP) | `lifespan` model loading, `/healthz` vs `/readyz`, `Predictor` port, TS HTTP proxy | [`00-ml-model-as-a-prediction-api.md`](./00-ml-model-as-a-prediction-api.md) |
| **01** | **ML Batch Scoring & Scheduled Jobs** | `ml_toolkit` / sklearn (Batch / Cron) | Chunked `predict_batch`, idempotent chunk/output keys, TS trigger & poll client | [`01-ml-batch-scoring-and-scheduled-jobs.md`](./01-ml-batch-scoring-and-scheduled-jobs.md) |
| **02** | **ML in a Queue Worker with Redis** | `ml_toolkit` + Redis (`arq`/Celery/BullMQ) | API enqueue -> Redis worker -> `Predictor` + `Cache` result store + `traceparent` | [`02-ml-in-a-queue-worker-with-redis.md`](./02-ml-in-a-queue-worker-with-redis.md) |
| **03** | **LangChain Structured Extraction Endpoint** | LangChain v1.x (Sync HTTP) | `with_structured_output` behind `LLMClient`, Pydantic v2 / Zod boundary validation | [`03-langchain-structured-extraction-endpoint.md`](./03-langchain-structured-extraction-endpoint.md) |
| **04** | **LangChain Streaming Chat Endpoint** | LangChain v1.x (SSE) | FastAPI `StreamingResponse`, Express/NestJS `@Sse()`, Next.js `ReadableStream` | [`04-langchain-chat-endpoint-with-streaming.md`](./04-langchain-chat-endpoint-with-streaming.md) |
| **05** | **LangChain Tool-Calling Service** | LangChain v1.x (Bounded Loop) | `Tool` port, parameterized execution, `LLM01`/`LLM03` guardrails, max-step cap | [`05-langchain-tool-calling-service.md`](./05-langchain-tool-calling-service.md) |
| **06** | **LlamaIndex Document QA Service** | LlamaIndex (Sync / SSE RAG) | `Retriever` + `Reranker` ports, tenant-scoped metadata filters, citation grounding | [`06-llamaindex-document-qa-service.md`](./06-llamaindex-document-qa-service.md) |
| **07** | **LlamaIndex Ingestion & Indexing Pipeline** | LlamaIndex (Async / Queue) | `DocumentStore` + `Embedder` + `VectorStore`, content-hash dedup, incremental re-index | [`07-llamaindex-ingestion-pipeline-as-a-service.md`](./07-llamaindex-ingestion-pipeline-as-a-service.md) |
| **08** | **LangGraph Stateful Agent API** | LangGraph v1.x (SSE + Checkpointer) | `AgentRunner` port, `thread_id` + `tenant_id` isolation, `interrupt` / HITL resume | [`08-langgraph-stateful-agent-api.md`](./08-langgraph-stateful-agent-api.md) |
| **09** | **LangGraph Long-Running Agent with Queue** | LangGraph + Redis Queue | Durable offloaded graph execution, Redis status/events, cancellation & timeouts | [`09-langgraph-long-running-agents-with-queues.md`](./09-langgraph-long-running-agents-with-queues.md) |

---

**Navigation:** [Prev: Module 00 Foundations](../00-foundations/README.md) | [First Note: ML Model as a Prediction API](./00-ml-model-as-a-prediction-api.md)
