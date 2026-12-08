# State Preservation and Reset

- **Topic**: `02-state-and-rendering`
- **React version**: React 19.3+ (including React 19.2+ `<Activity>`)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: `<Activity>` is a built-in React 19.2+ component with zero extra bundle cost; it preserves state and DOM while cleaning up effects when `mode="hidden"`.

---

## 1. Concept Overview

React does **not** store state inside your component function. React stores state on the **Fiber node** associated with a **position and type in the render tree**. That single rule explains both why components sometimes keep state unexpectedly when props change, and why they lose state when wrapped in a different tag or conditionally unmounted.

> **Core Rule:** React preserves a component's state as long as **the same component type** is rendered **at the same position** with **the same `key`**. If type, position, or `key` changes, React destroys the old state and mounts a fresh instance.

```text
Same Type + Same Position + Same Key ──> State Preserved (props updated)
Different Type OR Different Position ──> Old Unmounted (State Destroyed) -> New Mounted
Same Type + Different `key`          ──> Old Unmounted (State Destroyed) -> New Mounted
React 19.2 <Activity mode="hidden">  ──> DOM Hidden + Effects Cleaned Up + State Preserved!
```

In our layered architecture (`domain/` → `api/` → `state/` → `model/` → `ui/`):
- **Identity keys** (`key={contact.id}`) are passed from `model/` containers to `ui/` views when switching entities.
- **`<Activity mode={...}>`** wraps tab panels or sidebars in `model/` containers so `ui/` subtrees retain local input drafts without keeping effects active while hidden.

---

## 2. Key Mechanics & Architecture

### What Preserves vs. Resets State

| Scenario | State Outcome |
| :--- | :--- |
| Same component type, same position, same `key` | **Preserved** |
| Same type & position, different `key` (e.g., `<Chat key={to.id} />`) | **Reset** (old unmounts, new mounts) |
| Different component or HTML element type at same position (`<div>` ↔ `<section>`) | **Reset** (entire subtree destroyed) |
| Conditionally unmounted (`{show && <Panel />}` becomes `false`) | **Destroyed** (slot preserved as `null` for siblings) |
| Component defined *inside* another component | **Reset on every parent render** (new function reference = new type!) |
| Wrapped in React 19.2 `<Activity mode="hidden">` | **Preserved** (DOM hidden via `display: none`, effects torn down, low-priority background updates) |

### React 19.2 `<Activity>` vs. Conditional Rendering vs. CSS Hiding

1. **`{isOpen && <Tab />}`**: Unmounts completely; destroys all state and DOM.
2. **CSS `style={{ display: isOpen ? 'block' : 'none' }}`**: Keeps DOM and state, but **effects stay active** (timers/subscriptions keep running) and updates render at normal priority.
3. **`<Activity mode={isOpen ? 'visible' : 'hidden'}>` (React 19.2+)**: Hides DOM visually, **runs effect cleanups** (pausing timers/subscriptions), **preserves component state & DOM nodes**, and defers hidden updates at low priority!

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Tree position & `key` matching occur during **Render** (reconciliation); `<Activity>` hides DOM and cleans up effects during **Commit**. |
| **Batching Semantics** | Switching `key` or `<Activity mode>` batches unmount/hide and mount/show within a single commit. |
| **StrictMode Behavior** | Double-renders and double-runs effects on `<Activity mode="visible">` transitions to verify effect cleanup symmetry. |
| **React Compiler Impact** | React Compiler 1.0 preserves component identity stability; never define nested components inside render functions. |

---

## 3. Real-World Code Examples

### Example 1: Same Type & Position Preserves State vs. Different Type Resets (Basic)

```tsx
import { useState } from 'react';

function Counter({ label }: { label: string }) {
  const [count, setCount] = useState(0);
  return (
    <button type="button" onClick={() => setCount((c) => c + 1)}>
      {label}: {count}
    </button>
  );
}

export function PositionDemo() {
  const [isFancy, setIsFancy] = useState(false);

  return (
    <div>
      {/* Same type <Counter /> at position 0 -> count is PRESERVED */}
      {isFancy ? <Counter label="Fancy" /> : <Counter label="Plain" />}
      <button type="button" onClick={() => setIsFancy((f) => !f)}>
        Toggle Style
      </button>
    </div>
  );
}
```

### Example 2: Deliberate Reset with `key` in a Layered Chat (`model/` + `ui/`)

```ts
// features/chat/domain/contact.ts
export interface Contact {
  readonly id: string;
  readonly name: string;
}
```

```tsx
// features/chat/ui/ChatDraftView.tsx (Presentational ONLY: props in, events out)
export interface ChatDraftViewProps {
  contactName: string;
  draft: string;
  onDraftChange: (value: string) => void;
  onSend: () => void;
}

export function ChatDraftView({ contactName, draft, onDraftChange, onSend }: ChatDraftViewProps) {
  return (
    <section aria-label={`Chat with ${contactName}`}>
      <h3>To: {contactName}</h3>
      <input
        value={draft}
        onChange={(e) => onDraftChange(e.target.value)}
        placeholder={`Message ${contactName}`}
      />
      <button type="button" onClick={onSend}>Send</button>
    </section>
  );
}
```

```tsx
// features/chat/model/ChatPanelContainer.tsx (Thin container using `key` to reset draft per contact)
import { useState } from 'react';
import type { Contact } from '../domain/contact';
import { ChatDraftView } from '../ui/ChatDraftView';

function ChatPanel({ contact }: { contact: Contact }) {
  const [draft, setDraft] = useState('');
  return (
    <ChatDraftView
      contactName={contact.name}
      draft={draft}
      onDraftChange={setDraft}
      onSend={() => setDraft('')}
    />
  );
}

export function ChatWorkspace({ activeContact }: { activeContact: Contact }) {
  // Changing activeContact.id unmounts old ChatPanel and mounts fresh one with empty draft
  return <ChatPanel key={activeContact.id} contact={activeContact} />;
}
```

### Example 3: Preserving Tab State & Cleaning Up Effects with React 19.2 `<Activity>`

```tsx
import { Activity, useState } from 'react';

function DraftTab() {
  const [notes, setNotes] = useState('');
  return (
    <textarea
      aria-label="Scratchpad notes"
      value={notes}
      onChange={(e) => setNotes(e.target.value)}
    />
  );
}

export function WorkspaceTabs() {
  const [tab, setTab] = useState<'notes' | 'preview'>('notes');

  return (
    <div>
      <button type="button" onClick={() => setTab('notes')}>Notes</button>
      <button type="button" onClick={() => setTab('preview')}>Preview</button>

      {/* Preserves `notes` state and DOM while hidden, AND cleans up any effects! */}
      <Activity mode={tab === 'notes' ? 'visible' : 'hidden'}>
        <DraftTab />
      </Activity>

      {tab === 'preview' && <p>Preview mode active</p>}
    </div>
  );
}
```
Output (after typing `"Hello"` in Notes, switching to Preview, and switching back to Notes):
```text
Textarea still contains "Hello" (state preserved without lifting or CSS hacks).
```

### Example 4: The Nested Component Definition Bug (Failure Mode & Fix)

```tsx
// ❌ BAD: Defining MyInput inside Parent creates a brand-new function reference every render!
function BrokenParent() {
  const [tick, setTick] = useState(0);

  function MyInput() {
    const [text, setText] = useState('');
    return <input value={text} onChange={(e) => setText(e.target.value)} />;
  }

  return (
    <div>
      <MyInput />
      <button type="button" onClick={() => setTick((t) => t + 1)}>Tick {tick}</button>
    </div>
  );
}

// ✅ GOOD: Declare MyInput at module top level so its function identity is stable
function MyInput() {
  const [text, setText] = useState('');
  return <input value={text} onChange={(e) => setText(e.target.value)} />;
}
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Defining components inside other components | Every render creates a new function reference, resetting state & DOM focus | Always declare components at module top level |
| Writing `useEffect` to reset state when `userId` prop changes | Extra render pass with stale state before reset | Pass `key={userId}` to the component so React resets it atomically |
| Using array index as `key` in dynamic/reorderable lists | React binds state to index position, attaching state to wrong items after insert/sort | Use stable domain IDs (`key={item.id}`) |
| Using `key={Math.random()}` | Unmounts and remounts the component on every single render | Use deterministic domain IDs |
| Using CSS `display: none` for heavy tabs with active timers/sockets | Effects keep running and consuming resources while hidden | Wrap in React 19.2 `<Activity mode="hidden">` or lift state and unmount |
| Managing `key` reset logic inside `ui/` views | Mixes identity/lifecycle orchestration into pure presentation | Pass `key` from `model/` containers when rendering `ui/` or sub-containers |

---

## 5. React Internals: Beneath the Abstraction

- **Reconciliation Key & Type Check**: During `reconcileSingleElement`, React compares `currentFiber.elementType === element.type && currentFiber.key === element.key`. Only if **both** match does React reuse the existing Fiber and preserve `memoizedState`.
- **Falsy Slots**: In `{show && <Hint />}`, JSX compiles to `show && createElement(Hint)`. When `show` is `false`, React places a `null` child at index 0, keeping index 1's sibling aligned at position 1.
- **`<Activity>` Fiber**: React 19.2 marks an `<Activity mode="hidden">` Fiber subtree as `Offscreen`, detaching/cleaning up its effects during Commit, setting `display: none !important` on host DOM nodes, and deprioritizing its lane so visible UI stays responsive.

---

## 6. Performance, Bundling & React Compiler

- **`<Activity>` pre-rendering**: You can pre-render a likely next tab (`<Activity mode="hidden">`) at low priority without blocking the current interaction, making tab switches feel instantaneous.
- **Avoid accidental remounts**: Switching wrapper tags (`<div>` ↔ `<section>`) destroys and recreates the entire DOM subtree, hurting CLS and input focus.

---

## 7. Accessibility (a11y) & Usability

- **Never destroy input focus mid-typing**: Defining a component inside another component destroys the `<input>` DOM node on every keystroke/parent update, kicking keyboard and screen-reader users out of the field.
- **`<Activity mode="hidden">` and focus**: When an `<Activity>` becomes `hidden`, its DOM nodes get `display: none`, removing them from the tab order and accessibility tree automatically.

---

## 8. Testing & Verification Patterns

### Testing `key`-Based State Reset & `<Activity>` Preservation

```tsx
import { Activity, useState } from 'react';
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { describe, it, expect } from 'vitest';

function DraftBox({ label }: { label: string }) {
  const [val, setVal] = useState('');
  return <input aria-label={label} value={val} onChange={(e) => setVal(e.target.value)} />;
}

describe('State preservation and reset', () => {
  it('resets state when key changes', async () => {
    const { rerender } = render(<DraftBox key="alice" label="draft" />);
    await userEvent.type(screen.getByLabelText('draft'), 'Hi Alice');
    expect(screen.getByLabelText('draft')).toHaveValue('Hi Alice');

    rerender(<DraftBox key="bob" label="draft" />);
    expect(screen.getByLabelText('draft')).toHaveValue('');
  });

  it('preserves state inside <Activity mode="hidden">', async () => {
    const { rerender } = render(
      <Activity mode="visible">
        <DraftBox label="activity-draft" />
      </Activity>
    );
    await userEvent.type(screen.getByLabelText('activity-draft'), 'Saved');
    rerender(
      <Activity mode="hidden">
        <DraftBox label="activity-draft" />
      </Activity>
    );
    rerender(
      <Activity mode="visible">
        <DraftBox label="activity-draft" />
      </Activity>
    );
    expect(screen.getByLabelText('activity-draft')).toHaveValue('Saved');
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17–18** | Position + `key` reconciliation; CSS `display: none` or lifted state for hidden UI | Experimental `Offscreen` API was internal-only |
| **React 19.0–19.1** | Position + `key` unchanged; React Compiler enforces no nested component definitions | Move any inline component factories to module scope |
| **React 19.2–19.3** | `<Activity mode="visible" \| "hidden">` stable in `react` | Replace CSS-hidden tab hacks that leak active effects with `<Activity>` |

---

## 10. Security & Hardening

- **Sensitive form resets on user switch**: Always attach `key={accountId}` to profile/payment forms in `model/` containers so switching accounts guarantees zero leftover draft data from the previous user session.
- **Unmounting vs. hiding**: Never use `<Activity mode="hidden">` for sensitive views after logout—unmount them (`{isAuthenticated && <App />}`) so state is genuinely destroyed from memory.

---

## 11. Real-World Case Study

In a multi-account CRM inbox, support agents frequently typed replies while switching between customer tickets. Initially, switching tickets left the previous customer's half-typed reply in the box because `<ReplyComposer customerId={id} />` occupied the same tree position. Adding `key={ticket.id}` fixed cross-ticket bleed, while wrapping the ticket sidebar's filter drawer in `<Activity mode={isFilterOpen ? 'visible' : 'hidden'}>` preserved filter scroll position without running background polling effects when collapsed.

---

## 12. Interview Q&A

<details>
<summary>1. Where does React store component state, and what determines whether it is kept or reset?</summary>

React stores state on the Fiber node at a specific position in the render tree. State is preserved as long as the same component type with the same `key` remains at that same tree position.

</details>

<details>
<summary>2. How can you force a component to reset its state when a prop like `userId` changes?</summary>

Pass `key={userId}` to the component. Changing the `key` tells React it is a different component instance, unmounting the old one and mounting a fresh one.

</details>

<details>
<summary>3. Why does defining a component inside another component's render body wipe its state?</summary>

Every parent render creates a new function reference. React compares `prevType === nextType` by reference, sees two different functions, unmounts the old instance, and mounts a new one.

</details>

<details>
<summary>4. In `{show && <Banner />}`, if `show` becomes `false`, do sibling components below `<Banner />` lose their state?</summary>

No. The `false` expression still occupies that child slot in the JSX array, so subsequent siblings remain at their exact tree positions.

</details>

<details>
<summary>5. What does React 19.2's `<Activity mode="hidden">` do?</summary>

It hides the subtree's DOM (`display: none`), runs effect cleanups (pausing timers/subscriptions), preserves all component state and DOM nodes, and deprioritizes updates inside the hidden subtree.

</details>

<details>
<summary>6. How does `<Activity>` compare to CSS `display: none`?</summary>

CSS `display: none` leaves all `useEffect` subscriptions and timers running in the background and renders updates at normal priority. `<Activity mode="hidden">` tears down effects and defers background renders.

</details>

<details>
<summary>7. Why are array indices dangerous as `key`s when list items have local state?</summary>

If you prepend or delete an item, the indices shift. React matches Fibers by `key`, so index `0` keeps the old item `0`'s state even though the data at index `0` now belongs to a different item.

</details>

<details>
<summary>8. When should you NOT use `<Activity mode="hidden">`?</summary>

When switching authenticated users or sensitive views where state *must* be wiped from memory (unmount instead), or when the hidden subtree holds massive DOM trees that should be garbage-collected.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Reset Profile Form on User Switch</summary>

Ensure `<ProfileEditor user={selectedUser} />` resets its `bio` draft when `selectedUser.id` changes without using `useEffect`.

```tsx
// Solution
<ProfileEditor key={selectedUser.id} user={selectedUser} />
```

</details>

<details>
<summary>Exercise 2 (Easy): Fix Lost Input Focus</summary>

Move `Field` out of `Form` so typing doesn't reset the input on every keystroke.

```tsx
// Solution
function Field({ value, onChange }: { value: string; onChange: (v: string) => void }) {
  return <input value={value} onChange={(e) => onChange(e.target.value)} />;
}

export function Form() {
  const [name, setName] = useState('');
  return <Field value={name} onChange={setName} />;
}
```

</details>

<details>
<summary>Exercise 3 (Medium): Predict State After Wrapper Tag Swap</summary>

What happens to `<Counter />`'s count when `isSection` toggles from `false` to `true`?
```tsx
{isSection ? <section><Counter /></section> : <div><Counter /></div>}
```

**Answer:** `Counter` unmounts and its count resets to `0`, because `div` and `section` are different element types at the same position, destroying the entire subtree.

</details>

<details>
<summary>Exercise 4 (Medium): Preserve Wizard Step State with `<Activity>`</summary>

Use React 19.2 `<Activity>` to keep Step 1's form state alive while the user previews Step 2.

```tsx
// Solution
import { Activity, useState } from 'react';

export function Wizard({ step1, step2 }: { step1: React.ReactNode; step2: React.ReactNode }) {
  const [step, setStep] = useState<1 | 2>(1);
  return (
    <div>
      <button type="button" onClick={() => setStep(1)}>Step 1</button>
      <button type="button" onClick={() => setStep(2)}>Step 2</button>
      <Activity mode={step === 1 ? 'visible' : 'hidden'}>{step1}</Activity>
      <Activity mode={step === 2 ? 'visible' : 'hidden'}>{step2}</Activity>
    </div>
  );
}
```

</details>

<details>
<summary>Exercise 5 (Hard): Explain Why Ternary Preserves State</summary>

Why does `{isPro ? <Badge tier="pro" /> : <Badge tier="free" />}` preserve internal state in `Badge`?

**Answer:** Both branches render the exact same component type (`Badge`) at the exact same position in the parent's tree with no differing `key`, so React reuses the Fiber and only updates `props.tier`.

</details>

<details>
<summary>Exercise 6 (Hard): Layered Resettable Form Container</summary>

Combine `model/` (`useResettableFormViewModel`) and `ui/` (`UserFormView`) where clicking "Switch User" resets all form state via `key` at the container boundary.

```tsx
// ui/UserFormView.tsx
export function UserFormView({
  name,
  onNameChange,
}: {
  name: string;
  onNameChange: (v: string) => void;
}) {
  return <input aria-label="User name" value={name} onChange={(e) => onNameChange(e.target.value)} />;
}

// model/UserFormContainer.tsx
function InnerUserForm({ initialName }: { initialName: string }) {
  const [name, setName] = useState(initialName);
  return <UserFormView name={name} onNameChange={setName} />;
}

export function UserFormContainer({ user }: { user: { id: string; name: string } }) {
  return <InnerUserForm key={user.id} initialName={user.name} />;
}
```

</details>

---

**Navigation:** [← Previous: Component Lifecycle](./04-component-lifecycle.md) | [Module Index](./README.md) | [Next: State Colocation and Derived State →](./06-state-colocation-and-derived-state.md)
