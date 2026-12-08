# State Structure and Lifting

- **Topic**: `02-state-and-rendering`
- **React version**: React 19.3+ (core state modeling & composition)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Flat, normalized, minimal state reduces reconciliation diffing and enables React Compiler 1.0 to track precise dependencies without redundant state sync effects.

---

## 1. Concept Overview

How you shape state determines whether a feature is effortless to evolve or riddled with synchronization bugs. Well-structured state is **minimal**, has a **single source of truth**, and lives at the **lowest common ancestor** that needs it.

**Lifting state up** is the pattern of moving state from two or more sibling components to their closest common parent (or shared `model/`/`state/` layer) so they stay synchronized from one authoritative source.

```text
Before (Duplicated / Desynced):
  Panel A (owns isOpen)  ❌  Panel B (owns isOpen)

After (Lifted to Common Parent / View-Model):
  AccordionViewModel (owns activeIndex)
     ├── props(isActive, onShow) ──> PanelView A (Controlled)
     └── props(isActive, onShow) ──> PanelView B (Controlled)
```

In our layered architecture (`domain/` → `api/` → `state/` → `model/` → `ui/`):
- **State shapes & normalization schemas** belong in `domain/`.
- **Lifted shared state** lives in `model/` (view-model hook) or `state/` (Zustand/URL state via `nuqs`).
- **Presentational `ui/` components** remain **controlled** via props (`isActive`, `onShow`) or own only purely visual local state.

---

## 2. Key Mechanics & Architecture

### Six Principles for Structuring State

1. **Group related state**: If two values always change together (e.g., `x` and `y` pointer coordinates), store `{ x, y }` together so one cannot update without the other.
2. **Avoid contradictory state**: Replace combinations of booleans (`isSending` + `isSent`) with a discriminated union or status string (`'idle' | 'sending' | 'sent' | 'error'`).
3. **Avoid redundant state**: If a value can be computed synchronously from props or existing state (`fullName`), compute it during render—never store it in `useState`.
4. **Don't mirror props in state**: `useState(color)` ignores future updates to `color`. Use the prop directly unless you intentionally only want an `initialColor`.
5. **Avoid duplication**: Store `selectedId` rather than duplicating the entire `selectedItem` object; look up `items.find(i => i.id === selectedId)` during render.
6. **Avoid deeply nested state**: Normalize hierarchical data into flat `Record<string, Node>` maps keyed by ID with `childIds: string[]`.

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Derived values and normalized lookups execute synchronously during the **Render** phase; state lifts move `useState` up the Fiber tree. |
| **Batching Semantics** | Grouping related fields into one state object or reducer guarantees atomic updates in a single render. |
| **StrictMode Behavior** | Double-rendering in dev exposes derived state accidentally stored in `useState` + `useEffect` (extra render pass). |
| **React Compiler Impact** | React Compiler 1.0 automatically memoizes derived lookups (`items.find(...)`) and lifted callback props (`onShow`). |

---

## 3. Real-World Code Examples

### Example 1: Replacing Contradictory Booleans with a Discriminated Union (`domain/`)

```ts
// features/feedback/domain/feedbackState.ts (Pure TS)
export type FeedbackStatus =
  | { kind: 'idle' }
  | { kind: 'sending' }
  | { kind: 'sent'; submittedAt: number }
  | { kind: 'error'; message: string };

export function canSubmitFeedback(status: FeedbackStatus, text: string): boolean {
  return status.kind !== 'sending' && text.trim().length > 0;
}
```

### Example 2: Avoiding Duplication with ID Lookup (Edge Case)

```tsx
import { useState } from 'react';

interface TravelItem {
  id: string;
  title: string;
}

export function TravelSelector({ items }: { items: readonly TravelItem[] }) {
  // ✅ Store only the ID, never a duplicate object copy
  const [selectedId, setSelectedId] = useState<string | null>(items[0]?.id ?? null);

  // Derived synchronously during render: always reflects latest `items`
  const selectedItem = items.find((item) => item.id === selectedId) ?? null;

  return (
    <div>
      <ul>
        {items.map((item) => (
          <li key={item.id}>
            <button type="button" onClick={() => setSelectedId(item.id)}>
              {item.title}
            </button>
          </li>
        ))}
      </ul>
      <p>Selected: {selectedItem ? selectedItem.title : 'None'}</p>
    </div>
  );
}
```

### Example 3: Layered Accordion with Lifted State (`domain/` + `model/` + `ui/`)

```ts
// features/accordion/domain/accordionTypes.ts
export interface AccordionSection {
  readonly id: string;
  readonly title: string;
  readonly content: string;
}
```

```ts
// features/accordion/model/useAccordionViewModel.ts
import { useState } from 'react';
import type { AccordionSection } from '../domain/accordionTypes';

export function useAccordionViewModel(sections: readonly AccordionSection[], defaultId?: string) {
  const [activeId, setActiveId] = useState<string | null>(defaultId ?? sections[0]?.id ?? null);

  const toggleSection = (id: string) => {
    setActiveId((prev) => (prev === id ? null : id));
  };

  return {
    sections,
    activeId,
    onToggleSection: toggleSection,
  };
}
```

```tsx
// features/accordion/ui/AccordionPanelView.tsx (Presentational ONLY: props in, events out)
export interface AccordionPanelViewProps {
  id: string;
  title: string;
  content: string;
  isActive: boolean;
  onToggle: (id: string) => void;
}

export function AccordionPanelView({
  id,
  title,
  content,
  isActive,
  onToggle,
}: AccordionPanelViewProps) {
  const headingId = `accordion-heading-${id}`;
  const panelId = `accordion-panel-${id}`;

  return (
    <section>
      <h3>
        <button
          id={headingId}
          type="button"
          aria-expanded={isActive}
          aria-controls={panelId}
          onClick={() => onToggle(id)}
        >
          {title}
        </button>
      </h3>
      {isActive && (
        <div id={panelId} role="region" aria-labelledby={headingId}>
          <p>{content}</p>
        </div>
      )}
    </section>
  );
}
```

```tsx
// features/accordion/model/AccordionContainer.tsx (Thin container)
import type { AccordionSection } from '../domain/accordionTypes';
import { useAccordionViewModel } from './useAccordionViewModel';
import { AccordionPanelView } from '../ui/AccordionPanelView';

export function AccordionContainer({ sections }: { sections: readonly AccordionSection[] }) {
  const vm = useAccordionViewModel(sections);

  return (
    <div>
      {vm.sections.map((section) => (
        <AccordionPanelView
          key={section.id}
          id={section.id}
          title={section.title}
          content={section.content}
          isActive={vm.activeId === section.id}
          onToggle={vm.onToggleSection}
        />
      ))}
    </div>
  );
}
```

### Example 4: Normalized Flat Tree State (Realistic)

```ts
// Normalized state: updating node 2 touches only one key, O(1)
export interface TreeNode {
  readonly id: string;
  readonly title: string;
  readonly childIds: readonly string[];
}

export type NormalizedTree = Record<string, TreeNode>;

export function renameTreeNode(tree: NormalizedTree, id: string, title: string): NormalizedTree {
  const node = tree[id];
  if (!node) return tree;
  return {
    ...tree,
    [id]: { ...node, title },
  };
}
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Multiple booleans (`isLoading`, `isError`, `isSuccess`) | Allows impossible states (`isLoading && isError`) | Use a single discriminated union `status.kind` |
| Mirroring props in `useState(props.value)` | Initialized once; ignores subsequent prop updates | Read `props.value` directly, or rename prop to `initialValue` if intentional |
| Storing `selectedItem` object alongside `items` array | Editing `items` leaves `selectedItem` stale | Store `selectedId` and derive `items.find(i => i.id === selectedId)` |
| Lifting state to root `<App />` "just in case" | Causes broad subtree re-renders and prop drilling | Keep state as low as possible; lift only to the closest common ancestor |
| Deeply nested tree state (`children: [...]`) | Immutable updates require deep recursive cloning | Normalize into `Record<id, Node>` with `childIds` |
| Letting `ui/` components manage shared coordination state | Breaks single source of truth and makes `ui/` untestable in isolation | Lift coordination into `model/` (`use*ViewModel`) and keep `ui/` controlled |

---

## 5. React Internals: Beneath the Abstraction

- **Lifting moves the Hook node**: Moving `useState` from two child Fibers to a parent Fiber consolidates two independent `memoizedState` hook nodes into one parent `memoizedState` node.
- **Top-down data flow**: When the parent's `setState` triggers a re-render, React walks the parent's child Fiber subtree and passes updated `pendingProps` (`isActive`, `onToggle`) down to each child.
- **Composition vs. Lifting**: If lifting state causes unrelated intermediate components to re-render, pass the heavy subtree as `children` from above so its React element reference remains identical across parent state updates.

---

## 6. Performance, Bundling & React Compiler

- **Lowest common ancestor**: Keeping state low limits the size of the Fiber subtree marked for reconciliation on each update.
- **Normalized updates**: Updating `tree[id]` in a flat `Record<string, TreeNode>` preserves object references for all other nodes, allowing React Compiler 1.0 to skip re-rendering sibling nodes.
- **Zero extra libraries**: Discriminated unions and normalized `Record` maps are pure TypeScript with zero runtime bundle cost.

---

## 7. Accessibility (a11y) & Usability

- **Accordion ARIA contract**: As shown in `AccordionPanelView`, pair `<button aria-expanded={isActive} aria-controls={panelId}>` with `<div id={panelId} role="region" aria-labelledby={headingId}>` so screen readers announce expand/collapse state accurately.
- **Keyboard expectations**: Native `<button>` elements handle `Enter` and `Space` automatically; avoid clickable `<div>` headers.

---

## 8. Testing & Verification Patterns

### Domain Normalization Test

```ts
import { describe, it, expect } from 'vitest';
import { renameTreeNode } from './tree';

describe('renameTreeNode', () => {
  it('updates target node immutably while preserving siblings', () => {
    const tree = {
      '1': { id: '1', title: 'Root', childIds: ['2'] },
      '2': { id: '2', title: 'Old', childIds: [] },
    };
    const next = renameTreeNode(tree, '2', 'New');
    expect(next['2'].title).toBe('New');
    expect(next['1']).toBe(tree['1']);
  });
});
```

### View-Model Lifted State Test (`renderHook`)

```ts
import { renderHook, act } from '@testing-library/react';
import { describe, it, expect } from 'vitest';
import { useAccordionViewModel } from './useAccordionViewModel';

describe('useAccordionViewModel', () => {
  const sections = [
    { id: 'a', title: 'A', content: 'Alpha' },
    { id: 'b', title: 'B', content: 'Beta' },
  ];

  it('allows only one active section at a time', () => {
    const { result } = renderHook(() => useAccordionViewModel(sections));
    expect(result.current.activeId).toBe('a');
    act(() => result.current.onToggleSection('b'));
    expect(result.current.activeId).toBe('b');
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Lifting state + `React.memo`/`useCallback` required for perf | Manual memoization needed when passing lifted handlers down |
| **React 18** | Concurrent rendering highlights sync bugs from duplicated state | Replace `useEffect` prop-mirroring with render-time derivation |
| **React 19.0–19.3** | React Compiler 1.0 auto-memoizes lifted props; `useActionState` simplifies form status unions | Prefer `useActionState` for async form submission states instead of manual `isSending`/`isError` flags |

---

## 10. Security & Hardening

- **Validate lifted state boundaries**: When lifting state to URL search params (`state/` via `nuqs`) or `localStorage`, validate parsed IDs against the allowed `sections` or `items` list in `domain/` so tampered URLs cannot crash lookups (`items.find(...) ?? null`).
- **Safe `Record` indexing**: When using `Record<string, TreeNode>`, guard against prototype keys (`Object.hasOwn(tree, id)`) when `id` comes from user input or URLs.

---

## 11. Real-World Case Study

In a multi-pane IDE file explorer, each `<FolderNode>` originally owned its own `isSelected` and `isEditing` booleans, causing two folders to appear selected simultaneously and making keyboard arrow navigation impossible. Refactoring lifted `selectedId` into `model/useExplorerViewModel.ts`, normalized the folder tree into `Record<string, FolderNode>` in `domain/explorerTree.ts`, and converted `ui/FolderRowView.tsx` into a pure controlled component receiving `isSelected` and `onSelect`.

---

## 12. Interview Q&A

<details>
<summary>1. What does "lifting state up" mean in React?</summary>

Moving state from child components to their closest common ancestor (or shared view-model) so multiple children stay synchronized from a single source of truth via props.

</details>

<details>
<summary>2. Why is storing `selectedItem` in state alongside `items` an anti-pattern?</summary>

It duplicates data. If `items` is updated (e.g., edited or refreshed from the server), `selectedItem` still holds the stale copy. Storing `selectedId` and deriving `items.find(i => i.id === selectedId)` guarantees consistency.

</details>

<details>
<summary>3. When is it okay to initialize `useState` from a prop?</summary>

Only when the prop is explicitly an initial seed value (conventionally named `initialValue` or `defaultValue`) and you intentionally want to ignore subsequent prop updates.

</details>

<details>
<summary>4. What is the difference between a controlled and an uncontrolled component?</summary>

A controlled component receives its current state and change handler via props from a parent (`value` + `onChange`). An uncontrolled component manages its own internal state (via `useState` or DOM refs).

</details>

<details>
<summary>5. Why should you prefer a single status union over multiple boolean flags?</summary>

Multiple booleans create $2^n$ combinations, many of which are invalid (e.g., `isLoading: true` and `isError: true`). A discriminated union makes invalid states unrepresentable at compile time.

</details>

<details>
<summary>6. Why normalize deeply nested state?</summary>

Immutable updates on deep trees require copying every ancestor along the path and recursive traversal. A flat `Record<string, Node>` map lets you update any node in $O(1)$ while preserving references to all other nodes.

</details>

<details>
<summary>7. What is the downside of lifting state too high?</summary>

Every time that state changes, the high-level owner and its subtree re-render, and intermediate components suffer from prop drilling even if they don't use the state.

</details>

<details>
<summary>8. How do you avoid prop drilling after lifting state without immediately reaching for a global store?</summary>

Use component composition (passing `<Child />` via `children` or slot props) so the owner renders the leaf directly without intermediate components forwarding props.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Eliminate Redundant State</summary>

Remove the redundant `totalPrice` state and `useEffect`:
```tsx
const [items, setItems] = useState([{ price: 10 }, { price: 20 }]);
// ❌ Remove redundant total state + effect
```

```tsx
// Solution: derive synchronously during render
const totalPrice = items.reduce((sum, item) => sum + item.price, 0);
```

</details>

<details>
<summary>Exercise 2 (Easy): Replace Boolean Soup with Union</summary>

Refactor `isFetching`, `hasFailed`, `isDone` into a TypeScript union.

```ts
// Solution
type RequestStatus = 'idle' | 'fetching' | 'done' | 'failed';
```

</details>

<details>
<summary>Exercise 3 (Medium): Lift State Between Two Sibling Inputs</summary>

Create a `useTemperatureViewModel` that synchronizes Celsius and Fahrenheit inputs from a single source of truth (`celsius` string).

```ts
// Solution
import { useState } from 'react';

export function useTemperatureViewModel() {
  const [celsius, setCelsius] = useState('0');
  const parsed = Number.parseFloat(celsius);
  const fahrenheit = Number.isNaN(parsed) ? '' : String((parsed * 9) / 5 + 32);

  const onFahrenheitChange = (val: string) => {
    const f = Number.parseFloat(val);
    setCelsius(Number.isNaN(f) ? '' : String(((f - 32) * 5) / 9));
  };

  return { celsius, fahrenheit, onCelsiusChange: setCelsius, onFahrenheitChange };
}
```

</details>

<details>
<summary>Exercise 4 (Medium): Fix Stale Prop Mirroring</summary>

A `<Badge initialColor={color} />` fails to update when `color` changes in the parent. Fix it.

```tsx
// Solution: read `color` directly from props instead of copying into useState
export function Badge({ color, label }: { color: string; label: string }) {
  return <span style={{ backgroundColor: color }}>{label}</span>;
}
```

</details>

<details>
<summary>Exercise 5 (Hard): Normalized Comment Tree Delete</summary>

Write a pure `domain/` function `removeChildId(tree, parentId, childId)` that removes a child reference immutably.

```ts
// Solution
export function removeChildId(
  tree: Record<string, { id: string; childIds: readonly string[] }>,
  parentId: string,
  childId: string
) {
  const parent = tree[parentId];
  if (!parent) return tree;
  return {
    ...tree,
    [parentId]: {
      ...parent,
      childIds: parent.childIds.filter((id) => id !== childId),
    },
  };
}
```

</details>

<details>
<summary>Exercise 6 (Hard): Layered Controlled Tab Bar</summary>

Split a `<Tabs />` widget into `model/useTabsViewModel.ts` and `ui/TabBarView.tsx` with proper `role="tablist"` and `aria-selected` attributes.

```tsx
// model/useTabsViewModel.ts
import { useState } from 'react';

export function useTabsViewModel(tabIds: readonly string[]) {
  const [activeTab, setActiveTab] = useState(tabIds[0] ?? '');
  return { activeTab, onSelectTab: setActiveTab };
}

// ui/TabBarView.tsx
export function TabBarView({
  tabs,
  activeTab,
  onSelectTab,
}: {
  tabs: readonly { id: string; label: string }[];
  activeTab: string;
  onSelectTab: (id: string) => void;
}) {
  return (
    <div role="tablist">
      {tabs.map((tab) => (
        <button
          key={tab.id}
          type="button"
          role="tab"
          aria-selected={activeTab === tab.id}
          onClick={() => onSelectTab(tab.id)}
        >
          {tab.label}
        </button>
      ))}
    </div>
  );
}
```

</details>

---

**Navigation:** [← Previous: State Updates and Batching](./01-state-updates-and-batching.md) | [Module Index](./README.md) | [Next: Rendering →](./03-rendering.md)
