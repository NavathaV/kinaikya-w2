---
name: review-checklist
description: Strict code-review checklist for KinAikya covering correctness, architecture, security, money handling, tests and scope creep, with severity definitions. Use when reviewing a diff or file set.
---
# Review checklist

Severity: **Blocker** (wrong behaviour, data loss, security hole, breaks architecture rule) · **Major** (likely bug, missing test for risky logic) ·
**Minor** (maintainability) · **Nit** (style; usually waved through).

## Correctness
- Off-by-one and boundary conditions (score thresholds, date ranges, month ends).
- Plausible-looking but wrong logic: re-derive the calculation yourself.
- Null/empty handling; async misuse (missing `await`, `.Result`); cancellation tokens passed through.
- Library calls: does that method/overload actually exist? Mark "verify" if unsure.

## Architecture (CLAUDE.md rules)
- Dependency direction, vertical slice folder, thin endpoints, a validator for every request record, no business logic outside services and the domain.
- No business logic in Angular components or controllers.

## Money and India
- `long` paise only; no float/double; no REAL columns. Rounding is explicit.
- Currency displayed through the shared pipe; IST display, UTC storage.

## AI and statements
- Only masked text reaches `IAiClient`; model output validated against allowed lists; no arithmetic delegated to the model.
- Import is all-or-nothing; duplicates skipped; internal transfers excluded; no endpoint deletes files or transactions; files purged after 2 months by a logged job.
- Summary text contains no product names and always carries the disclaimer and data date.

## Security
- Every service method scoped by the caller's `FamilyId` and role (look for IDOR: can family A read family B?).
- No hard-coded secrets, no secrets or PII in logs, sensitive columns encrypted.
- Inputs validated server-side; JWT policies applied.

## Tests
- New logic has tests; boundaries covered; no test that passes regardless of implementation.

## Scope
- Anything added that was not asked for (extra endpoints, packages, abstractions) = flag it.

## Output format
Issues by severity with `file:line`, problem, suggested fix. Final line: **merge / merge with follow-ups / do not merge**.
