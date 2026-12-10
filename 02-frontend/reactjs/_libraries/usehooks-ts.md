# usehooks-ts (`usehooks-ts`)

- **Category**: Browser APIs / Utilities
- **Package**: `usehooks-ts`
- **Version tested**: `3.1.x` (verified late 2026)
- **Maintenance status**: Active
- **Architecture layer**: `shared/dom-hooks/` | `model/`

---

## 1. Purpose & When to Use (and Not Use)

`usehooks-ts` is a collection of tree-shakeable, SSR-safe, strictly typed React hooks for common browser APIs and UI utilities (`useMediaQuery`, `useLocalStorage`, `useEventListener`, `useCopyToClipboard`, `useOnClickOutside`, `useDebounceValue`).

**Use it when:**
- You want well-tested, SSR-guarded wrappers for `matchMedia`, `localStorage`, clipboard, or outside-click detection without reinventing edge-case guards.

**Do NOT use it when:**
- Managing server state or complex client stores — use TanStack Query (`api/`/`model/`) or Zustand (`state/`).
- Using `useLocalStorage` directly inside `ui/` components — browser storage is an external system and must stay in `state/` or `model/` behind a `Storage` interface.

---

## 2. Installation & Setup

```bash
npm install usehooks-ts
```

- Fully tree-shakeable ESM; bundled TypeScript types included.

---

## 3. Minimal Layered Example

Re-export or wrap neutral DOM hooks in `shared/dom-hooks/` so `ui/` depends only on `shared/`, never on feature `state/` or `api/`.

```ts
// src/shared/dom-hooks/usePrefersCompactLayout.ts
import { useMediaQuery } from 'usehooks-ts';

export function usePrefersCompactLayout(): boolean {
  return useMediaQuery('(max-width: 768px)', {
    defaultValue: false,
    initializeWithValue: false, // SSR-safe: avoids hydration mismatch
  });
}
```

```tsx
// src/shared/ui/ResponsiveToolbar.tsx — UI only (no api/, state/, or model/ imports)
import { usePrefersCompactLayout } from '@/shared/dom-hooks/usePrefersCompactLayout';

export interface ResponsiveToolbarProps {
  title: string;
  onExport: () => void;
}

export function ResponsiveToolbar({ title, onExport }: ResponsiveToolbarProps) {
  const isCompact = usePrefersCompactLayout();

  return (
    <header className="flex items-center justify-between border-b px-4 py-3">
      <h1 className="font-semibold">{title}</h1>
      <button
        type="button"
        onClick={onExport}
        className="rounded border px-3 py-1.5 text-sm"
      >
        {isCompact ? 'Export' : 'Export CSV Report'}
      </button>
    </header>
  );
}
```

---

## 4. Key API Reference

| Export / Hook / Component | Role | Layer | Notes |
| :--- | :--- | :--- | :--- |
| `useMediaQuery(query, opts?)` | Subscribes to CSS media query | `shared/dom-hooks/` | Set `initializeWithValue: false` for SSR |
| `useOnClickOutside(ref, fn)` | Fires when pointer lands outside `ref` | `ui/` / `shared/` | Prefer native `<dialog>` or Radix/Floating UI for full modals |
| `useCopyToClipboard()` | Returns `[copiedText, copyFn]` | `shared/dom-hooks/` | Wraps `navigator.clipboard.writeText` |
| `useEventListener(name, fn, el?)` | Declarative DOM event subscription | `shared/dom-hooks/` | Automatically cleans up on unmount |
| `useLocalStorage(key, init)` | Syncs state with `localStorage` | `state/` / `model/` | Never call inside `ui/` components |

---

## 5. Gotchas & Common Mistakes

- **SSR hydration mismatch with `useMediaQuery` or `useLocalStorage`:** Reading `window.matchMedia` or `localStorage` during the first render produces different output on server vs client. Use `{ initializeWithValue: false }` in SSR apps.
- **Using `useLocalStorage` inside `ui/`:** Violates `RR_ARCHITECTURE_RULES.md` (`ui/` must not touch `localStorage`). Keep persistence in `state/` or `model/`.
- **Importing `usehooks-ts` without tree-shaking awareness:** Always use named imports (`import { useMediaQuery } from 'usehooks-ts'`) rather than namespace imports.

---

## 6. Layer Fit & Replaceability

Pure DOM/browser hooks (`useMediaQuery`, `useOnClickOutside`, `useCopyToClipboard`) belong in `shared/dom-hooks/`. Persistence hooks (`useLocalStorage`) belong in `state/` or `model/` behind a replaceable `Storage` interface. Wrapping them in `shared/dom-hooks/` lets you replace any individual hook with a native React 19 `useSyncExternalStore` implementation in one file.

---

## 7. Official Links & Further Reading

- [Official Docs (`usehooks-ts.com`)](https://usehooks-ts.com/)
- Deep dive in this track: [`matchMedia` & User Preference Hooks](../25-browser-apis-in-react/05-matchmedia-and-user-preference-hooks.md) and [Writing a Browser Hook Checklist](../25-browser-apis-in-react/23-writing-a-browser-hook-checklist.md)
