# KinAikya — Project Memory

A household finance hub for Indian families. No bank/UPI integration: members upload statements (CSV, Excel, text PDF) from
SBI, HDFC, ICICI, Axis and DBS; a model types and categorises each transaction; a wizard captures holdings; the app shows a
transaction timeline, family vs individual views, month-on-month dashboards and a generated summary. Training app only, synthetic data.
Full product brief: `docs/BRIEF.md` (read the relevant section only — do not load the whole file into context).

## Stack
- Backend: .NET 10 Web API, Clean Architecture, DDD, vertical slices with use-case services (no mediator), FluentValidation, AutoMapper, Serilog, JWT
- DB: SQLite + EF Core (code-first migrations)
- Frontend: Angular (latest stable), Angular Material, RxJS, Signals, standalone components, PWA
- Tests: xUnit, FluentAssertions, integration tests (WebApplicationFactory)

## Layout
```
KinAikya.sln
src/KinAikya.Domain          entities, value objects, domain events (no dependencies)
src/KinAikya.Application     vertical slices: Features/<Area>/ (<Area>Service, request records, validators, DTOs)
src/KinAikya.Infrastructure  EF Core, SQLite, repositories (only if needed), external clients
src/KinAikya.Api             controllers/minimal endpoints, auth, DI wiring
src/kinaikya-web             Angular app
tests/KinAikya.UnitTests
tests/KinAikya.IntegrationTests
samples/statements          synthetic statements for 5 issuers + labels.csv (accuracy test set)
```

## Commands
- Build: `dotnet build KinAikya.sln`
- Test: `dotnet test KinAikya.sln`
- Format: `dotnet format KinAikya.sln`
- Web: `cd src/kinaikya-web && npm ci && npm start`
- Web tests: `cd src/kinaikya-web && npm test -- --watch=false`

## Architecture rules (always)
- Dependencies point inward: Api -> Application -> Domain. Infrastructure implements Application interfaces.
- Vertical slices: one folder per feature with one `<Area>Service`. No catch-all service and no mediator (ADR 0007).
- Endpoints stay thin: call the service method, map the Result. No logic in endpoints or controllers.
- Validation lives in FluentValidation validators, run by an endpoint filter.
- Money is `long` paise inside a `Money` value object. Never `double`/`float`. Never SQLite REAL for money.
- Timestamps are stored UTC; displayed in IST (`Asia/Kolkata`).
- The transaction timeline is a read model over `Transaction` rows (see the `transaction-timeline` skill). Dashboards and the summary read pre-computed monthly totals, never raw files.
- Statement files are retained 2 months then removed by a logged job; members cannot delete files or transactions. Internal transfers between family accounts are excluded from income and expense. Duplicate rows are never re-imported.
- AI: only masked text goes to a model (no names, account numbers, phone numbers, VPAs). Rules first, model only for what rules cannot settle. All AI calls go through `IAiClient`; tests use a fake. The summary cites figures from our own calculations; the model never does arithmetic. No named products, always a visible disclaimer.

## India conventions
- Display currency as `₹1,00,000` (en-IN grouping, lakh/crore). Never `$` or western grouping.
- Supported issuers: SBI, HDFC, ICICI, Axis, DBS. UPI app is inferred best-effort from the narration (PhonePe, Google Pay, Paytm, BHIM); if the narration does not show it, leave it blank.
- Financial year April–March. Accepted rules of thumb (savings 20%, emergency fund 6 months, EMIs under 40%, term cover 10–15x income, health floater at least ₹10 lakh) live in the `indian-finance-domain` skill.
- Roles: FamilyAdmin, AdultMember, Senior, Child. Seniors get a simplified, large-font view.

## Working agreement (human-in-the-loop)
- Explore -> Plan -> Implement -> Verify -> Commit. Use plan mode for anything multi-file or unfamiliar.
- Before saying "done": run build and tests and report the actual result. Say what you did NOT verify.
- Do not add features, packages or abstractions that were not requested. Flag them instead.
- Architecture decisions are the human's. Present 3 genuinely distinct options with trade-offs; do not pick.
- Never: deploy, `git push`, edit anything under `Migrations/` without explicit approval, commit secrets,
  read `.env` files. API keys come from environment variables or user-secrets only.
- A reviewer's or debugger's output is a candidate, not a verdict. Check it against the code.

## The AI team (subagents in `.claude/agents/`)
backend-dev · code-reviewer
Use them by name ("use the code-reviewer agent on this diff"). Skills in `.claude/skills/` hold the how-to. More team members arrive in later weeks.

## Session hygiene
- `/clear` between unrelated tasks. After two failed corrections on one issue, `/clear` and re-prompt sharper.
- At the end of a session, update `docs/STATUS.md`. At the start of a new one, re-read `docs/STATUS.md` (a `/carryover` command arrives in Week 5).
