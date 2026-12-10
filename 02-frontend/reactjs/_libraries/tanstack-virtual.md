# TanStack Virtual (`@tanstack/react-virtual`)

- **Category**: UI Primitives / Performance
- **Package**: `@tanstack/react-virtual`
- **Version tested**: `3.14.x` (verified late 2026)
- **Maintenance status**: Active
- **Architecture layer**: `ui/` | `shared/dom-hooks/`

---

## 1. Purpose & When to Use (and Not Use)

`@tanstack/react-virtual` is a headless virtualization engine that renders only the visible slice of a large list, grid, or table (plus an `overscan` buffer), keeping DOM node count constant even with 100,000+ rows. Version `3.14.x` improves cold-mount performance and supports dynamic row measurement and end-anchored chat virtualization.

**Use it when:**
- Rendering 200+ complex rows, logs, or data-table records where DOM size degrades scrolling or initial mount.
- Building variable-height feeds, chat timelines, or virtualized 2D grids.

**Do NOT use it when:**
- A list has fewer than ~100 lightweight items — pagination or standard rendering is simpler and preserves native Ctrl+F browser find-in-page.
- You need native browser find-in-page across all items without custom search UI (virtualized off-screen rows are not in the DOM).

---

## 2. Installation & Setup

```bash
npm install @tanstack/react-virtual
```

- Framework-agnostic core with bundled React bindings (`useVirtualizer`, `useWindowVirtualizer`).
- Works seamlessly with `@tanstack/react-table` for virtualized data grids.

---

## 3. Minimal Layered Example

Keep `useVirtualizer` inside `ui/` (or a `shared/dom-hooks/` wrapper) operating purely on an array of view items passed down from `model/`.

```tsx
// src/features/logs/ui/VirtualLogList.tsx — UI only (no api/, state/, or model/ imports)
import { useRef } from 'react';
import { useVirtualizer } from '@tanstack/react-virtual';

export interface LogEntryView {
  id: string;
  timestamp: string;
  message: string;
}

export interface VirtualLogListProps {
  entries: LogEntryView[];
}

export function VirtualLogList({ entries }: VirtualLogListProps) {
  const parentRef = useRef<HTMLDivElement | null>(null);

  const virtualizer = useVirtualizer({
    count: entries.length,
    getScrollElement: () => parentRef.current,
    estimateSize: () => 44,
    overscan: 6,
  });

  return (
    <div
      ref={parentRef}
      role="region"
      aria-label="Log entries"
      className="h-96 overflow-auto rounded-lg border"
    >
      <div
        style={{
          height: `${virtualizer.getTotalSize()}px`,
          width: '100%',
          position: 'relative',
        }}
      >
        {virtualizer.getVirtualItems().map((virtualRow) => {
          const entry = entries[virtualRow.index];
          return (
            <div
              key={entry.id}
              data-index={virtualRow.index}
              ref={virtualizer.measureElement}
              style={{
                position: 'absolute',
                top: 0,
                left: 0,
                width: '100%',
                transform: `translateY(${virtualRow.start}px)`,
              }}
              className="flex items-center gap-3 border-b px-3 py-2 text-sm"
            >
              <span className="font-mono text-xs text-slate-500">{entry.timestamp}</span>
              <span className="truncate">{entry.message}</span>
            </div>
          );
        })}
      </div>
    </div>
  );
}
```

---

## 4. Key API Reference

| Export / Hook / Component | Role | Layer | Notes |
| :--- | :--- | :--- | :--- |
| `useVirtualizer(options)` | Container-based list/grid virtualizer | `ui/` | Requires a scrollable parent ref with fixed height |
| `useWindowVirtualizer(options)` | Window-scroll virtualizer | `ui/` | Use when the document body itself scrolls |
| `virtualizer.getVirtualItems()` | Returns visible `VirtualItem[]` | `ui/` | Includes `index`, `start`, `size`, and `key` |
| `virtualizer.getTotalSize()` | Total scrollable pixel height/width | `ui/` | Applied to the inner positioning container |
| `virtualizer.measureElement` | Callback `ref` for dynamic row heights | `ui/` | Pair with `data-index={virtualRow.index}` |
| `virtualizer.scrollToIndex(i)` | Programmatic scroll to row index | `ui/` | Supports `'start' \| 'center' \| 'end' \| 'auto'` |

---

## 5. Gotchas & Common Mistakes

- **Missing fixed height or `overflow: auto` on the scroll container:** If the `parentRef` element grows to fit its content, `useVirtualizer` assumes the entire container is visible and renders every row.
- **Using `virtualRow.index` as the React `key` on mutable lists:** Prefer `entry.id` (or `getItemKey: (index) => entries[index].id`) when items can be inserted, filtered, or reordered.
- **Forgetting `data-index` when using `measureElement`:** Dynamic height measurement relies on `data-index` to map the measured DOM node back to its virtual item index.
- **Calling `useVirtualizer` in `model/`:** Scroll container refs and pixel offsets are pure DOM/presentation concerns; `model/` only provides the `entries` array.

---

## 6. Layer Fit & Replaceability

`@tanstack/react-virtual` belongs strictly in `ui/` (or `shared/ui/` for a reusable `<VirtualList>` primitive). `model/` and `api/` remain completely unaware of virtualization—except when pairing with infinite queries, where `ui/` fires an `onReachEnd` callback prop when the last virtual index approaches `entries.length - 1`.

---

## 7. Official Links & Further Reading

- [Official Docs (TanStack Virtual)](https://tanstack.com/virtual/latest)
- Deep dive in this track: [Virtualization](../14-performance/04-virtualization.md)
