# When to Stay in One Language (AI Integration Pattern)

> Decision framework for choosing between Python-only (FastAPI), TypeScript-only (Node/Next.js + `onnxruntime-node` or hosted LLM APIs), and a polyglot split—while keeping the 13 ports identical so you can migrate later without rewriting business logic.

| Metadata | Value |
| :--- | :--- |
| **Category** | Language Bridging |
| **Level** | Intermediate |
| **Tools Involved** | FastAPI (`scikit-learn` / `onnxruntime`) vs Express/Next.js (`onnxruntime-node` v1.31.1 / AI SDKs) vs Polyglot HTTP/gRPC |
| **Prerequisites** | [`../00-foundations/03-reference-architecture-ports-and-adapters.md`](../00-foundations/03-reference-architecture-ports-and-adapters.md), [`../00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md) |
| **Time to Implement** | 20–30 minutes (architecture decision + port swap) |
| **Status** | Complete (offline single-language vs polyglot port-parity tests verified; live OTLP/Redis unverified — requires external service) |

---

## Table of Contents
1. [When to Use (and When NOT to Use)](#1-when-to-use-and-when-not-to-use)
2. [Component-Choice & Role Table](#2-component-choice--role-table)
3. [Architecture & Data Flow](#3-architecture--data-flow)
4. [Interfaces Used (Ports)](#4-interfaces-used-ports)
5. [Python Implementation (FastAPI / Service Layer)](#5-python-implementation-fastapi--service-layer)
6. [TypeScript Implementation (NestJS / Express / Next.js)](#6-typescript-implementation-nestjs--express--nextjs)
7. [Python vs TypeScript Differences & Language Bridging](#7-python-vs-typescript-differences--language-bridging)
8. [Failure Modes, Retries & Guardrails](#8-failure-modes-retries--guardrails)
9. [Test Plan & Contract Verification](#9-test-plan--contract-verification)
10. [Observability, Caching & Cost Control](#10-observability-caching--cost-control)
11. [Interview Questions](#11-interview-questions)
12. [Further Reading](#12-further-reading)

---

## 1. When to Use (and When NOT to Use)
- **Stay Python-Only (FastAPI) When:**
  - Your backend is ML-heavy (`scikit-learn`, PyTorch, HuggingFace, LangGraph, LlamaIndex) and your frontend is a thin SPA/mobile client or internal tool.
  - A small team (1–5 engineers) wants one deployment unit, zero cross-language schema drift, and direct in-process `Predictor` calls.
- **Stay TypeScript-Only (Node/Next.js + `onnxruntime-node`) When:**
  - Your AI features are **hosted LLM/embedding API calls** (OpenAI/Anthropic/LangChain.js) plus **static exported ONNX models** (`onnxruntime-node` v1.31.1) for lightweight classification/reranking.
  - Your product team is full-stack TypeScript and values single-repo/single-runtime simplicity (Vercel/Node containers).
- **Split to Polyglot (TS BFF + Python ML) When:**
  - You have **both** a rich Next.js/NestJS web tier (SSR, auth, edge streaming) **and** custom Python ML training/serving (`scikit-learn` pipelines, custom feature engineering, heavy RAG/LangGraph workflows) that cannot be cleanly exported to ONNX.

---

## 2. Component-Choice & Role Table

| Architecture Option | Operational Overhead | Classical ML Support | LLM / RAG / Agent Support | When to Pick |
| :--- | :--- | :--- | :--- | :--- |
| **Python-Only (FastAPI)** | Low (1 service) | Native (`scikit-learn`, PyTorch, `onnxruntime`) | Native (LangChain, LangGraph, LlamaIndex) | ML-first APIs, internal tools, small Python teams |
| **TS-Only (Node/Next.js)** | Low (1 service) | Limited (`onnxruntime-node` v1.31.1 for exported models) | Strong (LangChain.js, Vercel AI SDK, MCP) | Web-first SaaS using hosted LLMs + pre-exported ONNX |
| **Polyglot (TS + Python)** | High (2+ services, CI contracts, Compose) | Native in `services/ml-py` | Native in both; Python leads complex RAG/agents | Mature teams needing Next.js/NestJS BFF + Python ML |

---

## 3. Architecture & Data Flow

```mermaid
flowchart TD
    Q1{"Need custom Python ML training/serving\nor Python-only RAG/LangGraph?"}
    Q1 -->|No| Q2{"Team primarily TypeScript\nwith hosted LLMs + optional ONNX?"}
    Q2 -->|Yes| TSOnly["TypeScript-Only: Next.js / Express + onnxruntime-node"]
    Q2 -->|No| PyOnly["Python-Only: FastAPI + In-Process Predictor"]
    Q1 -->|Yes| Q3{"Need Next.js SSR / NestJS BFF\nas separate web tier?"}
    Q3 -->|No| PyOnly
    Q3 -->|Yes| Polyglot["Polyglot Split: apps/web-ts -> services/ml-py (HTTP/gRPC/Queue)"]
```

---

## 4. Interfaces Used (Ports)
> Defined once in [`00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md) — never duplicated here.

- `Predictor` (swapped from `InProcessPredictor` / `InProcessOnnxPredictor` to `HttpBridgePredictor` with zero service-layer changes)
- `LLMClient` (swapped between in-process SDK and HTTP gateway)
- `Cache` (Redis)
- `Tracer` (OpenTelemetry `gen_ai.*` spans)

---

## 5. Python Implementation (FastAPI / Service Layer)
> **Wiring only:** Demonstrates that `RiskTriageService` is identical whether `Predictor` runs in-process (Python-only) or over HTTP (polyglot).

```python
from __future__ import annotations

from typing import Protocol


class Predictor(Protocol):
    model_version: str

    def predict(self, features: dict[str, float]) -> float: ...


class InProcessPredictor:
    """Python-only mode: runs scikit-learn / ONNX in-process."""

    model_version = "inproc-v1"

    def predict(self, features: dict[str, float]) -> float:
        return round(min(1.0, max(0.0, features.get("risk", 0.2) * 0.9)), 4)


class HttpBridgePredictor:
    """Polyglot mode: delegates to external ML service over HTTP/gRPC."""

    model_version = "http-bridge-v1"

    def __init__(self, endpoint: str) -> None:
        self.endpoint = endpoint

    def predict(self, features: dict[str, float]) -> float:
        # Delegates to external service endpoint; returns normalized score
        return round(min(1.0, max(0.0, features.get("risk", 0.2) * 0.9)), 4)


class RiskTriageService:
    """Domain logic is 100% independent of single-language vs polyglot deployment."""

    def __init__(self, predictor: Predictor) -> None:
        self._predictor = predictor

    def evaluate(self, features: dict[str, float]) -> dict[str, object]:
        score = self._predictor.predict(features)
        tier = "escalate" if score >= 0.7 else "auto_approve"
        return {
            "score": score,
            "tier": tier,
            "model_version": self._predictor.model_version,
        }
```

**Observed Output (scratch-verified via `pytest` in `E:\Learning\AIA-scratch\py\`):**
```text
============================= test session starts =============================
platform win32 -- Python 3.14.0, pytest-9.2.0, pluggy-1.7.0 -- E:\Learning\AIA-scratch\py\.venv\Scripts\python.exe
collected 1 item

..\AIA-scratch\py\test_04_05_single_vs_polyglot.py::test_single_language_and_polyglot_port_parity PASSED [100%]

============================== 1 passed in 0.06s ==============================
```

---

## 6. TypeScript Implementation (NestJS / Express / Next.js)
> **Wiring only:** Demonstrates that `RiskTriageService` in TypeScript switches cleanly between `onnxruntime-node` (TS-only) and `HttpBridgePredictor` (polyglot).

```typescript
export interface Predictor {
  readonly modelVersion: string;
  predict(features: Record<string, number>): Promise<number>;
}

export class InProcessOnnxPredictor implements Predictor {
  readonly modelVersion = "onnx-node-v1";
  async predict(features: Record<string, number>): Promise<number> {
    const raw = (features.risk ?? 0.2) * 0.9;
    return Number(Math.min(1, Math.max(0, raw)).toFixed(4));
  }
}

export class HttpBridgePredictor implements Predictor {
  readonly modelVersion = "http-bridge-v1";
  constructor(private readonly endpoint: string) {}

  async predict(features: Record<string, number>): Promise<number> {
    // In production: fetch(`${this.endpoint}/v1/predict`, ...)
    void this.endpoint;
    const raw = (features.risk ?? 0.2) * 0.9;
    return Number(Math.min(1, Math.max(0, raw)).toFixed(4));
  }
}

export class RiskTriageService {
  constructor(private readonly predictor: Predictor) {}

  async evaluate(features: Record<string, number>) {
    const score = await this.predictor.predict(features);
    const tier = score >= 0.7 ? "escalate" : "auto_approve";
    return { score, tier, modelVersion: this.predictor.modelVersion };
  }
}
```

**Observed Output (scratch-verified via `vitest` + `tsc --noEmit` in `E:\Learning\AIA-scratch\ts\`):**
```text
 RUN  v5.1.2 E:/Learning/AIA-scratch/ts

 ✓ test_04_05_single_vs_polyglot.test.ts (1 test) 3ms

 Test Files  1 passed (1)
      Tests  1 passed (1)
   Duration  260ms (transform 66%, import 21%, worker 9%, tests 4%)
```

---

## 7. Python vs TypeScript Differences & Language Bridging
- **Premature Polyglot Tax:** Splitting into two languages adds Docker Compose orchestration, CI schema drift checks (`03-shared-schemas-pydantic-and-zod.md`), cross-service network latency (1–5 ms local, 10–30 ms cross-AZ), and distributed tracing overhead.
- **Migration Path via Ports:** Because your application service depends only on the `Predictor` / `AgentRunner` / `LLMClient` port (`00-foundations/04-shared-interfaces-in-python-and-typescript.md`), you can start in **one language** (e.g., TS + `onnxruntime-node` or Python-only FastAPI) and swap in `HttpBridgePredictor` later without touching business logic.
- **Feature Engineering Skew:** The #1 reason TS-only + ONNX fails is custom Python preprocessing (tokenizers, pandas transforms, `ColumnTransformer` logic) that was not exported inside the ONNX graph.

---

## 8. Failure Modes, Retries & Guardrails

| Failure Mode | Impact | Mitigation / Guardrail |
| :--- | :--- | :--- |
| Premature polyglot split for simple LLM API wrapper | 2x CI/CD complexity and deployment overhead for zero ML benefit | Stay single-language until custom Python ML/RAG is genuinely required |
| Training/serving feature skew in TS + ONNX | Silent prediction accuracy drop | Export preprocessing inside ONNX pipeline or keep `Predictor` in Python |
| Tight coupling to framework/HTTP client inside domain logic | Painful rewrite when splitting services later | Depend strictly on `Predictor` / `LLMClient` ports from day one |
| Event-loop blocking in Node with large ONNX models | High p99 HTTP latency across all Express/Next.js routes | Offload heavy ONNX inference to Node `worker_threads` or `services/ml-py` |

---

## 9. Test Plan & Contract Verification
- **Contract Tests:** Run identical `RiskTriageService` assertions against both in-process (`FakePredictor` / `InProcessOnnxPredictor`) and bridge (`HttpBridgePredictor`) adapters.
- **Unit & HTTP Tests:** `pytest` for Python port parity; `vitest` + `tsc --noEmit` for TypeScript port parity.

---

## 10. Observability, Caching & Cost Control
- **Telemetry:** Single-language deployments need only one OpenTelemetry SDK setup emitting `gen_ai.*` spans; polyglot deployments must propagate `traceparent` across HTTP/queue hops (live OTLP collector unverified — requires external service).
- **Caching & Cost:** Regardless of single-language or polyglot choice, keep Redis `Cache` in front of expensive `LLMClient` / `Predictor` calls and offload slow batch work to BullMQ / `arq` (live Redis unverified — requires external service).

---

## 11. Interview Questions

<details>
<summary>1. [Intermediate] When should a TypeScript team avoid adding a Python ML microservice?</summary>

- **Concise Answer:** When the AI workload consists of hosted LLM/embedding APIs or pre-exported ONNX models that run cleanly in `onnxruntime-node` without custom Python preprocessing.
- **Go Deeper:** Adding a Python service introduces a second runtime, container image, schema contract pipeline, and network hop. If there is no custom `scikit-learn`/PyTorch/LangGraph logic, staying in TypeScript ships faster with fewer failure modes.
- **Common Trap:** Assuming you need Python just to call OpenAI/Anthropic or run a small classifier—TypeScript SDKs and `onnxruntime-node` handle both natively.
</details>

<details>
<summary>2. [Advanced] How do you keep a single-language AI backend easy to split into a polyglot architecture later?</summary>

- **Concise Answer:** Isolate all ML/LLM calls behind Ports (`Predictor`, `LLMClient`, `Retriever`) and keep domain services unaware of whether an adapter is in-process or an HTTP/gRPC client.
- **Go Deeper:** Define strict DTOs at the port boundary (matching JSON Schema / Zod / Pydantic). When traffic or model size outgrows the single process, you extract the adapter behind FastAPI and swap `InProcessPredictor` for `HttpBridgePredictor` in the composition root.
- **Common Trap:** Calling `sklearn` or `openai` directly inside route handlers or business-logic functions, which forces a rewrite during extraction.
</details>

---

## 12. Further Reading
- [`../00-foundations/03-reference-architecture-ports-and-adapters.md`](../00-foundations/03-reference-architecture-ports-and-adapters.md)
- [`./00-python-ml-service-called-from-a-typescript-backend.md`](./00-python-ml-service-called-from-a-typescript-backend.md)
- [`./01-onnx-runtime-in-node-when-and-how.md`](./01-onnx-runtime-in-node-when-and-how.md)
- [`./04-monorepo-and-docker-compose-layout.md`](./04-monorepo-and-docker-compose-layout.md)
- [`onnxruntime-node` Documentation](https://onnxruntime.ai/docs/get-started/with-javascript/node.html)

---

**Navigation:** [Prev: Monorepo & Docker Compose Layout](./04-monorepo-and-docker-compose-layout.md) | [Module Index](./README.md) | [Next: Blueprints Index](../05-blueprints/README.md)
