# Next Session — Planner

> **Tactical planner.** `STRATEGY.md` is the source of truth for *what & why*; this file is *what we do next* and *what we just did*. Read **both** at the start of every session. Keep this file short — it's working memory, not an archive.

---

## Start-of-session checklist (do this first, every time)

1. **Read `STRATEGY.md`** — Exec Summary, the **Now** roadmap, and **Status by Area**.
2. **Read this file** — "Up next" and "⚠️ In flight / don't forget".
3. **Review uncommitted work:** run `git status` and `git diff`. Match every change to the plan *before* writing new code — an edit nobody remembers making is how bugs sneak in.
4. **Confirm the session goal** below before implementing.

## End-of-session checklist (do this before stopping)

1. Update **"Up next"** with the next goal + tasks.
2. Move anything half-done into **"⚠️ In flight / don't forget"** with file references — never leave an undocumented change.
3. Add a dated entry to the **Session log**.
4. If anything was *decided*, add a row to `STRATEGY.md` → Decision Log and refresh the affected **Status by Area** line.
5. Note whether changes are committed/pushed or still local.

---

## Up next

**Goal:** <one sentence — the next session's objective>

**Tasks:**
- [ ] <step>

**Done when:** <a verifiable success criterion, not "make it work">

---

## ⚠️ In flight / don't forget (uncommitted or half-done)

- <anything started but not finished/committed, with file references>

---

## Session log (most recent first)

### YYYY-MM-DD
- <what happened>
- **Next:** <handoff to the following session>

---

## Backlog of session candidates

Pull from `STRATEGY.md` → Roadmap. Rough order:
- <candidate>
