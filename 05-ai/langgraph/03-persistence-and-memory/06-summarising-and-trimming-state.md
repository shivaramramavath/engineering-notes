# Summarising & Trimming State (Dual-Language Framework Note)

> Bounding message history growth in long-running graphs using sliding-window trimming, `RemoveMessage` / `REMOVE_ALL_MESSAGES`, and a rolling summary node.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangGraph (`langgraph 1.3.3` / `@langchain/langgraph 1.8.0`) |
| **Level** | Intermediate |
| **Prerequisites** | [00-setup/02-setup-python.md](../00-setup/02-setup-python.md), [00-setup/03-setup-typescript.md](../00-setup/03-setup-typescript.md), [00-checkpointers.md](./00-checkpointers.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete |
| **Python Baseline** | `langgraph 1.3.3`, `langchain-core 1.9.4`, Python `3.14.0` |
| **TypeScript Baseline** | `@langchain/langgraph ^1.8.0`, `@langchain/core ^1.5.4`, Node `v24.11.1` |

---

## Table of Contents
1. [Concept & Mental Model](#1-concept--mental-model)
2. [Architecture & Flow](#2-architecture--flow)
3. [Python Implementation](#3-python-implementation)
4. [TypeScript Implementation](#4-typescript-implementation)
5. [Python vs TypeScript Differences & Parity](#5-python-vs-typescript-differences--parity)
6. [Interfaces, Swappability & Caching](#6-interfaces-swappability--caching)
7. [Pitfalls & Best Practices](#7-pitfalls--best-practices)
8. [When to Use (and When NOT to Use)](#8-when-to-use-and-when-not-to-use)
9. [Interview Questions](#9-interview-questions)
10. [Further Reading](#10-further-reading)

---

## 1. Concept & Mental Model
- **What It Is:** Because `add_messages` / `messagesStateReducer` is an **append-and-upsert** reducer, returning `[AIMessage(...)]` from a node grows `state.messages` forever. To bound token usage and checkpoint size, you emit `RemoveMessage(id=msg.id)` for old messages (or `RemoveMessage(id=REMOVE_ALL_MESSAGES)` to clear the list) while folding evicted turns into a compact `summary` string field.
- **Why It Exists:** Unbounded message lists eventually exceed model context windows, spike latency/cost, and bloat serialized checkpoints in SQLite/Postgres. A **summarize-and-trim** node keeps the most recent `K` messages verbatim and compresses older turns into a rolling summary.
- **Setup Reference:** Provider interfaces and fake/live models are defined once in [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

---

## 2. Architecture & Flow

```mermaid
flowchart TD
    Start([START]) --> Assistant[assistant node]
    Assistant --> Check{"len(messages) > 4?"}
    Check -- "No" --> End([END])
    Check -- "Yes" --> Summarize["summarize node:<br/>fold older msgs into summary<br/>+ emit RemoveMessage(id=...)"]
    Summarize --> End
```

---

## 3. Python Implementation
> **Setup:** Uses the workspace in [00-setup/02-setup-python.md](../00-setup/02-setup-python.md).

```python
from typing import Annotated, Literal, TypedDict
from langchain_core.messages import AIMessage, BaseMessage, HumanMessage, RemoveMessage
from langgraph.checkpoint.memory import InMemorySaver
from langgraph.graph import END, START, StateGraph
from langgraph.graph.message import REMOVE_ALL_MESSAGES, add_messages


class ConversationState(TypedDict):
    messages: Annotated[list[BaseMessage], add_messages]
    summary: str


def assistant_node(state: ConversationState) -> dict:
    last_user = state["messages"][-1].content
    if last_user == "/reset":
        # Clear all messages using REMOVE_ALL_MESSAGES
        return {
            "messages": [RemoveMessage(id=REMOVE_ALL_MESSAGES)],
            "summary": "",
        }
    prefix = f"(Summary: {state['summary']}) " if state.get("summary") else ""
    reply = f"{prefix}Reply to '{last_user}'"
    return {"messages": [AIMessage(content=reply)]}


def should_summarize(state: ConversationState) -> Literal["summarize", "__end__"]:
    if len(state["messages"]) > 4:
        return "summarize"
    return END


def summarize_node(state: ConversationState) -> dict:
    # Keep the most recent 2 messages; summarize and remove older ones
    to_summarize = state["messages"][:-2]
    snippets = [f"{m.type}: {m.content}" for m in to_summarize]
    prev = state.get("summary", "")
    new_summary = " | ".join(filter(None, [prev, *snippets]))

    delete_ops = [RemoveMessage(id=m.id) for m in to_summarize if m.id is not None]
    return {"summary": new_summary, "messages": delete_ops}


def main() -> None:
    builder = StateGraph(ConversationState)
    builder.add_node("assistant", assistant_node)
    builder.add_node("summarize", summarize_node)
    builder.add_edge(START, "assistant")
    builder.add_conditional_edges("assistant", should_summarize)
    builder.add_edge("summarize", END)

    graph = builder.compile(checkpointer=InMemorySaver())
    config = {"configurable": {"thread_id": "conv-1"}}

    for turn in ["Hi", "I need billing help", "Invoice #1042"]:
        res = graph.invoke({"messages": [HumanMessage(content=turn)]}, config)
        print(
            f"Turn '{turn}': msg_count={len(res['messages'])}, "
            f"summary={res.get('summary', '')!r}"
        )

    # Reset all messages with REMOVE_ALL_MESSAGES
    res_reset = graph.invoke({"messages": [HumanMessage(content="/reset")]}, config)
    print(
        f"After /reset: msg_count={len(res_reset['messages'])}, "
        f"summary={res_reset.get('summary', '')!r}"
    )


if __name__ == "__main__":
    main()
```

**Observed Output (Python, scratch-verified):**
```text
Turn 'Hi': msg_count=2, summary=''
Turn 'I need billing help': msg_count=4, summary=''
Turn 'Invoice #1042': msg_count=2, summary="human: Hi | ai: Reply to 'Hi' | human: I need billing help | ai: Reply to 'I need billing help'"
After /reset: msg_count=0, summary=''
```

---

## 4. TypeScript Implementation
> **Setup:** Uses the workspace in [00-setup/03-setup-typescript.md](../00-setup/03-setup-typescript.md).

```typescript
import {
  AIMessage,
  BaseMessage,
  HumanMessage,
  RemoveMessage,
} from "@langchain/core/messages";
import {
  Annotation,
  END,
  MemorySaver,
  REMOVE_ALL_MESSAGES,
  START,
  StateGraph,
  messagesStateReducer,
} from "@langchain/langgraph";

const ConversationState = Annotation.Root({
  messages: Annotation<BaseMessage[]>({
    reducer: messagesStateReducer,
    default: () => [],
  }),
  summary: Annotation<string>({
    reducer: (_, next) => next,
    default: () => "",
  }),
});

function assistantNode(state: typeof ConversationState.State) {
  const lastUser = String(state.messages[state.messages.length - 1].content);
  if (lastUser === "/reset") {
    return {
      messages: [new RemoveMessage({ id: REMOVE_ALL_MESSAGES })],
      summary: "",
    };
  }
  const prefix = state.summary ? `(Summary: ${state.summary}) ` : "";
  return {
    messages: [new AIMessage(`${prefix}Reply to '${lastUser}'`)],
  };
}

function shouldSummarize(state: typeof ConversationState.State) {
  return state.messages.length > 4 ? "summarize" : END;
}

function summarizeNode(state: typeof ConversationState.State) {
  const toSummarize = state.messages.slice(0, -2);
  const snippets = toSummarize.map((m) => `${m.getType()}: ${m.content}`);
  const parts = [state.summary, ...snippets].filter(Boolean);
  const newSummary = parts.join(" | ");

  const deleteOps = toSummarize
    .filter((m) => m.id != null)
    .map((m) => new RemoveMessage({ id: m.id! }));

  return { summary: newSummary, messages: deleteOps };
}

async function main() {
  const graph = new StateGraph(ConversationState)
    .addNode("assistant", assistantNode)
    .addNode("summarize", summarizeNode)
    .addEdge(START, "assistant")
    .addConditionalEdges("assistant", shouldSummarize)
    .addEdge("summarize", END)
    .compile({ checkpointer: new MemorySaver() });

  const config = { configurable: { thread_id: "conv-1" } };

  for (const turn of ["Hi", "I need billing help", "Invoice #1042"]) {
    const res = await graph.invoke(
      { messages: [new HumanMessage(turn)] },
      config,
    );
    console.log(
      `Turn '${turn}': msg_count=${res.messages.length}, summary=${JSON.stringify(res.summary)}`,
    );
  }

  const resReset = await graph.invoke(
    { messages: [new HumanMessage("/reset")] },
    config,
  );
  console.log(
    `After /reset: msg_count=${resReset.messages.length}, summary=${JSON.stringify(resReset.summary)}`,
  );
}

main();
```

**Observed Output (TypeScript, scratch-verified):**
```text
Turn 'Hi': msg_count=2, summary=""
Turn 'I need billing help': msg_count=4, summary=""
Turn 'Invoice #1042': msg_count=2, summary="human: Hi | ai: Reply to 'Hi' | human: I need billing help | ai: Reply to 'I need billing help'"
After /reset: msg_count=0, summary=""
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **`REMOVE_ALL_MESSAGES` Import** | `from langgraph.graph.message import REMOVE_ALL_MESSAGES` | `import { REMOVE_ALL_MESSAGES } from "@langchain/langgraph"` | Both pair with `RemoveMessage(id=REMOVE_ALL_MESSAGES)`. |
| **`RemoveMessage` Constructor** | `RemoveMessage(id=m.id)` | `new RemoveMessage({ id: m.id! })` | Python takes `id=` keyword; TS takes an options object `{ id }`. |
| **Message Role Access** | `m.type` (`"human"`, `"ai"`, `"tool"`) | `m.getType()` | Direct property in Python vs method call in TS. |
| **Feature Parity** | Full | Full | `add_messages` and `messagesStateReducer` handle `RemoveMessage` and `REMOVE_ALL_MESSAGES` identically. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Summarizer:** In production, replace the deterministic string-concatenation summarizer in `summarize_node` with an injected `ChatProvider` (`provider.get_chat_model()`) so tests remain offline and fast while production uses a cheap/fast summarization model.
- **Prompt Caching Benefit:** Keeping a stable `SystemMessage` + `summary` at the front and only appending recent turns maximizes provider prompt-cache hit rates when you don't mutate the summary on every single turn (trigger summarization only when `len(messages) > threshold`).

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Splitting an `AIMessage(tool_calls=...)` from its `ToolMessage` | Both | LLM API rejects the request (`400: tool_call_id not found`). | Always slice the trim boundary *before* an `AIMessage` with `tool_calls`, never between `AIMessage` and `ToolMessage`. |
| Using `RemoveMessage` without `add_messages` / `messagesStateReducer` | Both | `RemoveMessage` objects remain in the list instead of deleting targets. | Ensure `messages` uses `add_messages` (Python) or `messagesStateReducer` (TS). |
| Summarizing on every turn | Both | Extra LLM latency/cost on every turn and invalidates prompt prefix caches. | Trigger `summarize` only when `len(messages) > N` (e.g., 12–20 messages or token budget exceeded). |
| Passing `RemoveMessage(id=None)` | Both | Runtime error or no-op deletion. | Filter `if m.id is not None` / `m.id != null` (LangGraph reducers auto-assign IDs when messages enter state). |

---

## 8. When to Use (and When NOT to Use)
- **Use When:** Multi-turn assistants or agent loops run long enough to hit context limits or inflate checkpoint sizes.
- **Avoid / Simplify When:** Workflows are short-lived (1–4 turns) or you only need to trim messages *before* calling the LLM without mutating persisted state (in which case `trim_messages` / `trimMessages` inside the model node is simpler and preserves full audit history in checkpoints).

---

## 9. Interview Questions

<details>
<summary>1. [Basic] How does `RemoveMessage` actually delete a message from LangGraph state?</summary>

- **Concise Answer:** Nodes don't mutate `state.messages` directly; they return `[RemoveMessage(id=target_id)]`, and the `add_messages` / `messagesStateReducer` reducer intercepts `RemoveMessage` and filters out the matching message ID from the persisted list.
- **Go Deeper:** `RemoveMessage(id=REMOVE_ALL_MESSAGES)` is a sentinel that clears all existing messages in that update step before applying any subsequent messages in the same list.
- **Common Trap:** Mutating `state["messages"].pop(0)` inside a node—this does not persist cleanly through the reducer and breaks checkpoint immutability.
</details>

<details>
<summary>2. [Intermediate] What is the difference between `trim_messages` at call time vs `RemoveMessage` in state?</summary>

- **Concise Answer:** `trim_messages` only slices the prompt sent to the LLM while keeping full history in the checkpointer; `RemoveMessage` permanently removes messages from the *current* checkpoint state (though prior checkpoints still retain them for time travel).
- **Go Deeper:** Use `trim_messages` when you want full auditability in checkpoints; use `RemoveMessage` + summary when checkpoint size/serialization cost itself must stay bounded.
- **Common Trap:** Assuming `RemoveMessage` erases past checkpoints—time travel (`get_state_history`) still sees earlier snapshots unless checkpoints are pruned.
</details>

<details>
<summary>3. [Advanced] Why must a sliding-window trim respect tool-call boundaries?</summary>

- **Concise Answer:** OpenAI, Anthropic, and Gemini APIs require every `ToolMessage` to be immediately preceded by the `AIMessage` containing its matching `tool_call_id`.
- **Go Deeper:** If a naive `messages[-4:]` slice lands on a `ToolMessage`, the orphaned `ToolMessage` causes a `400 Bad Request` from the provider. Adjust the cut index backward/forward to land on a `HumanMessage` or non-tool `AIMessage`.
- **Common Trap:** Testing only with `HumanMessage`/`AIMessage` pairs and discovering the orphan-`ToolMessage` crash only in production tool-calling loops.
</details>

---

## 10. Further Reading
- [LangGraph Python: Manage Conversation History](https://langchain-ai.github.io/langgraph/how-tos/memory/manage-conversation-history/)
- [LangGraph JS/TS: Manage Conversation History](https://langchain-ai.github.io/langgraphjs/how-tos/manage-conversation-history/)
- [LangChain / LangGraph Official Docs](https://docs.langchain.com/)

---

**Navigation:** [Prev: Long-Term Memory with the Store](./05-long-term-memory-with-the-store.md) | [Module Index](./README.md) | [Next: Time Travel & Forking](./07-time-travel-and-forking.md)
