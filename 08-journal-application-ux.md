# 8. UX — What should the user see?

Daybook AI is built around **three core workspaces**, supported by a clean authentication flow:

> **Journal = Capture & Reflect**  
> **Chat = Explore**  
> **Insights = Discover**

The experience is designed to feel calm, private, and distraction-free—users focus on writing and reflecting while AI handles organization and pattern discovery.

---

## 0. Authentication Flow

- **Sign In (`/auth/login`)** and **Sign Up (`/auth/register`)**
- **Email OTP Verification (`/auth/verify-otp`)** after registration
- **Reset Password (`/auth/reset-password`)** via email link
- Authenticated users are routed directly to `/journal`; unauthenticated users are redirected to `/auth/login` while preserving their intended destination.

---

## 1. Journal — Capture & Reflect

**Purpose:** Capture thoughts quickly, write deeply when desired, and revisit past entries.

### Journal Home (`/journal`)
- **Quick Composer**: A lightweight writing box with a daily reflection prompt (e.g., *"What has been taking up most of your mind lately?"*) and draft persistence.
- **Recent Entries**: A quick list of the user's latest entries with links to open or continue editing.

### Journal Editor (`/journal/write` & `/journal/:id`)
- **Rich-Text Editor** (TipTap) with formatting, title, optional **Mood**, and optional **Tags**.
- **Autosave** and an **Unsaved Changes** confirmation modal if the user navigates away before saving.
- **Entry Analysis Panel**: Right alongside the entry, users can trigger AI analysis and view the entry's **Summary**, **Themes**, **Emotional Tone**, **Reflection**, and **Suggested Actions**.

### All Journals (`/journal/list`)
- Full paginated archive of journal entries.
- Filter and explore by **keyword search**, **mood**, **tag**, **date range**, and **sort order**.

### Key UX Principle
> Users never have to manually tag or categorize entries before writing—mood and tags are optional, and AI extracts themes and emotions on demand.

---

## 2. Chat — Ask About Yourself (`/chat`)

**Purpose:** Explore your personal history through natural conversation.

### What the user sees
- **Conversation Sidebar**: Create new chats, switch between past conversations, rename titles, or delete conversations.
- **Chat Workspace**: A clean message thread showing user questions and AI responses formatted in Markdown.
- **Context-Aware Answers**: Responses draw on the user's **Personal Memory**, **relevant analyzed journal entries**, and **conversation history** rather than giving generic advice.

### Example questions
- *"What have I been struggling with recently?"*
- *"What patterns do you notice in my mood this month?"*
- *"What goals have I mentioned lately?"*
- *"What helps me stay focused?"*

---

## 3. Insights — Discover Patterns (`/insights`)

**Purpose:** Surface recurring life patterns proactively without the user having to ask.

### What the user sees
- **Active Insights (`/insights`)**: Paginated cards of currently active patterns, filterable by life category.
- **Insight Detail (`/insights/:id`)**: Full description of the insight, category, status (`ACTIVE` or `RESOLVED`), observation dates, and **supporting Journal Evidence** linking directly to the entries that contributed to it.
- **Insight History (`/insights/history`)**: A record of past and resolved insights over time, filterable by category and status.

---

## Navigation

A persistent **Header** and **Bottom Navigation** (for quick switching between **Journal**, **Chat**, and **Insights**) keep the app effortless to move through on both desktop and mobile viewports.
