# Module 05: Production Recipes (`05-recipes/`)

> End-to-end, dual-language (Python + TypeScript) LlamaIndex production recipes—combining RAG, multi-document routing, SQL+docs hybrid querying, idempotent Redis-backed ingestion, HITL support workflows, and citation-verified research assistants.

## Prerequisites

Before starting this module, complete:
- [`../02-rag/README.md`](../02-rag/README.md) (ingestion pipelines, vector stores, retrievers, and evaluation)
- [`../03-agents-and-workflows/README.md`](../03-agents-and-workflows/README.md) (function/query tools, event-driven `Workflow`, and HITL pause/resume)
- [`../00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md) (shared `Settings`, `MockLLM`/`FakeLLM`, and fake embeddings used in all offline-verified recipes)

---

## Recipes Index (`00`–`05`)

| # | Recipe | Pattern & Core Components | TS Parity |
| :--- | :--- | :--- | :--- |
| `00` | [Chat with Your Docs](./00-chat-with-your-docs.md) | `VectorStoreIndex`, `ChatMemoryBuffer`, `as_chat_engine` / `asChatEngine` | Full (`ContextChatEngine` via `asChatEngine`) |
| `01` | [Multi-Document QA Agent](./01-multi-document-qa-agent.md) | Domain-split indexes, `QueryEngineTool`, deterministic/agentic routing | Partial (`QueryEngineTool` supported; `AgentWorkflow` missing upstream—use router/FastAPI edge) |
| `02` | [SQL & Docs Hybrid Assistant](./02-sql-and-docs-hybrid-assistant.md) | Read-only `SqlQueryPort` + `VectorStoreIndex` runbook synthesis | Partial (`SQLDatabase` Python-only; TS uses `SqlQueryPort` `interface` or FastAPI service) |
| `03` | [Ingestion Pipeline Service](./03-ingestion-pipeline-service.md) | `IngestionPipeline`, `DocstoreStrategy.UPSERTS`, `CachePort`, `IngestionQueuePort` | Partial (`DocStoreStrategy.UPSERTS` casing differs; `CachePort`/`IngestionQueuePort` identical) |
| `04` | [Workflow-Based Support Agent](./04-workflow-based-support-agent.md) | `Workflow` / `@llamaindex/workflow`, policy RAG + HITL escalation | Partial (`InputRequiredEvent` Python-native; TS uses `createWorkflow` + `EscalationPort`) |
| `05` | [Citation-First Research Assistant](./05-citation-first-research-assistant.md) | Rich node metadata, `source_nodes` extraction, deterministic citation verifier | Full (node metadata + regex/allowlist verification in both) |

---

## Recipe Progression

```mermaid
flowchart LR
    P["02-rag + 03-agents-and-workflows"] --> R0["00: Chat with Docs"]
    R0 --> R1["01: Multi-Doc QA Agent"]
    R1 --> R2["02: SQL + Docs Hybrid"]
    R2 --> R3["03: Ingestion Service"]
    R3 --> R4["04: Support Workflow (HITL)"]
    R4 --> R5["05: Citation-First Assistant"]
```

---

**Navigation:** [Prev: Production Module](../04-production/README.md) | [LlamaIndex Track](../README.md) | [Next: 00 - Chat with Your Docs](./00-chat-with-your-docs.md)
