# Workflow-Based Support Agent (Production Pattern Recipe)

> Build an event-driven customer support triage agent (`Workflow` in Python, `@llamaindex/workflow` in TypeScript) that looks up policy docs via RAG, auto-resolves low-risk requests, and pauses for Human-in-the-Loop (HITL) approval on high-value refunds.

| Metadata | Value |
| :--- | :--- |
| **Track** | llamaindex |
| **Level** | Advanced |
| **Prerequisites** | [`../03-agents-and-workflows/02-workflows-events-and-steps.md`](../03-agents-and-workflows/02-workflows-events-and-steps.md), [`../03-agents-and-workflows/04-human-in-the-loop-workflows.md`](../03-agents-and-workflows/04-human-in-the-loop-workflows.md) |
| **Time to Implement** | 30–45 minutes |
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
- **Scenario:** Support tickets under `$100` should auto-resolve using the refund policy index, while tickets over `$100` must escalate to a supervisor before issuing a refund.
- **Success Criteria:**
  - Low-risk ticket (`$40`) completes immediately as `auto_resolved`.
  - High-risk ticket (`$250`) triggers HITL approval without blocking a worker thread.

---

## 2. Architecture Diagram

```mermaid
flowchart LR
    Ticket["StartEvent (ticket_id, amount)"] --> Triage["Triage Step + Policy RAG"]
    Triage -->|"amount <= 100"| Auto["StopEvent (auto_resolved)"]
    Triage -->|"amount > 100"| HITL["InputRequiredEvent / EscalationPort"]
    HITL -->|"Supervisor Decision"| Done["StopEvent (approved / rejected)"]
```

---

## 3. Components & Interfaces Used
- **Shared Setup:** [`../00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md).
- **Python:** `workflows` (`Workflow`, `@step`, `Context.wait_for_event`, `InputRequiredEvent`, `HumanResponseEvent`).
- **TypeScript:** `@llamaindex/workflow` (`createWorkflow`, `workflowEvent`) + `EscalationPort` `interface` (honest parity: `@llamaindex/workflow` uses `createWorkflow` functional handlers and does not ship Python's `InputRequiredEvent` waiter primitive).

---

## 4. Step-by-Step Implementation

### Step 1: Python Implementation
```python
import asyncio
from llama_index.core import Document, Settings, VectorStoreIndex
from llama_index.core.embeddings import MockEmbedding
from llama_index.core.llms import MockLLM
from workflows import Context, Workflow, step
from workflows.events import HumanResponseEvent, InputRequiredEvent, StartEvent, StopEvent

Settings.llm = MockLLM(max_tokens=24)
Settings.embed_model = MockEmbedding(embed_dim=8)


class SupportWorkflow(Workflow):
    def __init__(self, policy_index: VectorStoreIndex, **kwargs: object) -> None:
        super().__init__(**kwargs)
        self._qe = policy_index.as_query_engine(similarity_top_k=1)

    @step
    async def triage(self, ctx: Context, ev: StartEvent) -> StopEvent:
        ticket_id = ev.get("ticket_id", "T-0")
        amount = float(ev.get("refund_amount", 0.0))
        policy = self._qe.query(ev.get("question", "refund policy"))
        if amount > 100.0:
            reply = await ctx.wait_for_event(
                HumanResponseEvent,
                waiter_event=InputRequiredEvent(prefix=f"Approve ${amount:.0f} refund for {ticket_id}?"),
                waiter_id=f"hitl-{ticket_id}",
            )
            decision = "approved" if reply.response.strip().lower() == "yes" else "rejected"
            return StopEvent(result={"ticket_id": ticket_id, "status": decision, "sources": len(policy.source_nodes)})
        return StopEvent(result={"ticket_id": ticket_id, "status": "auto_resolved", "sources": len(policy.source_nodes)})


async def main() -> None:
    policy_index = VectorStoreIndex.from_documents([
        Document(text="Refunds up to $100 are auto-approved; over $100 require supervisor approval.")
    ])
    wf = SupportWorkflow(policy_index=policy_index, timeout=10)
    auto_res = await wf.run(ticket_id="T-101", refund_amount=40.0, question="refund limit")

    handler = wf.run(ticket_id="T-202", refund_amount=250.0, question="refund limit")
    async for ev in handler.stream_events():
        if isinstance(ev, InputRequiredEvent):
            handler.ctx.send_event(HumanResponseEvent(response="yes"))
    hitl_res = await handler
    print("R04_PY_OK:", auto_res["status"], hitl_res["ticket_id"], hitl_res["status"])


asyncio.run(main())
```

### Step 2: TypeScript Implementation
```typescript
import { Document, Settings, VectorStoreIndex } from "llamaindex";
import { createWorkflow, workflowEvent } from "@llamaindex/workflow";
import { FakeEmbedding, FakeLLM } from "./fake_providers.mts";

Settings.llm = new FakeLLM("mock-llm");
Settings.embedModel = new FakeEmbedding(8);

interface EscalationPort {
  requestApproval(ticketId: string, amount: number): Promise<"approved" | "rejected">;
}

const policyIndex = await VectorStoreIndex.fromDocuments([
  new Document({ text: "Refunds up to $100 are auto-approved; over $100 require supervisor approval." }),
]);
const qe = policyIndex.asQueryEngine({ similarityTopK: 1 });
const escalationPort: EscalationPort = {
  async requestApproval(_ticketId: string, _amount: number) { return "approved"; },
};

const startEvent = workflowEvent<{ ticketId: string; refundAmount: number; question: string }>();
const stopEvent = workflowEvent<{ ticketId: string; status: string; sources: number }>();

const wf = createWorkflow();
wf.handle([startEvent], async (_ctx, ev) => {
  const { ticketId, refundAmount, question } = ev.data;
  const policy = await qe.query({ query: question });
  const status =
    refundAmount > 100
      ? await escalationPort.requestApproval(ticketId, refundAmount)
      : "auto_resolved";
  return stopEvent.with({ ticketId, status, sources: policy.sourceNodes?.length ?? 0 });
});

const c1 = wf.createContext();
c1.sendEvent(startEvent.with({ ticketId: "T-101", refundAmount: 40, question: "refund limit" }));
let autoRes = "";
for await (const ev of c1.stream) {
  if (stopEvent.include(ev)) { autoRes = ev.data.status; break; }
}

const c2 = wf.createContext();
c2.sendEvent(startEvent.with({ ticketId: "T-202", refundAmount: 250, question: "refund limit" }));
let hitlRes = { ticketId: "", status: "" };
for await (const ev of c2.stream) {
  if (stopEvent.include(ev)) { hitlRes = ev.data; break; }
}
console.log("R04_TS_OK:", autoRes, hitlRes.ticketId, hitlRes.status);
```

---

## 5. Verification & Expected Output
Verified offline in `E:\Learning\LI-scratch\`:

```text
R04_PY_OK: auto_resolved T-202 approved
R04_TS_OK: auto_resolved T-202 approved
```

---

## 6. Failure Modes, Retries & Fallbacks

| Failure Mode | Impact | Mitigation |
| :--- | :--- | :--- |
| Supervisor never responds to HITL | Workflow times out | Persist `Context` state to Redis and set an SLA escalation timer |
| Unclosed `c1.stream` in TS | Node process hangs (`unsettled top-level await`) | Always `break` out of `for await (const ev of ctx.stream)` on `stopEvent` |
| Policy index unavailable | Triage fails | Fallback to conservative rule (`amount > 0` -> escalate to human) |

---

## 7. Performance, Cost & Caching
- **Caching:** Cache static policy RAG lookups in Redis (`CachePort`) so every ticket triage does not re-embed the same policy query.
- **Queues:** Enqueue long-running HITL webhook notifications and ticket state updates via Redis.

---

## 8. Related Recipes & Further Reading
- [Next Recipe: Citation-First Research Assistant](./05-citation-first-research-assistant.md)
- [Human-in-the-Loop Workflows Note](../03-agents-and-workflows/04-human-in-the-loop-workflows.md)

---

**Navigation:** [Prev: 03 - Ingestion Pipeline Service](./03-ingestion-pipeline-service.md) | [Module Index](./README.md) | [Next: 05 - Citation-First Research Assistant](./05-citation-first-research-assistant.md)
