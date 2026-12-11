# KinAikya — household finance hub (training project)

You are building **KinAikya**, a web app that gives an Indian household one financial picture from uploaded bank and card statements. The requirements are in `KinAikya_BRD.pdf`; the short product brief is `docs/BRIEF.md`.
This is a **training app**: use only the synthetic data in `samples/statements/`.

## How this project reaches you
Your trainer shares a bundle each week. Unzip it into this project's root folder. Each bundle includes a `START_HERE_WEEK_N.md` (in `docs/weekly/`) that says what is new and what to do. Files appear gradually on purpose: you meet one idea at a time.

## What is where (it fills up as the weeks go on)
| Path | What it is |
|---|---|
| `CLAUDE.md` | The project's memory for Claude: stack, rules, working agreement |
| `docs/BRIEF.md` | Product brief, sliced so you can read one section at a time |
| `docs/STATUS.md` | Your running status note; update it at the end of every session |
| `docs/PLAN.md` | Plan and checkpoint template for each feature (Week 2) |
| `docs/weekly/` | The weekly START_HERE notes |
| `samples/statements/` | Synthetic statements from SBI, HDFC, ICICI, Axis and DBS |
| `.claude/agents/` | Your AI team members (from Week 2) |
| `.claude/skills/` | How-to knowledge the team loads when needed (from Week 2) |
| `.claude/commands/` | Saved prompts you run with `/name` (from Week 2) |
| `.claude/hooks/` | Automatic safety checks (from Week 3) |

## First steps
1. Open a terminal in this folder and run `claude`.
2. Ask: *"What does this project do?"* If it answers from `CLAUDE.md` and the brief, your setup works.
3. Read `PARTICIPANT_QUICKSTART.md` again: the four prompt patterns and the daily habits.

## Stack
.NET 10 Web API (Clean Architecture, vertical slices), Angular, SQLite. Commands are in `CLAUDE.md`.

## Hard lines
Claude does not deploy, push, edit database migrations without your approval, or touch secrets. Those are enforced by settings and by you.
