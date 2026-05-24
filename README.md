# The Session Workflow Kit

A lightweight system for staying aligned across many work sessions — especially when you build with an AI coding agent — so you never lose a decision or trip over a half-finished change.

Built for solo builders and small teams. Copy the four templates, fill them in, and you're running.

---

## The problem it solves

When you work in short bursts over weeks — and especially when an AI agent does part of the work — context evaporates between sessions. You forget *why* you chose something, you forget a change you started, and forgotten changes quietly become bugs. This kit gives you a tiny amount of structure that holds the context for you.

## The idea in one line

**Two living documents hold all the context, and a fixed start/end ritual makes every session read them, reconcile reality against them, and write back what changed.**

---

## The files

| File | What it's for | When you edit it |
|---|---|---|
| **`STRATEGY.md`** | Your single source of truth: vision, roadmap, a dated **decision log**, status by area, open questions. If anything ever conflicts, this file wins. | Whenever a decision is made |
| **`NEXT_SESSION.md`** | Your tactical planner: what to do next, an "in-flight / don't forget" list, and a session log. | At the end of every session |
| **`tasks/<feature>.md`** | The detailed plan for one feature, grounded in the real code before you build it. | Before building that feature |
| **`CLAUDE.md`** *(or your agent's rules file)* | The standing instructions your AI coding agent reads automatically — this is what makes the agent *follow* the workflow instead of you reminding it every time. | Rarely |

> **About `CLAUDE.md`** — this is the file [Claude Code](https://www.anthropic.com/claude-code) loads as persistent instructions at the start of every session (the "give the agent its operating manual" idea popularized by Andrej Karpathy's *context engineering*). Other agents have an equivalent: Cursor uses `.cursor/rules`, GitHub Copilot uses `.github/copilot-instructions.md`, Windsurf uses `.windsurfrules`. Put the same workflow rules in whichever file your tool reads. If you don't use an AI agent at all, keep the rules as a short checklist for yourself — the system works by hand too.

---

## How a single session flows

```mermaid
flowchart TD
    A["Start session"] --> B["Read STRATEGY.md<br/>(vision, roadmap, decisions)"]
    B --> C["Read NEXT_SESSION.md<br/>(what's next, what's in-flight)"]
    C --> D["Alignment ritual:<br/>check uncommitted changes<br/>(git status + git diff)"]
    D --> E{"Any change that<br/>isn't explained<br/>by the plan?"}
    E -->|Yes| F["STOP and resolve it<br/>before writing new code"]
    E -->|No| G["Confirm the session goal"]
    F --> G
    G --> H["Do the work:<br/>plan in tasks/ → build → verify"]
    H --> I["Log every decision in<br/>STRATEGY.md decision log<br/>+ refresh Status by Area"]
    I --> J["Quality gates before shipping:<br/>tests + review + a manual check"]
    J --> K["Update NEXT_SESSION.md:<br/>next goal, in-flight, session log"]
    K --> L["Commit / ship"]
    L --> M["End session"]
```

---

## The three rules that keep it aligned

1. **Log decisions the moment they happen.** Every decision gets a dated row in `STRATEGY.md`. An undocumented decision is a decision you'll re-litigate or forget.

2. **Run the alignment ritual at the start.** Before writing any new code, look at what's already uncommitted and match every change to the plan. If something is there that you don't remember doing, stop and resolve it first. This single habit is what stops forgotten changes from turning into bugs.

3. **"Working" is not "done."** A change ships only after it clears its quality gates — at minimum: it's tested, it's been reviewed, and you've checked it by hand in the real environment.

Plus a **weekly review** (10 minutes): for each area of the project, note what moved, what's blocked, and what's next — and fix the docs if reality has drifted.

---

## Getting started

1. Copy the four templates into your repo root (rename `*.template.md` → the real names):
   - `STRATEGY.template.md` → `STRATEGY.md`
   - `NEXT_SESSION.template.md` → `NEXT_SESSION.md`
   - `CLAUDE.template.md` → `CLAUDE.md` (or your agent's rules file)
   - `tasks/FEATURE.template.md` → copy per feature, e.g. `tasks/login.md`
2. Spend 30 minutes filling in `STRATEGY.md` — even rough is fine; it improves every week.
3. Set your first goal in `NEXT_SESSION.md`.
4. Start every session at the top of the flow above. That's it.

---

## Why it works

A solo builder has no teammate to remember context or catch a forgotten edit. These files and the ritual play that role. Anyone — you weeks later, a collaborator, or a fresh AI session with no memory — can open `STRATEGY.md` + `NEXT_SESSION.md`, run one check on uncommitted work, and be fully caught up in five minutes.

---

*MIT-licensed. Take it, fork it, make it yours.*
