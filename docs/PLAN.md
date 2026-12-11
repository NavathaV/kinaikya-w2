# Project plan and HITL checkpoints

Write this BEFORE starting a feature (orchestration, not reacting). Copy the block per feature.

## Feature: <name>        Owner (human): <name>        Date: <YYYY-MM-DD>

### Definition of done
- [ ] Acceptance criteria in `docs/specs/<feature>.md` all met
- [ ] Build + tests green (real output seen by the human)
- [ ] Reviewed by code-reviewer AND by a human
- [ ] ADR written for any architecture decision
- [ ] `docs/STATUS.md` updated

### Checkpoints (human gate — AI stops and waits)
| # | After | Human checks | Approved (initials/date) |
|---|---|---|---|
| 1 | Requirements breakdown | Does the task list make sense? Are blocking questions answered? | |
| 2 | Design options (if needed) | Choose one, say why in one sentence | |
| 3 | First working implementation, before tests | Does it match the spec? Any scope creep? | |
| 4 | Tests generated | Spot-check a sample against the quality threshold | |
| 5 | Before merge | Can I explain every line? Reviewer findings triaged | |
| 6 | Before deploy | Human approves AND triggers the deploy | |

### Task board
| Task | Role | Needs human decision? | Status |
|---|---|---|---|
| | | | |
