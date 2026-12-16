## 5. MVP — What is Daybook AI?

Daybook AI is built around one core idea:

> **If people can effortlessly record their thoughts, have AI organize and remember them, and both ask questions and receive proactive insights from their own history, they gain clear self-knowledge without manual effort.**

### Core MVP Features

- **Account & Session Security**
  - Sign up with email, username, and password, verified via a one-time email code (OTP).
  - Sign in, stay signed in across reloads with automatic session refresh, reset forgotten passwords via email, and log out securely.
  - All journal entries, analyses, chats, and insights are strictly private to each user.

- **Frictionless Journaling**
  - **Quick Composer**: Capture a thought right from the Journal home screen with an optional reflection prompt, or jump straight into the full editor.
  - **Rich-Text Editor**: Write with formatting, a title, optional **mood**, and optional **tags**, backed by automatic saving and unsaved-changes protection.
  - **Journal History**: Browse recent entries or view all entries with keyword search, mood and tag filters, date range filtering, sorting, pagination, editing, and soft deletion.

- **AI Entry Analysis**
  - Trigger AI analysis on any journal entry to generate:
    - **Summary**
    - **Themes**
    - **Emotional tone**
    - **Reflection**
    - **Suggested actions**
  - Results are cached per entry content so unchanged entries don't need to be re-analyzed.

- **Automatic Personal Memory**
  - When a new journal entry is saved, the system extracts and merges key personal facts in the background (goals, routines, challenges, preferences) so the AI remembers who you are across future chats.

- **Personal AI Chat**
  - Have multiple conversations with an AI assistant that understands your context.
  - When you send a message, the assistant draws on your **Personal Memory**, **relevant analyzed journal entries** matched to your message, and **automatic summaries** of longer conversations.
  - Manage conversations (create, view, rename, delete).

- **Proactive Insights**
  - As you analyze entries over time, the system automatically evaluates milestones and generates long-term **Insights** across life categories (e.g., habits, career, stress, relationships, personal growth).
  - View **Active Insights**, browse **Insight History** (including resolved patterns), and inspect each insight's **Journal Evidence** to see which entries contributed to it.

### What is NOT in the MVP

To keep the product focused and calm, the MVP intentionally excludes:

- Voice transcription or audio journaling
- Social sharing, feeds, or leaderboards
- Gamification streaks
- Wearable or third-party calendar/health integrations
- Native mobile apps

### MVP User Journey

```text
Sign Up & Verify Email (OTP)
   ↓
Write a thought (Quick Composer or Rich-Text Editor + optional Mood & Tags)
   ↓
Save Entry (Personal Memory updates in the background)
   ↓
Analyze Entry (Get Summary, Themes, Emotions, Reflection & Actions)
   ↓
Continue journaling & analyzing over time
   ↓
Explore in AI Chat (grounded in Memory + relevant Journal Entries)
   ↓
Discover Proactive Insights & supporting Journal Evidence
```

### The MVP in one sentence

> **A private AI journal where you can capture thoughts effortlessly, analyze entries on demand, chat with your personal history, and discover evolving life insights backed by your own writing.**
