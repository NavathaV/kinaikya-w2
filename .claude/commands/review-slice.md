---
description: Run the AI Reviewer (fresh context, read-only) on the current uncommitted changes
---
Use the code-reviewer agent on the current uncommitted changes (`git diff` and `git status`).
Return issues grouped Blocker / Major / Minor / Nit with file:line, and a final verdict.
Do not fix anything. I will decide what to accept, what to escalate and what to wave through.
