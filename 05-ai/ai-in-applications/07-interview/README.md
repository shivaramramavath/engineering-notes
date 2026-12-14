# Module 07: Interview Preparation (`07-interview/`)

> **65 graded `<details>` Q&As** (`[Basic]`, `[Intermediate]`, `[Advanced]`) + **25 rapid-fire one-liners** covering AI-in-applications architecture across **Python (FastAPI)** and **TypeScript (Express / NestJS / Next.js)**, the 13 shared ports, combination architectures, Redis/OTel/OWASP integration concerns, and cross-language bridging.

---

## Prerequisites

Before drilling the interview bank, review the core track modules:

- **Foundations & 13 Ports:** [`../00-foundations/README.md`](../00-foundations/README.md) ([`02-ml-vs-llm-vs-rag-vs-agent-decision-guide.md`](../00-foundations/02-ml-vs-llm-vs-rag-vs-agent-decision-guide.md), [`04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md))
- **Single-Tool & Combination Patterns:** [`../01-single-tool-patterns/README.md`](../01-single-tool-patterns/README.md) | [`../02-combination-patterns/README.md`](../02-combination-patterns/README.md)
- **Integration Concerns & Language Bridging:** [`../03-integration-concerns/README.md`](../03-integration-concerns/README.md) | [`../04-language-bridging/README.md`](../04-language-bridging/README.md)
- **Blueprints & ADRs:** [`../05-blueprints/README.md`](../05-blueprints/README.md) | [`../06-decision-records-and-anti-patterns/README.md`](../06-decision-records-and-anti-patterns/README.md)

---

## Module Index

| # | Note | Focus | Link |
| :-: | :--- | :--- | :--- |
| **00** | **AI in Applications Interview Bank** | 65 graded Q&As across 5 architectural topics + 25 rapid-fire one-liners | [`00-aia-interview-bank.md`](./00-aia-interview-bank.md) |

---

## Topic Coverage

1. **Choosing the Right Tool (Q1–Q13):** `ml_toolkit` / scikit-learn vs LangChain vs LangGraph vs LlamaIndex vs deterministic rules.
2. **Ports, Adapters & Contract Testing (Q14–Q26):** The 13 shared ports, swapping concrete/fake adapters, `pytest` and `vitest` contract suites.
3. **Combination Architectures (Q27–Q39):** LlamaIndex + LangChain RAG, ML router/guardrail in front of LLM, SHAP + LLM explainer, Anomaly detection + HITL triage, Document Intelligence.
4. **Integration Concerns (Q40–Q52):** Redis queues (`BullMQ` / `arq` / `Celery`), 4-layer caching, idempotency, OpenTelemetry `gen_ai.*`, OWASP `LLM01:2026` / `LLM03:2026`, scaling.
5. **Language Bridging & Multi-Tenancy (Q53–Q65):** FastAPI ML sidecar vs `onnxruntime-node`, SSE/WebSocket streaming across FastAPI/Express/NestJS/Next.js, Pydantic + Zod schema parity, tenant isolation.
6. **Rapid-Fire One-Liners (25 Drills):** Crisp architectural recall drills for system-design and senior backend/AI interviews.

---

**Navigation:** [Prev: ../06-decision-records-and-anti-patterns/README.md](../06-decision-records-and-anti-patterns/README.md) | [First Note: AI in Applications Interview Bank](./00-aia-interview-bank.md) | [Next: ../08-cheatsheets/README.md](../08-cheatsheets/README.md)
