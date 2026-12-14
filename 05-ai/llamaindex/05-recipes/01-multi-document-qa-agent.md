# Multi-Document QA Agent (Production Pattern Recipe)

> Route incoming questions across isolated domain indexes (`billing` vs `runbook`) using `QueryEngineTool` so each query retrieves only from the relevant corpus.

| Metadata | Value |
| :--- | :--- |
| **Track** | llamaindex |
| **Level** | Intermediate |
| **Prerequisites** | [`../03-agents-and-workflows/01-query-engine-tools.md`](../03-agents-and-workflows/01-query-engine-tools.md), [`../02-rag/08-sub-question-and-multi-document-agents.md`](../02-rag/08-sub-question-and-multi-document-agents.md) |
| **Time to Implement** | 25–35 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [Problem & Goal](#1-problem--goal)
2. [Architecture Diagram](#2-architecture-diagram)
3. [Components & Interfaces Used](#3-components--interfaces-used)
4. [Step-by-Step Implementation](#4-step-by-step-implementation)
5. [Verification & Expected Output](#5-verification--expected-output)
6. [Failure Modes, Retries & Fallbacks](#6-failure-modes-retries--fallbacks)
7. [Performance, Cost & Caching](#7-performance-cost--caching)
8. [Related Recipes & Further Reading](#8-related-recipes--further-reading)

---

## 1. Problem & Goal
- **Scenario:** Putting billing contracts and SRE incident runbooks into a single flat vector index degrades precision when terms overlap. Splitting them into domain-specific indexes behind `QueryEngineTool` lets an agent or router select the right corpus.
- **Success Criteria:**
  - Zero cross-corpus noise for single-domain queries.
  - Honest TS parity: `QueryEngineTool` works in both Python and TypeScript; for multi-agent `AgentWorkflow` handoffs, TS delegates to a Python FastAPI service or uses a deterministic/LLM router.

---

## 2. Architecture Diagram

```mermaid
flowchart LR
    Q["User Question"] --> Router["Router / Agent (QueryEngineTool selector)"]
    Router -->|"billing_qa"| B["Billing VectorStoreIndex"]
    Router -->|"runbook_qa"| R["Runbook VectorStoreIndex"]
    B --> Out["Synthesized Answer + Sources"]
    R --> Out
```

---

## 3. Components & Interfaces Used
- **Shared Setup:** [`../00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md).
- **Python:** `QueryEngineTool.from_defaults(...)` wrapping separate `VectorStoreIndex` instances.
- **TypeScript:** `QueryEngineTool` from `llamaindex` with `metadata: { name, description }`. (Note: `AgentWorkflow` and `SubQuestionQueryEngine` are absent in archived `LlamaIndexTS`, so TS uses `QueryEngineTool` routing or calls a Python FastAPI endpoint.)

---

## 4. Step-by-Step Implementation

### Step 1: Python Implementation
```python
from llama_index.core import Document, Settings, VectorStoreIndex
from llama_index.core.embeddings import MockEmbedding
from llama_index.core.llms import MockLLM
from llama_index.core.tools import QueryEngineTool

Settings.llm = MockLLM(max_tokens=24)
Settings.embed_model = MockEmbedding(embed_dim=8)

billing_index = VectorStoreIndex.from_documents([
    Document(
        text="Enterprise invoices are net-30 and support ACH or wire transfer.",
        metadata={"domain": "billing", "doc_id": "bill-01"},
    )
])
runbook_index = VectorStoreIndex.from_documents([
    Document(
        text="If Redis latency exceeds 20ms, check eviction rate and maxmemory.",
        metadata={"domain": "runbook", "doc_id": "ops-01"},
    )
])

tools = {
    "billing": QueryEngineTool.from_defaults(
        query_engine=billing_index.as_query_engine(similarity_top_k=1),
        name="billing_qa",
        description="Answers invoice, payment, and contract billing questions.",
    ),
    "runbook": QueryEngineTool.from_defaults(
        query_engine=runbook_index.as_query_engine(similarity_top_k=1),
        name="runbook_qa",
        description="Answers incident response, Redis, and SLO runbook questions.",
    ),
}

def route_query(question: str) -> tuple[str, str, int]:
    # Swap this deterministic guard for RouterQueryEngine / FunctionAgent in production
    key = "billing" if any(k in question.lower() for k in ("invoice", "ach", "net-30")) else "runbook"
    tool_output = tools[key].call(question)
    return key, tool_output.content, len(tool_output.raw_output.source_nodes)

route1, ans1, n1 = route_query("What are the invoice payment terms?")
route2, ans2, n2 = route_query("How do we debug high Redis latency?")
print("R01_PY_OK:", route1, n1, route2, n2, "ans1_len=", len(ans1), "ans2_len=", len(ans2))
```

### Step 2: TypeScript Implementation
```typescript
import { Document, QueryEngineTool, Settings, VectorStoreIndex } from "llamaindex";
import { FakeEmbedding, FakeLLM } from "./fake_providers.mts";

Settings.llm = new FakeLLM("mock-llm");
Settings.embedModel = new FakeEmbedding(8);

const billingIndex = await VectorStoreIndex.fromDocuments([
  new Document({
    text: "Enterprise invoices are net-30 and support ACH or wire transfer.",
    metadata: { domain: "billing", docId: "bill-01" },
  }),
]);
const runbookIndex = await VectorStoreIndex.fromDocuments([
  new Document({
    text: "If Redis latency exceeds 20ms, check eviction rate and maxmemory.",
    metadata: { domain: "runbook", docId: "ops-01" },
  }),
]);

const tools = {
  billing: new QueryEngineTool({
    queryEngine: billingIndex.asQueryEngine({ similarityTopK: 1 }),
    metadata: {
      name: "billing_qa",
      description: "Answers invoice, payment, and contract billing questions.",
    },
  }),
  runbook: new QueryEngineTool({
    queryEngine: runbookIndex.asQueryEngine({ similarityTopK: 1 }),
    metadata: {
      name: "runbook_qa",
      description: "Answers incident response, Redis, and SLO runbook questions.",
    },
  }),
};

async function routeQuery(question: string) {
  const key = /invoice|ach|net-30/i.test(question) ? "billing" : "runbook";
  const ans = await tools[key].call({ query: question });
  return { key, ansLen: String(ans).length };
}

const res1 = await routeQuery("What are the invoice payment terms?");
const res2 = await routeQuery("How do we debug high Redis latency?");
console.log("R01_TS_OK:", res1.key, res1.ansLen, res2.key, res2.ansLen);
```

---

## 5. Verification & Expected Output
Verified offline in `E:\Learning\LI-scratch\`:

```text
R01_PY_OK: billing 1 runbook 1 ans1_len= 119 ans2_len= 119
R01_TS_OK: billing 15 runbook 15
```

---

## 6. Failure Modes, Retries & Fallbacks

| Failure Mode | Impact | Mitigation |
| :--- | :--- | :--- |
| Overlapping tool descriptions | Router picks wrong index | Write mutually exclusive `description` strings with concrete examples |
| Multi-domain question (`billing` + `runbook`) | Single-tool router misses half the answer | Use `SubQuestionQueryEngine` in Python (or fan-out `Promise.all` in TS) |
| Tool timeout on large index | Agent hangs | Set per-tool timeouts and return a partial-answer fallback |

---

## 7. Performance, Cost & Caching
- **Caching:** Cache routing decisions (`sha256(question) -> tool_name`) in Redis so repeated FAQ classifications skip an extra LLM selector call.
- **Queues:** Log low-confidence routing decisions to a Redis queue for offline prompt/description tuning.

---

## 8. Related Recipes & Further Reading
- [Next Recipe: SQL & Docs Hybrid Assistant](./02-sql-and-docs-hybrid-assistant.md)
- [QueryEngineTool Note](../03-agents-and-workflows/01-query-engine-tools.md)

---

**Navigation:** [Prev: 00 - Chat with Your Docs](./00-chat-with-your-docs.md) | [Module Index](./README.md) | [Next: 02 - SQL & Docs Hybrid Assistant](./02-sql-and-docs-hybrid-assistant.md)
