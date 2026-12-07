# Chat Context Management Guide

**Optimized Context Strategy for Daybook AI Chat System**

A comprehensive exploration of how to build a ChatGPT-like conversational memory system that integrates journals, maintains cross-session context, and manages token budgets efficiently.

---

## Table of Contents

1. [Problem Statement](#1-problem-statement)
2. [Core Concepts](#2-core-concepts)
3. [Architecture Overview](#3-architecture-overview)
4. [Three Memory Layers](#4-three-memory-layers)
5. [Token Budget Management](#5-token-budget-management)
6. [Journal Context Integration](#6-journal-context-integration)
7. [User Memory Profile](#7-user-memory-profile)
8. [Conversation Summary](#8-conversation-summary)
9. [Scoring & Relevance](#9-scoring--relevance)
10. [Async Processing Patterns](#10-async-processing-patterns)
11. [Implementation Roadmap](#11-implementation-roadmap)
12. [Cost Estimation](#12-cost-estimation)
13. [Test Cases](#13-test-cases)
14. [Common Misconceptions](#14-common-misconceptions)
15. [Quick Reference](#15-quick-reference)

---

## 1. Problem Statement

### The Current Situation
- Chat system takes recent messages for context
- No awareness of user's journals when starting a chat
- Context grows unbounded → token waste
- No cross-conversation memory (unlike ChatGPT)

### The Goal
Build a context system that:
- **Injects relevant journals** at chat start
- **Preserves cross-session memory** (user profile)
- **Compresses old conversation history** (summaries)
- **Enforces token budgets** dynamically
- **Feels like ChatGPT** — remembers who you are

---
---

## 3. Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────┐
                        CHAT REQUEST FLOW                              │
├─────────────────────────────────────────────────────────────────────┤
                                                                      │
  POST /chat/message                                                  │
  { "content": "...", "conversationId": 42 }                         │
                              │                                       │
                              ▼                                       │
  ┌─────────────────────────────────────────────────────────────┐    │
  │  CHATSERVICE.SENDMESSAGE()                                   │    │
  │                                                              │    │
  │  PARALLEL FETCHES (all DB, no AI):                           │    │
  │  ├─ Recent messages (last 20)          → List<Message>       │    │
  │  ├─ Conversation summary               → string              │    │
  │  ├─ User memory profile                → string              │    │
  │  └─ Relevant journals (scored)         → List<Journal>       │    │
  │                              │                                 │    │
  │                              ▼                                 │    │
  │  TOKEN BUDGET ENFORCEMENT                                       │    │
  │  ├─ Truncate journals by score      (keep top)                │    │
  │  ├─ Compress user memory if needed                              │    │
  │  └─ Trim recent messages (min 10)                               │    │
  │                              │                                 │    │
  │                              ▼                                 │    │
  │  BUILD PROMPT                                                  │    │
  │  SYSTEM_PROMPT + USER_MEMORY + CONV_SUMMARY + JOURNALS + MSGS  │    │
  │                              │                                 │    │
  │                              ▼                                 │    │
  │  CALL AI PROVIDER                                              │    │
  │                              │                                 │    │
  │                              ▼                                 │    │
  │  PERSIST & TRIGGER ASYNC                                       │    │
  │  ├─ Save both messages              (await)                   │    │
  │  ├─ conversationSummaryService.updateSummary(convId)  (fire)  │    │
  │  └─ userMemoryService.maybeExtractFacts(userId)      (fire)   │    │
  │                              │                                 │    │
  │                              ▼                                 │    │
  │  RETURN RESPONSE                                               │    │
  └─────────────────────────────────────────────────────────────┘    │
                              │                                       │
                              ▼                                       │
                         HTTP 200 OK                                  │
                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 4. Three Memory Layers (Deep Dive)

### 4.1 User Memory Profile (Cross-Chat)

**Purpose**: "Who is this user?" — persistent across ALL conversations.

```prisma
model UserMemoryProfile {
  id            Int      @id @default(autoincrement())
  userId        Int      @unique
  facts         String[] @default([])      // Raw facts (capped at 50)
  compressed    String?                     // AI-compressed summary
  version       Int      @default(0)
  updatedAt     DateTime @updatedAt
  user          User     @relation(fields: [userId], references: [id], onDelete: Cascade)
}
```

**Content Example** (1,500 tokens ≈ 1,125 words):
```
"Software engineer at Google (3 years), targeting Meta/ICL interviews.
Anxious about system design rounds. Uses STAR method for behavioral.
Morning routine: 6am meditation, 30min LeetCode. Values work-life balance.
Prefers remote/hybrid. Started therapy for interview anxiety (Jan 2024).
Strengths: distributed systems, mentoring. Weakness: public speaking.
Current goal: Staff engineer promotion packet. Side project: CLI tool.
Relationship: married, no kids. Health: mild asthma, manages with inhaler."
```

**Update Trigger**: After journal creation (async, fire-and-forget)
```typescript
// JournalService.createJournalEntry()
const journal = await this._journalRepository.create(journalData);

// FIRE AND FORGET - doesn't block response
this.userMemoryService.extractAndStoreFacts(userId, journal)
  .catch(err => logger.warn('Fact extraction failed', err));

return response; // Returns immediately
```

### 4.2 Conversation Summary (Per-Chat History)

**Purpose**: "What did we discuss earlier in THIS conversation?"

**Already Implemented** in `ConversationSummaryService`:
- Compresses messages older than last 20
- Stores in `ChatConversation.summary`
- Uses optimistic locking (`summaryVersion`)

**Content Example** (1,000 tokens):
```
"User is a Google SWE preparing for Meta interview.
Anxious about system design round. Practicing STAR method for behavioral.
Prefers concise, technical advice. Previously discussed negotiation tactics.
User mentioned team lead expectations and scope creep concerns."
```

### 4.3 Recent Messages (Immediate Context)

**Purpose**: Raw last N exchanges for immediate continuity.

- Last 20 messages (10 user + 10 assistant)
- Stored as `ChatMessage` rows
- Fetched via `findRecentByConversationId(conversationId, 20)`

## 2. Core Concepts

### 2.1 Stateless Request/Response
Each chat request is independent. No server-side session memory.

---

## 5. Token Budget Management

### 5.1 Budget Allocation (8K Context Window)

```typescript
const TOKEN_BUDGET = {
  MAX_PROMPT_TOKENS: 8000,      // Leave room for response
  MAX_RESPONSE_TOKENS: 1000,
  
  // Section budgets (sum = 8000)
  SYSTEM_PROMPT: 500,           // Static instructions
  USER_MEMORY: 1500,            // Compressed user profile
  JOURNALS: 1500,               // Top 5-10 journal summaries
  CONVERSATION_SUMMARY: 1000,   // Compressed chat history
  RECENT_MESSAGES: 3500,        // Last 20 messages
};
```

### 5.2 What Each Budget Buys

| Section | Tokens | Words | Capacity |
|---------|--------|-------|----------|
| System Prompt | 500 | 375 | Your static prompt (~350 words) |
| User Memory | 1,500 | 1,125 | ~15-20 detailed facts |
| Journals | 1,500 | 1,125 | ~5-8 journal summaries |
| Conv. Summary | 1,000 | 750 | Compressed history |
| Recent Msgs | 3,500 | 2,625 | ~20 full exchanges |

### 5.3 Enforcement Logic

```typescript
class TokenBudgetManager {
  enforce(parts: ContextParts): ContextParts {
    let total = this.estimateTotal(parts);
    
    if (total <= this.BUDGET.MAX_PROMPT_TOKENS) return parts;
    
    // Truncate lowest priority first
    parts.journals = this.truncateByScore(parts.journals, this.BUDGET.JOURNALS);
    parts.userMemory = this.truncateToBudget(parts.userMemory, this.BUDGET.USER_MEMORY);
    parts.recentMessages = this.truncateMessages(parts.recentMessages, this.BUDGET.RECENT_MESSAGES);
    
    return parts;
  }
  
  // Uses tiktoken for accuracy
  countTokens(text: string): number {
    const enc = encoding_for_model('gpt-4o-mini');
    return enc.encode(text).length;
  }
}
```

### 5.4 Prompt Assembly Order (Priority)

```
1. SYSTEM_PROMPT           (always, fixed)
2. USER_MEMORY             (high - cross-chat identity)
3. CONVERSATION_SUMMARY    (high - this chat's history)
4. JOURNALS                (medium - relevance-scored)
5. RECENT_MESSAGES         (high - immediate continuity, but truncatable)
```
```
Request 1: "Hi" → Fetch context → Call AI → Save → Return
Request 2: "I'm nervous" → Fetch context (includes Request 1) → Call AI → Save → Return
```

### 2.2 Context Assembly (Not AI Magic)
Your backend code assembles the prompt. AI only sees the final prompt.

### 2.3 Three Distinct Memory Layers

| Layer | Scope | Source | Size | Updated |
|-------|-------|--------|------|---------|
| **User Memory Profile** | All chats | Journals → AI extraction | ~1,500 tokens | Async (journal create) |
| **Conversation Summary** | This chat | Old messages → AI compression | ~1,000 tokens | Async (per N messages) |
| **Recent Messages** | This chat | Raw DB | ~3,500 tokens | Real-time |
---

## 9. Scoring & Relevance

### 9.1 What Gets Scored

| Item | Scored? | Method |
|------|---------|--------|
| Journals | ✅ Yes | Tag overlap + recency + mood |
| User Facts | ⚠️ Future | Category + recency + keyword match |
| Recent Messages | ❌ No | Always included (recency = relevance) |
| Conversation Summary | ❌ No | Always included |

### 9.2 Scoring Philosophy

> **Heuristics first, AI scoring only when needed.**

| Approach | Cost | Quality | Use Case |
|----------|------|---------|----------|
| Heuristic (tags, dates, keywords) | 0 tokens, ~1ms | Good for structured data | Default |
| AI Batch Scoring | ~500 tokens, ~500ms | Better for nuance | Budget exceeded, ambiguous |
| Embeddings (pgvector/Pinecone) | ~$0.0001/query, vector DB | Best semantic match | Scale >10K journals/user |

### 9.3 Heuristic Scoring Code

```typescript
// Shared scoring utilities
function scoreJournal(journal: Journal, query: string): number { ... }
function scoreUserFact(fact: UserFact, query: string): number { ... }
function extractKeywords(text: string): string[] { ... }
function detectMood(text: string): string | null { ... }
```

---

## 10. Async Processing Patterns

### 10.1 Fire-and-Forget (Start Here)

```typescript
// In ChatService.sendMessage() - AFTER preparing response
this.triggerAsyncUpdates(conversation.id, userId, content);

return response; // Client gets this IMMEDIATELY

private triggerAsyncUpdates(conversationId: number, userId: number, content: string) {
  // No await! Errors only logged.
  this.conversationSummaryService.updateSummary(conversationId)
    .catch(err => this.logger.warn('Summary update failed', err));
  
  this.userMemoryService.maybeExtractFacts(userId, content)
    .catch(err => this.logger.warn('Fact extraction failed', err));
}
```

**Pros**: Zero infrastructure, simple
**Cons**: Lost on crash, no retries

### 10.2 BullMQ + Redis (Production)

```bash
npm install bullmq ioredis
```

```typescript
// queues/summary.queue.ts
const summaryQueue = new Queue('conversation-summary', { connection: redis });

// ChatService - add to queue
summaryQueue.add('update-summary', { conversationId });

// Worker (separate process)
const worker = new Worker('conversation-summary', async job => {
  await conversationSummaryService.updateSummary(job.data.conversationId);
}, { connection: redis });
```

### 10.3 When to Upgrade

| Signal | Action |
|--------|--------|
| Lost updates after deploy/crash | Add BullMQ |
| Need retry with backoff | Add BullMQ |
| Multiple API servers | Add BullMQ + separate workers |
| CPU-heavy work (embeddings) | Worker threads + BullMQ |
---

## 11. Implementation Roadmap

### Phase 1: Foundation (Week 1)
- [ ] Add `UserMemoryProfile` Prisma model + migration
- [ ] Create `UserMemoryService` with fact extraction
- [ ] Add `aiSummary` field to `Journal` model
- [ ] Create `JournalContextService` with heuristic scoring

### Phase 2: Integration (Week 2)
- [ ] Create `TokenBudgetManager` utility
- [ ] Wire into `ChatService.sendMessage()`
- [ ] Update prompt building to include all layers
- [ ] Add journal summary generation on create/update

### Phase 3: Optimization (Week 3)
- [ ] Add fact compression (cron job)
- [ ] Implement journal summary pre-computation
- [ ] Add Redis caching for user memory + recent journals
- [ ] Metrics: token usage, latency, relevance feedback

### Phase 4: Scale (Future)
- [ ] Semantic search via pgvector/Pinecone
- [ ] AI batch scoring for edge cases
- [ ] Separate worker processes for async jobs
- [ ] User-facing memory management (view/edit profile)

---

## 12. Cost Estimation

### 12.1 Per Chat Turn (gpt-4o-mini)

| Component | Tokens | Cost (gpt-4o-mini) |
|-----------|--------|-------------------|
| Prompt (avg) | 5,000 | $0.000075 |
| Response (avg) | 500 | $0.0000075 |
| **Total per turn** | **5,500** | **~$0.00008** |

**Monthly (100 users × 20 chats × 5 turns)**:
- 100 × 20 × 5 = 10,000 turns
- 10,000 × $0.00008 = **$0.80/month**

### 12.2 Async Job Costs

---

## 13. Test Cases

### 13.1 Unit Tests

```typescript
// token-budget-manager.spec.ts
describe('TokenBudgetManager', () => {
  it('should not truncate when under budget', () => {
    const parts = createParts({ totalTokens: 5000 });
    const result = budgetManager.enforce(parts);
    expect(result.journals.length).toBe(parts.journals.length);
  });
  
  it('should truncate lowest-scored journals first', () => {
    const parts = createParts({ 
      totalTokens: 9000,
      journals: [
        { content: 'A', score: 10 },
        { content: 'B', score: 5 },
        { content: 'C', score: 8 }
      ]
    });
    const result = budgetManager.enforce(parts);
    expect(result.journals.map(j => j.score)).toEqual([10, 8]); // Kept highest
  });
  
  it('should always keep minimum recent messages', () => {
    const parts = createParts({ 
      totalTokens: 20000,
      recentMessages: Array(30).fill({ role: 'user', content: 'x' })
    });
    const result = budgetManager.enforce(parts);
    expect(result.recentMessages.length).toBeGreaterThanOrEqual(10);
  });
});

// journal-context-service.spec.ts
describe('JournalContextService', () => {
  it('should score journals by tag overlap', () => {
    const journal = createJournal({ tags: ['interview', 'anxiety'] });
    const score = service.scoreJournal(journal, 'I have an interview tomorrow');
    expect(score).toBeGreaterThan(20); // 2 tag matches × 15
  });
  
  it('should decay score by recency', () => {
    const recent = createJournal({ createdAt: new Date() });
    const old = createJournal({ createdAt: subDays(new Date(), 30) });
    expect(service.scoreJournal(recent, 'test')).toBeGreaterThan(
---

## 14. Common Misconceptions

| ❌ Misconception | ✅ Reality |
|-----------------|-----------|
| "AI builds the prompt" | **Your code builds the prompt** (string concat) |
| "Prompt building costs tokens" | **Zero tokens** — only API call costs tokens |
| "AI scores relevance" | **Heuristics in your code** — AI only sees final prompt |
| "Async jobs block response" | **Fire-and-forget** — response sent before async starts |
| "Need RabbitMQ for async" | **Not for MVP** — `promise.catch()` works |
| "Need worker threads" | **Not needed** — AI calls are I/O, not CPU |
| "Track which journals used per chat" | **Don't** — fetch fresh by tags each request |
| "Score conversations" | **Score context items** within current conversation |
| "User memory updates real-time" | **Async batch** — after journal/chat, not during |
| "Conversation summary = entire chat" | **Compressed old part only** — recent 20 kept raw |

---

## 15. Quick Reference

### Key Files to Create/Modify

```
src/
├── modules/chat/services/implementations/
│   ├── chat.service.ts              ← Main orchestration
├── modules/user/services/
│   ├── user-memory.service.ts       ← NEW: Cross-chat profile
├── modules/journal/services/
│   ├── journal-context.service.ts   ← NEW: Retrieval + scoring
├── core/services/
│   ├── token-budget-manager.ts      ← NEW: Budget enforcement
│   ├── conversation-summary.service.ts  ← EXISTS
├── core/utils/
│   ├── token-counter.ts             ← tiktoken wrapper
│   ├── scoring-utils.ts             ← Shared heuristics
```

### Key Database Changes

```prisma
model UserMemoryProfile {
  id        Int      @id @default(autoincrement())
  userId    Int      @unique
  facts     String[] @default([])
  compressed String?
  version   Int      @default(0)
  updatedAt DateTime @updatedAt
  user      User     @relation(fields: [userId], references: [id], onDelete: Cascade)
  
  @@index([userId])
}

model Journal {
  // ... existing
  aiSummary        String?
  aiSummaryUpdatedAt DateTime?
}
```

### Environment Variables

```env
# Token budgets (adjust per model)
CHAT_MAX_PROMPT_TOKENS=8000
CHAT_MAX_RESPONSE_TOKENS=1000
CHAT_SYSTEM_PROMPT_TOKENS=500
CHAT_USER_MEMORY_TOKENS=1500
CHAT_JOURNALS_TOKENS=1500
CHAT_CONV_SUMMARY_TOKENS=1000
CHAT_RECENT_MESSAGES_TOKENS=3500

# Async processing
ASYNC_MODE=fire-and-forget  # or 'bullmq' later
```

### Debugging Commands

```bash
# Check token counts
curl -X POST http://localhost:3000/debug/token-count \
  -H "Content-Type: application/json" \
  -d '{"text": "your prompt here"}'

# View user memory profile
curl http://localhost:3000/debug/user-memory/{userId}

# View conversation summary
curl http://localhost:3000/debug/conversation-summary/{conversationId}
```

---

## Appendix: Prompt Template

```
${CHAT_SYSTEM_PROMPT}

${userMemory ? `USER PROFILE (cross-chat memory):
${userMemory}` : ''}

${conversationSummary ? `CONVERSATION HISTORY (this chat):
${conversationSummary}` : ''}

${journals.length > 0 ? `RELEVANT JOURNALS:
${journals.map((j, i) => `${i+1}. "${j.title}" (tags: ${j.tags.join(', ')})
   Summary: ${j.aiSummary}`).join('\n\n')}` : ''}

CURRENT CONVERSATION:
${recentMessages.map(m => `${m.role}: ${m.content}`).join('\n')}

USER: ${currentMessage}
ASSISTANT:
```

---

*Document created from exploratory discussions. Update as implementation evolves.*
      service.scoreJournal(old, 'test')
    );
  });
});

// user-memory-service.spec.ts
describe('UserMemoryService', () => {
  it('should deduplicate facts on append', async () => {
    await service.appendFacts(userId, ['Works at Google'], journalId);
    await service.appendFacts(userId, ['Works at Google'], journalId2);
    const profile = await service.getProfile(userId);
    expect(profile.facts.filter(f => f.includes('Google')).length).toBe(1);
  });
  
  it('should cap facts at 50', async () => {
    const facts = Array(60).fill('Fact');
    await service.appendFacts(userId, facts, journalId);
    const profile = await service.getProfile(userId);
    expect(profile.facts.length).toBe(50);
  });
});
```

### 13.2 Integration Tests

```typescript
// chat-context.integration.spec.ts
describe('Chat Context Assembly', () => {
  it('should include user memory in prompt', async () => {
    await userMemoryService.setFacts(userId, ['Works at Google']);
    const response = await chatController.sendMessage(userId, 'Hi', null);
    expect(response.promptSentToAI).toContain('Works at Google');
  });
  
  it('should include relevant journals by tags', async () => {
    await journalService.create({ tags: ['interview'], content: '...' });
    const response = await chatController.sendMessage(userId, 'interview tips', null);
    expect(response.promptSentToAI).toContain('interview');
  });
  
  it('should enforce token budget', async () => {
    // Create many journals, long history
    await setupLargeContext(userId);
    const response = await chatController.sendMessage(userId, 'test', conversationId);
    expect(response.estimatedPromptTokens).toBeLessThanOrEqual(8000);
  });
});
```

### 13.3 Manual Test Scenarios

| Scenario | Expected Behavior |
|----------|-------------------|
| New user, first chat | No user memory, no journals, empty conversation summary |
| User with 50 journals, asks about work | Top 5 work-tagged journals included, scored by recency |
| Long conversation (100 messages) | Summary + last 20 messages, older compressed |
| Token budget exceeded | Journals truncated first, then user memory, keep min 10 messages |
| Journal created during chat | Next chat includes new journal (if tags match) |
| Server restarts mid-chat | No impact — stateless, context rebuilt from DB |
| Job | Frequency | Tokens | Monthly Cost (100 users) |
|-----|-----------|--------|-------------------------|
| Conversation Summary | Per 20 messages | ~2,000 | ~$0.15 |
| Fact Extraction | Per journal | ~1,000 | ~$0.10 |
| Fact Compression | Monthly | ~3,000 | ~$0.03 |

**Total AI Cost (100 active users): ~$1-2/month**

### 12.3 Infrastructure

| Component | Cost |
|-----------|------|
| PostgreSQL (existing) | $0 |
| Redis (for BullMQ later) | ~$5-15/month |
| Vector DB (future) | ~$50-100/month |