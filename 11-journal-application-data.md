# 10. DATA — What information do we store?

Daybook AI stores two kinds of data in **PostgreSQL** (managed via Prisma) alongside short-lived session and cache data in **Redis**:

1. **User-generated data** — journal entries and chat messages written by the user.
2. **System- & AI-generated data** — entry analyses, personal memory, conversation summaries, aggregated context, and insights.

> **Core Principle:** The user's original journal content is always the **source of truth**. AI-generated records are derived data and never overwrite what the user wrote.

---

## 1. User
Stores account identity and verification state:
- `id`, `username` (unique), `email` (unique), `password` (hashed)
- `isEmailVerified`, `emailVerifiedAt`, `isActive`
- `createdAt`, `updatedAt`

---

## 2. Journal
The primary user-generated record:
- `id`, `userId` (owner)
- `title`
- `content` (structured rich-text JSON)
- `mood` (optional)
- `tags` (optional list of tags)
- `isDeleted` (soft-delete flag)
- `createdAt`, `updatedAt`

---

## 3. EntryAnalysis
AI-extracted analysis for a specific version of a journal entry:
- `id`, `journalId`
- `summary`
- `themes` (list of taxonomy themes)
- `emotionalTone` (list of detected tones)
- `reflection`
- `suggestedActions`
- `contentHash` (ensures unchanged entries reuse their cached analysis)
- `aiModel`
- `createdAt`, `updatedAt`

---

## 4. ChatConversation & ChatMessage
Stores multi-turn AI conversations:
- **ChatConversation**: `id`, `userId`, `title`, `summary`, `summaryThroughMessageId`, `summaryUpdatedAt`, `summaryVersion`, timestamps.
- **ChatMessage**: `id`, `conversationId`, `role` (`USER` or `ASSISTANT`), `content`, `createdAt`.

---

## 5. UserMemoryProfile
Cross-session personal memory per user:
- `id`, `userId` (unique)
- `facts` (list of extracted personal facts)
- `compressed` (optional compressed summary)
- `version`, `updatedAt`

---

## 6. UserInsightContext, Insight, InsightEvidence & InsightGenerationRun
Powers proactive long-term insights:
- **UserInsightContext**: Tracks aggregated pattern context (`context` JSON), `pendingEntries`, `totalAnalyzedEntries`, and generation checkpoints per user.
- **Insight**: Stores each discovered pattern (`category` across 40 life areas, `title`, `content`, `status` [`ACTIVE` | `RESOLVED`], `confidence`, `logicalKey`, observation/period timestamps).
- **InsightEvidence**: Links each `Insight` to the specific `Journal` entries that support it.
- **InsightGenerationRun**: Tracks each background insight-generation execution (`status`, `triggerReason`, `leaseExpiresAt`, `attemptCount`, `failureKind`, token/cost metrics) for reliability and idempotency.

---

## 7. Redis (Ephemeral Data)
- **Active Refresh Sessions**: Maps session IDs to user IDs so sessions can be verified and revoked on logout.
- **Email OTPs & Password Reset Tokens**: Short-lived verification codes/tokens.
- **Tag Cache**: Caches AI-extracted tags for recent chat messages.

---

## High-Level Relationships

```text
User
 ├── has many Journals
 │      ├── has many EntryAnalyses (cached by contentHash)
 │      └── linked to Insights via InsightEvidence
 ├── has many ChatConversations
 │      └── has many ChatMessages
 ├── has one UserMemoryProfile
 ├── has one UserInsightContext
 ├── has many Insights (linked to InsightGenerationRun & InsightEvidence)
 └── has many InsightGenerationRuns
```
