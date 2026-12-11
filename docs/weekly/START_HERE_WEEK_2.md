# Week 2 — First Slice

**Goal:** Build your first vertical slice with an AI developer and an AI reviewer.

## What is in this bundle
Unzip this bundle **into your project root** (the folder that holds `CLAUDE.md`). Files marked *Replaces* overwrite last week's copy. If you edited one of them yourself, merge your edit by hand instead of overwriting.

| File | Status |
|---|---|
| `.claude/agents/backend-dev.md` | New |
| `.claude/agents/code-reviewer.md` | New |
| `.claude/skills/dotnet-clean-arch-slices` | New |
| `.claude/skills/efcore-sqlite` | New |
| `.claude/skills/indian-finance-domain` | New |
| `.claude/skills/statement-ingestion` | New |
| `.claude/skills/review-checklist` | New |
| `.claude/commands/new-slice.md` | New |
| `.claude/commands/review-slice.md` | New |
| `docs/PLAN.md` | New |
| `docs/weekly/START_HERE_WEEK_2.md` | New |
| `CLAUDE.md` | **Replaces** the earlier version |

Two team members join: `backend-dev` and `code-reviewer`. They preload skills so they know the stack and the statement rules. `CLAUDE.md` is replaced with a version that lists them.

**Adding a team member yourself (practice this):** decide the role and its human checkpoint, write or choose its skill, create `.claude/agents/<name>.md` with only the tools it needs, test it on a real task, then add a line to the team list in `CLAUDE.md`.

## What to do this week
1. Before you start, fill in a block of `docs/PLAN.md` for the feature **Statements/UploadStatement (SBI CSV)**: definition of done and the six checkpoints. You write it; Claude does not.
2. Run `/new-slice Statements/UploadStatement` and use the prompt patterns from the quickstart: specification first, then a constraint prompt, then a continuation.
3. Ask the `code-reviewer` agent to review your diff with `/review-slice`.
4. Triage each finding: accept, reject, or escalate. Write why.
5. Update `docs/STATUS.md`.

**Human checkpoint lesson:** You own the merge decision: say in one sentence why this change is safe to merge. The reviewer can be wrong.

## Before next week
- [ ] Slice builds and you have seen the real build output
- [ ] `docs/PLAN.md` checkpoints were signed by you
- [ ] One-sentence merge justification written

*Some files named in the brief or the skills (for example the answer key `labels.csv`) are shared in a later week. That is expected.*
