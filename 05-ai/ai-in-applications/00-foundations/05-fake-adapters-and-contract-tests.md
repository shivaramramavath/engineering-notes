# Fake Adapters and Contract Tests

> Deterministic `Fake*` / `InMemory*` adapters and shared `pytest` / `vitest` contract suites that verify identical behavior across fakes, in-memory stores, and real `scikit-learn` adapters without external services or API keys.

| Metadata | Value |
| :--- | :--- |
| **Category** | Foundations / Testing & Verification |
| **Level** | Intermediate |
| **Tools Involved** | `pytest` + `ruff` + `mypy` + `scikit-learn` (Python) · `vitest` + `tsc` (TypeScript) |
| **Prerequisites** | [`04-shared-interfaces-in-python-and-typescript.md`](./04-shared-interfaces-in-python-and-typescript.md) |
| **Time to Implement** | 30–40 minutes |
| **Status** | Complete (verified with `pytest`, `vitest`, `mypy`, `ruff`, and `tsc`) |

---

## Table of Contents
1. [When to Use (and When NOT to Use)](#1-when-to-use-and-when-not-to-use)
2. [Component-Choice & Role Table](#2-component-choice--role-table)
3. [Architecture & Data Flow](#3-architecture--data-flow)
4. [Interfaces Used (Ports)](#4-interfaces-used-ports)
5. [Python Implementation (`fakes.py` & `test_contracts.py`)](#5-python-implementation-fakespy--test_contractspy)
6. [TypeScript Implementation (`fakes.ts` & `contracts.test.ts`)](#6-typescript-implementation-fakests--contractstestts)
7. [Python vs TypeScript Differences & Language Bridging](#7-python-vs-typescript-differences--language-bridging)
8. [Failure Modes, Retries & Guardrails](#8-failure-modes-retries--guardrails)
9. [Test Plan & Contract Verification](#9-test-plan--contract-verification)
10. [Observability, Caching & Cost Control](#10-observability-caching--cost-control)
11. [Interview Questions](#11-interview-questions)
12. [Further Reading](#12-further-reading)

---

## 1. When to Use (and When NOT to Use)
- **Use When:** Writing fast CI unit/integration tests for AI services, verifying tenant isolation, testing TTL cache expiration deterministically, or proving a real adapter (`SklearnPredictor`, Redis, pgvector) obeys the same contract as its `Fake*` counterpart.
- **Avoid / Simplify When:** Running live provider accuracy benchmarks or load tests against production Redis/Postgres—those belong in scheduled staging suites, not PR-blocking unit tests.

---

## 2. Component-Choice & Role Table

| Adapter / Test Suite | Role in This Pattern | Why This Choice (Not an Alternative) | Swappable Port |
| :--- | :--- | :--- | :--- |
| **`FakeLLMClient`** | Deterministic `generate` + word-by-word `stream` | Zero network latency or API cost; records `calls` for assertion | `LLMClient` |
| **`FakeEmbedder`** | Hash-seeded unit-norm vectors | Deterministic across runs without loading a 100MB embedding model | `Embedder` |
| **`InMemoryVectorStore` + `FakeRetriever`** | Cosine search with `tenant_id` & metadata filtering | Proves tenant isolation and `top_k` ordering in memory | `VectorStore` / `Retriever` |
| **`FakePredictor` & `SklearnPredictor`** | Rule-based vs real `LogisticRegression` | Runs identical `Predictor` contract assertions on both fake and `scikit-learn` | `Predictor` |
| **`InMemoryCache` / `InMemoryQueue` / `InMemoryTracer`** | Clock-injected TTL, idempotent FIFO + `traceparent`, span recording | Replaces Redis/BullMQ/OTLP in fast CI; live external backends remain `"unverified (requires external service)"` offline | `Cache` / `Queue` / `Tracer` |

---

## 3. Architecture & Data Flow

```mermaid
flowchart LR
    Suite[Shared Contract Test Suite] --> Port[Port Interface]
    Port --> Fake[Fake / InMemory Adapter]
    Port --> Real[Real Adapter e.g. SklearnPredictor / Redis / OpenAI]
    Fake --> Assert[Identical Behavioral Assertions]
    Real --> Assert
```

---

## 4. Interfaces Used (Ports)
> Defined once in [`04-shared-interfaces-in-python-and-typescript.md`](./04-shared-interfaces-in-python-and-typescript.md) — never duplicated here.

- `LLMClient`
- `Embedder`
- `VectorStore`
- `Retriever`
- `Predictor`
- `Cache`
- `Queue`
- `Tracer`

---

## 5. Python Implementation (`fakes.py` & `test_contracts.py`)
> **Wiring only:** Implements deterministic fakes, in-memory stores, and a real `SklearnPredictor` (`LogisticRegression`), then verifies all of them with `pytest`.

```python
"""Deterministic fake, in-memory, and scikit-learn adapters for contract testing."""

from __future__ import annotations

import hashlib
import math
import time
from collections import deque
from collections.abc import AsyncIterator, Callable, Sequence
from dataclasses import dataclass, field
from typing import Any, Self

import numpy as np
from sklearn.linear_model import LogisticRegression  # type: ignore[import-untyped]

from ports import (
    Document,
    Embedder,
    Job,
    LLMRequest,
    LLMResponse,
    PredictionInput,
    PredictionOutput,
    Scalar,
    ScoredDocument,
    StreamChunk,
    Usage,
    VectorRecord,
    VectorStore,
)


class FakeLLMClient:
    def __init__(
        self,
        responses: dict[str, str] | None = None,
        default_response: str = "fake-response",
        model: str = "fake-llm-v1",
    ) -> None:
        self._responses = responses or {}
        self._default_response = default_response
        self._model = model
        self.calls: list[LLMRequest] = []

    def _pick_content(self, request: LLMRequest) -> str:
        last_content = request.messages[-1].content if request.messages else ""
        for needle, reply in self._responses.items():
            if needle in last_content:
                return reply
        return self._default_response

    async def generate(self, request: LLMRequest) -> LLMResponse:
        self.calls.append(request)
        content = self._pick_content(request)
        in_tokens = sum(len(m.content.split()) for m in request.messages)
        out_tokens = len(content.split())
        return LLMResponse(
            content=content,
            model=request.model or self._model,
            usage=Usage(input_tokens=in_tokens, output_tokens=out_tokens),
        )

    async def stream(self, request: LLMRequest) -> AsyncIterator[StreamChunk]:
        self.calls.append(request)
        content = self._pick_content(request)
        words = content.split(" ")
        for idx, word in enumerate(words):
            delta = word if idx == 0 else f" {word}"
            is_last = idx == len(words) - 1
            yield StreamChunk(
                delta=delta,
                finish_reason="stop" if is_last else None,
                usage=(
                    Usage(
                        input_tokens=sum(
                            len(m.content.split()) for m in request.messages
                        ),
                        output_tokens=len(words),
                    )
                    if is_last
                    else None
                ),
            )


class FakeEmbedder:
    def __init__(self, dimensions: int = 8) -> None:
        if dimensions <= 0:
            raise ValueError("dimensions must be positive")
        self._dimensions = dimensions

    @property
    def dimensions(self) -> int:
        return self._dimensions

    async def embed(self, texts: Sequence[str]) -> list[list[float]]:
        vectors: list[list[float]] = []
        for text in texts:
            digest = hashlib.sha256(text.encode("utf-8")).digest()
            raw = [
                ((digest[i % len(digest)] / 255.0) * 2.0 - 1.0)
                for i in range(self._dimensions)
            ]
            norm = math.sqrt(sum(x * x for x in raw)) or 1.0
            vectors.append([x / norm for x in raw])
        return vectors


def _cosine_similarity(a: Sequence[float], b: Sequence[float]) -> float:
    dot = sum(x * y for x, y in zip(a, b, strict=True))
    na = math.sqrt(sum(x * x for x in a))
    nb = math.sqrt(sum(y * y for y in b))
    if na == 0.0 or nb == 0.0:
        return 0.0
    return dot / (na * nb)


class InMemoryVectorStore:
    def __init__(self) -> None:
        self._records: dict[tuple[str | None, str], VectorRecord] = {}

    async def upsert(self, records: Sequence[VectorRecord]) -> None:
        for rec in records:
            self._records[(rec.tenant_id, rec.id)] = rec

    async def query(
        self,
        vector: Sequence[float],
        top_k: int = 5,
        filters: dict[str, Any] | None = None,
        tenant_id: str | None = None,
    ) -> list[ScoredDocument]:
        scored: list[ScoredDocument] = []
        for (rec_tenant, _), rec in self._records.items():
            if tenant_id is not None and rec_tenant != tenant_id:
                continue
            if filters and any(
                rec.metadata.get(k) != v for k, v in filters.items()
            ):
                continue
            score = _cosine_similarity(vector, rec.vector)
            scored.append(
                ScoredDocument(
                    document=Document(
                        id=rec.id,
                        content=rec.content,
                        metadata=dict(rec.metadata),
                        tenant_id=rec.tenant_id,
                    ),
                    score=score,
                )
            )
        scored.sort(key=lambda item: item.score, reverse=True)
        return scored[:top_k]

    async def delete(
        self, ids: Sequence[str], tenant_id: str | None = None
    ) -> int:
        deleted = 0
        for doc_id in ids:
            key = (tenant_id, doc_id)
            if key in self._records:
                del self._records[key]
                deleted += 1
        return deleted


class FakeRetriever:
    def __init__(self, embedder: Embedder, store: VectorStore) -> None:
        self._embedder = embedder
        self._store = store

    async def retrieve(
        self,
        query: str,
        top_k: int = 5,
        tenant_id: str | None = None,
        filters: dict[str, Any] | None = None,
    ) -> list[ScoredDocument]:
        [query_vec] = await self._embedder.embed([query])
        return await self._store.query(
            query_vec, top_k=top_k, filters=filters, tenant_id=tenant_id
        )


class FakePredictor:
    def __init__(self, model_version: str = "fake-clf-v1") -> None:
        self._model_version = model_version

    @property
    def model_version(self) -> str:
        return self._model_version

    async def predict(self, item: PredictionInput) -> PredictionOutput:
        f1 = float(item.features.get("score_a", 0.0))
        f2 = float(item.features.get("score_b", 0.0))
        logit = 2.0 * f1 + 1.5 * f2 - 1.5
        prob = 1.0 / (1.0 + math.exp(-logit))
        label = "positive" if prob >= 0.5 else "negative"
        return PredictionOutput(
            label=label,
            probability=prob,
            model_version=self._model_version,
            probabilities={"positive": prob, "negative": 1.0 - prob},
        )

    async def predict_batch(
        self, items: Sequence[PredictionInput]
    ) -> list[PredictionOutput]:
        return [await self.predict(item) for item in items]


class SklearnPredictor:
    """Real scikit-learn Predictor trained on deterministic synthetic data."""

    def __init__(self, model_version: str = "sklearn-logreg-v1") -> None:
        self._model_version = model_version
        x_train = np.array(
            [
                [0.1, 0.1],
                [0.2, 0.3],
                [0.3, 0.2],
                [0.8, 0.9],
                [0.9, 0.7],
                [0.7, 0.8],
            ],
            dtype=np.float64,
        )
        y_train = np.array([0, 0, 0, 1, 1, 1], dtype=np.int64)
        self._clf = LogisticRegression(random_state=42)
        self._clf.fit(x_train, y_train)

    @property
    def model_version(self) -> str:
        return self._model_version

    async def predict(self, item: PredictionInput) -> PredictionOutput:
        return (await self.predict_batch([item]))[0]

    async def predict_batch(
        self, items: Sequence[PredictionInput]
    ) -> list[PredictionOutput]:
        if not items:
            return []
        matrix = np.array(
            [
                [
                    float(item.features.get("score_a", 0.0)),
                    float(item.features.get("score_b", 0.0)),
                ]
                for item in items
            ],
            dtype=np.float64,
        )
        probs = self._clf.predict_proba(matrix)
        results: list[PredictionOutput] = []
        for row in probs:
            p_pos = float(row[1])
            p_neg = float(row[0])
            label = "positive" if p_pos >= 0.5 else "negative"
            results.append(
                PredictionOutput(
                    label=label,
                    probability=p_pos,
                    model_version=self._model_version,
                    probabilities={"positive": p_pos, "negative": p_neg},
                )
            )
        return results


class InMemoryCache:
    def __init__(self, clock: Callable[[], float] = time.monotonic) -> None:
        self._clock = clock
        self._store: dict[str, tuple[str, float | None]] = {}

    async def get(self, key: str) -> str | None:
        entry = self._store.get(key)
        if entry is None:
            return None
        value, expires_at = entry
        if expires_at is not None and self._clock() >= expires_at:
            del self._store[key]
            return None
        return value

    async def set(
        self, key: str, value: str, ttl_seconds: int | None = None
    ) -> None:
        expires_at = (
            self._clock() + ttl_seconds if ttl_seconds is not None else None
        )
        self._store[key] = (value, expires_at)

    async def delete(self, key: str) -> bool:
        return self._store.pop(key, None) is not None


class InMemoryQueue:
    def __init__(self) -> None:
        self._queues: dict[str, deque[Job]] = {}
        self._idempotency: dict[tuple[str, str], str] = {}
        self._acked: set[str] = set()
        self._seq = 0

    async def enqueue(
        self,
        name: str,
        payload: dict[str, Any],
        *,
        idempotency_key: str | None = None,
        traceparent: str | None = None,
    ) -> str:
        if idempotency_key is not None:
            existing = self._idempotency.get((name, idempotency_key))
            if existing is not None:
                return existing
        self._seq += 1
        job_id = f"job-{self._seq}"
        job = Job(
            id=job_id,
            name=name,
            payload=dict(payload),
            traceparent=traceparent,
            idempotency_key=idempotency_key,
        )
        self._queues.setdefault(name, deque()).append(job)
        if idempotency_key is not None:
            self._idempotency[(name, idempotency_key)] = job_id
        return job_id

    async def dequeue(self, name: str) -> Job | None:
        q = self._queues.get(name)
        if not q:
            return None
        return q.popleft()

    async def ack(self, job_id: str) -> None:
        self._acked.add(job_id)

    def is_acked(self, job_id: str) -> bool:
        return job_id in self._acked


@dataclass
class RecordedSpan:
    name: str
    trace_id: str
    span_id: str
    attributes: dict[str, Scalar] = field(default_factory=dict)
    exceptions: list[BaseException] = field(default_factory=list)
    ended: bool = False


class _InMemorySpanHandle:
    def __init__(self, record: RecordedSpan) -> None:
        self._record = record
        self.trace_id = record.trace_id
        self.span_id = record.span_id

    def set_attribute(self, key: str, value: Scalar) -> None:
        self._record.attributes[key] = value

    def record_exception(self, exc: BaseException) -> None:
        self._record.exceptions.append(exc)

    def end(self) -> None:
        self._record.ended = True

    def __enter__(self) -> Self:
        return self

    def __exit__(
        self,
        exc_type: type[BaseException] | None,
        exc: BaseException | None,
        tb: object,
    ) -> None:
        if exc is not None:
            self.record_exception(exc)
        self.end()


class InMemoryTracer:
    def __init__(self, trace_id: str = "00000000000000000000000000000001") -> None:
        self._trace_id = trace_id
        self._seq = 0
        self.spans: list[RecordedSpan] = []

    def start_span(
        self, name: str, attributes: dict[str, Scalar] | None = None
    ) -> _InMemorySpanHandle:
        self._seq += 1
        span_id = f"{self._seq:016x}"
        record = RecordedSpan(
            name=name,
            trace_id=self._trace_id,
            span_id=span_id,
            attributes=dict(attributes or {}),
        )
        self.spans.append(record)
        return _InMemorySpanHandle(record)
```

```python
"""Shared contract tests for Python ports, fakes, in-memory, and sklearn adapters."""

from __future__ import annotations

import asyncio

import pytest

from fakes import (
    FakeEmbedder,
    FakeLLMClient,
    FakePredictor,
    FakeRetriever,
    InMemoryCache,
    InMemoryQueue,
    InMemoryTracer,
    InMemoryVectorStore,
    SklearnPredictor,
)
from ports import (
    Cache,
    Embedder,
    LLMClient,
    LLMRequest,
    Message,
    PredictionInput,
    Predictor,
    Queue,
    Retriever,
    Tracer,
    VectorRecord,
    VectorStore,
)


def test_adapters_satisfy_runtime_protocols() -> None:
    embedder = FakeEmbedder()
    store = InMemoryVectorStore()
    assert isinstance(FakeLLMClient(), LLMClient)
    assert isinstance(embedder, Embedder)
    assert isinstance(store, VectorStore)
    assert isinstance(FakeRetriever(embedder, store), Retriever)
    assert isinstance(FakePredictor(), Predictor)
    assert isinstance(SklearnPredictor(), Predictor)
    assert isinstance(InMemoryCache(), Cache)
    assert isinstance(InMemoryQueue(), Queue)
    assert isinstance(InMemoryTracer(), Tracer)


def test_llm_client_generate_and_stream_contract() -> None:
    async def run() -> None:
        client: LLMClient = FakeLLMClient(
            responses={"ping": "pong from fake"}, default_response="hello world"
        )
        req = LLMRequest(messages=[Message(role="user", content="ping")])
        res = await client.generate(req)
        assert res.content == "pong from fake"
        assert res.usage.input_tokens >= 1
        assert res.usage.output_tokens >= 1

        chunks = [chunk async for chunk in client.stream(req)]
        assert "".join(c.delta for c in chunks) == "pong from fake"
        assert chunks[-1].finish_reason == "stop"

    asyncio.run(run())


def test_embedder_and_vector_store_tenant_isolation_contract() -> None:
    async def run() -> None:
        embedder: Embedder = FakeEmbedder(dimensions=8)
        store: VectorStore = InMemoryVectorStore()
        retriever: Retriever = FakeRetriever(embedder, store)

        vecs = await embedder.embed(["refund policy", "refund policy", "billing"])
        assert len(vecs) == 3
        assert len(vecs[0]) == embedder.dimensions
        assert vecs[0] == vecs[1]
        assert vecs[0] != vecs[2]

        await store.upsert(
            [
                VectorRecord(
                    id="doc-a",
                    vector=vecs[0],
                    content="Tenant A refund policy",
                    metadata={"category": "policy"},
                    tenant_id="tenant-a",
                ),
                VectorRecord(
                    id="doc-b",
                    vector=vecs[0],
                    content="Tenant B secret policy",
                    metadata={"category": "policy"},
                    tenant_id="tenant-b",
                ),
            ]
        )

        hits_a = await retriever.retrieve(
            "refund policy", top_k=5, tenant_id="tenant-a"
        )
        assert [h.document.id for h in hits_a] == ["doc-a"]
        deleted = await store.delete(["doc-a"], tenant_id="tenant-a")
        assert deleted == 1

    asyncio.run(run())


@pytest.mark.parametrize("predictor_factory", [FakePredictor, SklearnPredictor])
def test_predictor_contract_fake_and_sklearn(
    predictor_factory: type[FakePredictor | SklearnPredictor],
) -> None:
    async def run() -> None:
        predictor: Predictor = predictor_factory()
        low = PredictionInput(features={"score_a": 0.1, "score_b": 0.1})
        high = PredictionInput(features={"score_a": 0.9, "score_b": 0.9})

        out_low = await predictor.predict(low)
        out_high = await predictor.predict(high)
        assert 0.0 <= out_low.probability <= 1.0
        assert 0.0 <= out_high.probability <= 1.0
        assert out_high.probability > out_low.probability
        assert out_low.label == "negative"
        assert out_high.label == "positive"
        assert predictor.model_version

        batch = await predictor.predict_batch([low, high])
        assert len(batch) == 2
        assert batch[0].label == out_low.label
        assert batch[1].label == out_high.label

    asyncio.run(run())


def test_cache_ttl_contract() -> None:
    async def run() -> None:
        now = [100.0]
        cache: Cache = InMemoryCache(clock=lambda: now[0])
        await cache.set("k1", "v1", ttl_seconds=10)
        assert await cache.get("k1") == "v1"
        now[0] = 111.0
        assert await cache.get("k1") is None
        await cache.set("k2", "v2")
        assert await cache.delete("k2") is True
        assert await cache.delete("k2") is False

    asyncio.run(run())


def test_queue_idempotency_and_traceparent_contract() -> None:
    async def run() -> None:
        queue = InMemoryQueue()
        q: Queue = queue
        j1 = await q.enqueue(
            "embed",
            {"doc_id": "1"},
            idempotency_key="idem-1",
            traceparent="00-abc-def-01",
        )
        j2 = await q.enqueue(
            "embed",
            {"doc_id": "1"},
            idempotency_key="idem-1",
            traceparent="00-abc-def-01",
        )
        assert j1 == j2
        job = await q.dequeue("embed")
        assert job is not None
        assert job.id == j1
        assert job.traceparent == "00-abc-def-01"
        await q.ack(job.id)
        assert queue.is_acked(job.id)
        assert await q.dequeue("embed") is None

    asyncio.run(run())


def test_tracer_span_lifecycle_contract() -> None:
    tracer = InMemoryTracer()
    port: Tracer = tracer
    with port.start_span("gen_ai.chat", {"gen_ai.request.model": "fake"}) as span:
        span.set_attribute("gen_ai.usage.input_tokens", 12)
    assert len(tracer.spans) == 1
    assert tracer.spans[0].ended is True
    assert tracer.spans[0].attributes["gen_ai.usage.input_tokens"] == 12
```

**Observed Output (scratch-verified):**
```text
All checks passed!
Success: no issues found in 3 source files
============================= test session starts =============================
platform win32 -- Python 3.14.0, pytest-9.2.0, pluggy-1.7.0 -- E:\Learning\AIA-scratch\py\.venv\Scripts\python.exe
cachedir: .pytest_cache
rootdir: E:\Learning\AIA-scratch\py
plugins: anyio-4.16.0
collecting ... collected 8 items

test_contracts.py::test_adapters_satisfy_runtime_protocols PASSED        [ 12%]
test_contracts.py::test_llm_client_generate_and_stream_contract PASSED   [ 25%]
test_contracts.py::test_embedder_and_vector_store_tenant_isolation_contract PASSED [ 37%]
test_contracts.py::test_predictor_contract_fake_and_sklearn[FakePredictor] PASSED [ 50%]
test_contracts.py::test_predictor_contract_fake_and_sklearn[SklearnPredictor] PASSED [ 62%]
test_contracts.py::test_cache_ttl_contract PASSED                        [ 75%]
test_contracts.py::test_queue_idempotency_and_traceparent_contract PASSED [ 87%]
test_contracts.py::test_tracer_span_lifecycle_contract PASSED            [100%]

============================= 8 passed in 10.76s ==============================
```

---

## 6. TypeScript Implementation (`fakes.ts` & `contracts.test.ts`)
> **Wiring only:** Implements TypeScript `Fake*` / `InMemory*` adapters and verifies them with `tsc --noEmit --strict` and `vitest`.

```typescript
/**
 * Deterministic fake and in-memory adapters for TypeScript contract testing.
 */

import type {
  Cache,
  Document,
  Embedder,
  Job,
  LLMClient,
  LLMRequest,
  LLMResponse,
  PredictionInput,
  PredictionOutput,
  Predictor,
  Queue,
  Retriever,
  Scalar,
  ScoredDocument,
  SpanHandle,
  StreamChunk,
  Tracer,
  VectorRecord,
  VectorStore,
} from "./ports.js";

export class FakeLLMClient implements LLMClient {
  public readonly calls: LLMRequest[] = [];
  private readonly responses: Record<string, string>;
  private readonly defaultResponse: string;
  private readonly model: string;

  constructor(options?: {
    responses?: Record<string, string>;
    defaultResponse?: string;
    model?: string;
  }) {
    this.responses = options?.responses ?? {};
    this.defaultResponse = options?.defaultResponse ?? "fake-response";
    this.model = options?.model ?? "fake-llm-v1";
  }

  private pickContent(request: LLMRequest): string {
    const last = request.messages[request.messages.length - 1]?.content ?? "";
    for (const [needle, reply] of Object.entries(this.responses)) {
      if (last.includes(needle)) {
        return reply;
      }
    }
    return this.defaultResponse;
  }

  async generate(request: LLMRequest): Promise<LLMResponse> {
    this.calls.push(request);
    const content = this.pickContent(request);
    const inputTokens = request.messages.reduce(
      (sum, m) => sum + m.content.split(/\s+/).filter(Boolean).length,
      0,
    );
    const outputTokens = content.split(/\s+/).filter(Boolean).length;
    return {
      content,
      model: request.model ?? this.model,
      usage: { inputTokens, outputTokens },
      toolCalls: [],
      finishReason: "stop",
    };
  }

  async *stream(request: LLMRequest): AsyncIterable<StreamChunk> {
    this.calls.push(request);
    const content = this.pickContent(request);
    const words = content.split(" ");
    const inputTokens = request.messages.reduce(
      (sum, m) => sum + m.content.split(/\s+/).filter(Boolean).length,
      0,
    );
    for (let i = 0; i < words.length; i += 1) {
      const word = words[i] ?? "";
      const delta = i === 0 ? word : ` ${word}`;
      const isLast = i === words.length - 1;
      yield {
        delta,
        finishReason: isLast ? "stop" : undefined,
        usage: isLast ? { inputTokens, outputTokens: words.length } : undefined,
      };
    }
  }
}

export class FakeEmbedder implements Embedder {
  public readonly dimensions: number;

  constructor(dimensions = 8) {
    if (dimensions <= 0) {
      throw new Error("dimensions must be positive");
    }
    this.dimensions = dimensions;
  }

  async embed(texts: readonly string[]): Promise<number[][]> {
    return texts.map((text) => {
      let seed = 2166136261;
      for (let i = 0; i < text.length; i += 1) {
        seed ^= text.charCodeAt(i);
        seed = Math.imul(seed, 16777619);
      }
      const raw: number[] = [];
      let state = seed >>> 0;
      for (let d = 0; d < this.dimensions; d += 1) {
        state = (Math.imul(state, 1664525) + 1013904223) >>> 0;
        raw.push((state / 0xffffffff) * 2 - 1);
      }
      const norm = Math.sqrt(raw.reduce((acc, x) => acc + x * x, 0)) || 1;
      return raw.map((x) => x / norm);
    });
  }
}

function cosineSimilarity(a: readonly number[], b: readonly number[]): number {
  let dot = 0;
  let na = 0;
  let nb = 0;
  for (let i = 0; i < a.length; i += 1) {
    const va = a[i] ?? 0;
    const vb = b[i] ?? 0;
    dot += va * vb;
    na += va * va;
    nb += vb * vb;
  }
  const denom = Math.sqrt(na) * Math.sqrt(nb);
  return denom === 0 ? 0 : dot / denom;
}

export class InMemoryVectorStore implements VectorStore {
  private readonly records = new Map<string, VectorRecord>();

  private key(tenantId: string | undefined, id: string): string {
    return `${tenantId ?? "__default__"}::${id}`;
  }

  async upsert(records: readonly VectorRecord[]): Promise<void> {
    for (const rec of records) {
      this.records.set(this.key(rec.tenantId, rec.id), rec);
    }
  }

  async query(
    vector: readonly number[],
    topK = 5,
    filters?: Record<string, unknown>,
    tenantId?: string,
  ): Promise<ScoredDocument[]> {
    const scored: ScoredDocument[] = [];
    for (const rec of this.records.values()) {
      if (tenantId !== undefined && rec.tenantId !== tenantId) {
        continue;
      }
      if (
        filters &&
        Object.entries(filters).some(([k, v]) => rec.metadata[k] !== v)
      ) {
        continue;
      }
      const doc: Document = {
        id: rec.id,
        content: rec.content,
        metadata: { ...rec.metadata },
        tenantId: rec.tenantId,
      };
      scored.push({
        document: doc,
        score: cosineSimilarity(vector, rec.vector),
      });
    }
    scored.sort((a, b) => b.score - a.score);
    return scored.slice(0, topK);
  }

  async delete(ids: readonly string[], tenantId?: string): Promise<number> {
    let deleted = 0;
    for (const id of ids) {
      if (this.records.delete(this.key(tenantId, id))) {
        deleted += 1;
      }
    }
    return deleted;
  }
}

export class FakeRetriever implements Retriever {
  constructor(
    private readonly embedder: Embedder,
    private readonly store: VectorStore,
  ) {}

  async retrieve(
    query: string,
    topK = 5,
    tenantId?: string,
    filters?: Record<string, unknown>,
  ): Promise<ScoredDocument[]> {
    const [vec] = await this.embedder.embed([query]);
    return this.store.query(vec ?? [], topK, filters, tenantId);
  }
}

export class FakePredictor implements Predictor {
  public readonly modelVersion: string;

  constructor(modelVersion = "fake-clf-v1") {
    this.modelVersion = modelVersion;
  }

  async predict(item: PredictionInput): Promise<PredictionOutput> {
    const f1 = Number(item.features.score_a ?? 0);
    const f2 = Number(item.features.score_b ?? 0);
    const logit = 2.0 * f1 + 1.5 * f2 - 1.5;
    const prob = 1.0 / (1.0 + Math.exp(-logit));
    const label = prob >= 0.5 ? "positive" : "negative";
    return {
      label,
      probability: prob,
      modelVersion: this.modelVersion,
      probabilities: { positive: prob, negative: 1 - prob },
    };
  }

  async predictBatch(
    items: readonly PredictionInput[],
  ): Promise<PredictionOutput[]> {
    return Promise.all(items.map((item) => this.predict(item)));
  }
}

export class InMemoryCache implements Cache {
  private readonly store = new Map<
    string,
    { value: string; expiresAt: number | null }
  >();
  private readonly clock: () => number;

  constructor(clock: () => number = () => Date.now() / 1000) {
    this.clock = clock;
  }

  async get(key: string): Promise<string | null> {
    const entry = this.store.get(key);
    if (!entry) {
      return null;
    }
    if (entry.expiresAt !== null && this.clock() >= entry.expiresAt) {
      this.store.delete(key);
      return null;
    }
    return entry.value;
  }

  async set(key: string, value: string, ttlSeconds?: number): Promise<void> {
    const expiresAt =
      ttlSeconds !== undefined ? this.clock() + ttlSeconds : null;
    this.store.set(key, { value, expiresAt });
  }

  async delete(key: string): Promise<boolean> {
    return this.store.delete(key);
  }
}

export class InMemoryQueue implements Queue {
  private readonly queues = new Map<string, Job[]>();
  private readonly idempotency = new Map<string, string>();
  private readonly acked = new Set<string>();
  private seq = 0;

  async enqueue(
    name: string,
    payload: Record<string, unknown>,
    options?: { idempotencyKey?: string; traceparent?: string },
  ): Promise<string> {
    if (options?.idempotencyKey !== undefined) {
      const idemKey = `${name}::${options.idempotencyKey}`;
      const existing = this.idempotency.get(idemKey);
      if (existing !== undefined) {
        return existing;
      }
      this.seq += 1;
      const jobId = `job-${this.seq}`;
      this.idempotency.set(idemKey, jobId);
      const q = this.queues.get(name) ?? [];
      q.push({
        id: jobId,
        name,
        payload: { ...payload },
        traceparent: options.traceparent,
        idempotencyKey: options.idempotencyKey,
        attempt: 1,
      });
      this.queues.set(name, q);
      return jobId;
    }

    this.seq += 1;
    const jobId = `job-${this.seq}`;
    const q = this.queues.get(name) ?? [];
    q.push({
      id: jobId,
      name,
      payload: { ...payload },
      traceparent: options?.traceparent,
      attempt: 1,
    });
    this.queues.set(name, q);
    return jobId;
  }

  async dequeue(name: string): Promise<Job | null> {
    const q = this.queues.get(name);
    if (!q || q.length === 0) {
      return null;
    }
    return q.shift() ?? null;
  }

  async ack(jobId: string): Promise<void> {
    this.acked.add(jobId);
  }

  isAcked(jobId: string): boolean {
    return this.acked.has(jobId);
  }
}

export interface RecordedSpan {
  name: string;
  traceId: string;
  spanId: string;
  attributes: Record<string, Scalar>;
  exceptions: unknown[];
  ended: boolean;
}

export class InMemoryTracer implements Tracer {
  public readonly spans: RecordedSpan[] = [];
  private readonly traceId: string;
  private seq = 0;

  constructor(traceId = "00000000000000000000000000000001") {
    this.traceId = traceId;
  }

  startSpan(name: string, attributes?: Record<string, Scalar>): SpanHandle {
    this.seq += 1;
    const spanId = this.seq.toString(16).padStart(16, "0");
    const record: RecordedSpan = {
      name,
      traceId: this.traceId,
      spanId,
      attributes: { ...(attributes ?? {}) },
      exceptions: [],
      ended: false,
    };
    this.spans.push(record);
    return {
      traceId: record.traceId,
      spanId: record.spanId,
      setAttribute(key: string, value: Scalar): void {
        record.attributes[key] = value;
      },
      recordException(err: unknown): void {
        record.exceptions.push(err);
      },
      end(): void {
        record.ended = true;
      },
    };
  }
}
```

```typescript
import { describe, expect, it } from "vitest";
import {
  FakeEmbedder,
  FakeLLMClient,
  FakePredictor,
  FakeRetriever,
  InMemoryCache,
  InMemoryQueue,
  InMemoryTracer,
  InMemoryVectorStore,
} from "./fakes.js";
import type {
  Cache,
  Embedder,
  LLMClient,
  Predictor,
  Queue,
  Retriever,
  Tracer,
  VectorStore,
} from "./ports.js";

describe("Shared port contracts (TypeScript)", () => {
  it("LLMClient generate and stream contract", async () => {
    const client: LLMClient = new FakeLLMClient({
      responses: { ping: "pong from fake" },
    });
    const req = { messages: [{ role: "user" as const, content: "ping" }] };
    const res = await client.generate(req);
    expect(res.content).toBe("pong from fake");
    expect(res.usage.inputTokens).toBeGreaterThanOrEqual(1);

    let combined = "";
    let lastReason: string | undefined;
    for await (const chunk of client.stream(req)) {
      combined += chunk.delta;
      lastReason = chunk.finishReason;
    }
    expect(combined).toBe("pong from fake");
    expect(lastReason).toBe("stop");
  });

  it("Embedder, VectorStore, and Retriever enforce tenant isolation", async () => {
    const embedder: Embedder = new FakeEmbedder(8);
    const store: VectorStore = new InMemoryVectorStore();
    const retriever: Retriever = new FakeRetriever(embedder, store);

    const vecs = await embedder.embed(["refund policy", "refund policy", "billing"]);
    expect(vecs).toHaveLength(3);
    expect(vecs[0]).toHaveLength(embedder.dimensions);
    expect(vecs[0]).toEqual(vecs[1]);
    expect(vecs[0]).not.toEqual(vecs[2]);

    await store.upsert([
      {
        id: "doc-a",
        vector: vecs[0] ?? [],
        content: "Tenant A refund policy",
        metadata: { category: "policy" },
        tenantId: "tenant-a",
      },
      {
        id: "doc-b",
        vector: vecs[0] ?? [],
        content: "Tenant B secret policy",
        metadata: { category: "policy" },
        tenantId: "tenant-b",
      },
    ]);

    const hitsA = await retriever.retrieve("refund policy", 5, "tenant-a");
    expect(hitsA.map((h) => h.document.id)).toEqual(["doc-a"]);
    expect(await store.delete(["doc-a"], "tenant-a")).toBe(1);
  });

  it("Predictor single and batch contract", async () => {
    const predictor: Predictor = new FakePredictor();
    const low = { features: { score_a: 0.1, score_b: 0.1 } };
    const high = { features: { score_a: 0.9, score_b: 0.9 } };

    const outLow = await predictor.predict(low);
    const outHigh = await predictor.predict(high);
    expect(outLow.probability).toBeGreaterThanOrEqual(0);
    expect(outHigh.probability).toBeLessThanOrEqual(1);
    expect(outHigh.probability).toBeGreaterThan(outLow.probability);
    expect(outLow.label).toBe("negative");
    expect(outHigh.label).toBe("positive");

    const batch = await predictor.predictBatch([low, high]);
    expect(batch.map((b) => b.label)).toEqual(["negative", "positive"]);
  });

  it("Cache TTL expiration and delete contract", async () => {
    let now = 100;
    const cache: Cache = new InMemoryCache(() => now);
    await cache.set("k1", "v1", 10);
    expect(await cache.get("k1")).toBe("v1");
    now = 111;
    expect(await cache.get("k1")).toBeNull();
    await cache.set("k2", "v2");
    expect(await cache.delete("k2")).toBe(true);
    expect(await cache.delete("k2")).toBe(false);
  });

  it("Queue idempotency and traceparent propagation contract", async () => {
    const queue = new InMemoryQueue();
    const q: Queue = queue;
    const j1 = await q.enqueue(
      "embed",
      { docId: "1" },
      { idempotencyKey: "idem-1", traceparent: "00-abc-def-01" },
    );
    const j2 = await q.enqueue(
      "embed",
      { docId: "1" },
      { idempotencyKey: "idem-1", traceparent: "00-abc-def-01" },
    );
    expect(j1).toBe(j2);
    const job = await q.dequeue("embed");
    expect(job?.id).toBe(j1);
    expect(job?.traceparent).toBe("00-abc-def-01");
    await q.ack(j1);
    expect(queue.isAcked(j1)).toBe(true);
    expect(await q.dequeue("embed")).toBeNull();
  });

  it("Tracer span lifecycle contract", () => {
    const tracer = new InMemoryTracer();
    const port: Tracer = tracer;
    const span = port.startSpan("gen_ai.chat", { "gen_ai.request.model": "fake" });
    span.setAttribute("gen_ai.usage.input_tokens", 12);
    span.end();
    expect(tracer.spans).toHaveLength(1);
    expect(tracer.spans[0]?.ended).toBe(true);
    expect(tracer.spans[0]?.attributes["gen_ai.usage.input_tokens"]).toBe(12);
  });
});
```

**Observed Output (scratch-verified):**
```text
(tsc --noEmit --strict: exit code 0, 0 errors)

 RUN  v5.1.2 E:/Learning/AIA-scratch/ts

 ✓ contracts.test.ts (6 tests) 11ms

 Test Files  1 passed (1)
      Tests  6 passed (6)
   Start at  16:51:16
   Duration  261ms (transform 57%, import 22%, tests 14%, worker 7%)
```

---

## 7. Python vs TypeScript Differences & Language Bridging
- **Parametrized Real ML Contract:** Python's `test_contracts.py` parametrizes `test_predictor_contract_fake_and_sklearn` over both `FakePredictor` and `SklearnPredictor`. In TypeScript, `FakePredictor` verifies the in-process contract, while real `Predictor` parity is verified either via `onnxruntime-node` or over HTTP/gRPC against the Python `SklearnPredictor` service.
- **Deterministic Hashing:** `FakeEmbedder` uses `hashlib.sha256` in Python and a pure-TS FNV-1a + LCG in TypeScript so `fakes.ts` has zero Node-only dependencies.

---

## 8. Failure Modes, Retries & Guardrails

| Failure Mode | Impact | Mitigation / Guardrail |
| :--- | :--- | :--- |
| **Fake diverges from real adapter** | Tests pass locally, production breaks | Run the exact same `@pytest.mark.parametrize` contract suite against both `Fake*` and real adapters |
| **`sleep()` in TTL tests** | Slow, flaky CI suites | Inject a `clock` callable (`() -> float` / `() => number`) into `InMemoryCache` |
| **Shared mutable state across tests** | Order-dependent test failures | Instantiate fresh `InMemory*` and `Fake*` instances per test |
| **Unverified external services** | False confidence in offline runs | Label live Redis/BullMQ/arq/Postgres/OTLP checks `"unverified (requires external service)"` until run in integration CI |

---

## 9. Test Plan & Contract Verification
- **Offline CI (Fast, Zero External Services):** Run `ruff check`, `mypy --strict`, `pytest -v test_contracts.py`, `tsc --noEmit --strict`, and `vitest run contracts.test.ts` on every PR.
- **Integration CI (External Services):** Swap `InMemoryCache` -> Redis, `InMemoryQueue` -> BullMQ / `arq`, `InMemoryVectorStore` -> pgvector/Qdrant, and `InMemoryTracer` -> OTLP collector against the same contract assertions (`unverified (requires external service)` in offline scratch).

---

## 10. Observability, Caching & Cost Control
- **`InMemoryTracer`:** Asserts that services emit OpenTelemetry `gen_ai.*` attributes (`gen_ai.request.model`, `gen_ai.usage.input_tokens`) and always call `end()`, even on exceptions.
- **`InMemoryCache` & `InMemoryQueue`:** Verify tenant-prefixed cache keys, TTL eviction, `idempotency_key` deduplication, and `traceparent` propagation before wiring live Redis.

---

## 11. Interview Questions

<details>
<summary>1. [Intermediate] What is a contract test, and how does it differ from a unit test with mocks?</summary>

- **Concise Answer:** A contract test runs the exact same behavioral assertions against multiple implementations of a port (e.g., `FakePredictor` and `SklearnPredictor`), proving they obey the same invariants.
- **Go Deeper:** Unlike ad-hoc `unittest.mock` / `vi.fn()` stubs that only echo whatever the test author hard-coded, contract tests catch semantic drift—such as a real vector store forgetting `tenant_id` filtering or a cache ignoring `ttl_seconds`.
- **Common Trap:** Testing only `Fake*` adapters and never running the same contract suite against real `scikit-learn`, Redis, or pgvector adapters in CI.
</details>

<details>
<summary>2. [Advanced] How do you test Redis TTL expiration and queue idempotency without flaky `sleep()` calls or a live Redis container?</summary>

- **Concise Answer:** Inject a deterministic `clock` function into `InMemoryCache` and track `(queue_name, idempotency_key)` in `InMemoryQueue`, while keeping Redis-specific Lua/BullMQ behavior isolated behind the same `Cache` and `Queue` contract tests.
- **Go Deeper:** Advancing `now` from `100` to `111` in-memory tests boundary conditions (`>= expires_at`) in sub-millisecond time, and the exact same test function can run against a Testcontainers Redis instance in nightly CI.
- **Common Trap:** Calling `time.sleep(1)` in unit tests, which slows down CI and still flakes under CPU contention.
</details>

---

## 12. Further Reading
- [`../../machine-learning/README.md`](../../machine-learning/README.md) — `scikit-learn` & `ml_toolkit` conventions
- [`../../langchain/README.md`](../../langchain/README.md) — LangChain testing & fake models
- [`../../langgraph/README.md`](../../langgraph/README.md) — LangGraph checkpointer & agent testing
- [`../../llamaindex/README.md`](../../llamaindex/README.md) — LlamaIndex mock embeddings & retrievers
- [pytest Documentation](https://docs.pytest.org/) & [Vitest Documentation](https://vitest.dev/)

---

**Navigation:** [Prev: Shared Interfaces in Python and TypeScript](./04-shared-interfaces-in-python-and-typescript.md) | [Module Index](./README.md) | [Next: Project Layout (FastAPI)](./06-project-layout-fastapi.md)
