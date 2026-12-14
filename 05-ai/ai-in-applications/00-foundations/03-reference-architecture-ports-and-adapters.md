# 03: Reference Architecture (Ports & Adapters)

> The canonical hexagonal (**API Layer -> Application Service -> Ports -> Adapters**) architecture used across every Python (FastAPI) and TypeScript (Express / NestJS / Next.js) pattern and blueprint in this track.

| Metadata | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [`00-what-each-tool-is-for.md`](./00-what-each-tool-is-for.md), [`02-ml-vs-llm-vs-rag-vs-agent-decision-guide.md`](./02-ml-vs-llm-vs-rag-vs-agent-decision-guide.md), [`../../../08-solid-design-patterns/README.md`](../../../08-solid-design-patterns/README.md), [`../../../06-project-patterns/README.md`](../../../06-project-patterns/README.md) |
| **Time to Read** | 15 minutes |
| **Status** | Complete |
| **Version Baseline** | Python `3.14` (`Protocol`) / TypeScript `5+` (`interface`) |

---

## Table of Contents
1. [What & Why](#1-what--why)
2. [Core Concepts](#2-core-concepts)
3. [How It Works Internally](#3-how-it-works-internally)
4. [Interfaces & Abstractions](#4-interfaces--abstractions)
5. [Minimal Verified Example](#5-minimal-verified-example)
6. [Edge Cases & Pitfalls](#6-edge-cases--pitfalls)
7. [Best Practices](#7-best-practices)
8. [When to Use & Comparison](#8-when-to-use--comparison)
9. [Production Notes (Caching, Queues & Observability)](#9-production-notes-caching-queues--observability)
10. [Interview Questions](#10-interview-questions)
11. [Practice Exercises](#11-practice-exercises)
12. [Summary & Cheat Sheet](#12-summary--cheat-sheet)
13. [Further Reading](#13-further-reading)

---

## 1. What & Why
- **Definition:** **Ports & Adapters** (Hexagonal Architecture) isolates your core application logic from delivery transports (HTTP, SSE, queues) and external AI/ML infrastructure (OpenAI, Anthropic, LangChain, LangGraph, LlamaIndex, scikit-learn, Redis, Postgres).
- **Problem Statement:** AI SDKs evolve rapidly—LangChain v0 -> v1, model providers deprecate endpoints, vector databases change client APIs. When FastAPI routes or NestJS controllers call `ChatOpenAI` or `VectorStoreIndex` directly, every SDK upgrade or provider swap becomes a codebase-wide rewrite, and unit tests require live network calls.
- **Real-World Relevance:** Defining **13 narrow ports** in Python (`Protocol`) and TypeScript (`interface`) lets you test business logic offline in milliseconds with fake adapters, swap providers via composition-root configuration, and enforce clean SOLID boundaries (see [`../../../08-solid-design-patterns/README.md`](../../../08-solid-design-patterns/README.md) and [`../../../06-project-patterns/README.md`](../../../06-project-patterns/README.md)).

---

## 2. Core Concepts
Every AI backend in this track is organized into **four concentric/layered boundaries** with strict inward dependency rules:

1. **Delivery / API Layer (Driving Adapters):**
   - **Python:** FastAPI routers (`APIRouter`), SSE `StreamingResponse`, `arq`/`Celery` worker consumers.
   - **TypeScript:** Express/NestJS controllers, Next.js App Router route handlers (`ReadableStream`), `BullMQ` workers.
   - **Responsibility:** Auth, rate limiting, request validation (Pydantic v2 / Zod), mapping HTTP/queue payloads to Application Service commands, and streaming/serializing responses.
2. **Application Service Layer (Use Cases):**
   - Pure Python or TypeScript classes/functions orchestrating business rules, tier routing, caching, idempotency, and telemetry spans.
   - **Rule:** Imports **zero** framework SDKs (`fastapi`, `nestjs`, `langchain`, `llama_index`, `sklearn`, `redis`). Depends *only* on **Ports** and domain DTOs.
3. **Ports (Abstractions):**
   - `Protocol` (Python) / `interface` (TypeScript) contracts owned by the application—never by the vendor SDK.
   - All 13 ports (`LLMClient`, `Embedder`, `VectorStore`, `Retriever`, `Reranker`, `Predictor`, `FeatureExtractor`, `Tool`, `AgentRunner`, `Cache`, `Queue`, `Tracer`, `DocumentStore`) are defined in [`04-shared-interfaces-in-python-and-typescript.md`](./04-shared-interfaces-in-python-and-typescript.md).
4. **Adapters (Driven Implementations) & Composition Root:**
   - **Real Adapters:** LangChain `LLMClient`, LlamaIndex `Retriever`, LangGraph `AgentRunner`, `ml_toolkit` / ONNX `Predictor`, Redis `Cache` & `Queue`, OTel `Tracer`.
   - **Fake Adapters:** Deterministic in-memory implementations for unit/contract tests (`05-fake-adapters-and-contract-tests.md`).
   - **Composition Root:** Wires concrete adapters into Application Services at startup (`FastAPI` `Depends` / `lifespan`; `NestJS` `@Module` providers).

---

## 3. How It Works Internally
Dependencies point **inward** toward Ports and Application Services—never outward toward adapters or frameworks:

```mermaid
flowchart LR
    subgraph Delivery["1. API / Delivery Layer"]
        HTTP["FastAPI / NestJS / Next.js Route"]
        WRK["arq / Celery / BullMQ Worker"]
    end

    subgraph App["2. Application Service"]
        SVC["Use-Case Service\n(Zero SDK imports)"]
    end

    subgraph Ports["3. Ports (Owned by App)"]
        P_LLM["LLMClient / AgentRunner"]
        P_RET["Retriever / Reranker"]
        P_ML["Predictor / FeatureExtractor"]
        P_INF["Cache / Queue / Tracer"]
    end

    subgraph Adapters["4. Driven Adapters"]
        A_LC["LangChain / LangGraph"]
        A_LI["LlamaIndex / pgvector"]
        A_ML["ml_toolkit / ONNX / gRPC"]
        A_RD["Redis / OTel Collector"]
    end

    HTTP --> SVC
    WRK --> SVC
    SVC --> P_LLM
    SVC --> P_RET
    SVC --> P_ML
    SVC --> P_INF
    A_LC -.->|implements| P_LLM
    A_LI -.->|implements| P_RET
    A_ML -.->|implements| P_ML
    A_RD -.->|implements| P_INF
```

---

## 4. Interfaces & Abstractions
- **Dependency Inversion Principle (DIP):** High-level AI orchestration (`Application Service`) and low-level SDKs (`Adapters`) both depend on `Ports`.
- **Cross-Track Foundations:**
  - SOLID & Dependency Inversion: [`../../../08-solid-design-patterns/README.md`](../../../08-solid-design-patterns/README.md)
  - Project & Clean Architecture Patterns: [`../../../06-project-patterns/README.md`](../../../06-project-patterns/README.md)
  - FastAPI & NestJS Wiring Details: [`06-project-layout-fastapi.md`](./06-project-layout-fastapi.md) and [`07-project-layout-nestjs-and-nextjs.md`](./07-project-layout-nestjs-and-nextjs.md)

---

## 5. Minimal Verified Example
The boundary rule in practice—an Application Service depends only on ports, while the Composition Root injects either real or fake adapters:

```python
# app/services/qa_service.py (illustrative hexagonal boundary; full ports in 04-shared-interfaces)
from typing import Protocol, Any

class Retriever(Protocol):
    async def retrieve(self, query: str, top_k: int = 5) -> list[dict[str, Any]]: ...

class LLMClient(Protocol):
    async def generate(self, prompt: str) -> str: ...

class Cache(Protocol):
    async def get(self, key: str) -> str | None: ...
    async def set(self, key: str, value: str, ttl_seconds: int) -> None: ...

class QAService:
    def __init__(self, retriever: Retriever, llm: LLMClient, cache: Cache) -> None:
        self._retriever = retriever
        self._llm = llm
        self._cache = cache

    async def answer(self, question: str) -> str:
        cached = await self._cache.get(f"qa:{question}")
        if cached is not None:
            return cached
        chunks = await self._retriever.retrieve(question, top_k=3)
        context = "\n".join(c["text"] for c in chunks)
        reply = await self._llm.generate(f"Context:\n{context}\n\nQuestion: {question}")
        await self._cache.set(f"qa:{question}", reply, ttl_seconds=300)
        return reply
```

---

## 6. Edge Cases & Pitfalls

| Pitfall / Mistake | Why It Happens | Symptom / Failure | Fix |
| :--- | :--- | :--- | :--- |
| Leaking framework types through ports (`AIMessage`, `NodeWithScore`) | Convenience of passing SDK objects directly | Every adapter and service breaks when upgrading LangChain/LlamaIndex | Define plain domain DTOs (`ChatMessage`, `RetrievedChunk`) at the port boundary |
| Over-abstracting into 1 giant `AIService` port | Grouping LLM, ML, VectorStore, and Cache into one interface | Violates Interface Segregation; impossible to mock cleanly | Keep the 13 narrow, single-purpose ports |
| Putting business logic inside FastAPI/NestJS routes | Rapid prototyping directly in route handlers | Cannot reuse logic in `BullMQ`/`arq` background workers | Move orchestration into `Application Service`; routes only parse HTTP & call service |
| Skipping contract tests on real adapters | Only testing fake adapters in unit tests | Fake passes, real adapter fails on edge cases (empty results, timeouts) | Run the shared contract test suite against both fake and real adapters |

---

## 7. Best Practices
- **Own your DTOs:** Ports accept and return plain Python dataclasses/Pydantic models or TypeScript interfaces—never vendor classes.
- **Share services between HTTP and Queues:** Both your FastAPI/NestJS endpoint and your `arq`/`BullMQ` worker should call the exact same `Application Service` method.
- **Wire once in the Composition Root:** Keep adapter instantiation (`OpenAI`, `Redis`, `Postgres`) isolated to startup/DI modules so tests can swap in fakes with zero monkeypatching.

---

## 8. When to Use & Comparison

| Architecture Style | Best For | Avoid When | Trade-Off |
| :--- | :--- | :--- | :--- |
| **Ports & Adapters (Hexagonal)** | Production AI backends with multiple models/tools, unit + contract testing, HTTP + worker reuse | One-off 50-line Jupyter/CLI scripts | Slight upfront interface boilerplate; huge payoff in testability & provider agility |
| **Framework-First (Routes -> SDK)** | Throwaway prototypes and hackathons | Any service expected to survive model/SDK upgrades or run offline CI tests | Fast initial 10 minutes; high coupling & brittle tests |
| **Microservice-per-Model** | Independent GPU/Python ML scaling (`Predictor` behind HTTP/gRPC from TS backend) | Early-stage single-language apps where in-process ports suffice | Network hop & deployment overhead; clean language & scaling isolation |

---

## 9. Production Notes (Caching, Queues & Observability)
- **Caching:** Wrap expensive `LLMClient`, `Embedder`, and `Retriever` adapters with a Redis-backed `Cache` port (or decorator adapter) without polluting core business logic.
- **Background Work:** Expose `Queue` as a port (`enqueue(job_name, payload)`), implemented by `BullMQ` (TS) or `arq`/`Celery` (Python), propagating W3C `traceparent` across the queue boundary.
- **Telemetry:** Instrument at the port/adapter boundary using the `Tracer` port with OpenTelemetry `gen_ai.*` semantic conventions (`gen_ai.operation.name`, `gen_ai.provider.name`, `gen_ai.request.model`, `gen_ai.usage.input_tokens`, `gen_ai.usage.output_tokens`).

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Why do we define 13 narrow ports instead of one unified `AIProvider` interface?</summary>

- **Concise Answer:** Following the Interface Segregation Principle (ISP), an application service that only needs embeddings (`Embedder`) or tabular scoring (`Predictor`) shouldn't depend on LLM chat or vector-store methods. Narrow ports keep fake adapters tiny, contract tests focused, and tool swaps independent.
- **Go Deeper:** For example, you can swap your `Retriever` from LangChain to LlamaIndex without touching `LLMClient`, `Cache`, or `Predictor`.
- **Common Trap:** Creating a "god interface" that forces every adapter to implement `NotImplementedError` stubs.
</details>

<details>
<summary>2. [Intermediate] How do you test an AI Application Service in CI without burning API credits or spinning up Docker?</summary>

- **Concise Answer:** Inject deterministic in-memory fake adapters (`FakeLLMClient`, `FakeRetriever`, `FakeCache`, `FakePredictor`) that implement the exact same port `Protocol`/`interface` as production adapters. Verify that every real adapter and fake adapter passes the same **contract test suite**.
- **Go Deeper:** Reserve live API/Docker runs for a small nightly or pre-release integration suite, while 95%+ of PR CI runs in milliseconds using fakes.
- **Common Trap:** Mocking internal SDK methods (`unittest.mock.patch("openai.resources...")`) instead of testing against your own port contract.
</details>

<details>
<summary>3. [Advanced] In a TypeScript (NestJS/Next.js) backend, how does the `Predictor` port work when classical ML (`ml_toolkit`) is written in Python?</summary>

- **Concise Answer:** The TypeScript `Application Service` still depends on the exact same `Predictor` TypeScript `interface`. At the adapter layer, you either implement `HttpPredictorAdapter` / `GrpcPredictorAdapter` calling a Python FastAPI/gRPC `ml_toolkit` service, or `OnnxPredictorAdapter` running an exported `.onnx` model in-process via `onnxruntime-node`.
- **Go Deeper:** Because the `Predictor` port is unchanged, the TypeScript service code doesn't care whether inference happens in-process (ONNX) or over the network (Python microservice).
- **Common Trap:** Rewriting scikit-learn/XGBoost preprocessing pipelines in TypeScript and introducing training-serving skew.
</details>

---

## 11. Practice Exercises

<details>
<summary>Exercise 1: Refactor Tightly Coupled Route to Ports & Adapters</summary>

- **Task:** A FastAPI route imports `ChatOpenAI`, `pgvector`, and `redis.asyncio` directly inside `@router.post("/ask")`, builds the prompt, queries Postgres, and returns `AIMessage.content`. Identify the four layers you would extract and which ports they use.
- **Solution:**
```text
1. API Layer (FastAPI router): Validates AskRequest (Pydantic), calls QAService.ask(req.question), maps result to AskResponse.
2. Application Service (QAService): Checks Cache port -> calls Retriever port -> calls LLMClient port -> records Tracer span -> writes Cache port. Zero SDK imports.
3. Ports: Cache, Retriever, LLMClient, Tracer (defined in 04-shared-interfaces-in-python-and-typescript.md).
4. Adapters (wired in FastAPI Depends / lifespan): RedisCacheAdapter, PgVectorRetrieverAdapter, LangChainLLMClientAdapter, OTelTracerAdapter.
```
</details>

---

## 12. Summary & Cheat Sheet
- **Four Layers:** API/Delivery -> Application Service -> Ports -> Adapters.
- **Dependency Rule:** Dependencies point inward; Application Services never import AI/web/DB SDKs.
- **Ports Owned by App:** Plain DTOs at the boundary; never leak `AIMessage` or `NodeWithScore`.
- **Testability:** Fast unit tests via fake adapters + shared contract tests for real adapters.

---

## 13. Further Reading
- [Alistair Cockburn: Hexagonal Architecture (Ports & Adapters)](https://alistair.cockburn.us/hexagonal-architecture/)
- [Martin Fowler: Inversion of Control / Dependency Injection](https://martinfowler.com/articles/injection.html)
- [OpenTelemetry Semantic Conventions for GenAI](https://opentelemetry.io/docs/specs/semconv/gen-ai/)

---

**Navigation:** [Prev: ML vs LLM vs RAG vs Agent](./02-ml-vs-llm-vs-rag-vs-agent-decision-guide.md) | [Module Index](./README.md) | [Next: Shared Interfaces in Python & TypeScript](./04-shared-interfaces-in-python-and-typescript.md)
