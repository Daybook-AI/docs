# 9. ARCHITECTURE — How does the system work?

Daybook AI uses a **clean modular architecture** separating the Angular frontend, NestJS backend, relational & cache storage, and external AI/email services.

---

## 1. High-Level Architecture

```text
┌────────────────────────────────────┐
│         Angular Frontend           │
│                                    │
│  Auth │ Journal │ Chat │ Insights  │
└─────────────────┬──────────────────┘
                  │ HTTPS / REST API (HTTP-only Cookies)
                  ▼
┌────────────────────────────────────┐
│          NestJS Backend            │
│                                    │
│  Auth │ Journal │ Entry Analysis   │
│  Chat │ Insights │ AI & Infra      │
└──┬──────────┬──────────┬──────────┬┘
   │          │          │          │
   ▼          ▼          ▼          ▼
┌────────┐ ┌───────┐ ┌────────┐ ┌────────┐
│Postgres│ │ Redis │ │OpenAI/ │ │ Resend │
│(Prisma)│ │       │ │OpenRtr │ │ Email  │
└────────┘ └───────┘ └────────┘ └────────┘
```

---

## 2. Frontend — Angular

The frontend handles **interaction, rich-text editing, and presentation**. All business logic, AI orchestration, and data access remain on the backend.

### Main Areas
- **Auth**: Registration, Email OTP verification, Login, Password Reset, and automatic session restoration on app load.
- **Journal**: Quick composer on the home screen, TipTap rich-text editor with autosave and unsaved-changes protection, Entry Analysis panel, and searchable/filterable All Journals view.
- **Chat**: Multi-conversation sidebar (create, rename, delete) and Markdown-rendered AI chat workspace.
- **Insights**: Active Insights dashboard, Insight Detail with supporting Journal Evidence, and Insight History.

---

## 3. Backend — NestJS

The backend is organized into focused **feature modules** and **infrastructure services**:

- **Feature Modules**:
  - `AuthModule`: Registration, OTP verification, login, cookie-based JWT + refresh rotation, password reset, and global route protection.
  - `JournalModule`: Journal CRUD, filtering/search/pagination, soft deletion, and background memory triggers.
  - `EntryAnalysisModule`: On-demand AI analysis with content-hash caching and background insight triggers.
  - `ChatModule`: Multi-conversation management, context-aware AI replies, and automatic conversation summarization.
  - `InsightsModule`: Read APIs for active insights, insight history, details, and journal evidence.
- **Infrastructure Services**:
  - `AIModule`: Unified AI text-generation abstraction connected to OpenRouter.
  - `EmailService` & `OtpService`: Email delivery via Resend and OTP verification via Redis.
  - `TagCacheModule`: Redis caching for extracted message tags.
  - `UserMemoryProfileModule`: Background extraction and merging of personal facts.
  - `InsightAggregationModule` & `InsightGenerationModule`: Threshold/milestone evaluation, context aggregation, and transactional AI insight lifecycle management.

---

## 4. Authentication & Session Flow

```text
User signs in / registers
   ↓
Backend validates credentials & creates a session in Redis
   ↓
Backend sets HTTP-only access & refresh cookies
   ↓
Frontend sends cookies automatically with every API request
   ↓
If access token expires (401), Frontend calls /api/auth/refresh once
   ↓
Backend rotates cookies & retries the request transparently
```

- Every protected request is validated against both the JWT signature and the active session in Redis, allowing instant session revocation on logout.
- Every data query is strictly scoped to the authenticated user's ID.

---

## 5. Background Processing Flow

Rather than blocking user actions or requiring a separate job-queue server in the MVP, secondary AI workflows run **asynchronously in the background** after the primary request succeeds:

1. **Saving a Journal Entry** → triggers background **Personal Memory** fact extraction.
2. **Completing an Entry Analysis** → increments pending entries, runs **Insight Context Aggregation** when thresholds are met, and triggers **Insight Generation** when milestone eligibility is reached (protected by database-level leases and idempotency checks).
3. **Sending a Chat Message** → triggers **Conversation Summarization** once message history grows past the recent-message window.
