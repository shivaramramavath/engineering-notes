# Real-Time Collaboration with CRDTs & Yjs in React

- **Topic**: `21-specializations`
- **React version**: React 19.3
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: `yjs` (~25 KB gzipped) + `y-websocket` run outside React Fiber; React Compiler 1.0 memoizes mapped board arrays and cursor overlays so `ui/` only re-renders changed items.

---

## 1. Concept Overview

Multi-user collaborative apps (Figma, Notion, Miro) must resolve concurrent edits without losing work:

- **Operational Transformation (OT)**: Requires a central server to transform operation offsets sequentially. Breaks down offline.
- **CRDTs (Conflict-free Replicated Data Types / Yjs)**: Replicated data structures (`Y.Map`, `Y.Array`, `Y.Text`) that merge binary updates in any order—even after hours offline—and **mathematically converge** to identical state across all peers.

```mermaid
flowchart LR
    PeerA["Peer A: Y.Doc + Awareness"] <-->|Binary CRDT Delta| Relay["api/: CollaborationPort (y-websocket / Fake)"]
    Relay <-->|Binary CRDT Delta| PeerB["Peer B: Y.Doc + Awareness"]
    PeerA --> Model["model/: useCollabBoardViewModel"]
    Domain["domain/: NoteSchema & CRDT mappers"] --> Model
    Model -->|notes + peers + callbacks| UI["ui/: CollabBoardView (Props Only)"]
```

In our layered architecture, **entity schemas and snapshot mappers live in `domain/`**, `Y.Doc` / `WebsocketProvider` / `IndexeddbPersistence` live behind `api/` + `model/`, and `ui/` components only receive `notes`, `peers`, and emit `onAddNote` / `onPointerMove`.

---

## 2. Key Mechanics & Architecture

| Yjs Primitive | Purpose | React Sync Pattern |
| :--- | :--- | :--- |
| **`Y.Doc`** | Root CRDT container holding shared types | Instantiated in `api/` / `model/`, destroyed on unmount |
| **`Y.Map<T>` / `Y.Array<T>`** | Shared key-value maps & ordered lists | Observed via `observe()` -> snapshot in `model/` |
| **`Awareness`** | Ephemeral presence (cursors, user name, selection) | Throttled pointer updates (~30–50 ms); never persisted |
| **`Y.UndoManager`** | Per-user undo/redo scoped to local origin | Prevents `Ctrl+Z` from undoing a teammate's edits |

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Yjs binary merges execute synchronously in `Y.applyUpdate`; `observe` callbacks fire after `doc.transact(...)` completes. |
| **Batching Semantics** | Wrap multi-key updates in `doc.transact(() => { ... })` so Yjs emits a single binary delta and triggers a single React state update. |
| **StrictMode Behavior** | Double-mount in React 19 dev creates/destroys `WebsocketProvider` twice; always call `provider.destroy()` and `doc.destroy()` in cleanup. |
| **React Compiler Impact** | Auto-memoizes `notes.map(...)` props and cursor overlays so high-frequency `Awareness` cursor moves don't re-render static note cards. |

---

## 3. Real-World Code Examples

### 3.1 `domain/` — Collaborative Note & Peer Presence Types (No React)

```ts
// src/features/collab/domain/boardTypes.ts
import { z } from 'zod';

export const StickyNoteSchema = z.object({
  id: z.string().min(1),
  text: z.string().min(1).max(280),
  x: z.number(),
  y: z.number(),
  author: z.string().min(1),
});

export type StickyNote = z.infer<typeof StickyNoteSchema>;

export interface PeerPresence {
  readonly clientId: number;
  readonly name: string;
  readonly color: string;
  readonly cursor: { readonly x: number; readonly y: number } | null;
}

export function sortNotesById(notes: readonly StickyNote[]): StickyNote[] {
  return [...notes].sort((a, b) => a.id.localeCompare(b.id));
}
```

### 3.2 `api/` — `Y.Doc` Session Factory & Two-Peer Sync Helper

```ts
// src/features/collab/api/yjsBoardSession.ts
import * as Y from 'yjs';
import { StickyNoteSchema, type StickyNote } from '../domain/boardTypes';

export interface BoardCrdtSession {
  doc: Y.Doc;
  notesMap: Y.Map<StickyNote>;
  addNote: (note: StickyNote) => void;
  destroy: () => void;
}

export function createBoardCrdtSession(): BoardCrdtSession {
  const doc = new Y.Doc();
  const notesMap = doc.getMap<StickyNote>('notes');

  return {
    doc,
    notesMap,
    addNote(note) {
      const valid = StickyNoteSchema.parse(note);
      doc.transact(() => {
        notesMap.set(valid.id, valid);
      });
    },
    destroy() {
      doc.destroy();
    },
  };
}
```

### 3.3 `model/` — View-Model Hook Observing `Y.Map`

```ts
// src/features/collab/model/useCollabBoardViewModel.ts
import { useEffect, useState } from 'react';
import { createBoardCrdtSession } from '../api/yjsBoardSession';
import { sortNotesById, type PeerPresence, type StickyNote } from '../domain/boardTypes';

export function useCollabBoardViewModel(authorName: string) {
  const [session] = useState(() => createBoardCrdtSession());
  const [notes, setNotes] = useState<StickyNote[]>([]);
  const [peers] = useState<PeerPresence[]>([]);

  useEffect(() => {
    const sync = () => setNotes(sortNotesById(Array.from(session.notesMap.values())));
    sync();
    session.notesMap.observe(sync);
    return () => {
      session.notesMap.unobserve(sync);
      session.destroy();
    };
  }, [session]);

  const onAddNote = (text: string, x = 40, y = 40) => {
    session.addNote({
      id: crypto.randomUUID(),
      text,
      x,
      y,
      author: authorName,
    });
  };

  return { notes, peers, onAddNote };
}
```

### 3.4 `ui/` — Presentational Board & Peer Cursors (Props Only)

```tsx
// src/features/collab/ui/CollabBoardView.tsx
import { useState } from 'react';

export interface NoteCardProps {
  readonly id: string;
  readonly text: string;
  readonly author: string;
}

export interface PeerCursorProps {
  readonly clientId: number;
  readonly name: string;
  readonly color: string;
  readonly cursor: { readonly x: number; readonly y: number } | null;
}

interface CollabBoardViewProps {
  notes: readonly NoteCardProps[];
  peers: readonly PeerCursorProps[];
  onAddNote: (text: string) => void;
}

export function CollabBoardView({ notes, peers, onAddNote }: CollabBoardViewProps) {
  const [draft, setDraft] = useState('');

  return (
    <section aria-label="Collaborative board" className="relative rounded-xl border p-4">
      <form
        onSubmit={(e) => {
          e.preventDefault();
          if (!draft.trim()) return;
          onAddNote(draft.trim());
          setDraft('');
        }}
        className="mb-4 flex gap-2"
      >
        <input
          value={draft}
          onChange={(e) => setDraft(e.target.value)}
          placeholder="Add sticky note…"
          aria-label="Sticky note text"
          className="flex-1 rounded border px-2 py-1 text-sm"
        />
        <button type="submit" className="rounded bg-blue-600 px-3 py-1 text-sm text-white">
          Post
        </button>
      </form>

      <ul className="grid gap-2 sm:grid-cols-2">
        {notes.map((note) => (
          <li key={note.id} className="rounded border bg-amber-50 p-3 text-sm">
            <p>{note.text}</p>
            <span className="text-xs text-slate-500">— {note.author}</span>
          </li>
        ))}
      </ul>

      <div aria-hidden="true">
        {peers.map((peer) =>
          peer.cursor ? (
            <span
              key={peer.clientId}
              style={{ transform: `translate(${peer.cursor.x}px, ${peer.cursor.y}px)`, color: peer.color }}
              className="pointer-events-none absolute left-0 top-0 text-xs font-semibold"
            >
              ▲ {peer.name}
            </span>
          ) : null,
        )}
      </div>
    </section>
  );
}
```

```text
Output:
Peer A adds note "Ship v2" -> Y.encodeStateAsUpdate(docA) (binary Uint8Array)
-> Y.applyUpdate(docB, update) -> Peer B's notesMap converges immediately with identical StickyNote.
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Storing `Y.Doc` or `Y.Map` directly in `ui/` components | Leaks CRDT lifecycle & WebSocket wiring into JSX | Isolate `Y.Doc` in `api/` + `model/` and pass plain `StickyNote[]` to `ui/` |
| Mutating `Y.Map` keys in a loop without `doc.transact()` | Fires N network frames and N React re-renders | Batch mutations in `doc.transact(() => { ... })` |
| Writing cursor coordinates into `Y.Map` instead of `Awareness` | Pollutes permanent document history with millions of mouse moves | Use ephemeral `provider.awareness.setLocalStateField('cursor', ...)` |
| Using global `Ctrl+Z` on `Y.Doc` without `Y.UndoManager` | Undoes other teammates' recent edits | Scope `new Y.UndoManager(notesMap)` to local client origin |
| Broadcasting `Awareness` on every raw `pointermove` without throttling | Floods WebSocket with 120 msgs/sec per user | Throttle cursor updates to 30–50 ms in `model/` |
| Skipping `provider.destroy()` in `useEffect` cleanup | Duplicate WebSocket connections & ghost cursors in React StrictMode | Always call `provider.destroy()` and `doc.destroy()` on unmount |

---

## 5. React Internals: Beneath the Abstraction

Yjs stores document state in a compact **double-linked list of CRDT items** (`Item` structs with Lamport timestamps `[clientId, clock]`) outside React's heap. React does not diff the CRDT graph; instead, `model/` subscribes to `notesMap.observe(...)` (or `observeDeep`) and projects an immutable snapshot (`StickyNote[]`) into React state. Separating **ephemeral `Awareness`** (cursor positions) into its own sibling overlay component prevents 30 Hz cursor updates from re-reconciling the entire note-card grid.

---

## 6. Performance, Bundling & React Compiler

- **Binary wire format**: Yjs deltas are `Uint8Array`s (often 10–30 bytes per edit), orders of magnitude smaller than JSON diffs.
- **Local-first persistence**: Pair `y-websocket` with `y-indexeddb` in `api/` so documents open instantaneously offline and merge seamlessly on reconnect.
- **React Compiler 1.0**: Auto-memoizes note card elements and `onAddNote` callbacks, keeping re-renders localized when a single peer moves their cursor.

---

## 7. Accessibility (a11y) & Usability

- **Hide decorative cursors from screen readers**: Mark `PeerCursorsOverlay` with `aria-hidden="true"` so screen readers aren't flooded with constant cursor coordinate announcements.
- **Polite remote-edit announcements**: Use a debounced `aria-live="polite"` status region (e.g., `"Alice added a note"`) rather than interrupting the user's current typing focus.

---

## 8. Testing & Verification Patterns

```ts
// src/features/collab/api/yjsBoardSession.test.ts
import * as Y from 'yjs';
import { describe, it, expect } from 'vitest';
import { createBoardCrdtSession } from './yjsBoardSession';

describe('Yjs two-peer convergence', () => {
  it('converges concurrent notes across two offline docs', () => {
    const a = createBoardCrdtSession();
    const b = createBoardCrdtSession();

    a.addNote({ id: '1', text: 'From A', x: 10, y: 10, author: 'Alice' });
    b.addNote({ id: '2', text: 'From B', x: 20, y: 20, author: 'Bob' });

    Y.applyUpdate(a.doc, Y.encodeStateAsUpdate(b.doc));
    Y.applyUpdate(b.doc, Y.encodeStateAsUpdate(a.doc));

    expect(a.notesMap.size).toBe(2);
    expect(b.notesMap.get('1')?.text).toBe('From A');
    a.destroy();
    b.destroy();
  });
});
```

```text
Output:
 ✓ src/features/collab/api/yjsBoardSession.test.ts (1)
Test Files  1 passed (1)
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Manual `useEffect` + `useState` observers for `Y.Map` / `Y.Array`. | Worked, but prone to torn reads under async updates. |
| **React 18** | StrictMode double-effect exposed uncleaned `WebsocketProvider` sockets. | Ensure `provider.destroy()` runs in cleanup; `useSyncExternalStore` available. |
| **React 19.3** | React Compiler 1.0 stabilizes projected CRDT arrays passed to `ui/`. | Pair `yjs` v13.6+ with `model/` hooks and `useTransition` for heavy document loads. |

---

## 10. Security & Hardening

- **Room authorization**: Never trust client-supplied `roomName` alone; authenticate WebSocket upgrades with short-lived JWT tokens in `y-websocket` `params` and validate permissions server-side.
- **Schema validation on remote updates**: Validate decoded `Y.Map` entries with `StickyNoteSchema.safeParse()` in `domain/` before rendering, guarding against malformed payloads from compromised peers.

---

## 11. Real-World Case Study

A collaborative whiteboard app suffered WebSocket saturation and 40 fps drops with 12 concurrent users because cursor coordinates were written into a shared `Y.Map` on every `pointermove`. Moving cursors to throttled `Awareness` state (`40 ms`), wrapping multi-field note edits in `doc.transact()`, and isolating `ui/CollabBoardView` as a props-only component cut WebSocket traffic by 85% and restored 60 fps canvas interaction.

---

## 12. Interview Q&A

<details>
<summary>1. Why are CRDTs preferred over Operational Transformation (OT) for local-first React apps?</summary>

OT requires a central server to transform operation indices sequentially, making long offline edits fragile. CRDTs like Yjs encode causal metadata per item so any two replicas can merge binary updates in any order and mathematically converge without a central coordinator.

</details>

<details>
<summary>2. What is the difference between `Y.Map` and `Awareness` in Yjs?</summary>

`Y.Map` is durable, conflict-free document state persisted and merged across all peers. `Awareness` is ephemeral, unpersisted presence state (live cursors, online users, active selections) that expires automatically when a peer disconnects.

</details>

<details>
<summary>3. Why should multiple Yjs mutations be wrapped in `doc.transact()`?</summary>

Without `doc.transact()`, each `.set()` emits a separate binary update over WebSocket and triggers a separate `.observe()` callback in React. Wrapping them in one transaction emits a single merged update and one React re-render.

</details>

<details>
<summary>4. How does `Y.UndoManager` avoid undoing another user's work?</summary>

`Y.UndoManager` tracks only transactions originating from the local client's `origin` token, so pressing `Ctrl+Z` reverts your own edits while preserving teammates' concurrent changes.

</details>

<details>
<summary>5. How do you test Yjs collaboration deterministically in Vitest without a WebSocket server?</summary>

Create two `Y.Doc` instances in memory and exchange `Y.encodeStateAsUpdate` / `Y.applyUpdate` buffers directly in Vitest to verify convergence, conflict resolution, and `model/` hook behavior.

</details>

<details>
<summary>6. Why must `WebsocketProvider` be destroyed in `useEffect` cleanup under React 19 StrictMode?</summary>

StrictMode mounts, unmounts, and remounts components in development. Without `provider.destroy()`, two live WebSocket connections stay open for the same tab, duplicating updates and leaving ghost peer cursors.

</details>

<details>
<summary>7. How do you keep `ui/` components clean in a Yjs-powered feature?</summary>

Keep `Y.Doc`, `WebsocketProvider`, and `.observe()` inside `api/` and `model/`. Pass plain `StickyNote[]` and `PeerPresence[]` arrays plus `onAddNote` callbacks into `ui/`.

</details>

<details>
<summary>8. How do you prevent malicious peers from crashing your UI via malformed `Y.Map` data?</summary>

Run `StickyNoteSchema.safeParse(entry)` in `domain/` when mapping `Y.Map` values to UI snapshots, discarding or quarantining invalid records.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Safe CRDT Snapshot Mapper</summary>

Write a pure `domain/` function `extractValidNotes(rawValues: Iterable<unknown>): StickyNote[]` using `StickyNoteSchema.safeParse` to skip malformed entries.

```ts
import { StickyNoteSchema, type StickyNote } from './boardTypes';

export function extractValidNotes(rawValues: Iterable<unknown>): StickyNote[] {
  const out: StickyNote[] = [];
  for (const item of rawValues) {
    const res = StickyNoteSchema.safeParse(item);
    if (res.success) out.push(res.data);
  }
  return out;
}
```

</details>

<details>
<summary>Exercise 2 (Easy): Accessible Peer Presence Pill List</summary>

Build a `ui/` `ActivePeersView` that renders peer badges with `aria-label="Active collaborators"`.

```tsx
export function ActivePeersView({ peers }: { peers: readonly { clientId: number; name: string; color: string }[] }) {
  return (
    <ul aria-label="Active collaborators" className="flex gap-2">
      {peers.map((p) => (
        <li key={p.clientId} style={{ borderColor: p.color }} className="rounded-full border px-2 py-0.5 text-xs">
          {p.name}
        </li>
      ))}
    </ul>
  );
}
```

</details>

<details>
<summary>Exercise 3 (Medium): Throttled Cursor Broadcaster</summary>

Write a helper `throttleCursor(fn: (x: number, y: number) => void, ms = 40)` for `model/` so `Awareness` updates fire at most once per 40 ms.

```ts
export function throttleCursor(fn: (x: number, y: number) => void, ms = 40) {
  let last = 0;
  return (x: number, y: number) => {
    const now = Date.now();
    if (now - last >= ms) {
      last = now;
      fn(x, y);
    }
  };
}
```

</details>

<details>
<summary>Exercise 4 (Medium): Scoped `Y.UndoManager` in `api/`</summary>

Add `undo()` and `redo()` methods to `createBoardCrdtSession()` using `new Y.UndoManager(notesMap)`.

```ts
import * as Y from 'yjs';
// Inside createBoardCrdtSession:
// const undoManager = new Y.UndoManager(notesMap);
// expose undo: () => undoManager.undo(), redo: () => undoManager.redo(), and undoManager.destroy() in destroy().
```

</details>

<details>
<summary>Exercise 5 (Hard): Two-Peer Offline Partition Merge Test</summary>

Write a Vitest test where Peer A and Peer B both edit note `'shared-1'` while disconnected, then sync updates and verify both converge to the exact same value.

```ts
// Apply updates in both orders: A->B then B->A, and assert a.notesMap.get('shared-1') equals b.notesMap.get('shared-1').
```

</details>

<details>
<summary>Exercise 6 (Hard): `y-indexeddb` Offline Persistence Adapter</summary>

Extend `api/` so `createBoardCrdtSession` attaches `IndexeddbPersistence(roomName, doc)` and resolves a `whenSynced` promise before marking the board ready.

```ts
// import { IndexeddbPersistence } from 'y-indexeddb';
// const idb = new IndexeddbPersistence(roomName, doc);
// await new Promise<void>((resolve) => idb.once('synced', () => resolve()));
```

</details>

---

**Navigation:** [← Previous: 08 — Progressive Web Apps & Offline-First](./08-pwa-and-offline-first.md) | [Module Index](./README.md) | [Next: 10 — Generative AI Chat UIs & Streaming →](./10-ai-chat-uis-streaming.md)
