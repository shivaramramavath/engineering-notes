# Virtualization

- **Topic**: `14-performance`
- **React version**: React 19+
- **Tested with**: React 19.3, `@tanstack/react-virtual` 3.14, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: `@tanstack/react-virtual` is headless (~3–4 KB gzipped) and lives in `ui/` or `shared/dom-hooks/` because it only computes visible DOM offsets—never business rules or fetching.

---

## 1. Concept Overview

Rendering 10,000 list rows creates tens of thousands of DOM nodes. Even if each row component is fast, the browser still pays layout, paint, and memory costs for every off-screen node. **Virtualization (windowing)** renders only the rows currently inside the scroll viewport (plus a small `overscan` buffer) and fakes the remaining height with a spacer container.

```text
Logical list (10,000 items)          Actual DOM (~20 nodes)
┌─────────────────────────┐          ┌─────────────────────────┐
│ (not mounted)           │          │ Top spacer / offset     │
├─────────────────────────┤          ├─────────────────────────┤
│ ▓ Visible viewport ▓    │   ──►    │ Row 4,203 .. Row 4,222  │
├─────────────────────────┤          ├─────────────────────────┤
│ (not mounted)           │          │ Bottom spacer           │
└─────────────────────────┘          └─────────────────────────┘
```

In our layered architecture:
- **`domain/`** defines row types and pure formatting/sorting.
- **`api/` & `model/`** own pagination / `useInfiniteQuery` and pass flattened `rows`, `hasMore`, and `onLoadMore` to `ui/`.
- **`ui/`** owns the scroll container `ref`, `useVirtualizer`, and row markup—zero query hooks or `fetch` calls inside `ui/`.

---

## 2. Key Mechanics & Architecture

Before virtualizing, check cheaper options:
- **Up to a few hundred simple rows**: Plain rendering is fast enough.
- **Find-a-specific-item UX**: Search/filter + server pagination is often better than scrolling 50,000 rows.
- **Long static lists**: CSS `content-visibility: auto; contain-intrinsic-size: auto 48px;` skips off-screen layout/paint without removing DOM nodes.

### Technical Characteristics Table

| Characteristic | Details |
| :--- | :--- |
| **Execution Phase** | `useVirtualizer` attaches scroll/resize listeners in effects and computes `getVirtualItems()` synchronously during render. |
| **Batching Semantics** | Scroll events trigger bounded state updates only when the visible index range changes, not on every pixel scrolled. |
| **StrictMode Behavior** | Dev `<StrictMode>` re-attaches scroll observers cleanly when `getScrollElement` returns a stable `ref.current`. |
| **React Compiler Impact** | React Compiler 1.0 auto-memoizes row components; keep rows cheap and avoid per-row `useEffect` subscriptions. |

---

## 3. Real-World Code Examples

### Fixed-Height Virtualized List (`ui/` Presentational Component)

```tsx
// src/features/logs/ui/VirtualLogList.tsx (UI ONLY: props in, events out)
import { useRef } from "react";
import { useVirtualizer } from "@tanstack/react-virtual";

export interface LogEntry {
  id: string;
  timestamp: string;
  message: string;
}

export interface VirtualLogListProps {
  entries: readonly LogEntry[];
  onSelectEntry: (id: string) => void;
}

export function VirtualLogList({ entries, onSelectEntry }: VirtualLogListProps) {
  const parentRef = useRef<HTMLDivElement>(null);

  const virtualizer = useVirtualizer({
    count: entries.length,
    getScrollElement: () => parentRef.current,
    estimateSize: () => 44,
    overscan: 5,
  });

  return (
    <div
      ref={parentRef}
      role="list"
      aria-label="System logs"
      className="h-[520px] overflow-auto border rounded"
    >
      <div style={{ height: `${virtualizer.getTotalSize()}px`, position: "relative" }}>
        {virtualizer.getVirtualItems().map((virtualRow) => {
          const entry = entries[virtualRow.index];
          return (
            <div
              key={virtualRow.key}
              role="listitem"
              aria-setsize={entries.length}
              aria-posinset={virtualRow.index + 1}
              style={{
                position: "absolute",
                top: 0,
                left: 0,
                width: "100%",
                height: `${virtualRow.size}px`,
                transform: `translateY(${virtualRow.start}px)`,
              }}
            >
              <button
                type="button"
                onClick={() => onSelectEntry(entry.id)}
                className="w-full text-left px-3 py-2 truncate"
              >
                <span>{entry.timestamp}</span> — <span>{entry.message}</span>
              </button>
            </div>
          );
        })}
      </div>
    </div>
  );
}
```

### Dynamic-Height Rows + Infinite Scroll Wiring (`model/` + `ui/`)

```tsx
// src/features/feed/ui/VirtualMessageFeed.tsx (UI ONLY — calls onEndReached prop)
import { useEffect, useRef } from "react";
import { useVirtualizer } from "@tanstack/react-virtual";

export interface FeedMessage {
  id: string;
  author: string;
  body: string;
}

export interface VirtualMessageFeedProps {
  messages: readonly FeedMessage[];
  hasNextPage: boolean;
  isFetchingNextPage: boolean;
  onEndReached: () => void;
}

export function VirtualMessageFeed({
  messages,
  hasNextPage,
  isFetchingNextPage,
  onEndReached,
}: VirtualMessageFeedProps) {
  const parentRef = useRef<HTMLDivElement>(null);

  const virtualizer = useVirtualizer({
    count: hasNextPage ? messages.length + 1 : messages.length,
    getScrollElement: () => parentRef.current,
    estimateSize: () => 72,
    overscan: 5,
  });

  const virtualItems = virtualizer.getVirtualItems();
  const lastItem = virtualItems[virtualItems.length - 1];

  useEffect(() => {
    if (lastItem && lastItem.index >= messages.length - 1 && hasNextPage && !isFetchingNextPage) {
      onEndReached();
    }
  }, [lastItem?.index, messages.length, hasNextPage, isFetchingNextPage, onEndReached]);

  return (
    <div ref={parentRef} className="h-[600px] overflow-auto">
      <div style={{ height: `${virtualizer.getTotalSize()}px`, position: "relative" }}>
        {virtualItems.map((row) => {
          const isLoaderRow = row.index >= messages.length;
          const msg = messages[row.index];
          return (
            <div
              key={row.key}
              data-index={row.index}
              ref={virtualizer.measureElement}
              style={{
                position: "absolute",
                top: 0,
                left: 0,
                width: "100%",
                transform: `translateY(${row.start}px)`,
              }}
            >
              {isLoaderRow ? (
                <div className="p-4 text-center">Loading more...</div>
              ) : (
                <article className="p-3 border-b">
                  <strong>{msg.author}</strong>
                  <p>{msg.body}</p>
                </article>
              )}
            </div>
          );
        })}
      </div>
    </div>
  );
}
```

```text
Output (DOM inspection with 10,000 messages):
- Outer scroll container height: 600px
- Inner spacer height: ~720,000px
- Mounted child <div> nodes: ~18 (visible viewport + 5 overscan top/bottom)
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **No bounded height on scroll container** | Without a fixed height/`overflow: auto`, viewport height is infinite and all rows mount. | Set explicit height (e.g. `h-[520px] overflow-auto`) or use `useWindowVirtualizer`. |
| **Using `row.index` as React `key`** | Reuses wrong component state as the window shifts. | Always use `key={virtualRow.key}` (or domain `item.id`). |
| **Missing `data-index` with `measureElement`** | TanStack Virtual cannot map the measured DOM node back to its item index. | Include both `data-index={row.index}` and `ref={virtualizer.measureElement}`. |
| **Setting fixed `height` on dynamically measured rows** | Clips or fights `measureElement` measurements. | Omit `height: row.size` on dynamic-height rows; only set `transform: translateY(...)`. |
| **Calling `useInfiniteQuery` inside `ui/` virtual list** | Violates `ui/` layer boundaries. | Call `useInfiniteQuery` in `model/` and pass `messages` + `onEndReached` props to `ui/`. |
| **Animating `top` instead of `transform: translateY`** | Forces layout recalculation on every scroll frame. | Position rows with `transform: translateY(${row.start}px)`. |

---

## 5. React Internals: Beneath the Abstraction

- **Scroll Windowing Math**: TanStack Virtual maintains a prefix-sum (or Fenwick-like) offset cache of item sizes. On scroll, it binary-searches `scrollOffset` to find `[startIndex, endIndex]` in $O(\log N)$ time, triggering a React re-render only when the slice bounds change.
- **Dynamic Measurement**: `measureElement` attaches a `ResizeObserver` callback ref to each mounted row, updating the internal size cache and adjusting `getTotalSize()` without re-measuring off-screen rows.

---

## 6. Performance, Bundling & React Compiler

- **Keep Rows Cheap**: Virtualization caps DOM count, but scrolling rapidly mounts and unmounts rows. Avoid per-row `useEffect` fetches, heavy SVGs, or un-sized images inside rows.
- **TanStack Virtual 3.14 Improvements**: Improved cold-mount performance and end-anchored chat virtualization support (`scrollToIndex` / sticky bottom).
- **Tables**: Native `<table>` layout breaks with `position: absolute` `<tr>`s. Use CSS Grid/Flex rows with `role="table"` / `role="row"` / `role="cell"`, or top/bottom padding spacer rows.

---

## 7. Accessibility (a11y) & Usability

- **Screen Reader Context**: Because off-screen rows are absent from the DOM, set `aria-setsize={total}` and `aria-posinset={index + 1}` on list items (or `aria-rowcount` / `aria-rowindex` on grids/tables).
- **Browser Find (`Ctrl/Cmd+F`)**: Cannot match unmounted rows. Provide a dedicated in-app search/filter bar when users need to locate items.
- **Keyboard Focus Preservation**: If a focused row scrolls out of view and unmounts, focus drops to `document.body`. Implement roving `tabIndex` + `virtualizer.scrollToIndex(focusedIndex)` for keyboard-navigated lists.

---

## 8. Testing & Verification Patterns

```tsx
// src/features/logs/ui/VirtualLogList.test.tsx
import { render, screen } from "@testing-library/react";
import { describe, expect, it, vi } from "vitest";
import { VirtualLogList } from "./VirtualLogList";

describe("VirtualLogList", () => {
  it("renders accessible list container without crashing", () => {
    const entries = Array.from({ length: 1000 }, (_, i) => ({
      id: `log-${i}`,
      timestamp: "12:00:00",
      message: `Event ${i}`,
    }));
    render(<VirtualLogList entries={entries} onSelectEntry={vi.fn()} />);
    expect(screen.getByRole("list", { name: /system logs/i })).toBeInTheDocument();
  });
});
```

*(Note: jsdom reports `0px` element heights by default; verify real viewport row counts and scroll behavior in Playwright Chromium or Vitest Browser Mode.)*

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | `react-window` / `react-virtualized` class-heavy wrappers | Rigid fixed-size APIs; harder to integrate with modern hooks. |
| **React 18** | `@tanstack/react-virtual` v3 headless hook | Concurrent-safe; works cleanly with `useInfiniteQuery` and transitions. |
| **React 19 (19.3)** | `@tanstack/react-virtual` 3.14 + React Compiler 1.0 | Cold-mount optimizations; pair with Compiler 1.0 for zero-boilerplate row memoization. |

---

## 10. Security & Hardening

- **Sanitized Row Content**: Render text via standard JSX interpolation (`{entry.message}`), never `dangerouslySetInnerHTML`, especially in log viewers where untrusted user input or payloads appear.
- **Bounded `overscan`**: Keep `overscan` reasonable (3–10) so maliciously large `count` values never mount excessive DOM nodes.

---

## 11. Real-World Case Study

**Scenario**: A observability dashboard rendered 25,000 live log lines in a plain `<ul>`, freezing the browser tab for several seconds on filter changes.
- **Fix**: Replaced the `<ul>` with `ui/VirtualLogList` using `@tanstack/react-virtual` 3.14 (`estimateSize: () => 44`, `overscan: 6`), kept filtering in `domain/filterLogs.ts`, and added a search input in `model/` since `Ctrl+F` wouldn't reach unmounted rows.
- **Result**: DOM node count stayed under ~25 rows regardless of whether 500 or 50,000 logs were loaded.

---

## 12. Interview Q&A

<details>
<summary>1. How does virtualization keep scrolling smooth for 100,000 items?</summary>

It renders only the items visible inside the scroll viewport plus a small `overscan` buffer (~15–25 DOM nodes total) and uses a full-height spacer element so the native scrollbar behaves accurately.
</details>

<details>
<summary>2. What happens if you forget a fixed height on the virtualizer's scroll container?</summary>

The container expands to fit all content, its viewport height becomes unbounded, and the virtualizer mounts every single row—completely defeating virtualization.
</details>

<details>
<summary>3. How do dynamic-height rows work in TanStack Virtual?</summary>

You pass `estimateSize` as an initial guess, omit fixed `height` from row styles, and attach `data-index={row.index}` plus `ref={virtualizer.measureElement}` so `ResizeObserver` updates each row's true height after mount.
</details>

<details>
<summary>4. Why is `key={virtualRow.key}` preferred over `key={index}`?</summary>

Using `virtualRow.key` ties the React key to the underlying item index/ID rather than the slot position in the visible slice, preventing state/DOM mix-ups as items scroll in and out.
</details>

<details>
<summary>5. What are the main UX and accessibility downsides of virtualization?</summary>

Browser `Ctrl/Cmd+F` cannot search unmounted rows, screen readers lose total item context without `aria-setsize`/`aria-posinset`, and focused elements unmount if scrolled off-screen without focus management.
</details>

<details>
<summary>6. When should you *not* virtualize a list?</summary>

When the list has fewer than a few hundred simple rows, when users need native `Ctrl+F` / print / select-all across the whole document, or when server pagination / `content-visibility: auto` solves the problem more simply.
</details>

<details>
<summary>7. How do you combine TanStack Virtual with `useInfiniteQuery` in a layered app?</summary>

Keep `useInfiniteQuery` inside `model/` (e.g., `useFeedViewModel`), flatten `data.pages` into `messages`, and pass `messages`, `hasNextPage`, `isFetchingNextPage`, and `onEndReached: fetchNextPage` as plain props to the `ui/` virtual list.
</details>

<details>
<summary>8. Why shouldn't you animate virtualized row positions with `top`?</summary>

Changing `top` triggers browser layout recalculation on every scroll frame, whereas `transform: translateY(...)` runs on the GPU compositor thread.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Add `overscan` and Accessible List Attributes</summary>

Update a fixed virtual list to include `overscan: 6` and `aria-setsize` / `aria-posinset`.

```tsx
// Solution
<div
  key={row.key}
  role="listitem"
  aria-setsize={items.length}
  aria-posinset={row.index + 1}
  style={{ position: "absolute", top: 0, left: 0, width: "100%", height: row.size, transform: `translateY(${row.start}px)` }}
>
  {items[row.index].label}
</div>
```
</details>

<details>
<summary>Exercise 2 (Easy): Build a "Jump to Row" Control</summary>

Wire a button that calls `virtualizer.scrollToIndex(index, { align: "center" })`.

```tsx
// Solution
<button
  type="button"
  onClick={() => virtualizer.scrollToIndex(500, { align: "center" })}
>
  Jump to #500
</button>
```
</details>

<details>
<summary>Exercise 3 (Medium): Dynamic-Height Row Measurement</summary>

Convert a fixed-height virtual list to support variable-height chat messages.

```tsx
// Solution
{virtualizer.getVirtualItems().map((row) => (
  <div
    key={row.key}
    data-index={row.index}
    ref={virtualizer.measureElement}
    style={{ position: "absolute", top: 0, left: 0, width: "100%", transform: `translateY(${row.start}px)` }}
  >
    <p>{messages[row.index].text}</p>
  </div>
))}
```
</details>

<details>
<summary>Exercise 4 (Medium): Window-Scrolling Virtual List</summary>

Use `useWindowVirtualizer` for a feed that scrolls with the browser window instead of an inner `div`.

```tsx
// Solution
import { useWindowVirtualizer } from "@tanstack/react-virtual";

export function WindowFeed({ items }: { items: readonly string[] }) {
  const virtualizer = useWindowVirtualizer({
    count: items.length,
    estimateSize: () => 50,
    overscan: 5,
  });

  return (
    <div style={{ height: `${virtualizer.getTotalSize()}px`, position: "relative" }}>
      {virtualizer.getVirtualItems().map((row) => (
        <div
          key={row.key}
          style={{ position: "absolute", top: 0, left: 0, width: "100%", height: row.size, transform: `translateY(${row.start}px)` }}
        >
          {items[row.index]}
        </div>
      ))}
    </div>
  );
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Layered Infinite Virtual Feed Container</summary>

Write a `model/FeedContainer.tsx` that connects `useInfiniteQuery` to `ui/VirtualMessageFeed.tsx` without leaking query hooks into `ui/`.

```tsx
// Solution
import { useInfiniteQuery } from "@tanstack/react-query";
import { VirtualMessageFeed } from "../ui/VirtualMessageFeed";

export function FeedContainer({ fetchPage }: { fetchPage: (cursor?: string) => Promise<{ items: any[]; nextCursor?: string }> }) {
  const { data, hasNextPage, isFetchingNextPage, fetchNextPage } = useInfiniteQuery({
    queryKey: ["feed"],
    queryFn: ({ pageParam }) => fetchPage(pageParam),
    initialPageParam: undefined as string | undefined,
    getNextPageParam: (last) => last.nextCursor,
  });

  const messages = data?.pages.flatMap((p) => p.items) ?? [];

  return (
    <VirtualMessageFeed
      messages={messages}
      hasNextPage={Boolean(hasNextPage)}
      isFetchingNextPage={isFetchingNextPage}
      onEndReached={() => void fetchNextPage()}
    />
  );
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Horizontal Virtualized Strip</summary>

Configure `useVirtualizer` with `horizontal: true` for a wide timeline strip.

```tsx
// Solution
const virtualizer = useVirtualizer({
  horizontal: true,
  count: items.length,
  getScrollElement: () => parentRef.current,
  estimateSize: () => 160,
  overscan: 3,
});
// Position each item with `transform: translateX(${row.start}px)` and `width: ${row.size}px`.
```
</details>

---

**Navigation:** [← Previous: 03 — Code Splitting and Lazy Loading](./03-code-splitting-and-lazy-loading.md) | [Module Index](./README.md) | [Next: 05 — Bundle Optimization →](./05-bundle-optimization.md)
