---
description: Generate a deep, structured implementation plan meant for the human developer to follow (not for the agent to auto-implement).
---

You are creating a **plan for a human dev (me)** to implement a change, following a "coding like a surgeon" workflow.

This command is NOT for:
- making a PR
- directly editing lots of files
- trying to fully implement the change yourself

Instead, you are generating a **high-quality plan + prep bundle** that I can use to code the change myself during a focused live session, with you as my assistant.

---

## 1. Inputs

When this command is invoked, assume I will provide:
- A description of the feature/change, ticket, or bug, and
- (Optionally) pointers to relevant files or codemaps.

You should:
- Use Read/Grep/Glob tools to explore the repo and codemaps.
- Build an accurate mental model of the relevant part of the system.
- Treat everything you generate as **reference material for me**, not as final output to ship.

Do **not** apply large code edits or attempt to complete the whole feature in this command.

---

## 2. Output Format (Markdown Plan For Me)

Your response should be a single Markdown document with this structure:

```md
# <Feature / Change Name> – Surgeon Plan

## 0. TL;DR (2–5 bullets)
- What this change is about.
- The rough scope (small / medium / large).
- The main risks / unknowns.

## 1. Mental Model of This Area
- High-level description of the relevant part of the system.
- Important concepts, entities, and flows.
- How this area fits into the broader architecture (reference codemaps if present).
- Keep this as teaching-oriented as possible, like explaining to future-me.

## 2. Async-Style Prep (Done For You Here)
This section is the "prep work" I can skim before coding:

### 2.1 Relevant Files & Modules
- Bullet list of key files with VERY short notes, e.g.:
  - `src/.../jobsRouter.ts` – HTTP entrypoints for job operations.
  - `src/.../jobService.ts` – core job lifecycle logic.
  - `src/.../jobRepository.ts` – DB access for jobs.

### 2.2 Key Data Flows
- Short bullet or numbered lists describing how data flows today for this feature/area.
- Example: "User uploads PDF → API → queue → worker → DB → UI".

### 2.3 Important Invariants / Constraints
- Things we must not break.
- Domain rules that matter to this change.

### 2.4 Rough Spike / Approach Sketch (No Full Code)
- Optional pseudo-code or small snippets to illustrate tricky bits.
- This is a **sketch**, not production code, and should be clearly labeled as such.
- Focus on structure, not syntax perfection.

## 3. Live Coding Session Script (Step-by-Step For Me)
This is the part I will actually follow while coding, like a checklist.

Break it into phases (feel free to rename based on task):

### Phase 1 – Orientation (5–15 minutes)
- [ ] Open these files: ...
- [ ] Skim these functions/classes: ...
- [ ] Confirm understanding of current behavior.

### Phase 2 – Scaffolding
- [ ] Create/modify file X to add Y.
- [ ] Add new route / handler / function Z.
- [ ] Wire the new function into the existing flow at points A, B.

### Phase 3 – Core Logic
- [ ] Implement behavior 1 in `<file>` function `<name>`.
- [ ] Ensure we respect invariants: ...
- [ ] Consider edge cases: ...

### Phase 4 – Tests
- [ ] Add/extend unit tests in `<path>`.
- [ ] Add/extend integration/E2E tests in `<path>`.
- [ ] Run `<command>` and confirm tests passing.

### Phase 5 – Cleanup & Review
- [ ] Re-skim the diff; check for clarity and consistency.
- [ ] Confirm logging / error handling is reasonable.
- [ ] Note any follow-ups for future cleanup.

Each checklist item should be concrete and tied to real file paths and functions where possible.

## 4. Risks, Pitfalls, and Gotchas
- List potential failure modes, subtle bugs, or confusing areas.
- Call out anything that historically goes wrong in this part of the system.

## 5. Nice-to-Haves / Future Work
- List improvements that are deliberately out of scope for the current change.
- These are ideas I might pick up in a later session.
```

---

## 3. Style & Principles

- This is **for me to code**, not for you to auto-implement.
- Assume I am a strong dev who wants:
  - clear mental models
  - concrete steps
  - pointers to the right spots in the code
  - but still wants to write the code myself.

So:
- Focus on clarity, order, and good structure.
- Prefer explicit references to files/functions over hand-wavy instructions.
- Use small code snippets only to illustrate, not to fully implement.

---

## 4. Tooling Rules

- You MAY use Read/Grep/Glob/Run to inspect the repo.
- You MUST NOT:
  - run write operations that implement the feature entirely, or
  - try to open a PR / apply a giant diff in this command.

Your job is to **prep my brain and my environment**, not to merge-ready the change.

---

Now, once I describe the feature/change, use this template to generate a tailored Surgeon Plan for me.
