# HR AI Assistant

A personal AI assistant for HR professionals — built as a single HTML file, runs entirely in your browser, powered by Claude.

No installation. No backend. No data stored anywhere. Open the file and start working.

---

## What it does

HR leaders use it to manage their entire workday from one place:

- **Plan the day** — reads your task board and scratch pad, returns a prioritized 🔴🟡🟢 plan
- **Process meeting notes** — paste raw notes, get decisions + action items extracted, auto-added to your task board
- **Draft documents** — offer letters, PIPs, policy emails, business cases, rejection emails — full drafts, ready to send
- **Prep for hard conversations** — structured coaching before a difficult 1:1 or performance discussion
- **Answer compliance questions** — FMLA, ADA, FLSA, EEO, state-specific — practical answers with appropriate caveats
- **Think through decisions** — headcount calls, PIP vs. coaching, comp benchmarking, org design
- **Wrap up the day** — reviews open tasks, surfaces what carries forward, clears the mental load

Everything runs as a multi-turn conversation. Claude remembers your context within the session — you don't re-explain yourself on every message.

---

## Features

| Feature | Details |
|---|---|
| Multi-turn chat | Full conversation memory within the session |
| Task board | Add tasks with priority (High / Medium / Low) and due dates. Overdue tasks highlighted automatically. |
| 8 quick action chips | One-click prompts for common HR workflows |
| Meeting sync | Paste notes → extract decisions, action items, owners → auto-populate task board |
| Document drafting | Full ready-to-use drafts with `[PLACEHOLDERS]`. Auto-saved to Drafts panel. |
| Saved Drafts panel | Copy or delete any saved document |
| Scratch Pad | Free-text capture that Claude reads when planning your day |
| Activity Log | Auto-timestamped record of everything done in the session |
| Settings | Update name, role, company context, and API key without losing session |
| Zero backend | Runs entirely client-side. Your data never leaves your browser. |

---

## Setup

### 1. Get a Claude API key

Go to [console.anthropic.com](https://console.anthropic.com) → sign up → API Keys → Create Key.

Cost: roughly **$2–5/month** for typical daily HR use.

### 2. Open the tool

**Option A — GitHub Pages (recommended)**
If this repo has GitHub Pages enabled, visit:
```
https://[your-username].github.io/hr-ai-assistant
```

**Option B — Local file**
Download `index.html` → open it in Chrome or Safari. That's it.

**Option C — Quick host**
Upload `index.html` to [tiiny.host](https://tiiny.host) for a permanent shareable link in under a minute.

### 3. Fill in the onboarding screen

- Your name
- Your role (e.g. HR Director, CHRO, People Ops Lead)
- Company context (optional — e.g. "Series B startup, 200 employees, remote-first")
- Your Claude API key

Done. No other setup required.

---

## How to use

### Quick actions
Click any chip above the chat box to start a common HR workflow. The prompt is pre-filled — Claude already knows what you need.

### Chat freely
Type anything in the chat box. Claude knows you're an HR professional and responds accordingly — no generic advice, no over-caveating.

### Task board
Add tasks with priority and optional due date. Overdue items are flagged automatically. Meeting sync auto-populates your action items.

### Drafting documents
Ask Claude to draft anything — offer letter, PIP, policy, email, business case. It returns a complete, ready-to-edit draft saved automatically to your Drafts panel.

### Sample inputs to get started

**Task board:**
- `Send offer letter to Marcus Chen — offer expires Friday` → High
- `PIP review with manager — Anita Rao` → High
- `Finalize Q2 headcount plan for CFO` → Medium

**Scratch pad:**
```
Priya flagged 2 eng reqs on hold — HM traveling until 15th
Benefits renewal deadline April 30 — need vendor confirmation by EOW
Chicago AE role: 3 offer declines — comp likely below market
```

**Then hit ☀️ Plan my day.**

---

## Deploying to GitHub Pages

After pushing this repo:

1. Go to your repo on GitHub
2. Settings → Pages
3. Source: `Deploy from a branch`
4. Branch: `main` → `/ (root)`
5. Save

Your tool will be live at `https://[username].github.io/hr-ai-assistant` in about 60 seconds.

---

## Privacy

- Your API key is stored only in your browser's memory for the current session. It is never sent anywhere except directly to Anthropic's API.
- No conversation data, tasks, or notes are stored on any server.
- Closing the browser tab clears everything.

---

## Tech stack

| Layer | Choice |
|---|---|
| Runtime | Browser (vanilla HTML/CSS/JS) |
| AI | Claude claude-sonnet-4-20250514 via Anthropic API |
| Fonts | Fraunces, DM Sans, DM Mono (Google Fonts) |
| Dependencies | None |

No frameworks. No build step. No npm. One file.

---

## Contributing

Pull requests welcome. Keep contributions within the single-file constraint — this tool's core value is zero-setup simplicity.

Good areas to contribute:
- Additional quick action prompts for specific HR workflows
- Improved markdown rendering
- Keyboard shortcuts
- Print/export for Drafts panel

---

## License

MIT — use freely, share freely, build on it.

---

Built for HR leaders who want their day back.
