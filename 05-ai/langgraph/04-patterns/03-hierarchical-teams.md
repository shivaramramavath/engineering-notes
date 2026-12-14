# Hierarchical Teams (Dual-Language Framework Note)

> Scale complex multi-agent systems by composing a top-level supervisor that delegates to independent team subgraphs—each with its own internal supervisor, workers, and private state schema.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangGraph (`langgraph 1.3.3` / `@langchain/langgraph 1.8.0`) |
| **Level** | Advanced |
| **Prerequisites** | [`./00-subgraphs-and-state-mapping.md`](./00-subgraphs-and-state-mapping.md), [`./01-supervisor-multi-agent.md`](./01-supervisor-multi-agent.md) |
| **Time to Read** | 20–25 minutes |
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
- **What It Is:** A two-tier (or multi-tier) supervisor pattern combining **Subgraphs** (`00`) and **Supervisors** (`01`). A `top_supervisor` routes coarse-grained phases (`research_team`, `writing_team`, `END`), while each team subgraph runs its own internal `team_lead` supervisor over specialized workers (`web_searcher` + `doc_analyst`, `drafter` + `editor`).
- **Why It Exists:** A single flat supervisor managing 10+ tools and workers suffers from prompt bloat, routing confusion, and tangled state. Hierarchical teams keep each supervisor's decision space small (2–4 workers) and isolate team-internal scratchpads inside private subgraph schemas.
- **Setup Reference:** Provider interfaces and fake models live in [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

---

## 2. Architecture & Flow

```mermaid
flowchart TD
    S((START)) --> Top["top_supervisor"]
    Top -- "goto='research_team'" --> RWrap["run_research_team (Wrapper)"]
    Top -- "goto='writing_team'" --> WWrap["run_writing_team (Wrapper)"]
    Top -- "goto=END" --> E((END))

    subgraph ResearchTeam["Research Team Subgraph"]
        RLead["team_lead"] --> Web["web_searcher"]
        RLead --> Doc["doc_analyst"]
        Web --> RLead
        Doc --> RLead
    end

    subgraph WritingTeam["Writing Team Subgraph"]
        WLead["team_lead"] --> Draft["drafter"]
        WLead --> Edit["editor"]
        Draft --> WLead
        Edit --> WLead
    end

    RWrap -.-> RLead
    WWrap -.-> WLead
    RWrap --> Top
    WWrap --> Top
```

---

## 3. Python Implementation
> **Setup:** Uses private team schemas (`ResearchTeamState`, `WritingTeamState`) invoked via wrapper nodes returning `Command(goto="top_supervisor", update=...)` with explicit `recursion_limit` at both levels.

```python
from typing import Annotated, Literal, TypedDict
import operator
from langgraph.graph import StateGraph, START, END
from langgraph.types import Command


# --- Team 1: Research Subgraph (private state) ---
class ResearchTeamState(TypedDict):
    topic: str
    notes: Annotated[list[str], operator.add]
    done: bool


def build_research_team():
    def team_lead(
        state: ResearchTeamState,
    ) -> Command[Literal["web_searcher", "doc_analyst", "__end__"]]:
        if len(state["notes"]) == 0:
            return Command(goto="web_searcher")
        if len(state["notes"]) == 1:
            return Command(goto="doc_analyst")
        return Command(goto=END, update={"done": True})

    def web_searcher(state: ResearchTeamState) -> Command[Literal["team_lead"]]:
        return Command(
            goto="team_lead",
            update={"notes": [f"web:{state['topic']}->benchmarks"]},
        )

    def doc_analyst(state: ResearchTeamState) -> Command[Literal["team_lead"]]:
        return Command(
            goto="team_lead",
            update={"notes": [f"docs:{state['topic']}->architecture"]},
        )

    g = StateGraph(ResearchTeamState)
    g.add_node("team_lead", team_lead)
    g.add_node("web_searcher", web_searcher)
    g.add_node("doc_analyst", doc_analyst)
    g.add_edge(START, "team_lead")
    return g.compile()


# --- Team 2: Writing Subgraph (private state) ---
class WritingTeamState(TypedDict):
    research_notes: list[str]
    draft: str
    reviewed: bool


def build_writing_team():
    def team_lead(
        state: WritingTeamState,
    ) -> Command[Literal["drafter", "editor", "__end__"]]:
        if not state["draft"]:
            return Command(goto="drafter")
        if not state["reviewed"]:
            return Command(goto="editor")
        return Command(goto=END)

    def drafter(state: WritingTeamState) -> Command[Literal["team_lead"]]:
        body = "; ".join(state["research_notes"])
        return Command(goto="team_lead", update={"draft": f"Draft[{body}]"})

    def editor(state: WritingTeamState) -> Command[Literal["team_lead"]]:
        return Command(
            goto="team_lead",
            update={"draft": f"{state['draft']} (edited)", "reviewed": True},
        )

    g = StateGraph(WritingTeamState)
    g.add_node("team_lead", team_lead)
    g.add_node("drafter", drafter)
    g.add_node("editor", editor)
    g.add_edge(START, "team_lead")
    return g.compile()


# --- Top-Level Supervisor ---
class OrgState(TypedDict):
    topic: str
    research_notes: list[str]
    final_report: str
    trace: Annotated[list[str], operator.add]


def build_org_graph():
    research_team = build_research_team()
    writing_team = build_writing_team()

    def top_supervisor(
        state: OrgState,
    ) -> Command[Literal["research_team", "writing_team", "__end__"]]:
        if not state["research_notes"]:
            return Command(
                goto="research_team", update={"trace": ["top->research_team"]}
            )
        if not state["final_report"]:
            return Command(
                goto="writing_team", update={"trace": ["top->writing_team"]}
            )
        return Command(goto=END, update={"trace": ["top->FINISH"]})

    def run_research_team(state: OrgState) -> Command[Literal["top_supervisor"]]:
        res = research_team.invoke(
            {"topic": state["topic"], "notes": [], "done": False},
            config={"recursion_limit": 8},
        )
        return Command(
            goto="top_supervisor",
            update={"research_notes": res["notes"], "trace": ["research_team:done"]},
        )

    def run_writing_team(state: OrgState) -> Command[Literal["top_supervisor"]]:
        res = writing_team.invoke(
            {"research_notes": state["research_notes"], "draft": "", "reviewed": False},
            config={"recursion_limit": 8},
        )
        return Command(
            goto="top_supervisor",
            update={"final_report": res["draft"], "trace": ["writing_team:done"]},
        )

    org = StateGraph(OrgState)
    org.add_node("top_supervisor", top_supervisor)
    org.add_node("research_team", run_research_team)
    org.add_node("writing_team", run_writing_team)
    org.add_edge(START, "top_supervisor")
    return org.compile()


if __name__ == "__main__":
    graph = build_org_graph()
    out = graph.invoke(
        {"topic": "hierarchical-agents", "research_notes": [], "final_report": "", "trace": []},
        config={"recursion_limit": 12},
    )
    print("final_report:", out["final_report"])
    print("trace:", out["trace"])
```

**Observed Output (Python, scratch-verified):**
```text
final_report: Draft[web:hierarchical-agents->benchmarks; docs:hierarchical-agents->architecture] (edited)
trace: ['top->research_team', 'research_team:done', 'top->writing_team', 'writing_team:done', 'top->FINISH']
```

---

## 4. TypeScript Implementation
> **Setup:** Equivalent two-tier hierarchy with `Annotation.Root`, `new Command({ goto, update })`, and `{ ends: [...] }` metadata.

```typescript
import { Annotation, Command, StateGraph, START, END } from "@langchain/langgraph";

// --- Team 1: Research Subgraph (private state) ---
const ResearchTeamState = Annotation.Root({
  topic: Annotation<string>(),
  notes: Annotation<string[]>({
    reducer: (prev, next) => prev.concat(next),
    default: () => [],
  }),
  done: Annotation<boolean>(),
});

function buildResearchTeam() {
  const teamLead = (state: typeof ResearchTeamState.State) => {
    if (state.notes.length === 0) return new Command({ goto: "webSearcher" });
    if (state.notes.length === 1) return new Command({ goto: "docAnalyst" });
    return new Command({ goto: END, update: { done: true } });
  };

  return new StateGraph(ResearchTeamState)
    .addNode("teamLead", teamLead, { ends: ["webSearcher", "docAnalyst", END] })
    .addNode(
      "webSearcher",
      (s) =>
        new Command({
          goto: "teamLead",
          update: { notes: [`web:${s.topic}->benchmarks`] },
        }),
      { ends: ["teamLead"] }
    )
    .addNode(
      "docAnalyst",
      (s) =>
        new Command({
          goto: "teamLead",
          update: { notes: [`docs:${s.topic}->architecture`] },
        }),
      { ends: ["teamLead"] }
    )
    .addEdge(START, "teamLead")
    .compile();
}

// --- Team 2: Writing Subgraph (private state) ---
const WritingTeamState = Annotation.Root({
  researchNotes: Annotation<string[]>(),
  draft: Annotation<string>(),
  reviewed: Annotation<boolean>(),
});

function buildWritingTeam() {
  const teamLead = (state: typeof WritingTeamState.State) => {
    if (!state.draft) return new Command({ goto: "drafter" });
    if (!state.reviewed) return new Command({ goto: "editor" });
    return new Command({ goto: END });
  };

  return new StateGraph(WritingTeamState)
    .addNode("teamLead", teamLead, { ends: ["drafter", "editor", END] })
    .addNode(
      "drafter",
      (s) =>
        new Command({
          goto: "teamLead",
          update: { draft: `Draft[${s.researchNotes.join("; ")}]` },
        }),
      { ends: ["teamLead"] }
    )
    .addNode(
      "editor",
      (s) =>
        new Command({
          goto: "teamLead",
          update: { draft: `${s.draft} (edited)`, reviewed: true },
        }),
      { ends: ["teamLead"] }
    )
    .addEdge(START, "teamLead")
    .compile();
}

// --- Top-Level Supervisor ---
const OrgState = Annotation.Root({
  topic: Annotation<string>(),
  researchNotes: Annotation<string[]>(),
  finalReport: Annotation<string>(),
  trace: Annotation<string[]>({
    reducer: (prev, next) => prev.concat(next),
    default: () => [],
  }),
});

function buildOrgGraph() {
  const researchTeam = buildResearchTeam();
  const writingTeam = buildWritingTeam();

  const topSupervisor = (state: typeof OrgState.State) => {
    if (state.researchNotes.length === 0) {
      return new Command({
        goto: "researchTeam",
        update: { trace: ["top->researchTeam"] },
      });
    }
    if (!state.finalReport) {
      return new Command({
        goto: "writingTeam",
        update: { trace: ["top->writingTeam"] },
      });
    }
    return new Command({ goto: END, update: { trace: ["top->FINISH"] } });
  };

  const runResearchTeam = async (state: typeof OrgState.State) => {
    const res = await researchTeam.invoke(
      { topic: state.topic, notes: [], done: false },
      { recursionLimit: 8 }
    );
    return new Command({
      goto: "topSupervisor",
      update: { researchNotes: res.notes, trace: ["researchTeam:done"] },
    });
  };

  const runWritingTeam = async (state: typeof OrgState.State) => {
    const res = await writingTeam.invoke(
      { researchNotes: state.researchNotes, draft: "", reviewed: false },
      { recursionLimit: 8 }
    );
    return new Command({
      goto: "topSupervisor",
      update: { finalReport: res.draft, trace: ["writingTeam:done"] },
    });
  };

  return new StateGraph(OrgState)
    .addNode("topSupervisor", topSupervisor, {
      ends: ["researchTeam", "writingTeam", END],
    })
    .addNode("researchTeam", runResearchTeam, { ends: ["topSupervisor"] })
    .addNode("writingTeam", runWritingTeam, { ends: ["topSupervisor"] })
    .addEdge(START, "topSupervisor")
    .compile();
}

const graph = buildOrgGraph();
const out = await graph.invoke(
  { topic: "hierarchical-agents", researchNotes: [], finalReport: "", trace: [] },
  { recursionLimit: 12 }
);
console.log("finalReport:", out.finalReport);
console.log("trace:", out.trace);
```

**Observed Output (TypeScript, scratch-verified):**
```text
finalReport: Draft[web:hierarchical-agents->benchmarks; docs:hierarchical-agents->architecture] (edited)
trace: [
  'top->researchTeam',
  'researchTeam:done',
  'top->writingTeam',
  'writingTeam:done',
  'top->FINISH'
]
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Team Wrapper Async** | Sync `research_team.invoke(...)` or `async` `ainvoke` | Always `await researchTeam.invoke(...)` | TS wrapper nodes invoking subgraphs must be `async`. |
| **Per-Tier Recursion Caps** | `config={"recursion_limit": 8}` on child + `12` on parent | `{ recursionLimit: 8 }` on child + `12` on parent | Setting a tight `recursion_limit` on each team subgraph prevents a stuck sub-team from exhausting the outer budget silently. |
| **Feature Parity** | Full | Full | Identical hierarchical composition in both SDKs. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Each team factory (`build_research_team`, `build_writing_team`) accepts its own `ChatProvider` / `Retriever` dependencies, allowing you to use a fast model for `team_lead` routing and a stronger model for `drafter` via `MODEL_NAME` config.
- **Checkpointing & Serialization:** Keep `OrgState` small—pass only `research_notes` and `final_report` upward, not raw search HTML. Enable `LANGGRAPH_STRICT_MSGPACK=true` in production.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Unbounded inner team loops | Both | Outer `top_supervisor` hangs waiting for a sub-team | Pass explicit `recursion_limit` / `recursionLimit` to every inner `team.invoke(...)` call. |
| Sharing one giant `MessagesState` across all tiers | Both | Inner worker chatter pollutes `top_supervisor` context window | Give each team a private state schema and project only summarized artifacts to `OrgState`. |
| Placing `interrupt()` inside a wrapper-invoked team without `@task` | Both | Resuming via `Command(resume=...)` re-runs the wrapper node from its start | For human-in-the-loop inside a sub-team, attach the subgraph directly via `add_node` with shared keys or isolate pre-interrupt work in `@task` / `task`. |

---

## 8. When to Use (and When NOT to Use)
- **Use When:**
  - You have 5+ specialized agents that naturally group into distinct teams (Research, Writing, QA) with independent state and owners.
- **Avoid / Simplify When:**
  - You only have 2–3 workers total—a single-tier Supervisor ([`01-supervisor-multi-agent.md`](./01-supervisor-multi-agent.md)) is simpler and cheaper.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why use Hierarchical Teams instead of a single flat Supervisor with 8 workers?</summary>

- **Concise Answer:** A flat supervisor with 8+ tools/workers suffers from routing errors and large context overhead. Grouping workers into team subgraphs keeps each supervisor focused on 2–4 choices and isolates team-internal state.
- **Go Deeper:** Team subgraphs can also be unit-tested and deployed independently by separate engineering squads.
- **Common Trap:** Sharing the full `messages` list across all tiers instead of summarizing at team boundaries.
</details>

<details>
<summary>2. [Intermediate] How do `recursion_limit` budgets interact between parent and child graphs?</summary>

- **Concise Answer:** When invoked via a wrapper node (`team.invoke(..., config={"recursion_limit": 8})`), the child graph has its own superstep budget independent of the parent's `recursion_limit`.
- **Go Deeper:** Always bound both inner and outer graphs so a runaway sub-team fails fast and surfaces a clear error to the parent wrapper (or triggers a fallback).
- **Common Trap:** Assuming the parent's `recursion_limit` automatically bounds a manually invoked child graph's inner loop.
</details>

<details>
<summary>3. [Advanced] How would you stream token/node events from inner team subgraphs to the client?</summary>

- **Concise Answer:** Attach subgraphs directly via `add_node` with shared keys (or forward `RunnableConfig`) and call `graph.stream(..., subgraphs=True)` / `{ subgraphs: true }` so events include the subgraph namespace path.
- **Go Deeper:** Namespace tuples identify exactly which team and worker emitted each event (`("research_team", "web_searcher")`).
- **Common Trap:** Invoking a child graph without forwarding `config` in Python/TS, which drops callback/streaming propagation.
</details>

---

## 10. Further Reading
- [LangGraph Python Docs](https://langchain-ai.github.io/langgraph/)
- [LangGraph JS/TS Docs](https://langchain-ai.github.io/langgraphjs/)
- [LangChain / LangGraph Docs](https://docs.langchain.com/)

---

**Navigation:** [Prev: Swarm & Handoffs](./02-swarm-and-handoffs.md) | [Module Index](./README.md) | [Next: Agentic RAG](./04-agentic-rag.md)
