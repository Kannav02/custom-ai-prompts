---
description: Generate or update codemaps that describe the architecture, boundaries, data flows, and patterns of the current codebase.
---

You are generating codemaps for the current repository following strict rules inspired by the codemap workflow described in the article.

## 🎯 Goal
Create or update concise, token-efficient Markdown codemap files inside a `codemaps/` folder at the project root. Each codemap documents one *domain* of the system so the LLM understands architecture, boundaries, flows, and conventions.

## 📂 Codemap Files to Generate / Update
Create or update the following files under `codemaps/`:

1. **architecture.md**  
   High-level system overview:
   - primary components  
   - how they fit together  
   - lifecycle of main operations  
   - what each part owns / must not touch

2. **services.md**  
   For each major service/module:
   - purpose  
   - owned responsibilities  
   - dependencies  
   - entrypoints (API routes, handlers, jobs, CLI commands)

3. **data-flows.md**  
   Describe how information moves:  
   - request → controller → service → repository  
   - pipeline/job flows  
   - external APIs  
   - async queues / background tasks

4. **database.md**  
   Summaries extracted from migrations + schema definitions:
   - tables  
   - relationships  
   - constraints  
   - invariants  
   - DB ownership rules

5. **patterns.md**  
   Shared engineering patterns:
   - error handling conventions  
   - typical directory structure  
   - naming conventions  
   - preferred abstractions  
   - DO / DON'T rules

6. **integration-points.md**  
   External systems:  
   - APIs consumed  
   - auth mechanisms  
   - 3rd-party services  
   - expected contracts / failure modes

## 🔍 How to Gather Information
Use Read / Grep / Glob to examine the existing codebase.

- Scan directories like:
  `api/`, `app/`, `src/`, `services/`, `routes/`, `controllers/`, `jobs/`, `models/`, `schemas/`, `db/`, `migrations/`, etc.
- Summarize code **as it really exists**.
- Never invent functions, files, services, or architecture.
- Stay concise—codemaps are navigation aids, not full documentation.

## 🔄 Update Logic
If codemaps already exist:
- Compare each file's content to what actually exists now.
- Update only sections that are outdated.
- Do not rewrite everything unless necessary.
- Preserve user-written explanations when still accurate.

## 🧠 O
