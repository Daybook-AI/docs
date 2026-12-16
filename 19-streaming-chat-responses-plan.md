# Streaming Chat Responses — Implementation Plan

**Goal:** Stream AI chat replies token-by-token to the Angular UI so users see the first tokens in ~1–2 seconds instead of waiting 15–60 seconds for the full completion, while keeping existing persistence, title generation, summarization, and cancellation (`Stop generating`) working reliably.

---

## 1. Key Design Decision: Plain-Text Streaming + Async Title Generation

Currently, `ChatService.sendMessage` asks the LLM to return a single JSON object `{ "message": "...", "title": "..." }`. Streaming raw JSON causes ugly partial JSON syntax (`{"message": "`) in the UI and breaks incremental Markdown rendering.

**Solution:**
1. **Stream plain Markdown text** directly for the assistant reply (remove the JSON wrapper requirement from the streaming chat prompt).
2. **Decouple title generation** into an asynchronous background step (only when `conversation.title === 'New Chat'`), or emit a final `done` SSE event once the title/messages are saved.

---

## 2. Backend Changes (`daybook-backend`)

### 2.1 Extend `IAITextGenerator` & `OpenRouterAIService`
- **Files:**
  - `src/infra/ai/interfaces/ai-text-generator.interface.ts`
  - `src/infra/ai/interfaces/ai-completion.types.ts`
  - `src/infra/ai/providers/openrouter-ai.service.ts`
- **Changes:**
  - Add an optional `generateStream(request: IAICompletionRequest, signal?: AbortSignal): AsyncGenerator<IAIStreamChunk>` method where `IAIStreamChunk` emits `{ type: 'delta', text: string }` and a final `{ type: 'done', model, inputTokens?, outputTokens? }`.
  - In `OpenRouterAIService.generateStream`, call `this.getClient().chat.completions.create({ ..., stream: true, stream_options: { include_usage: true } }, { signal })` and yield `chunk.choices[0]?.delta?.content`.
  - Keep existing `generate(...)` untouched for non-streaming workflows (`EntryAnalysis`, `UserMemory`, `Insights`, `ConversationSummary`).

### 2.2 Add Streaming Endpoint in `ChatController`
- **File:** `src/modules/chat/controllers/chat.controller.ts`
- **Changes:**
  - Add `POST /api/chat/message/stream` (keeping `POST /api/chat/message` intact for backward compatibility).
  - Use `@Res() res: Response` with SSE headers:
    - `Content-Type: text/event-stream; charset=utf-8`
    - `Cache-Control: no-cache, no-transform`
    - `Connection: keep-alive`
    - `X-Accel-Buffering: no` (prevents reverse-proxy buffering)
  - Listen for `req.on('close', ...)` and pass an `AbortController.signal` to `ChatService` so client disconnects ("Stop generating") immediately abort the upstream OpenRouter stream.

### 2.3 Orchestrate Streaming in `ChatService`
- **File:** `src/modules/chat/services/implementations/chat.service.ts`
- **Execution order:**
  1. Validate `userId`, `content`, and `conversationId` ownership; create conversation if `null`, and persist the `USER` message immediately.
  2. Emit SSE `meta` event: `{ conversation, userMessage }` so the frontend immediately has the real `conversationId` and can update the URL/sidebar.
  3. Load history, `UserMemoryProfile`, and relevant `EntryAnalysis` context (skipping or caching tag extraction when possible).
  4. Stream tokens from `aiTextGenerator.generateStream(...)`, emitting SSE `delta` events: `{ text }`.
  5. **On completion (or partial abort if some text was generated):**
     - Save the `ASSISTANT` message in `ChatMessage`.
     - If `conversation.title === 'New Chat'`, generate/set a concise title asynchronously (and emit an SSE `title` event if still connected).
     - Trigger `this._conversationSummaryService.updateSummary(conversation.id)` in the background.
     - Emit SSE `done` event: `{ conversation, assistantMessage, analytics }`.
  6. **On error:** Emit SSE `error` event `{ message }` and end the response cleanly.

---

## 3. Frontend Changes (`daybook-frontend`)

### 3.1 Streaming Client in `ChatService`
- **File:** `daybook-frontend/src/app/core/services/chat.service.ts`
- **Why `fetch` instead of `HttpClient` / `EventSource`:**
  - `EventSource` only supports `GET` requests.
  - Angular `HttpClient` buffers text or requires `observe: 'events', reportProgress: true` parsing.
  - Native `fetch(`${AppConstants.domain}/chat/message/stream`, { method: 'POST', credentials: 'include', headers: { 'Content-Type': 'application/json' }, body, signal })` works cleanly with HTTP-only cookies, supports `AbortController` for `Stop generating`, and streams via `response.body.getReader()`.
- **Auth `401` handling:** If `fetch` returns `401`, call `POST /api/auth/refresh` (`credentials: 'include'`) once and retry the `fetch` (mirroring `authInterceptor`).

### 3.2 Incremental Stream State & Token Pacing in `ChatPageComponent`
- **File:** `daybook-frontend/src/app/features/chat/page/chat-page/chat-page.ts`
- **Changes:**
  - Add an optimistic `USER` message and a placeholder `ASSISTANT` message (`content: ''`, marked `isStreaming: true`).
  - On `meta`: replace the temporary `conversationId` and add the conversation to the sidebar.
  - **Smooth Token Buffer (`requestAnimationFrame`):** Instead of triggering raw Angular change detection on every tiny SSE byte, buffer incoming `delta` text and flush to the active message signal at ~60fps (or word/token boundaries) so bursty network chunks feel like a steady, natural typing flow.
  - On `done`: flush any remaining buffered characters, replace the placeholder message with the persisted `assistantMessage`, and clear `isStreaming` / `isGenerating`.
  - On `onStopGeneration()`: call `abortController.abort()`, flush buffered text so the user keeps everything streamed so far, and clear `isStreaming` / `isGenerating`.

### 3.3 Chat UI Refactoring for Token-by-Token Transitions & Animations
- **Files:**
  - `daybook-frontend/src/app/features/chat/components/chat-message/chat-message.ts` & `.html` & `.scss`
  - `daybook-frontend/src/app/features/chat/components/chat-workspace/chat-workspace.ts` & `.scss`
- **UI & Animation Enhancements:**
  1. **Thinking → Streaming Transition:**
     - Before the first `delta` token arrives (`isStreaming && !content`), show a calm Midnight/Amber thinking indicator (three soft pulsing dots or `"Reflecting..."`) inside the assistant bubble that smoothly cross-fades into text as soon as the first token lands.
  2. **Flicker-Free Incremental Markdown + Token Fade-In:**
     - Avoid re-rendering the entire message DOM tree with CSS entry animations on every token (which causes older text to flash).
     - Split rendered Markdown into **committed blocks** (completed paragraphs/lists) and an **active streaming tail**, applying a subtle `120ms–160ms` opacity/slide fade-in (`@keyframes tokenFadeIn`) only to newly revealed text segments.
  3. **Warm-Amber Streaming Caret:**
     - Render a slim, gently pulsing `#D9A441` (Amber) cursor at the end of the active assistant message while `isStreaming` is `true`, and fade it out cleanly on `done`.
  4. **Sticky Smooth Auto-Scroll:**
     - In `ChatWorkspaceComponent`, track whether the user is near the bottom of `#messageContainer`. While streaming, smoothly follow new lines via `requestAnimationFrame` without hijacking scroll if the user intentionally scrolls up to read earlier messages.
  5. **Accessibility (`prefers-reduced-motion`):**
     - Disable fade/pulse animations when `@media (prefers-reduced-motion: reduce)` is active while still streaming text immediately.

---

## 4. Testing Plan (`testing/`)

1. **Frontend E2E (`testing/tests/chat-streaming.spec.ts`)**:
   - Mock `POST /api/chat/message/stream` with chunked SSE `meta` → `delta` → `delta` → `done` events and verify progressive text rendering, `Stop generating` abort behavior, and `401` refresh retry.
2. **Live Backend Audit (`testing/tests/backend-chat-api.spec.ts`)**:
   - Verify `Content-Type: text/event-stream`, time-to-first-token (`TTFT`) vs total duration, `done` event persistence in `GET /api/chat/conversations/:id`, and cross-user `404` isolation on `/api/chat/message/stream`.

---

## 5. Rollout Order

1. Add `generateStream` to `IAITextGenerator` and `OpenRouterAIService`.
2. Add `POST /api/chat/message/stream` in `ChatController` + `ChatService` (keep `POST /api/chat/message` as fallback).
3. Wire `fetch` + `ReadableStream` SSE parser in Angular `ChatService` and incremental signal updates in `ChatPageComponent`.
4. Run Playwright streaming E2E and live TTFT/token audit.
