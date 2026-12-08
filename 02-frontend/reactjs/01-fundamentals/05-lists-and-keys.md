# Lists and Keys

- **Topic**: `01-fundamentals`
- **React version**: React 19+ (reconciliation keys standard across React 16–19)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Keys are extracted as the 3rd argument of `_jsx(type, props, key)` at compile time; React Compiler 1.0 memoizes list item subtrees when keys and props are stable.

---

## 1. Concept Overview

Most UIs render collections: messages, products, search results, or audit rows. In React, you transform an array of domain data into an array of React elements with `.map()`, and attach a **`key`** to each element so React's reconciler can track item identity across renders.

Without a stable `key`, React falls back to matching items by **array index**. When items are inserted, deleted, or reordered, index-based matching causes React to pair the wrong Fiber node (and its local DOM/component state) with the wrong data item.

```mermaid
flowchart LR
  D["domain/ (pure filter & sort)"] --> M["model/ (useProductListViewModel)"]
  M -- "items, onSelect, onDelete" --> U["ui/ (ProductListView — props in, events out)"]
  U -- "key={item.id}" --> R["React Fiber Reconciler"]
```

In our layered architecture:
- **`domain/`** owns pure filtering, sorting (`toSorted`), and empty/derived predicates.
- **`model/`** composes data + UI state into view-model props.
- **`ui/`** renders the mapped JSX list with `key={item.id}` and emits callbacks (`onDelete(id)`).

---

## 2. Key Mechanics & Architecture

### Choosing Good Keys

A `key` must be **unique among siblings** and **stable across renders** (never generated during render).

| Key Source | Safe? | Notes |
| :--- | :---: | :--- |
| Database ID, UUID, or slug | Yes | Best choice; globally or collection-unique and stable |
| Unique immutable field (SKU, email) | Yes | Safe when guaranteed unique within the sibling list |
| `crypto.randomUUID()` created on item add | Yes | Stable once stored on the item object |
| Array index (`index`) | Caution | Safe **only** for static lists that never reorder, insert, or delete |
| `Math.random()` / `crypto.randomUUID()` in render | No | Forces unmount + remount of every row on every render |

Keys are **not** passed to your component as `props.key`. If a child needs the ID, pass it explicitly (`<Row key={item.id} id={item.id} />`).

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Evaluated during the **Render** phase; reconciled against the current Fiber tree before **Commit** |
| **Batching Semantics** | Multiple list mutations in one event/transition batch into a single reconciliation pass |
| **StrictMode Behavior** | Double-renders list mapping in dev to surface impure key generation (`Math.random()`) or in-place `.sort()` mutations |
| **React Compiler Impact** | Compiler 1.0 can memoize individual mapped item JSX subtrees when `key` and item props are referentially stable |

---

## 3. Real-World Code Examples

### Example 1: Basic List with Empty State (`ui/`)
```tsx
export interface Person {
  readonly id: string;
  readonly name: string;
}

export function PersonList({ people }: { people: readonly Person[] }) {
  if (people.length === 0) {
    return <p className="text-sm text-slate-500">No people found.</p>;
  }

  return (
    <ul>
      {people.map((person) => (
        <li key={person.id}>{person.name}</li>
      ))}
    </ul>
  );
}
```
Output:
```html
<ul>
  <li>Ada</li>
  <li>Linus</li>
  <li>Grace</li>
</ul>
```

### Example 2: Multi-Element Siblings with Keyed `<Fragment>`
```tsx
import { Fragment } from 'react';

export interface GlossaryEntry {
  readonly id: string;
  readonly term: string;
  readonly definition: string;
}

export function GlossaryList({ entries }: { entries: readonly GlossaryEntry[] }) {
  return (
    <dl>
      {entries.map((entry) => (
        <Fragment key={entry.id}>
          <dt className="font-semibold">{entry.term}</dt>
          <dd className="mb-2 text-slate-600">{entry.definition}</dd>
        </Fragment>
      ))}
    </dl>
  );
}
```
Note: The short `<>...</>` syntax cannot accept a `key` attribute; always import `Fragment` from `'react'`.

### Example 3: Layered Filtering & Sorting (`domain/` -> `model/` -> `ui/`)
```ts
// src/features/catalog/domain/productRules.ts (Pure TS — zero React)
export interface Product {
  readonly id: string;
  readonly name: string;
  readonly price: number;
  readonly inStock: boolean;
}

export function getVisibleProducts(
  products: readonly Product[],
  onlyInStock: boolean,
): Product[] {
  const filtered = onlyInStock ? products.filter((p) => p.inStock) : products;
  // toSorted() returns a new array without mutating props/state
  return filtered.toSorted((a, b) => a.price - b.price);
}
```

```ts
// src/features/catalog/model/useProductListViewModel.ts
import { useState } from 'react';
import { getVisibleProducts, type Product } from '../domain/productRules';

export function useProductListViewModel(initialProducts: readonly Product[]) {
  const [products, setProducts] = useState<readonly Product[]>(initialProducts);
  const [onlyInStock, setOnlyInStock] = useState(false);

  const visibleProducts = getVisibleProducts(products, onlyInStock);

  function handleRemove(id: string) {
    setProducts((prev) => prev.filter((p) => p.id !== id));
  }

  return {
    products: visibleProducts,
    onlyInStock,
    onToggleInStock: () => setOnlyInStock((v) => !v),
    onRemove: handleRemove,
  };
}
```

```tsx
// src/features/catalog/ui/ProductListView.tsx (Pure UI — props in, events out)
export interface ProductListItem {
  readonly id: string;
  readonly name: string;
  readonly price: number;
}

interface ProductListViewProps {
  products: readonly ProductListItem[];
  onlyInStock: boolean;
  onToggleInStock: () => void;
  onRemove: (id: string) => void;
}

export function ProductListView({
  products,
  onlyInStock,
  onToggleInStock,
  onRemove,
}: ProductListViewProps) {
  return (
    <section aria-label="Product catalog">
      <label className="flex items-center gap-2">
        <input type="checkbox" checked={onlyInStock} onChange={onToggleInStock} />
        In stock only
      </label>

      {products.length === 0 ? (
        <p>No matching products.</p>
      ) : (
        <ul>
          {products.map((product) => (
            <li key={product.id} className="flex items-center justify-between py-1">
              <span>
                {product.name} — ${product.price.toFixed(2)}
              </span>
              <button type="button" onClick={() => onRemove(product.id)}>
                Remove
              </button>
            </li>
          ))}
        </ul>
      )}
    </section>
  );
}
```

### Example 4: Failure Mode & Fix — Index Key State Aliasing
```tsx
// BAD: Index key binds uncontrolled <input> DOM state to position, not item identity
function BadTaskList({ tasks, onDelete }: { tasks: { id: string; label: string }[]; onDelete: (id: string) => void }) {
  return (
    <ul>
      {tasks.map((task, index) => (
        <li key={index}>
          <span>{task.label}</span>
          <input defaultValue="" placeholder="Notes..." />
          <button type="button" onClick={() => onDelete(task.id)}>Delete</button>
        </li>
      ))}
    </ul>
  );
}

// GOOD: Stable key preserves each row's DOM input state when earlier rows are deleted
function GoodTaskList({ tasks, onDelete }: { tasks: { id: string; label: string }[]; onDelete: (id: string) => void }) {
  return (
    <ul>
      {tasks.map((task) => (
        <li key={task.id}>
          <span>{task.label}</span>
          <input defaultValue="" placeholder="Notes..." />
          <button type="button" onClick={() => onDelete(task.id)}>Delete</button>
        </li>
      ))}
    </ul>
  );
}
```
Output when deleting the first item after typing `"Urgent"` into the second row's input:
```text
BadTaskList:  Row 2 shifts to index 0 -> input still holds index 0's old value (state corruption)
GoodTaskList: Row 2 keeps key={task.id} -> React moves the DOM node intact with "Urgent" preserved
```

### Example 5: Intentional State Reset Using `key` (React 19)
```tsx
// Changing `key` tells React this is a brand-new component instance with fresh state
export function UserEditorShell({ selectedUserId }: { selectedUserId: string }) {
  return <DraftNoteForm key={selectedUserId} userId={selectedUserId} />;
}

function DraftNoteForm({ userId }: { userId: string }) {
  return <textarea aria-label={`Notes for ${userId}`} defaultValue="" />;
}
```
See [`../02-state-and-rendering/05-state-preservation-and-reset.md`](../02-state-and-rendering/05-state-preservation-and-reset.md) for full reset semantics.

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Using `key={index}` on dynamic/filterable lists | Sibling indices shift on delete/insert, causing React to reuse wrong Fiber & DOM state | Use stable domain IDs (`key={item.id}`) |
| Generating `key={Math.random()}` or `crypto.randomUUID()` in render | New key every render forces React to destroy and remount every DOM node | Generate IDs once at item creation time |
| Placing `key` inside the child component (`<li key={id}>` inside `<Item />`) | Reconciler reads `key` on the element returned directly inside `.map()` | Put `key={item.id}` on `<Item key={item.id} />` |
| Calling `items.sort()` directly on props/state | `Array.prototype.sort` mutates in-place, violating React purity and immutability | Use `items.toSorted(...)` or `[...items].sort(...)` |
| Duplicate keys among siblings | Reconciler logs dev warning and drops or mis-orders elements | Ensure keys are unique per sibling list (e.g., `${groupId}-${itemId}`) |
| Fetching or filtering with Zustand/TanStack Query directly inside `ui/` list row | Layer violation: couples presentational row to store/network | Compute derived lists in `domain/` + `model/`, pass plain arrays to `ui/` |

---

## 5. React Internals: Beneath the Abstraction

During reconciliation, React compares the previous Fiber child linked list (`current.child`) against the newly returned array of React elements:

1. **First pass (linear scan)**: React walks both the old Fiber list and the new element array from index `0`. If `oldFiber.key === newElement.key` and `oldFiber.type === newElement.type`, it reuses the Fiber node. If keys mismatch, it stops the linear scan.
2. **Second pass (Map lookup)**: React places remaining old Fibers into a `Map<key | index, Fiber>`. For each remaining new element, it looks up `existingChildren.get(newElement.key ?? newIndex)`.
3. **Placement / Deletion**: Matched Fibers are moved (marked with `Placement` flag if their index moved backward); unmatched old Fibers are scheduled for `Deletion`.

In the modern JSX runtime (`react/jsx-runtime`), `key` is passed as the **3rd argument** to `_jsx(type, props, key)` so React never has to copy `props` just to strip `key` out.

---

## 6. Performance, Bundling & React Compiler

- **Avoid O(n) remounts**: Stable keys let React reuse DOM nodes and skip re-running child effects on reorder.
- **Large lists (1,000+ rows)**: Keys alone do not make 10,000 DOM nodes fast. Use pagination or windowing via `@tanstack/react-virtual` (see [`../14-performance/04-virtualization.md`](../14-performance/04-virtualization.md)).
- **React Compiler 1.0**: Automatically memoizes JSX inside `.map()` callbacks when the callback and item props do not mutate external state, eliminating manual `React.memo` wrappers in most lists.

---

## 7. Accessibility (a11y) & Usability

- **Semantic list markup**: Use `<ul>` / `<ol>` + `<li>` (or `role="list"` if CSS `list-style: none` removes semantics in Safari) so screen readers announce item counts ("List, 5 items").
- **Empty states**: Announce empty search results politely (`<p role="status">No matching products.</p>`) without stealing focus.
- **Focus management on deletion**: When a user clicks "Remove" on a list item, move focus to the next item's action button, the previous item, or an empty-state heading so keyboard focus is not lost to `document.body`. See [`../08-accessibility/02-keyboard-and-focus-management.md`](../08-accessibility/02-keyboard-and-focus-management.md).

---

## 8. Testing & Verification Patterns

```tsx
// domain/productRules.test.ts (Zero React, zero DOM)
import { describe, it, expect } from 'vitest';
import { getVisibleProducts, type Product } from './productRules';

describe('getVisibleProducts', () => {
  const sample: Product[] = [
    { id: '1', name: 'Desk', price: 300, inStock: true },
    { id: '2', name: 'Lamp', price: 45, inStock: false },
    { id: '3', name: 'Chair', price: 180, inStock: true },
  ];

  it('filters in-stock items and sorts ascending without mutating input', () => {
    const result = getVisibleProducts(sample, true);
    expect(result.map((p) => p.id)).toEqual(['3', '1']);
    expect(sample.map((p) => p.id)).toEqual(['1', '2', '3']);
  });
});
```

```tsx
// ui/ProductListView.test.tsx (Props only — zero providers)
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { describe, it, expect, vi } from 'vitest';
import { ProductListView } from './ProductListView';

describe('ProductListView', () => {
  it('renders empty state when products array is empty', () => {
    render(
      <ProductListView
        products={[]}
        onlyInStock={false}
        onToggleInStock={vi.fn()}
        onRemove={vi.fn()}
      />,
    );
    expect(screen.getByText('No matching products.')).toBeInTheDocument();
  });

  it('emits item id when Remove is clicked', async () => {
    const user = userEvent.setup();
    const onRemove = vi.fn();
    render(
      <ProductListView
        products={[{ id: 'p-1', name: 'Chair', price: 180 }]}
        onlyInStock={false}
        onToggleInStock={vi.fn()}
        onRemove={onRemove}
      />,
    );

    await user.click(screen.getByRole('button', { name: 'Remove' }));
    expect(onRemove).toHaveBeenCalledWith('p-1');
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Automatic JSX runtime extracts `key` into `_jsx(type, props, key)` | Avoid spreading `key` inside `{...props}` (`<Item {...props} key={id} />` warns if `key` is in `props`) |
| **React 18** | Concurrent rendering can interrupt list reconciliation | Ensure `.map()` callbacks and sorting are pure (use `[...arr].sort()` or `toSorted()`) |
| **React 19** | Spreading an object containing `key` alongside JSX `key` is an explicit error; `key` remains strictly reserved | Pass `key` explicitly as a standalone JSX attribute; use `toSorted()` (ES2023+) |

---

## 10. Security & Hardening

- **Never use raw user input or PII as `key` if exposed in DOM/analytics**: Keys stay internal to React Fiber, but passing `id` props derived from untrusted URLs/JSON still requires validation in `domain/` (e.g. Zod schemas) before rendering.
- **Prevent Prototype Pollution / Duplicate Key Collisions**: Prefix composite keys or validate uniqueness in `domain/` when merging lists from multiple API endpoints.

---

## 11. Real-World Case Study

### Fixing Ghost Input Values in an Order Line-Item Editor
A B2B procurement app rendered editable order line items (`<LineItemRow key={index} />`) where each row held an uncontrolled quantity `<input defaultValue={row.qty} />` and a local "expand notes" toggle.
- **Symptom**: Deleting row #1 caused row #2's expanded notes drawer and typed quantity to jump onto row #3's SKU.
- **Root Cause**: Index keys caused React to keep Fiber nodes at indices `0..N-2` and drop index `N-1`, shifting every row's local state up by one position.
- **Fix**: Assigned stable `lineItemId` (generated via `crypto.randomUUID()` on row creation in `model/`) as `key={item.lineItemId}`, and moved sorting/subtotal calculation into `domain/orderRules.ts`.

---

## 12. Interview Q&A

<details>
<summary>1. Why does React require a key prop on list items?</summary>
Keys give each element a stable identity across renders so React's Fiber reconciler can match old and new elements accurately—moving existing DOM nodes and preserving state instead of destroying or mis-pairing them.
</details>

<details>
<summary>2. Why is using the array index as a key an anti-pattern for dynamic lists?</summary>
When items are inserted, deleted, or reordered, array indices shift. React matches Fibers by key, so index keys pair old component/DOM state (like input values or focus) with the wrong data item.
</details>

<details>
<summary>3. When is using the array index as a key acceptable?</summary>
Only when the list is completely static—it never reorders, never filters, and items are never inserted or removed—and items have no natural unique ID.
</details>

<details>
<summary>4. Can a child component read props.key?</summary>
No. React reserves <code>key</code> for reconciliation and strips it from <code>props</code>. If the child needs the identifier, pass it as a separate prop such as <code>id={item.id}</code>.
</details>

<details>
<summary>5. How do you render multiple sibling elements per list item without adding an extra DOM wrapper?</summary>
Import <code>Fragment</code> from <code>'react'</code> and render <code>&lt;Fragment key={item.id}&gt;...&lt;/Fragment&gt;</code>. The shorthand <code>&lt;&gt;...&lt;/&gt;</code> does not support attributes like <code>key</code>.
</details>

<details>
<summary>6. Why is Math.random() as a key worse than using the array index?</summary>
<code>Math.random()</code> produces a brand-new key on every render, forcing React to unmount every item, destroy its DOM/state, and remount from scratch on every single re-render.
</details>

<details>
<summary>7. Why should you avoid Array.prototype.sort() directly on props or state during render?</summary>
<code>sort()</code> mutates the array in-place, violating React component purity and causing subtle reference-equality bugs. Use <code>toSorted()</code> or <code>[...items].sort()</code> instead.
</details>

<details>
<summary>8. How can changing a key intentionally be useful?</summary>
Changing a component's <code>key</code> tells React it represents a different entity, unmounting the old instance and mounting a fresh one with reset local state (for example, resetting a form when switching <code>userId</code>).
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Render a Keyed Definition List</summary>

Render an array of `{ id, term, definition }` items inside a `<dl>` using `<Fragment key={...}>` so no extra `<div>` wraps `<dt>` and `<dd>`.

```tsx
import { Fragment } from 'react';

interface TermItem {
  readonly id: string;
  readonly term: string;
  readonly definition: string;
}

export function TermList({ terms }: { terms: readonly TermItem[] }) {
  if (terms.length === 0) return <p>No terms available.</p>;

  return (
    <dl>
      {terms.map((item) => (
        <Fragment key={item.id}>
          <dt>{item.term}</dt>
          <dd>{item.definition}</dd>
        </Fragment>
      ))}
    </dl>
  );
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Pure Sort Without Mutation</summary>

Write a pure `domain/` helper `sortByPriority` that sorts tasks ascending by `priority` without mutating the input array.

```ts
export interface Task {
  readonly id: string;
  readonly title: string;
  readonly priority: number;
}

export function sortByPriority(tasks: readonly Task[]): Task[] {
  return tasks.toSorted((a, b) => a.priority - b.priority);
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Fix an Index-Key Bug in a Deletable List</summary>

Refactor a list using `key={i}` so deleting the first row preserves typed notes in remaining rows.

```tsx
interface NoteRow {
  readonly id: string;
  readonly title: string;
}

export function NoteList({
  rows,
  onDelete,
}: {
  rows: readonly NoteRow[];
  onDelete: (id: string) => void;
}) {
  return (
    <ul>
      {rows.map((row) => (
        <li key={row.id}>
          <span>{row.title}</span>
          <input aria-label={`Comment for ${row.title}`} defaultValue="" />
          <button type="button" onClick={() => onDelete(row.id)}>
            Delete
          </button>
        </li>
      ))}
    </ul>
  );
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Composite Keys for Merged Feeds</summary>

Two API sources can return items with overlapping numeric IDs (`1`, `2`). Create a pure mapper in `domain/` that produces collision-free keys.

```ts
export interface RawFeedItem {
  readonly source: 'github' | 'jira';
  readonly externalId: number;
  readonly title: string;
}

export interface FeedViewItem {
  readonly key: string;
  readonly title: string;
}

export function toFeedViewItems(items: readonly RawFeedItem[]): FeedViewItem[] {
  return items.map((item) => ({
    key: `${item.source}:${item.externalId}`,
    title: item.title,
  }));
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Layered Searchable & Sortable Table</summary>

Split a searchable user table into `domain/` (filter + sort) and `ui/` (pure props-in, events-out table).

```ts
// domain/userTableRules.ts
export interface UserRow {
  readonly id: string;
  readonly name: string;
  readonly role: 'admin' | 'member';
}

export function filterAndSortUsers(
  users: readonly UserRow[],
  query: string,
): UserRow[] {
  const normalized = query.trim().toLowerCase();
  return users
    .filter((u) => u.name.toLowerCase().includes(normalized))
    .toSorted((a, b) => a.name.localeCompare(b.name));
}
```

```tsx
// ui/UserTableView.tsx
export function UserTableView({
  users,
  query,
  onQueryChange,
}: {
  users: readonly { id: string; name: string; role: string }[];
  query: string;
  onQueryChange: (next: string) => void;
}) {
  return (
    <div>
      <input
        type="search"
        aria-label="Filter users"
        value={query}
        onChange={(e) => onQueryChange(e.target.value)}
      />
      <table>
        <tbody>
          {users.map((u) => (
            <tr key={u.id}>
              <td>{u.name}</td>
              <td>{u.role}</td>
            </tr>
          ))}
        </tbody>
      </table>
    </div>
  );
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Key-Based Form Reset Shell</summary>

Build a `UserProfileEditorShell` that resets an uncontrolled draft form whenever `activeUserId` changes, without using `useEffect`.

```tsx
export function UserProfileEditorShell({
  activeUserId,
  initialBio,
  onSave,
}: {
  activeUserId: string;
  initialBio: string;
  onSave: (bio: string) => void;
}) {
  return (
    <BioForm
      key={activeUserId}
      initialBio={initialBio}
      onSave={onSave}
    />
  );
}

function BioForm({
  initialBio,
  onSave,
}: {
  initialBio: string;
  onSave: (bio: string) => void;
}) {
  return (
    <form
      onSubmit={(e) => {
        e.preventDefault();
        const formData = new FormData(e.currentTarget);
        onSave(String(formData.get('bio') ?? ''));
      }}
    >
      <textarea name="bio" defaultValue={initialBio} />
      <button type="submit">Save Bio</button>
    </form>
  );
}
```
</details>

---

**Navigation:** [← Previous: Conditional Rendering](./04-conditional-rendering.md) | [Module Index](./README.md) | [Next: Events →](./06-events.md)
