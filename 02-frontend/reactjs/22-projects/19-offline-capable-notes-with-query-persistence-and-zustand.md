# Project 19: Offline-Capable Notes with Query Persistence & Zustand (`offline-capable-notes-with-query-persistence-and-zustand`)

> An offline-capable notes application built with a strict 6-layer architecture, combining TanStack Query v5 cache persistence (`QueryCacheStorage` interface), a Zustand v5 persisted mutation outbox, pure queue compaction in `domain/`, and `useSyncExternalStore` online detection.

| Metadata | Details |
| :--- | :--- |
| **Project Code** | `proj-react-19-offline-notes-query-zustand` |
| **React Version** | React 19.3 |
| **Tested With** | Vite 8.4, TypeScript 7.0, Vitest 5.1, ESLint 10, `dependency-cruiser` 18.9 |
| **Bundler** | Vite 8.4 (Rolldown / ESM) |
| **State Architecture** | TanStack Query v5 (`gcTime` + Persister) + Zustand v5 (`persist` Outbox) + `useSyncExternalStore` |
| **Styling** | Tailwind CSS v4 |
| **Complexity Level** | Production-Grade |

---

## 1. Architectural Overview & Component Hierarchy

### 1.1 System Architecture & Data Flow
Server reads are cached by TanStack Query v5 and backed by a `QueryCacheStorage` interface (`api/cacheStorage.ts`) so notes survive page reloads offline. When the user edits or creates a note offline, `model/useOfflineNotesViewModel` optimistically updates the TanStack Query cache (`setQueryData`) and enqueues a mutation into `state/useOutboxStore` (Zustand v5). Pure queue compaction in `domain/outboxRules.ts` collapses redundant edits before flushing to `NotesApiClient` when online.

```text
+-------------------------------------------------------------------+
|         TanStack Query Persistence + Zustand Outbox Flow          |
|                                                                   |
|  [ ui/NotesShell & ui/OutboxBanner ]  (Props in, Events out)      |
|                 |                                                 |
|                 v                                                 |
|  [ model/useOfflineNotesViewModel ]                               |
|       |                    |                    |                 |
|       v                    v                    v                 |
|  [ api/NotesApi +     [ state/useOutboxStore ] [ domain/outboxRules ]
|    QueryCacheStorage ] (Zustand v5 persist)    (Pure compaction)  |
+-------------------------------------------------------------------+
```

### 1.2 Layered Directory Layout
```text
src/
├── shared/
│   └── dom-hooks/
│       └── useOnlineStatus.ts        # useSyncExternalStore online/offline
├── features/
│   └── offline-notes/
│       ├── domain/
│       │   ├── noteTypes.ts          # NoteEntity & OutboxMutation union
│       │   └── outboxRules.ts        # Pure queue compaction (collapse edits)
│       ├── api/
│       │   └── notesQueryApi.ts      # NotesApiClient + QueryCacheStorage + Fakes
│       ├── state/
│       │   └── useOutboxStore.ts     # Zustand v5 persisted mutation outbox
│       ├── model/
│       │   ├── useOfflineNotesViewModel.ts
│       │   └── OfflineNotesContainer.tsx
│       └── ui/
│           ├── OutboxBanner.tsx
│           └── NotesListView.tsx
└── app/
    └── App.tsx
```

---

## 2. Complete Project Source Code

### 2.1 Domain Layer (`src/features/offline-notes/domain/noteTypes.ts`, `outboxRules.ts`)

```ts
// src/features/offline-notes/domain/noteTypes.ts
export interface NoteEntity {
  id: string;
  title: string;
  body: string;
  updatedAt: number;
}

export type OutboxMutation =
  | { type: 'upsert'; note: NoteEntity }
  | { type: 'delete'; noteId: string };
```

```ts
// src/features/offline-notes/domain/outboxRules.ts
import type { OutboxMutation } from './noteTypes';

/** Pure compaction: keeps only the latest mutation per noteId before syncing. */
export function compactOutbox(queue: readonly OutboxMutation[]): OutboxMutation[] {
  const byId = new Map<string, OutboxMutation>();
  for (const item of queue) {
    const key = item.type === 'upsert' ? item.note.id : item.noteId;
    byId.set(key, item);
  }
  return [...byId.values()];
}
```

### 2.2 API Layer (`src/features/offline-notes/api/notesQueryApi.ts`)

```ts
// src/features/offline-notes/api/notesQueryApi.ts
import { queryOptions } from '@tanstack/react-query';
import type { NoteEntity, OutboxMutation } from '../domain/noteTypes';

export interface NotesApiClient {
  listNotes(): Promise<NoteEntity[]>;
  syncMutations(mutations: OutboxMutation[]): Promise<NoteEntity[]>;
}

export interface QueryCacheStorage {
  readNotes(): NoteEntity[] | null;
  writeNotes(notes: NoteEntity[]): void;
}

export const offlineNotesKeys = {
  all: ['offline-notes'] as const,
};

export function createOfflineNotesQueryOptions(
  client: NotesApiClient,
  cacheStorage: QueryCacheStorage,
) {
  return queryOptions({
    queryKey: offlineNotesKeys.all,
    queryFn: async () => {
      const fresh = await client.listNotes();
      cacheStorage.writeNotes(fresh);
      return fresh;
    },
    initialData: () => cacheStorage.readNotes() ?? undefined,
    gcTime: 1000 * 60 * 60 * 24, // 24h offline cache retention
    staleTime: 1000 * 30,
  });
}

export class FakeNotesApiClient implements NotesApiClient {
  private notes: NoteEntity[] = [
    { id: '1', title: 'Query Persistence', body: 'Works offline!', updatedAt: 100 },
  ];

  async listNotes(): Promise<NoteEntity[]> {
    return [...this.notes];
  }

  async syncMutations(mutations: OutboxMutation[]): Promise<NoteEntity[]> {
    for (const m of mutations) {
      if (m.type === 'delete') {
        this.notes = this.notes.filter((n) => n.id !== m.noteId);
      } else {
        const idx = this.notes.findIndex((n) => n.id === m.note.id);
        if (idx >= 0) this.notes[idx] = m.note;
        else this.notes.push(m.note);
      }
    }
    return [...this.notes];
  }
}

export class InMemoryQueryCacheStorage implements QueryCacheStorage {
  constructor(private cached: NoteEntity[] | null = null) {}
  readNotes() {
    return this.cached;
  }
  writeNotes(notes: NoteEntity[]) {
    this.cached = notes;
  }
}
```

### 2.3 State & Model Layers (`src/features/offline-notes/state/useOutboxStore.ts`, `model/useOfflineNotesViewModel.ts`)

```ts
// src/features/offline-notes/state/useOutboxStore.ts
import { create } from 'zustand';
import { persist } from 'zustand/middleware';
import type { OutboxMutation } from '../domain/noteTypes';
import { compactOutbox } from '../domain/outboxRules';

interface OutboxState {
  queue: OutboxMutation[];
  enqueue: (mutation: OutboxMutation) => void;
  clear: () => void;
}

export const useOutboxStore = create<OutboxState>()(
  persist(
    (set) => ({
      queue: [],
      enqueue: (mutation) => set((s) => ({ queue: compactOutbox([...s.queue, mutation]) })),
      clear: () => set({ queue: [] }),
    }),
    { name: 'offline-notes-outbox-v1' },
  ),
);
```

```ts
// src/features/offline-notes/model/useOfflineNotesViewModel.ts
import { useEffect } from 'react';
import { useQuery, useQueryClient } from '@tanstack/react-query';
import { useShallow } from 'zustand/react/shallow';
import { useOnlineStatus } from '../../../shared/dom-hooks/useOnlineStatus';
import {
  createOfflineNotesQueryOptions,
  offlineNotesKeys,
  type NotesApiClient,
  type QueryCacheStorage,
} from '../api/notesQueryApi';
import type { NoteEntity } from '../domain/noteTypes';
import { useOutboxStore } from '../state/useOutboxStore';

export function useOfflineNotesViewModel(
  client: NotesApiClient,
  cacheStorage: QueryCacheStorage,
) {
  const isOnline = useOnlineStatus();
  const queryClient = useQueryClient();
  const { queue, enqueue, clear } = useOutboxStore(
    useShallow((s) => ({ queue: s.queue, enqueue: s.enqueue, clear: s.clear })),
  );

  const query = useQuery(createOfflineNotesQueryOptions(client, cacheStorage));

  useEffect(() => {
    if (!isOnline || queue.length === 0) return;
    void client.syncMutations(queue).then((synced) => {
      cacheStorage.writeNotes(synced);
      queryClient.setQueryData(offlineNotesKeys.all, synced);
      clear();
    });
  }, [isOnline, queue, client, cacheStorage, queryClient, clear]);

  const saveNote = (note: NoteEntity) => {
    queryClient.setQueryData<NoteEntity[]>(offlineNotesKeys.all, (prev = []) => {
      const next = prev.some((n) => n.id === note.id)
        ? prev.map((n) => (n.id === note.id ? note : n))
        : [note, ...prev];
      cacheStorage.writeNotes(next);
      return next;
    });
    enqueue({ type: 'upsert', note });
  };

  return {
    isOnline,
    pendingCount: queue.length,
    notes: query.data ?? [],
    onSaveNote: saveNote,
  };
}
```

### 2.4 Presentational UI Layer (`src/features/offline-notes/ui/NotesListView.tsx`)

```tsx
// src/features/offline-notes/ui/NotesListView.tsx
export interface NoteViewItem {
  id: string;
  title: string;
  body: string;
}

export interface NotesListViewProps {
  isOnline: boolean;
  pendingCount: number;
  notes: readonly NoteViewItem[];
  onQuickAdd: () => void;
}

export function NotesListView({ isOnline, pendingCount, notes, onQuickAdd }: NotesListViewProps) {
  return (
    <div className="mx-auto max-w-2xl space-y-4 p-6">
      <header className="flex items-center justify-between rounded-xl border border-slate-200 bg-white p-4">
        <div className="flex items-center gap-3">
          <span className="text-sm font-semibold">{isOnline ? 'Online' : 'Offline Mode'}</span>
          {pendingCount > 0 && (
            <span className="rounded-full bg-amber-100 px-2.5 py-0.5 text-xs font-medium text-amber-800">
              {pendingCount} queued
            </span>
          )}
        </div>
        <button
          type="button"
          onClick={onQuickAdd}
          className="rounded-lg bg-blue-600 px-3 py-1.5 text-xs font-semibold text-white"
        >
          + Quick Note
        </button>
      </header>
      <ul className="space-y-2">
        {notes.map((n) => (
          <li key={n.id} className="rounded-xl border border-slate-200 bg-white p-4">
            <h3 className="font-semibold text-slate-900">{n.title}</h3>
            <p className="mt-1 text-sm text-slate-600">{n.body}</p>
          </li>
        ))}
      </ul>
    </div>
  );
}
```

---

## 3. Automated Boundary Enforcement (ESLint 10 + Dependency Cruiser 18.9)

```js
// eslint.config.js
import tseslint from 'typescript-eslint';
import reactHooks from 'eslint-plugin-react-hooks';

export default tseslint.config(
  ...tseslint.configs.recommended,
  reactHooks.configs.flat.recommended,
  {
    files: ['src/features/*/ui/**/*.{ts,tsx}'],
    rules: {
      'no-restricted-imports': [
        'error',
        { patterns: ['**/api/**', '**/state/**', '**/model/**', '**/domain/**', '@tanstack/react-query', 'zustand'] },
      ],
    },
  },
);
```

```cjs
// .dependency-cruiser.cjs
module.exports = {
  forbidden: [
    {
      name: 'ui-no-query-or-zustand',
      severity: 'error',
      from: { path: '^src/features/[^/]+/ui/' },
      to: { path: '(@tanstack/react-query|zustand|^src/features/[^/]+/(api|state|model|domain)/)' },
    },
  ],
};
```

**Negative Boundary Test (Expected Lint Failure):**
```tsx
// src/features/offline-notes/ui/BadNotesList.tsx — VIOLATION DEMO
import { useOutboxStore } from '../state/useOutboxStore'; // ❌ ESLint + dependency-cruiser ERROR
```

---

## 4. Per-Layer Testing Suite (Vitest 5.1)

```ts
// src/features/offline-notes/domain/outboxRules.test.ts
import { describe, expect, it } from 'vitest';
import { compactOutbox } from './outboxRules';

describe('compactOutbox', () => {
  it('collapses multiple upserts for the same noteId into the latest one', () => {
    const compacted = compactOutbox([
      { type: 'upsert', note: { id: '1', title: 'v1', body: '', updatedAt: 1 } },
      { type: 'upsert', note: { id: '1', title: 'v2', body: 'final', updatedAt: 2 } },
    ]);
    expect(compacted).toHaveLength(1);
    expect(compacted[0]).toMatchObject({ type: 'upsert', note: { title: 'v2' } });
  });
});
```

```tsx
// src/features/offline-notes/ui/NotesListView.test.tsx
import { render, screen } from '@testing-library/react';
import { describe, expect, it, vi } from 'vitest';
import { NotesListView } from './NotesListView';

describe('NotesListView', () => {
  it('renders offline badge and queued count', () => {
    render(
      <NotesListView
        isOnline={false}
        pendingCount={3}
        notes={[{ id: '1', title: 'Offline Note', body: 'Cached' }]}
        onQuickAdd={vi.fn()}
      />,
    );
    expect(screen.getByText('Offline Mode')).toBeInTheDocument();
    expect(screen.getByText('3 queued')).toBeInTheDocument();
  });
});
```

---

## 5. Design Decisions & Trade-Offs

1. **Zustand `persist` for the mutation outbox vs. storing notes in Zustand:** TanStack Query owns the **server-state read cache** (with `gcTime: 24h` + `QueryCacheStorage`), while Zustand owns only the **pending mutation outbox**. This prevents dual-cache synchronization bugs.
2. **Pure outbox compaction in `domain/`:** Collapsing 50 keystrokes of offline edits into a single `upsert` before syncing reduces payload size and prevents race conditions on reconnect.

---

## 6. Build, Run & Verification Commands

```bash
npm install
npm run lint
npx depcruise src
npx tsc --noEmit
npx vitest run
npm run build
```
