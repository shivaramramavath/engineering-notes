# LangGraph v1.x Glossary (`GLOSSARY.md`)

> A–Z reference of 55+ LangGraph v1.x terms across Python and TypeScript, linked to the modules (`00`–`08`) where each concept is covered in depth.

---

## A
- **`add_conditional_edges` / `addConditionalEdges`:** Graph builder method that routes execution to one or more downstream nodes based on a routing function's return value ([`01-core`](./01-core/04-conditional-edges-and-loops.md)).
- **`add_messages` / `messagesStateReducer`:** Built-in message reducer that appends new messages and updates or removes existing messages by `id` ([`01-core`](./01-core/02-reducers-in-depth.md)).
- **Agentic RAG:** Retrieval workflow implemented as a graph with document grading, query rewriting, and fallback edges ([`04-patterns`](./04-patterns/04-agentic-rag.md)).
- **`Annotation.Root`:** TypeScript state schema builder defining state channels, default factories, and reducer functions ([`01-core`](./01-core/01-state-schemas.md)).
- **`AsyncPostgresSaver` / `AsyncSqliteSaver`:** Asynchronous Python checkpointer implementations for non-blocking graph persistence ([`03-persistence-and-memory`](./03-persistence-and-memory/00-checkpointers.md)).

## B
- **`BaseStore`:** Abstract key-value and semantic-search interface for cross-thread long-term memory (`InMemoryStore`, `PostgresStore`) ([`03-persistence-and-memory`](./03-persistence-and-memory/05-long-term-memory-with-the-store.md)).
- **Bounded Cycle:** A graph loop constrained by a conditional exit edge, `RemainingSteps`, or `recursion_limit` so it cannot run infinitely ([`01-core`](./01-core/06-recursion-limits-and-termination.md)).

## C
- **`CachePolicy`:** Node-level caching configuration (`key_func`, `ttl`) backed by `InMemoryCache` or Redis to skip redundant node executions ([`01-core`](./01-core/08-caching-and-deferred-nodes.md)).
- **Channel:** Internal state slot managed by a reducer (overwrite, append, or custom merge) across supersteps ([`01-core`](./01-core/02-reducers-in-depth.md)).
- **Checkpointer:** Persistence backend (`InMemorySaver`/`MemorySaver`, `SqliteSaver`, `PostgresSaver`, `RedisSaver`) that saves a state snapshot after every superstep ([`03-persistence-and-memory`](./03-persistence-and-memory/00-checkpointers.md)).
- **`checkpoint_id`:** Unique identifier of a specific state snapshot within a thread, used for time-travel replay and forking ([`03-persistence-and-memory`](./03-persistence-and-memory/07-time-travel-and-forking.md)).
- **`checkpoint_ns`:** Namespace isolating checkpoint histories for parent graphs vs. nested subgraphs ([`03-persistence-and-memory`](./03-persistence-and-memory/01-threads-and-multi-tenancy.md)).
- **`Command`:** Control-flow return value (`Command(update=..., goto=..., resume=...)`) combining state updates, dynamic routing, and interrupt resumption ([`01-core`](./01-core/05-command-and-send.md), [`03-persistence-and-memory`](./03-persistence-and-memory/03-interrupts-and-resume-patterns.md)).
- **`Command.PARENT`:** Target constant instructing a subgraph node's `Command(goto=...)` to route in the parent graph ([`04-patterns`](./04-patterns/02-swarm-and-handoffs.md)).
- **`compile()`:** Method that validates a `StateGraph`, attaches an optional `checkpointer`, `store`, and `cache`, and returns an executable `CompiledStateGraph` ([`01-core`](./01-core/03-nodes-and-edges.md)).
- **`configurable`:** Dictionary/object inside `RunnableConfig` carrying runtime identifiers such as `thread_id` and `checkpoint_id` ([`01-core`](./01-core/09-config-and-runtime-context.md)).
- **`create_agent` / `createAgent`:** Current LangChain v1.x middleware-based agent constructor running on LangGraph, replacing deprecated `create_react_agent` ([`00-setup`](./00-setup/01-versions-and-migration-guide.md), [`02-agents`](./02-agents/01-prebuilt-vs-custom-agents.md)).
- **`create_react_agent` / `createReactAgent` (Deprecated):** Legacy prebuilt LangGraph agent helper superseded by `create_agent` / `createAgent` or custom `StateGraph` ([`00-setup`](./00-setup/01-versions-and-migration-guide.md)).

## D
- **Deferred Node (`defer=True`):** Node whose execution is postponed until all upstream parallel branches complete, ideal for fan-in aggregation ([`01-core`](./01-core/08-caching-and-deferred-nodes.md)).
- **Durable Execution:** Ability of a checkpointed graph or `@entrypoint` workflow to survive crashes and resume from the last completed superstep or `@task` ([`03-persistence-and-memory`](./03-persistence-and-memory/02-durable-execution-and-resuming.md)).

## E
- **Elastic License 2.0 (`langgraph-api`):** Source-available license governing the LangGraph Agent Server / Platform (requiring `LANGGRAPH_CLOUD_LICENSE_KEY` for production self-hosting), distinct from the MIT-licensed core libraries ([`05-production`](./05-production/05-deployment-options.md)).
- **`END`:** Built-in terminal sentinel node indicating a branch or graph execution has completed ([`01-core`](./01-core/03-nodes-and-edges.md)).
- **`@entrypoint` / `entrypoint`:** Functional API decorator/wrapper that turns a standard Python or TypeScript function into a checkpointable workflow ([`01-core`](./01-core/00-graph-api-vs-functional-api.md)).
- **Evaluator-Optimizer:** Cyclic pattern pairing a generator node with a critic/evaluator node until output meets a quality threshold or step cap ([`04-patterns`](./04-patterns/05-evaluator-optimizer.md)).

## F
- **Fan-Out / Fan-In:** Parallel execution of dynamically spawned branches (via `Send`) followed by reducer or deferred-node aggregation ([`04-patterns`](./04-patterns/06-map-reduce.md)).
- **Forking (Time Travel):** Calling `update_state` at a historical `checkpoint_id` to create a new execution branch without mutating prior history ([`03-persistence-and-memory`](./03-persistence-and-memory/07-time-travel-and-forking.md)).
- **Functional API:** Imperative LangGraph programming model using `@entrypoint` and `@task` instead of explicit `StateGraph` nodes and edges ([`01-core`](./01-core/00-graph-api-vs-functional-api.md)).

## G
- **`get_state` / `getState`:** Method reading the latest persisted `StateSnapshot` for a `thread_id` ([`03-persistence-and-memory`](./03-persistence-and-memory/07-time-travel-and-forking.md)).
- **`get_state_history` / `getStateHistory`:** Method iterating through all historical `StateSnapshot`s for a thread in reverse chronological order ([`03-persistence-and-memory`](./03-persistence-and-memory/07-time-travel-and-forking.md)).
- **Graph API:** Declarative LangGraph programming model defining `StateGraph`, typed state schemas, nodes, and edges ([`01-core`](./01-core/00-graph-api-vs-functional-api.md)).
- **Guardrail Node:** Dedicated pre-model or post-model node validating inputs, PII, or tool permissions before routing onward ([`04-patterns`](./04-patterns/07-router-and-guardrail-nodes.md)).

## H
- **Handoff:** Direct peer-to-peer transfer of control from one agent node to another using `Command(goto=...)` ([`04-patterns`](./04-patterns/02-swarm-and-handoffs.md)).
- **Hierarchical Teams:** Multi-level multi-agent architecture where a top-level supervisor coordinates subgraphs that each contain their own supervisor and workers ([`04-patterns`](./04-patterns/03-hierarchical-teams.md)).
- **Human-in-the-Loop (HITL):** Pausing graph execution via `interrupt()` to collect human approval, edits, or input before resuming with `Command(resume=...)` ([`03-persistence-and-memory`](./03-persistence-and-memory/03-interrupts-and-resume-patterns.md)).

## I
- **Idempotency:** Property ensuring a side effect executes at most once even if an interrupted node re-executes from its start upon resume ([`03-persistence-and-memory`](./03-persistence-and-memory/02-durable-execution-and-resuming.md)).
- **`InMemorySaver` / `MemorySaver`:** Built-in ephemeral checkpointer for local development and unit tests ([`03-persistence-and-memory`](./03-persistence-and-memory/00-checkpointers.md)).
- **`interrupt(value)`:** Primitive that pauses graph execution, persists state to the checkpointer, and surfaces `value` to the caller; resuming via `Command(resume=...)` **re-executes the interrupted node from its start** ([`03-persistence-and-memory`](./03-persistence-and-memory/03-interrupts-and-resume-patterns.md)).

## L
- **`LANGGRAPH_STRICT_MSGPACK=true`:** Security environment flag restricting msgpack checkpoint deserialization to safe, allow-listed types ([`05-production`](./05-production/04-security.md)).
- **Long-Term Memory:** Cross-thread user or domain knowledge stored in a `BaseStore` rather than thread-scoped checkpoint state ([`03-persistence-and-memory`](./03-persistence-and-memory/05-long-term-memory-with-the-store.md)).

## M
- **Map-Reduce:** Pattern using `Send` to dispatch variable numbers of parallel worker tasks and a reducer to combine results ([`04-patterns`](./04-patterns/06-map-reduce.md)).
- **MCP Tools in Graphs:** Binding tools exposed by Model Context Protocol servers into `ToolNode` or custom graph nodes ([`02-agents`](./02-agents/04-mcp-tools-in-graphs.md)).
- **`MessagesState` / `MessagesAnnotation`:** Prebuilt state definitions providing a `messages` channel wired to `add_messages` / `messagesStateReducer` ([`01-core`](./01-core/01-state-schemas.md)).

## N
- **Node:** A Python function/callable or TypeScript function that receives current state (and optional `RunnableConfig`/`Runtime`) and returns a partial state update or `Command` ([`01-core`](./01-core/03-nodes-and-edges.md)).

## P
- **`PostgresSaver`:** Production-grade checkpointer persisting graph snapshots in PostgreSQL ([`03-persistence-and-memory`](./03-persistence-and-memory/00-checkpointers.md)).
- **Pregel:** Bulk Synchronous Parallel (BSP) execution engine underlying LangGraph's superstep model ([`01-core`](./01-core/03-nodes-and-edges.md)).

## R
- **`recursion_limit` / `recursionLimit`:** Configuration cap on the maximum number of supersteps a graph may execute before raising `GraphRecursionError` ([`01-core`](./01-core/06-recursion-limits-and-termination.md)).
- **`RedisSaver`:** Checkpointer storing graph state in Redis (requires Redis 8.0+ or Redis Stack with RedisJSON + RediSearch) ([`03-persistence-and-memory`](./03-persistence-and-memory/00-checkpointers.md)).
- **Reducer:** Function attached to a state field/channel that merges a node's partial update into the existing state value ([`01-core`](./01-core/02-reducers-in-depth.md)).
- **`RemainingSteps`:** Managed state channel tracking how many supersteps remain before hitting `recursion_limit` ([`01-core`](./01-core/06-recursion-limits-and-termination.md)).
- **`RemoveMessage`:** Special message directive consumed by `add_messages` / `messagesStateReducer` to delete specific messages from state ([`03-persistence-and-memory`](./03-persistence-and-memory/06-summarising-and-trimming-state.md)).
- **`RetryPolicy`:** Node-level retry configuration (`max_attempts`, `initial_interval`, `backoff_factor`, `retry_on`) ([`01-core`](./01-core/07-node-retries-and-error-handling.md)).

## S
- **`Send(node, payload)`:** Routing primitive returned from conditional edges to spawn parallel node executions with custom per-branch payloads ([`01-core`](./01-core/05-command-and-send.md)).
- **`SqliteSaver`:** Lightweight file-backed checkpointer for local persistence and single-node prototypes ([`03-persistence-and-memory`](./03-persistence-and-memory/00-checkpointers.md)).
- **`START`:** Built-in entry sentinel node connecting graph inputs to the first node(s) ([`01-core`](./01-core/03-nodes-and-edges.md)).
- **`StateGraph`:** Core builder class for defining stateful, cyclic agent workflows ([`01-core`](./01-core/00-graph-api-vs-functional-api.md)).
- **Streaming Modes:** Output channels (`values`, `updates`, `messages`, `custom`, `debug`) controlling what `.stream()` / `.astream()` emits ([`02-agents`](./02-agents/02-streaming-modes.md), [`08-cheatsheets`](./08-cheatsheets/01-streaming-interrupts-and-patterns.md)).
- **Subgraph:** A compiled `StateGraph` embedded as a node inside a parent graph for modularity and state encapsulation ([`04-patterns`](./04-patterns/00-subgraphs-and-state-mapping.md)).
- **Superstep:** One synchronous Pregel execution round where all active nodes run concurrently and their updates are committed before the next round ([`01-core`](./01-core/03-nodes-and-edges.md)).
- **Supervisor:** Central coordinator node that delegates tasks to specialist worker agents and synthesizes their outputs ([`04-patterns`](./04-patterns/01-supervisor-multi-agent.md)).
- **Swarm:** Decentralized multi-agent topology where agents hand off control directly to peers via `Command(goto=...)` ([`04-patterns`](./04-patterns/02-swarm-and-handoffs.md)).

## T
- **`@task` / `task`:** Functional API unit of work whose return value is memoized in the checkpointer so replays skip completed tasks ([`01-core`](./01-core/00-graph-api-vs-functional-api.md), [`03-persistence-and-memory`](./03-persistence-and-memory/02-durable-execution-and-resuming.md)).
- **`thread_id`:** Required identifier inside `config["configurable"]` scoping checkpoint history to a single conversation or workflow run ([`03-persistence-and-memory`](./03-persistence-and-memory/01-threads-and-multi-tenancy.md)).
- **`ToolNode`:** Prebuilt node that executes `tool_calls` from the latest `AIMessage` and returns `ToolMessage`s ([`02-agents`](./02-agents/00-tool-node-and-the-tool-calling-loop.md)).
- **`tools_condition` / `toolsCondition`:** Prebuilt conditional router that directs to `ToolNode` if the latest `AIMessage` contains `tool_calls`, or `END` otherwise ([`02-agents`](./02-agents/00-tool-node-and-the-tool-calling-loop.md)).

## U
- **`update_state` / `updateState`:** Method allowing external callers or HITL workflows to patch persisted thread state or fork from a checkpoint ([`03-persistence-and-memory`](./03-persistence-and-memory/04-approval-and-edit-workflows.md)).

---

**Navigation:** [Track README](./README.md) | [Full Index](./INDEX.md) | [Roadmap](./ROADMAP.md) | [Contributing](./CONTRIBUTING.md)
