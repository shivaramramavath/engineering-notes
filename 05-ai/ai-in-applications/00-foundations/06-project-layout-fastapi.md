# Project Layout: FastAPI (`06-project-layout-fastapi.md`)

> Layered FastAPI project structure for AI applications—separating `api/`, `services/`, `ports/`, `adapters/`, and `workers/` with `lifespan` resource initialization and `Depends()` port injection.

| Metadata | Value |
| :--- | :--- |
| **Module** | `00-foundations` |
| **Level** | Foundational / Production |
| **Tools Involved** | FastAPI, Starlette `lifespan`, Pydantic v2, `httpx`, Redis (`Cache` / `Queue`), `arq` / Celery |
| **Prerequisites** | [04-shared-interfaces-in-python-and-typescript.md](./04-shared-interfaces-in-python-and-typescript.md), [05-fake-adapters-and-contract-tests.md](./05-fake-adapters-and-contract-tests.md) |
| **Status** | Complete (HTTP & `lifespan` DI verified in scratch; live Redis/worker marked unverified) |

---

## Table of Contents
1. [Why Layering Matters for AI Backends](#1-why-layering-matters-for-ai-backends)
2. [Directory Tree & Layer Responsibilities](#2-directory-tree--layer-responsibilities)
3. [Architecture & Lifespan Wiring](#3-architecture--lifespan-wiring)
4. [Interfaces Used (Ports)](#4-interfaces-used-ports)
5. [Python Implementation (`lifespan`, `app.state`, `Depends()`, & Worker Entrypoint)](#5-python-implementation-lifespan-appstate-depends--worker-entrypoint)
6. [Failure Modes, Retries & Guardrails](#6-failure-modes-retries--guardrails)
7. [Test Plan & Contract Verification](#7-test-plan--contract-verification)
8. [Observability, Caching & Cost Control](#8-observability-caching--cost-control)
9. [Interview Questions](#9-interview-questions)
10. [Further Reading](#10-further-reading)

---

## 1. Why Layering Matters for AI Backends

Putting `OpenAI()` clients, `scikit-learn` `.joblib` loads, or LlamaIndex index builders directly inside FastAPI route functions causes three production failures:
1. **Cold-request latency spikes & OOMs:** Reloading an embedding model or ML artifact per request exhausts RAM/VRAM and blocks the ASGI event loop.
2. **Untestable routes:** Route handlers coupled to vendor SDKs cannot run offline contract tests with `FakeLLMClient` or `FakePredictor`.
3. **Duplicated worker logic:** When slow jobs move to `arq` or Celery, business orchestration trapped in `api/` routes must be copy-pasted into `workers/`.

For FastAPI fundamentals (`APIRouter`, `Depends()`, `lifespan`), see [`../../../03-backend/fastapi/README.md`](../../../03-backend/fastapi/README.md) and [`../../../03-backend/fastapi/16-ai-and-ml-serving/README.md`](../../../03-backend/fastapi/16-ai-and-ml-serving/README.md).

---

## 2. Directory Tree & Layer Responsibilities

```text
app/
├── main.py                  # FastAPI() factory + lifespan + router registration
├── core/
│   ├── config.py            # Pydantic BaseSettings (see 08-configuration-secrets-and-versioning.md)
│   └── telemetry.py         # OTel tracer + gen_ai.* span helpers
├── ports/                   # Protocol definitions (imported from 00-foundations/04)
│   ├── llm.py               # LLMClient, Embedder
│   ├── retrieval.py         # VectorStore, Retriever, Reranker
│   ├── ml.py                # Predictor, FeatureExtractor
│   └── infra.py             # Cache, Queue, Tracer, DocumentStore
├── adapters/                # Concrete implementations (swappable via lifespan)
│   ├── fakes/               # FakeLLMClient, InMemoryCache, FakePredictor
│   ├── openai_llm.py        # Real LLMClient adapter
│   ├── redis_cache.py       # Redis Cache + Queue adapters
│   └── sklearn_predictor.py # Predictor wrapping ml_toolkit artifact
├── services/                # Pure application use-cases (depends ONLY on ports/)
│   ├── chat_service.py      # Orchestrates Cache + Retriever + LLMClient
│   └── scoring_service.py   # Orchestrates FeatureExtractor + Predictor
├── api/                     # HTTP/SSE boundary (Pydantic DTOs, Depends(), status codes)
│   ├── deps.py              # Reads app.state.container -> injects ports/services
│   └── v1/
│       ├── chat.py          # POST /v1/chat & POST /v1/chat/stream (SSE)
│       └── health.py        # GET /healthz & /readyz
└── workers/                 # Async queue consumers (arq / Celery) reusing services/
    └── tasks.py             # Builds same adapters, calls services/ directly
```

| Layer | Allowed Imports | Forbidden Imports | Role |
| :--- | :--- | :--- | :--- |
| **`api/`** | `fastapi`, `pydantic`, `services/`, `ports/` | Vendor SDKs (`openai`, `redis`, `sklearn`) | HTTP parsing, SSE framing, auth, `Depends()` |
| **`services/`** | `ports/`, `core/telemetry.py` | `fastapi`, `starlette`, vendor SDKs | Use-case orchestration, caching, versioned keys |
| **`ports/`** | `typing.Protocol`, domain dataclasses | Concrete adapters or frameworks | Stable contracts shared by API and workers |
| **`adapters/`** | `ports/`, vendor SDKs (`httpx`, `redis`, `onnxruntime`) | `fastapi`, `api/` | Real I/O, retries, timeouts, or in-memory fakes |
| **`workers/`** | `services/`, `adapters/`, `arq` / `celery` | `api/` | Offloaded batch/long-running jobs |

---

## 3. Architecture & Lifespan Wiring

```mermaid
flowchart LR
    Startup["lifespan() startup"] -->|"Load weights, HTTP pools, Redis"| Container["app.state.container"]
    Client["Client / Next.js BFF"] -->|"HTTP / SSE"| API["api/v1/chat.py"]
    API -->|"Depends(get_chat_service)"| Container
    API --> Service["services/chat_service.py"]
    Service --> PortLLM["ports: LLMClient"]
    Service --> PortCache["ports: Cache"]
    PortLLM --> AdapterLLM["adapters: Real or Fake LLM"]
    PortCache --> AdapterCache["adapters: Redis or InMemory"]
    Worker["workers/tasks.py (arq/Celery)"] -->|"Reuses"| Service
```

---

## 4. Interfaces Used (Ports)
> Defined once in [`04-shared-interfaces-in-python-and-typescript.md`](./04-shared-interfaces-in-python-and-typescript.md) — never duplicated here.

- `LLMClient`
- `Cache`
- `Predictor` (when serving classical ML models; loaded once in `lifespan`)
- `Queue` (when offloading slow jobs to `workers/`)

---

## 5. Python Implementation (`lifespan`, `app.state`, `Depends()`, & Worker Entrypoint)

> **Wiring only:** `FakeLLMClient` and `InMemoryCache` come from [`05-fake-adapters-and-contract-tests.md`](./05-fake-adapters-and-contract-tests.md). Swap them in `lifespan` via `APP_ENV` / `USE_FAKES`.

```python
# app/main.py (condensed wiring verified in E:\Learning\AIA-scratch\py\test_06_fastapi_layout.py)
import os
from collections.abc import AsyncIterator
from contextlib import asynccontextmanager
from dataclasses import dataclass
from typing import Annotated, Any

from fastapi import Depends, FastAPI, Request
from fastapi.responses import StreamingResponse
from pydantic import BaseModel

@dataclass
class AppContainer:
    chat_service: ChatService
    llm: LLMClient
    model_name: str

@asynccontextmanager
async def lifespan(app: FastAPI) -> AsyncIterator[None]:
    model_name = os.getenv("MODEL_NAME", "fake-llm-v1")
    # In production, branch on settings.use_fakes to wire OpenAILLMClient + RedisCache
    llm = FakeLLMClient()
    cache = InMemoryCache()
    app.state.container = AppContainer(
        chat_service=ChatService(llm=llm, cache=cache, model_name=model_name),
        llm=llm,
        model_name=model_name,
    )
    yield
    # Shutdown: await http_client.aclose(); await redis_pool.aclose()

def get_chat_service(request: Request) -> ChatService:
    return request.app.state.container.chat_service

def get_container(request: Request) -> AppContainer:
    return request.app.state.container

app = FastAPI(lifespan=lifespan)

@app.post("/v1/chat/stream")
async def chat_stream(
    body: ChatRequest,
    container: Annotated[AppContainer, Depends(get_container)],
) -> StreamingResponse:
    async def event_gen() -> AsyncIterator[str]:
        async for chunk in container.llm.stream(body.prompt, model=container.model_name):
            yield f"data: {chunk}\n\n"
        yield "data: [DONE]\n\n"

    return StreamingResponse(
        event_gen(),
        media_type="text/event-stream",
        headers={"Cache-Control": "no-cache", "X-Accel-Buffering": "no"},
    )
```

For `workers/tasks.py` (`arq` / Celery, *unverified — requires external Redis*):

```python
# app/workers/tasks.py (unverified: requires external Redis service)
async def startup(ctx: dict) -> None:
    model_name = os.getenv("MODEL_NAME", "fake-llm-v1")
    ctx["chat_service"] = ChatService(llm=FakeLLMClient(), cache=InMemoryCache(), model_name=model_name)

async def run_async_chat(ctx: dict, tenant_id: str, prompt: str) -> str:
    answer, _ = await ctx["chat_service"].reply(tenant_id, prompt)
    return answer
```

**Observed Output (scratch-verified via `TestClient` + `pytest`):**
```text
============================= test session starts =============================
platform win32 -- Python 3.14.0, pytest-9.2.0, pluggy-1.7.0 -- E:\Learning\AIA-scratch\py\.venv\Scripts\python.exe
collected 3 items

..\AIA-scratch\py\test_06_fastapi_layout.py::test_fastapi_lifespan_di_and_sse PASSED [ 33%]
```

---

## 6. Failure Modes, Retries & Guardrails

| Failure Mode | Impact | Mitigation / Guardrail |
| :--- | :--- | :--- |
| Loading ML/embedding weights inside route handler | Event-loop freeze, OOM under concurrency | Load once in `lifespan()` onto `app.state.container`; fail startup if missing |
| Sync CPU-bound `Predictor.predict()` on `async def` route | Blocks all concurrent SSE streams | Use `await anyio.to_thread.run_sync(...)` or offload to `workers/` |
| Proxy buffering SSE (`nginx` / ingress) | Client sees zero tokens until stream ends | Set `Cache-Control: no-cache` and `X-Accel-Buffering: no` |
| Unclosed `httpx.AsyncClient` / Redis pool on reload | File-descriptor leak | Close all pooled clients after `yield` in `lifespan()` |

---

## 7. Test Plan & Contract Verification
- **API Smoke & Lifespan DI (`TestClient`):** Verify `with TestClient(app) as client:` triggers `lifespan()`, populates `app.state.container`, serves `/healthz`, caches `/v1/chat`, and streams SSE frames ending with `data: [DONE]`.
- **Service Unit Tests:** Instantiate `ChatService(FakeLLMClient(), InMemoryCache(), "fake-llm-v1")` directly without FastAPI.
- **Worker Parity:** Verify `workers/tasks.py` calls the exact same `ChatService` port contract as `api/v1/chat.py` (live Redis/arq execution: *unverified, requires external service*).

---

## 8. Observability, Caching & Cost Control
- **Telemetry:** Attach OpenTelemetry `gen_ai.operation.name`, `gen_ai.request.model`, and `request_id` inside `services/` (or adapter decorators) so both `api/` and `workers/` emit identical `gen_ai.*` spans.
- **Caching:** `ChatService` checks `Cache` before calling `LLMClient`, using tenant-prefixed versioned keys (`chat:v1:{tenant_id}:{model}:{prompt}`).
- **Cost Control:** Enforce per-tenant token/rate limits in an `api/` dependency before invoking `services/`.

---

## 9. Interview Questions

<details>
<summary>1. [Intermediate] Why store adapters on <code>app.state.container</code> inside <code>lifespan()</code> instead of module-level globals?</summary>

- **Concise Answer:** `lifespan()` guarantees deterministic startup initialization and shutdown cleanup (closing HTTP/Redis pools) bound to the ASGI app lifecycle, and makes `app` cleanly testable with `TestClient` without import-time side effects.
- **Go Deeper:** In `pytest`, importing a module that connects to Redis at import time breaks unit tests; `lifespan()` defers connection creation until the app boots and lets `dependency_overrides` swap `get_chat_service` per test.
- **Common Trap:** Forgetting to use `with TestClient(app) as client:` in tests—without the context manager, `lifespan()` does not run and `app.state.container` is missing.
</details>

<details>
<summary>2. [Advanced] How do you prevent CPU-bound ML inference inside FastAPI from stalling concurrent LLM SSE streams?</summary>

- **Concise Answer:** Offload synchronous `Predictor.predict()` calls via `anyio.to_thread.run_sync` (for sub-50ms models) or move heavy inference to an `arq`/Celery worker behind `Queue` + `Cache`.
- **Go Deeper:** Even with `async def` routes, calling `sklearn` or `onnxruntime` directly runs on the main asyncio event loop thread and starves SSE generators; see [`../../../03-backend/fastapi/16-ai-and-ml-serving/03-batching-and-concurrency-for-inference.md`](../../../03-backend/fastapi/16-ai-and-ml-serving/03-batching-and-concurrency-for-inference.md).
- **Common Trap:** Defining a route as `async def` and calling blocking `requests.post` or `model.predict` inside it without threadpool offload.
</details>

---

## 10. Further Reading
- [FastAPI Track Index](../../../03-backend/fastapi/README.md)
- [FastAPI Module 16: AI & ML Model Serving](../../../03-backend/fastapi/16-ai-and-ml-serving/README.md)
- [Model Loading via Lifespan](../../../03-backend/fastapi/16-ai-and-ml-serving/02-loading-models-at-startup-with-lifespan.md)
- [Streaming LLMs via SSE](../../../03-backend/fastapi/16-ai-and-ml-serving/04-streaming-llm-responses-sse.md)

---

**Navigation:** [Prev: Fake Adapters & Contract Tests](./05-fake-adapters-and-contract-tests.md) | [Module Index](./README.md) | [Next: Project Layout (NestJS & Next.js)](./07-project-layout-nestjs-and-nextjs.md)
