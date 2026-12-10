# nuqs (`nuqs`)

- **Category**: State Management / Routing
- **Package**: `nuqs`
- **Version tested**: `2.10.3` (verified late 2026)
- **Maintenance status**: Active
- **Architecture layer**: `state/` | `model/`

---

## 1. Purpose & When to Use (and Not Use)

`nuqs` is a type-safe search-parameter (`?q=...&page=2`) state manager for React. It gives URL query strings a `useState`-like API backed by typed parsers (`parseAsString`, `parseAsInteger`, `parseAsStringLiteral`, `parseAsJson`), built-in debouncing/throttling, history `push` vs `replace` control, and adapters for React Router, TanStack Router, Next.js, and plain React SPAs.

**Use it when:**
- Managing shareable, bookmarkable UI state: search queries, table filters, sort order, pagination, active tabs.
- You want URL state parsed and serialized safely without manual `URLSearchParams` boilerplate.

**Do NOT use it when:**
- Storing sensitive data (tokens, PII) or large ephemeral payloads (form drafts, modal hover state) — keep those in `state/` (Zustand) or React state, never in the URL.

---

## 2. Installation & Setup

```bash
npm install nuqs
```

Wrap your app root with the adapter matching your router (e.g., `NuqsAdapter` from `nuqs/adapters/react-router/v7`, `nuqs/adapters/tanstack-router`, or `nuqs/adapters/react` for plain SPAs):

```tsx
// src/app/Providers.tsx
import { NuqsAdapter } from 'nuqs/adapters/react-router/v7';
import type { ReactNode } from 'react';

export function Providers({ children }: { children: ReactNode }) {
  return <NuqsAdapter>{children}</NuqsAdapter>;
}
```

---

## 3. Minimal Layered Example

Keep `nuqs` parsers in `state/` and consume them inside `model/`. The `ui/` component receives plain values and callbacks.

```ts
// src/features/catalog/state/catalogSearchParams.ts
import {
  parseAsInteger,
  parseAsString,
  parseAsStringLiteral,
  useQueryStates,
} from 'nuqs';

export const SORT_OPTIONS = ['relevance', 'price-asc', 'price-desc'] as const;
export type CatalogSort = (typeof SORT_OPTIONS)[number];

export const catalogParsers = {
  q: parseAsString.withDefault(''),
  page: parseAsInteger.withDefault(1),
  sort: parseAsStringLiteral(SORT_OPTIONS).withDefault('relevance'),
};

export function useCatalogUrlState() {
  return useQueryStates(catalogParsers, {
    history: 'replace',
    shallow: true,
  });
}
```

```ts
// src/features/catalog/model/useCatalogToolbarViewModel.ts
import { useCatalogUrlState, type CatalogSort } from '../state/catalogSearchParams';

export function useCatalogToolbarViewModel() {
  const [params, setParams] = useCatalogUrlState();

  return {
    query: params.q,
    page: params.page,
    sort: params.sort,
    onQueryChange: (q: string) => void setParams({ q, page: 1 }, { limitUrlUpdates: { method: 'debounce', timeMs: 250 } }),
    onSortChange: (sort: CatalogSort) => void setParams({ sort, page: 1 }),
  };
}
```

---

## 4. Key API Reference

| Export / Hook / Component | Role | Layer | Notes |
| :--- | :--- | :--- | :--- |
| `useQueryState(key, parser)` | Single URL search param hook | `state/` / `model/` | Returns `[value, setValue]` |
| `useQueryStates(parsers, opts)` | Atomic multi-param URL hook | `state/` / `model/` | Prevents race conditions when updating `q` and `page` together |
| `parseAsString` / `parseAsInteger` | Built-in type-safe parsers | `state/` | Chain `.withDefault(val)` for non-nullable types |
| `parseAsStringLiteral(tuple)` | Enum/union parser from `as const` tuple | `state/` | Invalid URL values fall back safely to default |
| `limitUrlUpdates` | Debounce or throttle URL writes | `model/` | Keeps typing responsive while avoiding history spam |
| `createSerializer(parsers)` | Builds query strings outside hooks | `state/` / `api/` | Useful for `<Link to={...}>` or server loaders |

---

## 5. Gotchas & Common Mistakes

- **Calling `useQueryState` directly inside `ui/` components:** That couples presentational components to router/URL state. Keep `nuqs` in `state/` and `model/`, passing plain props to `ui/`.
- **Updating two params with separate `setQuery` and `setPage` calls:** Rapid sequential updates can overwrite each other. Use `useQueryStates` to batch `{ q, page: 1 }` in one URL update.
- **Forgetting `<NuqsAdapter>` at the app root:** Without the matching router adapter, `nuqs` throws a context error at runtime.
- **Missing `page: 1` reset when filters change:** Changing `q` or `sort` while staying on `page=5` often yields an empty result set.

---

## 6. Layer Fit & Replaceability

`nuqs` is a `state/` and `model/` tool—never `ui/` or `domain/`. By wrapping `useQueryStates` in a feature hook like `useCatalogUrlState()` inside `state/`, the rest of the application interacts only with typed filter objects and setter functions, making it straightforward to swap adapters or backing storage in tests (`withNuqsTestingAdapter`).

---

## 7. Official Links & Further Reading

- [Official Docs (`nuqs.dev`)](https://nuqs.dev)
- Deep dive in this track: [History, URL State & `nuqs`](../25-browser-apis-in-react/17-history-url-state-and-nuqs.md) and [Search, Filter & URL State](../10-routing/06-search-filter-and-url-state.md)
