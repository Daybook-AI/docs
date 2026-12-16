## 6. USER FLOW — What does the user actually do?

The user's experience is designed to be **calm, private, and low-effort**. Users focus on expressing themselves; the application handles organizing, remembering, and connecting the dots.

### 1. Sign up and verify account

- The user registers with a username, email, and password, and verifies their email using a one-time code (OTP).
- Returning users sign in with email and password, or request a password reset link if needed.
- Sessions stay active across browser refreshes and can be ended cleanly via logout.

### 2. Capture a thought or experience

From the **Journal** home screen, the user can:
- Use the **Quick Composer** (with an optional reflection prompt) to jot down a thought immediately, or
- Open the **Rich-Text Editor** (`/journal/write`) for longer writing with formatting, a title, optional **mood**, and optional **tags**.

**Important:** Mood and tags are completely optional—the user never has to categorize their thoughts before writing.

### 3. Save and optionally analyze the entry

- Saving an entry stores the original writing safely (and autosaves drafts while editing).
- In the background, Daybook AI extracts key personal facts into the user's **Personal Memory**.
- Whenever the user wants deeper feedback on an entry, they can run **Entry Analysis** to see:
  - A short summary
  - Detected themes and emotional tones
  - A personal reflection
  - Suggested next actions

### 4. Revisit and search Journal History

- Users can view recent entries on the Journal home screen or open **All Journals** to search by keyword, filter by mood, tag, or date range, sort, edit, or delete entries.

### 5. Explore through AI Chat

- Users can start a conversation (or switch between past conversations) in **Chat** and ask questions about their life or recent thoughts, such as:
  > *"Why have I been struggling with productivity lately?"*
- Behind the scenes, Daybook AI matches the message against the user's analyzed journal entries, combines them with Personal Memory and conversation history, and gives a grounded, personal reply—automatically titling the conversation and summarizing older messages as chats grow long.

### 6. Discover Proactive Insights

- As the user writes and analyzes entries over time, Daybook AI automatically aggregates patterns and generates **Insights** once enough entries accumulate.
- On the **Insights** screen, users can:
  - Browse **Active Insights** filtered by life category
  - Open any insight to read its full observation and inspect the exact **Journal Evidence** behind it
  - View **Insight History** to see patterns that have been **Resolved** over time

### 7. Reflect and improve

```text
Write & Save Entry
   ↓
Personal Memory updates automatically
   ↓
Analyze Entry (Summary, Themes, Reflection, Actions)
   ↓
Ask questions in AI Chat (grounded in your history)
   ↓
Discover Proactive Insights & Journal Evidence
   ↓
Reflect, adjust, and track how patterns evolve over time
```

### The guiding principle

> **Spend your effort expressing yourself—not organizing your data.**

**Tell Daybook AI what is happening in your life, and let the system help you understand what it means over time.**
