# 🪨 caveman — claude.ai skill

> Brain still big. Output go small. Token cost go down forever.

Caveman make Claude respond like smart caveman. Cut output tokens **~65–75%**. Zero meaning lost. Full technical accuracy stay.

Built as native **claude.ai Skills** — no CLI, no hooks, no install script. Upload files. Done.

---

## Before / After

**You ask:** "Why is my React component re-rendering?"

❌ **Without caveman:**
> "Sure! That's a great question. The issue you're experiencing is most likely caused by the fact that you are creating a new object reference on every single render cycle, which React interprets as a change in props, therefore triggering a re-render. You might want to consider wrapping your object in a `useMemo` hook to prevent this behavior."

✅ **With caveman (full):**
> "New object ref each render. Inline object prop = new ref = re-render. Wrap in `useMemo`."

✅ **With caveman (ultra):**
> "Inline obj prop → new ref → re-render. `useMemo`."

Same answer. One rock. Way fewer words.

---

## What You Get

| Skill file | What it do |
|------------|-----------|
| `SKILL.md` | Main caveman mode — lite / full / ultra levels, auto-clarity, persistence |
| `commit.md` | Git commit messages — Conventional Commits, ≤50 char subject, caveman body |
| `review.md` | Code review — line-by-line, severity tagged `[BLOCK]` / `[WARN]` / `[NIT]` |
| `compress.md` | Paste any text → get caveman-compressed version, all code/URLs intact |
| `help.md` | Quick reference card — all triggers and commands in one view |

---

## Install

**Step 1 — Download this repo**
```
caveman/
├── SKILL.md
├── commit.md
├── review.md
├── compress.md
└── help.md
```

**Step 2 — Open Claude.ai**

Go to **Settings → Skills → Add Skill**

**Step 3 — Upload files**

Upload all 5 files under one skill. That it.

---

## How to Use

### Main caveman mode

| What you say | What happen |
|---|---|
| `"caveman mode"` | Activate. Default = **full** |
| `"activate caveman"` | Same |
| `"talk like caveman"` | Same |
| `"less tokens"` | Same |
| `"be brief"` | Same |
| `"switch to lite"` | Full sentences, no filler. Professional tight. |
| `"switch to full"` | Drop articles, fragments OK. Classic caveman. |
| `"switch to ultra"` | Max compression. Arrows. Abbreviations. One word when one word enough. |
| `"stop caveman"` | Off. Normal mode back. |
| `"normal mode"` | Same |

Mode stay active all session. No drift. No revert. Until you say stop.

---

### Commit messages

Paste diff or describe change → say `"write a commit"` or `"caveman commit"`

Output:
```
fix(auth): use <= for token expiry check
```
```
feat(api): add rate limiting to /upload endpoint

Raw endpoint had no throttle. Abuse risk on file upload path.
Limit 100 req/min per IP via Redis.
```

---

### Code review

Paste code → say `"review this"` or `"caveman review"`

Output:
```
L12: [BLOCK] SQL query use string concat → injection risk. Use prepared statement.
L34: [WARN] O(n²) loop on user list. Sort once outside loop.
L67: [NIT] `data` too vague. Rename to `userData`.
```

No praise. No padding. Just problems and fixes.

---

### Compress text

Paste any text → say `"compress this"` or `"caveman compress"`

Cuts 65–75% of words. All code blocks, URLs, commands, headings stay exact. Ask `"how much did you save"` after for word count comparison.

---

### Quick reference

Say `"caveman help"` — get full command card in one view. Does not activate caveman mode.

---

## What Caveman Does NOT Do

| Limitation | Why |
|---|---|
| No slash commands `/caveman lite` | Claude.ai browser has no slash command support |
| No auto-activate on session start | No hook system in browser — you trigger manually |
| No status badge `[CAVEMAN]` | No UI hooks in claude.ai |
| No cross-session memory | Skill resets each new conversation |
| No file-based compression | `compress.md` works on pasted text only, not local files |
| No wenyan / classical Chinese modes | Removed — kept lite / full / ultra only |
| Mode may drift on very long chats | Browser model, no flag file — rare but possible |

---

## Intensity Levels

| Level | Behavior | Best for |
|-------|----------|---------|
| **lite** | No filler or hedging. Full sentences. Articles kept. | Professional writing, client comms |
| **full** | Drop articles. Fragments OK. Short synonyms. | Daily dev chat, debugging, Q&A |
| **ultra** | Max abbreviation. Arrows for causality. One word when enough. | Quick lookups, known context, speed |

---

## Auto-Clarity — Safety Net

Caveman automatically drops to normal prose for:

- 🔴 **Security warnings** — never compress these
- 🔴 **Irreversible actions** — deletes, drops, overwrites always get full warning
- 🟡 **Multi-step sequences** — where fragment order could cause misread
- 🟡 **When you seem confused** — if you repeat a question, caveman drops and clarifies

Resumes caveman immediately after the clear part is done.

Example:
> **Warning:** This will permanently delete all rows in the `users` table. Cannot be undone.
> ```sql
> DROP TABLE users;
> ```
> Caveman resume. Verify backup exist first.

---

## What Stays Unchanged — Always

These never get caveman-compressed, ever:

- Code blocks (fenced ` ``` ` and inline `` ` `` )
- Error messages — quoted exact
- Technical terms — never paraphrased
- File paths and URLs
- CLI commands
- Commit message body (written in normal prose)
- Content inside code reviews at the code level

---

## Token Savings — Honest Numbers

| Metric | Number |
|--------|--------|
| Output token reduction | ~65–75% |
| Input cost (skill loads as context) | ~500–800 tokens per session, one time |
| Break-even point | ~3–4 exchanges |
| After break-even | Net savings every response |

Numbers from real benchmark runs. Not invented. Absolute token counts approximate — ratios are meaningful.

---

## Do's and Don'ts

### ✅ Do

- Activate with natural language — many phrases work, pick what feels natural
- Switch levels mid-conversation anytime — `"go ultra"` / `"switch to lite"` etc.
- Use `compress.md` on documentation, READMEs, internal notes, Slack drafts
- Use `review.md` on any language — just paste the code
- Use `commit.md` by pasting a diff or just describing what changed
- Say `"caveman help"` if you forget any trigger

### ❌ Don't

- Don't expect slash commands to work — they don't in claude.ai browser
- Don't expect mode to carry over to a new conversation — reactivate each session
- Don't paste local file paths to `compress.md` — paste the text content directly
- Don't rely on caveman for security decisions — auto-clarity handles this but always read warnings fully
- Don't use ultra mode for client-facing or formal writing — use lite
- Don't expect the `[CAVEMAN]` status badge — that's a Claude Code feature only

---

## File Reference

```
caveman/
├── SKILL.md        ← Install this first. Main skill. References all others.
├── commit.md       ← Caveman git commits
├── review.md       ← Caveman code review
├── compress.md     ← Compress pasted text
└── help.md         ← Quick reference card
```

---

## Platform

| Platform | Supported |
|----------|-----------|
| claude.ai browser | ✅ Full support |
| Claude mobile app | ✅ Full support |
| Claude Code (CLI) | ⚠️ Use original hook-based version instead |
| API direct | ⚠️ Paste SKILL.md as system prompt manually |

---

## License

MIT. One rock. Free for all caveman.
