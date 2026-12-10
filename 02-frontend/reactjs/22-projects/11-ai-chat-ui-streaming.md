# Project 11: AI Chat Interface with Streaming & Generative UI (`ai-chat-ui-streaming`)

> An AI assistant chat interface built with a strict 6-layer architecture, featuring `ChatStreamClient` dependency inversion for Server-Sent Events (SSE) token streaming, `AbortController` cancellation, pure SSE chunk parsing in `domain/`, and typed Generative UI widget rendering in `ui/`.

| Metadata | Details |
| :--- | :--- |
| **Project Code** | `proj-react-11-ai-chat-streaming` |
| **React Version** | React 19.3 |
| **Tested With** | Vite 8.4, TypeScript 7.0, Vitest 5.1, ESLint 10, `dependency-cruiser` 18.9 |
| **Bundler** | Vite 8.4 (Rolldown / ESM) |
| **State Architecture** | Zustand v5 (Draft / Branch UI) + Async `ChatStreamClient` (`ReadableStream`) |
| **Styling** | Tailwind CSS v4 + Lucide Icons |
| **Complexity Level** | Production-Grade |

---

## 1. Architectural Overview & Component Hierarchy

### 1.1 System Architecture & Data Flow
Prompts are dispatched from `ui/ChatInputBar` to `model/useAiChatViewModel`, which streams tokens via the `ChatStreamClient` interface (`api/`). Raw SSE lines are parsed by pure functions in `domain/streamParser.ts` into text deltas or typed `ToolInvocation` payloads, then rendered by `ui/ChatTranscript` and `ui/GenerativeWidget`.

```text
+-------------------------------------------------------------------+
|                  AI Streaming & Generative UI Flow                |
|                                                                   |
|  [ ui/ChatInputBar & ui/ChatTranscript ]  (Props in, Events out)  |
|                 |                                                 |
|                 v                                                 |
|  [ model/useAiChatViewModel ]  <---> [ state/useChatUiStore ]     |
|       |                    |                                      |
|       v                    v                                      |
|  [ api/ChatStreamClient ]  [ domain/streamParser.ts ]             |
|  (Fetch SSE / FakeStream)  (Pure SSE line + Zod v4 tool parser)   |
+-------------------------------------------------------------------+
```

### 1.2 Layered Directory Layout
```text
src/
├── shared/
│   └── ui/
│       └── Spinner.tsx
├── features/
│   └── ai-chat/
│       ├── domain/
│       │   ├── chatTypes.ts         # StreamMessage, ToolInvocation, Zod v4 schemas
│       │   └── streamParser.ts      # Pure SSE line parser
│       ├── api/
│       │   └── chatStreamClient.ts  # ChatStreamClient interface + FetchSSE + Fake
│       ├── state/
│       │   └── useChatUiStore.ts    # Zustand v5 draftPrompt & selectedModel
│       ├── model/
│       │   ├── useAiChatViewModel.ts
│       │   └── AiChatContainer.tsx
│       └── ui/
│           ├── ChatTranscript.tsx
│           ├── GenerativeWidget.tsx
│           └── ChatInputBar.tsx
└── app/
    └── App.tsx
```

---

## 2. Complete Project Source Code

### 2.1 Domain Layer (`src/features/ai-chat/domain/chatTypes.ts`, `streamParser.ts`)

```ts
// src/features/ai-chat/domain/chatTypes.ts
import { z } from 'zod';

export const WeatherArgsSchema = z.object({
  city: z.string().min(1),
  tempC: z.number(),
  condition: z.string(),
});

export const ToolInvocationSchema = z.discriminatedUnion('toolName', [
  z.object({
    id: z.string(),
    toolName: z.literal('render_weather'),
    args: WeatherArgsSchema,
  }),
]);

export type ToolInvocation = z.infer<typeof ToolInvocationSchema>;

export interface StreamMessage {
  id: string;
  role: 'user' | 'assistant';
  content: string;
  toolInvocations?: ToolInvocation[];
}

export type StreamChunk =
  | { type: 'text'; delta: string }
  | { type: 'tool'; invocation: ToolInvocation };
```

```ts
// src/features/ai-chat/domain/streamParser.ts
import { ToolInvocationSchema, type StreamChunk } from './chatTypes';

/** Pure parser converting a single SSE `data: ...` line into a typed StreamChunk. */
export function parseSseDataLine(line: string): StreamChunk | null {
  const trimmed = line.trim();
  if (!trimmed.startsWith('data:')) return null;
  const payload = trimmed.slice(5).trim();
  if (!payload || payload === '[DONE]') return null;

  try {
    const parsed = JSON.parse(payload) as Record<string, unknown>;
    if (parsed.type === 'text' && typeof parsed.delta === 'string') {
      return { type: 'text', delta: parsed.delta };
    }
    if (parsed.type === 'tool') {
      const result = ToolInvocationSchema.safeParse(parsed.invocation);
      if (result.success) {
        return { type: 'tool', invocation: result.data };
      }
    }
  } catch {
    return { type: 'text', delta: payload };
  }
  return null;
}
```

### 2.2 API Layer (`src/features/ai-chat/api/chatStreamClient.ts`)

```ts
// src/features/ai-chat/api/chatStreamClient.ts
import type { StreamChunk } from '../domain/chatTypes';
import { parseSseDataLine } from '../domain/streamParser';

export interface ChatStreamClient {
  streamPrompt(
    prompt: string,
    model: string,
    signal: AbortSignal,
  ): AsyncIterable<StreamChunk>;
}

export class FetchSseChatClient implements ChatStreamClient {
  constructor(private readonly endpoint: string) {}

  async *streamPrompt(
    prompt: string,
    model: string,
    signal: AbortSignal,
  ): AsyncIterable<StreamChunk> {
    const res = await fetch(this.endpoint, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ prompt, model }),
      signal,
    });
    if (!res.ok || !res.body) throw new Error(`Stream error: ${res.status}`);

    const reader = res.body.getReader();
    const decoder = new TextDecoder();
    let buffer = '';

    while (true) {
      const { value, done } = await reader.read();
      if (done) break;
      buffer += decoder.decode(value, { stream: true });
      const lines = buffer.split('\n');
      buffer = lines.pop() ?? '';
      for (const line of lines) {
        const chunk = parseSseDataLine(line);
        if (chunk) yield chunk;
      }
    }
  }
}

/** Deterministic fake stream for Vitest & offline demos. */
export class FakeStreamingChatClient implements ChatStreamClient {
  constructor(private readonly scriptedChunks: StreamChunk[]) {}

  async *streamPrompt(
    _prompt: string,
    _model: string,
    signal: AbortSignal,
  ): AsyncIterable<StreamChunk> {
    for (const chunk of this.scriptedChunks) {
      if (signal.aborted) return;
      await Promise.resolve();
      yield chunk;
    }
  }
}
```

### 2.3 State Layer (`src/features/ai-chat/state/useChatUiStore.ts`)

```ts
// src/features/ai-chat/state/useChatUiStore.ts
import { create } from 'zustand';

interface ChatUiState {
  draftPrompt: string;
  selectedModel: 'gpt-4.1' | 'claude-sonnet';
  setDraftPrompt: (draft: string) => void;
  setSelectedModel: (model: 'gpt-4.1' | 'claude-sonnet') => void;
}

export const useChatUiStore = create<ChatUiState>((set) => ({
  draftPrompt: '',
  selectedModel: 'gpt-4.1',
  setDraftPrompt: (draftPrompt) => set({ draftPrompt }),
  setSelectedModel: (selectedModel) => set({ selectedModel }),
}));
```

### 2.4 Model Layer (`src/features/ai-chat/model/useAiChatViewModel.ts`, `AiChatContainer.tsx`)

```ts
// src/features/ai-chat/model/useAiChatViewModel.ts
import { useRef, useState } from 'react';
import { useShallow } from 'zustand/react/shallow';
import type { ChatStreamClient } from '../api/chatStreamClient';
import type { StreamMessage } from '../domain/chatTypes';
import { useChatUiStore } from '../state/useChatUiStore';

export function useAiChatViewModel(client: ChatStreamClient) {
  const [messages, setMessages] = useState<StreamMessage[]>([]);
  const [isStreaming, setIsStreaming] = useState(false);
  const abortRef = useRef<AbortController | null>(null);

  const { draftPrompt, selectedModel, setDraftPrompt } = useChatUiStore(
    useShallow((s) => ({
      draftPrompt: s.draftPrompt,
      selectedModel: s.selectedModel,
      setDraftPrompt: s.setDraftPrompt,
    })),
  );

  const stopGeneration = () => {
    abortRef.current?.abort();
    abortRef.current = null;
    setIsStreaming(false);
  };

  const sendMessage = async () => {
    const trimmed = draftPrompt.trim();
    if (!trimmed || isStreaming) return;

    const userMsg: StreamMessage = { id: crypto.randomUUID(), role: 'user', content: trimmed };
    const assistantId = crypto.randomUUID();
    setDraftPrompt('');
    setMessages((prev) => [...prev, userMsg, { id: assistantId, role: 'assistant', content: '' }]);

    const controller = new AbortController();
    abortRef.current = controller;
    setIsStreaming(true);

    try {
      for await (const chunk of client.streamPrompt(trimmed, selectedModel, controller.signal)) {
        setMessages((prev) =>
          prev.map((m) => {
            if (m.id !== assistantId) return m;
            if (chunk.type === 'text') return { ...m, content: m.content + chunk.delta };
            return { ...m, toolInvocations: [...(m.toolInvocations ?? []), chunk.invocation] };
          }),
        );
      }
    } finally {
      setIsStreaming(false);
      abortRef.current = null;
    }
  };

  return {
    messages,
    draftPrompt,
    isStreaming,
    onDraftChange: setDraftPrompt,
    onSend: sendMessage,
    onStop: stopGeneration,
  };
}
```

```tsx
// src/features/ai-chat/model/AiChatContainer.tsx
import type { ChatStreamClient } from '../api/chatStreamClient';
import { useAiChatViewModel } from './useAiChatViewModel';
import { ChatTranscript } from '../ui/ChatTranscript';
import { ChatInputBar } from '../ui/ChatInputBar';

export function AiChatContainer({ client }: { client: ChatStreamClient }) {
  const vm = useAiChatViewModel(client);

  return (
    <div className="mx-auto flex h-screen max-w-3xl flex-col bg-white">
      <ChatTranscript messages={vm.messages} isStreaming={vm.isStreaming} />
      <ChatInputBar
        value={vm.draftPrompt}
        isStreaming={vm.isStreaming}
        onChange={vm.onDraftChange}
        onSubmit={vm.onSend}
        onStop={vm.onStop}
      />
    </div>
  );
}
```

### 2.5 Presentational UI Layer (`src/features/ai-chat/ui/GenerativeWidget.tsx`, `ChatTranscript.tsx`, `ChatInputBar.tsx`)

```tsx
// src/features/ai-chat/ui/GenerativeWidget.tsx
export interface WeatherWidgetProps {
  toolName: 'render_weather';
  args: { city: string; tempC: number; condition: string };
}

export function GenerativeWidget({ widget }: { widget: WeatherWidgetProps }) {
  return (
    <div className="mt-2 rounded-xl border border-sky-200 bg-sky-50 p-3 text-sm text-sky-950">
      <div className="font-semibold">{widget.args.city}</div>
      <div className="text-lg font-bold">{widget.args.tempC}°C</div>
      <div className="text-xs text-sky-700">{widget.args.condition}</div>
    </div>
  );
}
```

```tsx
// src/features/ai-chat/ui/ChatTranscript.tsx
import { GenerativeWidget, type WeatherWidgetProps } from './GenerativeWidget';

export interface TranscriptMessage {
  id: string;
  role: 'user' | 'assistant';
  content: string;
  toolInvocations?: Array<WeatherWidgetProps & { id: string }>;
}

export interface ChatTranscriptProps {
  messages: readonly TranscriptMessage[];
  isStreaming: boolean;
}

export function ChatTranscript({ messages, isStreaming }: ChatTranscriptProps) {
  return (
    <div className="flex-1 space-y-4 overflow-y-auto p-4" aria-live="polite">
      {messages.map((msg) => (
        <article
          key={msg.id}
          className={`rounded-xl p-3 text-sm ${
            msg.role === 'user' ? 'ml-12 bg-blue-600 text-white' : 'mr-12 bg-slate-100 text-slate-900'
          }`}
        >
          <p className="whitespace-pre-wrap">{msg.content}</p>
          {msg.toolInvocations?.map((inv) => (
            <GenerativeWidget key={inv.id} widget={inv} />
          ))}
        </article>
      ))}
      {isStreaming && <p className="text-xs text-slate-500">Generating response...</p>}
    </div>
  );
}
```

```tsx
// src/features/ai-chat/ui/ChatInputBar.tsx
export interface ChatInputBarProps {
  value: string;
  isStreaming: boolean;
  onChange: (value: string) => void;
  onSubmit: () => void;
  onStop: () => void;
}

export function ChatInputBar({ value, isStreaming, onChange, onSubmit, onStop }: ChatInputBarProps) {
  return (
    <form
      onSubmit={(e) => {
        e.preventDefault();
        onSubmit();
      }}
      className="flex gap-2 border-t border-slate-200 p-4"
    >
      <input
        type="text"
        aria-label="Prompt"
        value={value}
        onChange={(e) => onChange(e.target.value)}
        placeholder="Ask AI anything..."
        className="flex-1 rounded-lg border border-slate-300 px-3 py-2 text-sm"
      />
      {isStreaming ? (
        <button
          type="button"
          onClick={onStop}
          className="rounded-lg bg-rose-600 px-4 py-2 text-sm font-medium text-white"
        >
          Stop
        </button>
      ) : (
        <button
          type="submit"
          className="rounded-lg bg-blue-600 px-4 py-2 text-sm font-medium text-white"
        >
          Send
        </button>
      )}
    </form>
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
        { patterns: ['**/api/**', '**/state/**', '**/model/**', '**/domain/**', 'zustand'] },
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
      name: 'ui-no-streaming-or-store-imports',
      severity: 'error',
      from: { path: '^src/features/[^/]+/ui/' },
      to: { path: '^src/features/[^/]+/(api|state|model|domain)/' },
    },
  ],
};
```

**Negative Boundary Test (Expected Lint Failure):**
```tsx
// src/features/ai-chat/ui/BadInputBar.tsx — VIOLATION DEMO
import { FetchSseChatClient } from '../api/chatStreamClient'; // ❌ ESLint + dependency-cruiser ERROR
```

---

## 4. Per-Layer Testing Suite (Vitest 5.1)

```ts
// src/features/ai-chat/domain/streamParser.test.ts
import { describe, expect, it } from 'vitest';
import { parseSseDataLine } from './streamParser';

describe('parseSseDataLine', () => {
  it('parses text deltas and ignores [DONE]', () => {
    expect(parseSseDataLine('data: {"type":"text","delta":"Hello"}')).toEqual({
      type: 'text',
      delta: 'Hello',
    });
    expect(parseSseDataLine('data: [DONE]')).toBeNull();
  });
});
```

```ts
// src/features/ai-chat/model/useAiChatViewModel.test.ts
import { act, renderHook, waitFor } from '@testing-library/react';
import { describe, expect, it } from 'vitest';
import { FakeStreamingChatClient } from '../api/chatStreamClient';
import { useChatUiStore } from '../state/useChatUiStore';
import { useAiChatViewModel } from './useAiChatViewModel';

describe('useAiChatViewModel', () => {
  it('streams text and tool invocation chunks into transcript', async () => {
    useChatUiStore.setState({ draftPrompt: 'Weather in Tokyo?' });
    const client = new FakeStreamingChatClient([
      { type: 'text', delta: 'Here is the forecast: ' },
      {
        type: 'tool',
        invocation: {
          id: 't1',
          toolName: 'render_weather',
          args: { city: 'Tokyo', tempC: 22, condition: 'Clear' },
        },
      },
    ]);

    const { result } = renderHook(() => useAiChatViewModel(client));
    await act(async () => {
      await result.current.onSend();
    });

    await waitFor(() => expect(result.current.isStreaming).toBe(false));
    expect(result.current.messages[1]?.content).toBe('Here is the forecast: ');
    expect(result.current.messages[1]?.toolInvocations).toHaveLength(1);
  });
});
```

---

## 5. Design Decisions & Trade-Offs

1. **`AsyncIterable<StreamChunk>` behind `ChatStreamClient`:** Using a standard JS async generator interface decouples `model/` from `ReadableStream` byte-decoding details and makes streaming tests trivial without `msw` SSE polyfills.
2. **Zod v4 validation on tool payloads:** LLM tool calls can emit malformed JSON; validating in `domain/streamParser.ts` prevents runtime crashes inside `ui/GenerativeWidget`.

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
