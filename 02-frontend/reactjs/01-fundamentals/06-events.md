# Events

- **Topic**: `01-fundamentals`
- **React version**: React 19+ (root container event delegation standard since React 17)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: React Compiler 1.0 automatically memoizes inline event handler closures (`() => onDelete(id)`) when their captured inputs are stable.

---

## 1. Concept Overview

Events are how users act on your UI: clicking, typing, submitting, pressing keys, or hovering. In React, you attach handler functions as **camelCase props** (`onClick`, `onChange`, `onSubmit`, `onKeyDown`) to JSX elements, and React invokes them when the browser event fires.

```mermaid
flowchart LR
  DOM["Browser DOM Event (button click)"] --> Root["React #root Delegated Listener"]
  Root --> UI["ui/ Presentational Component (emits onSelect(id))"]
  UI --> Model["model/ View-Model Hook (handleSelect runs state/API side effect)"]
  Model --> API["api/ ApiClient Interface"]
```

In our layered architecture:
- **`ui/`** attaches DOM event props (`onClick`, `onChange`), handles purely visual/DOM concerns (`e.preventDefault()`, `e.stopPropagation()`), and emits semantic callbacks (`onSearch(query)`, `onDelete(id)`).
- **`model/`** owns the `handleSomething` functions that mutate state, invoke `api/` clients, or navigate.

---

## 2. Key Mechanics & Architecture

### SyntheticEvent & Root Delegation

React wraps native browser events in a cross-browser `SyntheticEvent` (consistent `target`, `currentTarget`, `key`, `preventDefault()`, `stopPropagation()`). Rather than attaching listeners to every individual DOM node, React attaches delegated listeners at the **root container** (`createRoot(container)`).

| Property / Method | Meaning |
| :--- | :--- |
| `e.target` | The deepest DOM element that originated the event |
| `e.currentTarget` | The element whose React event prop (`onClick`) is currently executing |
| `e.key` | Pressed key string on keyboard events (`"Enter"`, `"Escape"`, `"ArrowDown"`) |
| `e.preventDefault()` | Cancels default browser behavior (e.g., form reload, link navigation) |
| `e.stopPropagation()` | Stops the event from bubbling to parent React handlers |

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Runs **outside** render, in response to committed DOM interactions (Commit -> User Event -> Handler) |
| **Batching Semantics** | All `setState` calls inside an event handler (and async continuations in React 18/19) are automatically batched |
| **StrictMode Behavior** | Event handlers are **not** double-invoked in StrictMode (only render, initializers, and effects run twice) |
| **React Compiler Impact** | Inline arrow functions (`onClick={() => onDelete(id)}`) are auto-memoized by Compiler 1.0, avoiding unnecessary child re-renders |

---

## 3. Real-World Code Examples

### Example 1: Passing a Function vs Calling It (`ui/`)
```tsx
interface LikeButtonProps {
  liked: boolean;
  onToggle: () => void;
}

export function LikeButton({ liked, onToggle }: LikeButtonProps) {
  return (
    // Pass the function reference — NEVER call onToggle() during render
    <button type="button" aria-pressed={liked} onClick={onToggle}>
      {liked ? 'Liked' : 'Like'}
    </button>
  );
}
```
Output when clicked:
```text
Initial render: <button aria-pressed="false">Like</button>
After click:    onToggle() runs -> parent state flips -> <button aria-pressed="true">Liked</button>
```

### Example 2: Layered Search Bar (`domain/` + `api/` + `model/` + `ui/`)
```ts
// src/features/search/domain/searchQuery.ts (Pure TS)
export function normalizeSearchQuery(raw: string): string {
  return raw.trim().slice(0, 100);
}
```

```ts
// src/features/search/api/searchApi.ts (Interface + Fake)
export interface SearchApi {
  search(query: string): Promise<string[]>;
}

export const fakeSearchApi: SearchApi = {
  async search(query) {
    return [`Result for "${query}"`];
  },
};
```

```ts
// src/features/search/model/useSearchViewModel.ts
import { useState } from 'react';
import { normalizeSearchQuery } from '../domain/searchQuery';
import type { SearchApi } from '../api/searchApi';

export function useSearchViewModel(api: SearchApi) {
  const [text, setText] = useState('');
  const [results, setResults] = useState<string[]>([]);

  async function handleSearch() {
    const clean = normalizeSearchQuery(text);
    if (!clean) return;
    const next = await api.search(clean);
    setResults(next);
  }

  return {
    text,
    results,
    onTextChange: setText,
    onSearch: handleSearch,
  };
}
```

```tsx
// src/features/search/ui/SearchBarView.tsx (Pure UI — zero api/domain/state imports)
import type { FormEvent } from 'react';

interface SearchBarViewProps {
  text: string;
  results: readonly string[];
  onTextChange: (next: string) => void;
  onSearch: () => void;
}

export function SearchBarView({
  text,
  results,
  onTextChange,
  onSearch,
}: SearchBarViewProps) {
  function handleSubmit(e: FormEvent<HTMLFormElement>) {
    e.preventDefault();
    onSearch();
  }

  return (
    <div>
      <form onSubmit={handleSubmit}>
        <input
          type="search"
          aria-label="Search catalog"
          value={text}
          onChange={(e) => onTextChange(e.target.value)}
        />
        <button type="submit">Search</button>
      </form>
      <ul>
        {results.map((item) => (
          <li key={item}>{item}</li>
        ))}
      </ul>
    </div>
  );
}
```

### Example 3: Bubbling, `stopPropagation()`, and Capture Phase
```tsx
interface RowCardProps {
  id: string;
  title: string;
  onOpen: (id: string) => void;
  onDelete: (id: string) => void;
}

export function RowCard({ id, title, onOpen, onDelete }: RowCardProps) {
  return (
    <div
      role="group"
      onClick={() => onOpen(id)}
      onClickCapture={() => {
        /* Capture phase runs top-down before child onClick */
      }}
    >
      <span>{title}</span>
      <button
        type="button"
        onClick={(e) => {
          e.stopPropagation(); // Prevent parent RowCard onOpen(id) from firing
          onDelete(id);
        }}
      >
        Delete
      </button>
    </div>
  );
}
```
Output when clicking "Delete":
```text
1. Capture phase: RowCard onClickCapture runs
2. Bubble phase:  button onClick runs -> e.stopPropagation() -> onDelete(id)
3. RowCard onClick is skipped
```

### Example 4: Failure Mode & Fix — Invoking Handler During Render
```tsx
// BAD: handleDelete(item.id) executes immediately during render!
function BadAction({ onDelete, id }: { onDelete: (id: string) => void; id: string }) {
  return <button type="button" onClick={onDelete(id) as unknown as () => void}>Delete</button>;
}

// GOOD: Wrap in an arrow function so it executes only on click
function GoodAction({ onDelete, id }: { onDelete: (id: string) => void; id: string }) {
  return (
    <button type="button" onClick={() => onDelete(id)}>
      Delete
    </button>
  );
}
```

### Example 5: Keyboard Escape Handling in React 19
```tsx
import type { KeyboardEvent } from 'react';

export function DismissibleBanner({
  message,
  onDismiss,
}: {
  message: string;
  onDismiss: () => void;
}) {
  function handleKeyDown(e: KeyboardEvent<HTMLDivElement>) {
    if (e.key === 'Escape') {
      onDismiss();
    }
  }

  return (
    <div role="region" aria-label="Announcement" tabIndex={-1} onKeyDown={handleKeyDown}>
      <span>{message}</span>
      <button type="button" onClick={onDismiss}>
        Dismiss
      </button>
    </div>
  );
}
```
For full TypeScript event typing (`MouseEvent`, `ChangeEvent`, `KeyboardEvent`), see [`../04-typescript-with-react/01-typing-events.md`](../04-typescript-with-react/01-typing-events.md).

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| `onClick={handleSave()}` | Calls `handleSave` during render and passes its return value to `onClick` | Pass `onClick={handleSave}` or `onClick={() => handleSave(id)}` |
| `<div onClick={handleClick}>Save</div>` | `<div>` has no keyboard focus, Enter/Space activation, or button role | Use semantic `<button type="button" onClick={handleClick}>` |
| Lowercase `onclick={...}` | Ignored or treated as string attribute in React DOM | Use camelCase (`onClick`, `onChange`, `onKeyDown`) |
| Overusing `e.stopPropagation()` everywhere | Breaks global analytics, dropdown outside-click, and focus managers | Stop propagation only for nested interactive actions |
| Calling `fetch()` or Zustand actions directly inside `ui/` `onClick` | Layer violation: couples presentational UI to network/store | Emit semantic prop (`onSubmitOrder()`) to `model/` view-model |
| Reading `setState` result on the next line inside the handler | State updates schedule the next render; current closure holds the snapshot | Use the computed value directly or derive in next render |

---

## 5. React Internals: Beneath the Abstraction

### Root-Level Event Delegation & Passive Listeners
Since React 17, React registers event listeners on the **root DOM container** (`#root`) rather than `document`.
1. **Multiple React roots** on the same page no longer conflict over `document` event stopping.
2. **Capture & Bubble dispatch**: When a native event hits `#root`, React walks the Fiber tree from the target Fiber up to the root, collecting `onClickCapture` (executed top-down) and `onClick` (executed bottom-up) handlers.
3. **Priority Lanes**: Urgent discrete events (`click`, `keydown`, `input`) are assigned `SyncLane`; continuous events (`scroll`, `mousemove`) use `InputContinuousLane`, and React marks `onScroll`/`onWheel`/`onTouchStart` passive by default for smooth 60–120fps scrolling.

---

## 6. Performance, Bundling & React Compiler

- **Inline arrow functions**: Historically avoided with `React.memo`, inline arrows like `onClick={() => onSelect(item.id)}` are now auto-memoized by **React Compiler 1.0** when `onSelect` and `item.id` do not change.
- **Event delegation memory**: Attaching `onClick` to 1,000 `<li>` elements creates zero extra native `addEventListener` calls—React handles all 1,000 via the single `#root` listener.
- **Debouncing high-frequency events**: For `onChange` search inputs that trigger API calls, debounce inside the `model/` view-model (e.g., `use-debounce`), keeping `ui/` synchronous so typing never lags.

---

## 7. Accessibility (a11y) & Usability

- **Use native `<button>` and `<a>`**: Native `<button>` supports `Tab` focus, `Enter`, and `Space` activation out of the box. Never use clickable `<div>` or `<span>` elements (see [`../08-accessibility/00-semantic-html.md`](../08-accessibility/00-semantic-html.md)).
- **Explicit `type="button"`**: Inside a `<form>`, a `<button>` without `type` defaults to `type="submit"`. Always specify `type="button"` for non-submit actions.
- **Keyboard parity**: Every pointer action (`onMouseEnter` tooltip, drag, double-click) must have a keyboard equivalent (`onFocus`, `onKeyDown`). See [`../08-accessibility/02-keyboard-and-focus-management.md`](../08-accessibility/02-keyboard-and-focus-management.md).

---

## 8. Testing & Verification Patterns

```tsx
// ui/SearchBarView.test.tsx (Props only — zero providers, zero API mocks)
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { describe, it, expect, vi } from 'vitest';
import { SearchBarView } from './SearchBarView';

describe('SearchBarView', () => {
  it('calls onTextChange while typing and onSearch on submit', async () => {
    const user = userEvent.setup();
    const onTextChange = vi.fn();
    const onSearch = vi.fn();

    render(
      <SearchBarView
        text="react"
        results={[]}
        onTextChange={onTextChange}
        onSearch={onSearch}
      />,
    );

    await user.type(screen.getByRole('searchbox', { name: 'Search catalog' }), 's');
    expect(onTextChange).toHaveBeenCalledWith('reacts');

    await user.click(screen.getByRole('button', { name: 'Search' }));
    expect(onSearch).toHaveBeenCalledTimes(1);
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Event delegation moved from `document` to `#root`; `SyntheticEvent` pooling removed (`e.persist()` unnecessary) | Remove legacy `e.persist()` calls; check `document.addEventListener` ordering with `stopPropagation()` |
| **React 18** | Automatic batching extended to async callbacks (`setTimeout`, `fetch`, Promises) inside handlers | Remove `unstable_batchedUpdates`; use `flushSync` only when synchronous DOM measurement is required |
| **React 19** | `onScroll` / `onScrollEnd` and form `action` props integrated with Transitions; Compiler 1.0 stabilizes handler identities | Prefer `<form action={...}>` for async mutations; drop manual `useCallback` on simple handlers when Compiler is enabled |

---

## 10. Security & Hardening

- **Sanitize event-driven URLs**: If an `onClick` handler or `<a href>` navigates using user-supplied data, validate the protocol (`https:` / `http:`) in `domain/` to block `javascript:` XSS payloads.
- **Guard against double-submit**: Disable submit buttons or track pending state in `model/` (`useTransition` / `useActionState`) so rapid double-clicks do not fire duplicate mutations.

---

## 11. Real-World Case Study

### Eliminating Duplicate Payment Charges from Nested Click Handlers
A checkout card wrapped a clickable summary `<div onClick={openDetails}>` around a "Pay Now" `<button onClick={submitPayment}>`, and lacked pending-state disabling.
- **Bug**: Clicking "Pay Now" triggered `submitPayment()` AND bubbled to `openDetails()`, which re-mounted a modal and allowed a second click during network latency.
- **Fix**: Replaced the clickable `<div>` with a proper link/button header, added `e.stopPropagation()` where nested actions remained, and moved `isSubmitting` guard state into `model/useCheckoutViewModel.ts`.

---

## 12. Interview Q&A

<details>
<summary>1. Why does React wrap native events in SyntheticEvent?</summary>
<code>SyntheticEvent</code> normalizes event properties and methods (<code>target</code>, <code>currentTarget</code>, <code>preventDefault()</code>, <code>stopPropagation()</code>) across browsers and integrates with React's Fiber priority lanes and root delegation.
</details>

<details>
<summary>2. Where does React attach event listeners in React 17–19, and why?</summary>
React attaches delegated listeners to the root DOM container (<code>#root</code>) passed to <code>createRoot()</code>, rather than <code>document</code>. This reduces memory overhead and prevents multiple React trees on the same page from interfering with each other's <code>stopPropagation()</code> calls.
</details>

<details>
<summary>3. What was SyntheticEvent pooling and when was it removed?</summary>
Prior to React 17, React reused <code>SyntheticEvent</code> objects across events, nullifying their properties after the handler finished unless you called <code>e.persist()</code>. React 17 removed event pooling completely, so reading <code>e.target</code> inside async callbacks works safely.
</details>

<details>
<summary>4. What is the difference between e.target and e.currentTarget?</summary>
<code>e.target</code> is the deepest DOM element that triggered the event (e.g., an icon inside a button), whereas <code>e.currentTarget</code> is the element that the React handler prop is actually attached to (the button itself).
</details>

<details>
<summary>5. Why is onClick={handleClick()} a bug?</summary>
Adding parentheses invokes <code>handleClick</code> immediately during render and passes its return value (usually <code>undefined</code>) to <code>onClick</code>. If <code>handleClick</code> calls <code>setState</code>, it causes an infinite re-render loop.
</details>

<details>
<summary>6. How do capture-phase handlers work in React?</summary>
Append <code>Capture</code> to the event prop name (e.g., <code>onClickCapture</code>). React executes capture handlers top-down from the root toward the target before running bubble-phase handlers bottom-up.
</details>

<details>
<summary>7. Why should you avoid &lt;div onClick={...}&gt; for buttons?</summary>
A <code>&lt;div&gt;</code> is not keyboard-focusable by default, does not respond to <code>Enter</code> or <code>Space</code>, and is not announced as a button by screen readers. Always use semantic <code>&lt;button type="button"&gt;</code>.
</details>

<details>
<summary>8. Where should API calls triggered by an event live in a layered React app?</summary>
In <code>model/</code> (via an injected <code>api/</code> interface). The <code>ui/</code> component only attaches the DOM event and invokes a semantic callback prop such as <code>onSubmit</code> or <code>onDelete(id)</code>.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Prevent Form Reload on Search</summary>

Create a pure `ui/` `QuickSearch` component that prevents page reload on submit and emits `onSearch(query)`.

```tsx
import { useState, type FormEvent } from 'react';

export function QuickSearch({ onSearch }: { onSearch: (query: string) => void }) {
  const [query, setQuery] = useState('');

  function handleSubmit(e: FormEvent<HTMLFormElement>) {
    e.preventDefault();
    onSearch(query);
  }

  return (
    <form onSubmit={handleSubmit}>
      <input
        aria-label="Quick search"
        value={query}
        onChange={(e) => setQuery(e.target.value)}
      />
      <button type="submit">Go</button>
    </form>
  );
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Stop Bubbling on a Nested Action</summary>

Build a selectable card where clicking the card calls `onSelect(id)` and clicking the "Archive" button calls `onArchive(id)` without triggering `onSelect`.

```tsx
export function ArchiveCard({
  id,
  title,
  onSelect,
  onArchive,
}: {
  id: string;
  title: string;
  onSelect: (id: string) => void;
  onArchive: (id: string) => void;
}) {
  return (
    <article onClick={() => onSelect(id)}>
      <h3>{title}</h3>
      <button
        type="button"
        onClick={(e) => {
          e.stopPropagation();
          onArchive(id);
        }}
      >
        Archive
      </button>
    </article>
  );
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Accessible Keyboard Escape & Enter Handler</summary>

Implement an inline rename input that commits on `Enter` and cancels on `Escape`.

```tsx
import { useState, type KeyboardEvent } from 'react';

export function InlineRename({
  initialName,
  onCommit,
  onCancel,
}: {
  initialName: string;
  onCommit: (nextName: string) => void;
  onCancel: () => void;
}) {
  const [draft, setDraft] = useState(initialName);

  function handleKeyDown(e: KeyboardEvent<HTMLInputElement>) {
    if (e.key === 'Enter') {
      e.preventDefault();
      onCommit(draft.trim());
    } else if (e.key === 'Escape') {
      onCancel();
    }
  }

  return (
    <input
      aria-label="Rename item"
      value={draft}
      onChange={(e) => setDraft(e.target.value)}
      onKeyDown={handleKeyDown}
    />
  );
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Fix a Render-Time Invocation Bug</summary>

Identify and fix the infinite loop in a delete button list.

```tsx
export function TagList({
  tags,
  onRemove,
}: {
  tags: readonly string[];
  onRemove: (tag: string) => void;
}) {
  return (
    <ul>
      {tags.map((tag) => (
        <li key={tag}>
          <span>{tag}</span>
          {/* Fixed: arrow function defers execution until click */}
          <button type="button" onClick={() => onRemove(tag)}>
            ×
          </button>
        </li>
      ))}
    </ul>
  );
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Layered Rate-Limited Like Button</summary>

Separate a Like toggle into `domain/` (cooldown check) and `ui/` (pure button).

```ts
// domain/likeCooldown.ts
export function canToggleLike(lastClickedMs: number, nowMs: number, cooldownMs = 500): boolean {
  return nowMs - lastClickedMs >= cooldownMs;
}
```

```tsx
// ui/LikeToggleView.tsx
export function LikeToggleView({
  liked,
  disabled,
  onToggle,
}: {
  liked: boolean;
  disabled: boolean;
  onToggle: () => void;
}) {
  return (
    <button type="button" aria-pressed={liked} disabled={disabled} onClick={onToggle}>
      {liked ? 'Liked' : 'Like'}
    </button>
  );
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Event Delegation Tracker with `currentTarget`</summary>

Build a `Toolbar` that reads `data-action` from `e.currentTarget` or clicked buttons cleanly with TypeScript.

```tsx
import type { MouseEvent } from 'react';

export function Toolbar({ onAction }: { onAction: (action: string) => void }) {
  function handleClick(e: MouseEvent<HTMLButtonElement>) {
    const action = e.currentTarget.dataset.action;
    if (action) onAction(action);
  }

  return (
    <div role="toolbar" aria-label="Editor actions">
      <button type="button" data-action="bold" onClick={handleClick}>
        Bold
      </button>
      <button type="button" data-action="italic" onClick={handleClick}>
        Italic
      </button>
    </div>
  );
}
```
</details>

---

**Navigation:** [← Previous: Lists and Keys](./05-lists-and-keys.md) | [Module Index](./README.md) | [Next: Forms Basics →](./07-forms-basics.md)
