# 7. REQUIREMENTS — What must the system do?

These requirements describe what the **Daybook AI MVP** does from a product and user perspective.

---

## A. Authentication & Account Security

- Users can **sign up** with a username, email, and password.
- New accounts verify their email address via a **one-time passcode (OTP)** sent by email.
- Registered users can **sign in** and remain authenticated across page reloads via secure **HTTP-only session cookies** with automatic **token refresh**.
- Users can **log out**, which invalidates their server-side session and clears cookies.
- Users can request a **password reset link** by email and set a new password.
- Passwords must be securely hashed before storage, and each email/username is unique.
- Sensitive auth actions (login and OTP requests) are **rate-limited** to prevent abuse.
- Every user can access **only their own** journals, analyses, chats, memory, and insights.

---

## B. Journal Entry Management

- Users can **create** a journal entry either from the **Quick Composer** on the Journal home screen or in the full **Rich-Text Editor**.
- An entry supports:
  - **Title**
  - **Rich-text content**
  - Optional **Mood**
  - Optional **Tags**
  - Automatic creation and update timestamps
- The editor supports **automatic draft/entry saving** and warns users if they attempt to leave with **unsaved changes**.
- Users can **view**, **edit**, and **soft-delete** their own entries.

---

## C. Journal History & Search

- Users can view recent entries on the Journal home screen and browse all entries in **All Journals**.
- Entries are paginated and can be explored with:
  - **Keyword search**
  - **Mood filter**
  - **Tag filter**
  - **Date range filter** (`from` / `to`)
  - **Sorting** (newest or oldest first)

---

## D. AI Entry Analysis

- Users can request **AI Entry Analysis** on any saved journal entry.
- The analysis extracts:
  - **Summary** — a concise overview of the entry
  - **Themes** — categorized topics from a consistent taxonomy
  - **Emotional Tone** — emotions expressed in the entry
  - **Reflection** — a brief, thoughtful observation
  - **Suggested Actions** — practical next steps
- Original journal content is **never modified** by AI analysis.
- Analyses are **cached by content**: if an entry hasn't changed, the existing analysis is returned immediately; if the entry is edited, it can be re-analyzed.

---

## E. Personal Memory

- When a new journal entry is created, the system extracts and merges key personal facts (goals, habits, relationships, challenges) into a persistent **Personal Memory** profile in the background.
- This memory is private to the user and enriches future AI conversations without requiring the user to repeat background context.

---

## F. Personal AI Chat

- Users can create and manage **multiple chat conversations** (list, open, rename, delete).
- When a user sends a message, the system:
  1. Extracts relevant themes/tags from the user's message.
  2. Finds matching analyzed journal entries for grounded context.
  3. Combines **Personal Memory**, **conversation summary** (for long chats), **recent messages**, and **relevant journal entries**.
  4. Generates a personalized response and automatically assigns/updates a concise conversation title.
- Longer conversations are **automatically summarized in the background** so context stays focused and bounded.

---

## G. Proactive Insights

- As users analyze journal entries over time, the system aggregates patterns in the background and evaluates **milestone eligibility** to generate long-term **Insights** across 40 life categories.
- Users can:
  - View **Active Insights** (with pagination and category filtering)
  - View **Insight History** (including **Resolved** insights)
  - Open an **Insight Detail** view to read the full observation and confidence/timeline metadata
  - Browse **Journal Evidence** linking each insight back to the specific journal entries that support it

---

## H. Privacy & Reliability

- All private endpoints require an authenticated session.
- External AI and email failures are handled gracefully without corrupting user data or losing journal entries.
- Background tasks (memory extraction, conversation summarization, insight aggregation, and insight generation) run asynchronously so they never block the user's writing or chatting experience.
