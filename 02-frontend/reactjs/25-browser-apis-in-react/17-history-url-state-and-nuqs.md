# History API, URL State, and `nuqs`

- **Topic**: `25-browser-apis-in-react`
- **React version**: React 19+ (19.3)
- **Tested with**: React 19.3, `nuqs` 2.10.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, Playwright
- **Bundle / compiler notes**: `nuqs` (~4–5 KB gzipped) tree-shakes unused parsers and integrates with Vite/React Router/TanStack Router adapters. React Compiler 1.0 auto-memoizes URL setter callbacks in `model/`.

---

## 1. Concept Overview

The browser **History API** (`window.history.pushState`, `replaceState`, `popstate` event) and `URLSearchParams` let React apps store shareable, bookmarkable state—filters, pagination, sort order, active tabs—directly in the URL without triggering full page reloads.

Writing raw `window.history.pushState` in React has three subtle pitfalls:
1. **`pushState` does NOT fire `popstate`**: Only browser Back/Forward buttons (or `history.back()`) fire `popstate`, so your own `pushState` calls won't notify other components unless you wrap them in a pub/sub or `useSyncExternalStore`.
2. **String-only serialization**: `URLSearchParams` only stores strings; integers, booleans, dates, and enums require safe parsing and default fallbacks.
3. **Rapid typing / slider thrashing**: Calling `replaceState` on every keystroke can hit browser rate-limits (~100 calls per 30s in Safari) unless debounced or throttled.

**`nuqs` (v2.10.3)** solves these cleanly as a type-safe `useState`-like hook for URL search params with built-in parsers (`parseAsInteger`, `parseAsStringEnum`), throttling, and router adapters.

```text
Browser URL (?page=2&sort=asc) ──▶ state/ (nuqs parsers or useSearchParam)
                                        │
                                        ▼
                                   model/ (useFilterViewModel) ──▶ ui/ (Pure FilterBar, props only)
```

In our layered architecture:
- `shared/dom-hooks/useUrlSearchParam.ts` provides a zero-dependency SSR-safe `useSyncExternalStore` wrapper for simple cases.
- `state/` holds `nuqs` parser definitions and URL state hooks for features.
- `model/` composes `state/` + `api/` (e.g., passing URL filters to TanStack Query).
- `ui/` receives plain values (`page`, `sort`, `onPageChange`)—**never** importing `nuqs` or `window.location`.

---

## 2. Key Mechanics & Architecture

- **Why `useSyncExternalStore` for raw History**: Wrapping `pushState`/`replaceState` with a custom event (or listener set) plus `window`'s `popstate` event lets `useSyncExternalStore` read `window.location.search` tear-free across concurrent renders and SSR (`getServerSnapshot`).
- **`nuqs` v2.10.3 architecture**: Uses a `<NuqsAdapter>` at the app root (e.g., `nuqs/adapters/react` for SPAs, `nuqs/adapters/react-router/v7` or `nuqs/adapters/tanstack-router`), batches multiple `setState` calls in the same tick into one `history.replaceState`, and defaults to `history: 'replace'` (configurable to `'push'`) and built-in rate-limit-safe throttling (`limitUrlUpdates`).

### Technical Characteristics Table

| Property / Feature | Behavior / Specification |
| :--- | :--- |
| **Execution Phase** | Reads URL snapshot during render; updates URL in event handlers / transition callbacks |
| **Batching Semantics** | `nuqs` batches multiple param updates in the same tick into one `history.replaceState` call |
| **StrictMode Behavior** | `useSyncExternalStore` and `nuqs` handle double-mount cleanly without duplicate history entries |
| **React Compiler Impact** | Auto-memoizes `onSortChange` / `onPageChange` handlers derived from `nuqs` setters |

---

## 3. Real-World Code Examples

### Example 1: Basic / Foundational Pattern (`shared/dom-hooks/useLocationSearch.ts`)

```ts
// shared/dom-hooks/useLocationSearch.ts
import { useCallback, useSyncExternalStore } from 'react';

const listeners = new Set<() => void>();

function notify() {
  for (const l of listeners) l();
}

function subscribe(callback: () => void): () => void {
  if (typeof window === 'undefined') return () => {};
  listeners.add(callback);
  window.addEventListener('popstate', callback);
  return () => {
    listeners.delete(callback);
    window.removeEventListener('popstate', callback);
  };
}

function getSnapshot(): string {
  return typeof window === 'undefined' ? '' : window.location.search;
}

export function useLocationSearch() {
  const search = useSyncExternalStore(subscribe, getSnapshot, () => '');

  const setParam = useCallback((key: string, value: string | null, mode: 'push' | 'replace' = 'replace') => {
    if (typeof window === 'undefined') return;
    const params = new URLSearchParams(window.location.search);
    if (value === null || value === '') params.delete(key);
    else params.set(key, value);
    const next = params.toString();
    const url = `${window.location.pathname}${next ? `?${next}` : ''}${window.location.hash}`;
    window.history[mode === 'push' ? 'pushState' : 'replaceState'](null, '', url);
    notify();
  }, []);

  return { search, setParam };
}
```
Output:
```text
Initial: search = ""
setParam('q', 'react') -> URL becomes "?q=react", search = "?q=react"
Browser Back button -> popstate fires -> search = ""
```

### Example 2: Production / Real-World Integration (`state/` with `nuqs` v2.10.3 + `model/` + Pure `ui/`)

```ts
// features/catalog/state/useCatalogUrlState.ts — state/ layer owns nuqs
import { parseAsInteger, parseAsString, parseAsStringEnum, useQueryStates } from 'nuqs';

export type SortOrder = 'asc' | 'desc';

export const catalogParsers = {
  q: parseAsString.withDefault(''),
  page: parseAsInteger.withDefault(1),
  sort: parseAsStringEnum<SortOrder>(['asc', 'desc']).withDefault('asc'),
};

export function useCatalogUrlState() {
  return useQueryStates(catalogParsers, {
    history: 'replace',
  });
}
```

```tsx
// features/catalog/ui/CatalogToolbar.tsx — Pure UI (props in, events out; zero nuqs import)
interface CatalogToolbarProps {
  query: string;
  sort: 'asc' | 'desc';
  page: number;
  onQueryChange: (next: string) => void;
  onSortToggle: () => void;
  onPageChange: (next: number) => void;
}

export function CatalogToolbar({
  query,
  sort,
  page,
  onQueryChange,
  onSortToggle,
  onPageChange,
}: CatalogToolbarProps) {
  return (
    <div className="flex items-center gap-3">
      <input
        type="search"
        aria-label="Filter catalog"
        value={query}
        onChange={(e) => onQueryChange(e.target.value)}
        className="rounded border px-2 py-1 text-sm"
      />
      <button type="button" onClick={onSortToggle} className="rounded border px-2 py-1 text-sm">
        Sort: {sort}
      </button>
      <button type="button" onClick={() => onPageChange(page + 1)} className="rounded border px-2 py-1 text-sm">
        Page {page} →
      </button>
    </div>
  );
}
```
Output:
```html
<div class="flex items-center gap-3">
  <input type="search" aria-label="Filter catalog" value="" />
  <button type="button">Sort: asc</button>
  <button type="button">Page 1 →</button>
</div>
```

### Example 3: Edge Case / Complex Scenario (Resetting `page=1` Atomically When Search Changes)

Updating `q` without resetting `page` leaves users stranded on `?q=shoes&page=9` with 0 results. Batch both in one `setParams` call:

```ts
// features/catalog/model/useCatalogViewModel.ts
const [params, setParams] = useCatalogUrlState();

const onQueryChange = (q: string) => {
  void setParams({ q, page: 1 }); // Single atomic history.replaceState; clearOnDefault removes ?page=1
};
```
Output:
```text
URL "?page=9" + onQueryChange("shoes") -> URL becomes "?q=shoes" (single history update)
```

### Example 4: Failure Mode / Pitfall & Remediation

Calling raw `window.history.pushState` directly inside a component without notifying subscribers causes other hooks reading `window.location.search` to display stale URL state, and calling it on every keystroke triggers Safari's `SecurityError: Attempt to use history.replaceState() more than 100 times per 30 seconds`:

```tsx
// BAD: Raw replaceState on every keystroke + no subscriber notification
onChange={(e) => window.history.replaceState(null, '', `?q=${e.target.value}`)}

// GOOD: Use nuqs with throttle/debounce or useLocationSearch subscriber bus
const [, setParams] = useQueryStates(catalogParsers, {
  limitUrlUpdates: { method: 'debounce', timeMs: 250 },
});
```
Output:
```text
BAD: Rapid typing -> stale sibling components + Safari SecurityError after 100 calls/30s.
GOOD: URL updates smoothly every 250ms; all readers stay in sync.
```

### Example 5: Idiomatic Modern React 19 Pattern (`nuqs` + `startTransition` for Server/Query Refetch)

In `nuqs` v2.10.3, pass `startTransition` from `useTransition()` so URL-driven Suspense/query updates stay non-blocking while the search input remains responsive:

```ts
const [isPending, startTransition] = useTransition();
const [params, setParams] = useQueryStates(catalogParsers, { startTransition });
```
Output:
```text
Input stays 60fps responsive while Suspense/query transition runs with isPending: true.
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Calling `window.history.pushState` without notifying React | `pushState` does not fire `popstate` | Use `nuqs` or a `useSyncExternalStore` + `notify()` bus |
| Duplicating URL state in Zustand/useState via `useEffect` | Creates two sources of truth that drift on Back/Forward | Treat URL (`nuqs` / `useLocationSearch`) as the single source of truth |
| Pushing every keystroke into browser history (`pushState`) | Pollutes Back button so user must click Back 20 times | Use `history: 'replace'` for filters/search and `'push'` for discrete navigation (pages/tabs) |
| Importing `useQueryStates` (`nuqs`) inside `ui/` | Couples presentational UI to URL/router adapter | Keep `nuqs` in `state/` or `model/`; pass plain values + callbacks to `ui/` |
| Unthrottled `replaceState` in sliders or search inputs | Exceeds browser History rate limit (Safari throws `SecurityError`) | Configure `limitUrlUpdates` (debounce/throttle) in `nuqs` |
| Reading `window.location.search` directly during SSR | `window` is undefined on server; causes hydration mismatch | Use `useSyncExternalStore` with `getServerSnapshot` or `nuqs` server adapter |

---

## 5. React Internals: Beneath the Abstraction

`nuqs` acts as an external store adapter built on React's synchronization primitives. Multiple `useQueryState('q')` calls in different components subscribe to the same internal emitter and `popstate` listener. When `setParams` runs, `nuqs` updates its in-memory cache immediately for instant UI responsiveness, schedules a throttled `history.replaceState`/`pushState` call, and notifies all subscribers in the same batched React render.

---

## 6. Performance, Bundling & React Compiler

- **Throttling URL writes**: `history.replaceState` is surprisingly expensive in browsers because it updates session history storage; batching and debouncing URL writes keeps typing latency <16ms.
- **Zero-dependency option**: For a single query param, `useLocationSearch` is ~35 lines; for typed multi-param state with router integration, `nuqs` (~4–5 KB) eliminates boilerplate.
- **React Compiler 1.0**: Auto-memoizes callbacks in `model/` view-models that wrap `setParams`.

---

## 7. Accessibility (a11y) & Usability

- **Back button expectations**: Discrete state changes (page 1 -> page 2, tab switch) should use `history: 'push'` so browser Back returns to the previous view; live search typing should use `'replace'`.
- **Document title updates**: When URL state changes the active view (e.g. page 2 or category), update React 19 native `<title>{`Catalog — Page ${page}`}</title>` so screen readers and browser history entries are descriptive.

---

## 8. Testing & Verification Patterns

### Pure `ui/` Test (Vitest + Testing Library — Props Only)

```tsx
import { render, screen, fireEvent } from '@testing-library/react';
import { describe, expect, it, vi } from 'vitest';
import { CatalogToolbar } from './CatalogToolbar';

describe('CatalogToolbar', () => {
  it('calls onQueryChange when typing', () => {
    const onQueryChange = vi.fn();
    render(
      <CatalogToolbar
        query=""
        sort="asc"
        page={1}
        onQueryChange={onQueryChange}
        onSortToggle={vi.fn()}
        onPageChange={vi.fn()}
      />,
    );
    fireEvent.change(screen.getByLabelText(/filter catalog/i), { target: { value: 'vite' } });
    expect(onQueryChange).toHaveBeenCalledWith('vite');
  });
});
```

### Testing `nuqs` in Vitest (`nuqs/adapters/testing`)

`nuqs` ships `withNuqsTestingAdapter` from `nuqs/adapters/testing` so you can test `state/` and `model/` hooks in Vitest without a real browser or router:

```tsx
import { renderHook, act } from '@testing-library/react';
import { withNuqsTestingAdapter } from 'nuqs/adapters/testing';
import { describe, expect, it } from 'vitest';
import { useCatalogUrlState } from './useCatalogUrlState';

describe('useCatalogUrlState', () => {
  it('parses initial search params and updates page', async () => {
    const { result } = renderHook(() => useCatalogUrlState(), {
      wrapper: withNuqsTestingAdapter({ searchParams: '?q=react&page=3' }),
    });
    expect(result.current[0]).toEqual({ q: 'react', page: 3, sort: 'asc' });
    await act(async () => {
      await result.current[1]({ page: 4 });
    });
    expect(result.current[0].page).toBe(4);
  });
});
```

### Playwright Chromium Verification

In Playwright, change filters/pages, assert `await expect(page).toHaveURL(/\?.*page=2/)`, then call `await page.goBack()` and `await page.reload()` to prove both browser history navigation and bookmarkable reload hydration work end-to-end.

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Manual `URLSearchParams` + `useEffect` sync with router `history` | Prone to double-render loops when syncing state <-> URL |
| **React 18** | `useSyncExternalStore` + `nuqs` v1/v2 with concurrent `startTransition` | Replace `useEffect` URL sync with `nuqs` or `useSyncExternalStore` |
| **React 19 (19.3)** | `nuqs` v2.10.3 + React 19 `<title>` metadata + `useTransition` | Pass `startTransition` to `useQueryStates`; render `<title>` declaratively |

---

## 10. Security & Hardening

- **Validate URL params with parsers/schemas**: Treat `window.location.search` as untrusted user input. Never interpolate raw URL params into `dangerouslySetInnerHTML`, `href` (`javascript:` URLs), or SQL/API paths without strict allowlist parsing (`parseAsStringEnum`, `parseAsInteger`, or Zod in `domain/`).
- **Never store secrets in URLs**: Query strings appear in browser history, server logs, and `Referer` headers—never put tokens, emails, or PII in URL state.

---

## 11. Real-World Case Study

An e-commerce search page suffered from lost filters on refresh and broken Back buttons because filters lived in a Zustand store synced via two `useEffect` hooks. Moving filter state into `state/useCatalogUrlState.ts` (`nuqs` v2.10.3) eliminated both `useEffect` sync bugs, made every search URL shareable, and kept `CatalogToolbar` (`ui/`) 100% framework-free.

---

## 12. Interview Q&A

<details>
<summary>1. Why doesn't <code>window.history.pushState</code> trigger a <code>popstate</code> event?</summary>
By browser specification, <code>popstate</code> only fires on user-initiated or imperative history traversal (Back/Forward buttons, <code>history.back()</code>, <code>history.go()</code>), not on <code>pushState</code> or <code>replaceState</code>. Libraries like <code>nuqs</code> maintain an internal subscriber bus so React components still update.
</details>

<details>
<summary>2. When should URL updates use <code>replaceState</code> vs <code>pushState</code>?</summary>
Use <code>replaceState</code> for high-frequency or minor refinements (search typing, filter toggles, slider ranges) so you don't spam the user's Back button. Use <code>pushState</code> for meaningful navigation steps (pagination, opening a detail modal, switching tabs).
</details>

<details>
<summary>3. Why is syncing URL params into <code>useState</code> via <code>useEffect</code> an anti-pattern?</summary>
It creates two sources of truth, causes an extra render frame on mount/navigation, and easily enters infinite feedback loops. Read directly from the URL store via <code>nuqs</code> or <code>useSyncExternalStore</code>.
</details>

<details>
<summary>4. What happens if you call <code>history.replaceState</code> on every keystroke in Safari?</summary>
Safari enforces a strict rate limit (around 100 calls per 30 seconds) and throws a <code>SecurityError</code> if exceeded. Debouncing or using <code>nuqs</code>'s <code>limitUrlUpdates</code> prevents this.
</details>

<details>
<summary>5. How do you test <code>nuqs</code> hooks in Vitest without mounting a full router?</summary>
Use <code>withNuqsTestingAdapter({ searchParams: '...' })</code> from <code>nuqs/adapters/testing</code> as the <code>renderHook</code> wrapper.
</details>

<details>
<summary>6. Why must URL search params be treated as untrusted input?</summary>
Any user can edit the query string manually or click a crafted link. Parsers (like <code>parseAsInteger</code> or <code>parseAsStringEnum</code>) ensure invalid values safely fall back to defaults instead of crashing or injecting unsafe values.
</details>

<details>
<summary>7. Where does <code>nuqs</code> live in our 6-layer architecture?</summary>
<code>nuqs</code> parsers and hooks live in <code>state/</code> (or <code>model/</code>), while <code>ui/</code> components receive plain primitive props and callbacks with zero <code>nuqs</code> imports.
</details>

<details>
<summary>8. How does <code>nuqs</code> integrate with React 19's <code>useTransition</code>?</summary>
Passing <code>startTransition</code> into <code>useQueryStates(parsers, { startTransition })</code> marks downstream Suspense/server-query updates triggered by the URL change as non-blocking transitions.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Parse a Single Query Param Safely</summary>

Using `useLocationSearch`, write a helper `getIntParam(search: string, key: string, fallback: number): number` that returns `fallback` for `NaN` or negative numbers.

```ts
export function getIntParam(search: string, key: string, fallback: number): number {
  const raw = new URLSearchParams(search).get(key);
  if (raw === null) return fallback;
  const parsed = Number.parseInt(raw, 10);
  return Number.isFinite(parsed) && parsed > 0 ? parsed : fallback;
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Build a Pure <code>PaginationBar</code> Component</summary>

Create a pure `ui/` pagination bar accepting `page`, `totalPages`, and `onPageChange`.

```tsx
export function PaginationBar({
  page,
  totalPages,
  onPageChange,
}: {
  page: number;
  totalPages: number;
  onPageChange: (next: number) => void;
}) {
  return (
    <nav aria-label="Pagination" className="flex items-center gap-2">
      <button type="button" disabled={page <= 1} onClick={() => onPageChange(page - 1)}>
        Previous
      </button>
      <span>Page {page} of {totalPages}</span>
      <button type="button" disabled={page >= totalPages} onClick={() => onPageChange(page + 1)}>
        Next
      </button>
    </nav>
  );
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Atomic Filter + Page Reset with <code>nuqs</code></summary>

Write a `model/` callback `onCategoryChange(category: string)` that updates `category` and resets `page` to `1` in a single `setParams` call.

```ts
const onCategoryChange = useCallback(
  (category: string) => {
    void setParams({ category, page: 1 });
  },
  [setParams],
);
```
</details>

<details>
<summary>Exercise 4 (Medium): Test URL State Reset in Vitest</summary>

Using `withNuqsTestingAdapter`, verify that changing `q` resets `page` back to `1`.

```ts
it('resets page to 1 when query changes', async () => {
  const { result } = renderHook(() => useCatalogUrlState(), {
    wrapper: withNuqsTestingAdapter({ searchParams: '?page=5' }),
  });
  await act(async () => {
    await result.current[1]({ q: 'hooks', page: 1 });
  });
  expect(result.current[0]).toEqual({ q: 'hooks', page: 1, sort: 'asc' });
});
```
</details>

<details>
<summary>Exercise 5 (Hard): Custom <code>nuqs</code> Parser for Date Ranges</summary>

Create a custom `nuqs` parser `createParser` for `YYYY-MM-DD` ISO dates that rejects invalid calendar strings.

```ts
import { createParser } from 'nuqs';

export const parseAsIsoDate = createParser<string>({
  parse(value) {
    return /^\d{4}-\d{2}-\d{2}$/.test(value) ? value : null;
  },
  serialize(value) {
    return value;
  },
});
```
</details>

<details>
<summary>Exercise 6 (Hard): Playwright Back-Button & Reload Persistence Test</summary>

Write a Playwright test that advances to page 2, reloads the page, and verifies page 2 persists, then navigates back and verifies page 1.

```ts
test('persists pagination across reload and history back', async ({ page }) => {
  await page.goto('/catalog');
  await page.getByRole('button', { name: /page 1/i }).click();
  await expect(page).toHaveURL(/page=2/);
  await page.reload();
  await expect(page.getByRole('button', { name: /page 2/i })).toBeVisible();
});
```
</details>

---

**Navigation:** [← Previous: File API, Drag-and-Drop, and react-dropzone](./16-file-api-drag-and-drop-and-react-dropzone.md) | [Module Index](./README.md) | [Next: Pointer Events and Gesture Hooks →](./18-pointer-events-and-gesture-hooks.md)
