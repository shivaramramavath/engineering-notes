# Deployment Options for LlamaIndex (Dual-Language Framework Note)

> Production deployment topologies for LlamaIndex: hybrid TypeScript API gateway + Python FastAPI RAG service + Redis-backed ingestion workers, containerization, readiness probes, and graceful shutdown.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LlamaIndex |
| **Level** | Intermediate / Advanced |
| **Prerequisites** | [`./05-serving.md`](./05-serving.md), [`./06-ingestion-workers-with-redis-queues.md`](./06-ingestion-workers-with-redis-queues.md), [`../../../04-devops/docker/README.md`](../../../04-devops/docker/README.md) |
| **Time to Read** | 25–30 minutes |
| **Status** | Complete (readiness probe contract verified offline; Docker container builds & live orchestrators unverified without external container runtime) |
| **Python Baseline** | `llama-index-core >= 0.14.26`, Python 3.12+ |
| **TypeScript Baseline** | `llamaindex ^0.12.1`, Node 22+ LTS, TS 5.x+ |

---

## Table of Contents
1. [Concept & Mental Model](#1-concept--mental-model)
2. [Architecture & Flow](#2-architecture--flow)
3. [Python Implementation](#3-python-implementation)
4. [TypeScript Implementation](#4-typescript-implementation)
5. [Python vs TypeScript Differences & Parity](#5-python-vs-typescript-differences--parity)
6. [Interfaces, Swappability & Caching](#6-interfaces-swappability--caching)
7. [Pitfalls & Best Practices](#7-pitfalls--best-practices)
8. [When to Use (and When NOT to Use)](#8-when-to-use-and-when-not-to-use)
9. [Interview Questions](#9-interview-questions)
10. [Further Reading](#10-further-reading)

---

## 1. Concept & Mental Model
- **What It Is:** Choosing the right process/container topology for LlamaIndex workloads—separating **stateless edge routing** (TS), **latency-sensitive RAG/Workflow serving** (Python FastAPI), and **throughput-bound ingestion** (Python workers + Redis).
- **Why It Exists:**
  1. **Independent Scaling:** Query serving needs low-latency horizontal scaling; ingestion workers need bursty CPU/RAM scaling without starving query pods.
  2. **Honest TS Parity in Production:** Keep Next.js / NestJS / Express at the edge for auth, UI, and BFF logic while running full LlamaIndex Python (`Workflow`, `PropertyGraphIndex`, `BM25Retriever`) in dedicated Python containers.
  3. **Container Lifecycle:** See [`../../../04-devops/docker/README.md`](../../../04-devops/docker/README.md) for multi-stage Docker builds, non-root users, and compose/orchestration basics.

---

## 2. Architecture & Flow

```mermaid
flowchart LR
    Client["Browser / Client"] --> TS["TS API Gateway Container (Next.js / NestJS)"]
    TS -->|"HTTP / SSE"| PyAPI["Python FastAPI RAG Container"]
    TS -->|"Enqueue Job"| Redis["Redis (Cache + Queue)"]
    Redis -->|"Consume"| Worker["Python Ingestion Worker Container"]
    PyAPI -->|"Pre-filtered Query"| VDB["Vector DB (pgvector / Qdrant)"]
    Worker -->|"Upsert Chunks"| VDB
    PyAPI -->|"LLM / Embed"| LLM["External LLM / Embed Provider"]
    Worker -->|"Embed"| LLM
```

---

## 3. Python Implementation
> **Setup:** Production containers must expose `/healthz` (process alive) separately from `/readyz` (index loaded + vector store + Redis reachable) so orchestrators do not route traffic before `Settings` and clients initialize.

```python
from dataclasses import dataclass, field


@dataclass
class ReadinessReport:
    ready: bool
    checks: dict[str, bool] = field(default_factory=dict)


def check_readiness(
    index_loaded: bool, vector_store_ok: bool, redis_ok: bool
) -> ReadinessReport:
    checks = {
        "index_loaded": index_loaded,
        "vector_store": vector_store_ok,
        "redis_queue": redis_ok,
    }
    return ReadinessReport(ready=all(checks.values()), checks=checks)


print("Ready:", check_readiness(True, True, True))
print("Degraded:", check_readiness(True, True, False))
```

**Observed Output (Python, scratch-verified):**
```text
Ready: ReadinessReport(ready=True, checks={'index_loaded': True, 'vector_store': True, 'redis_queue': True})
Degraded: ReadinessReport(ready=False, checks={'index_loaded': True, 'vector_store': True, 'redis_queue': False})
```
*(Docker container build & Kubernetes/ECS probe execution unverified: requires external container runtime.)*

---

## 4. TypeScript Implementation
> **Setup:** The TS API gateway checks downstream Python RAG service + Redis readiness before reporting `ready: true` to the load balancer.

```typescript
interface ReadinessReport {
  ready: boolean;
  checks: Record<string, boolean>;
}

function checkReadiness(
  pythonRagUp: boolean,
  redisUp: boolean,
  vectorDbUp: boolean,
): ReadinessReport {
  const checks = { pythonRagUp, redisUp, vectorDbUp };
  return { ready: Object.values(checks).every(Boolean), checks };
}

console.log("Ready:", JSON.stringify(checkReadiness(true, true, true)));
console.log("Degraded:", JSON.stringify(checkReadiness(true, false, true)));
```

**Observed Output (TypeScript, scratch-verified):**
```text
Ready: {"ready":true,"checks":{"pythonRagUp":true,"redisUp":true,"vectorDbUp":true}}
Degraded: {"ready":false,"checks":{"pythonRagUp":true,"redisUp":false,"vectorDbUp":true}}
```
*(Docker container build & load balancer probe execution unverified: requires external container runtime.)*

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Runtime Footprint** | Larger image if bundling `torch`/local HF models; slim if calling remote LLM/embed APIs | Small Node 22 Alpine/distroless image | Keep Python RAG images slim by using remote embeddings or dedicated GPU/inference sidecars. |
| **Process Model** | `uvicorn` / `gunicorn -k uvicorn.workers.UvicornWorker` | Node.js single-process per container replica | Scale via container replicas rather than oversized multi-worker pods. |
| **Graceful Shutdown** | `SIGTERM` -> FastAPI `lifespan` exit + drain worker tasks | `SIGTERM` -> `server.close()` + drain Redis clients | Set `terminationGracePeriodSeconds` > max workflow timeout (e.g., 60s). |
| **Feature Parity** | Full (hosts RAG, Workflows, and Ingestion Workers) | Gateway / BFF / simple TS `VectorStoreIndex` | Hybrid TS-edge + Python-worker topology is the standard production pattern. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Keep environment config (`MODEL_NAME`, `REDIS_URL`, `VECTOR_DB_URL`, `PYTHON_RAG_URL`) injected via 12-factor environment variables behind a typed config interface—never hardcode model IDs or localhost URLs.
- **Shared Redis Tier:** Both TS gateway and Python services share Redis for response caching and ingestion queues; deploy Redis with persistence (`AOF`) for queues and `maxmemory-policy` tuned for cache keys (or separate Redis instances for cache vs queue).

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Running ingestion workers inside the API container | Both | PDF parsing spikes CPU/RAM and drops live user queries | Split API serving and ingestion workers into separate containers/deployments. |
| Using `/healthz` that always returns `200 OK` as readiness probe | Both | Load balancer sends traffic before index/DB clients connect | Separate liveness (`/healthz`) from readiness (`/readyz`) checking dependencies. |
| Deploying `llamaindex` Python in serverless functions with 10s timeout | Python | Cold starts + multi-step Workflows time out | Use long-lived containers (ECS/Cloud Run/Kubernetes) for Workflows and ingestion. |
| Mixing cache and queue in one Redis with `allkeys-lru` eviction | Both | Redis evicts queued ingestion jobs under memory pressure | Separate cache Redis (`allkeys-lru`) from queue Redis (`noeviction`). |

---

## 8. When to Use (and When NOT to Use)
- **Use Hybrid Multi-Container (TS Gateway + Python RAG + Redis + Worker) When:** Running production multi-tenant RAG with file uploads, Workflows, and TS frontend/API teams.
- **Avoid / Simplify When:** Prototyping or serving a low-traffic internal Python app—a single FastAPI container + managed vector DB is enough until ingestion volume justifies separate workers.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] What is the difference between `/healthz` (liveness) and `/readyz` (readiness) in a LlamaIndex service?</summary>

- **Concise Answer:** `/healthz` confirms the process is alive and not deadlocked; `/readyz` confirms dependencies (index loaded, vector DB, Redis) are reachable so the load balancer can safely send traffic.
- **Go Deeper:** Never call external LLM APIs inside `/healthz` or `/readyz`—a transient OpenAI/Anthropic outage shouldn't cause Kubernetes to restart all your pods in a crash loop.
- **Common Trap:** Calling `llm.complete("ping")` on every readiness probe, burning tokens and triggering cascading restarts.
</details>

<details>
<summary>2. [Intermediate] Why should cache Redis and queue Redis use different eviction policies?</summary>

- **Concise Answer:** Cache Redis should use `allkeys-lru` (evict old cached responses when full), whereas queue Redis must use `noeviction` so pending ingestion jobs are never silently dropped.
- **Go Deeper:** In production, run two separate Redis instances/clusters (or managed services) with distinct persistence (`RDB`/ephemeral for cache, `AOF` for queues).
- **Common Trap:** Sharing one `allkeys-lru` Redis instance for both LLM response caching and BullMQ/ARQ ingestion queues.
</details>

<details>
<summary>3. [Advanced] How do you handle graceful shutdown during a rolling deploy of LlamaIndex Workflow workers?</summary>

- **Concise Answer:** On `SIGTERM`, stop accepting new HTTP requests or dequeuing new Redis jobs, allow in-flight Workflows/jobs to finish up to `terminationGracePeriodSeconds`, then flush telemetry and close DB/Redis pools.
- **Go Deeper:** For long-running Workflows (>60s), checkpoint state to Redis/Postgres so an interrupted worker can resume from the last completed step on another pod.
- **Common Trap:** Killing the container immediately (`SIGKILL`), leaving orphaned Redis consumer-group pending entries (`XPENDING`) until claim timeout.
</details>

---

## 10. Further Reading
- [Docker Fundamentals (`../../../04-devops/docker/README.md`)](../../../04-devops/docker/README.md)
- [LlamaIndex Python Docs — Production Deployment](https://docs.llamaindex.ai/en/stable/)
- [Kubernetes Liveness & Readiness Probes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/)

---

**Navigation:** [Prev: Ingestion Workers with Redis Queues](./06-ingestion-workers-with-redis-queues.md) | [Module Index](./README.md) | [Next: Recipes](../05-recipes/README.md)
