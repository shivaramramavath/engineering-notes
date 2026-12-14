# Server State vs Client State vs URL State

> **Intent:** Partition frontend state by ownership and lifecycle—Server State (remote cache), Client UI State (ephemeral session memory), and URL State (router query/path)—so cached data never drifts from the database and shareable views survive refreshes.

| Attribute | Value |
| :--- | :--- |
| **Level** | Beginner |
| **Area** | Frontend |
| **Prerequisites** | None (Foundations) |
| **Datastores** | Client State (In-Memory Query Cache, Component/Store Memory, URL / History API) |
| **Estimated Time** | 20–25 min |
| **Status** | Complete |

---

## Table of Contents
- [1. Problem](#1-problem)
- [2. The Naive Approach (and Why It Fails)](#2-the-naive-approach-and-why-it-fails)
- [3. Forces and Constraints](#3-forces-and-constraints)
- [4. The Pattern](#4-the-pattern)
- [5. Pseudocode & JavaScript Implementation](#5-pseudocode--javascript-implementation)
- [6. Sequence Diagram](#6-sequence-diagram)
- [7. Data Model & Constraints Required](#7-data-model--constraints-required)
- [8. Trace Tables (Naive vs Fixed)](#8-trace-tables-naive-vs-fixed)
- [9. Round Trips, Locks & Consistency Level](#9-round-trips-locks--consistency-level)
- [10. Failure Modes & Edge Cases](#10-failure-modes--edge-cases)
- [11. Security & Privacy Notes](#11-security--privacy-notes)
- [12. Datastore Variants](#12-datastore-variants)
- [13. Test Checklist](#13-test-checklist)
- [14. When NOT to Use It](#14-when-not-to-use-it)
- [15. Related Patterns](#15-related-patterns)
- [16. Interview Questions](#16-interview-questions)
- [17. Exercises](#17-exercises)
- [18. Summary](#18-summary)
- [19. Further Reading](#19-further-reading)

---

## 1. Problem

A product catalog page displays a user's shopping cart badge, a filterable list of shoes (`?page=2&sort=price&q=shoes`), and a "Filter Drawer Open" toggle. In many codebases, all three are dumped into a single global Redux/Zustand store or copied into component state on mount.

Within weeks, three distinct bugs appear:
1. **Stale Server Copies:** Another tab (or a background webhook) updates an order or user profile on the backend, but the client's copied `state.user` remains frozen until a hard reload.
2. **Broken Shareability & Back Button:** A user filters to `page=2`, `sort=price`, `q=shoes`, copies the URL to Slack, and their teammate lands on page 1 with empty filters because the filter state lived only in React/store memory.
3. **Bloated Cache Coupling:** Toggling a modal (`isFilterDrawerOpen`) triggers unnecessary re-renders or gets persisted into `localStorage` alongside server records, causing hydration mismatches.

## 2. The Naive Approach (and Why It Fails)

```js
// Naive: copying server data and URL filters into one undifferentiated global store
const appStore = {
  user: null,          // Server State copied into local store
  orders: [],          // Server State copied into local store
  page: 1,             // URL State trapped in memory
  sort: "relevance",   // URL State trapped in memory
  query: "",           // URL State trapped in memory
  isModalOpen: false,  // Client UI State
};

async function mountCatalogPage() {
  const res = await fetch(`/api/products?page=${appStore.page}&sort=${appStore.sort}&q=${appStore.query}`);
  appStore.orders = await res.json(); // No TTL, no invalidation, no URL sync
}
```

**Why this fails:**
- **No ownership boundary:** `appStore.user` has no `fetchedAt` timestamp, no `staleTime`, and no invalidation hook when a mutation succeeds. Once copied, it immediately begins drifting from the backend database.
- **Lost navigation history:** Pressing the browser Back button after changing `appStore.page` from `1` to `2` leaves the page on `2` or navigates away from the app entirely because `window.location.search` never changed.
- **Unnecessary serialization:** Putting ephemeral UI state (`isModalOpen`) in the same bucket as server data encourages developers to persist everything or nothing, either leaking stale data across sessions or wiping UI state on background refetches.

## 3. Forces and Constraints

- **Ownership:** Backend DB owns Server State; the client only holds a *time-bounded cache* of it. The Browser Router / History API owns URL State. Component or session memory owns Client UI State.
- **Persistence & Shareability:** URL State must survive `F5` refresh and URL copy-paste. Client UI State usually resets on hard reload (unless explicitly persisted like `sidebarCollapsed`). Server State must be revalidated from the network.
- **Concurrency:** Server State can change independently of the current browser tab (other users, other tabs, background jobs).
- **Coupling:** Query parameters in URL State (`?page=2&sort=price&q=shoes`) act as the *input key* to Server State queries, but must not be duplicated in a separate store that can go out of sync with `location.search`.

## 4. The Pattern

Classify every piece of frontend state into one of three buckets before writing any code:

| State Kind | Owner | Examples | Storage |
| :--- | :--- | :--- | :--- |
| **Server State** | Backend DB (cached on client) | User profile, orders, feed | Query cache (TTL + invalidation) |
| **Client UI State** | Browser session | Modal open, sidebar collapsed, draft input | Component / store memory |
| **URL State** | Router / Shareable URL | `?page=2&sort=price&q=shoes` | Query params / path |

**Core Rule:** Never copy server state into local client state and let them drift; keep URL state in the URL so refresh & back-button work.

```mermaid
flowchart TD
    URL["URL State (Router / Query Params)<br/>?page=2&sort=price&q=shoes"] -->|"Derives Query Key"| Cache["Server State Cache<br/>(TTL + ETag + Invalidation)"]
    Cache -->|"Stale / Missing"| API["Backend API & DB<br/>(Source of Truth)"]
    API -->|"200 / 304 Response"| Cache
    UI["Client UI State<br/>(Modal open, draft text)"] -->|"Local Events Only"| View["Rendered UI"]
    Cache -->|"Read-only Snapshot"| View
    URL -->|"Active Filters / Route"| View
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode
```pseudo
INTERFACE UrlRouter
    FUNCTION getQueryParams() -> Map<String, String>
    FUNCTION pushQueryParams(params: Map<String, String>) -> Void
    FUNCTION onPopState(callback: Function) -> Unsubscribe
END INTERFACE

INTERFACE ServerCache
    FUNCTION getOrFetch(key: String, fetcher: Function, staleTimeMs: Integer) -> Result
    FUNCTION invalidate(prefix: String) -> Void
END INTERFACE

FUNCTION CatalogController(router: UrlRouter, cache: ServerCache, uiState: Map)
    FUNCTION loadFromUrl()
        params = router.getQueryParams()
        page = PARSE_INT(params.get("page") OR "1")
        sort = params.get("sort") OR "price"
        q = params.get("q") OR ""
        key = "products:" + page + ":" + sort + ":" + q
        RETURN cache.getOrFetch(key, () -> FETCH("/api/products", params), 30000)
    END FUNCTION

    FUNCTION onFilterChange(newFilters)
        router.pushQueryParams(newFilters)   // URL is the single source of truth
        // Listener on URL change triggers loadFromUrl()
    END FUNCTION

    FUNCTION toggleDrawer()
        uiState.set("drawerOpen", NOT uiState.get("drawerOpen")) // Pure client UI state
    END FUNCTION
END FUNCTION
```

### Clean JavaScript Implementation
```js
// Dependency-free state coordinator separating URL State, Server Cache, and Client UI State

export function createCatalogCoordinator({ router, serverCache, fetcher }) {
  // 1. Client UI State: ephemeral, never stored in URL or Server Cache
  const uiState = {
    isFilterDrawerOpen: false,
    draftSearchInput: "",
  };

  function readUrlState() {
    const params = new URLSearchParams(router.getSearch());
    return {
      page: Math.max(1, Number.parseInt(params.get("page") ?? "1", 10) || 1),
      sort: params.get("sort") ?? "price",
      q: params.get("q") ?? "",
    };
  }

  function buildCacheKey(urlState) {
    return `products:page=${urlState.page}&sort=${urlState.sort}&q=${encodeURIComponent(urlState.q)}`;
  }

  // 2. Server State: derived from URL State, never copied into mutable local state
  async function loadProducts({ signal } = {}) {
    const urlState = readUrlState();
    const key = buildCacheKey(urlState);

    return serverCache.getOrFetch(
      key,
      async () => {
        const qs = new URLSearchParams({
          page: String(urlState.page),
          sort: urlState.sort,
          q: urlState.q,
        });
        return fetcher(`/api/products?${qs.toString()}`, { signal });
      },
      { staleTimeMs: 30_000 }
    );
  }

  // 3. URL State mutation: updates URL first; navigation listener triggers reload
  function setFilters(patch) {
    const current = readUrlState();
    const next = { ...current, ...patch };
    const qs = new URLSearchParams();
    if (next.page > 1) qs.set("page", String(next.page));
    if (next.sort) qs.set("sort", next.sort);
    if (next.q) qs.set("q", next.q);
    router.pushSearch(qs.toString());
  }

  function toggleFilterDrawer() {
    uiState.isFilterDrawerOpen = !uiState.isFilterDrawerOpen;
    return uiState.isFilterDrawerOpen;
  }

  function setDraftSearchInput(text) {
    uiState.draftSearchInput = text;
  }

  return {
    readUrlState,
    loadProducts,
    setFilters,
    toggleFilterDrawer,
    setDraftSearchInput,
    getUiState: () => ({ ...uiState }),
  };
}
```

### Step-by-Step Explanation
1. **`uiState` isolation:** `isFilterDrawerOpen` and `draftSearchInput` live in local session memory. Toggling the drawer never touches the URL or invalidates the server cache.
2. **`readUrlState()` as the single source of truth for filters:** Rather than storing `page`, `sort`, and `q` in a JS variable, we parse `router.getSearch()` on demand. Refreshing the page or clicking Back/Forward automatically produces the right values.
3. **Cache key derivation (`buildCacheKey`):** Server State is keyed by the serialized URL parameters. Changing `sort` from `price` to `rating` creates a distinct cache entry instead of overwriting the previous list.
4. **`serverCache.getOrFetch(...)`:** Server data stays inside the query cache with a `staleTimeMs` (`30_000` ms). Components read snapshots from the cache rather than cloning arrays into mutable local state.
5. **`setFilters(patch)` writes to the URL, not a local store:** Updating a filter pushes a new query string to the router; the router's `popstate` / navigation subscription then calls `loadProducts()`.

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    participant U as User
    participant UI as Client UI State
    participant R as URL Router
    participant C as Server Cache
    participant API as Backend API

    U->>UI: Click "Open Filters"
    UI-->>U: isFilterDrawerOpen = true (0 network calls)

    U->>R: Select sort="price", page=2
    R->>R: pushState(?page=2&sort=price&q=shoes)
    R->>C: loadProducts(key="products:page=2&sort=price&q=shoes")
    alt Cache Hit & Fresh (< 30s)
        C-->>U: Return cached products immediately
    else Cache Miss or Stale
        C->>API: GET /api/products?page=2&sort=price&q=shoes
        API-->>C: 200 OK { items, total }
        C-->>U: Store with fetchedAt & render
    end

    U->>R: Press Browser Back Button
    R->>C: popstate -> loadProducts(key="products:page=1...")
    C-->>U: Instant cache hit for page 1
```

## 7. Data Model & Constraints Required

Client-side state shape and cache record structure:

```sql
-- Conceptual client-side state & cache schema (mirrors backend ownership)
-- 1. Server Cache Entry (In-memory Map<cacheKey, CacheRecord>)
--    cacheKey: TEXT PRIMARY KEY  (e.g. 'products:page=2&sort=price&q=shoes')
--    data: JSONB                 (immutable snapshot from server)
--    fetchedAt: BIGINT           (epoch ms)
--    staleTimeMs: INTEGER        (e.g. 30000)
--    etag: TEXT                  (optional conditional request validator)

-- 2. URL State (Browser History / Location)
--    pathname: '/catalog'
--    search: '?page=2&sort=price&q=shoes'
--    Constraint: Every parameter has a deterministic default & parser.

-- 3. Client UI State (Component / Store Memory)
--    isFilterDrawerOpen: BOOLEAN
--    draftSearchInput: TEXT      (uncommitted keystrokes before submit/debounce)
```

## 8. Trace Tables (Naive vs Fixed)

**Naive (All state in one global store):**
| Step | User Action | Global Store | URL (`location.search`) | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Opens catalog | `page: 1, orders: [...]` | `""` | Renders page 1 |
| 2 | Selects `page=2, q=shoes` | `page: 2, q: "shoes"` | `""` (not updated) | Fetches page 2 |
| 3 | Copies URL & shares link | — | `""` | Teammate lands on page 1 (broken shareability) |
| 4 | Presses Browser Back | `page: 2` (unchanged) | Leaves site | Back button exits app instead of returning to page 1 |

**Fixed (Separated Server, Client UI, URL State):**
| Step | User Action | Client UI State | URL State | Server Cache | Outcome |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Opens catalog | `drawerOpen: false` | `""` | `products:page=1...` | Renders page 1 |
| 2 | Selects `page=2, q=shoes` | `drawerOpen: false` | `?page=2&q=shoes` | `products:page=2&q=shoes` | Fetches page 2; URL updated |
| 3 | Copies URL & shares link | — | `?page=2&q=shoes` | Cold cache on teammate | Teammate fetches exact same view |
| 4 | Presses Browser Back | `drawerOpen: false` | `""` | Cache hit for `page=1` | Instant back navigation to page 1 |

## 9. Round Trips, Locks & Consistency Level

- **Client UI State:** 0 network round trips; synchronous in-memory read/write; strict local consistency.
- **URL State:** 0 network round trips for `history.pushState`; synchronous URL update; triggers Server Cache lookup only if the derived cache key is missing or stale.
- **Server State:** 0 round trips when fresh (`now - fetchedAt < staleTimeMs`); 1 round trip (`GET`) when stale or invalidated; eventual consistency with backend DB (bounded by `staleTimeMs` and mutation invalidation).

## 10. Failure Modes & Edge Cases

| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Form initialized from Server State** | User edits `user.name` in an input; background refetch overwrites their typing | Separate `draftName` (Client UI State) initialized once from Server State when the form opens, or track `isDirty`. |
| **Malformed URL params** | User tampers with `?page=-99` or `?page=abc` | Clamp and validate in `readUrlState()` (`Math.max(1, parseInt(...) \|\| 1)`); fall back to safe defaults. |
| **Sensitive data in URL** | Putting `token`, `email`, or `ssn` in query params leaks them to browser history & `Referer` headers | Never store PII or secrets in URL State; keep them in Server State or `HttpOnly` cookies. |
| **High-frequency keystrokes in URL** | Calling `pushState` on every keystroke pollutes browser Back history | Keep `draftSearchInput` in Client UI State; commit to URL with `replaceState` (debounced) or `pushState` on submit. |

## 11. Security & Privacy Notes

- **URL State is public by default:** Query parameters appear in browser history, server access logs, proxy logs, and `Referer` headers. Never put passwords, session tokens, or PII in URL State.
- **Server Cache isolation on logout:** When a user logs out or switches tenants, you MUST clear the entire Server State cache (`serverCache.clear()`) so the next user on a shared browser cannot read cached responses from the previous session.

## 12. Datastore Variants

- **Client State (TanStack Query / SWR):** Stores Server State in an in-memory `Map` with `staleTime`, `gcTime`, and tag/prefix invalidation.
- **Client State (Zustand / Redux / Context):** Best reserved for Client UI State (theme, modal stack, active wizard step) rather than duplicating REST/GraphQL payloads.
- **URL State (Browser History API / React Router / Next.js Router):** Stores route params, pagination cursors, sort order, and active filters in `URLSearchParams`.
- **Browser Storage (`localStorage` / `sessionStorage`):** Optional persistence layer for non-sensitive Client UI State (e.g., `sidebarCollapsed: true`), never as an authoritative store for Server State.
- **PostgreSQL / MySQL / SQLite / Redis (Backend):** The true owners of Server State; expose `ETag` / `Last-Modified` or version numbers so the client's Server State cache can revalidate cheaply.

## 13. Test Checklist

- [ ] Navigating to `?page=2&sort=price&q=shoes` on a cold browser renders page 2 with `price` sort and `shoes` query.
- [ ] Pressing the browser Back button after changing filters restores the previous URL params and renders the matching cached/fetched data.
- [ ] Toggling a modal or sidebar (`Client UI State`) does not mutate the URL or trigger a network request.
- [ ] Mutating a server resource invalidates the matching Server State cache keys without wiping unrelated Client UI State.
- [ ] Logging out clears all Server State cache entries.

## 14. When NOT to Use It

- **Purely static or single-screen widgets** (e.g., an embedded calculator) that have no backend API and no shareable navigation state—Client UI State alone suffices.
- **Ephemeral wizard steps or sensitive multi-step checkout inputs** where putting intermediate state in the URL would break if a user shares the link mid-checkout.

## 15. Related Patterns

- [UI State Machines](./01-ui-state-machines.md)
- [Where Validation Lives](./02-where-validation-lives.md)
- [Stale-While-Revalidate](../01-data-fetching/01-stale-while-revalidate.md)
- [Pagination and Infinite Scroll](../01-data-fetching/03-pagination-and-infinite-scroll.md)

## 16. Interview Questions

1. **Why shouldn't you copy fetched API data into a Redux/Zustand store and manage it manually?**
   <details><summary>Answer</summary>Once you copy server data into local client state, it loses its freshness metadata (`fetchedAt`, `staleTime`), deduplication, and invalidation lifecycle. You end up re-implementing a worse query cache by hand while risking stale UI after mutations or background updates.</details>
2. **Which state belongs in the URL vs Client UI State?**
   <details><summary>Answer</summary>State that defines *what* resource/view the user is looking at and should survive a page refresh or link share (pagination, search query, sort order, active tab) belongs in URL State. Ephemeral interaction state (modal open/closed, hover state, uncommitted draft text) belongs in Client UI State.</details>
3. **How do you handle a form that edits Server State without background refetches overwriting user input?**
   <details><summary>Answer</summary>Initialize a local Client UI State draft when the form opens (e.g., `draft = structuredClone(serverRecord)`), mark it dirty on edit, and only re-sync from Server State when the form is clean or explicitly reset.</details>

## 17. Exercises

1. Audit an existing frontend feature and label every state variable as **Server**, **Client UI**, or **URL** state; identify any server state that was accidentally copied into component state.
2. Refactor a search page so `q`, `sort`, and `page` are read directly from `URLSearchParams`, using `history.replaceState` for debounced search typing and `history.pushState` for page changes.

## 18. Summary

- **Server State** is owned by the backend database; the frontend only holds a cached snapshot managed with TTL and invalidation.
- **Client UI State** is owned by the browser session (modals, sidebars, uncommitted form drafts).
- **URL State** is owned by the router (`?page=2&sort=price&q=shoes`) so refresh, link sharing, and browser Back/Forward work reliably.

## 19. Further Reading

- [MDN: History API (`pushState` / `replaceState` / `popstate`)](https://developer.mozilla.org/en-US/docs/Web/API/History_API)
- [TanStack Query: Does TanStack Query replace Redux/MobX?](https://tanstack.com/query/latest/docs/framework/react/guides/does-this-replace-client-state)

---
**Navigation:** [Previous: —](—) | [Section Index](./README.md) | [Next: UI State Machines](./01-ui-state-machines.md)
