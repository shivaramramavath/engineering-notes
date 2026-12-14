# [Pattern Name] (AI Integration Pattern)

> [One-line summary: what requirement this pattern solves, which tools/ports it wires together, and when to choose it.]

| Metadata | Value |
| :--- | :--- |
| **Category** | [Single-Tool Pattern / Combination Pattern / Integration Concern / Language Bridging] |
| **Level** | [Intermediate / Advanced] |
| **Tools Involved** | [e.g. FastAPI + NestJS/Express + ml_toolkit / LangChain / LangGraph / LlamaIndex / Redis] |
| **Prerequisites** | [Links to `00-foundations` and tool-track notes] |
| **Time to Implement** | [25–40 minutes] |
| **Status** | [Complete / Draft (unverified: <reason>)] |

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
- **Use When:** [Concrete requirement.]
- **Avoid / Simplify When:** [When a simpler tool—e.g. a rule, small ML model, or single SDK call—is cheaper and more reliable.]

---

## 2. Component-Choice & Role Table

| Component / Tool | Role in This Pattern | Why This Tool (Not an Alternative) | Swappable Port |
| :--- | :--- | :--- | :--- |
| **[Tool A]** | ... | ... | `[PortA]` |
| **[Tool B]** | ... | ... | `[PortB]` |
| **Redis** | Cache / Queue | Sub-ms lookup / durable async offload | `Cache` / `Queue` |

---

## 3. Architecture & Data Flow

```mermaid
flowchart LR
    Client --> API[API Layer]
    API --> Service[Application Service]
    Service --> PortA[Port A]
    Service --> PortB[Port B]
    PortA --> AdapterA[Adapter A]
    PortB --> AdapterB[Adapter B]
```

---

## 4. Interfaces Used (Ports)
> Defined once in [`00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md) — never duplicated here.

- `[PortA]`
- `[PortB]`

---

## 5. Python Implementation (FastAPI / Service Layer)
> **Wiring only:** Assumes ports/fakes from `00-foundations/04-shared-interfaces` and `05-fake-adapters`.

```python
# python/service_wiring.py
```

**Observed Output (scratch-verified):**
```text
[Exact HTTP / pytest / contract test output]
```

---

## 6. TypeScript Implementation (NestJS / Express / Next.js)
> **Wiring only:** Assumes ports/fakes from `00-foundations/04-shared-interfaces` and `05-fake-adapters`.

```typescript
// typescript/service_wiring.ts
```

**Observed Output (scratch-verified):**
```text
[Exact Vitest / supertest / tsc output]
```

---

## 7. Python vs TypeScript Differences & Language Bridging
- [Parity notes, e.g., Python ML `Predictor` called over HTTP/gRPC/queue or ONNX Runtime in Node.]

---

## 8. Failure Modes, Retries & Guardrails

| Failure Mode | Impact | Mitigation / Guardrail |
| :--- | :--- | :--- |
| Provider timeout / 429 | ... | Bounded timeout + exponential backoff + fallback adapter |
| Prompt injection / bad schema | ... | Delimiters + Pydantic v2 / Zod validation + least-privilege tools |
| Stale cache / cross-tenant leak | ... | Tenant-prefixed versioned Redis keys |
| Training / serving skew | ... | Shared `ml_toolkit` / ONNX pipeline |

---

## 9. Test Plan & Contract Verification
- **Contract Tests:** Run identical assertions against both `Fake*` and real adapters.
- **Unit & HTTP Tests:** `pytest` + `httpx` (Python); `vitest` + `supertest` (TypeScript).

---

## 10. Observability, Caching & Cost Control
- **Telemetry:** OpenTelemetry `gen_ai.*` spans + `request_id` propagation.
- **Caching & Queues:** Redis cache for deterministic/repeatable lookups; Redis queues (BullMQ / `arq` / Celery) for slow/non-urgent work.

---

## 11. Interview Questions

<details>
<summary>1. [Intermediate] [Question]</summary>

- **Concise Answer:** ...
- **Go Deeper:** ...
- **Common Trap:** ...
</details>

<details>
<summary>2. [Advanced] [Question]</summary>

- **Concise Answer:** ...
- **Go Deeper:** ...
- **Common Trap:** ...
</details>

---

## 12. Further Reading
- [Official Docs / Sibling Track Link](https://example.com)

---

**Navigation:** [Prev: ...](./...) | [Module Index](./README.md) | [Next: ...](./...)
