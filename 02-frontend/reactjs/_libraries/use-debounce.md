# use-debounce (`use-debounce`)

- **Category**: State Management / Performance
- **Package**: `use-debounce`
- **Version tested**: `10.x` (verified late 2026)
- **Maintenance status**: Mature / Stable
- **Architecture layer**: `model/` | `shared/`

---

## 1. Purpose & When to Use (and Not Use)

`use-debounce` provides `useDebounce` (value debouncing), `useDebouncedCallback` (function debouncing with `.cancel()`, `.flush()`, and `.isPending()`), and `useThrottledCallback`. It avoids stale closures and manual `setTimeout`/`clearTimeout` cleanup boilerplate.

**Use it when:**
- Debouncing search queries, autosave drafts, or async validation API calls in `model/` to avoid firing a request on every keystroke.
- You need imperative `.cancel()` or `.flush()` on blur/unmount.

**Do NOT use it when:**
- You only want to keep expensive *client-side* rendering responsive while typing — React's built-in `useDeferredValue` handles render scheduling without artificial timer delay.
- You already use `nuqs` for URL search params — `nuqs` includes built-in `limitUrlUpdates: { method: 'debounce', timeMs: 250 }`.

---

## 2. Installation & Setup

```bash
npm install use-debounce
```

- Zero runtime dependencies; bundled TypeScript types included.

---

## 3. Minimal Layered Example

Keep `useDebounce` inside `model/` so `ui/` stays synchronous and responsive while `api/` receives debounced query keys.

```ts
// src/features/search/model/useProductSearchViewModel.ts
import { useState } from 'react';
import { useDebounce } from 'use-debounce';
import { useQuery } from '@tanstack/react-query';
import type { ProductApiClient } from '../api/productApiClient';

export function useProductSearchViewModel(api: ProductApiClient) {
  const [inputValue, setInputValue] = useState('');
  const [debouncedQuery] = useDebounce(inputValue.trim(), 300);

  const query = useQuery({
    queryKey: ['products', 'search', debouncedQuery],
    queryFn: ({ signal }) => api.search(debouncedQuery, { signal }),
    enabled: debouncedQuery.length >= 2,
  });

  return {
    inputValue,
    onInputChange: setInputValue,
    results: query.data ?? [],
    isLoading: query.isFetching,
  };
}
```

```tsx
// src/features/search/ui/ProductSearchBar.tsx — UI only (no api/, state/, or model/ imports)
export interface ProductSearchBarProps {
  value: string;
  isLoading: boolean;
  onChange: (next: string) => void;
}

export function ProductSearchBar({ value, isLoading, onChange }: ProductSearchBarProps) {
  return (
    <div className="flex items-center gap-2">
      <input
        type="search"
        value={value}
        onChange={(e) => onChange(e.target.value)}
        placeholder="Search products…"
        aria-label="Search products"
        className="w-full rounded-md border px-3 py-2 text-sm"
      />
      {isLoading && <span className="text-xs text-slate-500">Searching…</span>}
    </div>
  );
}
```

---

## 4. Key API Reference

| Export / Hook / Component | Role | Layer | Notes |
| :--- | :--- | :--- | :--- |
| `useDebounce(value, delay, opts?)` | Returns `[debouncedValue, controls]` | `model/` | `controls` includes `cancel`, `flush`, `isPending` |
| `useDebouncedCallback(fn, delay, opts?)` | Debounces a callback with latest closure | `model/` | Supports `leading`, `trailing`, `maxWait` |
| `useThrottledCallback(fn, delay, opts?)` | Rate-limits a callback at fixed intervals | `model/` / `shared/` | Useful for scroll/resize telemetry |
| `flush()` | Immediately invokes pending debounced work | `model/` | Call on form submit or `onBlur` |

---

## 5. Gotchas & Common Mistakes

- **Debouncing the controlled `<input value={...}>` itself:** Never pass the debounced value back into `<input value={debouncedValue}>` — typing will feel laggy and drop characters. Keep `inputValue` immediate in `ui/` and debounce only the query/autosave trigger in `model/`.
- **Forgetting `flush()` on submit or unmount:** If a user types and immediately clicks "Save", an un-flushed autosave debounce could be lost or fire out of order.
- **Confusing `useDebounce` with `useDeferredValue`:** `useDebounce` delays network/side-effect triggers by wall-clock milliseconds; `useDeferredValue` defers non-urgent React UI re-renders without delaying network calls.

---

## 6. Layer Fit & Replaceability

`use-debounce` belongs in `model/` (or `shared/utils/`). `ui/` components remain synchronous and unaware of debouncing. Replacing `use-debounce` with a custom timer hook or `nuqs` built-in debouncing requires editing only the view-model hook.

---

## 7. Official Links & Further Reading

- [Official Docs (`use-debounce` on GitHub)](https://github.com/xnimorz/use-debounce)
- Deep dive in this track: [Async Validation & Debouncing](../06-forms/15-async-validation-and-debouncing.md) and [`useDeferredValue`](../15-concurrent-and-modern-react/02-useDeferredValue.md)
