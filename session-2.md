# Session 2 Handoff — AI-Ready Codebase Architecture

## What this workspace is

A teaching workspace for Mohammed, a TypeScript/JavaScript developer learning how to architect codebases for AI agents. The goal is practical mastery — both rescuing existing codebases and designing new ones so AI agents can navigate, modify, and test them reliably.

Workspace root: `/Users/mohammednasir/coding/ai-architecure/`

---

## What happened this session

### Lesson 4 — Finding Module Boundaries (completed)

Covered the parallel implementation smell and extended the lesson with two new topics Mohammed asked about:

**Monorepo / shared package pattern** — Next.js + Express scenario. Mohammed understood that physical separation doesn't require logic duplication. The fix is `packages/domain` (shared logic) + `packages/types` (shared shapes), both imported by `apps/web` and `apps/api`.

**Three-bucket decision tree** (consolidated through worked examples):
```
Is it just a shape (no logic)?         → packages/types
Is it logic?
  Does only one side need it?          → keep it in that app
  Do both sides need it?               → packages/domain
```

Examples worked through (Mohammed got all correct):
- `POST /videos` request body → types
- State transition validation → domain (both sides need it)
- User display name logic → domain
- Queue routing for transcoding → api app only
- 80% watch progress → web app only

**Internal module structure** — Mohammed learned the standard vertical slice shape:
```
auth/
  index.ts
  service.ts        ← business logic (pure, no I/O)
  client.ts         ← interface + real implementation
  client.fake.ts    ← in-memory test double
  types.ts
```

**Multiple external clients** — When a module talks to ADO + MS Graph etc:
- 2 clients → flat files
- 3+ clients → `clients/` subfolder
- Naming: `ado-client.fake.ts` (not `in-memory-ado.ts`) — keeps real and fake adjacent alphabetically

Both topics added to `lessons/0004-finding-module-boundaries.html`.

### Lesson 5 — Building the Test Harness (quiz in progress, not complete)

Quiz questions completed:
- Q1: Characterisation tests before touching legacy code ✓
- Q2: Record current behaviour (bugs and all) — fix the bug separately after the refactor is stable ✓
- Q3: Fake vs Jest mock — fake is reusable at the interface; mock is per-test. Use mock only for void returns ✓
- Q4: `auth-client.fake.ts` naming (initially answered `in-memory.ts`, corrected) ✓

**Quiz stopped mid-Q5.** Question was: "You're onboarding an AI agent to work on your billing/ module. What are the three things your folder structure needs to give it so it can work reliably?" Mohammed said he didn't know and was about to be prompted back to Lesson 1 pain points (navigation, orientation, feedback/tests).

---

## Where to start next session

1. **Finish Q5** — the three things a folder structure needs to give an AI agent:
   - Navigation (knows where to look)
   - Orientation (knows what it doesn't own)
   - Feedback (tests tell it when it broke something)

2. **Complete the Lesson 5 quiz** if there are remaining questions.

3. **Applied exercise** — run Lesson 5's 5-step harness on one real untested module from Mohammed's actual codebase.

4. **Module map exercise** (Lesson 4) — Mohammed hasn't typed his actual codebase chunks into the interactive tool yet.

---

## What Mohammed knows and doesn't

### Strong
- Vertical slice structure (concept not layer)
- Three-bucket rule (types / domain / app-specific logic)
- Characterisation tests — purpose and when to write them
- Fake vs mock distinction
- `.fake.ts` naming convention
- `clients/` subfolder threshold (3+)

### Still fuzzy
- The three AI agent needs that a folder structure must satisfy (navigation, orientation, feedback) — answer interrupted mid-quiz
- `service.ts` purpose (had to be reminded — "pure business logic, no I/O")

---

## Applied to real code

### `ado/api.ts` refactor (session 1, applied between sessions)
Mohammed confirmed he implemented the refactor. Not reviewed — could be worth a `/code-review` pass.

### Agreed `ado/` structure
```
src/ado/
  api.ts
  api.test.ts
  client.ts
  fake-client.ts
  diagnostics.ts
  index.ts
  render.ts
  types.ts
```

---

## Lessons status

| File | Topic | Status |
|---|---|---|
| `lessons/0001-the-mental-model.html` | AI as memoryless new starter | Complete |
| `lessons/0002-deep-vs-shallow.html` | Deep vs shallow modules | Complete |
| `lessons/0003-seams-and-adapters.html` | Seams, adapters, DI | Complete |
| `lessons/0004-finding-module-boundaries.html` | Module boundaries + monorepo + multi-client | Complete + updated this session |
| `lessons/0005-building-the-test-harness.html` | 5-step harness, characterisation tests | Quiz in progress |

---

## Teaching notes for next agent

- Mohammed is an experienced TS dev. Skip syntax explanations entirely.
- He engages well with Socratic questioning — ask him to diagnose before giving the answer.
- He asks good clarifying questions mid-topic ("what if I have multiple clients?"). Reward these and add them to the lesson immediately while they're fresh.
- He learns fastest when applying to real code. After the quiz, push him to run the harness on an actual file.
- When he says "idk", don't give the answer directly — prompt him back to the principle from an earlier lesson.
- One naming correction that stuck: `client.fake.ts` not `in-memory.ts`. Don't let him revert.

---

## Suggested skills for next agent

- `/grill-me` — finish stress-testing Lesson 5 understanding before moving on
- `/code-review` — review the `ado/api.ts` refactor Mohammed applied between sessions
- `/improve-codebase-architecture` — once quizzes are done, find the next deepening opportunity in his real codebase

---

## File locations quick reference

```
/Users/mohammednasir/coding/ai-architecure/
  MISSION.md
  RESOURCES.md
  NOTES.md
  session-1.md
  session-2.md              ← this file
  lessons/
    0001-the-mental-model.html
    0002-deep-vs-shallow.html
    0003-seams-and-adapters.html
    0004-finding-module-boundaries.html
    0005-building-the-test-harness.html
  reference/
    glossary.html
    smell-library.html
    heuristics.html
  learning-records/
    0001-starting-context.md
```
