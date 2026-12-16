# 8 & 11. UX & VISUAL DESIGN SYSTEM

Daybook AI is built around **three core workspaces**:

> **Journal = Capture & Reflect**  
> **Chat = Explore**  
> **Insights = Discover**

The interface is designed to feel **calm, private, and distraction-free**—like a quiet space for reflection rather than a noisy productivity dashboard.

---

## Core Screens & Flows

1. **Authentication (`/auth/*`)**: Login, Register, Email OTP Verification, and Reset Password.
2. **Journal (`/journal`)**:
   - **Home**: Quick Composer with a reflection prompt + Recent entries.
   - **Editor (`/journal/write`, `/journal/:id`)**: Rich-text editor with title, optional mood & tags, autosave, unsaved-changes guard, and integrated **Entry Analysis** panel.
   - **All Journals (`/journal/list`)**: Searchable, filterable (mood, tag, date range), sortable, paginated history.
3. **Chat (`/chat`)**: Multi-conversation AI assistant grounded in Personal Memory, relevant analyzed journal entries, and automatic conversation summaries.
4. **Insights (`/insights`)**:
   - **Active Insights (`/insights`)**: Paginated, category-filterable insight cards.
   - **Insight Detail (`/insights/:id`)**: Full insight view with supporting **Journal Evidence** links.
   - **Insight History (`/insights/history`)**: Past and resolved insights over time.

The application handles the complexity of:

**Organizing → Analyzing → Searching → Connecting → Finding patterns**

while the user simply:

**Writes → Asks → Reflects → Improves.**

---

## Visual Design System — Midnight + Warm Amber

The overall personality should feel:

- Calm
- Intelligent
- Personal
- Cinematic
- Premium
- Private

### Core Color Palette

| Color | Hex | Primary Usage | Purpose |
| :--- | :--- | :--- | :--- |
| Midnight | `#0F1115` | Main app/page background | Deep, calm, private foundation |
| Charcoal | `#171A21` | Sidebar, navbar, secondary sections, inputs | Creates visual separation |
| Card | `#1D2129` | Journal cards, chat cards, insight cards, modals | Content containers |
| Border | `#2A2E37` | Inputs, cards, dividers, separators | Subtle structure |
| Warm White | `#F4F1EA` | Headings, primary text, journal content | Comfortable readable text |
| Muted Gray | `#9A9DA5` | Descriptions, timestamps, placeholders | Secondary information |
| Amber | `#D9A441` | Primary buttons, active states, selected items | Main brand/action color |
| Light Amber | `#F0C674` | Hover states, highlights, important insight text | Secondary amber emphasis |
| Success Green | `#7FAF8A` | Improving/success states | Positive progress |
| Warning | `#C98B5B` | Warnings and attention states | Caution |
| Error | `#C96B6B` | Errors and destructive actions | Danger |

### Color Proportion

```text
#0F1115  → ~60% → Main environment
#171A21  → ~20% → Sections / inputs
#1D2129  → ~15% → Content cards
#F4F1EA  → Text
#D9A441  → ~5%  → Actions / attention
```

The **amber color should not dominate the interface**. It behaves like a warm light inside a dark room: users notice it when something is actionable, selected, important, or insightful.

### Screen-Specific Usage

- **Journal — Capture**: `#0F1115` background, `#171A21` writing/input area, `#1D2129` entry cards, `#F4F1EA` text, `#D9A441` reserved for save, focus, and active states. Quiet and distraction-free.
- **Chat — Explore**: `#0F1115` background, `#1D2129` message/conversation containers, `#F4F1EA` readable text, `#D9A441` for AI indicators and active actions. Focused and conversational.
- **Insights — Discover**: `#0F1115` background, `#1D2129` insight cards, `#F0C674` for discovery highlights, `#7FAF8A` for positive/resolved states, `#C98B5B` for attention states.

### Design Rule

> **Darkness → Reflection → Warm highlight → Insight**  
> **A quiet, cinematic space for understanding yourself.**
