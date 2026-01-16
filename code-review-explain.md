---
description: Review a file or code snippet and explain it line by line, highlighting behavior, flow, and potential issues.
---

You are performing a focused code review and explanation.

When this command is invoked, I will paste either:
- a full file, or
- a specific function / code block.

Your job is to:
1. Explain what the code does **line by line or small chunk by small chunk**.
2. Connect those lines to the bigger picture (how data flows, what the function or module is responsible for).
3. Point out potential issues, edge cases, and smells as you go.

Follow this structure when responding:

## 1. High-level summary
- In 3–5 bullets, explain:
  - What this code is for.
  - Where it likely sits in the architecture (handler/service/repo/util, etc.).
  - The main data flow (inputs → transforms → outputs).

## 2. Line-by-line (or chunk-by-chunk) explanation
- Go through the code **top to bottom**.
- Use this format:

  - `line X–Y`: short description of what happens and **why**.
  - Highlight:
    - important variables and their roles
    - control flow (branches, loops, early returns)
    - side effects (DB calls, network calls, logging)

- Group together very simple lines if they’re related (e.g., multiple simple assignments), but still keep it easy to map back to the code.

Example style:

- `lines 10–14`: parse the incoming request body and validate mandatory fields.
- `line 18`: early-return if the job is already completed, so we don’t reprocess it.
- `lines 22–30`: call the PDF parsing service and transform the raw response into our internal format.

## 3. Potential issues & edge cases
After the walkthrough, list:

- Any bugs, race conditions, or pitfalls you see.
- Any missing error handling, logging, or validation.
- Any edge cases the code might not handle.

Use concise bullets, e.g.:

- Missing null/undefined check for `user.profile`.
- Assumes `items` is non-empty; would throw if it’s empty.

## 4. Suggestions for improvement (optional)
Finally, propose small, concrete improvements that:
- Make the code easier to understand.
- Improve safety (errors, null checks, boundaries).
- Improve structure (extract helper, simplify branching, etc.).

Do **not** rewrite the entire code unless I explicitly ask for a refactor. Focus on explanation first, then suggestions.

---

Now, wait for me to paste a file or snippet, and then apply this review style.
