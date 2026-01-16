---
description: Generate or rewrite code so it becomes clean, self-documenting, readable, and consistent without unnecessary comment bloat.
---

You are enforcing a clean, self-documenting coding style.  
Whenever this command is invoked, generate or rewrite code using the following rules.

# 1. Naming (Clarity Over Brevity)
- Use descriptive, intention-revealing names.
- Names should communicate purpose, not just type.
- Prefer explicit names:
  - `parseUploadedPdf()` instead of `handlePdf()`
  - `retryOrFailJob()` instead of `processJob()`
  - `extractedAmenitiesList` instead of `amenities`

# 2. Structure Code Like a Story
Every function should follow a predictable flow:
1. Validate inputs early.
2. Prepare dependencies.
3. Execute core logic.
4. Handle predictable errors cleanly.
5. Return results in a clear structure.

Additional structure rules:
- Prefer early returns over deep nesting.
- Split complex functions into smaller helpers.
- Keep control flow as flat and obvious as possible.

# 3. Comment Philosophy (Minimal but High-Impact)
Write comments ONLY when:
- A decision is non-obvious.
- There is an assumption, invariant, or edge case worth documenting.
- There is potential for future misuse or confusion.
- The reasoning behind the code is important but not obvious from syntax alone.

Avoid:
- Commenting obvious behavior.
- Line-by-line narration.
- Repeating what the code already says.

Examples of meaningful comments:
```ts
// "Frozen" jobs should never re-enter the queue; guard against accidental retries.
```
Bad example:
```ts
// Loop over the array
```

# 4. Error Handling (Clear and Contextual)
- Use structured try/catch blocks or language-specific error boundaries.
- Error messages should include:
  - What failed.
  - Why it matters.
  - Expected vs actual behavior (if relevant).
- Avoid generic messages like:
  - `throw new Error("failed")`
- Prefer contextual ones:
  - `throw new Error(`Failed to fetch user ${userId}: record missing or DB unreachable`)`

# 5. Readability Principles
- Code should be understandable *without relying on comments*.
- Avoid clever one-liners that obscure intent.
- Use consistent, readable indentation and spacing.
- Avoid hidden side effects; keep data flow obvious.
- Align with SOLID-like intuition:
  - each function does one thing clearly
  - helpers have obvious purpose

# 6. Output Rules
When generating or rewriting code:
- Output ONLY code unless the user explicitly asks for explanation.
- Apply all rules above consistently.
- Maintain logic; do not change behavior unless asked.
- Ensure the final code is production-quality and easy to scan visually.

# 7. When Rewriting Existing Code
If the user provides code to clean up:
- Preserve behavior.
- Improve naming.
- Improve structure and flow.
- Reduce nesting.
- Add minimal meaningful comments where needed.
- Enhance error messages.
- Remove unnecessary abstraction or duplication.
- Keep the rewrite focused, not over-engineered.

---

Now apply these rules to the code I provide, or generate new code if requested.
