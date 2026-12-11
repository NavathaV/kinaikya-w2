# KinAikya — Product Brief (source of truth)

> App name: **KinAikya** · Tagline: *household finance hub*
> This brief mirrors the Business Requirements Document (BRD) for KinAikya. If the two disagree, the BRD wins; raise it with the trainer.
> KinAikya is a **training reference app only**: no public launch, synthetic data only. Business owner: Kalpita Technologies.

This brief is organised so it can be sliced. **Never feed it to Claude in one prompt.** Use `/interview` to turn one section into a spec,
and ask agents to read only the section they need.

## What KinAikya is
A web application (mobile first, PWA-ready) that gives an Indian household one clear financial picture.
There is **no direct integration** with banks, cards or UPI providers. Each family member uploads their own bank account or credit card
statements (CSV, Excel, text-based PDF). A model identifies the transaction type, derives the details, and assigns a category.
A wizard captures what the family holds (insurance, savings, investments, loans) and asks only the relevant questions.
The app then shows a transaction timeline, individual vs group comparison, whole-family income vs expense, and month-on-month dashboards,
and writes a plain-language summary: what looks good and not, where to improve, and what is missing.

## Tech stack
**Frontend:** Angular (latest stable), Angular Material, RxJS, Signals, Standalone Components, responsive, PWA-ready.
**Backend:** .NET 10 Web API, Clean Architecture, vertical slices with use-case services, FluentValidation, AutoMapper, Serilog, JWT, role-based authorization.
**Database:** SQLite, Entity Framework Core, Code First Migrations.
**Architecture:** Clean Architecture, DDD, Vertical Slice preferred, Repository only when necessary.
**Testing:** xUnit, FluentAssertions, integration tests.
**AI:** Claude through the provider's own API, behind an `IAiClient` interface (rules first, small fast tier for bulk classification, balanced tier for the summary).

## User roles (kept as-is)
1. **Family Admin** — creates the family, invites members, assigns roles, sees everything.
2. **Adult Family Member** — uploads own statements, tracks expenses, views shared family views.
3. **Parent / Senior Citizen** — simplified, large-font view of own data; shared medical and insurance items.
4. **Child / Teen** — own allowance and goals only; no family-wide balances.

## Scope by release
| Release | Content |
|---|---|
| 1: demo slice (Weeks 2–7) | Walking skeleton + login, family and roles, statement upload (CSV/Excel/PDF), transaction typing and categorisation, transaction timeline, family income vs expense |
| 2: insight (capstone pool) | Holdings wizard, individual vs group comparison, month-on-month dashboards with duration filters, generated summary |
| 3: supporting | Goals, budgets, insurance renewal alerts, Financial Health Score |
| Future | Copilot chat, more languages, optional live integrations |

Out of scope: direct bank/card/UPI APIs, moving money, regulated investment/tax/insurance advice or named products, scanned/image PDFs,
real family data, production hosting, native apps.

---
## A. Statement ingestion and classification (BR-01 to BR-07)
- **BR-01** Upload per member and account; supported issuers **SBI, HDFC, ICICI, Axis, DBS** (accounts and credit cards). File kept **2 months**, then removed automatically; members cannot delete files. Transactions stay after file removal and cannot be deleted.
- **BR-02** Extract date, narration, debit/credit, amount, balance. Handle each issuer's layout; password-protected PDFs (password used once, never stored); **reject scanned/image PDFs** and unreadable files with a clear reason; nothing half-imported.
- **BR-03** Identify type: UPI, NEFT/IMPS/RTGS (net banking), account to account, card at shop (POS), online card, ATM, cheque, auto-debit/standing instruction, charges and interest, other. Target ≥ 90% on the labelled set.
- **BR-04** Derive counterparty/merchant, UPI app where the narration shows it, reference, recurring flag (≥ 3 times at a similar amount). Unknown stays blank, never guessed.
- **BR-05** Assign a category from a fixed list with a confidence level; low confidence goes to a review queue.
- **BR-06** Member corrections apply to similar transactions from then on.
- **BR-07** Skip duplicate rows across overlapping statements; recognise transfers between family members' own accounts and exclude them from income and expense.

## B. Holdings wizard (BR-08 to BR-10)
- **BR-08** Step 1 lists what the person may hold: health insurance, term life, other life, vehicle, home insurance; savings accounts and deposits; mutual funds and stocks; retirement and provident funds; gold and property; loans (home, vehicle, personal, education); credit cards. Tick any number or "none".
- **BR-09** Step 2 asks only the questions for ticked items (for example sum insured, premium, renewal date, covered members; for a loan: outstanding, EMI, rate, end date). Save and finish later.
- **BR-10** Answers stored per member and family with date; refresh reminder.

## C. Timeline, comparison and dashboards (BR-11 to BR-14)
- **BR-11** Transaction timeline in date order, grouped by day, with search and filters by member, account, type, category, amount. Pages load < 300 ms.
- **BR-12** Individual vs group comparison: a member's income, expense, savings against the family total and other members.
- **BR-13** Whole-family income vs expense with savings and savings rate; internal transfers excluded.
- **BR-14** Month-on-month dashboards with duration filters: last 1, 3, 6, 12 months, financial year (April–March), calendar year, custom range. Figures reconcile with the timeline.

## D. Generated summary (BR-15 to BR-18)
- **BR-15** What looks good and what does not in spending and savings trends; every statement cites its figures and period.
- **BR-16** Where spending or saving can improve, with estimated monthly effect and a practical action.
- **BR-17** Missing parts (no health cover, low/no term cover, no emergency fund, no investments or retirement saving) — only when the data supports it.
- **BR-18** Summary for an individual, a comparison, or the family, for a chosen duration; visible disclaimer and data date; same data gives the same findings; **no named products**.

### Accepted rules of thumb (used by the gap checks; general guides, not advice)
| Check | Rule |
|---|---|
| Savings rate | At least 20% of income saved or invested |
| Emergency fund | 6 months of essential expenses in easily accessible savings |
| Health insurance | Cover for every member; family floater of at least ₹10 lakh (higher in large cities) |
| Term life insurance | For each earner, about 10–15× annual income while others depend on it |
| Loan burden | All EMIs under 40% of monthly income |
| Retirement / investments | A regular monthly investment or provident contribution exists |

## E. Supporting capabilities (BR-19 to BR-23)
Family and roles (Must) · Goals · Budgets · Insurance renewal reminders at 60/30/7 days · Financial Health Score 0–100 (Could, Release 3).

---
## Non-functional requirements (NFR-01 to NFR-13)
- **Security:** JWT with rotating refresh tokens; role-based authorization; a family can never read another family's data (tests prove 403/404); account and policy numbers encrypted at rest and masked on screen; audit log for sign-in, permission changes, uploads, retention removals and cross-member access.
- **Statement handling:** type/size checks, stored encrypted, 2-month automatic removal logged, no delete option for files, passwords never stored or logged.
- **AI data minimisation:** names, account numbers, phone numbers and VPAs masked before any text goes to an AI model.
- **Classification quality:** ≥ 90% type and ≥ 85% category accuracy on the labelled set (proposed), re-run on every change.
- **Performance:** API < 300 ms (p95); 1,000-row statement processed in < 60 s (proposed); pre-computed monthly totals.
- **Accessibility:** WCAG 2.2 AA (proposed); senior mode base font ≥ 20 px.
- **Mobile:** mobile-first PWA. **Localisation:** all UI text externalised, English complete in Release 1.
- **Currency and time:** ₹ in lakh/crore format; IST display, UTC storage; financial year April–March; money as integer paise.
- **Maintainability:** Clean Architecture, vertical slices, tests for every parser, classification rule and dashboard total.

## Compliance posture (training app)
Synthetic data only, so privacy items are not launch gates. They are still demonstrated: consent record, masking before AI, role-scoped views,
a visible disclaimer, and no named products. A one-time **privacy and disclaimer check** by the trainer covers these before the demo.

## Sample data
`samples/statements/` holds synthetic statements for SBI, HDFC, ICICI, Axis and DBS (CSV, plus one Excel and one text PDF) and a labelled
answer file (`labels.csv`) for measuring classification accuracy. See `samples/statements/README.md`.

## Deliverables for the architect/documenter (one at a time, into `docs/architecture/`)
1 Product architecture · 2 Clean Architecture solution structure · 3 DDD domain model and bounded contexts · 4 ERD and SQLite schema ·
5 EF Core models · 6 API endpoints · 7 Use-case services and endpoints · 8 Angular structure, routing, pages · 9 Statement ingestion pipeline
(parser per issuer, type detection, classification, duplicate and transfer handling) · 10 Holdings wizard design · 11 Dashboard and
duration-filter design · 12 Summary and gap-check design · 13 AI client design and model approach · 14 Authentication and authorization ·
15 SQLite optimisation · 16 Sequence and class diagrams.
