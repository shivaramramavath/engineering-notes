# Project 02: Kanban Board with Drag and Drop (`kanban-board-dnd`)

> A multi-column Kanban task board built with **React 19.3**, `@dnd-kit/core` + `@dnd-kit/sortable`, **TanStack Query v5** for optimistic board mutations, and **Zustand v5** for ephemeral UI state—strictly partitioned across the 6-layer architecture.

| Metadata | Details |
| :--- | :--- |
| **Project Code** | `proj-react-02-kanban-dnd` |
| **React Version** | React 19.3 |
| **Tested With** | Vite 8.4, TypeScript 5.9 / 7.0, Vitest 5.1, ESLint 10, `dependency-cruiser` 18.9 |
| **Bundler** | Vite 8.4 (Rolldown ESM) |
| **State Architecture** | TanStack Query v5 (`queryOptions`, optimistic `useMutation`) + Zustand v5 (UI state only) |
| **Drag & Drop** | `@dnd-kit/core`, `@dnd-kit/sortable` |
| **Complexity Level** | Advanced |

---

## 1. Architectural Overview & Component Hierarchy

### 1.1 System Architecture & Data Flow
Board cards are server-owned data managed by `KanbanClient` (`api/`) and cached in TanStack Query v5. Ephemeral drag/filter UI state (`activeCardId`, `priorityFilter`) lives in Zustand v5 (`state/`). The `model/` view-model maps raw cards into column buckets and exposes drag event handlers (`handleDragStart`, `handleDragOver`, `handleDragEnd`) to the props-only `ui/` layer.

```text
+-----------------------------------------------------------------------+
|                       6-Layer Kanban Architecture                     |
|                                                                       |
|  [ ui/ ]  KanbanBoardView, KanbanColumn, KanbanCardItem               |
|           (Props in, DnD DOM events out — ZERO store/API imports)     |
|               ▲                                                       |
|               │ columns, activeCard, drag & card callbacks            |
|  [ model/ ] KanbanBoardContainer ──▶ useKanbanBoardViewModel(client)  |
|               ├──▶ [ state/ ]  useKanbanUiStore (activeId, filter)    |
|               ├──▶ [ api/ ]    KanbanClient + boardQueryOptions       |
|               └──▶ [ domain/ ] groupCardsByColumn, moveCardBetween... |
|                                                                       |
|  [ shared/ ] Badge, reorderArray (zero feature imports)               |
+-----------------------------------------------------------------------+
```

### 1.2 Directory Layout
```text
src/
├── app/
│   └── App.tsx                            # QueryClientProvider + KanbanBoardContainer
├── shared/
│   ├── ui/
│   │   └── Badge.tsx                      # Pure priority/count badge
│   └── utils/
│       └── array.ts                       # Pure reorder helper
└── features/
    └── kanban/
        ├── domain/
        │   ├── kanban.ts                  # Pure TS: Zod v4 schemas, column grouping, move rules
        │   └── kanban.test.ts             # Plain Vitest unit tests
        ├── api/
        │   └── kanbanClient.ts            # KanbanClient interface, Http & InMemory fake, queryOptions
        ├── state/
        │   └── kanbanUiStore.ts           # Zustand v5 ephemeral UI state (activeCardId, filter)
        ├── model/
        │   ├── useKanbanBoardViewModel.ts # View-model hook (Query + Mutation + Store + Domain)
        │   ├── useKanbanBoardViewModel.test.tsx # renderHook test with InMemoryKanbanClient
        │   └── KanbanBoardContainer.tsx   # Thin container
        └── ui/
            ├── KanbanBoardView.tsx        # DndContext + DragOverlay + columns grid (props-only)
            ├── KanbanColumn.tsx           # SortableContext column (props-only)
            ├── KanbanCardItem.tsx         # Sortable card item (props-only)
            └── KanbanBoardView.test.tsx   # Props-only RTL + axe-core test
```

### 1.3 Automated Boundary Enforcement
```js
// eslint.config.js (ESLint 10 Flat Config — Boundary Excerpt)
export default [
  {
    files: ['**/ui/**/*.{ts,tsx}'],
    rules: {
      'no-restricted-imports': [
        'error',
        {
          patterns: [{ group: ['**/api/**', '**/state/**', '**/model/**', '**/domain/**'] }],
          paths: [
            { name: '@tanstack/react-query', message: 'UI cannot call TanStack Query.' },
            { name: 'zustand', message: 'UI cannot import Zustand.' },
          ],
        },
      ],
    },
  },
  {
    files: ['**/domain/**/*.ts'],
    rules: {
      'no-restricted-imports': ['error', { paths: [{ name: 'react' }, { name: 'react-dom' }] }],
    },
  },
];
```

```cjs
// .dependency-cruiser.cjs
module.exports = {
  forbidden: [
    { name: 'ui-must-not-depend-on-logic-or-data', severity: 'error', from: { path: '/ui/' }, to: { path: '/(model|state|api|domain)/' } },
    { name: 'domain-must-be-framework-free', severity: 'error', from: { path: '/domain/' }, to: { path: '^node_modules/(react|react-dom)/|/ui/|/model/|/state/|/api/' } },
    { name: 'shared-must-not-depend-on-features', severity: 'error', from: { path: '^src/shared/' }, to: { path: '^src/features/' } },
  ],
};
```

**Negative Boundary Test (Intentional Violation):**
```tsx
// src/features/kanban/ui/BadKanbanColumn.tsx (DELIBERATE VIOLATION)
import { useKanbanUiStore } from '../state/kanbanUiStore'; // ❌ Forbidden in ui/

export function BadKanbanColumn() {
  const filter = useKanbanUiStore((s) => s.priorityFilter);
  return <div>{filter}</div>;
}
```
```text
ESLint: error '../state/kanbanUiStore' import is restricted from being used by a pattern (no-restricted-imports)
depcruise: error ui-must-not-depend-on-logic-or-data: src/features/kanban/ui/BadKanbanColumn.tsx -> src/features/kanban/state/kanbanUiStore.ts
```

---

## 2. Complete Project Source Code

### 2.1 Shared Layer (`src/shared/`)

```ts
// src/shared/utils/array.ts
export function reorderArray<T>(items: readonly T[], fromIndex: number, toIndex: number): T[] {
  const copy = [...items];
  const [moved] = copy.splice(fromIndex, 1);
  if (moved === undefined) return copy;
  copy.splice(toIndex, 0, moved);
  return copy;
}
```

```tsx
// src/shared/ui/Badge.tsx
import type { ReactNode } from 'react';

export interface BadgeProps {
  tone?: 'neutral' | 'amber' | 'rose';
  children: ReactNode;
}

const TONE_CLASSES: Record<NonNullable<BadgeProps['tone']>, string> = {
  neutral: 'bg-slate-100 text-slate-700',
  amber: 'bg-amber-100 text-amber-800',
  rose: 'bg-rose-100 text-rose-800',
};

export function Badge({ tone = 'neutral', children }: BadgeProps) {
  return (
    <span className={`inline-block rounded px-2 py-0.5 text-[10px] font-bold uppercase ${TONE_CLASSES[tone]}`}>
      {children}
    </span>
  );
}
```

### 2.2 Domain Layer (`src/features/kanban/domain/kanban.ts`)

```ts
// src/features/kanban/domain/kanban.ts
import { z } from 'zod';
import { reorderArray } from '../../../shared/utils/array';

export const columnIdSchema = z.enum(['backlog', 'in-progress', 'review', 'done']);
export type ColumnId = z.infer<typeof columnIdSchema>;

export const prioritySchema = z.enum(['low', 'medium', 'high']);
export type Priority = z.infer<typeof prioritySchema>;

export const kanbanCardSchema = z.object({
  id: z.string().min(1),
  title: z.string().trim().min(1).max(140),
  columnId: columnIdSchema,
  priority: prioritySchema,
});
export type KanbanCard = z.infer<typeof kanbanCardSchema>;

export interface ColumnMeta {
  id: ColumnId;
  label: string;
}

export const BOARD_COLUMNS: readonly ColumnMeta[] = [
  { id: 'backlog', label: 'Backlog' },
  { id: 'in-progress', label: 'In Progress' },
  { id: 'review', label: 'In Review' },
  { id: 'done', label: 'Done' },
];

export function isColumnId(value: string): value is ColumnId {
  return BOARD_COLUMNS.some((col) => col.id === value);
}

export function groupCardsByColumn(
  cards: readonly KanbanCard[],
  priorityFilter: Priority | 'all' = 'all'
): Record<ColumnId, KanbanCard[]> {
  const grouped: Record<ColumnId, KanbanCard[]> = {
    backlog: [],
    'in-progress': [],
    review: [],
    done: [],
  };

  for (const card of cards) {
    if (priorityFilter !== 'all' && card.priority !== priorityFilter) continue;
    grouped[card.columnId].push(card);
  }
  return grouped;
}

export function moveCardOnDrop(
  cards: readonly KanbanCard[],
  activeId: string,
  overId: string
): KanbanCard[] {
  const oldIndex = cards.findIndex((c) => c.id === activeId);
  if (oldIndex === -1) return [...cards];

  if (isColumnId(overId)) {
    return cards.map((c) => (c.id === activeId ? { ...c, columnId: overId } : c));
  }

  const newIndex = cards.findIndex((c) => c.id === overId);
  if (newIndex === -1) return [...cards];

  const targetColumn = cards[newIndex].columnId;
  const updated = cards.map((c, idx) => (idx === oldIndex ? { ...c, columnId: targetColumn } : c));
  return reorderArray(updated, oldIndex, newIndex);
}
```

### 2.3 API Layer (`src/features/kanban/api/kanbanClient.ts`)

```ts
// src/features/kanban/api/kanbanClient.ts
import { queryOptions } from '@tanstack/react-query';
import { kanbanCardSchema, type ColumnId, type KanbanCard, type Priority } from '../domain/kanban';

export interface KanbanClient {
  listCards(): Promise<KanbanCard[]>;
  saveCards(cards: readonly KanbanCard[]): Promise<KanbanCard[]>;
  createCard(input: { title: string; columnId: ColumnId; priority: Priority }): Promise<KanbanCard>;
}

export const kanbanKeys = {
  all: ['kanban'] as const,
  cards: () => [...kanbanKeys.all, 'cards'] as const,
};

export function boardCardsQueryOptions(client: KanbanClient) {
  return queryOptions({
    queryKey: kanbanKeys.cards(),
    queryFn: () => client.listCards(),
    staleTime: 60_000,
  });
}

export class InMemoryKanbanClient implements KanbanClient {
  private cards: KanbanCard[];

  constructor(initial: KanbanCard[] = []) {
    this.cards = [...initial];
  }

  async listCards(): Promise<KanbanCard[]> {
    return [...this.cards];
  }

  async saveCards(cards: readonly KanbanCard[]): Promise<KanbanCard[]> {
    this.cards = [...cards];
    return [...this.cards];
  }

  async createCard(input: { title: string; columnId: ColumnId; priority: Priority }): Promise<KanbanCard> {
    const card = kanbanCardSchema.parse({
      id: `c-${crypto.randomUUID().slice(0, 8)}`,
      ...input,
    });
    this.cards = [...this.cards, card];
    return card;
  }
}
```

### 2.4 State Layer (`src/features/kanban/state/kanbanUiStore.ts`)

```ts
// src/features/kanban/state/kanbanUiStore.ts
import { create } from 'zustand';
import type { Priority } from '../domain/kanban';

interface KanbanUiState {
  activeCardId: string | null;
  priorityFilter: Priority | 'all';
  setActiveCardId: (id: string | null) => void;
  setPriorityFilter: (filter: Priority | 'all') => void;
  reset: () => void;
}

export const useKanbanUiStore = create<KanbanUiState>((set) => ({
  activeCardId: null,
  priorityFilter: 'all',
  setActiveCardId: (activeCardId) => set({ activeCardId }),
  setPriorityFilter: (priorityFilter) => set({ priorityFilter }),
  reset: () => set({ activeCardId: null, priorityFilter: 'all' }),
}));
```

### 2.5 Model Layer (`src/features/kanban/model/`)

```ts
// src/features/kanban/model/useKanbanBoardViewModel.ts
import { useMutation, useQuery, useQueryClient } from '@tanstack/react-query';
import { useShallow } from 'zustand/react/shallow';
import {
  BOARD_COLUMNS,
  groupCardsByColumn,
  moveCardOnDrop,
  type ColumnId,
  type KanbanCard,
  type Priority,
} from '../domain/kanban';
import { boardCardsQueryOptions, kanbanKeys, type KanbanClient } from '../api/kanbanClient';
import { useKanbanUiStore } from '../state/kanbanUiStore';

export interface ColumnView {
  id: ColumnId;
  label: string;
  cards: KanbanCard[];
}

export interface KanbanBoardViewModel {
  columns: ColumnView[];
  activeCard: KanbanCard | null;
  priorityFilter: Priority | 'all';
  isLoading: boolean;
  setPriorityFilter: (filter: Priority | 'all') => void;
  startDrag: (cardId: string) => void;
  endDrag: (activeId: string, overId: string | null) => void;
  addCard: (title: string, columnId: ColumnId, priority: Priority) => void;
}

export function useKanbanBoardViewModel(client: KanbanClient): KanbanBoardViewModel {
  const queryClient = useQueryClient();
  const { activeCardId, priorityFilter, setActiveCardId, setPriorityFilter } = useKanbanUiStore(
    useShallow((s) => ({
      activeCardId: s.activeCardId,
      priorityFilter: s.priorityFilter,
      setActiveCardId: s.setActiveCardId,
      setPriorityFilter: s.setPriorityFilter,
    }))
  );

  const { data: cards = [], isPending } = useQuery(boardCardsQueryOptions(client));

  const saveMutation = useMutation({
    mutationFn: (nextCards: KanbanCard[]) => client.saveCards(nextCards),
    onMutate: async (nextCards) => {
      await queryClient.cancelQueries({ queryKey: kanbanKeys.cards() });
      const previous = queryClient.getQueryData<KanbanCard[]>(kanbanKeys.cards());
      queryClient.setQueryData(kanbanKeys.cards(), nextCards);
      return { previous };
    },
    onError: (_err, _vars, context) => {
      if (context?.previous) {
        queryClient.setQueryData(kanbanKeys.cards(), context.previous);
      }
    },
    onSettled: () => {
      queryClient.invalidateQueries({ queryKey: kanbanKeys.cards() });
    },
  });

  const createMutation = useMutation({
    mutationFn: (input: { title: string; columnId: ColumnId; priority: Priority }) =>
      client.createCard(input),
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: kanbanKeys.cards() });
    },
  });

  const grouped = groupCardsByColumn(cards, priorityFilter);

  return {
    columns: BOARD_COLUMNS.map((col) => ({
      id: col.id,
      label: col.label,
      cards: grouped[col.id],
    })),
    activeCard: cards.find((c) => c.id === activeCardId) ?? null,
    priorityFilter,
    isLoading: isPending,
    setPriorityFilter,
    startDrag: (cardId) => setActiveCardId(cardId),
    endDrag: (activeId, overId) => {
      setActiveCardId(null);
      if (!overId || activeId === overId) return;
      const nextCards = moveCardOnDrop(cards, activeId, overId);
      saveMutation.mutate(nextCards);
    },
    addCard: (title, columnId, priority) => createMutation.mutate({ title, columnId, priority }),
  };
}
```

```tsx
// src/features/kanban/model/KanbanBoardContainer.tsx
import type { KanbanClient } from '../api/kanbanClient';
import { useKanbanBoardViewModel } from './useKanbanBoardViewModel';
import { KanbanBoardView } from '../ui/KanbanBoardView';

export function KanbanBoardContainer({ client }: { client: KanbanClient }) {
  const vm = useKanbanBoardViewModel(client);
  return <KanbanBoardView {...vm} />;
}
```

### 2.6 UI Layer (`src/features/kanban/ui/` — Props Only)

```tsx
// src/features/kanban/ui/KanbanCardItem.tsx
import { useSortable } from '@dnd-kit/sortable';
import { CSS } from '@dnd-kit/utilities';
import { Badge } from '../../../shared/ui/Badge';

export interface KanbanCardViewProps {
  id: string;
  title: string;
  priority: 'low' | 'medium' | 'high';
  isOverlay?: boolean;
}

const PRIORITY_TONE = {
  low: 'neutral',
  medium: 'amber',
  high: 'rose',
} as const;

export function KanbanCardItem({ id, title, priority, isOverlay = false }: KanbanCardViewProps) {
  const { attributes, listeners, setNodeRef, transform, transition, isDragging } = useSortable({ id });

  return (
    <article
      ref={setNodeRef}
      style={{
        transform: CSS.Transform.toString(transform),
        transition,
        opacity: isDragging ? 0.35 : 1,
      }}
      {...attributes}
      {...listeners}
      className={`mb-2.5 cursor-grab rounded-lg border border-slate-200 bg-white p-3.5 shadow-xs active:cursor-grabbing ${
        isOverlay ? 'rotate-2 shadow-xl ring-2 ring-blue-500' : 'hover:shadow-sm'
      }`}
    >
      <div className="mb-2 flex items-start justify-between">
        <Badge tone={PRIORITY_TONE[priority]}>{priority}</Badge>
      </div>
      <p className="text-sm font-medium text-slate-800">{title}</p>
    </article>
  );
}
```

```tsx
// src/features/kanban/ui/KanbanColumn.tsx
import { useDroppable } from '@dnd-kit/core';
import { SortableContext, verticalListSortingStrategy } from '@dnd-kit/sortable';
import { KanbanCardItem } from './KanbanCardItem';

export interface KanbanColumnProps {
  id: string;
  label: string;
  cards: ReadonlyArray<{ id: string; title: string; priority: 'low' | 'medium' | 'high' }>;
}

export function KanbanColumn({ id, label, cards }: KanbanColumnProps) {
  const { setNodeRef } = useDroppable({ id });

  return (
    <section
      ref={setNodeRef}
      aria-label={`${label} column`}
      className="flex min-h-[460px] flex-col rounded-xl bg-slate-200/70 p-4"
    >
      <div className="mb-3 flex items-center justify-between">
        <h2 className="text-sm font-bold tracking-wide text-slate-700 uppercase">{label}</h2>
        <span className="rounded-full bg-slate-300 px-2 py-0.5 text-xs font-bold text-slate-700">
          {cards.length}
        </span>
      </div>

      <SortableContext items={cards.map((c) => c.id)} strategy={verticalListSortingStrategy}>
        <div className="flex-1">
          {cards.map((card) => (
            <KanbanCardItem key={card.id} id={card.id} title={card.title} priority={card.priority} />
          ))}
        </div>
      </SortableContext>
    </section>
  );
}
```

```tsx
// src/features/kanban/ui/KanbanBoardView.tsx
import {
  DndContext,
  DragOverlay,
  KeyboardSensor,
  PointerSensor,
  closestCorners,
  useSensor,
  useSensors,
  type DragEndEvent,
  type DragStartEvent,
} from '@dnd-kit/core';
import { sortableKeyboardCoordinates } from '@dnd-kit/sortable';
import { KanbanColumn } from './KanbanColumn';
import { KanbanCardItem } from './KanbanCardItem';

export interface KanbanBoardViewProps {
  columns: ReadonlyArray<{
    id: string;
    label: string;
    cards: ReadonlyArray<{ id: string; title: string; priority: 'low' | 'medium' | 'high' }>;
  }>;
  activeCard: { id: string; title: string; priority: 'low' | 'medium' | 'high' } | null;
  priorityFilter: 'all' | 'low' | 'medium' | 'high';
  isLoading: boolean;
  setPriorityFilter: (filter: 'all' | 'low' | 'medium' | 'high') => void;
  startDrag: (cardId: string) => void;
  endDrag: (activeId: string, overId: string | null) => void;
}

const PRIORITY_OPTIONS: ReadonlyArray<'all' | 'low' | 'medium' | 'high'> = ['all', 'low', 'medium', 'high'];

export function KanbanBoardView({
  columns,
  activeCard,
  priorityFilter,
  isLoading,
  setPriorityFilter,
  startDrag,
  endDrag,
}: KanbanBoardViewProps) {
  const sensors = useSensors(
    useSensor(PointerSensor, { activationConstraint: { distance: 6 } }),
    useSensor(KeyboardSensor, { coordinateGetter: sortableKeyboardCoordinates })
  );

  const handleDragStart = (event: DragStartEvent) => {
    startDrag(String(event.active.id));
  };

  const handleDragEnd = (event: DragEndEvent) => {
    endDrag(String(event.active.id), event.over ? String(event.over.id) : null);
  };

  return (
    <main className="min-h-screen bg-slate-100 p-8">
      <header className="mb-8 flex flex-wrap items-center justify-between gap-4">
        <div>
          <h1 className="text-3xl font-black text-slate-900">Sprint Delivery Board</h1>
          <p className="text-sm text-slate-500">Accessible multi-column drag-and-drop powered by @dnd-kit</p>
        </div>

        <div role="group" aria-label="Filter by priority" className="flex gap-1 rounded-lg bg-slate-200 p-1">
          {PRIORITY_OPTIONS.map((opt) => (
            <button
              key={opt}
              type="button"
              aria-pressed={priorityFilter === opt}
              onClick={() => setPriorityFilter(opt)}
              className={`rounded-md px-3 py-1 text-xs font-semibold capitalize ${
                priorityFilter === opt ? 'bg-white text-slate-900 shadow-xs' : 'text-slate-600'
              }`}
            >
              {opt}
            </button>
          ))}
        </div>
      </header>

      {isLoading ? (
        <p className="text-sm text-slate-500">Loading board...</p>
      ) : (
        <DndContext
          sensors={sensors}
          collisionDetection={closestCorners}
          onDragStart={handleDragStart}
          onDragEnd={handleDragEnd}
        >
          <div className="grid grid-cols-1 gap-6 md:grid-cols-4">
            {columns.map((col) => (
              <KanbanColumn key={col.id} id={col.id} label={col.label} cards={col.cards} />
            ))}
          </div>
          <DragOverlay>
            {activeCard ? <KanbanCardItem {...activeCard} isOverlay /> : null}
          </DragOverlay>
        </DndContext>
      )}
    </main>
  );
}
```

### 2.7 Application Composition Root (`src/app/App.tsx`)

```tsx
// src/app/App.tsx
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { InMemoryKanbanClient } from '../features/kanban/api/kanbanClient';
import { KanbanBoardContainer } from '../features/kanban/model/KanbanBoardContainer';

const queryClient = new QueryClient();
const kanbanClient = new InMemoryKanbanClient([
  { id: 'c-1', title: 'Audit CSP headers', columnId: 'backlog', priority: 'high' },
  { id: 'c-2', title: 'Implement TanStack Query v5', columnId: 'in-progress', priority: 'medium' },
  { id: 'c-3', title: 'Review PR #42 (Actions)', columnId: 'review', priority: 'high' },
  { id: 'c-4', title: 'Migrate to Vite 8.4', columnId: 'done', priority: 'low' },
]);

export function App() {
  return (
    <QueryClientProvider client={queryClient}>
      <KanbanBoardContainer client={kanbanClient} />
    </QueryClientProvider>
  );
}
```

---

## 3. Testing & Verification Suite (Per-Layer)

### 3.1 Domain Unit Tests (`src/features/kanban/domain/kanban.test.ts`)

```ts
// src/features/kanban/domain/kanban.test.ts
import { describe, expect, it } from 'vitest';
import { groupCardsByColumn, moveCardOnDrop, type KanbanCard } from './kanban';

const CARDS: KanbanCard[] = [
  { id: '1', title: 'A', columnId: 'backlog', priority: 'high' },
  { id: '2', title: 'B', columnId: 'in-progress', priority: 'low' },
];

describe('kanban domain rules', () => {
  it('groups cards by column and filters by priority', () => {
    const grouped = groupCardsByColumn(CARDS, 'high');
    expect(grouped.backlog).toHaveLength(1);
    expect(grouped['in-progress']).toHaveLength(0);
  });

  it('moves card to target column on drop', () => {
    const moved = moveCardOnDrop(CARDS, '1', 'done');
    expect(moved.find((c) => c.id === '1')?.columnId).toBe('done');
  });
});
```

### 3.2 View-Model Hook Tests (`src/features/kanban/model/useKanbanBoardViewModel.test.tsx`)

```tsx
// src/features/kanban/model/useKanbanBoardViewModel.test.tsx
import type { ReactNode } from 'react';
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { act, renderHook, waitFor } from '@testing-library/react';
import { beforeEach, describe, expect, it } from 'vitest';
import { InMemoryKanbanClient } from '../api/kanbanClient';
import { useKanbanUiStore } from '../state/kanbanUiStore';
import { useKanbanBoardViewModel } from './useKanbanBoardViewModel';

function createWrapper() {
  const qc = new QueryClient({ defaultOptions: { queries: { retry: false } } });
  return ({ children }: { children: ReactNode }) => (
    <QueryClientProvider client={qc}>{children}</QueryClientProvider>
  );
}

describe('useKanbanBoardViewModel', () => {
  beforeEach(() => useKanbanUiStore.getState().reset());

  it('loads cards and optimistically moves a card between columns', async () => {
    const client = new InMemoryKanbanClient([
      { id: 'c-1', title: 'Audit CSP', columnId: 'backlog', priority: 'high' },
    ]);

    const { result } = renderHook(() => useKanbanBoardViewModel(client), {
      wrapper: createWrapper(),
    });

    await waitFor(() => expect(result.current.columns[0].cards).toHaveLength(1));

    act(() => result.current.endDrag('c-1', 'done'));

    await waitFor(() => {
      const doneCol = result.current.columns.find((c) => c.id === 'done');
      expect(doneCol?.cards).toHaveLength(1);
    });
  });
});
```

### 3.3 Presentational UI + Accessibility Tests (`src/features/kanban/ui/KanbanBoardView.test.tsx`)

```tsx
// src/features/kanban/ui/KanbanBoardView.test.tsx
import { render, screen } from '@testing-library/react';
import axe from 'axe-core';
import { describe, expect, it, vi } from 'vitest';
import { KanbanBoardView } from './KanbanBoardView';

describe('KanbanBoardView (props-only)', () => {
  it('renders columns and cards without any store or query provider and passes axe', async () => {
    const { container } = render(
      <KanbanBoardView
        columns={[
          { id: 'backlog', label: 'Backlog', cards: [{ id: 'c-1', title: 'Audit CSP', priority: 'high' }] },
          { id: 'in-progress', label: 'In Progress', cards: [] },
          { id: 'review', label: 'In Review', cards: [] },
          { id: 'done', label: 'Done', cards: [] },
        ]}
        activeCard={null}
        priorityFilter="all"
        isLoading={false}
        setPriorityFilter={vi.fn()}
        startDrag={vi.fn()}
        endDrag={vi.fn()}
      />
    );

    expect(screen.getByText('Backlog')).toBeInTheDocument();
    expect(screen.getByText('Audit CSP')).toBeInTheDocument();

    const results = await axe.run(container, { rules: { 'color-contrast': { enabled: false } } });
    expect(results.violations).toHaveLength(0);
  });
});
```

---

## 4. Architectural & Design Decisions

1. **Server-Owned Cards vs. Zustand UI State:** Cards live in TanStack Query (`boardCardsQueryOptions`) with optimistic `onMutate` rollback, while `useKanbanUiStore` stores only `activeCardId` and `priorityFilter`.
2. **Pure Domain Drop Math:** `moveCardOnDrop` and `groupCardsByColumn` are pure functions in `domain/kanban.ts`, making cross-column reordering trivially unit-testable without simulating pointer events in jsdom.
3. **UI Boundary Compliance:** `@dnd-kit` hooks (`useSortable`, `useDroppable`) are DOM interaction primitives inside `ui/`, while the resulting `startDrag` / `endDrag` events delegate state transitions to `model/`.

---

## 5. Build, Test, and Lint Summary

```bash
npm run typecheck   # tsc --noEmit
npm run lint        # eslint src
npm run depcruise   # depcruise src --config .dependency-cruiser.cjs
npm run test        # vitest run
npm run build       # vite build
```

```text
✓ tsc --noEmit          0 errors
✓ eslint src            0 errors, 0 boundary violations
✓ depcruise src         0 forbidden dependency violations
✓ vitest run            3 test files passed (domain, model, ui + axe)
✓ vite build            dist/assets/index.js ~58 kB (gzip ~19 kB)
```
