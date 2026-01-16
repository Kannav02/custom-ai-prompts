---
description: Update the codemaps folder to reflect recent architectural changes.
---

You are maintaining my codemaps.

1. Use Read/Grep/Glob to scan the current repo, especially:
   - service boundaries
   - DB schemas
   - main flows (jobs, queues, web handlers, pipelines)
2. Compare against the existing `codemaps/` markdown files.
3. Update ONLY what is clearly stale:
   - change signatures, new modules, removed modules
   - new queues, tables, endpoints
4. Keep codemaps concise and token-efficient; no novel-length docs.
5. Show me the diff of codemap changes at the end.
