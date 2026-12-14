# 00 — Tool Selection & 13-Port Interfaces Cheatsheet

> Fast lookup for choosing between deterministic rules, classical ML (`ml_toolkit`), LangChain, LangGraph, and LlamaIndex, wiring the 13 shared ports, and picking a Python-vs-TypeScript bridging strategy.

---

## 1. Tool-Selection Decision Matrix

For full rationale and worked examples, see [`00-foundations/00-what-each-tool-is-for.md`](../00-foundations/00-what-each-tool-is-for.md) and [`00-foundations/02-ml-vs-llm-vs-rag-vs-agent-decision-guide.md`](../00-foundations/02-ml-vs-llm-vs-rag-vs-agent-decision-guide.md).

| Tool / Approach | Best For | Typical Latency | Determinism | Avoid When | Fundamentals Link |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Deterministic Rules / SQL** | Validation, RBAC, exact lookups, threshold alerts, regex parsing | `< 1–5 ms` | 100% | Unstructured text, fuzzy semantics, open-ended synthesis | — |
| **Classical ML (`ml_toolkit` / scikit-learn / LightGBM)** | Tabular classification/regression, churn/fraud scoring, forecasting, anomaly detection | `1–20 ms` | High (calibrated probabilities) | Free-form text generation, zero-shot reasoning without labeled data | [`../../machine-learning/README.md`](../../machine-learning/README.md) |
| **LangChain (v1.x)** | Structured extraction, single-turn chat, simple tool-calling chains, provider abstraction | `300 ms – 5 s` | Low–Medium (use JSON schema / `response_schema`) | Complex multi-step loops with durable state/HITL, heavy document indexing | [`../../langchain/README.md`](../../langchain/README.md) |
| **LlamaIndex** | Document ingestion, chunking, hybrid retrieval, citation-backed QA, reranking pipelines | `400 ms – 4 s` | Medium (grounded in retrieved chunks) | Stateful multi-actor agent workflows, tabular ML prediction | [`../../llamaindex/README.md`](../../llamaindex/README.md) |
| **LangGraph (v1.x)** | Cyclic/stateful agents, checkpointed threads, human-in-the-loop (HITL) interrupts, multi-step triage | `1–30+ s` (or async queue) | Controlled via explicit graph edges | Single-shot prompt/response or simple RAG where a graph adds needless boilerplate | [`../../langgraph/README.md`](../../langgraph/README.md) |

```mermaid
flowchart TD
    Start["New AI Feature"] --> Q1{"Can deterministic rules<br/>or SQL solve it?"}
    Q1 -->|Yes| Rules["Use Rules / SQL (no AI)"]
    Q1 -->|No| Q2{"Tabular / numeric /<br/>time-series prediction?"}
    Q2 -->|Yes| ML["Classical ML (Predictor port)"]
    Q2 -->|No| Q3{"Needs private /<br/>fresh documents?"}
    Q3 -->|Yes| Q4{"Multi-step workflow,<br/>cycles, or HITL?"}
    Q3 -->|No| Q5{"Multi-step workflow,<br/>cycles, or HITL?"}
    Q4 -->|No| RAG["LlamaIndex Retriever + LangChain LLMClient"]
    Q4 -->|Yes| AgentRAG["LangGraph AgentRunner + Retriever Tool"]
    Q5 -->|No| LLM["LangChain LLMClient (chat / extract / tool-call)"]
    Q5 -->|Yes| Agent["LangGraph AgentRunner"]
```

---

## 2. Complete 13-Port Quick Reference

All 13 ports are defined **once** in [`00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md) (`ports.py` / `ports.ts`), with offline fakes in [`00-foundations/05-fake-adapters-and-contract-tests.md`](../00-foundations/05-fake-adapters-and-contract-tests.md).

### A. LLM & Agent Ports

| Port | Python (`Protocol`) Methods | TypeScript (`interface`) Methods | Key DTOs | Production Adapters | Offline Fake |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`LLMClient`** | `async generate(request) -> LLMResponse`<br>`stream(request) -> AsyncIterator[StreamChunk]` | `generate(request): Promise<LLMResponse>`<br>`stream(request): AsyncIterable<StreamChunk>` | `LLMRequest`, `LLMResponse`, `StreamChunk`, `Message`, `Usage` | OpenAI/Anthropic SDK, LangChain `BaseChatModel` | `FakeLLMClient` |
| **`Tool`** | `@property spec -> ToolSpec`<br>`async execute(args) -> ToolResult` | `readonly spec: ToolSpec`<br>`execute(args): Promise<ToolResult>` | `ToolSpec`, `ToolCall`, `ToolResult` | Parameterized DB/HTTP tools, MCP tools | `FakeTool` |
| **`AgentRunner`** | `async run(request) -> AgentResponse`<br>`stream(request) -> AsyncIterator[AgentEvent]` | `run(request): Promise<AgentResponse>`<br>`stream(request): AsyncIterable<AgentEvent>` | `AgentRequest`, `AgentResponse`, `AgentEvent` | LangGraph `CompiledStateGraph`, custom loop | `FakeAgentRunner` |

### B. RAG & Document Ports

| Port | Python (`Protocol`) Methods | TypeScript (`interface`) Methods | Key DTOs | Production Adapters | Offline Fake |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`Embedder`** | `@property dimensions -> int`<br>`async embed(texts) -> list[list[float]]` | `readonly dimensions: number`<br>`embed(texts): Promise<number[][]>` | `Sequence[str]` | OpenAI/Cohere embeddings, HuggingFace | `FakeEmbedder` |
| **`VectorStore`** | `async upsert(records) -> None`<br>`async query(vector, top_k, filters, tenant_id) -> list[ScoredDocument]`<br>`async delete(ids, tenant_id) -> int` | `upsert(records): Promise<void>`<br>`query(vector, topK, filters, tenantId): Promise<ScoredDocument[]>`<br>`delete(ids, tenantId): Promise<number>` | `VectorRecord`, `ScoredDocument`, `Document` | `pgvector`, Qdrant, Pinecone | `InMemoryVectorStore` |
| **`Retriever`** | `async retrieve(query, top_k, tenant_id, filters) -> list[ScoredDocument]` | `retrieve(query, topK, tenantId, filters): Promise<ScoredDocument[]>` | `ScoredDocument`, `Document` | LlamaIndex `VectorIndexRetriever`, hybrid BM25+vector | `FakeRetriever` |
| **`Reranker`** | `async rerank(query, documents, top_k) -> list[ScoredDocument]` | `rerank(query, documents, topK): Promise<ScoredDocument[]>` | `ScoredDocument` | Cohere Rerank, BGE cross-encoder | `FakeReranker` |
| **`DocumentStore`** | `async put(docs) -> None`<br>`async get(doc_id, tenant_id) -> Document \| None`<br>`async delete(doc_id, tenant_id) -> bool` | `put(docs): Promise<void>`<br>`get(docId, tenantId): Promise<Document \| null>`<br>`delete(docId, tenantId): Promise<boolean>` | `Document` | Postgres, S3 + metadata index | `InMemoryDocumentStore` |

### C. Classical ML Ports

| Port | Python (`Protocol`) Methods | TypeScript (`interface`) Methods | Key DTOs | Production Adapters | Offline Fake |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`Predictor`** | `@property model_version -> str`<br>`async predict(item) -> PredictionOutput`<br>`async predict_batch(items) -> list[PredictionOutput]` | `readonly modelVersion: string`<br>`predict(item): Promise<PredictionOutput>`<br>`predictBatch(items): Promise<PredictionOutput[]>` | `PredictionInput`, `PredictionOutput` | `SklearnPredictor`, ONNX Runtime, Python HTTP/gRPC client | `FakePredictor` |
| **`FeatureExtractor`** | `async extract(raw) -> dict[str, Scalar]` | `extract(raw): Promise<Record<string, Scalar>>` | `Scalar` (`str \| int \| float \| bool`) | Deterministic transforms, SQL/Redis feature store, LLM extractor | `FakeFeatureExtractor` |

### D. Infrastructure Ports

| Port | Python (`Protocol`) Methods | TypeScript (`interface`) Methods | Key DTOs | Production Adapters | Offline Fake |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`Cache`** | `async get(key) -> str \| None`<br>`async set(key, value, ttl_seconds) -> None`<br>`async delete(key) -> bool` | `get(key): Promise<string \| null>`<br>`set(key, value, ttlSeconds): Promise<void>`<br>`delete(key): Promise<boolean>` | `str` / `string` | Redis (`redis.asyncio` / `ioredis`) | `InMemoryCache` |
| **`Queue`** | `async enqueue(name, payload, *, idempotency_key, traceparent) -> str`<br>`async dequeue(name) -> Job \| None`<br>`async ack(job_id) -> None` | `enqueue(name, payload, opts?): Promise<string>`<br>`dequeue(name): Promise<Job \| null>`<br>`ack(jobId): Promise<void>` | `Job` | `BullMQ` (TS), `arq` / `Celery` (Python) | `InMemoryQueue` |
| **`Tracer`** | `start_span(name, attributes) -> SpanHandle` | `startSpan(name, attributes?): SpanHandle` | `SpanHandle` (`set_attribute`, `record_exception`, `end`) | OpenTelemetry (`gen_ai.*`) | `InMemoryTracer` |

---

## 3. Python-vs-TypeScript Bridging Chooser

When your web/API tier is TypeScript (Express/NestJS/Next.js) and your ML/RAG/LangGraph logic lives in Python (or vice versa), pick the narrowest boundary that fits your latency and coupling requirements. Deep-dives: [`04-language-bridging/README.md`](../04-language-bridging/README.md).

| Bridging Option | Typical Latency | Best For | Schema Contract | Operational Complexity | Avoid When |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Stay in One Language** | `0 ms` (in-process) | Pure LLM/RAG apps where TS (`@langchain/*`, `llamaindex`) or Python (FastAPI) covers 100% of needs | Native types | Lowest (1 runtime, 1 deploy) | You need `scikit-learn` / PyTorch / LangGraph Python-only features inside a TS-first org |
| **HTTP + JSON (`FastAPI` <-> `TS`)** | `5–30 ms` LAN | Request/response ML scoring, RAG queries, SSE streaming from Python to Next.js/Express | Pydantic v2 -> OpenAPI -> `openapi-typescript` (`v7.13.0`) + Zod | Low (standard REST + healthchecks) | High-throughput binary tensor payloads or `>5k RPS` internal RPC |
| **gRPC (`@grpc/grpc-js` `v1.14.7`)** | `2–10 ms` LAN | High-QPS internal service-to-service ML inference, bidirectional streaming | `.proto` schemas (compiled to Python + TS) | Medium (HTTP/2 load balancing, proto codegen) | Browser-facing endpoints or teams without proto CI tooling |
| **Redis Queue (`BullMQ` / `arq` / `Celery`)** | `50 ms – minutes` (async) | Document ingestion, batch ML scoring, long-running LangGraph jobs, retries + DLQ | Versioned JSON envelope + `idempotency_key` + `traceparent` | Medium (Redis + worker fleet) | User is waiting synchronously for `< 200 ms` response |
| **In-Process ONNX (`onnxruntime-node` `v1.32.0`)** | `1–15 ms` | Small/medium tabular or embedding models exported from `scikit-learn` / PyTorch running directly in Node.js | Fixed tensor input/output shapes + parity tests | Low–Medium (no Python sidecar; must test numerical parity) | Custom Python pre/post-processing (`pandas`, complex NLP tokenizers) or frequent model hot-swaps |

---

**Navigation:** [Prev: Module 07 Interview](../07-interview/README.md) | [Module Index](./README.md) | [Next: Queues, Caches & Deployment Checklists](./01-queues-caches-and-deployment-checklists.md)
