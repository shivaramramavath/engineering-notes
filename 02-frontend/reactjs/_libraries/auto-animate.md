# AutoAnimate (`@formkit/auto-animate`)

- **Category**: Animation
- **Package**: `@formkit/auto-animate`
- **Version tested**: `0.8.x` (verified late 2026)
- **Maintenance status**: Stable / Active
- **Architecture layer**: `ui/` | `shared/dom-hooks/`

---

## 1. Purpose & When to Use (and Not Use)

`@formkit/auto-animate` is a zero-config, ~3 kB drop-in animation utility (`useAutoAnimate`) that automatically animates DOM children when they are added, removed, or reordered inside a parent container—using FLIP transitions and respecting `prefers-reduced-motion` out of the box.

**Use it when:**
- Adding smooth insert/remove/reorder polish to lists, accordions, tag pills, or sortable rows with a single `ref`.

**Do NOT use it when:**
- You need custom spring physics, gesture-driven drag animations, exit choreography across routes, or shared-element transitions — use `motion` (`motion/react`).
- Animating virtualized lists (`@tanstack/react-virtual`) where absolute-positioned rows reuse DOM nodes.

---

## 2. Installation & Setup

```bash
npm install @formkit/auto-animate
```

- Import `useAutoAnimate` from `@formkit/auto-animate/react`.

---

## 3. Minimal Layered Example

`useAutoAnimate` belongs strictly in `ui/` (or `shared/dom-hooks/`), attached to the parent container of a keyed list.

```tsx
// src/features/tags/ui/TagList.tsx — UI only (no api/, state/, or model/ imports)
import { useAutoAnimate } from '@formkit/auto-animate/react';

export interface TagListProps {
  tags: { id: string; label: string }[];
  onRemove: (id: string) => void;
}

export function TagList({ tags, onRemove }: TagListProps) {
  const [listRef] = useAutoAnimate<HTMLUListElement>({ duration: 180 });

  return (
    <ul ref={listRef} className="flex flex-wrap gap-2">
      {tags.map((tag) => (
        <li
          key={tag.id}
          className="inline-flex items-center gap-1.5 rounded-full bg-slate-100 px-3 py-1 text-sm"
        >
          <span>{tag.label}</span>
          <button
            type="button"
            aria-label={`Remove ${tag.label}`}
            onClick={() => onRemove(tag.id)}
            className="text-slate-500 hover:text-slate-900"
          >
            ×
          </button>
        </li>
      ))}
    </ul>
  );
}
```

---

## 4. Key API Reference

| Export / Hook / Component | Role | Layer | Notes |
| :--- | :--- | :--- | :--- |
| `useAutoAnimate<T>(options?)` | Returns `[parentRef, setEnabled]` | `ui/` | Attach `parentRef` to the direct parent of animated children |
| `duration` / `easing` | Timing options in ms and CSS easing | `ui/` | Defaults to `250` ms, `'ease-in-out'` |
| `setEnabled(boolean)` | Temporarily pauses animations | `ui/` | Useful during bulk reset or initial hydration |

---

## 5. Gotchas & Common Mistakes

- **Using array `index` as React `key`:** AutoAnimate tracks DOM node identity across mutations; `key={index}` prevents reorder and middle-item removal animations from working.
- **Animating `<table>` rows (`<tbody>`) inconsistently across browsers:** Table layout constraints can clip `transform` animations; prefer CSS grid/flex lists for AutoAnimate.
- **Attaching `parentRef` to the wrong level:** AutoAnimate only animates *direct children* of the `ref` element, not nested descendants.

---

## 6. Layer Fit & Replaceability

`@formkit/auto-animate` is purely a `ui/` enhancement. Removing the `ref={listRef}` line reverts the list to instant DOM updates with zero impact on `model/`, `state/`, or tests.

---

## 7. Official Links & Further Reading

- [Official Docs (`auto-animate.formkit.com`)](https://auto-animate.formkit.com/)
- Deep dive in this track: [Motion Reference Card](./motion.md) and [Rendering Performance](../14-performance/01-rendering-performance.md)
