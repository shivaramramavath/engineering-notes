# Serving with FastAPI (Architecture & Backend Pointer)

> Define the clean boundary between ML artifact engineering (`05-ai/machine-learning/`) and production HTTP serving (`03-backend/fastapi/16-ai-and-ml-serving/`): lifespan model loading, Redis response caching, and Redis-backed async scoring queues.

| Metadata | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Prerequisites** | [00: Saving and Loading Safely](./00-saving-and-loading-safely.md), [01: ONNX Export](./01-onnx-export.md) |
| **Time to Read** | 12 minutes |
| **Status** | Complete |
| **Version Baseline** | Python 3.14.0, FastAPI + Redis architecture (cross-linked to `03-backend/fastapi/16-ai-and-ml-serving/`) |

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
- **Definition:** Online ML serving wraps a serialized model artifact (`.joblib` via `ml_toolkit/persist.py` or `.onnx` via `onnxruntime`) inside an HTTP/RPC service that handles request validation, concurrency, caching, health checks, and graceful model swaps.
- **Problem Statement:** Mixing training code, `pandas` experimentation, and HTTP routing in one codebase creates bloated containers, blocks the ASGI event loop during CPU-bound `predict()` calls, and reloads models from disk on every request if done naively.
- **Real-World Relevance:** In this repository, backend serving mechanics live in [`03-backend/fastapi/16-ai-and-ml-serving/README.md`](../../../03-backend/fastapi/16-ai-and-ml-serving/README.md), while `05-ai/machine-learning/` owns the artifact contract, preprocessing invariants, and drift telemetry.

---

## 2. Core Concepts
- **Key Terms & Invariants:**
  - **Architecture Boundary:** The ML pipeline produces an immutable artifact (`model.joblib` or `model.onnx`) + schema/metadata (`ModelMetadata`). The FastAPI service treats that artifact as a read-only dependency loaded at startup.
  - **Lifespan Loading:** FastAPI's `@asynccontextmanager async def lifespan(app)` loads the model into `app.state` **once** before accepting traffic and disposes resources cleanly on shutdown.
  - **Redis Response Caching:** For deterministic scoring endpoints with repeated feature payloads (e.g., credit/fraud checks on the same entity within a short window), hash `(model_version, canonical_features)` as a Redis key with a bounded TTL.
  - **Redis-Backed Async Scoring Queue:** When scoring is heavy (large ensembles, multi-document scoring, or bursty traffic), the API enqueues a job into a Redis-backed queue (ARQ / Celery / RQ) and returns `202 Accepted` + `job_id`, letting background workers score without timing out HTTP clients.
- **Mental Model:** The ML repo builds and certifies the engine; the FastAPI backend is the chassis that manages fuel (Redis cache), traffic lanes (lifespan + worker pool), and overflow parking (async Redis queue).

---

## 3. How It Works Internally
A production FastAPI ML gateway routes fast, cacheable requests synchronously and offloads heavy or bursty scoring to Redis-backed workers.

```mermaid
flowchart LR
    C["Client Request (JSON)"] --> V["Pydantic Schema Validation"]
    V --> RC{"Redis Cache Hit?"}
    RC -- "Yes" --> R1["Return Cached Score"]
    RC -- "No" --> MODE{"Fast Sync or Heavy Job?"}
    MODE -- "Sync (<50ms)" --> INF["app.state.model (Lifespan-Loaded)"]
    INF --> W["Write Redis Cache (TTL) + Emit Telemetry"]
    W --> R2["200 OK Prediction"]
    MODE -- "Async (>50ms)" --> Q["Enqueue to Redis Queue"]
    Q --> R3["202 Accepted + job_id"]
```

1. **Startup:** FastAPI `lifespan` calls `load_artifact(...)` (or creates `ort.InferenceSession`), runs a 1-row warm-up/smoke test, and exposes `/health/ready`.
2. **Sync Path:** Pydantic validates feature types and bounds; Redis is checked for `(model_version, feature_hash)`. On a miss, CPU-bound inference runs in a threadpool (`run_in_threadpool` or `def` route) so the `async` event loop is never blocked.
3. **Async Queue Path:** Heavy jobs push payloads to Redis; dedicated ML workers pull jobs, score, and store results in Redis/Postgres for polling or webhook delivery.

---

## 4. Interfaces & Abstractions
- **ML-Side Contract:**
  - `ml_toolkit/persist.py` (`ModelMetadata`, `load_artifact`) for trusted Python pipelines.
  - `model.onnx` + `ort.InferenceSession` for decoupled/low-latency inference.
- **Backend Serving Modules (Cross-Links):**
  - [`03-backend/fastapi/16-ai-and-ml-serving/README.md`](../../../03-backend/fastapi/16-ai-and-ml-serving/README.md) — Full FastAPI ML serving curriculum.
  - [`01-serving-ml-models-with-fastapi.md`](../../../03-backend/fastapi/16-ai-and-ml-serving/01-serving-ml-models-with-fastapi.md) — REST endpoints & Pydantic validation.
  - [`02-loading-models-at-startup-with-lifespan.md`](../../../03-backend/fastapi/16-ai-and-ml-serving/02-loading-models-at-startup-with-lifespan.md) — Lifespan preloading & readiness probes.
  - [`03-batching-and-concurrency-for-inference.md`](../../../03-backend/fastapi/16-ai-and-ml-serving/03-batching-and-concurrency-for-inference.md) — Micro-batching & threadpool concurrency.
  - [`08-background-inference-jobs.md`](../../../03-backend/fastapi/16-ai-and-ml-serving/08-background-inference-jobs.md) — Redis-backed async scoring queues.
  - [`10-model-versioning-and-deployment.md`](../../../03-backend/fastapi/16-ai-and-ml-serving/10-model-versioning-and-deployment.md) — Shadow/canary routing & zero-downtime swaps.

---

## 5. Minimal Verified Example
> **Setup:** This note defines the architectural boundary; full runnable FastAPI + Redis implementations live in [`03-backend/fastapi/16-ai-and-ml-serving/`](../../../03-backend/fastapi/16-ai-and-ml-serving/README.md). Below is the minimal ML-to-FastAPI boundary contract showing how `ml_toolkit/persist.py` plugs into FastAPI `lifespan`.

```python
# Conceptual boundary contract (see 03-backend/fastapi/16-ai-and-ml-serving/02-loading-models-at-startup-with-lifespan.md)
from contextlib import asynccontextmanager
from ml_toolkit.persist import load_artifact

@asynccontextmanager
async def lifespan(app):
    app.state.model = load_artifact("artifacts/churn_clf-v1.0.0.joblib")
    yield
    app.state.model = None
```

**Observed Output:**
```text
Architecture boundary pattern; full FastAPI server tests live in 03-backend/fastapi/16-ai-and-ml-serving/.
```

---

## 6. Edge Cases & Pitfalls

| Pitfall / Mistake | Why It Happens | Symptom / Failure | Fix |
| :--- | :--- | :--- | :--- |
| **Calling `model.predict()` inside `async def` directly** | `scikit-learn` / `onnxruntime` CPU calls block the single-threaded asyncio event loop | Health checks and unrelated endpoints stall under load | Use `def` endpoints (FastAPI auto-offloads to AnyIO threadpool) or `await run_in_threadpool(...)` |
| **Loading the model inside the route handler** | Calling `load_artifact()` per request | Disk I/O + deserialization adds 50–500 ms per request and leaks memory | Load once in FastAPI `lifespan` into `app.state` |
| **Caching without `model_version` in Redis key** | Keying Redis solely on `hash(features)` | After deploying `v1.1.0`, stale `v1.0.0` predictions are served until TTL expires | Always prefix Redis cache keys with `{model_name}:{model_version}:{feature_hash}` |
| **Synchronous HTTP for 10-second scoring jobs** | Holding HTTP connections open for heavy batch/ensemble scoring | Load balancer 504 Gateway Timeouts and exhausted worker threads | Offload to a Redis-backed async queue and return `202 Accepted` + `job_id` |

---

## 7. Best Practices
- **Separate `/health/live` and `/health/ready`:** Return `200` on `/health/ready` only after `lifespan` has loaded the model and passed a 1-row warm-up inference.
- **Version-Namespace Everything:** Include `model_version` in HTTP response headers (`X-Model-Version`), Redis cache keys, and structured logs.
- **Fail Fast on Schema Mismatch:** Validate feature types, missing required fields, and numeric ranges in Pydantic at the API edge before touching the model.
- **Bound Redis Cache TTL & Memory:** Use `maxmemory-policy allkeys-lru` and explicit TTLs so cached predictions never grow unbounded.

---

## 8. When to Use & Comparison

| Serving Pattern | Best For | Avoid When | Trade-Off |
| :--- | :--- | :--- | :--- |
| **Sync FastAPI + Lifespan** | Real-time single-row / micro-batch scoring (<50 ms) | Multi-second scoring jobs or huge backfills | Lowest latency, but bounded by HTTP timeouts and worker count |
| **FastAPI + Redis Response Cache** | High read-repeatability (same user/item scored repeatedly) | Unique continuous-feature payloads on every request | Sub-millisecond cache hits; requires strict `model_version` key namespacing |
| **FastAPI + Redis Async Queue** | Heavy scoring, variable-length payloads, bursty traffic | Interactive UI requiring <100 ms synchronous response | Resilient to spikes & timeouts; adds queue/worker operational complexity |

---

## 9. Production Notes (Caching, Queues & Observability)
- **Caching:** Store serialized predictions in Redis under `pred:{model_name}:{version}:{sha256(canonical_json)}` with TTL matched to business freshness (e.g., 60s–3600s).
- **Background Work:** Use Redis-backed queues (ARQ/Celery) not only for heavy async scoring, but also for **shadow logging** and **async drift telemetry** so monitoring writes never slow down the critical inference path.
- **Telemetry:** Export per-endpoint latency histograms, cache hit/miss counters, queue depth, and `model_version` tags to Prometheus/OpenTelemetry.

---

## 10. Interview Questions

<details>
<summary>1. [Basic] Why should you load an ML model in FastAPI's `lifespan` instead of on each request or at module import time?</summary>

- **Concise Answer:** Loading per request wastes tens to hundreds of milliseconds on disk I/O and deserialization while risking OOMs. Loading in `lifespan` executes once at server startup, keeps the model in `app.state`, and pairs cleanly with readiness probes and graceful shutdown—unlike module-level globals that break clean test isolation and teardown.
- **Go Deeper:** In multi-worker Gunicorn/Uvicorn deployments, each worker process runs `lifespan` once and holds its own memory-isolated model instance.
- **Common Trap:** Using `@app.on_event("startup")` (deprecated in modern FastAPI) instead of `@asynccontextmanager async def lifespan(app)`.
</details>

<details>
<summary>2. [Intermediate] What happens if you run `sklearn_model.predict(X)` directly inside an `async def predict()` endpoint in FastAPI?</summary>

- **Concise Answer:** Because `scikit-learn` and `onnxruntime` inference are synchronous CPU-bound calls, running them directly inside an `async def` coroutine blocks the entire asyncio event loop for that worker, freezing all concurrent requests and health checks until `predict()` returns.
- **Go Deeper:** Defining the route as a regular `def predict()` lets FastAPI automatically run it in AnyIO's worker threadpool, or you can explicitly `await run_in_threadpool(...)` inside `async def`.
- **Common Trap:** Assuming `async def` automatically makes a Python function non-blocking.
</details>

<details>
<summary>3. [Advanced] How do you prevent stale predictions in Redis when rolling out a new model version?</summary>

- **Concise Answer:** Include the immutable `model_version` (from `ModelMetadata`) directly in the Redis cache key—e.g., `pred:churn:v1.1.0:<feature_hash>`. When `v1.1.0` deploys, it naturally misses `v1.0.0` keys without requiring an expensive `KEYS *` / `FLUSHDB` sweep.
- **Go Deeper:** Old `v1.0.0` keys expire automatically via their TTL, and if you ever need an instant rollback to `v1.0.0`, its warm cache entries are still intact.
- **Common Trap:** Using `FLUSHALL` on deploy, which wipes unrelated session/rate-limit state in Redis and causes a thundering herd on the new model.
</details>

---

## 11. Practice Exercises

<details>
<summary>Exercise 1: Design a Cache Key & Queue Decision Rule</summary>

- **Task:** You serve a fraud-scoring model (`fraud_clf-v2.3.0`) with 15 ms p95 latency for single transactions, plus an endpoint for scoring 50,000-row merchant uploads. Specify: (1) the Redis cache key format for single transactions, and (2) how the 50,000-row endpoint should execute.
- **Solution:**
```text
1. Single transactions: sync `def` endpoint (or `run_in_threadpool`), Redis key `pred:fraud_clf:v2.3.0:{sha256(canonical_features)}` with short TTL (e.g. 60s).
2. 50,000-row uploads: enqueue job metadata/URI to Redis queue, return `202 Accepted` with `job_id`, and let background workers run chunked batch scoring (see 03-batch-scoring.md).
```
</details>

---

## 12. Summary & Cheat Sheet
- **ML repo owns:** Artifacts (`ml_toolkit/persist.py`, `.onnx`), preprocessing invariants, schema, and drift metrics.
- **FastAPI repo owns:** `lifespan` loading, Pydantic validation, threadpool/batching concurrency, Redis caching, and Redis-backed async queues ([`03-backend/fastapi/16-ai-and-ml-serving/`](../../../03-backend/fastapi/16-ai-and-ml-serving/README.md)).
- **Never block the event loop** with synchronous CPU inference inside `async def`.
- **Always namespace Redis cache keys** with `model_version`.

---

## 13. Further Reading
- [FastAPI ML Serving Module (Internal)](../../../03-backend/fastapi/16-ai-and-ml-serving/README.md)
- [FastAPI Lifespan Events Documentation](https://fastapi.tiangolo.com/advanced/events/)
- [Redis Caching Patterns](https://redis.io/docs/latest/develop/use/patterns/)

---

**Navigation:** [Prev: ONNX Export & Runtime](./01-onnx-export.md) | [Module Index](./README.md) | [Next: Batch Scoring](./03-batch-scoring.md)
