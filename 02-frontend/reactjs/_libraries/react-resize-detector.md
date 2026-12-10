# React Resize Detector (`react-resize-detector`)

- **Category**: Browser APIs
- **Package**: `react-resize-detector`
- **Version tested**: `12.x` (verified late 2026)
- **Maintenance status**: Active
- **Architecture layer**: `shared/dom-hooks/` | `ui/`

---

## 1. Purpose & When to Use (and Not Use)

`react-resize-detector` provides `useResizeDetector` and `<ReactResizeDetector>` around the browser's `ResizeObserver` API. It tracks an element's `width` and `height` across CSS layout shifts, sidebar collapses, and container resizes—with optional debouncing/throttling (`refreshMode`, `refreshRate`) and React 19 compatibility.

> **TypeScript Note:** `react-resize-detector` ships **bundled TypeScript types**. **Do NOT install `@types/react-resize-detector`** (it is an outdated stub package that conflicts with the built-in types).

**Use it when:**
- A chart, canvas, `<svg>`, or custom layout needs pixel dimensions of its parent container (e.g., responsive data visualizations).

**Do NOT use it when:**
- Pure CSS Container Queries (`@container (min-width: 400px)`) or flexbox/grid can handle the responsive layout without JavaScript.
- You only need viewport breakpoints — use CSS media queries or `useMediaQuery`.

---

## 2. Installation & Setup

```bash
npm install react-resize-detector
```

> **Important:** Do **not** run `npm install -D @types/react-resize-detector`. Types are bundled directly in `react-resize-detector`.

---

## 3. Minimal Layered Example

Wrap `useResizeDetector` in `shared/dom-hooks/` so `ui/` depends only on a neutral hook.

```ts
// src/shared/dom-hooks/useContainerSize.ts
import { useResizeDetector } from 'react-resize-detector';

export function useContainerSize() {
  const { width = 0, height = 0, ref } = useResizeDetector({
    refreshMode: 'debounce',
    refreshRate: 100,
  });

  return { containerRef: ref, width, height };
}
```

```tsx
// src/features/analytics/ui/ResponsiveChartFrame.tsx — UI only (no api/, state/, or model/ imports)
import { useContainerSize } from '@/shared/dom-hooks/useContainerSize';

export interface ChartPoint {
  label: string;
  value: number;
}

export interface ResponsiveChartFrameProps {
  points: ChartPoint[];
}

export function ResponsiveChartFrame({ points }: ResponsiveChartFrameProps) {
  const { containerRef, width } = useContainerSize();
  const isCompact = width > 0 && width < 420;

  return (
    <div ref={containerRef} className="w-full rounded-lg border p-4">
      <p className="text-xs text-slate-500">
        Container width: {Math.round(width)}px ({isCompact ? 'compact' : 'wide'})
      </p>
      <ul className={isCompact ? 'mt-2 space-y-1' : 'mt-2 flex gap-4'}>
        {points.map((pt) => (
          <li key={pt.label} className="text-sm">
            {pt.label}: <strong>{pt.value}</strong>
          </li>
        ))}
      </ul>
    </div>
  );
}
```

---

## 4. Key API Reference

| Export / Hook / Component | Role | Layer | Notes |
| :--- | :--- | :--- | :--- |
| `useResizeDetector(opts?)` | Returns `{ width, height, ref }` | `shared/dom-hooks/` | Attach `ref` to the measured DOM element |
| `handleWidth` / `handleHeight` | Toggle axis observation | `shared/dom-hooks/` | Set `handleHeight: false` if only width matters |
| `refreshMode` / `refreshRate` | `'debounce'` or `'throttle'` in ms | `shared/dom-hooks/` | Prevents high-frequency re-renders during drag-resize |
| `onResize` | Callback `(payload) => void` | `shared/dom-hooks/` | Useful for imperative canvas/WebGL sizing without state updates |

---

## 5. Gotchas & Common Mistakes

- **Installing `@types/react-resize-detector`:** Causes duplicate/incompatible type definitions. Remove it if present in `package.json`.
- **Observing an element without `min-width: 0` inside a flex/grid parent:** Flex items default to `min-width: auto`, preventing shrinking and causing `ResizeObserver` to stay stuck at the largest width.
- **Triggering synchronous state updates that change the observed element's size:** Can cause `ResizeObserver loop completed with undelivered notifications`. Debounce or separate the measured outer container from the inner rendered content.

---

## 6. Layer Fit & Replaceability

`react-resize-detector` belongs in `shared/dom-hooks/`. Wrapping it in `useContainerSize()` hides library-specific options behind `{ containerRef, width, height }`, making it trivial to replace with a custom `ResizeObserver` hook or CSS Container Queries later.

---

## 7. Official Links & Further Reading

- [Official Docs (`react-resize-detector` on GitHub)](https://github.com/maslianok/react-resize-detector)
- Deep dive in this track: [Resize Observer](../25-browser-apis-in-react/03-resize-observer.md) and [Scroll & Resize Performance](../25-browser-apis-in-react/22-scroll-and-resize-performance.md)
