# Bounded Multi-Step Research Assistant (Production Pattern Recipe)

> Multi-step research agent built with `create_agent` / `createAgent` and `ModelCallLimitMiddleware` / `ToolCallLimitMiddleware` to guarantee bounded token spend and deterministic termination.

| Metadata | Value |
| :--- | :--- |
| **Track** | langchain |
| **Level** | Intermediate |
| **Prerequisites** | [`../03-agents-and-tools/01-agents-with-the-current-constructor.md`](../03-agents-and-tools/01-agents-with-the-current-constructor.md), [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md) |
| **Time to Implement** | 20–30 minutes |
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
- **Scenario:** A research assistant searches internal notes and external sources iteratively to compile a brief, but must never enter an infinite search loop or exceed per-request latency/cost budgets.
- **Success Criteria:**
  - Hard cap on model calls (`run_limit=4` / `runLimit: 4`) and tool calls (`run_limit=3` / `runLimit: 3`) enforced via middleware.
  - Graceful `"end"` / `"continue"` exit behavior when limits are reached so the user still receives a partial synthesis.

---

## 2. Architecture Diagram

```mermaid
flowchart LR
    Topic[Research Topic] --> Agent[create_agent / createAgent]
    Agent --> Limits{Model & Tool Call Limits}
    Limits -->|Within Budget| Search[search_notes Tool]
    Search --> Cache[(Redis Search Cache)]
    Search --> Agent
    Limits -->|Limit Reached| Brief[Synthesized Brief]
```

---

## 3. Components & Interfaces Used
- **Shared Setup:** [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).
- **Interfaces:** `ModelCallLimitMiddleware` / `modelCallLimitMiddleware`, `ToolCallLimitMiddleware` / `toolCallLimitMiddleware`.

---

## 4. Step-by-Step Implementation

### Step 1: Python Implementation (`ModelCallLimitMiddleware` + `ToolCallLimitMiddleware`)

```python
from langchain.agents import create_agent
from langchain.agents.middleware import ModelCallLimitMiddleware, ToolCallLimitMiddleware
from langchain_core.messages import HumanMessage
from langchain_core.tools import tool


@tool
def search_notes(topic: str) -> str:
    """Search internal research notes."""
    return f"Finding for {topic}: LangChain v1 uses create_agent and middleware."


def run_research(model: object, topic: str) -> str:
    agent = create_agent(
        model=model,
        tools=[search_notes],
        middleware=[
            ModelCallLimitMiddleware(run_limit=4, exit_behavior="end"),
            ToolCallLimitMiddleware(run_limit=3, exit_behavior="continue"),
        ],
    )
    out = agent.invoke({"messages": [HumanMessage(content=topic)]})
    return str(out["messages"][-1].content)
```

### Step 2: TypeScript Implementation (`modelCallLimitMiddleware` + `toolCallLimitMiddleware`)

```typescript
import {
  createAgent,
  modelCallLimitMiddleware,
  tool,
  toolCallLimitMiddleware,
} from "langchain";
import type { BaseChatModel } from "@langchain/core/language_models/chat_models";
import { HumanMessage } from "@langchain/core/messages";
import { z } from "zod";

const searchNotes = tool(
  async ({ topic }) =>
    `Finding for ${topic}: LangChain v1 uses createAgent and middleware.`,
  {
    name: "search_notes",
    description: "Search internal research notes.",
    schema: z.object({ topic: z.string() }),
  }
);

export async function runResearch(model: BaseChatModel, topic: string) {
  const agent = createAgent({
    model,
    tools: [searchNotes],
    middleware: [
      modelCallLimitMiddleware({ runLimit: 4, exitBehavior: "end" }),
      toolCallLimitMiddleware({ runLimit: 3, exitBehavior: "continue" }),
    ],
  });
  const out = await agent.invoke({ messages: [new HumanMessage(topic)] });
  return out.messages.at(-1)?.content;
}
```

---

## 5. Verification & Expected Output

**Observed Output (Python `3.14.0` + `langchain 1.6.0`, scratch-verified offline):**
```text
=== Recipe 03: Research Assistant ===
Research brief: Brief: LangChain v1 standardizes on create_agent and composable middleware.
```

**Observed Output (TypeScript `vitest` on Node `v24.11.1`, scratch-verified offline):**
```text
ts_03_brief: Summarize LangChain v1 architecture-Summarize LangChain v1 architecture-Finding for LangChain v1: LangChain v1 uses createAgent and middleware.
```

---

## 6. Failure Modes, Retries & Fallbacks

| Failure Mode | Impact | Mitigation |
| :--- | :--- | :--- |
| **Unbounded tool-call loop** | Token/latency spike until `GraphRecursionError` | Combine `ModelCallLimitMiddleware` (`exit_behavior="end"`) + `ToolCallLimitMiddleware` |
| **Repeated identical search queries** | Wasted tool calls | Deduplicate `(tool_name, args_hash)` in a Redis short-TTL cache or tool wrapper |
| **Search API timeout** | Agent stalls or aborts | Set per-tool HTTP timeout and return a structured `"source unavailable"` string |

---

## 7. Performance, Cost & Caching
- **Caching:** Cache external search results (`search:{sha256(query)}`) in Redis so multi-user research sessions reuse recent lookups.
- **Queues:** For deep background research (>30s), enqueue the job on a Redis worker queue and notify the client via webhook/SSE when complete.

---

## 8. Related Recipes & Further Reading
- [Python LangChain Docs](https://python.langchain.com/docs/introduction/)
- [TypeScript LangChain Docs](https://js.langchain.com/docs/introduction/)
- Prev: [02-support-ticket-triage.md](./02-support-ticket-triage.md) | Next: [04-structured-extraction-pipeline.md](./04-structured-extraction-pipeline.md)

---

**Navigation:** [Prev: Support Ticket Triage](./02-support-ticket-triage.md) | [Module Index](./README.md) | [Next: Structured Extraction Pipeline](./04-structured-extraction-pipeline.md)
