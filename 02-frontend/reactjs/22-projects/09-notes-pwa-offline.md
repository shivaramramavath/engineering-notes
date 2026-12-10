# Project 09: Offline-First Notes PWA (`notes-pwa-offline`)

> A Progressive Web App (PWA) note-taking system built with a strict 6-layer architecture, `Storage` & `ApiClient` dependency inversion, IndexedDB (Dexie.js) local persistence, `useSyncExternalStore` network status detection, and bidirectional background synchronization.

| Metadata | Details |
| :--- | :--- |
| **Project Code** | `proj-react-09-notes-pwa` |
| **React Version** | React 19.3 |
| **Tested With** | Vite 8.4, TypeScript 7.0, Vitest 5.1, ESLint 10, `dependency-cruiser` 18.9 |
| **Bundler** | Vite 8.4 (Rolldown / ESM) |
| **State Architecture** | IndexedDB (`NoteStorage` interface) + Zustand v5 (Sync Queue) + `useSyncExternalStore` |
| **Styling** | Tailwind CSS v4 |
| **Complexity Level** | Production-Grade |

---

## 1. Architectural Overview & Component Hierarchy

### 1.1 System Architecture & Data Flow
All note creations, edits, and deletions write directly to a local `NoteStorage` abstraction (backed by IndexedDB via Dexie.js in production, or an in-memory fake in tests). Network connectivity is observed via `useSyncExternalStore` in `shared/dom-hooks`. When online, `model/useNotesWorkspaceViewModel` flushes pending mutations through the `NotesSyncApiClient` interface.

```text
+-------------------------------------------------------------------+
|                   Offline Notes PWA Data Flow                     |
|                                                                   |
|  [ ui/NoteEditor & ui/NoteSidebar ]  (Props in, Events out)       |
|                 |                                                 |
|                 v                                                 |
|  [ model/useNotesWorkspaceViewModel ]                             |
|       |                    |                    |                 |
|       v                    v                    v                 |
|  [ state/syncStore ]  [ api/NoteStorage ]  [ api/NotesSyncApi ]   |
|  (Zustand v5 queue)   (Dexie / In-Memory)  (HTTP / Fake Client)   |
|       |                    |                    |                 |
|       +--------------------+--------------------+                 |
|                            v                                      |
|  [ domain/noteRules.ts ] (Pure TS + Zod v4 schemas + conflict LWW)|
+-------------------------------------------------------------------+
```

### 1.2 Layered Directory Layout
```text
src/
├── shared/
│   ├── dom-hooks/
│   │   └── useNetworkStatus.ts      # useSyncExternalStore online/offline hook
│   └── ui/
│       └── StatusBadge.tsx          # Generic accessible status pill
├── features/
│   └── notes/
│       ├── domain/
│       │   ├── noteSchema.ts        # Zod v4 schemas & Note entity types
│       │   └── noteRules.ts         # Pure conflict resolution (LWW) & search filter
│       ├── api/
│       │   ├── noteStorage.ts       # NoteStorage interface + Dexie + InMemory fakes
│       │   └── notesSyncApi.ts      # NotesSyncApiClient interface + HTTP + Fake
│       ├── state/
│       │   └── useSyncQueueStore.ts # Zustand v5 pending sync queue & activeNoteId
│       ├── model/
│       │   ├── useNotesWorkspaceViewModel.ts
│       │   └── NotesWorkspaceContainer.tsx
│       └── ui/
│           ├── NoteSidebar.tsx      # Presentational sidebar (props only)
│           └── NoteEditor.tsx       # Presentational editor (props only)
├── app/
│   └── App.tsx                      # Dependency composition root
└── main.tsx
```

---

## 2. Complete Project Source Code

### 2.1 Domain Layer (`src/features/notes/domain/noteSchema.ts`, `noteRules.ts`)

```ts
// src/features/notes/domain/noteSchema.ts
import { z } from 'zod';

export const SyncStatusSchema = z.enum(['synced', 'pending', 'conflict']);
export type SyncStatus = z.infer<typeof SyncStatusSchema>;

export const NoteSchema = z.object({
  id: z.string().min(1),
  title: z.string().max(160),
  content: z.string(),
  tags: z.array(z.string().min(1)),
  updatedAt: z.number().int().nonnegative(),
  syncStatus: SyncStatusSchema,
});

export type Note = z.infer<typeof NoteSchema>;

export interface NoteDraft {
  title: string;
  content: string;
  tags: string[];
}
```

```ts
// src/features/notes/domain/noteRules.ts
import type { Note } from './noteSchema';

/** Last-Write-Wins (LWW) pure merge between local and remote note versions. */
export function resolveNoteConflict(local: Note, remote: Note): Note {
  if (local.updatedAt >= remote.updatedAt) {
    return { ...local, syncStatus: 'pending' };
  }
  return { ...remote, syncStatus: 'synced' };
}

export function filterNotesByQuery(notes: readonly Note[], query: string): Note[] {
  const normalized = query.trim().toLowerCase();
  if (!normalized) return [...notes];
  return notes.filter(
    (note) =>
      note.title.toLowerCase().includes(normalized) ||
      note.content.toLowerCase().includes(normalized) ||
      note.tags.some((t) => t.toLowerCase().includes(normalized)),
  );
}
```

### 2.2 API & Storage Layer (`src/features/notes/api/noteStorage.ts`, `notesSyncApi.ts`)

```ts
// src/features/notes/api/noteStorage.ts
import Dexie, { type Table } from 'dexie';
import type { Note } from '../domain/noteSchema';

export interface NoteStorage {
  getAll(): Promise<Note[]>;
  put(note: Note): Promise<void>;
  remove(id: string): Promise<void>;
  getPending(): Promise<Note[]>;
}

class NotesDexieDB extends Dexie {
  notes!: Table<Note, string>;

  constructor() {
    super('OfflineNotesDB');
    this.version(1).stores({
      notes: 'id, updatedAt, syncStatus, *tags',
    });
  }
}

export class DexieNoteStorage implements NoteStorage {
  private readonly db = new NotesDexieDB();

  async getAll(): Promise<Note[]> {
    return this.db.notes.orderBy('updatedAt').reverse().toArray();
  }

  async put(note: Note): Promise<void> {
    await this.db.notes.put(note);
  }

  async remove(id: string): Promise<void> {
    await this.db.notes.delete(id);
  }

  async getPending(): Promise<Note[]> {
    return this.db.notes.where('syncStatus').equals('pending').toArray();
  }
}

/** Deterministic in-memory fake for Vitest & offline Storybook previews. */
export class InMemoryNoteStorage implements NoteStorage {
  private store = new Map<string, Note>();

  constructor(initial: Note[] = []) {
    for (const note of initial) {
      this.store.set(note.id, note);
    }
  }

  async getAll(): Promise<Note[]> {
    return [...this.store.values()].sort((a, b) => b.updatedAt - a.updatedAt);
  }

  async put(note: Note): Promise<void> {
    this.store.set(note.id, note);
  }

  async remove(id: string): Promise<void> {
    this.store.delete(id);
  }

  async getPending(): Promise<Note[]> {
    return [...this.store.values()].filter((n) => n.syncStatus === 'pending');
  }
}
```

```ts
// src/features/notes/api/notesSyncApi.ts
import type { Note } from '../domain/noteSchema';

export interface NotesSyncApiClient {
  pushNotes(notes: Note[]): Promise<{ syncedIds: string[]; serverNotes: Note[] }>;
}

export class HttpNotesSyncApiClient implements NotesSyncApiClient {
  constructor(private readonly baseUrl: string) {}

  async pushNotes(notes: Note[]): Promise<{ syncedIds: string[]; serverNotes: Note[] }> {
    const res = await fetch(`${this.baseUrl}/notes/sync`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ notes }),
    });
    if (!res.ok) throw new Error(`Sync failed: ${res.status}`);
    return res.json() as Promise<{ syncedIds: string[]; serverNotes: Note[] }>;
  }
}

export class FakeNotesSyncApiClient implements NotesSyncApiClient {
  public pushedBatches: Note[][] = [];

  async pushNotes(notes: Note[]): Promise<{ syncedIds: string[]; serverNotes: Note[] }> {
    this.pushedBatches.push(notes);
    return {
      syncedIds: notes.map((n) => n.id),
      serverNotes: notes.map((n) => ({ ...n, syncStatus: 'synced' })),
    };
  }
}
```

### 2.3 State & Shared DOM Hook Layer (`src/shared/dom-hooks/useNetworkStatus.ts`, `src/features/notes/state/useSyncQueueStore.ts`)

```ts
// src/shared/dom-hooks/useNetworkStatus.ts
import { useSyncExternalStore } from 'react';

function subscribe(callback: () => void): () => void {
  window.addEventListener('online', callback);
  window.addEventListener('offline', callback);
  return () => {
    window.removeEventListener('online', callback);
    window.removeEventListener('offline', callback);
  };
}

export function useNetworkStatus(): boolean {
  return useSyncExternalStore(
    subscribe,
    () => navigator.onLine,
    () => true,
  );
}
```

```ts
// src/features/notes/state/useSyncQueueStore.ts
import { create } from 'zustand';

interface NotesUiState {
  activeNoteId: string | null;
  searchQuery: string;
  isSyncing: boolean;
  lastSyncedAt: number | null;
  setActiveNoteId: (id: string | null) => void;
  setSearchQuery: (query: string) => void;
  setSyncing: (syncing: boolean) => void;
  markSyncedAt: (timestamp: number) => void;
}

export const useNotesUiStore = create<NotesUiState>((set) => ({
  activeNoteId: null,
  searchQuery: '',
  isSyncing: false,
  lastSyncedAt: null,
  setActiveNoteId: (activeNoteId) => set({ activeNoteId }),
  setSearchQuery: (searchQuery) => set({ searchQuery }),
  setSyncing: (isSyncing) => set({ isSyncing }),
  markSyncedAt: (lastSyncedAt) => set({ lastSyncedAt }),
}));
```

### 2.4 Model Layer (`src/features/notes/model/useNotesWorkspaceViewModel.ts`, `NotesWorkspaceContainer.tsx`)

```ts
// src/features/notes/model/useNotesWorkspaceViewModel.ts
import { useEffect, useState } from 'react';
import { useShallow } from 'zustand/react/shallow';
import { useNetworkStatus } from '../../../shared/dom-hooks/useNetworkStatus';
import type { NoteStorage } from '../api/noteStorage';
import type { NotesSyncApiClient } from '../api/notesSyncApi';
import type { Note, NoteDraft } from '../domain/noteSchema';
import { filterNotesByQuery, resolveNoteConflict } from '../domain/noteRules';
import { useNotesUiStore } from '../state/useSyncQueueStore';

export interface NotesWorkspaceDeps {
  storage: NoteStorage;
  syncApi: NotesSyncApiClient;
  now?: () => number;
}

export function useNotesWorkspaceViewModel({
  storage,
  syncApi,
  now = () => Date.now(),
}: NotesWorkspaceDeps) {
  const isOnline = useNetworkStatus();
  const [notes, setNotes] = useState<Note[]>([]);
  const { activeNoteId, searchQuery, isSyncing, setActiveNoteId, setSearchQuery, setSyncing, markSyncedAt } =
    useNotesUiStore(
      useShallow((s) => ({
        activeNoteId: s.activeNoteId,
        searchQuery: s.searchQuery,
        isSyncing: s.isSyncing,
        setActiveNoteId: s.setActiveNoteId,
        setSearchQuery: s.setSearchQuery,
        setSyncing: s.setSyncing,
        markSyncedAt: s.markSyncedAt,
      })),
    );

  useEffect(() => {
    void storage.getAll().then((loaded) => {
      setNotes(loaded);
      if (!activeNoteId && loaded.length > 0) {
        setActiveNoteId(loaded[0].id);
      }
    });
  }, [storage, activeNoteId, setActiveNoteId]);

  useEffect(() => {
    if (!isOnline) return;
    let cancelled = false;
    void (async () => {
      const pending = await storage.getPending();
      if (pending.length === 0 || cancelled) return;
      setSyncing(true);
      try {
        const { serverNotes } = await syncApi.pushNotes(pending);
        for (const remote of serverNotes) {
          const local = pending.find((p) => p.id === remote.id);
          const merged = local ? resolveNoteConflict(local, remote) : remote;
          await storage.put({ ...merged, syncStatus: 'synced' });
        }
        if (!cancelled) {
          setNotes(await storage.getAll());
          markSyncedAt(now());
        }
      } finally {
        if (!cancelled) setSyncing(false);
      }
    })();
    return () => {
      cancelled = true;
    };
  }, [isOnline, storage, syncApi, setSyncing, markSyncedAt, now]);

  const saveNote = async (id: string, draft: NoteDraft) => {
    const updated: Note = {
      id,
      title: draft.title,
      content: draft.content,
      tags: draft.tags,
      updatedAt: now(),
      syncStatus: 'pending',
    };
    await storage.put(updated);
    setNotes(await storage.getAll());
  };

  const createNote = async () => {
    const id = crypto.randomUUID();
    const blank: Note = {
      id,
      title: 'Untitled Note',
      content: '',
      tags: [],
      updatedAt: now(),
      syncStatus: 'pending',
    };
    await storage.put(blank);
    setNotes(await storage.getAll());
    setActiveNoteId(id);
  };

  const filteredNotes = filterNotesByQuery(notes, searchQuery);
  const activeNote = notes.find((n) => n.id === activeNoteId) ?? null;

  return {
    isOnline,
    isSyncing,
    searchQuery,
    notes: filteredNotes,
    activeNote,
    onSelectNote: setActiveNoteId,
    onSearchChange: setSearchQuery,
    onCreateNote: createNote,
    onSaveNote: saveNote,
  };
}
```

```tsx
// src/features/notes/model/NotesWorkspaceContainer.tsx
import type { NotesWorkspaceDeps } from './useNotesWorkspaceViewModel';
import { useNotesWorkspaceViewModel } from './useNotesWorkspaceViewModel';
import { NoteSidebar } from '../ui/NoteSidebar';
import { NoteEditor } from '../ui/NoteEditor';

export function NotesWorkspaceContainer({ deps }: { deps: NotesWorkspaceDeps }) {
  const vm = useNotesWorkspaceViewModel(deps);

  return (
    <div className="grid h-screen grid-cols-[280px_1fr] bg-slate-50">
      <NoteSidebar
        notes={vm.notes}
        activeNoteId={vm.activeNote?.id ?? null}
        searchQuery={vm.searchQuery}
        isOnline={vm.isOnline}
        isSyncing={vm.isSyncing}
        onSearchChange={vm.onSearchChange}
        onSelectNote={vm.onSelectNote}
        onCreateNote={vm.onCreateNote}
      />
      <NoteEditor note={vm.activeNote} onSave={vm.onSaveNote} />
    </div>
  );
}
```

### 2.5 Presentational UI Layer (`src/features/notes/ui/NoteSidebar.tsx`, `NoteEditor.tsx`)

```tsx
// src/features/notes/ui/NoteSidebar.tsx
export interface SidebarNoteItem {
  id: string;
  title: string;
  syncStatus: 'synced' | 'pending' | 'conflict';
}

export interface NoteSidebarProps {
  notes: readonly SidebarNoteItem[];
  activeNoteId: string | null;
  searchQuery: string;
  isOnline: boolean;
  isSyncing: boolean;
  onSearchChange: (q: string) => void;
  onSelectNote: (id: string) => void;
  onCreateNote: () => void;
}

export function NoteSidebar({
  notes,
  activeNoteId,
  searchQuery,
  isOnline,
  isSyncing,
  onSearchChange,
  onSelectNote,
  onCreateNote,
}: NoteSidebarProps) {
  return (
    <aside className="flex flex-col border-r border-slate-200 bg-white p-3">
      <div className="mb-3 flex items-center justify-between">
        <span
          role="status"
          className={`rounded-full px-2 py-0.5 text-xs font-medium ${
            isOnline ? 'bg-emerald-100 text-emerald-800' : 'bg-amber-100 text-amber-800'
          }`}
        >
          {isSyncing ? 'Syncing...' : isOnline ? 'Online' : 'Offline'}
        </span>
        <button
          type="button"
          onClick={onCreateNote}
          className="rounded-md bg-blue-600 px-2.5 py-1 text-xs font-semibold text-white hover:bg-blue-700"
        >
          + New
        </button>
      </div>
      <input
        type="search"
        aria-label="Search notes"
        value={searchQuery}
        onChange={(e) => onSearchChange(e.target.value)}
        placeholder="Search notes..."
        className="mb-3 rounded-md border border-slate-300 px-2.5 py-1.5 text-sm"
      />
      <ul className="space-y-1 overflow-y-auto">
        {notes.map((n) => (
          <li key={n.id}>
            <button
              type="button"
              onClick={() => onSelectNote(n.id)}
              aria-current={n.id === activeNoteId ? 'true' : undefined}
              className={`flex w-full items-center justify-between rounded-md px-2.5 py-2 text-left text-sm ${
                n.id === activeNoteId ? 'bg-blue-50 font-semibold text-blue-900' : 'hover:bg-slate-100'
              }`}
            >
              <span className="truncate">{n.title || 'Untitled'}</span>
              {n.syncStatus === 'pending' && (
                <span className="ml-2 text-[10px] text-amber-600">Pending</span>
              )}
            </button>
          </li>
        ))}
      </ul>
    </aside>
  );
}
```

```tsx
// src/features/notes/ui/NoteEditor.tsx
import { useEffect, useState } from 'react';

export interface EditableNote {
  id: string;
  title: string;
  content: string;
  tags: string[];
}

export interface NoteEditorProps {
  note: EditableNote | null;
  onSave: (id: string, draft: { title: string; content: string; tags: string[] }) => void;
}

export function NoteEditor({ note, onSave }: NoteEditorProps) {
  const [title, setTitle] = useState(note?.title ?? '');
  const [content, setContent] = useState(note?.content ?? '');

  useEffect(() => {
    setTitle(note?.title ?? '');
    setContent(note?.content ?? '');
  }, [note?.id, note?.title, note?.content]);

  if (!note) {
    return (
      <main className="flex items-center justify-center text-sm text-slate-500">
        Select or create a note to start writing offline.
      </main>
    );
  }

  return (
    <main className="flex flex-col gap-4 p-6">
      <div className="flex items-center justify-between gap-4">
        <input
          type="text"
          aria-label="Note title"
          value={title}
          onChange={(e) => setTitle(e.target.value)}
          className="w-full border-b border-slate-200 pb-2 text-2xl font-bold outline-none focus:border-blue-500"
        />
        <button
          type="button"
          onClick={() => onSave(note.id, { title, content, tags: note.tags })}
          className="rounded-md bg-slate-900 px-4 py-2 text-sm font-medium text-white hover:bg-slate-800"
        >
          Save
        </button>
      </div>
      <textarea
        aria-label="Note content"
        value={content}
        onChange={(e) => setContent(e.target.value)}
        className="flex-1 resize-none rounded-lg border border-slate-200 bg-white p-4 text-sm leading-relaxed outline-none focus:border-blue-500"
      />
    </main>
  );
}
```

---

## 3. Automated Boundary Enforcement (ESLint 10 + Dependency Cruiser 18.9)

```js
// eslint.config.js (ESLint 10 Flat Config)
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
        {
          patterns: ['**/api/**', '**/state/**', '**/model/**', '**/domain/**', 'dexie', 'zustand'],
        },
      ],
    },
  },
  {
    files: ['src/features/*/domain/**/*.ts'],
    rules: {
      'no-restricted-imports': [
        'error',
        { patterns: ['react', 'react-dom', '**/ui/**', '**/api/**', '**/state/**', '**/model/**'] },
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
      name: 'ui-must-not-import-non-shared-layers',
      severity: 'error',
      from: { path: '^src/features/[^/]+/ui/' },
      to: { path: '^src/features/[^/]+/(api|state|model|domain)/' },
    },
    {
      name: 'domain-must-be-framework-free',
      severity: 'error',
      from: { path: '^src/features/[^/]+/domain/' },
      to: { path: '^node_modules/(react|react-dom|dexie|zustand)/' },
    },
  ],
};
```

**Negative Boundary Test (Expected Lint Failure):**
```tsx
// src/features/notes/ui/BadNoteCard.tsx — VIOLATION DEMO
import { useNotesUiStore } from '../state/useSyncQueueStore'; // ❌ ESLint + dependency-cruiser ERROR
```

---

## 4. Per-Layer Testing Suite (Vitest 5.1)

```ts
// src/features/notes/domain/noteRules.test.ts (Zero React, Zero DOM)
import { describe, expect, it } from 'vitest';
import { filterNotesByQuery, resolveNoteConflict } from './noteRules';
import type { Note } from './noteSchema';

const baseNote: Note = {
  id: 'n1',
  title: 'Offline Architecture',
  content: 'IndexedDB first',
  tags: ['pwa'],
  updatedAt: 1000,
  syncStatus: 'pending',
};

describe('noteRules', () => {
  it('picks newer remote note on LWW conflict', () => {
    const remote: Note = { ...baseNote, title: 'Remote Edit', updatedAt: 2000, syncStatus: 'synced' };
    expect(resolveNoteConflict(baseNote, remote).title).toBe('Remote Edit');
  });

  it('filters notes by tag or title', () => {
    expect(filterNotesByQuery([baseNote], 'pwa')).toHaveLength(1);
    expect(filterNotesByQuery([baseNote], 'missing')).toHaveLength(0);
  });
});
```

```tsx
// src/features/notes/ui/NoteSidebar.test.tsx (Props only — zero providers)
import { render, screen, fireEvent } from '@testing-library/react';
import { describe, expect, it, vi } from 'vitest';
import { NoteSidebar } from './NoteSidebar';

describe('NoteSidebar', () => {
  it('renders offline status and triggers note creation', () => {
    const onCreateNote = vi.fn();
    render(
      <NoteSidebar
        notes={[{ id: '1', title: 'Draft', syncStatus: 'pending' }]}
        activeNoteId="1"
        searchQuery=""
        isOnline={false}
        isSyncing={false}
        onSearchChange={vi.fn()}
        onSelectNote={vi.fn()}
        onCreateNote={onCreateNote}
      />,
    );
    expect(screen.getByRole('status')).toHaveTextContent('Offline');
    fireEvent.click(screen.getByRole('button', { name: '+ New' }));
    expect(onCreateNote).toHaveBeenCalledOnce();
  });
});
```

```ts
// src/features/notes/model/useNotesWorkspaceViewModel.test.ts
import { renderHook, waitFor } from '@testing-library/react';
import { describe, expect, it } from 'vitest';
import { InMemoryNoteStorage } from '../api/noteStorage';
import { FakeNotesSyncApiClient } from '../api/notesSyncApi';
import { useNotesWorkspaceViewModel } from './useNotesWorkspaceViewModel';

describe('useNotesWorkspaceViewModel', () => {
  it('loads notes from storage and flushes pending notes when online', async () => {
    const storage = new InMemoryNoteStorage([
      { id: '1', title: 'Queued', content: 'Body', tags: [], updatedAt: 100, syncStatus: 'pending' },
    ]);
    const syncApi = new FakeNotesSyncApiClient();

    const { result } = renderHook(() => useNotesWorkspaceViewModel({ storage, syncApi, now: () => 500 }));
    await waitFor(() => expect(result.current.notes[0]?.syncStatus).toBe('synced'));
    expect(syncApi.pushedBatches).toHaveLength(1);
  });
});
```

---

## 5. Design Decisions & Trade-Offs

1. **Why `NoteStorage` interface instead of calling `db.notes` directly in hooks/components?**
   Direct Dexie imports couple UI and hooks to browser IndexedDB globals, forcing complex `fake-indexeddb` setup for every unit test. Inverting `NoteStorage` lets `InMemoryNoteStorage` run in ~1ms in Vitest while `DexieNoteStorage` runs in production.
2. **Why Zustand v5 for UI state instead of storing all notes in Zustand?**
   Notes are persisted records (source of truth is `NoteStorage` / IndexedDB). Zustand holds only ephemeral UI state (`activeNoteId`, `searchQuery`, `isSyncing`), avoiding dual-cache drift.
3. **Why Last-Write-Wins (LWW) in `domain/noteRules.ts`?**
   LWW is deterministic and easy to unit-test in pure TS. For collaborative multi-user editing, swap `resolveNoteConflict` with a CRDT (e.g., Yjs) without touching `ui/` or `state/`.

---

## 6. Build, Run & Verification Commands

```bash
npm install
npm run lint          # ESLint 10 flat config + boundary checks
npx depcruise src     # dependency-cruiser 18.9 graph verification
npx tsc --noEmit      # TypeScript 7.0 strict check
npx vitest run        # Per-layer unit & hook tests
npm run build         # Vite 8.4 production bundle
```
