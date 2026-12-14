# Shared Interfaces in Python and TypeScript (The 13 Ports)

> Single source of truth for the 13 application ports (`LLMClient`, `Embedder`, `VectorStore`, `Retriever`, `Reranker`, `Predictor`, `FeatureExtractor`, `Tool`, `AgentRunner`, `Cache`, `Queue`, `Tracer`, `DocumentStore`) in Python (`Protocol`) and TypeScript (`interface`).

| Metadata | Value |
| :--- | :--- |
| **Category** | Foundations / Ports & Contracts |
| **Level** | Intermediate |
| **Tools Involved** | Python 3.14 (`typing.Protocol`, `dataclasses`) + TypeScript 7 (`interface`, `strict`) |
| **Prerequisites** | [`03-reference-architecture-ports-and-adapters.md`](./03-reference-architecture-ports-and-adapters.md) |
| **Time to Implement** | 25–35 minutes |
| **Status** | Complete (verified with `ruff`, `mypy --strict`, and `tsc --noEmit --strict`) |

---

## Table of Contents
1. [When to Use (and When NOT to Use)](#1-when-to-use-and-when-not-to-use)
2. [Component-Choice & Role Table](#2-component-choice--role-table)
3. [Architecture & Data Flow](#3-architecture--data-flow)
4. [Interfaces Used (The 13 Ports)](#4-interfaces-used-the-13-ports)
5. [Python Implementation (`ports.py`)](#5-python-implementation-portspy)
6. [TypeScript Implementation (`ports.ts`)](#6-typescript-implementation-portsts)
7. [Python vs TypeScript Differences & Language Bridging](#7-python-vs-typescript-differences--language-bridging)
8. [Failure Modes, Retries & Guardrails](#8-failure-modes-retries--guardrails)
9. [Test Plan & Contract Verification](#9-test-plan--contract-verification)
10. [Observability, Caching & Cost Control](#10-observability-caching--cost-control)
11. [Interview Questions](#11-interview-questions)
12. [Further Reading](#12-further-reading)

---

## 1. When to Use (and When NOT to Use)
- **Use When:** Building any production AI backend (FastAPI, Express, NestJS, Next.js) where LLM providers, vector databases, ML models, caches, queues, or agent frameworks must be swappable and testable offline without paid API keys.
- **Avoid / Simplify When:** Writing a one-off exploratory notebook or throwaway prototype where you never swap adapters or run CI contract tests.

---

## 2. Component-Choice & Role Table

| Component / Mechanism | Role in This Pattern | Why This Choice (Not an Alternative) | Swappable Port |
| :--- | :--- | :--- | :--- |
| **`typing.Protocol` (`@runtime_checkable`)** | Structural subtyping in Python | Adapters do not need to inherit from a base class; works cleanly with `ml_toolkit`, LangChain, and LlamaIndex wrappers | All 13 Python ports |
| **`@dataclass(frozen=True, slots=True)`** | Immutable DTOs across ports | Zero third-party dependency inside `ports.py`; validated at HTTP edges by Pydantic v2 | Shared DTOs |
| **TypeScript `interface` + `readonly`** | Structural contracts in TS | Zero runtime overhead, strict compile-time checking under `tsc --strict` | All 13 TS ports |
| **Pydantic v2 / Zod (at API edge)** | Runtime boundary validation | Keeps `ports.py` / `ports.ts` framework-agnostic while enforcing strict schemas at HTTP/queue ingress | Boundary schemas |

---

## 3. Architecture & Data Flow

```mermaid
flowchart LR
    HTTP[FastAPI / Express / Next.js] --> Service[Application Service]
    Service --> LLM[LLMClient]
    Service --> RAG[Embedder / VectorStore / Retriever / Reranker / DocumentStore]
    Service --> ML[FeatureExtractor / Predictor]
    Service --> Agent[Tool / AgentRunner]
    Service --> Infra[Cache / Queue / Tracer]
    LLM --> Adapters[Concrete or Fake Adapters]
    RAG --> Adapters
    ML --> Adapters
    Agent --> Adapters
    Infra --> Adapters
```

---

## 4. Interfaces Used (The 13 Ports)
> **Canonical Definition:** All 13 ports are defined **once** in this note and imported by reference in every pattern (`01`–`04`) and blueprint (`05`). Never redefine these interfaces inside downstream notes.

| # | Port | Responsibility | Primary Adapter Families |
| :--- | :--- | :--- | :--- |
| 1 | `LLMClient` | Sync `generate` + token `stream` | OpenAI/Anthropic SDK, LangChain `BaseChatModel`, `FakeLLMClient` |
| 2 | `Embedder` | Batch text-to-vector + `dimensions` | OpenAI/Cohere embeddings, HuggingFace, `FakeEmbedder` |
| 3 | `VectorStore` | `upsert`, `query` (with `tenant_id` & `filters`), `delete` | pgvector, Qdrant, Pinecone, `InMemoryVectorStore` |
| 4 | `Retriever` | High-level query-to-`ScoredDocument[]` | LlamaIndex `VectorIndexRetriever`, hybrid BM25+vector, `FakeRetriever` |
| 5 | `Reranker` | Cross-encoder / LLM re-scoring of retrieved docs | Cohere Rerank, BGE reranker, `FakeReranker` |
| 6 | `Predictor` | Classical ML `predict` & `predict_batch` + `model_version` | `scikit-learn` (`SklearnPredictor`), ONNX Runtime, Python ML HTTP/gRPC client |
| 7 | `FeatureExtractor` | Raw payload to typed feature dict | Deterministic transforms, SQL/Redis feature lookup, LLM extractor |
| 8 | `Tool` | Typed `ToolSpec` + `execute(args)` -> `ToolResult` | Parameterized DB/API tools, MCP tools |
| 9 | `AgentRunner` | Stateful `run` + event `stream` with `thread_id` & `tenant_id` | LangGraph `CompiledStateGraph`, custom tool loop |
| 10 | `Cache` | `get`, `set` (with `ttl_seconds`), `delete` | Redis, `InMemoryCache` |
| 11 | `Queue` | `enqueue` (with `idempotency_key` & `traceparent`), `dequeue`, `ack` | BullMQ (TS), `arq`/Celery (Python), `InMemoryQueue` |
| 12 | `Tracer` | `start_span` returning `SpanHandle` (`set_attribute`, `record_exception`, `end`) | OpenTelemetry (`gen_ai.*`), `InMemoryTracer` |
| 13 | `DocumentStore` | Raw document `put`, `get`, `delete` scoped by `tenant_id` | Postgres/S3, `InMemoryDocumentStore` |

---

## 5. Python Implementation (`ports.py`)
> **Wiring only:** Pure stdlib (`typing.Protocol`, `dataclasses`, `collections.abc`) so `ports.py` has zero framework coupling.

```python
"""Shared application ports (interfaces) and DTOs for AI-in-Applications.

Defined once here (and mirrored in ts/ports.ts). All service layers depend on
these Protocols rather than concrete SDKs (FastAPI, LangChain, scikit-learn, Redis).
"""

from __future__ import annotations

from collections.abc import AsyncIterator, Sequence
from dataclasses import dataclass, field
from typing import Any, Literal, Protocol, Self, runtime_checkable

Role = Literal["system", "user", "assistant", "tool"]
Scalar = str | int | float | bool
AgentEventType = Literal[
    "token", "tool_start", "tool_end", "state_update", "final", "error"
]


@dataclass(frozen=True, slots=True)
class Message:
    role: Role
    content: str
    name: str | None = None
    tool_call_id: str | None = None


@dataclass(frozen=True, slots=True)
class ToolSpec:
    name: str
    description: str
    parameters_schema: dict[str, Any]


@dataclass(frozen=True, slots=True)
class ToolCall:
    id: str
    name: str
    arguments: dict[str, Any]


@dataclass(frozen=True, slots=True)
class ToolResult:
    tool_name: str
    output: Any
    error: str | None = None
    is_error: bool = False


@dataclass(frozen=True, slots=True)
class Usage:
    input_tokens: int
    output_tokens: int


@dataclass(frozen=True, slots=True)
class LLMRequest:
    messages: Sequence[Message]
    model: str | None = None
    temperature: float = 0.0
    max_tokens: int | None = None
    tools: Sequence[ToolSpec] = field(default_factory=tuple)
    response_schema: dict[str, Any] | None = None
    metadata: dict[str, str] = field(default_factory=dict)


@dataclass(frozen=True, slots=True)
class LLMResponse:
    content: str
    model: str
    usage: Usage
    tool_calls: Sequence[ToolCall] = field(default_factory=tuple)
    finish_reason: str = "stop"


@dataclass(frozen=True, slots=True)
class StreamChunk:
    delta: str
    finish_reason: str | None = None
    usage: Usage | None = None


@dataclass(frozen=True, slots=True)
class Document:
    id: str
    content: str
    metadata: dict[str, Any] = field(default_factory=dict)
    tenant_id: str | None = None


@dataclass(frozen=True, slots=True)
class ScoredDocument:
    document: Document
    score: float


@dataclass(frozen=True, slots=True)
class VectorRecord:
    id: str
    vector: Sequence[float]
    content: str
    metadata: dict[str, Any] = field(default_factory=dict)
    tenant_id: str | None = None


@dataclass(frozen=True, slots=True)
class PredictionInput:
    features: dict[str, Scalar]
    model_version: str | None = None
    tenant_id: str | None = None


@dataclass(frozen=True, slots=True)
class PredictionOutput:
    label: str | int
    probability: float
    model_version: str
    probabilities: dict[str, float] = field(default_factory=dict)
    explanations: dict[str, float] = field(default_factory=dict)


@dataclass(frozen=True, slots=True)
class AgentRequest:
    input: str
    thread_id: str
    tenant_id: str
    metadata: dict[str, Any] = field(default_factory=dict)


@dataclass(frozen=True, slots=True)
class AgentEvent:
    type: AgentEventType
    payload: dict[str, Any]


@dataclass(frozen=True, slots=True)
class AgentResponse:
    output: str
    thread_id: str
    steps: int
    trace_id: str | None = None


@dataclass(frozen=True, slots=True)
class Job:
    id: str
    name: str
    payload: dict[str, Any]
    traceparent: str | None = None
    idempotency_key: str | None = None
    attempt: int = 1


@runtime_checkable
class SpanHandle(Protocol):
    trace_id: str
    span_id: str

    def set_attribute(self, key: str, value: Scalar) -> None: ...
    def record_exception(self, exc: BaseException) -> None: ...
    def end(self) -> None: ...
    def __enter__(self) -> Self: ...
    def __exit__(
        self,
        exc_type: type[BaseException] | None,
        exc: BaseException | None,
        tb: object,
    ) -> None: ...


# ---------------------------------------------------------------------------
# The 13 Shared Ports
# ---------------------------------------------------------------------------


@runtime_checkable
class LLMClient(Protocol):
    async def generate(self, request: LLMRequest) -> LLMResponse: ...
    def stream(self, request: LLMRequest) -> AsyncIterator[StreamChunk]: ...


@runtime_checkable
class Embedder(Protocol):
    @property
    def dimensions(self) -> int: ...
    async def embed(self, texts: Sequence[str]) -> list[list[float]]: ...


@runtime_checkable
class VectorStore(Protocol):
    async def upsert(self, records: Sequence[VectorRecord]) -> None: ...
    async def query(
        self,
        vector: Sequence[float],
        top_k: int = 5,
        filters: dict[str, Any] | None = None,
        tenant_id: str | None = None,
    ) -> list[ScoredDocument]: ...
    async def delete(
        self, ids: Sequence[str], tenant_id: str | None = None
    ) -> int: ...


@runtime_checkable
class Retriever(Protocol):
    async def retrieve(
        self,
        query: str,
        top_k: int = 5,
        tenant_id: str | None = None,
        filters: dict[str, Any] | None = None,
    ) -> list[ScoredDocument]: ...


@runtime_checkable
class Reranker(Protocol):
    async def rerank(
        self,
        query: str,
        documents: Sequence[ScoredDocument],
        top_k: int = 5,
    ) -> list[ScoredDocument]: ...


@runtime_checkable
class Predictor(Protocol):
    @property
    def model_version(self) -> str: ...
    async def predict(self, item: PredictionInput) -> PredictionOutput: ...
    async def predict_batch(
        self, items: Sequence[PredictionInput]
    ) -> list[PredictionOutput]: ...


@runtime_checkable
class FeatureExtractor(Protocol):
    async def extract(self, raw: dict[str, Any]) -> dict[str, Scalar]: ...


@runtime_checkable
class Tool(Protocol):
    @property
    def spec(self) -> ToolSpec: ...
    async def execute(self, args: dict[str, Any]) -> ToolResult: ...


@runtime_checkable
class AgentRunner(Protocol):
    async def run(self, request: AgentRequest) -> AgentResponse: ...
    def stream(self, request: AgentRequest) -> AsyncIterator[AgentEvent]: ...


@runtime_checkable
class Cache(Protocol):
    async def get(self, key: str) -> str | None: ...
    async def set(
        self, key: str, value: str, ttl_seconds: int | None = None
    ) -> None: ...
    async def delete(self, key: str) -> bool: ...


@runtime_checkable
class Queue(Protocol):
    async def enqueue(
        self,
        name: str,
        payload: dict[str, Any],
        *,
        idempotency_key: str | None = None,
        traceparent: str | None = None,
    ) -> str: ...
    async def dequeue(self, name: str) -> Job | None: ...
    async def ack(self, job_id: str) -> None: ...


@runtime_checkable
class Tracer(Protocol):
    def start_span(
        self, name: str, attributes: dict[str, Scalar] | None = None
    ) -> SpanHandle: ...


@runtime_checkable
class DocumentStore(Protocol):
    async def put(self, docs: Sequence[Document]) -> None: ...
    async def get(
        self, doc_id: str, tenant_id: str | None = None
    ) -> Document | None: ...
    async def delete(
        self, doc_id: str, tenant_id: str | None = None
    ) -> bool: ...
```

**Observed Output (scratch-verified):**
```text
All checks passed!
Success: no issues found in 1 source file
```
*(Run via `ruff check ports.py` and `mypy --strict ports.py` in `E:\Learning\AIA-scratch\py\`.)*

---

## 6. TypeScript Implementation (`ports.ts`)
> **Wiring only:** Strict TypeScript `interface` definitions with `camelCase` DTO fields and `AsyncIterable` streams.

```typescript
/**
 * Shared application ports (interfaces) and DTOs for AI-in-Applications.
 *
 * Defined once here (and mirrored in py/ports.py). All service layers depend on
 * these interfaces rather than concrete SDKs (Express, NestJS, LangChain, Redis).
 */

export type Role = "system" | "user" | "assistant" | "tool";
export type Scalar = string | number | boolean;
export type AgentEventType =
  | "token"
  | "tool_start"
  | "tool_end"
  | "state_update"
  | "final"
  | "error";

export interface Message {
  role: Role;
  content: string;
  name?: string;
  toolCallId?: string;
}

export interface ToolSpec {
  name: string;
  description: string;
  parametersSchema: Record<string, unknown>;
}

export interface ToolCall {
  id: string;
  name: string;
  arguments: Record<string, unknown>;
}

export interface ToolResult {
  toolName: string;
  output: unknown;
  error?: string;
  isError: boolean;
}

export interface Usage {
  inputTokens: number;
  outputTokens: number;
}

export interface LLMRequest {
  messages: readonly Message[];
  model?: string;
  temperature?: number;
  maxTokens?: number;
  tools?: readonly ToolSpec[];
  responseSchema?: Record<string, unknown>;
  metadata?: Record<string, string>;
}

export interface LLMResponse {
  content: string;
  model: string;
  usage: Usage;
  toolCalls: readonly ToolCall[];
  finishReason: string;
}

export interface StreamChunk {
  delta: string;
  finishReason?: string;
  usage?: Usage;
}

export interface Document {
  id: string;
  content: string;
  metadata: Record<string, unknown>;
  tenantId?: string;
}

export interface ScoredDocument {
  document: Document;
  score: number;
}

export interface VectorRecord {
  id: string;
  vector: readonly number[];
  content: string;
  metadata: Record<string, unknown>;
  tenantId?: string;
}

export interface PredictionInput {
  features: Record<string, Scalar>;
  modelVersion?: string;
  tenantId?: string;
}

export interface PredictionOutput {
  label: string | number;
  probability: number;
  modelVersion: string;
  probabilities?: Record<string, number>;
  explanations?: Record<string, number>;
}

export interface AgentRequest {
  input: string;
  threadId: string;
  tenantId: string;
  metadata?: Record<string, unknown>;
}

export interface AgentEvent {
  type: AgentEventType;
  payload: Record<string, unknown>;
}

export interface AgentResponse {
  output: string;
  threadId: string;
  steps: number;
  traceId?: string;
}

export interface Job {
  id: string;
  name: string;
  payload: Record<string, unknown>;
  traceparent?: string;
  idempotencyKey?: string;
  attempt: number;
}

export interface SpanHandle {
  readonly traceId: string;
  readonly spanId: string;
  setAttribute(key: string, value: Scalar): void;
  recordException(err: unknown): void;
  end(): void;
}

// ---------------------------------------------------------------------------
// The 13 Shared Ports
// ---------------------------------------------------------------------------

export interface LLMClient {
  generate(request: LLMRequest): Promise<LLMResponse>;
  stream(request: LLMRequest): AsyncIterable<StreamChunk>;
}

export interface Embedder {
  readonly dimensions: number;
  embed(texts: readonly string[]): Promise<number[][]>;
}

export interface VectorStore {
  upsert(records: readonly VectorRecord[]): Promise<void>;
  query(
    vector: readonly number[],
    topK?: number,
    filters?: Record<string, unknown>,
    tenantId?: string,
  ): Promise<ScoredDocument[]>;
  delete(ids: readonly string[], tenantId?: string): Promise<number>;
}

export interface Retriever {
  retrieve(
    query: string,
    topK?: number,
    tenantId?: string,
    filters?: Record<string, unknown>,
  ): Promise<ScoredDocument[]>;
}

export interface Reranker {
  rerank(
    query: string,
    documents: readonly ScoredDocument[],
    topK?: number,
  ): Promise<ScoredDocument[]>;
}

export interface Predictor {
  readonly modelVersion: string;
  predict(item: PredictionInput): Promise<PredictionOutput>;
  predictBatch(items: readonly PredictionInput[]): Promise<PredictionOutput[]>;
}

export interface FeatureExtractor {
  extract(raw: Record<string, unknown>): Promise<Record<string, Scalar>>;
}

export interface Tool {
  readonly spec: ToolSpec;
  execute(args: Record<string, unknown>): Promise<ToolResult>;
}

export interface AgentRunner {
  run(request: AgentRequest): Promise<AgentResponse>;
  stream(request: AgentRequest): AsyncIterable<AgentEvent>;
}

export interface Cache {
  get(key: string): Promise<string | null>;
  set(key: string, value: string, ttlSeconds?: number): Promise<void>;
  delete(key: string): Promise<boolean>;
}

export interface Queue {
  enqueue(
    name: string,
    payload: Record<string, unknown>,
    options?: { idempotencyKey?: string; traceparent?: string },
  ): Promise<string>;
  dequeue(name: string): Promise<Job | null>;
  ack(jobId: string): Promise<void>;
}

export interface Tracer {
  startSpan(name: string, attributes?: Record<string, Scalar>): SpanHandle;
}

export interface DocumentStore {
  put(docs: readonly Document[]): Promise<void>;
  get(docId: string, tenantId?: string): Promise<Document | null>;
  delete(docId: string, tenantId?: string): Promise<boolean>;
}
```

**Observed Output (scratch-verified):**
```text
(exit code 0, 0 errors)
```
*(Run via `npx tsc --noEmit --ignoreConfig --strict --target ES2023 --module NodeNext --moduleResolution NodeNext ports.ts` in `E:\Learning\AIA-scratch\ts\`.)*

---

## 7. Python vs TypeScript Differences & Language Bridging
- **Streaming Return Types:** In Python, `stream(...) -> AsyncIterator[...]` is declared as a synchronous `def` returning an async generator (`async def stream(...) -> AsyncIterator[...]`), whereas in TypeScript it is `stream(...): AsyncIterable<...>`.
- **Context-Managed Spans:** Python's `SpanHandle` supports `with tracer.start_span(...) as span:` (`__enter__`/`__exit__`), while TypeScript uses explicit `try { ... } finally { span.end(); }`.
- **Classical ML (`Predictor`):** Python hosts `scikit-learn` / LightGBM / PyTorch adapters directly. TypeScript backends implement `Predictor` either as an HTTP/gRPC client to a Python ML service or via `onnxruntime-node` for exported ONNX models.
- **Boundary Wire Format:** Keep `snake_case` JSON on Python-to-TS HTTP/queue boundaries (or generate TS types from FastAPI's OpenAPI spec via `openapi-typescript`).

---

## 8. Failure Modes, Retries & Guardrails

| Failure Mode | Impact | Mitigation / Guardrail |
| :--- | :--- | :--- |
| **Adapter leaks SDK types** | Service layer becomes coupled to OpenAI/LangChain/Redis | Return only `ports.py` / `ports.ts` DTOs from every adapter |
| **Missing `tenant_id` filter** | Cross-tenant RAG or document leak | Require `tenant_id` in `VectorStore.query`, `Retriever.retrieve`, and `DocumentStore.get` |
| **Unbounded `predict_batch` or `embed`** | Memory spike or provider 413/429 | Chunk batches in the adapter and enforce max batch size at the HTTP edge |
| **Clock / `traceparent` drift** | Broken distributed traces across queues | Always propagate `Job.traceparent` through `Queue.enqueue` |

---

## 9. Test Plan & Contract Verification
- **Static Type Verification:** `mypy --strict ports.py` and `ruff check ports.py` (Python); `tsc --noEmit --strict ports.ts` (TypeScript).
- **Runtime Structural Checks:** Python `@runtime_checkable` `isinstance(adapter, Port)` assertions plus shared contract tests in [`05-fake-adapters-and-contract-tests.md`](./05-fake-adapters-and-contract-tests.md).

---

## 10. Observability, Caching & Cost Control
- **`Tracer` Port:** Maps directly to OpenTelemetry `gen_ai.*` attributes (`gen_ai.operation.name`, `gen_ai.request.model`, `gen_ai.usage.input_tokens`, `gen_ai.usage.output_tokens`).
- **`Cache` Port:** Enables tenant-prefixed Redis caching for deterministic `Embedder`, `Retriever`, and `Predictor` calls without changing service code.
- **`Queue` Port:** Offloads slow ingestion (`DocumentStore` + `Embedder` + `VectorStore`) and long-running `AgentRunner` jobs while preserving `idempotency_key` and `traceparent`.

---

## 11. Interview Questions

<details>
<summary>1. [Intermediate] Why use Python `Protocol` instead of `abc.ABC` for the 13 ports?</summary>

- **Concise Answer:** `Protocol` provides structural subtyping (duck typing with static type checking), so adapters for third-party classes or lightweight fakes do not need to inherit from a shared base class.
- **Go Deeper:** Adding `@runtime_checkable` lets contract tests assert `isinstance(adapter, Predictor)` at runtime, while `mypy --strict` verifies full method signatures statically.
- **Common Trap:** Using `Protocol` without `mypy --strict` in CI—`@runtime_checkable` only checks method existence at runtime, not parameter or return types.
</details>

<details>
<summary>2. [Advanced] Why does `LLMClient.stream` in Python use `def stream(...) -> AsyncIterator[StreamChunk]` instead of `async def`?</summary>

- **Concise Answer:** An `async def` function containing `yield` returns an `AsyncGenerator` directly when called, whereas an `async def` returning a coroutine that yields an `AsyncIterator` would require an extra `await` before `async for`.
- **Go Deeper:** In `ports.py`, declaring `def stream(...) -> AsyncIterator[StreamChunk]` matches both `async def` async-generator implementations (`async for chunk in client.stream(req)`) and helper wrappers returning an `AsyncIterator`.
- **Common Trap:** Typing `async def stream(...) -> AsyncIterator[StreamChunk]` in a `Protocol`, which tells `mypy` the caller must `await client.stream(req)` before iterating.
</details>

---

## 12. Further Reading
- [`../../machine-learning/README.md`](../../machine-learning/README.md) — Classical ML pipelines & `ml_toolkit`
- [`../../langchain/README.md`](../../langchain/README.md) — LangChain LCEL, tools & structured output
- [`../../langgraph/README.md`](../../langgraph/README.md) — LangGraph stateful `StateGraph` agents
- [`../../llamaindex/README.md`](../../llamaindex/README.md) — LlamaIndex ingestion, indexing & retrieval
- [OpenTelemetry Semantic Conventions for GenAI](https://opentelemetry.io/docs/specs/semconv/gen-ai/)

---

**Navigation:** [Prev: Reference Architecture (Ports & Adapters)](./03-reference-architecture-ports-and-adapters.md) | [Module Index](./README.md) | [Next: Fake Adapters and Contract Tests](./05-fake-adapters-and-contract-tests.md)
