# Streaming Chat API with Thread Memory (Production Pattern Recipe)

> Multi-turn conversational endpoint streaming token chunks (`stream_mode="messages"`) while persisting per-user history via `thread_id` and LangGraph checkpointers.

| Metadata | Value |
| :--- | :--- |
| **Track** | langchain |
| **Level** | Intermediate |
| **Prerequisites** | [`../04-memory/README.md`](../04-memory/README.md), [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md) |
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
- **Scenario:** A web chat backend (SSE / WebSockets) must stream tokens to the browser immediately while remembering earlier turns for each `thread_id`.
- **Success Criteria:**
  - First token emitted via async `astream` / `stream` with `stream_mode="messages"` / `streamMode: "messages"`.
  - Follow-up turns on the same `thread_id` automatically include prior messages from the checkpointer.

---

## 2. Architecture Diagram

```mermaid
sequenceDiagram
    participant Client as Browser (SSE)
    participant API as Chat API Handler
    participant Agent as create_agent + Checkpointer
    participant Redis as Redis / Postgres Store

    Client->>API: POST /chat (thread_id, message)
    API->>Agent: astream(..., stream_mode="messages")
    Agent->>Redis: Load thread_id state
    loop Token Chunks
        Agent-->>API: (AIMessageChunk, metadata)
        API-->>Client: SSE data: chunk
    end
    Agent->>Redis: Checkpoint updated messages
```

---

## 3. Components & Interfaces Used
- **Shared Setup:** [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md) (`FakeChatProvider`).
- **Interfaces:** `create_agent` / `createAgent`, `InMemorySaver` / `MemorySaver`, `stream_mode="messages"` / `streamMode: "messages"`.

---

## 4. Step-by-Step Implementation

### Step 1: Python Implementation (`astream` + `InMemorySaver`)

```python
from typing import Any
from langchain.agents import create_agent
from langchain_core.language_models.chat_models import BaseChatModel
from langchain_core.messages import HumanMessage
from langgraph.checkpoint.memory import InMemorySaver


async def stream_chat_turns(model: BaseChatModel) -> tuple[list[str], int]:
    agent = create_agent(model=model, tools=[], checkpointer=InMemorySaver())
    config: dict[str, Any] = {"configurable": {"thread_id": "chat-user-1"}}

    chunks: list[str] = []
    async for msg, _meta in agent.astream(
        {"messages": [HumanMessage(content="Hello!")]},
        config=config,
        stream_mode="messages",
    ):
        if getattr(msg, "content", None):
            chunks.append(str(msg.content))

    turn2 = await agent.ainvoke(
        {"messages": [HumanMessage(content="Follow up?")]},
        config=config,
    )
    return chunks, len(turn2["messages"])
```

### Step 2: TypeScript Implementation (`stream` + `MemorySaver`)

```typescript
import { createAgent } from "langchain";
import type { BaseChatModel } from "@langchain/core/language_models/chat_models";
import { HumanMessage } from "@langchain/core/messages";
import { MemorySaver } from "@langchain/langgraph";

export async function streamChatTurns(model: BaseChatModel) {
  const agent = createAgent({ model, tools: [], checkpointer: new MemorySaver() });
  const config = { configurable: { thread_id: "chat-user-1" } };

  const chunks: string[] = [];
  const stream = await agent.stream(
    { messages: [new HumanMessage("Hello!")] },
    { ...config, streamMode: "messages" }
  );
  for await (const [msg] of stream) {
    if (typeof msg.content === "string" && msg.content.length > 0) {
      chunks.push(msg.content);
    }
  }

  const turn2 = await agent.invoke(
    { messages: [new HumanMessage("Follow up?")] },
    config
  );
  return { chunks, turn2Count: turn2.messages.length };
}
```

---

## 5. Verification & Expected Output

**Observed Output (Python `3.14.0` + `langchain 1.6.0`, scratch-verified offline):**
```text
=== Recipe 05: Streaming Chat API ===
Streamed chunks: ['S', 't', 'r', 'e', 'a', 'm', 'i', 'n', 'g', ' ', 'w', 'o', 'r', 'k', 's', ' ']
Turn 2 message count: 4
```

**Observed Output (TypeScript `vitest` on Node `v24.11.1`, scratch-verified offline):**
```text
ts_05_chunks: ["S","t","r","e","a","m","i","n","g"," ","w","o","r","k","s"," "]
ts_05_turn2_count: 4
```

---

## 6. Failure Modes, Retries & Fallbacks

| Failure Mode | Impact | Mitigation |
| :--- | :--- | :--- |
| **Client disconnects mid-stream** | Wasted LLM tokens | Propagate HTTP `AbortSignal` / `asyncio.CancelledError` to cancel the upstream model call |
| **Unbounded thread growth** | Context overflow & slow checkpoints | Add `SummarizationMiddleware` / `summarizationMiddleware` to compact older turns |
| **Non-streaming tool outputs leak** | Internal JSON chunks shown to user | Filter `stream_mode="messages"` by `AIMessageChunk` / node metadata before sending SSE |

---

## 7. Performance, Cost & Caching
- **Caching:** Cache common system-prompt prefixes (prompt caching) and store hot thread metadata in Redis.
- **Queues:** Offload post-turn analytics, LangSmith feedback logging, and conversation summarization to a Redis worker queue after the SSE stream closes.

---

## 8. Related Recipes & Further Reading
- [Python LangChain Docs](https://python.langchain.com/docs/introduction/)
- [TypeScript LangChain Docs](https://js.langchain.com/docs/introduction/)
- Prev: [04-structured-extraction-pipeline.md](./04-structured-extraction-pipeline.md) | Next: [06-mcp-tool-client.md](./06-mcp-tool-client.md)

---

**Navigation:** [Prev: Structured Extraction Pipeline](./04-structured-extraction-pipeline.md) | [Module Index](./README.md) | [Next: MCP Tool Client](./06-mcp-tool-client.md)
