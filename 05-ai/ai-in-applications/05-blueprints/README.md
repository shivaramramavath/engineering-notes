# Module 05: End-to-End Blueprints (`05-blueprints/`)

> Seven production-ready **end-to-end application blueprints** (`00`–`06`) combining **FastAPI (Python)** and **Express / NestJS / Next.js (TypeScript)** backends with `ml_toolkit` (`Predictor`), **LangChain**, **LlamaIndex**, **LangGraph**, **Redis** (`Cache` + `BullMQ` / `arq` `Queue`), and **OpenTelemetry `gen_ai.*`** (`Tracer`) via the 13 shared ports.

---

## Prerequisites

Before implementing these blueprints, review the core patterns, integration concerns, and bridging guides:

- **Application Foundations:** [`../00-foundations/README.md`](../00-foundations/README.md) (especially [`04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md) and [`05-fake-adapters-and-contract-tests.md`](../00-foundations/05-fake-adapters-and-contract-tests.md))
- **Combination Patterns:** [`../02-combination-patterns/README.md`](../02-combination-patterns/README.md)
- **Integration Concerns:** [`../03-integration-concerns/README.md`](../03-integration-concerns/README.md)
- **Language Bridging:** [`../04-language-bridging/README.md`](../04-language-bridging/README.md)
- **Track Conventions & Verified Facts:** [`../AIA_CONVENTIONS.md`](../AIA_CONVENTIONS.md) | [`../AIA_FACTS.md`](../AIA_FACTS.md)

---

## Module Index (`00`–`06`)

| # | Blueprint | Primary Stack & Ports | Key SLA / Architectural Focus | Link |
| :-: | :--- | :--- | :--- | :--- |
| **00** | **Customer Support Copilot** | `Predictor` + `Retriever` + `AgentRunner`/`LLMClient` + `Tool` + `Queue` + `Cache` + `Tracer` | ML triage routing, grounded KB RAG, SSE streaming, HITL refunds, async CSAT/audit | [`00-support-copilot.md`](./00-support-copilot.md) |
| **01** | **Internal Knowledge Assistant** | `DocumentStore` + `Queue` + `Embedder` + `VectorStore` + `Retriever` + `Reranker` + `LLMClient` + `Cache` | ACL-filtered hybrid RAG, strict `[doc_id]` citations, async ingestion, semantic/query cache | [`01-internal-knowledge-assistant.md`](./01-internal-knowledge-assistant.md) |
| **02** | **Document Intelligence Service** | `DocumentStore` + `Queue` + `LLMClient` + `FeatureExtractor` + `Predictor` + `Cache` + `Tracer` | `202 Accepted` + `Idempotency-Key`, Redis worker extraction, ML risk scoring, DLQ | [`02-document-intelligence-service.md`](./02-document-intelligence-service.md) |
| **03** | **Analytics & Forecasting Assistant** | `LLMClient` + `Tool` (read-only SQL) + `Predictor` (forecasting) + `Cache` + `Tracer` | Parameterized SQL, Python ML intervals (`p10`/`p50`/`p90`), zero-drift narrative | [`03-analytics-and-forecasting-assistant.md`](./03-analytics-and-forecasting-assistant.md) |
| **04** | **Anomaly Triage Agent** | `Predictor` + `AgentRunner` + `Tool` + `Queue` + `Tracer` | ML anomaly detection triggering bounded LLM triage + HITL remediation approval | [`04-anomaly-triage-agent.md`](./04-anomaly-triage-agent.md) |
| **05** | **Recommendation Assistant** | `Predictor` + `Reranker` + `LLMClient` + `Cache` + `Tracer` | Two-stage candidate generation + constraint-aware LLM reranking & explanations | [`05-recommendation-assistant.md`](./05-recommendation-assistant.md) |
| **06** | **Multi-Tenant AI SaaS Backend** | All 13 Ports (`FastAPI` + `NestJS`/`Next.js` + `Redis` + `Postgres/pgvector`) | End-to-end tenant isolation, per-tenant quotas, `gen_ai.*` billing/tracing, canary rollout | [`06-multi-tenant-ai-saas-backend.md`](./06-multi-tenant-ai-saas-backend.md) |

---

**Navigation:** [Prev: Module 04 Language Bridging](../04-language-bridging/README.md) | [First Blueprint: Support Copilot](./00-support-copilot.md)
