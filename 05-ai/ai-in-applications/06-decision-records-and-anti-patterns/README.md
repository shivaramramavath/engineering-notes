# Module 06: Decision Records & Anti-Patterns (`06-decision-records-and-anti-patterns/`)

> Architectural Decision Records (ADRs), production anti-patterns with verified fixes, and zero-downtime migration paths for AI-enabled **Python (FastAPI)** and **TypeScript (Express / NestJS / Next.js)** backends built on the 13 shared ports.

---

## Prerequisites

Before reading this module, review the foundations, blueprints, and tool tracks:

- **Application Foundations:** [`../00-foundations/README.md`](../00-foundations/README.md) (especially [`02-ml-vs-llm-vs-rag-vs-agent-decision-guide.md`](../00-foundations/02-ml-vs-llm-vs-rag-vs-agent-decision-guide.md) and [`04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md))
- **End-to-End Blueprints:** [`../05-blueprints/README.md`](../05-blueprints/README.md)
- **Tool Tracks (Fundamentals):**
  - Classical ML & `ml_toolkit`: [`../../machine-learning/README.md`](../../machine-learning/README.md)
  - LangChain v1.x: [`../../langchain/README.md`](../../langchain/README.md)
  - LangGraph v1.x: [`../../langgraph/README.md`](../../langgraph/README.md)
  - LlamaIndex: [`../../llamaindex/README.md`](../../llamaindex/README.md)
- **Track Conventions & Verified Facts:** [`../AIA_CONVENTIONS.md`](../AIA_CONVENTIONS.md) | [`../AIA_FACTS.md`](../AIA_FACTS.md)

---

## Module Index (`00`–`02`)

| # | Note | Focus | Link |
| :-: | :--- | :--- | :--- |
| **00** | **ADR Template & Three Worked Examples** | Standardized AI ADR template + 3 complete ADRs (ML vs LLM routing, Python ML sidecar vs `onnxruntime-node`, LangGraph `StateGraph` + Postgres vs `create_agent` for HITL) | [`00-architecture-decision-record-template-with-three-worked-examples.md`](./00-architecture-decision-record-template-with-three-worked-examples.md) |
| **01** | **Anti-Patterns** | 8 production anti-patterns (LLM for everything, un-evaluated RAG, sync blocking calls, per-request clients, unbounded agent loops, shared tenant caches, training/serving skew, unvalidated tool calls) with naive vs fixed code | [`01-anti-patterns.md`](./01-anti-patterns.md) |
| **02** | **Migration Paths** | Prototype-to-production evolution, swapping frameworks/providers behind the 13 ports, and dual-write / shadow cutover | [`02-migration-paths.md`](./02-migration-paths.md) |

---

**Navigation:** [Prev: Module 05 Blueprints](../05-blueprints/README.md) | [First Note: ADR Template & Three Worked Examples](./00-architecture-decision-record-template-with-three-worked-examples.md)
