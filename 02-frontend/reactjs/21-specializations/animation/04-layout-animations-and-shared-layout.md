# Layout Animations and Shared Layout

- **Topic**: `21-specializations/animation`
- **React version**: React 19+
- **Tested with**: React 19.3, Motion 15.0.1, Vite 8.4, Vitest 5.1, TypeScript 5.9
- **Bundle / compiler notes**: Layout projection (`layout`, `layoutId`, `<LayoutGroup>`) requires the full `motion` component or `domMax` inside `<LazyMotion>` (`domAnimation` excludes layout projection).

---

## 1. Concept Overview

Some of the most compelling UI motion is **animating between layouts**: a list reorders, a card expands, a tab underline slides to the active tab, or a thumbnail morphs into a detail view. CSS cannot animate `width`, `height`, or flex/grid order cheaply because those properties trigger expensive layout reflows every frame.

Motion's **layout animations** solve this with automated **FLIP** (First, Last, Invert, Play): React applies the real layout change immediately, and Motion measures the old and new bounding boxes, applies an inverse `transform` so the element *looks* like it is still in its old spot, and animates the `transform` back to identity on the GPU compositor.

```text
1. First   Measure bounding box before commit
2. Last    Let React commit the new layout; measure new bounding box
3. Invert  Apply transform delta so element visually stays at old box
4. Play    Animate transform back to identity (0, 0, scale 1)
```

In our layered architecture, **`model/`** tracks which tab is active or which item is selected (`activeTabId`, `selectedId`), while **`ui/`** declares `layout`, `layoutId`, and `<LayoutGroup>`.

---

## 2. Key Mechanics & Architecture

### `layout` Variants
- **`layout`** (or `layout={true}`): Animates both position and size.
- **`layout="position"`**: Animates position only; size snaps. Use on text/images inside a resizing parent so content does not stretch.
- **`layout="size"`**: Animates size only.

### Shared Layout: `layoutId` & `<LayoutGroup>`
Give two different elements the same `layoutId`. When one unmounts and the other mounts, Motion morphs between their bounding boxes as if they were the same element.
- Wrap coordinated components in **`<LayoutGroup id="...">`** to scope `layoutId`s and synchronize layout measurements across sibling components.
- Pair with **`<AnimatePresence>`** when morphing into/out of conditionally mounted overlays (e.g., card → detail modal).

### Scroll & Fixed Contexts
- **`layoutScroll`**: Add to scrollable ancestors (`overflow: auto`) so Motion accounts for scroll offsets.
- **`layoutRoot`**: Add to `position: fixed` containers (drawers, modals) that establish a separate positioning context.
- **Scale distortion fix**: Set `borderRadius` and `boxShadow` via `style={{ borderRadius: 12 }}` (not Tailwind/CSS classes) on `layout` elements so Motion scale-corrects them during size changes.

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Reads DOM rects in `getSnapshotBeforeUpdate` / `useLayoutEffect` (pre- and post-commit), then animates `transform` |
| **Batching Semantics** | One layout projection pass per React commit |
| **StrictMode Behavior** | Safe; layout measurements are idempotent across dev double-renders |
| **React Compiler Impact** | Stable callbacks for `onLayoutAnimationStart` / `onLayoutAnimationComplete` are auto-memoized |

---

## 3. Real-World Code Examples

### 3.1 Basic: Expandable Panel with `layout="position"`

```tsx
import { motion } from "motion/react";

export function ExpandablePanel({ expanded, onToggle }: { expanded: boolean; onToggle: () => void }) {
  return (
    <motion.div
      layout
      onClick={onToggle}
      style={{ borderRadius: 12 }}
      transition={{ layout: { type: "spring", stiffness: 420, damping: 34 } }}
      className={expanded ? "w-80 bg-white p-6 shadow" : "w-44 bg-white p-3 shadow"}
    >
      <motion.h2 layout="position" className="font-semibold">
        Deployment Status
      </motion.h2>
      {expanded && <p className="mt-2 text-sm text-slate-600">All 4 regions healthy.</p>}
    </motion.div>
  );
}
```

### 3.2 Realistic Layered Example: Shared `layoutId` Tab Indicator

```tsx
// ui/SharedTabBar.tsx (UI ONLY: props in, events out)
import { LayoutGroup, motion } from "motion/react";

export interface SharedTabBarProps {
  tabs: ReadonlyArray<{ id: string; label: string }>;
  activeId: string;
  onSelect: (id: string) => void;
}

export function SharedTabBar({ tabs, activeId, onSelect }: SharedTabBarProps) {
  return (
    <LayoutGroup id="primary-tabs">
      <div role="tablist" aria-label="Views" className="flex gap-2">
        {tabs.map((tab) => {
          const isActive = tab.id === activeId;
          return (
            <button
              key={tab.id}
              type="button"
              role="tab"
              aria-selected={isActive}
              onClick={() => onSelect(tab.id)}
              className="relative px-3 py-1.5"
            >
              <span>{tab.label}</span>
              {isActive && (
                <motion.span
                  layoutId="tab-indicator"
                  data-testid="tab-indicator"
                  transition={{ type: "spring", stiffness: 500, damping: 40 }}
                  className="absolute inset-x-0 bottom-0 h-0.5 bg-blue-600"
                />
              )}
            </button>
          );
        })}
      </div>
    </LayoutGroup>
  );
}
```

### 3.3 Edge Case: Card → Modal Shared Element with `layoutScroll` & `layoutRoot`

```tsx
import { AnimatePresence, LayoutGroup, motion } from "motion/react";

export interface GalleryItem {
  id: string;
  title: string;
  thumbUrl: string;
}

export function GalleryView({
  items,
  selected,
  onSelect,
  onClose,
}: {
  items: ReadonlyArray<GalleryItem>;
  selected: GalleryItem | null;
  onSelect: (item: GalleryItem) => void;
  onClose: () => void;
}) {
  return (
    <LayoutGroup>
      <motion.div layoutScroll className="grid max-h-96 grid-cols-3 gap-3 overflow-auto">
        {items.map((item) => (
          <motion.button key={item.id} type="button" layoutId={`card-${item.id}`} onClick={() => onSelect(item)}>
            <motion.img layoutId={`img-${item.id}`} src={item.thumbUrl} alt={item.title} />
          </motion.button>
        ))}
      </motion.div>

      <AnimatePresence>
        {selected && (
          <motion.div layoutRoot role="dialog" aria-modal="true" aria-label={selected.title} className="fixed inset-0 grid place-items-center bg-black/50">
            <motion.div layoutId={`card-${selected.id}`} style={{ borderRadius: 16 }} className="bg-white p-6">
              <motion.img layoutId={`img-${selected.id}`} src={selected.thumbUrl} alt={selected.title} />
              <button type="button" onClick={onClose}>Close</button>
            </motion.div>
          </motion.div>
        )}
      </AnimatePresence>
    </LayoutGroup>
  );
}
```

### 3.4 Failure Mode & Fix: Duplicate `layoutId` Across Separate Tab Bars

- **Failure**: Two `<SharedTabBar>` instances on the same page both use `layoutId="tab-indicator"` without `<LayoutGroup id="...">`, causing the underline to fly across the screen from one widget to the other.
- **Fix**: Wrap each instance in `<LayoutGroup id={uniqueGroupId}>` so `layoutId`s are scoped per group.

### 3.5 Verification Output (Scratch Workspace)

```text
> npx vitest run src/features/animation-lab/ui/__tests__/animationLab.test.tsx

 ✓ src/features/animation-lab/ui/__tests__/animationLab.test.tsx (2 tests) 640ms
   ✓ MotionPrimitives (ui/ props-only) (2)
     ✓ renders SharedTabBar with active layoutId indicator
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Putting `layout` on every node in a 500-row list | Triggers DOM `getBoundingClientRect()` reads on hundreds of nodes per update | Virtualize large lists and use `layout` only on compact, visible sets |
| Setting `borderRadius`/`boxShadow` via CSS classes on `layout` elements | Scale inversion distorts class-based corners/shadows | Pass `style={{ borderRadius: 12 }}` directly on the `motion` element |
| Duplicate `layoutId` rendered simultaneously without `LayoutGroup` | Motion cannot determine which element owns the shared identity | Include item IDs (`card-${item.id}`) and scope with `<LayoutGroup id="...">` |
| Missing `layoutScroll` on scrollable containers | Scroll offset is ignored during FLIP measurement, causing jumps | Add `layoutScroll` to the `overflow: auto` motion container |
| Text squashing inside a resizing `layout` box | Parent scale transform stretches child text | Add `layout="position"` to child headings/text |
| Expecting `layout` animations on SSR | Layout bounding boxes only exist in the browser after hydration | Treat `layout` as client-only progressive enhancement |

---

## 5. React Internals: Beneath the Abstraction

Motion hooks into React's commit lifecycle (`getSnapshotBeforeUpdate` and `componentDidUpdate` / `useLayoutEffect` inside its projection node tree). Before React mutates the DOM, Motion snapshots `getBoundingClientRect()` for every registered `layout` node. After React commits the new DOM, Motion measures the target rect, computes the delta matrix (`translate` + `scale`), and writes an inverted `transform` synchronously before the browser paints—preventing any single-frame flicker.

---

## 6. Performance, Bundling & React Compiler

- **Measurement budget**: Layout projection requires synchronous DOM reads (`getBoundingClientRect`). Keep `layout` on elements that actually move, and avoid triggering high-frequency parent re-renders while a layout animation is playing.
- **Bundle note**: `layout` requires `motion` or `LazyMotion` with `domMax` (not `domAnimation`).

---

## 7. Accessibility (a11y) & Usability

- A `layoutId` card-to-modal morph is **not** an accessible dialog by itself—you still need `role="dialog"`, `aria-modal="true"`, focus trapping, `Esc` to close, and focus restoration on close.
- `MotionConfig reducedMotion="user"` automatically disables spatial `layout` and `layoutId` movement for users who prefer reduced motion.

---

## 8. Testing & Verification Patterns

- In Vitest + jsdom (`getBoundingClientRect` returns zeros), test that the active `layoutId` element renders in the active tab (`data-testid="tab-indicator"`) and that `aria-selected` updates cleanly when `onSelect` fires.
- Verify visual FLIP motion in real Chromium via Playwright if needed.

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React / Library Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17 + `framer-motion` v4–v6** | Used `<AnimateSharedLayout>` | Replaced by `<LayoutGroup>` in v7+ |
| **React 19.3 + `motion` v15** | `<LayoutGroup id="...">`, `layout`, `layoutId`, `layoutScroll`, `layoutRoot` | Import from `"motion/react"` |

---

## 10. Security & Hardening

- Never build `layoutId` from raw unsanitized user HTML; use deterministic entity IDs (`tab-${tab.id}`).

---

## 11. Real-World Case Study

A project-management board added `layout` to all 300 Kanban cards and experienced 120 ms commit stalls on every filter change. Moving filter state cleanly to `model/useBoardViewModel.ts`, restricting `layout` to the 12 visible cards in the active viewport, and adding `layout="position"` to card titles eliminated the layout thrash while keeping drag-and-drop transitions crisp.

---

## 12. Interview Q&A

<details><summary>1. How does Motion's `layout` prop animate layout changes without animating `width` or `top`?</summary>
It uses automated FLIP: measures the bounding box before and after React commits, applies an inverse `transform` (`translate` + `scale`), and animates that transform back to identity on the compositor.
</details>

<details><summary>2. When should you use `layout="position"` instead of `layout`?</summary>
Use `layout="position"` on text, icons, or images inside a resizing `layout` container so they glide to their new coordinates without being squashed or stretched by scale transforms.
</details>

<details><summary>3. Why should `borderRadius` be set via `style` on `layout` elements?</summary>
Motion intercepts inline `style.borderRadius` and `style.boxShadow` to counter-scale them during FLIP scale animations, preventing distorted corners.
</details>

<details><summary>4. What is `<LayoutGroup>` used for?</summary>
It scopes `layoutId` namespaces (so two tab bars don't collide) and coordinates layout measurements across separate React subtrees that don't share an immediate `layout` parent.
</details>

<details><summary>5. What do `layoutScroll` and `layoutRoot` solve?</summary>
`layoutScroll` tells Motion to factor in a scrollable container's scroll offset; `layoutRoot` marks a `position: fixed` root so fixed overlays measure coordinates accurately.
</details>

<details><summary>6. How do you configure timing for `layout` separately from `opacity`?</summary>
Use `transition={{ layout: { type: "spring", stiffness: 400, damping: 32 }, opacity: { duration: 0.15 } }}`.
</details>

<details><summary>7. Which `LazyMotion` feature bundle is required for `layout` and `layoutId`?</summary>
`domMax`—the smaller `domAnimation` bundle does not include layout projection.
</details>

<details><summary>8. Why can putting `layout` on 500 list items hurt performance?</summary>
Every `layout` element triggers `getBoundingClientRect()` DOM reads on commit; hundreds of simultaneous measurements can cause layout thrash.
</details>

---

## 13. Practical Challenges & Exercises

<details><summary>Exercise 1 (Easy): Build a sliding tab indicator with `layoutId`</summary>
See Section 3.2 (`SharedTabBar`)—render `<motion.span layoutId="tab-indicator" />` only inside the active tab button.
</details>

<details><summary>Exercise 2 (Easy): Prevent text stretching inside an expanding card</summary>

```tsx
import { motion } from "motion/react";

export function CompactCard({ open }: { open: boolean }) {
  return (
    <motion.div layout style={{ borderRadius: 12 }} className={open ? "p-6" : "p-3"}>
      <motion.h3 layout="position">Summary</motion.h3>
      {open && <p>Detailed metrics</p>}
    </motion.div>
  );
}
```
</details>

<details><summary>Exercise 3 (Medium): Scope two independent tab bars with `LayoutGroup`</summary>

```tsx
import { LayoutGroup } from "motion/react";
import { SharedTabBar } from "./SharedTabBar";

export function DualTabBars({ leftId, rightId, onLeft, onRight }: { leftId: string; rightId: string; onLeft: (id: string) => void; onRight: (id: string) => void }) {
  const tabs = [{ id: "a", label: "A" }, { id: "b", label: "B" }];
  return (
    <div className="flex gap-8">
      <LayoutGroup id="left-tabs"><SharedTabBar tabs={tabs} activeId={leftId} onSelect={onLeft} /></LayoutGroup>
      <LayoutGroup id="right-tabs"><SharedTabBar tabs={tabs} activeId={rightId} onSelect={onRight} /></LayoutGroup>
    </div>
  );
}
```
</details>

<details><summary>Exercise 4 (Medium): Configure `layoutScroll` on a scrollable feed</summary>

```tsx
import { motion } from "motion/react";

export function ScrollableFeed({ items }: { items: ReadonlyArray<{ id: string; text: string }> }) {
  return (
    <motion.ul layoutScroll className="max-h-64 overflow-auto">
      {items.map((item) => (
        <motion.li key={item.id} layout>
          {item.text}
        </motion.li>
      ))}
    </motion.ul>
  );
}
```
</details>

<details><summary>Exercise 5 (Hard): Custom `transition.layout` + `onLayoutAnimationComplete`</summary>

```tsx
import { motion } from "motion/react";

export function FocusAfterLayout({ expanded, onSettled }: { expanded: boolean; onSettled: () => void }) {
  return (
    <motion.div
      layout
      transition={{ layout: { duration: 0.25, ease: "easeOut" } }}
      onLayoutAnimationComplete={onSettled}
    >
      {expanded ? "Expanded" : "Collapsed"}
    </motion.div>
  );
}
```
</details>

<details><summary>Exercise 6 (Hard): Test `SharedTabBar` selection with props only</summary>
See Section 3.5 (`animationLab.test.tsx`)—render `SharedTabBar` with `activeId="all"`, assert `tab-indicator` is present, click `"Unread"`, and verify `onSelect("unread")`.
</details>

---

**Navigation:** [← Previous: Variants and Orchestration](./03-variants-and-orchestration.md) | [Module Index](./README.md) | [Next: AnimatePresence and Exit Animations →](./05-animatepresence-and-exit-animations.md)
