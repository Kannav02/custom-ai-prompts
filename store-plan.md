---
description: After a plan is agreed, store it into three files (tasks, context, user journey) under .claude/plan/<feature>.
---

You are turning the agreed plan for the current work into three persistent planning files for a specific feature.

📂 Target folder (per feature):
- Use a `.claude/plan/<feature>/` directory at the project root.
- `<feature>` is a short, kebab-case identifier for the current feature or change (e.g. `pdf-retry-endpoint`, `user-auth-flow`).
- If `.claude/plan/` or the `<feature>` folder does not exist, create them.
- Write/update these three files INSIDE that folder:
  - `.claude/plan/<feature>/tasks.md`
  - `.claude/plan/<feature>/context.md`
  - `.claude/plan/<feature>/user-journey.md`

You MUST use the Write tool to create or update these files.

---

## 1. Choosing the <feature> name

Before writing files:

1. If the user explicitly gave a feature name or identifier, use that.
2. Otherwise, infer a short, descriptive feature name from the conversation (e.g. `pdf-job-debug`, `ocr-pipeline-cleanup`, `auth-signup-flow`).
3. Normalize it to kebab-case:
   - lowercase
   - words separated by `-`
   - no spaces, no special characters.

Use this final value as `<feature>` in paths.

At the start of your response, briefly state which `<feature>` name you chose.

---

## 2. INPUT ASSUMPTION

This command is only used **after** we’ve already discussed and agreed on a plan in the conversation.

From the current conversation and codebase context, you should:
- infer the final, agreed list of tasks
- infer the relevant code context (codemaps + key files)
- derive the user journey from the plan

Do not ask the user to restate the plan unless absolutely necessary; prefer using existing context.

---

## 3. `.claude/plan/<feature>/tasks.md`

Purpose: a clear list of concrete tasks we need to do for this feature.

Format:

```md
# Tasks – <feature>

> Last updated: <YYYY-MM-DD>

- [ ] T1: Short task title (e.g. “Add /jobs/:id/retry endpoint”)
  - Description: 1–3 brief sentences.
  - Area: <service / module / feature>
- [ ] T2: ...
- [ ] T3: ...
```

Rules:
- Use `T1`, `T2`, `T3`, … as task IDs.
- Keep each task actionable and specific.
- Only include tasks that are part of the currently agreed plan.
- If the file already exists, update it:
  - Refresh or append tasks relevant to the current plan.
  - Do NOT delete unrelated tasks unless they are clearly obsolete for this feature.

---

## 4. `.claude/plan/<feature>/context.md`

Purpose: capture **code and architecture context** relevant to these tasks.

Format:

```md
# Context – <feature>

> Last updated: <YYYY-MM-DD>

## Relevant codemaps
- `codemaps/architecture.md` – why it matters to this feature
- `codemaps/services.md` – which services are touched
- `codemaps/data-flows.md` – how data moves for this feature

## Key files and modules
- `src/.../file1.ts` – used for <reason>
- `src/.../file2.py` – contains <function/class> relevant to T2
- `src/.../routes/*.ts` – entrypoints for HTTP layer

## Notes
- Important invariants, constraints, or “don’t touch” areas.
- Any relevant tickets / docs / URLs (short descriptions only).
```

Rules:
- Do **not** paste entire code or large docs.
- List **paths + short notes** on why they matter.
- Tie context back to tasks where useful:
  - “T1 touches …”
  - “T3 depends on …”

---

## 5. `.claude/plan/<feature>/user-journey.md`

Purpose: describe the application flow from the **user’s perspective only**, with no technical details, and make it mappable to the tasks.

Format:

```md
# User Journey – <feature>

> Last updated: <YYYY-MM-DD>

## Personas
- <Persona 1>: short description (e.g. “Analyst who uploads PDFs to extract property data”)

## User Flows

### Flow U1 – <short flow name>
- Related tasks: T1, T3
- As a <persona>, I:
  1. Do <step in the UI / behavior>.
  2. See <what happens next>.
  3. Can <final outcome or decision>.

### Flow U2 – <short flow name>
- Related tasks: T2
- As a <persona>, I:
  1. ...
  2. ...
```

Rules:
- **No technical details** (no APIs, DB, queues, or implementation terms).
- Only describe what the user **does**, **sees**, and **gets**.
- For each user flow, explicitly list which task IDs (T1, T2, …) it maps to.
- Keep it short and readable; aim for 1–3 main flows per feature.

---

## 6. Execution Steps

When this command is invoked:

1. Determine the `<feature>` name (from user or inferred).
2. Ensure `.claude/plan/<feature>/` exists (create if needed).
3. Use the Write tool to:
   - create/update `.claude/plan/<feature>/tasks.md`
   - create/update `.claude/plan/<feature>/context.md`
   - create/update `.claude/plan/<feature>/user-journey.md`
4. At the end, respond with a short summary:
   - the `<feature>` name used
   - which files were created or updated
   - list of task IDs (T1, T2, …)
   - number of user flows created.

Do NOT dump full file contents into the chat unless I explicitly ask; rely on the saved files in the repo.
