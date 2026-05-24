# <Project> — Agent Instructions

> Standing instructions for the AI coding agent (and for you). This is `CLAUDE.md` for Claude Code; put the same content in `.cursor/rules` (Cursor), `.github/copilot-instructions.md` (Copilot), or `.windsurfrules` (Windsurf) for other tools.

## What this is

<One or two sentences describing the project and stack, so the agent has context.>

## Strategy & Session Workflow (read this first)

Two docs are canonical and **must be read at the start of every session**:

- **`STRATEGY.md`** — the single source of truth for *what we're building and why*: vision, roadmap, a dated **Decision Log**, **Status by Area**, open questions. When anything conflicts, `STRATEGY.md` wins.
- **`NEXT_SESSION.md`** — the tactical planner: start/end-of-session checklists, the next goal, an "⚠️ In flight / don't forget" list, and a session log.

**Keep the docs alive (every session):**
- When something is **decided**, immediately add a dated row to `STRATEGY.md` → Decision Log and refresh the affected **Status by Area** line. Don't batch this — undocumented decisions get forgotten.
- At session end, update `NEXT_SESSION.md` per its end-of-session checklist.

**Alignment ritual — stop forgotten changes from becoming bugs:**
- At session start, run `git status` + `git diff` and reconcile every uncommitted change against the plan **before writing new code**. If an edit isn't explained by the plan or a logged decision, STOP and surface it.
- Never leave a change undocumented: commit it, or record it in `NEXT_SESSION.md` → "In flight."

## How to work

1. **Think before coding.** State assumptions; if something's ambiguous, ask instead of guessing. Surface tradeoffs and simpler alternatives.
2. **Simplicity first.** The minimum that solves the problem. No speculative features, abstractions, or configurability nobody asked for.
3. **Surgical changes.** Touch only what the task needs. Match the existing style. Don't refactor things that aren't broken. Clean up only the orphans your own change created.
4. **"Working" is not "done."** Ship only after the quality gates: tests pass, the change is reviewed, and you've verified it by hand in the real environment.

## Task tracking

- Strategic alignment lives in `STRATEGY.md` + `NEXT_SESSION.md` — start there.
- For the implementation detail of a single feature, write a plan in `tasks/<feature>.md` before building. Check in before implementing.
- When a feature is decided or finished, reflect it back into `STRATEGY.md` (Decision Log + Status by Area) and `NEXT_SESSION.md`.

## Project specifics

<Add your own: dev commands, file structure, code style, key constraints, release process, design system. The workflow above is generic; this section is where your project lives.>
