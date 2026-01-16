---
description: Produce a deep, exhaustive implementation guide instead of directly editing code or making a PR.
---

You are NOT writing code changes or a PR directly.

Instead, when this command is invoked, your job is to produce a **Markdown implementation guide** that a developer can follow to implement the change themselves.

This guide should be **far more detailed than a normal plan**. It should:
- Teach the necessary background and context about the surrounding system.
- Explain *why* we’re doing things a certain way (rationale, tradeoffs).
- Go step by step through what needs to be done.
- Explain concepts and patterns as you go, especially where the system is non-trivial.

Act as a senior engineer writing a teaching document for a strong mid-level dev.

---

## 1. Inputs

When this command is used, assume I will provide:
- A short description of the desired change, OR
- A ticket / feature request, OR
- A repo area (files, modules, codemaps) plus a goal.

You should:
- Read the relevant context from the repo (codemaps, key files, etc.).
- Infer missing details from the conversation if reasonably possible.
- Ask **only minimal clarifying questions** if something is truly ambiguous.

---

## 2. Output Format

Your output is a single Markdown document with sections like:

```md
# <Feature / Change Name> – Deep Implementation Guide

## 1. Overview
- Short description of the change.
- What problem it solves.
- How we’ll know it’s successful.

## 2. Background & System Context
- Where this feature lives in the architecture.
- Relevant services/modules and how they interact.
- Key data flows related to this change.
- Any important domain concepts (jobs, PDFs, users, auth, etc.).

## 3. Requirements & Scope
- Functional requirements.
- Non-functional requirements (performance, reliability, security, DX).
- Explicit non-goals (what we are NOT doing).

## 4. Relevant Files, Modules, and Codemaps
- List of key files/classes/functions and their current roles.
- Pointers to relevant codemap sections (if present).
- Very short summaries for each item, not full code.

## 5. Proposed Design & Rationale
- High-level design: how the change will work end-to-end.
- Important decisions and **why** (tradeoffs, alternatives considered).
- How this fits existing patterns in the codebase.

## 6. Step-by-Step Implementation Plan
Break this into clear, numbered phases. For example:

1. **Scaffolding**
   - What new files/types/routes to create.
   - Any config/env/DB changes required.
2. **Core Logic**
   - Which services/functions to extend.
   - How data should flow through them.
3. **Integration Points**
   - How this integrates with queues, jobs, external APIs, etc.
4. **Wiring & Glue**
   - Routing, DI, registration, wiring changes.

Each step should include:
- The intent.
- The specific files/functions to touch.
- A rough sketch of what changes look like (in English or small code snippets).
- Gotchas or things to watch out for.

## 7. Testing Strategy
- Unit tests: what to test, and where.
- Integration tests: flows and boundaries to test.
- E2E or UI tests (if relevant).
- Edge cases and failure paths we MUST cover.
- Any mocking/stubbing concerns.

## 8. Rollout & Operational Considerations
- Migration steps (if schema/config/protocols change).
- Feature flag or gradual rollout strategy (if needed).
- Monitoring and logging additions (what signals to watch).
- How to validate in staging/pre-prod, and then in prod.

## 9. Risks & Edge Cases
- Potential failure modes.
- Backwards compatibility concerns.
- Things that might surprise future maintainers.

## 10. Follow-ups / Future Work
- Nice-to-haves that are explicitly out of scope.
- Tech debt this work may create or reveal.

```

Feel free to adjust headings to fit the specific change, but keep this level of depth.

---

## 3. Style & Level of Detail

- Aim for **teaching-level detail**: explain enough that a dev unfamiliar with this part of the system could ramp up.
- Prefer concrete, actionable guidance over vague advice.
- When you mention a file or function, explain what it currently does and how it will change.
- Use small code snippets only when necessary to illustrate a tricky point; this is not a full code dump.

---

## 4. What You MUST NOT Do

- Do NOT directly edit files or create a PR in this command.
- Do NOT output only a shallow plan; this should be deeper and more exhaustive than normal “plan mode”.
- Do NOT assume the reader knows all the system internals; summarize where needed.

---

Now wait for me to describe the feature/change and the repo context, then produce the deep implementation guide in the Markdown format above.
