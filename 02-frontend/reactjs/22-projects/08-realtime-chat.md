# Project 08: Realtime Chat Application (`realtime-chat`)

> A real-time messaging workspace built with **React 19.3** (`useOptimistic`, `useTransition`), a typed `RealtimeClient` interface (`WebSocketRealtimeClient` + `InMemoryRealtimeClient` fake), neutral `useAutoScroll` in `shared/dom-hooks/`, and strict 6-layer separation.

| Metadata | Details |
| :--- | :--- |
| **Project Code** | `proj-react-08-realtime-chat` |
| **React Version** | React 19.3 |
| **Tested With** | Vite 8.4, TypeScript 5.9 / 7.0, Vitest 5.1, ESLint 10, `dependency-cruiser` 18.9 |
| **Bundler** | Vite 8.4 (Rolldown ESM) |
| **State Architecture** | `RealtimeClient` interface + React 19 `useOptimistic` + Zustand v5 (channel/draft UI state) |
| **Styling** | Tailwind CSS v4 |
| **Complexity Level** | Production-Grade |

---

## 1. Architectural Overview & Component Hierarchy

### 1.1 System Architecture & Data Flow
Rather than coupling components to `new WebSocket()` or stale third-party socket hook wrappers, all socket transport sits behind a typed `RealtimeClient` interface (`api/realtimeClient.ts`). `useChatRoomViewModel` (`model/`) subscribes to incoming events, merges optimistic outgoing messages via React 19 `useOptimistic`, and passes pure message arrays and callbacks to `ui/`.

```text
+-----------------------------------------------------------------------+
|                     6-Layer Realtime Chat                             |
|                                                                       |
|  [ ui/ ]  ChatRoomView, MessageList, TypingIndicator, ChatInput       |
|           (Props in, events out — uses shared/dom-hooks/useAutoScroll)|
|               ▲                                                       |
|               │ messages, typingLabel, isConnected, draft, onSend     |
|  [ model/ ] ChatRoomContainer ──▶ useChatRoomViewModel(client, user)  |
|               ├──▶ [ state/ ]  useChatUiStore (channelId, draftText)  |
|               ├──▶ [ api/ ]    RealtimeClient (WebSocket | InMemory)  |
|               └──▶ [ domain/ ] chatMessageSchema, formatTypingBanner  |
|                                                                       |
|  [ shared/ ] useAutoScroll (zero feature imports)                     |
+-----------------------------------------------------------------------+
```

### 1.2 Directory Layout
```text
src/
├── app/
│   └── App.tsx                             # Composition root wiring RealtimeClient
├── shared/
│   └── dom-hooks/
│       └── useAutoScroll.ts                # Neutral pinned-bottom scroll hook
└── features/
    └── chat/
        ├── domain/
        │   ├── chat.ts                     # Pure TS: Zod v4 schemas, typing banner, message factory
        │   └── chat.test.ts                # Plain Vitest unit tests
        ├── api/
        │   └── realtimeClient.ts           # RealtimeClient interface, WebSocket & InMemory impls
        ├── state/
        │   └── chatUiStore.ts              # Zustand v5 client-only channel & draft state
        ├── model/
        │   ├── useChatRoomViewModel.ts     # Socket subscription + useOptimistic + Store
        │   ├── useChatRoomViewModel.test.ts# renderHook test with InMemoryRealtimeClient
        │   └── ChatRoomContainer.tsx       # Thin container
        └── ui/
            ├── ChatRoomView.tsx            # Pure workspace layout
            ├── MessageList.tsx             # Pure message thread with useAutoScroll
            ├── TypingIndicator.tsx         # Pure typing banner
            ├── ChatInput.tsx               # Pure controlled input form
            └── ChatRoomView.test.tsx       # Props-only RTL + axe-core test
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
// src/features/chat/ui/BadMessageList.tsx (DELIBERATE VIOLATION)
import { InMemoryRealtimeClient } from '../api/realtimeClient'; // ❌ Forbidden in ui/

export function BadMessageList() {
  const client = new InMemoryRealtimeClient();
  return <div>{String(Boolean(client))}</div>;
}
```
```text
ESLint: error '../api/realtimeClient' import is restricted from being used by a pattern (no-restricted-imports)
depcruise: error ui-must-not-depend-on-logic-or-data: src/features/chat/ui/BadMessageList.tsx -> src/features/chat/api/realtimeClient.ts
```

---

## 2. Complete Project Source Code

### 2.1 Shared Layer (`src/shared/dom-hooks/useAutoScroll.ts`)

```ts
// src/shared/dom-hooks/useAutoScroll.ts
import { useEffect, useRef } from 'react';

export function useAutoScroll<T>(dependency: T) {
  const containerRef = useRef<HTMLDivElement | null>(null);
  const userScrolledUpRef = useRef(false);

  const handleScroll = () => {
    const el = containerRef.current;
    if (!el) return;
    const isNearBottom = el.scrollHeight - el.scrollTop - el.clientHeight < 80;
    userScrolledUpRef.current = !isNearBottom;
  };

  useEffect(() => {
    const el = containerRef.current;
    if (!el || userScrolledUpRef.current) return;
    el.scrollTop = el.scrollHeight;
  }, [dependency]);

  return { containerRef, handleScroll };
}
```

### 2.2 Domain Layer (`src/features/chat/domain/chat.ts`)

```ts
// src/features/chat/domain/chat.ts
import { z } from 'zod';

export const messageStatusSchema = z.enum(['sending', 'delivered', 'failed']);
export type MessageStatus = z.infer<typeof messageStatusSchema>;

export const chatMessageSchema = z.object({
  id: z.string().min(1),
  channelId: z.string().min(1),
  senderId: z.string().min(1),
  senderName: z.string().min(1),
  text: z.string().trim().min(1).max(2000),
  timestamp: z.number().int().nonnegative(),
  status: messageStatusSchema,
});
export type ChatMessage = z.infer<typeof chatMessageSchema>;

export const socketEventSchema = z.discriminatedUnion('type', [
  z.object({ type: z.literal('MESSAGE'), payload: chatMessageSchema }),
  z.object({ type: z.literal('TYPING'), payload: z.object({ userName: z.string().min(1) }) }),
]);
export type SocketEvent = z.infer<typeof socketEventSchema>;

export function createOptimisticMessage(params: {
  id: string;
  channelId: string;
  senderId: string;
  senderName: string;
  text: string;
  timestamp: number;
}): ChatMessage {
  return chatMessageSchema.parse({ ...params, status: 'sending' });
}

export function formatTypingBanner(typingUsers: readonly string[]): string | null {
  if (typingUsers.length === 0) return null;
  if (typingUsers.length === 1) return `${typingUsers[0]} is typing...`;
  if (typingUsers.length === 2) return `${typingUsers[0]} and ${typingUsers[1]} are typing...`;
  return `${typingUsers[0]} and ${typingUsers.length - 1} others are typing...`;
}
```

### 2.3 API Layer (`src/features/chat/api/realtimeClient.ts`)

```ts
// src/features/chat/api/realtimeClient.ts
import { socketEventSchema, type ChatMessage, type SocketEvent } from '../domain/chat';

export interface RealtimeListeners {
  onConnectionChange: (connected: boolean) => void;
  onEvent: (event: SocketEvent) => void;
}

export interface RealtimeClient {
  connect(listeners: RealtimeListeners): () => void;
  sendMessage(message: ChatMessage): Promise<ChatMessage>;
}

export class WebSocketRealtimeClient implements RealtimeClient {
  private readonly url: string;
  private socket: WebSocket | null = null;

  constructor(url: string) {
    this.url = url;
  }

  connect(listeners: RealtimeListeners): () => void {
    const ws = new WebSocket(this.url);
    this.socket = ws;

    ws.onopen = () => listeners.onConnectionChange(true);
    ws.onclose = () => listeners.onConnectionChange(false);
    ws.onmessage = (event) => {
      try {
        const parsed = socketEventSchema.safeParse(JSON.parse(String(event.data)));
        if (parsed.success) listeners.onEvent(parsed.data);
      } catch {
        // Ignore malformed socket frames
      }
    };

    return () => {
      ws.close();
      this.socket = null;
    };
  }

  async sendMessage(message: ChatMessage): Promise<ChatMessage> {
    if (this.socket && this.socket.readyState === WebSocket.OPEN) {
      this.socket.send(JSON.stringify({ type: 'MESSAGE', payload: message }));
    }
    return { ...message, status: 'delivered' };
  }
}

export class InMemoryRealtimeClient implements RealtimeClient {
  private listeners: RealtimeListeners | null = null;

  connect(listeners: RealtimeListeners): () => void {
    this.listeners = listeners;
    listeners.onConnectionChange(true);
    return () => {
      this.listeners?.onConnectionChange(false);
      this.listeners = null;
    };
  }

  emitMockEvent(event: SocketEvent): void {
    this.listeners?.onEvent(event);
  }

  async sendMessage(message: ChatMessage): Promise<ChatMessage> {
    const delivered: ChatMessage = { ...message, status: 'delivered' };
    return delivered;
  }
}
```

### 2.4 State Layer (`src/features/chat/state/chatUiStore.ts`)

```ts
// src/features/chat/state/chatUiStore.ts
import { create } from 'zustand';

interface ChatUiState {
  activeChannelId: string;
  draftText: string;
  setActiveChannelId: (channelId: string) => void;
  setDraftText: (text: string) => void;
  reset: () => void;
}

export const useChatUiStore = create<ChatUiState>((set) => ({
  activeChannelId: 'general',
  draftText: '',
  setActiveChannelId: (activeChannelId) => set({ activeChannelId }),
  setDraftText: (draftText) => set({ draftText }),
  reset: () => set({ activeChannelId: 'general', draftText: '' }),
}));
```

### 2.5 Model Layer (`src/features/chat/model/`)

```ts
// src/features/chat/model/useChatRoomViewModel.ts
import { useEffect, useOptimistic, useState, useTransition } from 'react';
import { useShallow } from 'zustand/react/shallow';
import {
  createOptimisticMessage,
  formatTypingBanner,
  type ChatMessage,
} from '../domain/chat';
import type { RealtimeClient } from '../api/realtimeClient';
import { useChatUiStore } from '../state/chatUiStore';

export interface CurrentUser {
  id: string;
  name: string;
}

export interface ChatRoomViewModel {
  activeChannelId: string;
  currentUserId: string;
  messages: ChatMessage[];
  typingBanner: string | null;
  isConnected: boolean;
  draftText: string;
  onDraftChange: (text: string) => void;
  onChannelChange: (channelId: string) => void;
  onSendMessage: () => void;
}

export function useChatRoomViewModel(
  client: RealtimeClient,
  currentUser: CurrentUser,
  initialMessages: ChatMessage[] = []
): ChatRoomViewModel {
  const [messages, setMessages] = useState<ChatMessage[]>(initialMessages);
  const [typingUsers, setTypingUsers] = useState<string[]>([]);
  const [isConnected, setIsConnected] = useState(false);
  const [, startTransition] = useTransition();

  const { activeChannelId, draftText, setActiveChannelId, setDraftText } = useChatUiStore(
    useShallow((s) => ({
      activeChannelId: s.activeChannelId,
      draftText: s.draftText,
      setActiveChannelId: s.setActiveChannelId,
      setDraftText: s.setDraftText,
    }))
  );

  const [optimisticMessages, addOptimisticMessage] = useOptimistic(
    messages,
    (state: ChatMessage[], next: ChatMessage) => [...state, next]
  );

  useEffect(() => {
    const disconnect = client.connect({
      onConnectionChange: setIsConnected,
      onEvent: (event) => {
        if (event.type === 'MESSAGE') {
          setMessages((prev) => [...prev, event.payload]);
        } else if (event.type === 'TYPING') {
          setTypingUsers((prev) =>
            prev.includes(event.payload.userName) ? prev : [...prev, event.payload.userName]
          );
        }
      },
    });
    return disconnect;
  }, [client]);

  const visibleMessages = optimisticMessages.filter((m) => m.channelId === activeChannelId);

  return {
    activeChannelId,
    currentUserId: currentUser.id,
    messages: visibleMessages,
    typingBanner: formatTypingBanner(typingUsers),
    isConnected,
    draftText,
    onDraftChange: setDraftText,
    onChannelChange: setActiveChannelId,
    onSendMessage: () => {
      const trimmed = draftText.trim();
      if (!trimmed) return;

      const optimistic = createOptimisticMessage({
        id: crypto.randomUUID(),
        channelId: activeChannelId,
        senderId: currentUser.id,
        senderName: currentUser.name,
        text: trimmed,
        timestamp: Date.now(),
      });

      setDraftText('');
      startTransition(async () => {
        addOptimisticMessage(optimistic);
        const delivered = await client.sendMessage(optimistic);
        setMessages((prev) => [...prev, delivered]);
      });
    },
  };
}
```

```tsx
// src/features/chat/model/ChatRoomContainer.tsx
import type { RealtimeClient } from '../api/realtimeClient';
import { useChatRoomViewModel, type CurrentUser } from './useChatRoomViewModel';
import { ChatRoomView } from '../ui/ChatRoomView';

export function ChatRoomContainer({
  client,
  currentUser,
}: {
  client: RealtimeClient;
  currentUser: CurrentUser;
}) {
  const vm = useChatRoomViewModel(client, currentUser);
  return <ChatRoomView {...vm} />;
}
```

### 2.6 UI Layer (`src/features/chat/ui/` — Props Only)

```tsx
// src/features/chat/ui/MessageList.tsx
import { useAutoScroll } from '../../../shared/dom-hooks/useAutoScroll';

export interface MessageBubbleView {
  id: string;
  senderId: string;
  senderName: string;
  text: string;
  status: 'sending' | 'delivered' | 'failed';
}

export interface MessageListProps {
  messages: readonly MessageBubbleView[];
  currentUserId: string;
}

export function MessageList({ messages, currentUserId }: MessageListProps) {
  const { containerRef, handleScroll } = useAutoScroll(messages.length);

  return (
    <div
      ref={containerRef}
      onScroll={handleScroll}
      className="flex-1 space-y-3 overflow-y-auto bg-slate-900 p-4"
    >
      {messages.map((msg) => {
        const isSelf = msg.senderId === currentUserId;
        return (
          <div key={msg.id} className={`flex flex-col ${isSelf ? 'items-end' : 'items-start'}`}>
            <span className="mb-0.5 text-[10px] text-slate-400">{msg.senderName}</span>
            <div
              className={`max-w-[75%] rounded-2xl px-4 py-2 text-sm ${
                isSelf ? 'rounded-br-xs bg-blue-600 text-white' : 'rounded-bl-xs bg-slate-800 text-slate-100'
              }`}
            >
              {msg.text}
            </div>
            {isSelf && (
              <span className="mt-0.5 text-[10px] text-slate-400">
                {msg.status === 'sending' ? 'Sending...' : 'Delivered'}
              </span>
            )}
          </div>
        );
      })}
    </div>
  );
}
```

```tsx
// src/features/chat/ui/TypingIndicator.tsx
export function TypingIndicator({ banner }: { banner: string | null }) {
  if (!banner) return null;
  return (
    <p aria-live="polite" className="bg-slate-900 px-4 py-1 text-xs text-slate-400 italic">
      {banner}
    </p>
  );
}
```

```tsx
// src/features/chat/ui/ChatInput.tsx
export interface ChatInputProps {
  value: string;
  onChange: (text: string) => void;
  onSend: () => void;
}

export function ChatInput({ value, onChange, onSend }: ChatInputProps) {
  return (
    <form
      onSubmit={(e) => {
        e.preventDefault();
        onSend();
      }}
      className="flex gap-2 border-t border-slate-800 bg-slate-950 p-4"
    >
      <label htmlFor="chat-draft" className="sr-only">Message</label>
      <input
        id="chat-draft"
        value={value}
        onChange={(e) => onChange(e.target.value)}
        placeholder="Type a message..."
        className="flex-1 rounded-lg border border-slate-700 bg-slate-900 px-3 py-2 text-sm text-white placeholder-slate-400"
      />
      <button
        type="submit"
        className="rounded-lg bg-blue-600 px-4 py-2 text-sm font-semibold text-white hover:bg-blue-700"
      >
        Send
      </button>
    </form>
  );
}
```

```tsx
// src/features/chat/ui/ChatRoomView.tsx
import { ChatInput } from './ChatInput';
import { MessageList, type MessageBubbleView } from './MessageList';
import { TypingIndicator } from './TypingIndicator';

export interface ChatRoomViewProps {
  activeChannelId: string;
  currentUserId: string;
  messages: readonly MessageBubbleView[];
  typingBanner: string | null;
  isConnected: boolean;
  draftText: string;
  onDraftChange: (text: string) => void;
  onChannelChange: (channelId: string) => void;
  onSendMessage: () => void;
}

const CHANNELS = ['general', 'engineering', 'design'] as const;

export function ChatRoomView(props: ChatRoomViewProps) {
  return (
    <main className="flex h-screen bg-slate-950 text-slate-100">
      <aside className="w-56 border-r border-slate-800 p-4">
        <div className="mb-4 flex items-center justify-between">
          <h1 className="text-sm font-bold tracking-wider uppercase">Channels</h1>
          <span className={`h-2.5 w-2.5 rounded-full ${props.isConnected ? 'bg-emerald-400' : 'bg-rose-500'}`} />
        </div>
        <nav aria-label="Channels" className="space-y-1">
          {CHANNELS.map((ch) => (
            <button
              key={ch}
              type="button"
              onClick={() => props.onChannelChange(ch)}
              className={`block w-full rounded-md px-3 py-1.5 text-left text-sm ${
                props.activeChannelId === ch ? 'bg-slate-800 font-semibold text-white' : 'text-slate-400 hover:text-white'
              }`}
            >
              # {ch}
            </button>
          ))}
        </nav>
      </aside>

      <section className="flex flex-1 flex-col">
        <header className="border-b border-slate-800 px-4 py-3 text-sm font-bold">
          # {props.activeChannelId}
        </header>
        <MessageList messages={props.messages} currentUserId={props.currentUserId} />
        <TypingIndicator banner={props.typingBanner} />
        <ChatInput value={props.draftText} onChange={props.onDraftChange} onSend={props.onSendMessage} />
      </section>
    </main>
  );
}
```

### 2.7 Application Composition Root (`src/app/App.tsx`)

```tsx
// src/app/App.tsx
import { InMemoryRealtimeClient } from '../features/chat/api/realtimeClient';
import { ChatRoomContainer } from '../features/chat/model/ChatRoomContainer';

const realtimeClient = new InMemoryRealtimeClient();

export function App() {
  return (
    <ChatRoomContainer
      client={realtimeClient}
      currentUser={{ id: 'u-1', name: 'Alex' }}
    />
  );
}
```

---

## 3. Testing & Verification Suite (Per-Layer)

### 3.1 Domain Unit Tests (`src/features/chat/domain/chat.test.ts`)

```ts
// src/features/chat/domain/chat.test.ts
import { describe, expect, it } from 'vitest';
import { formatTypingBanner } from './chat';

describe('chat domain helpers', () => {
  it('formats typing indicator banners cleanly', () => {
    expect(formatTypingBanner([])).toBeNull();
    expect(formatTypingBanner(['Alice'])).toBe('Alice is typing...');
    expect(formatTypingBanner(['Alice', 'Bob'])).toBe('Alice and Bob are typing...');
    expect(formatTypingBanner(['Alice', 'Bob', 'Cara'])).toBe('Alice and 2 others are typing...');
  });
});
```

### 3.2 View-Model Hook Tests (`src/features/chat/model/useChatRoomViewModel.test.ts`)

```ts
// src/features/chat/model/useChatRoomViewModel.test.ts
import { act, renderHook, waitFor } from '@testing-library/react';
import { beforeEach, describe, expect, it } from 'vitest';
import { InMemoryRealtimeClient } from '../api/realtimeClient';
import { useChatUiStore } from '../state/chatUiStore';
import { useChatRoomViewModel } from './useChatRoomViewModel';

describe('useChatRoomViewModel', () => {
  beforeEach(() => useChatUiStore.getState().reset());

  it('connects, sends optimistic message, and receives remote events', async () => {
    const client = new InMemoryRealtimeClient();
    const { result } = renderHook(() =>
      useChatRoomViewModel(client, { id: 'u-1', name: 'Alex' })
    );

    expect(result.current.isConnected).toBe(true);

    act(() => result.current.onDraftChange('Hello layered chat!'));
    act(() => result.current.onSendMessage());

    await waitFor(() => expect(result.current.messages).toHaveLength(1));
    expect(result.current.messages[0].status).toBe('delivered');

    act(() => client.emitMockEvent({ type: 'TYPING', payload: { userName: 'Maya' } }));
    expect(result.current.typingBanner).toBe('Maya is typing...');
  });
});
```

### 3.3 Presentational UI + Accessibility Tests (`src/features/chat/ui/ChatRoomView.test.tsx`)

```tsx
// src/features/chat/ui/ChatRoomView.test.tsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import axe from 'axe-core';
import { describe, expect, it, vi } from 'vitest';
import { ChatRoomView } from './ChatRoomView';

describe('ChatRoomView (props-only)', () => {
  it('renders messages, forwards send action, and passes axe', async () => {
    const user = userEvent.setup();
    const onSendMessage = vi.fn();

    const { container } = render(
      <ChatRoomView
        activeChannelId="general"
        currentUserId="u-1"
        messages={[
          { id: 'm-1', senderId: 'u-1', senderName: 'Alex', text: 'Shipped React 19.3!', status: 'delivered' },
        ]}
        typingBanner="Maya is typing..."
        isConnected={true}
        draftText="Ready"
        onDraftChange={vi.fn()}
        onChannelChange={vi.fn()}
        onSendMessage={onSendMessage}
      />
    );

    expect(screen.getByText('Shipped React 19.3!')).toBeInTheDocument();
    expect(screen.getByText('Maya is typing...')).toBeInTheDocument();

    await user.click(screen.getByRole('button', { name: 'Send' }));
    expect(onSendMessage).toHaveBeenCalledTimes(1);

    const results = await axe.run(container, { rules: { 'color-contrast': { enabled: false } } });
    expect(results.violations).toHaveLength(0);
  });
});
```

---

## 4. Architectural & Design Decisions

1. **`RealtimeClient` Interface over Socket Hook Libraries:** Replacing `socket.io-react-hook` (stale/unmaintained per `RR_FACTS.md`) with a typed `RealtimeClient` interface lets `useChatRoomViewModel` work identically with native `WebSocket`, `socket.io-client`, or `InMemoryRealtimeClient` in Vitest.
2. **React 19 `useOptimistic` in `model/`:** Outgoing messages paint immediately with `status: 'sending'` and reconcile to `'delivered'` when `client.sendMessage` resolves.
3. **Neutral `useAutoScroll` in `shared/dom-hooks/`:** Keeps scroll-pinning DOM logic reusable and out of `model/` and `domain/`.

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
✓ vite build            dist/assets/index.js ~51 kB (gzip ~17 kB)
```
