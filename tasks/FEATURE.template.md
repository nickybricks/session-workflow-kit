# <Feature> — plan

> Plan for one feature. Write this **before** building. Ground every claim in the real code (cite file/line), not assumptions.

## 1. Goal in one sentence

<What the user gets, in plain language.>

## 2. How it works today (grounded in the code)

<Trace the current behavior through the actual files. Cite `path:line`. If it doesn't exist yet, say what's there now and where the new code attaches.>

## 3. The gap

<What's missing or wrong today, and why it matters.>

## 4. Approach (with the tradeoff)

<The recommended approach. If there are real options, list them with honest pros/cons and pick one. Prefer extending an existing pattern over inventing a new one.>

## 5. Build checklist

1. [ ] <step → which file>
2. [ ] <step → which file>

## 6. Risks & mitigations

- <risk> → <mitigation>

## 7. Quality gates before shipping (definition of done)

- [ ] **Tested** — <how you'll prove it works; for behavior changes, a before/after check on real input>
- [ ] **Reviewed** — security · maintainability · reliability (and performance / UX if relevant)
- [ ] **Verified by hand** in the real environment (all target platforms)

## 8. Open questions

- <anything you need the human to decide before or during the build>

---

*Done-when: <the concrete, verifiable condition that means this feature is complete>.*
