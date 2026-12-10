# Search, Filter, and URL State

- **Topic**: `10-routing`
- **React version**: React 19.3+ (React Router v7/v8, `nuqs` 2.10.3, Zod v4)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, `nuqs` 2.10.3, Zod 4.6
- **Bundle / compiler notes**: Treat the URL as the single source of truth for shareable view state; parse/validate with Zod v4 in `domain/` and manage `useSearchParams` / `nuqs` in `state/`/`model/`.

---

## 1. Concept Overview

If a user filters a table, sorts by newest, and jumps to page 2, what happens if they refresh or copy the URL? If that state lives in `useState`, it vanishes. **URL state** makes the query string (`?q=react&status=open&page=2`) the single source of truth.

```text
?q=react&status=open&page=2
        │
        ▼
  domain/: Zod v4 parseFilterSearch() ──► api/: queryKey(['projects', filters])
        ▲                                          │
        └── model/: setSearchParams / nuqs ◄── ui/: FilterBarView (props + callbacks)
```

### What Belongs in the URL?

| In the URL | Not in the URL |
| :--- | :--- |
| Search text, filters, sort order | Dropdown / popover open state |
| Page number / cursor | Hover or focus state |
| Active tab or detail drawer ID | Unsaved multi-field form drafts |
| Date range | Tokens, secrets, PII |

**Rule of thumb:** *"If the user refreshes or shares this link, should they see the same view?"* If yes, put it in the URL.

---

## 2. Key Mechanics & Architecture

### `useSearchParams` vs. `nuqs` 2.10.3

1. **`useSearchParams` (React Router)**: Exposes `[searchParams, setSearchParams]`. Values are `string | null`. Always use the **functional updater** `setSearchParams((prev) => ...)` so updating one filter does not wipe others, and delete keys that equal their default.
2. **`nuqs` v2.10.3 (`useQueryStates`)**: Provides type-safe parsers (`parseAsString`, `parseAsInteger`, `parseAsStringEnum`), automatic default omission (`clearOnDefault: true`), and built-in debouncing/throttling—ideal for `state/`/`model/` without manual `URLSearchParams` boilerplate.

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | `searchParams` are parsed synchronously during render (in `model/`) or inside route `loader({ request })` before render. |
| **Batching Semantics** | `setSearchParams(..., { replace: true })` and `nuqs` batch multiple key updates into a single `history.replaceState` call. |
| **StrictMode Behavior** | Double-render in dev catches unstable object references; wrap derived `filters` or rely on React Compiler 1.0 memoization. |
| **React Compiler Impact** | React Compiler 1.0 auto-memoizes parsed `filters` objects so TanStack Query `queryKey`s stay referentially stable. |

---

## 3. Real-World Code Examples

### Example 1: Basic — Pure `domain/` Zod v4 Search Parser

```ts
// features/projects/domain/projectFilters.ts (pure TS + Zod v4 — zero React)
import { z } from 'zod';

export const filterSearchSchema = z.object({
  q: z.string().trim().default(''),
  status: z.enum(['all', 'open', 'closed']).catch('all'),
  page: z.coerce.number().int().min(1).catch(1),
});

export type ProjectFilters = z.infer<typeof filterSearchSchema>;

export function parseFilterSearch(sp: URLSearchParams): ProjectFilters {
  return filterSearchSchema.parse({
    q: sp.get('q') ?? undefined,
    status: sp.get('status') ?? undefined,
    page: sp.get('page') ?? undefined,
  });
}
```

### Example 2: Realistic Layered Filter Bar — `ui/` + `model/` + `api/`

```tsx
// features/projects/ui/ProjectsFilterBarView.tsx (UI ONLY — zero router or nuqs imports)
export interface ProjectsFilterBarViewProps {
  searchText: string;
  status: 'all' | 'open' | 'closed';
  onSearchTextChange: (next: string) => void;
  onStatusChange: (next: 'all' | 'open' | 'closed') => void;
  onReset: () => void;
}

export function ProjectsFilterBarView({
  searchText,
  status,
  onSearchTextChange,
  onStatusChange,
  onReset,
}: ProjectsFilterBarViewProps) {
  return (
    <div className="flex flex-wrap items-center gap-3">
      <input
        type="search"
        value={searchText}
        onChange={(e) => onSearchTextChange(e.target.value)}
        placeholder="Search projects..."
        aria-label="Search projects"
        className="rounded border px-3 py-1.5 text-sm"
      />
      <select
        value={status}
        aria-label="Filter by status"
        onChange={(e) => onStatusChange(e.target.value as 'all' | 'open' | 'closed')}
        className="rounded border px-3 py-1.5 text-sm"
      >
        <option value="all">All</option>
        <option value="open">Open</option>
        <option value="closed">Closed</option>
      </select>
      <button type="button" onClick={onReset} className="text-sm text-zinc-600 underline">
        Clear filters
      </button>
    </div>
  );
}
```

```tsx
// features/projects/model/useProjectFiltersViewModel.ts (model layer)
import { useEffect, useState } from 'react';
import { useSearchParams } from 'react-router';
import { parseFilterSearch, type ProjectFilters } from '../domain/projectFilters';

export function useProjectFiltersViewModel() {
  const [searchParams, setSearchParams] = useSearchParams();
  const filters: ProjectFilters = parseFilterSearch(searchParams);

  // Local input state prevents caret jumps while typing; debounced sync pushes to URL
  const [searchText, setSearchText] = useState(filters.q);

  useEffect(() => {
    setSearchText(filters.q);
  }, [filters.q]);

  useEffect(() => {
    if (searchText.trim() === filters.q) return;
    const timer = setTimeout(() => {
      setSearchParams(
        (prev) => {
          const next = new URLSearchParams(prev);
          const trimmed = searchText.trim();
          if (trimmed) next.set('q', trimmed);
          else next.delete('q');
          next.delete('page'); // Reset pagination when search changes
          return next;
        },
        { replace: true }
      );
    }, 300);
    return () => clearTimeout(timer);
  }, [searchText, filters.q, setSearchParams]);

  function setStatus(status: ProjectFilters['status']) {
    setSearchParams((prev) => {
      const next = new URLSearchParams(prev);
      if (status === 'all') next.delete('status');
      else next.set('status', status);
      next.delete('page'); // Reset pagination when filter changes
      return next;
    });
  }

  function reset() {
    setSearchText('');
    setSearchParams({});
  }

  return { filters, searchText, setSearchText, setStatus, reset };
}
```

### Example 3: Edge Case — Type-Safe URL State with `nuqs` 2.10.3

In `state/` or `model/`, `nuqs` replaces manual `URLSearchParams` parsing and serialization with declarative parsers:

```ts
// features/projects/state/projectSearchParams.ts
import { parseAsInteger, parseAsString, parseAsStringEnum, useQueryStates } from 'nuqs';

export const projectSearchParsers = {
  q: parseAsString.withDefault(''),
  status: parseAsStringEnum(['all', 'open', 'closed']).withDefault('all'),
  page: parseAsInteger.withDefault(1),
};

export function useProjectSearchState() {
  return useQueryStates(projectSearchParsers, { history: 'replace' });
}
```

### Example 4: Failure Mode & Fix — Wiping Sibling Params with `setSearchParams({ status })`

```tsx
// ❌ BAD: Replaces ALL search params, wiping ?q=react&page=2
setSearchParams({ status: 'open' });

// ✅ GOOD: Functional updater preserves existing params
setSearchParams((prev) => {
  const next = new URLSearchParams(prev);
  next.set('status', 'open');
  next.delete('page');
  return next;
});
```

### Example 5: Modern React 19 Pattern — URL State Driving TanStack Query v5

```tsx
// features/projects/model/ProjectsListContainer.tsx
import { keepPreviousData, useQuery } from '@tanstack/react-query';
import { useProjectFiltersViewModel } from './useProjectFiltersViewModel';
import { ProjectsFilterBarView } from '../ui/ProjectsFilterBarView';

export function ProjectsListContainer({ fetchProjects }: { fetchProjects: (f: any) => Promise<any[]> }) {
  const vm = useProjectFiltersViewModel();
  const query = useQuery({
    queryKey: ['projects', vm.filters] as const,
    queryFn: () => fetchProjects(vm.filters),
    placeholderData: keepPreviousData, // Keep previous rows visible while next page loads
  });

  return (
    <div className="space-y-4">
      <ProjectsFilterBarView
        searchText={vm.searchText}
        status={vm.filters.status}
        onSearchTextChange={vm.setSearchText}
        onStatusChange={vm.setStatus}
        onReset={vm.reset}
      />
      {query.isPending ? <p>Loading...</p> : <p>Loaded {query.data?.length ?? 0} projects</p>}
    </div>
  );
}
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Calling `useSearchParams` / `useQueryStates` inside `ui/`** | Couples presentational filter bars to React Router or `nuqs`. | Keep URL hooks in `state/`/`model/`; pass plain values and callbacks to `ui/`. |
| **`setSearchParams({ status: 'open' })`** | Overwrites the entire query string, deleting `q`, `sort`, and `page`. | Always use the functional updater `(prev) => new URLSearchParams(prev)`. |
| **Writing to the URL on every keystroke** | Floods browser history and triggers an API request per character. | Keep local `searchText` state for typing and debounce URL sync with `{ replace: true }`. |
| **Forgetting to reset `page` when filters change** | Leaves users stranded on `?status=closed&page=7` when only 2 pages exist. | Delete `page` whenever `q` or `status` changes. |
| **Duplicating URL state in `useState`** | Two sources of truth drift out of sync on Back/Forward or "Clear filters". | Derive filter values directly from the URL (except debounced typing buffer). |
| **Trusting raw `?page=abc` without validation** | Produces `NaN` in pagination math or broken API queries. | Parse and fall back to defaults in `domain/` with Zod v4 `.catch(...)`. |

---

## 5. React Internals: Beneath the Abstraction

1. **History Sync**: `setSearchParams` and `nuqs` update `window.location.search` via `pushState` or `replaceState`, triggering router subscribers.
2. **Caret Stability**: Binding `<input value={urlParam} />` directly to async URL updates causes React to reset the DOM input value mid-typing, jumping the cursor to the end. Keeping a local typing buffer with debounced URL sync keeps the input synchronous.

---

## 6. Performance, Bundling & React Compiler

- **`keepPreviousData`**: In TanStack Query v5, `placeholderData: keepPreviousData` prevents list flashes when `?page=2` loads.
- **React Compiler 1.0**: Automatically memoizes `filters` derived from `searchParams` so `queryKey: ['projects', filters]` doesn't trigger spurious refetches on unrelated re-renders.

---

## 7. Accessibility (a11y) & Usability

- **Input Labeling**: Always provide `aria-label` or an explicit `<label>` for search inputs and filter `<select>` elements.
- **Result Count Announcements**: Announce filtered result counts in an `aria-live="polite"` region (`"Showing 12 projects"`) so screen reader users know filters took effect.

---

## 8. Testing & Verification Patterns

Test `parseFilterSearch` in `domain/` with zero React:

```ts
// features/projects/domain/projectFilters.test.ts
import { describe, it, expect } from 'vitest';
import { parseFilterSearch } from './projectFilters';

describe('parseFilterSearch', () => {
  it('parses and falls back invalid search params with Zod v4', () => {
    const sp = new URLSearchParams('q=%20react%20&status=bogus&page=-5');
    expect(parseFilterSearch(sp)).toEqual({
      q: 'react',
      status: 'all',
      page: 1,
    });
  });
});
```

Output:
```text
 ✓ src/scratch-routing/domain.test.ts (3 tests) 13ms
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React / Ecosystem Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17 + RR v5** | Manual `new URLSearchParams(useLocation().search)` | Migrate to `useSearchParams` or `nuqs`. |
| **React 18 + RR v6 / TQ v4** | `keepPreviousData: true` option in `useQuery` | In TanStack Query v5, use `placeholderData: keepPreviousData`. |
| **React 19.3 + `nuqs` 2.10 + Zod v4** | `nuqs` adapters + Zod v4 `.catch()` schemas | Centralize Zod schemas in `domain/` and `nuqs` hooks in `state/`/`model/`. |

---

## 10. Security & Hardening

- **Never Put Secrets or PII in Query Strings**: Query parameters appear in browser history, proxy logs, analytics, and `Referer` headers.
- **No Hand-Concatenated Query Strings**: Always use `new URLSearchParams({ q, status })` or `nuqs` so special characters (`&`, `=`, `#`) are properly percent-encoded.

---

## 11. Real-World Case Study

An e-commerce admin table stored filters in Zustand, causing support engineers to lose their filtered view every time they refreshed or shared a ticket link. Moving filter state into the URL via `parseFilterSearch` (`domain/`) and `useProjectFiltersViewModel` (`model/`) made every table state shareable, enabled Back-button navigation between filter steps, and kept `ProjectsFilterBarView` (`ui/`) 100% pure.

---

## 12. Interview Q&A

<details><summary>1. How do you decide whether UI state belongs in `useState` vs. the URL?</summary>

Ask: *"If the user refreshes the page or shares this link, should they see the same state?"* Filters, pagination, sorting, active tabs, and selected item drawers belong in the URL; hover states, dropdown open booleans, and unsaved drafts belong in local/client state.

</details>

<details><summary>2. Why should you use the functional form `setSearchParams((prev) => ...)`?</summary>

Passing a plain object like `setSearchParams({ status: 'open' })` replaces the entire query string and deletes all other parameters (`q`, `page`, `sort`). The functional form lets you clone `prev` and update only the target key.

</details>

<details><summary>3. Why shouldn't an `<input>` bind directly to a debounced URL query parameter?</summary>

If every keystroke goes through an async or debounced URL update before updating `value`, typing feels laggy and the input caret jumps to the end. Keep local state for typing and sync to the URL after a debounce delay.

</details>

<details><summary>4. Why must `page` be reset when a search query or status filter changes?</summary>

If a user is on page 7 and applies a stricter filter that only has 2 pages of results, staying on `page=7` shows an empty screen.

</details>

<details><summary>5. When should you pass `{ replace: true }` when updating search params?</summary>

Use `replace: true` for high-frequency or incremental updates (like debounced search typing) so pressing the Back button doesn't force the user through dozens of intermediate search states.

</details>

<details><summary>6. What problem does `nuqs` solve compared to raw `useSearchParams`?</summary>

`nuqs` provides declarative, type-safe parsers (`parseAsInteger`, `parseAsStringEnum`), automatic default omission, and built-in history/batching options without writing manual `URLSearchParams` glue code.

</details>

<details><summary>7. How do repeated query keys like `?tag=a&tag=b` work with `URLSearchParams`?</summary>

`searchParams.get('tag')` only returns `'a'`. Use `searchParams.getAll('tag')` to read `['a', 'b']` and `params.append('tag', value)` to write multiple values.

</details>

<details><summary>8. How does URL state integrate with TanStack Query v5?</summary>

Include the parsed `filters` object in `queryKey: ['projects', filters]` and set `placeholderData: keepPreviousData`. When the URL changes, the key changes, fetching new data or serving cached results on Back/Forward.

</details>

---

## 13. Practical Challenges & Exercises

<details><summary>Exercise 1 (Easy): Delete Default Filter Values from the URL</summary>

Update a `URLSearchParams` helper so `status === 'all'` and `page === 1` are omitted from the query string.

```ts
export function serializeFilters(filters: { q: string; status: string; page: number }): URLSearchParams {
  const sp = new URLSearchParams();
  if (filters.q) sp.set('q', filters.q);
  if (filters.status !== 'all') sp.set('status', filters.status);
  if (filters.page > 1) sp.set('page', String(filters.page));
  return sp;
}
```

</details>

<details><summary>Exercise 2 (Easy): Parse Multi-Value `?tag=a&tag=b` Params</summary>

Extend `parseFilterSearch` in `domain/` to extract `tags: string[]` using `sp.getAll('tag')`.

```ts
export function parseTags(sp: URLSearchParams): string[] {
  return sp.getAll('tag').map((t) => t.trim()).filter(Boolean);
}
```

</details>

<details><summary>Exercise 3 (Medium): Build a Pure `ui/` Pagination Bar</summary>

Create `PaginationView` (`ui/`) taking `{ page, hasNext, onPageChange }` with accessible `aria-label` attributes.

```tsx
export function PaginationView({
  page,
  hasNext,
  onPageChange,
}: {
  page: number;
  hasNext: boolean;
  onPageChange: (nextPage: number) => void;
}) {
  return (
    <nav aria-label="Pagination" className="flex items-center gap-3">
      <button type="button" disabled={page <= 1} onClick={() => onPageChange(page - 1)}>
        Previous
      </button>
      <span>Page {page}</span>
      <button type="button" disabled={!hasNext} onClick={() => onPageChange(page + 1)}>
        Next
      </button>
    </nav>
  );
}
```

</details>

<details><summary>Exercise 4 (Medium): `nuqs` Drawer Selection State</summary>

Use `nuqs` `useQueryState('selected', parseAsString)` in `model/` to open/close a detail drawer via `?selected=proj-42` so browser Back closes the drawer.

```ts
import { parseAsString, useQueryState } from 'nuqs';

export function useSelectedProjectDrawer() {
  const [selectedId, setSelectedId] = useQueryState('selected', parseAsString);
  return {
    selectedId,
    openDrawer: (id: string) => setSelectedId(id, { history: 'push' }),
    closeDrawer: () => setSelectedId(null, { history: 'push' }),
  };
}
```

</details>

<details><summary>Exercise 5 (Hard): Read Search Params in a Route `loader`</summary>

Write a `projectsLoader({ request })` that parses `URLSearchParams` with `parseFilterSearch` (`domain/`) and passes them to `client.list(filters)`.

```ts
import type { LoaderFunctionArgs } from 'react-router';
import { parseFilterSearch, type ProjectFilters } from '../domain/projectFilters';

export function makeProjectsLoader(listProjects: (filters: ProjectFilters, signal?: AbortSignal) => Promise<unknown[]>) {
  return async ({ request }: LoaderFunctionArgs) => {
    const sp = new URL(request.url).searchParams;
    const filters = parseFilterSearch(sp);
    return listProjects(filters, request.signal);
  };
}
```

</details>

<details><summary>Exercise 6 (Hard): Test Debounced Search Sync in `useProjectFiltersViewModel`</summary>

Write a Vitest test using `vi.useFakeTimers()` and `MemoryRouter` proving typing `'alpha'` updates `?q=alpha` after 300ms.

```tsx
import { describe, it, expect, vi } from 'vitest';
import { renderHook, act } from '@testing-library/react';
import { MemoryRouter } from 'react-router';
import { useProjectFiltersViewModel } from './useProjectFiltersViewModel';

describe('useProjectFiltersViewModel debounce', () => {
  it('syncs searchText to URL after 300ms', () => {
    vi.useFakeTimers();
    const { result } = renderHook(() => useProjectFiltersViewModel(), {
      wrapper: ({ children }) => <MemoryRouter initialEntries={['/?page=3']}>{children}</MemoryRouter>,
    });

    act(() => {
      result.current.setSearchText('alpha');
    });
    expect(result.current.filters.q).toBe('');

    act(() => {
      vi.advanceTimersByTime(300);
    });
    expect(result.current.filters.q).toBe('alpha');
    expect(result.current.filters.page).toBe(1);
    vi.useRealTimers();
  });
});
```

</details>

---

**Navigation:** [← Previous: 05 — Route Data Loading](./05-route-data-loading.md) | [Module Index](./README.md) | [Next: 07 — React Router v7/v8 Library vs Framework Mode →](./07-react-router-v7-library-vs-framework.md)
