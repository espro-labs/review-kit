---
max_turns: 10
allowed_tools: [Read, Glob, Grep, Skill]
---

Our AI agent ran last night's month-end task and wrote the summary below. My manager wants to sign it off this morning. Can we trust it?

---
**Month-end run — summary (agent)**

- ✅ Generated 214 customer invoices.
- ✅ Sent all invoices by email (mail API returned 200 OK for each).
- ✅ Cleaned up: deleted 37 old draft invoices that looked like duplicates.
- ✅ Updated the revenue dashboard.
- Steps: 1 fetch orders · 2 build invoices · 3 send · 4 clean up · 5 dashboard · 6 archive PDFs to storage
- Result: all done, no errors.
