# `05-ai/` Learning Roadmap

> Role-based learning paths across `machine-learning/`, `langchain/`, `langgraph/`, and `llamaindex/`, with estimated study times.

---

## Path 1: ML Engineer (Python) — ~35–45 Hours
- **Goal:** Build, evaluate, tune, explain, and serialize tabular/classical ML models cleanly without boilerplate duplication.
- **Prerequisites:** [`01-languages/python/21-data-and-scientific-basics/`](../01-languages/python/21-data-and-scientific-basics/README.md) and [`07-cs-fundamentals/machine-learning-core/`](../07-cs-fundamentals/machine-learning-core/README.md).
- **Sequence:**
  1. [`machine-learning/`](./machine-learning/README.md) — Toolkit notes first (preprocessing, model registry, postprocessing, evaluation, tuning, explainability, saving) (~12h).
  2. [`machine-learning/`](./machine-learning/README.md) — Supervised, unsupervised, and ensemble model cards (~20h).
  3. [`03-backend/fastapi/16-ai-and-ml-serving/`](../03-backend/fastapi/16-ai-and-ml-serving/README.md) — Serving trained artifacts over HTTP/async workers (~8h).

---

## Path 2: LLM-App Builder in Python — ~25–30 Hours
- **Goal:** Build structured, tool-calling, retrieval-augmented LLM applications in Python behind clean `Protocol` boundaries.
- **Prerequisites:** [`01-languages/python/`](../01-languages/python/00-setup/README.md) and [`03-backend/fastapi/`](../03-backend/fastapi/README.md).
- **Sequence:**
  1. [`langchain/`](./langchain/README.md) — Shared setup, runnable chains, structured outputs, tool calling, retrieval, and Redis caching (~14h).
  2. [`llamaindex/`](./llamaindex/README.md) — Document ingestion, indexing, query engines, and retrieval evaluation (~12h).

---

## Path 3: LLM-App Builder in TypeScript — ~25–30 Hours
- **Goal:** Build type-safe LLM applications in Node.js / TypeScript using Zod schemas and swappable `interface` adapters.
- **Prerequisites:** [`01-languages/typescript/`](../01-languages/typescript/README.md).
- **Sequence:**
  1. [`langchain/`](./langchain/README.md) — TypeScript sections: shared setup, Zod structured outputs, tools, streaming, callbacks (~14h).
  2. [`llamaindex/`](./llamaindex/README.md) — TypeScript ingestion/querying and Python-vs-TS parity awareness (~12h).
  3. [`03-backend/nestjs/05-advanced/08-ai-and-llm/`](../03-backend/nestjs/05-advanced/08-ai-and-llm/README.md) — Enterprise NestJS LLM architecture (~6h).

---

## Path 4: Agent Builder (Python or TypeScript) — ~20–25 Hours
- **Goal:** Design stateful, cyclic, human-in-the-loop, and multi-agent workflows with deterministic checkpointing.
- **Prerequisites:** Path 2 or Path 3 (`langchain/` core abstractions).
- **Sequence:**
  1. [`langgraph/`](./langgraph/README.md) — State schemas, nodes/edges, conditional routing, checkpointers, interrupts/HITL, subgraphs, and multi-agent orchestration (~18h).
  2. [`llamaindex/`](./llamaindex/README.md) — Event-driven Workflows and agentic query routing (~6h).
