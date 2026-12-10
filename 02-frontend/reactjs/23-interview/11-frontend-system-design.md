# Frontend System Design — Senior Interview Questions & Deep Dives

- **Topic**: `23-interview`
- **React version**: React 19.3
- **Tested with**: React 19.3, TanStack Query v5.108, `@tanstack/react-virtual` v3.14, Zustand v5.1
- **Bundle / compiler notes**: High-frequency state (keystrokes, 60fps drag/scroll, CRDT docs) must stay outside React state or be virtualized to protect INP (<200ms).

> Staff-level frontend system design interviews: Real-Time Collaborative Document Editor (Yjs CRDT vs OT), Infinite Virtualized Social Feed, Offline-First Mutation Queue with `BroadcastChannel`, and a structured System Design Rubric.

---

## System Design 1: Design a Real-Time Collaborative Document Editor (Notion / Google Docs)

### 1. Requirements & Constraints
- **Functional**: Rich-text editing, live multi-user cursors (presence), conflict-free concurrent edits, offline drafting with auto-sync.
- **Non-Functional**: <50ms typing latency, deterministic convergence on reconnect, bounded client memory.

### 2. High-Level Architecture
```text
+-------------------------------------------------------------------+
|                         React Editor Shell                        |
|   ui/: Toolbar, ParticipantAvatars, ConnectionBadge (props only)  |
|   model/: useEditorPresenceViewModel, useDocSyncViewModel         |
+-------------------------------------------------------------------+
                                  │
                                  ▼
+-------------------------------------------------------------------+
|   Imperative Engine (Outside React State!)                        |
|   [ Lexical / TipTap ContentEditable ] ◀──▶ [ Yjs CRDT Document ] |
|                                                │              │   |
|                                  y-indexeddb ◀─┘              └─▶ y-websocket
+-------------------------------------------------------------------+
```

### 3. Key Trade-offs: OT vs CRDT
- **Operational Transformation (OT)**: Requires a central server to transform and sequence every operation; struggles with true peer/offline divergence.
- **CRDT (Yjs / Automerge)**: Operations are mathematically commutative and associative. Offline peers converge deterministically upon reconnection without central locks.

### 4. React Performance Strategy
- **Never store raw document keystrokes in `useState`**: Re-rendering a React tree on every character destroys typing latency. Bind `contenteditable` directly to Yjs via Lexical/TipTap; React renders only the outer chrome (`ui/` toolbars, presence avatars) via `useSyncExternalStore` / awareness listeners.

---

## System Design 2: Design an Infinite Virtualized Social Feed with Optimistic Likes

### 1. Layered Ownership
- **`domain/`**: `FeedPost` type, `formatRelativeTime(isoDate, now)`, `PostSchema`.
- **`api/`**: `FeedApi` interface + `infiniteQueryOptions` (`useInfiniteQuery` cursor pagination) + `toggleLike(postId)`.
- **`model/`**: `useFeedViewModel(api)` flattens `pages`, manages optimistic cache updates (`cancelQueries` → `setQueryData` → rollback on `onError`), and exposes `{ posts, hasNextPage, isFetchingNextPage, onLoadMore, onToggleLike }`.
- **`ui/`**: `FeedList` uses `@tanstack/react-virtual` (`useVirtualizer`) to render only visible viewport rows + overscan, plus a `react-intersection-observer` sentinel at the bottom to trigger `onLoadMore`.

### 2. Why Virtualization + Cursor Pagination Matter
- **Offset pagination (`?page=5`)** drifts and duplicates posts when new items are inserted at the top; **cursor pagination (`?cursor=abc`)** is stable.
- **Virtualization** keeps DOM node count constant (~15–25 mounted rows) even after scrolling 5,000 posts, preventing memory bloat and layout thrashing.

---

## System Design 3: Design an Offline-First Mutation Queue & Cross-Tab Sync

### Architecture
1. **Outbox in IndexedDB (`api/` persistence adapter)**: When `navigator.onLine` is `false` or a network error occurs, mutations are queued in an IndexedDB outbox with an **idempotency key** (`crypto.randomUUID()`).
2. **Reconnect Flush**: Listen to `window.addEventListener('online', ...)` in `model/`/`api/` to drain the outbox FIFO and invalidate TanStack Query keys.
3. **Cross-Tab Sync (`BroadcastChannel`)**: Broadcast `{ type: 'INVALIDATE', queryKey }` over `BroadcastChannel` so other open tabs refresh or update auth logout state immediately without polling.

---

## Staff-Level System Design Interview Rubric (RADIO Framework)

1. **R — Requirements**: Clarify scale (100 vs 100k items), offline needs, a11y, and INP/LCP budgets.
2. **A — Architecture**: Draw `domain/` → `api/` → `state/` → `model/` → `ui/` boundaries and state ownership.
3. **D — Data Model**: Normalized vs cursor-paginated DTOs, Zod validation at the `api/`/`domain/` edge.
4. **I — Interface & APIs**: REST vs GraphQL vs WebSocket/SSE, optimistic updates, idempotency keys.
5. **O — Optimizations & Failure Modes**: Virtualization, `startTransition`, Error Boundaries, rate-limiting, offline outbox.

---

## System Design 4: Design a High-Frequency Financial / Telemetry Data Grid (100k Rows, Live Updates)

### Key Architectural Decisions
1. **Windowed Virtualization (Rows + Columns)**: Use `@tanstack/react-virtual` in `ui/` so only ~30 visible rows and visible columns mount in the DOM.
2. **Buffered WebSocket Batching (`api/` + `model/`)**: Never call `setState` on every WebSocket tick (e.g., 200 messages/sec). Buffer incoming ticks in a `Map<RowId, Tick>` and flush into TanStack Query cache or a Zustand store slice on a `requestAnimationFrame` or 100ms cadence.
3. **Web Worker Sorting & Filtering**: Offload sorting/aggregating 100k rows to a Web Worker so typing in the filter bar stays <16ms INP.
4. **Pure `ui/` Cells**: Each grid cell receives primitive props (`formattedPrice: string`, `trend: 'up' | 'down'`) so React Compiler 1.0 skips re-rendering unchanged cells.

---

## System Design 5: Design a Multi-Tenant Notification & Toast System

### Architecture (`shared/` + `state/` + `ui/`)
1. **`shared/notifier.ts`**: Define a `Notifier` port interface (`notify(toast: ToastInput): string; dismiss(id: string): void`).
2. **`state/toastStore.ts`**: Bounded FIFO queue (max 5 visible toasts) with auto-dismiss timers and pause-on-hover tracking.
3. **`ui/ToastViewport.tsx`**: Renders `aria-live="polite"` for info/success toasts and `role="alert"` (`aria-live="assertive"`) for critical errors, animated with Motion v15 `<AnimatePresence>` and `reducedMotion="user"`.

---

## Quick-Check Interview Traps

<details>
<summary>Trap 1: In a real-time feed, why can naive `queryClient.invalidateQueries()` on every WebSocket event overload the backend?</summary>

If 10,000 connected clients each trigger a full `GET /feed` refetch simultaneously when a WebSocket event arrives, it creates a thundering herd. Instead, patch the cache directly with `queryClient.setQueryData(...)` for small deltas, or debounce/jitter invalidations.

</details>

<details>
<summary>Trap 2: Why is `cursor` pagination preferred over `offset/limit` for infinite feeds?</summary>

When new items are prepended on the server, `offset=20` shifts and returns duplicate items from page 1. Cursor pagination (`after=post_982`) anchors to a stable item ID.

</details>

<details>
<summary>Trap 3: How do you prevent duplicate mutations when a user double-clicks a slow "Place Order" button?</summary>

Combine three layers: (1) disable the `ui/` submit button via `isSubmitting` from `model/`, (2) attach a per-intent **idempotency key** (`crypto.randomUUID()`) generated when the form opens in `model/`, and (3) deduplicate in-flight mutations in `api/` or on the server.

</details>

---

**Navigation:** [← Previous: Frontend Architecture](./10-architecture.md) | [Module Index](./README.md) | [Next: Coding Challenges →](./12-coding-challenges.md)
