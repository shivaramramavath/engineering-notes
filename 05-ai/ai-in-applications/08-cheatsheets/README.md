# Module 08: Cheatsheets (`08-cheatsheets/`)

> High-density, production-ready quick references for tool selection, the 13 shared application ports, Python-vs-TypeScript bridging, Redis cache/queue recipes, SSE streaming headers, OpenTelemetry `gen_ai.*` attributes, and OWASP `LLM01:2026` / `LLM03:2026` deployment checklists.

---

## Prerequisites & Deep-Dive Links

Use these cheatsheets as a fast lookup; jump to the full notes when you need runnable implementations, contract tests, or failure-mode walkthroughs:

- **Foundations & 13 Ports:** [`../00-foundations/README.md`](../00-foundations/README.md) ([`04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md))
- **Integration Concerns:** [`../03-integration-concerns/README.md`](../03-integration-concerns/README.md) (queues, caching, OTel, security)
- **Language Bridging:** [`../04-language-bridging/README.md`](../04-language-bridging/README.md) (HTTP/gRPC/Redis/ONNX)
- **Tool Tracks (Fundamentals):**
  - Classical ML & `ml_toolkit`: [`../../machine-learning/README.md`](../../machine-learning/README.md)
  - LangChain v1.x: [`../../langchain/README.md`](../../langchain/README.md)
  - LangGraph v1.x: [`../../langgraph/README.md`](../../langgraph/README.md)
  - LlamaIndex: [`../../llamaindex/README.md`](../../llamaindex/README.md)
- **Track Conventions & Verified Facts:** [`../AIA_CONVENTIONS.md`](../AIA_CONVENTIONS.md) | [`../AIA_FACTS.md`](../AIA_FACTS.md)

---

## Module Index (`00`–`01`)

| # | Cheatsheet | What It Covers | Link |
| :-: | :--- | :--- | :--- |
| **00** | **Tool Selection & 13-Port Interfaces** | Decision matrix (`ml_toolkit`, LangChain, LangGraph, LlamaIndex, rules), complete 13-port Python/TS quick reference, and Python-vs-TS bridging chooser (`HTTP` vs `gRPC` vs `Redis Queue` vs `onnxruntime-node`) | [`00-tool-selection-and-interfaces-cheatsheet.md`](./00-tool-selection-and-interfaces-cheatsheet.md) |
| **01** | **Queues, Caches & Deployment Checklists** | Redis cache key & TTL recipes, `BullMQ` / `arq` / `Celery` queue & `traceparent` recipes, SSE headers (FastAPI/Express/NestJS/Next.js), OTel `gen_ai.*` attributes, and OWASP `LLM01:2026` / `LLM03:2026` checklist | [`01-queues-caches-and-deployment-checklists.md`](./01-queues-caches-and-deployment-checklists.md) |

---

**Navigation:** [Prev: Module 07 Interview](../07-interview/README.md) | [First Cheatsheet: Tool Selection & Interfaces](./00-tool-selection-and-interfaces-cheatsheet.md) | [Next: Track Home](../README.md)
