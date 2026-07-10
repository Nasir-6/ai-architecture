# Session 1 Handoff — AI-Ready Codebase Architecture

## What this workspace is

A teaching workspace for Mohammed, a TypeScript/JavaScript developer learning how to architect codebases for AI agents. The goal is practical mastery — both rescuing existing codebases and designing new ones so AI agents can navigate, modify, and test them reliably.

Workspace root: `/Users/mohammednasir/coding/ai-architecure/`

---

## What was built this session

### Lessons (all in `lessons/`)
| File | Topic | Status |
|---|---|---|
| `0001-the-mental-model.html` | AI as memoryless new starter, general/sergeant model | Complete |
| `0002-deep-vs-shallow.html` | Deep vs shallow modules, diagnosis skill | Complete |
| `0003-seams-and-adapters.html` | Seams, adapters, dependency injection, legacy harness | Complete + updated with Prisma clarification |
| `0004-finding-module-boundaries.html` | 4 heuristics, module map interactive tool, 7-8 chunk rule | Complete |
| `0005-building-the-test-harness.html` | 5-step harness process, characterisation tests, checklist | Complete |

### Reference documents (all in `reference/`)
| File | Purpose |
|---|---|
| `glossary.html` | All key terms with TS examples. Now includes Vertical Slice under Architecture Patterns. |
| `smell-library.html` | 11 collapsible smell cards + Vertical Slice as the positive pattern |
| `heuristics.html` | 13 decision rules across folders, files, modules, interfaces — the "when to do X" guide |

### Supporting files
- `MISSION.md` — learning goal documented
- `RESOURCES.md` — curated primary sources
- `NOTES.md` — user preferences
- `learning-records/0001-starting-context.md` — starting context captured

---

## What Mohammed learned this session

### Concepts covered
- **Mental model:** AI agent = memoryless new starter. Architecture beats prompts. You spawn 20+ new starters per day.
- **General/sergeant model:** You design interfaces and module shapes. AI fills in implementation.
- **Deep vs shallow modules:** depth = behaviour-to-interface ratio. Shallow = caller doing the implementation.
- **Seams:** TypeScript interfaces at module boundaries. The join between two modules. Where tests live.
- **Adapters:** Real (production) vs in-memory (tests). Fakes by default; Jest spies only when no return value to assert on.
- **Vertical slicing:** Organise by domain concept, not technical layer. One concept, one folder, top to bottom.
- **Module boundaries:** 7-8 chunks rule. Two-word name test. Things that change together live together.
- **Testing harness:** Characterisation tests before touching legacy code. 5-step rescue process.

### Applied to real code (`ado/api.ts`)
Mohammed walked through a full Lesson 2 + 3 diagnostic on his actual codebase:

**Smells found and fixed:**
1. `kind: "duplicate" | "related"` discriminant parameter → split into `addDuplicateComment` + `addRelatedComment`
2. `destination?: ADODestination` that throws if absent → made required, moved to first position in `createWorkItem`

**Seam designed:**
```ts
interface ADOClient {
  query(wiql: string, project: string): Promise<{ id: number }[]>
  getWorkItems(ids: number[], project: string): Promise<WorkItem[]>
  createWorkItem(project: string, type: string, patch: unknown[]): Promise<{ id: number }>
  addComment(project: string, ticketId: number, text: string): Promise<void>
  uploadAttachment(project: string, dataUrl: string, baseName: string): Promise<string | null>
  addAttachmentRelation(project: string, ticketId: number, attachmentUrl: string): Promise<void>
  listWorkItemTypes(project: string): Promise<string[]>
}
```

**Agent prompt generated** for refactoring `ado/api.ts` — Mohammed has this to give to his coding agent.

**Key distinctions understood:**
- Fakes vs Jest mocks: fakes test at the interface boundary; mocks test implementation internals
- Characterisation tests: record current behaviour (right or wrong) before refactoring
- Shared Prisma client (infrastructure) vs domain-specific adapter (e.g. `video/adapters/prisma.ts`)
- `void` return type: only a smell when there's no return value but a fake would benefit from one
- `in-memory.ts` is the correct name for fakes (not `test-db.ts`, not `mock.ts`)

**Folder structure agreed for `ado/`:**
```
src/ado/
  api.ts
  api.test.ts
  client.ts          ← ADOClient interface + RealADOClient
  fake-client.ts     ← FakeADOClient (in-memory, test only)
  diagnostics.ts
  index.ts
  render.ts
  types.ts
```
Flat — no `clients/` subfolder (only 2 client files, below the 10-file threshold).

---

## Where to start next session

Mohammed's self-assessment from Lesson 1 exercise:
- **Navigation:** Green ✓
- **Orientation:** Green ✓  
- **Feedback (tests):** Red — needs work → covered in Lessons 3 & 5
- **Cognitive load (chunks):** Red — needs work → covered in Lesson 4

**Suggested next steps in order:**
1. Apply the `ado/api.ts` refactor prompt to his actual project and report back
2. Run the Lesson 4 module map exercise on his full codebase (type his chunks into the interactive tool)
3. Run Lesson 5's 5-step harness process on one real untested module
4. Quiz on Lesson 4 & 5 content (not yet done — session ended before this)

---

## Teaching notes for next agent

- Mohammed is an experienced TS developer. Skip syntax explanations. Go straight to architectural reasoning.
- He engages well with Socratic questioning — ask him to diagnose before giving the answer.
- He asks good "push back" questions (e.g. "isn't the fake a lot of work?", "should we call it `test-db.ts`?"). Reward these with honest trade-off answers.
- He learns by applying to real code immediately. Always offer to work through a concept on his actual files.
- The smell library and heuristics reference docs are his — add to them as new smells/rules emerge from real code review.
- Lessons 3 had a note count discrepancy (said "3 of 3" in the header but lessons 4 and 5 exist). Worth fixing if noticed.

---

## Suggested skills for next agent

- `/teach` — this is an active teaching workspace; use the skill to continue the session in context
- `/improve-codebase-architecture` — Mohammed has this skill; could be used on his actual project after the `ado/` refactor is done to find the next deepening opportunities
- `/code-review` — useful after Mohammed applies the agent prompt to `ado/api.ts` to verify the refactor landed correctly
- `/grill-me` — good for stress-testing his understanding of seams/adapters before moving to Lesson 4 quiz

---

## File locations quick reference

```
/Users/mohammednasir/coding/ai-architecure/
  MISSION.md
  RESOURCES.md
  NOTES.md
  session-1.md              ← this file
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
