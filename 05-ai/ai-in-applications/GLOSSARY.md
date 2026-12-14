# AI Integration & Architecture Glossary (`GLOSSARY.md`)

> A–Z reference of 60 core terms used across `05-ai/ai-in-applications/` (`00`–`08`).

[A](#a) · [B](#b) · [C](#c) · [D](#d) · [E](#e) · [F](#f) · [G](#g) · [H](#h) · [I](#i) · [L](#l) · [M](#m) · [N](#n) · [O](#o) · [P](#p) · [Q](#q) · [R](#r) · [S](#s) · [T](#t) · [U](#u) · [V](#v) · [W](#w) · [Z](#z)

---

## A

- **Adapter:** Concrete implementation of one of the 13 shared ports (e.g., a LangChain `LLMClient`, a Redis `Cache`, or a scikit-learn `Predictor`). See [`00-foundations/`](./00-foundations/03-reference-architecture-ports-and-adapters.md).
- **ADR (Architecture Decision Record):** Short, versioned document capturing context, options considered, decision, and consequences for an integration choice. See [`06-decision-records-and-anti-patterns/`](./06-decision-records-and-anti-patterns/00-architecture-decision-record-template-with-three-worked-examples.md).
- **AgentRunner:** Shared port abstracting stateful or multi-step agent execution (`run`, `stream`, `resume`) behind LangGraph or custom loops. See [`00-foundations/`](./00-foundations/04-shared-interfaces-in-python-and-typescript.md).
- **Anti-Pattern:** Recurring architectural mistake (e.g., using an LLM for deterministic tabular scoring, or calling synchronous LLM APIs inside a web worker without timeouts). See [`06-decision-records-and-anti-patterns/`](./06-decision-records-and-anti-patterns/01-anti-patterns.md).
- **arq:** Lightweight async Redis job queue for Python (`asyncio`-native), paired with explicit W3C `traceparent` propagation. See [`03-integration-concerns/`](./03-integration-concerns/01-queue-architecture-with-redis.md).

## B

- **Backpressure:** Mechanism to slow or reject incoming requests/jobs when downstream LLM rate limits, GPU workers, or Redis queues saturate. See [`03-integration-concerns/`](./03-integration-concerns/10-scaling-and-capacity.md).
- **Batch Scoring:** Running an ML `Predictor` or LLM extraction job over large datasets offline on a schedule rather than per-request. See [`01-single-tool-patterns/`](./01-single-tool-patterns/01-ml-batch-scoring-and-scheduled-jobs.md).
- **Blueprint:** End-to-end production system design combining multiple ports, HTTP/queue boundaries, observability, and failure recovery. See [`05-blueprints/`](./05-blueprints/README.md).
- **BullMQ:** Redis-backed distributed job queue for Node.js/TypeScript with retries, backoff, rate limiting, and OpenTelemetry propagation. See [`03-integration-concerns/`](./03-integration-concerns/01-queue-architecture-with-redis.md).

## C

- **Cache (Port):** Shared interface (`get`, `set`, `delete`) implemented over Redis for exact response caching, embedding caching, feature caching, and semantic caching. See [`03-integration-concerns/`](./03-integration-concerns/02-caching-layers.md).
- **Checkpointer:** Persistent state store (Postgres, Redis, SQLite) used by LangGraph to save graph state per `thread_id` for durability and human-in-the-loop resume. See [`01-single-tool-patterns/`](./01-single-tool-patterns/08-langgraph-stateful-agent-api.md).
- **Circuit Breaker:** Fault-tolerance pattern that fails fast when an upstream LLM provider or ML service exceeds error thresholds, preventing cascading timeouts. See [`03-integration-concerns/`](./03-integration-concerns/03-idempotency-retries-and-timeouts.md).
- **Contract Test:** Shared test suite executed against both fake and real adapters to guarantee behavioral parity across Python and TypeScript. See [`00-foundations/`](./00-foundations/05-fake-adapters-and-contract-tests.md).
- **Cross-Component Evaluation:** Measuring end-to-end quality across ML routers, retrieval recall/MRR, and LLM faithfulness together rather than in isolation. See [`02-combination-patterns/`](./02-combination-patterns/15-evaluation-across-components.md).

## D

- **Dead-Letter Queue (DLQ):** Queue holding jobs that exhausted all retry attempts for manual inspection or replay. See [`03-integration-concerns/`](./03-integration-concerns/01-queue-architecture-with-redis.md).
- **DocumentStore (Port):** Shared interface for persisting raw documents, parsed chunks, and ingestion metadata with tenant isolation. See [`00-foundations/`](./00-foundations/04-shared-interfaces-in-python-and-typescript.md).
- **Dual-Language Backend:** Architecture pairing a TypeScript API/BFF (Express/NestJS/Next.js) with a Python ML/AI service over HTTP, gRPC, or Redis queues. See [`04-language-bridging/`](./04-language-bridging/00-python-ml-service-called-from-a-typescript-backend.md).

## E

- **Embedder (Port):** Shared interface converting text chunks or queries into dense vectors, typically wrapped with an embedding cache. See [`00-foundations/`](./00-foundations/04-shared-interfaces-in-python-and-typescript.md).
- **Excessive Agency (`LLM03:2026`):** OWASP LLM Top 10 risk where an agent has overly broad tool permissions or executes state-changing actions without approval. See [`03-integration-concerns/`](./03-integration-concerns/09-security.md).

## F

- **Fake Adapter:** Deterministic in-memory implementation of a port (e.g., `FakeLLMClient`, `FakePredictor`) used in fast unit and contract tests with zero network calls. See [`00-foundations/`](./00-foundations/05-fake-adapters-and-contract-tests.md).
- **FeatureExtractor (Port):** Shared interface transforming raw domain entities or LLM outputs into numeric/categorical feature vectors for a `Predictor`. See [`02-combination-patterns/`](./02-combination-patterns/04-llm-as-feature-extractor-for-ml.md).
- **Feature Store / Cache:** Low-latency store (often Redis) serving precomputed ML features at inference time to avoid training-serving skew. See [`03-integration-concerns/`](./03-integration-concerns/02-caching-layers.md).

## G

- **`gen_ai.*` Semantic Conventions:** OpenTelemetry standard attributes (`gen_ai.operation.name`, `gen_ai.provider.name`, `gen_ai.request.model`, `gen_ai.usage.input_tokens`, `gen_ai.usage.output_tokens`) for tracing LLM calls. See [`03-integration-concerns/`](./03-integration-concerns/05-observability.md).
- **gRPC:** High-performance binary RPC protocol (`@grpc/grpc-js` / `grpcio`) used for low-latency TypeScript-to-Python ML inference calls. See [`04-language-bridging/`](./04-language-bridging/00-python-ml-service-called-from-a-typescript-backend.md).
- **Guardrail:** Pre- or post-inference check (ML classifier, regex, schema validator, or policy engine) blocking unsafe, off-topic, or malformed inputs/outputs. See [`02-combination-patterns/`](./02-combination-patterns/03-ml-classifier-as-router-and-guardrail-in-front-of-an-llm.md).

## H

- **Hexagonal Architecture (Ports & Adapters):** Pattern isolating core application logic from external frameworks (FastAPI, NestJS, LangChain, Redis) via explicit interfaces. See [`00-foundations/`](./00-foundations/03-reference-architecture-ports-and-adapters.md).
- **HITL (Human-in-the-Loop):** Workflow pausing agent execution (via LangGraph `interrupt()`) until a human approves, edits, or rejects a state-changing action. See [`02-combination-patterns/`](./02-combination-patterns/07-anomaly-detection-plus-llm-triage-agent-with-approval.md).
- **Hybrid Retrieval:** Combining dense vector search with sparse keyword search (BM25) and optional reranking for higher recall. See [`02-combination-patterns/`](./02-combination-patterns/00-llamaindex-retrieval-plus-langchain-generation.md).

## I

- **Idempotency Key:** Client- or caller-supplied unique key ensuring retried AI requests or queued jobs do not execute duplicate side effects or double-bill tokens. See [`03-integration-concerns/`](./03-integration-concerns/03-idempotency-retries-and-timeouts.md).
- **Ingestion Pipeline:** Asynchronous workflow parsing, chunking, embedding, and indexing documents into a `VectorStore` and `DocumentStore`. See [`01-single-tool-patterns/`](./01-single-tool-patterns/07-llamaindex-ingestion-pipeline-as-a-service.md).
- **Interview Bank:** Scenario-based architecture questions covering tool selection, bridging, scaling, and failure modes. See [`07-interview/`](./07-interview/00-aia-interview-bank.md).

## L

- **LangChain:** Framework providing model/provider abstractions, structured extraction, LCEL composition, and tool-calling primitives. See [`01-single-tool-patterns/`](./01-single-tool-patterns/03-langchain-structured-extraction-endpoint.md).
- **LangGraph:** Stateful graph orchestration library for cyclic workflows, durable persistence, and HITL agents. See [`01-single-tool-patterns/`](./01-single-tool-patterns/08-langgraph-stateful-agent-api.md).
- **LlamaIndex:** Data framework specializing in document ingestion, indexing, hybrid retrieval, and query engines. See [`01-single-tool-patterns/`](./01-single-tool-patterns/06-llamaindex-document-qa-service.md).
- **LLMClient (Port):** Shared interface (`generate`, `generate_structured`, `stream`) decoupling application code from LLM SDKs. See [`00-foundations/`](./00-foundations/04-shared-interfaces-in-python-and-typescript.md).

## M

- **ML Router:** Fast, inexpensive classical ML classifier placed in front of an LLM to route simple queries to templates/small models and complex ones to frontier models. See [`02-combination-patterns/`](./02-combination-patterns/03-ml-classifier-as-router-and-guardrail-in-front-of-an-llm.md).
- **Multi-Tenancy:** Isolating data, vector indices, caches, rate limits, and cost budgets per `tenant_id` across shared infrastructure. See [`02-combination-patterns/`](./02-combination-patterns/13-multi-tenant-ai-backend.md).

## O

- **ONNX Runtime (`onnxruntime-node`):** Cross-platform inference engine enabling TypeScript/Node.js services to run exported classical ML or small encoder models in-process without a Python hop. See [`04-language-bridging/`](./04-language-bridging/01-onnx-runtime-in-node-when-and-how.md).
- **OpenAPI Codegen (`openapi-typescript`):** Generating TypeScript client types and schemas directly from a FastAPI Pydantic OpenAPI specification. See [`04-language-bridging/`](./04-language-bridging/03-shared-schemas-pydantic-and-zod.md).

## P

- **Port:** Language-level interface (`Protocol` in Python, `interface` in TypeScript) defining a capability boundary. See [`00-foundations/`](./00-foundations/04-shared-interfaces-in-python-and-typescript.md).
- **Predictor (Port):** Shared interface (`predict`, `predict_batch`) for classical ML models (classification, regression, anomaly detection, forecasting). See [`01-single-tool-patterns/`](./01-single-tool-patterns/00-ml-model-as-a-prediction-api.md).
- **Prompt Injection (`LLM01:2026`):** OWASP LLM Top 10 vulnerability where untrusted user or retrieved text hijacks model instructions; mitigated with `<untrusted_context>` delimiters and least-privilege tools. See [`03-integration-concerns/`](./03-integration-concerns/09-security.md).
- **Pydantic:** Python data-validation and schema library used at FastAPI boundaries and for LLM structured outputs. See [`04-language-bridging/`](./04-language-bridging/03-shared-schemas-pydantic-and-zod.md).

## Q

- **Queue (Port):** Shared interface (`enqueue`, `get_status`) implemented over Redis (BullMQ / arq / Celery) for slow or bursty AI workloads. See [`03-integration-concerns/`](./03-integration-concerns/01-queue-architecture-with-redis.md).

## R

- **Rate Limiting & Token Quota:** Enforcing per-tenant/per-user request and token budgets (e.g., Redis token bucket) to prevent runaway LLM spend. See [`03-integration-concerns/`](./03-integration-concerns/04-rate-limiting-quotas-and-cost-control.md).
- **Reranker (Port):** Shared interface re-scoring retrieved candidate chunks (e.g., cross-encoder or LLM reranker) before final generation. See [`02-combination-patterns/`](./02-combination-patterns/09-recommender-plus-llm-reranking-and-explanations.md).
- **Retriever (Port):** Shared interface returning ranked document chunks for a query, decoupling LlamaIndex or custom hybrid search from callers. See [`02-combination-patterns/`](./02-combination-patterns/00-llamaindex-retrieval-plus-langchain-generation.md).

## S

- **Semantic Cache:** Redis/vector cache returning stored LLM responses when a new query's embedding exceeds a similarity threshold. See [`03-integration-concerns/`](./03-integration-concerns/02-caching-layers.md).
- **SHAP + LLM Explainer:** Pattern combining deterministic SHAP feature attributions from an ML model with an LLM that translates them into human-readable explanations. See [`02-combination-patterns/`](./02-combination-patterns/06-explaining-ml-predictions-with-an-llm.md).
- **SSE (Server-Sent Events):** Unidirectional HTTP streaming protocol (`text/event-stream`) used by FastAPI, Express, NestJS (`@Sse()`), and Next.js (`ReadableStream`) to stream tokens and agent events. See [`04-language-bridging/`](./04-language-bridging/02-streaming-agents-to-web-and-mobile-clients.md).
- **Structured Extraction:** Constraining an LLM to emit schema-validated JSON (Pydantic/Zod) for downstream APIs or ML feature pipelines. See [`01-single-tool-patterns/`](./01-single-tool-patterns/03-langchain-structured-extraction-endpoint.md).

## T

- **Tenant Isolation:** Ensuring queries, caches, vector namespaces, and logs never leak data across tenants. See [`02-combination-patterns/`](./02-combination-patterns/13-multi-tenant-ai-backend.md).
- **Tool (Port):** Shared interface wrapping deterministic backend capabilities (SQL, HTTP, ML scoring) with strict argument schemas for agent invocation. See [`01-single-tool-patterns/`](./01-single-tool-patterns/05-langchain-tool-calling-service.md).
- **`traceparent`:** W3C Trace Context header propagated across HTTP, gRPC, and Redis queue boundaries so distributed AI spans form a single trace. See [`03-integration-concerns/`](./03-integration-concerns/05-observability.md).
- **Tracer (Port):** Shared observability interface emitting OpenTelemetry spans and `gen_ai.*` metrics. See [`03-integration-concerns/`](./03-integration-concerns/05-observability.md).

## U

- **Untrusted Context Isolation:** Wrapping retrieved RAG chunks or user-supplied text in explicit delimiters (`<untrusted_context>`) so instructions inside data are not treated as system prompts. See [`03-integration-concerns/`](./03-integration-concerns/09-security.md).

## V

- **VectorStore (Port):** Shared interface (`upsert`, `query`, `delete`) abstracting vector databases (pgvector, Qdrant, Pinecone, Redis) with tenant filters. See [`00-foundations/`](./00-foundations/04-shared-interfaces-in-python-and-typescript.md).
- **Versioning:** Co-versioning ML model artifacts, prompt templates, embedding models, vector indices, and Pydantic/Zod schemas to enable safe rollbacks. See [`03-integration-concerns/`](./03-integration-concerns/07-versioning-models-prompts-indices-and-schemas.md).

## W

- **WebSocket:** Bidirectional full-duplex protocol used when clients need real-time cancel/interrupt signals alongside streaming agent output. See [`04-language-bridging/`](./04-language-bridging/02-streaming-agents-to-web-and-mobile-clients.md).

## Z

- **Zod:** TypeScript schema-declaration and runtime-validation library paired with Pydantic for cross-language API contracts and structured LLM outputs. See [`04-language-bridging/`](./04-language-bridging/03-shared-schemas-pydantic-and-zod.md).

---

**Navigation:** [← README](./README.md) · [Index](./INDEX.md) · [Roadmap](./ROADMAP.md) · [Contributing](./CONTRIBUTING.md)
