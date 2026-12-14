# Agentic RAG (Dual-Language Framework Note)

> Build a self-correcting Retrieval-Augmented Generation graph (`retrieve -> grade_relevance -> rewrite_query | generate -> verify_groundedness`) with bounded retries and deterministic fallback.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangGraph (`langgraph 1.3.3` / `@langchain/langgraph 1.8.0`) |
| **Level** | Intermediate |
| **Prerequisites** | [`./00-subgraphs-and-state-mapping.md`](./00-subgraphs-and-state-mapping.md), [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md) |
| **Time to Read** | 15–20 minutes |
| **Status** | Complete |
| **Python Baseline** | `langgraph 1.3.3`, Python `3.14.0` |
| **TypeScript Baseline** | `@langchain/langgraph ^1.8.0`, Node `v24.11.1` |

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
- **What It Is:** Unlike naive linear RAG (`retrieve -> generate`), **Agentic RAG** models retrieval as a cyclic state machine with explicit quality gates:
  1. `retrieve`: Fetch candidate chunks for `query`.
  2. `grade_relevance`: Filter out off-topic chunks. If none are relevant, branch to `rewrite_query` (up to `max_retries`) or `fallback`.
  3. `generate`: Synthesize `answer` from `relevant_docs`.
  4. `verify_groundedness`: Verify the generated `answer` is supported by `relevant_docs`. If hallucinated and `retries < max_retries`, loop back to `rewrite_query`; otherwise return `fallback` or `END`.
- **Why It Exists:** Naive RAG fails silently when initial retrieval returns irrelevant documents or when the LLM hallucinates unsupported claims. Explicit grading and groundedness checks turn silent failures into bounded self-correction.
- **Setup Reference:** Provider and retriever interfaces live in [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

---

## 2. Architecture & Flow

```mermaid
flowchart TD
    S((START)) --> Ret["retrieve"]
    Ret --> Grade["grade_relevance"]
    Grade -- "relevant_docs > 0" --> Gen["generate"]
    Grade -- "none & retries < max" --> Rew["rewrite_query (retries + 1)"]
    Grade -- "none & retries >= max" --> Fall["fallback"]
    Rew --> Ret
    Gen --> Ver["verify_groundedness"]
    Ver -- "grounded == true" --> E((END))
    Ver -- "not grounded & retries < max" --> Rew
    Ver -- "not grounded & retries >= max" --> Fall
    Fall --> E
```

---

## 3. Python Implementation
> **Setup:** Injects `Retriever` (`Protocol`) with `StubRetriever` so the full rewrite-and-verify cycle runs deterministically offline.

```python
from typing import Annotated, Literal, Protocol, TypedDict
import operator
from langgraph.graph import StateGraph, START, END


class Retriever(Protocol):
    def search(self, query: str) -> list[str]: ...


class StubRetriever:
    """Deterministic stub: vague query returns off-topic doc; refined query returns relevant doc."""

    def search(self, query: str) -> list[str]:
        if "checkpoint" in query.lower():
            return ["LangGraph checkpoints persist graph state per thread_id."]
        return ["Cooking pasta takes 8-10 minutes."]


class RagState(TypedDict):
    query: str
    docs: list[str]
    relevant_docs: list[str]
    answer: str
    grounded: bool
    retries: int
    max_retries: int
    trace: Annotated[list[str], operator.add]


def build_agentic_rag(retriever: Retriever):
    def retrieve(state: RagState) -> dict:
        docs = retriever.search(state["query"])
        return {"docs": docs, "trace": [f"retrieve({state['query']})"]}

    def grade_relevance(state: RagState) -> dict:
        relevant = [d for d in state["docs"] if "langgraph" in d.lower()]
        return {
            "relevant_docs": relevant,
            "trace": [f"grade(relevant={len(relevant)})"],
        }

    def route_after_grade(
        state: RagState,
    ) -> Literal["generate", "rewrite_query", "fallback"]:
        if state["relevant_docs"]:
            return "generate"
        if state["retries"] < state["max_retries"]:
            return "rewrite_query"
        return "fallback"

    def rewrite_query(state: RagState) -> dict:
        return {
            "query": f"{state['query']} LangGraph checkpoint",
            "retries": state["retries"] + 1,
            "trace": ["rewrite_query"],
        }

    def generate(state: RagState) -> dict:
        context = " ".join(state["relevant_docs"])
        return {
            "answer": f"Grounded answer: {context}",
            "trace": ["generate"],
        }

    def verify_groundedness(state: RagState) -> dict:
        grounded = any(
            doc.lower() in state["answer"].lower() for doc in state["relevant_docs"]
        )
        return {"grounded": grounded, "trace": [f"verify(grounded={grounded})"]}

    def route_after_verify(
        state: RagState,
    ) -> Literal["__end__", "rewrite_query", "fallback"]:
        if state["grounded"]:
            return END
        if state["retries"] < state["max_retries"]:
            return "rewrite_query"
        return "fallback"

    def fallback(state: RagState) -> dict:
        return {
            "answer": "Insufficient grounded evidence after max retries.",
            "grounded": False,
            "trace": ["fallback"],
        }

    g = StateGraph(RagState)
    g.add_node("retrieve", retrieve)
    g.add_node("grade_relevance", grade_relevance)
    g.add_node("rewrite_query", rewrite_query)
    g.add_node("generate", generate)
    g.add_node("verify_groundedness", verify_groundedness)
    g.add_node("fallback", fallback)

    g.add_edge(START, "retrieve")
    g.add_edge("retrieve", "grade_relevance")
    g.add_conditional_edges("grade_relevance", route_after_grade)
    g.add_edge("rewrite_query", "retrieve")
    g.add_edge("generate", "verify_groundedness")
    g.add_conditional_edges("verify_groundedness", route_after_verify)
    g.add_edge("fallback", END)
    return g.compile()


if __name__ == "__main__":
    rag = build_agentic_rag(StubRetriever())
    out = rag.invoke(
        {
            "query": "how does state persistence work",
            "docs": [],
            "relevant_docs": [],
            "answer": "",
            "grounded": False,
            "retries": 0,
            "max_retries": 2,
            "trace": [],
        },
        config={"recursion_limit": 15},
    )
    print("answer:", out["answer"])
    print("grounded:", out["grounded"])
    print("retries:", out["retries"])
    print("trace:", out["trace"])
```

**Observed Output (Python, scratch-verified):**
```text
answer: Grounded answer: LangGraph checkpoints persist graph state per thread_id.
grounded: True
retries: 1
trace: ['retrieve(how does state persistence work)', 'grade(relevant=0)', 'rewrite_query', 'retrieve(how does state persistence work LangGraph checkpoint)', 'grade(relevant=1)', 'generate', 'verify(grounded=True)']
```

---

## 4. TypeScript Implementation
> **Setup:** Equivalent `RagState` and `Retriever` interface with bounded `retries < maxRetries` and `recursionLimit: 15`.

```typescript
import { Annotation, StateGraph, START, END } from "@langchain/langgraph";

interface Retriever {
  search(query: string): string[];
}

class StubRetriever implements Retriever {
  search(query: string): string[] {
    if (query.toLowerCase().includes("checkpoint")) {
      return ["LangGraph checkpoints persist graph state per thread_id."];
    }
    return ["Cooking pasta takes 8-10 minutes."];
  }
}

const RagState = Annotation.Root({
  query: Annotation<string>(),
  docs: Annotation<string[]>(),
  relevantDocs: Annotation<string[]>(),
  answer: Annotation<string>(),
  grounded: Annotation<boolean>(),
  retries: Annotation<number>(),
  maxRetries: Annotation<number>(),
  trace: Annotation<string[]>({
    reducer: (prev, next) => prev.concat(next),
    default: () => [],
  }),
});

function buildAgenticRag(retriever: Retriever) {
  return new StateGraph(RagState)
    .addNode("retrieve", (state) => ({
      docs: retriever.search(state.query),
      trace: [`retrieve(${state.query})`],
    }))
    .addNode("gradeRelevance", (state) => {
      const relevant = state.docs.filter((d) =>
        d.toLowerCase().includes("langgraph")
      );
      return {
        relevantDocs: relevant,
        trace: [`grade(relevant=${relevant.length})`],
      };
    })
    .addNode("rewriteQuery", (state) => ({
      query: `${state.query} LangGraph checkpoint`,
      retries: state.retries + 1,
      trace: ["rewriteQuery"],
    }))
    .addNode("generate", (state) => ({
      answer: `Grounded answer: ${state.relevantDocs.join(" ")}`,
      trace: ["generate"],
    }))
    .addNode("verifyGroundedness", (state) => {
      const grounded = state.relevantDocs.some((doc) =>
        state.answer.toLowerCase().includes(doc.toLowerCase())
      );
      return { grounded, trace: [`verify(grounded=${grounded})`] };
    })
    .addNode("fallback", () => ({
      answer: "Insufficient grounded evidence after max retries.",
      grounded: false,
      trace: ["fallback"],
    }))
    .addEdge(START, "retrieve")
    .addEdge("retrieve", "gradeRelevance")
    .addConditionalEdges("gradeRelevance", (state) => {
      if (state.relevantDocs.length > 0) return "generate";
      if (state.retries < state.maxRetries) return "rewriteQuery";
      return "fallback";
    })
    .addEdge("rewriteQuery", "retrieve")
    .addEdge("generate", "verifyGroundedness")
    .addConditionalEdges("verifyGroundedness", (state) => {
      if (state.grounded) return END;
      if (state.retries < state.maxRetries) return "rewriteQuery";
      return "fallback";
    })
    .addEdge("fallback", END)
    .compile();
}

const rag = buildAgenticRag(new StubRetriever());
const out = await rag.invoke(
  {
    query: "how does state persistence work",
    docs: [],
    relevantDocs: [],
    answer: "",
    grounded: false,
    retries: 0,
    maxRetries: 2,
    trace: [],
  },
  { recursionLimit: 15 }
);
console.log("answer:", out.answer);
console.log("grounded:", out.grounded);
console.log("retries:", out.retries);
console.log("trace:", out.trace);
```

**Observed Output (TypeScript, scratch-verified):**
```text
answer: Grounded answer: LangGraph checkpoints persist graph state per thread_id.
grounded: true
retries: 1
trace: [
  'retrieve(how does state persistence work)',
  'grade(relevant=0)',
  'rewriteQuery',
  'retrieve(how does state persistence work LangGraph checkpoint)',
  'grade(relevant=1)',
  'generate',
  'verify(grounded=true)'
]
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Conditional Routing** | `add_conditional_edges(node, fn)` with `Literal[...]` return hint | `.addConditionalEdges(node, fn)` | Both support implicit destination inference or explicit path maps. |
| **Bounded Loops** | `retries < max_retries` + `recursion_limit` | `retries < maxRetries` + `recursionLimit` | Always pair in-state retry counters with `recursion_limit` / `recursionLimit`. |
| **Feature Parity** | Full | Full | Identical cyclic RAG graph semantics. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Keep the vector store/search client behind `Retriever` (`Protocol` / `interface`), and keep the grader, query rewriter, generator, and groundedness verifier behind `ChatProvider`.
- **Caching & Queues:** Cache embedding vectors and repeated `retrieve` queries in Redis (`TTL` keyed by normalized query + index version). Offload offline RAG evaluation metrics (faithfulness, context precision) to a Redis-backed worker queue.
- **State Hygiene:** Store only compact document text/IDs (not raw binary blobs) in `RagState` so checkpoints remain fast and `LANGGRAPH_STRICT_MSGPACK=true` compliant.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| No `retries < max_retries` bound on `rewrite_query` | Both | Infinite `retrieve -> grade -> rewrite -> retrieve` loop until `GraphRecursionError` | Increment `retries` in `rewrite_query` and route to `fallback` once `retries >= max_retries`. |
| Using `operator.add` on `docs` / `relevant_docs` | Both | Stale irrelevant docs from attempt 1 leak into attempt 2's `generate` | Overwrite `docs` and `relevant_docs` on each `retrieve` / `grade_relevance` pass instead of appending. |
| Running expensive LLM grading per-chunk sequentially | Both | High latency on `top_k = 10` | Batch-grade chunks in one structured-output call or fan out with `Send` / parallel async calls. |
| Skipping `verify_groundedness` | Both | Model cites facts not present in retrieved chunks | Add a structured groundedness check before returning `answer` to the user. |

---

## 8. When to Use (and When NOT to Use)
- **Use When:**
  - User queries are ambiguous or underspecified and benefit from query rewriting.
  - Accuracy and citation groundedness matter more than sub-second latency (e.g., legal, support, internal docs).
- **Avoid / Simplify When:**
  - Queries are well-formed keyword/ID lookups with high recall on the first pass—a single `retrieve -> generate` chain is faster and cheaper.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] What distinguishes Agentic RAG from standard linear RAG?</summary>

- **Concise Answer:** Standard RAG runs `retrieve -> generate` once regardless of retrieval quality. Agentic RAG adds conditional quality gates (`grade_relevance`, `verify_groundedness`) and bounded `rewrite_query` loops so the graph can self-correct or fall back safely.
- **Go Deeper:** Each gate can use a cheaper/faster model (`MODEL_NAME` configured for grading) than the final generator.
- **Common Trap:** Appending `docs` across retries instead of replacing them, which contaminates later generation passes with bad chunks.
</details>

<details>
<summary>2. [Intermediate] Why include both `retries < max_retries` and `recursion_limit`?</summary>

- **Concise Answer:** `retries < max_retries` enables a graceful `fallback` response ("Insufficient grounded evidence"), whereas `recursion_limit` is a hard runtime circuit breaker preventing runaway costs if a routing bug occurs.
- **Go Deeper:** Each retry cycle in this graph traverses 3–4 nodes (`rewrite -> retrieve -> grade -> ...`), so set `recursion_limit >= max_retries * 4 + 5`.
- **Common Trap:** Relying only on `recursion_limit`, which raises an unhandled `GraphRecursionError` instead of returning a user-friendly fallback.
</details>

<details>
<summary>3. [Advanced] How would you add a human-in-the-loop review before returning a low-confidence answer?</summary>

- **Concise Answer:** Route `fallback` (or low-confidence `verify_groundedness`) into a `human_review` node that calls `interrupt({"query": state["query"], "answer": state["answer"]})` with a checkpointer, then resume via `Command(resume=...)`.
- **Go Deeper:** Because resuming via `Command(resume=...)` re-executes the `human_review` node from its start, keep `interrupt()` as the first operation in that node or wrap any prior side effect in `@task` / `task`.
- **Common Trap:** Calling `interrupt()` without compiling the graph with a checkpointer (`InMemorySaver` / `SqliteSaver` / `PostgresSaver`).
</details>

---

## 10. Further Reading
- [LangGraph Python Docs](https://langchain-ai.github.io/langgraph/)
- [LangGraph JS/TS Docs](https://langchain-ai.github.io/langgraphjs/)
- [LangChain / LangGraph Docs](https://docs.langchain.com/)

---

**Navigation:** [Prev: Hierarchical Teams](./03-hierarchical-teams.md) | [Module Index](./README.md) | [Next: Evaluator-Optimizer](./05-evaluator-optimizer.md)
