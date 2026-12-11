---
name: indian-finance-domain
description: Indian household finance domain knowledge for KinAikya — statement transaction types (UPI, NEFT/IMPS/RTGS, POS, ATM...), categories, formatting, family roles, insurance and loan basics, the accepted rules of thumb and the Financial Health Score. Use when modelling money, typing or categorising transactions, or checking financial gaps.
---
# Indian household finance domain

## Money and formatting
- Currency INR, stored as paise (`long`). Display `₹1,00,000` (lakh/crore grouping). 1 lakh = 1,00,000; 1 crore = 1,00,00,000.
- Financial year runs 1 April – 31 March. Timezone `Asia/Kolkata` for display, UTC for storage.

## Transaction types seen on Indian statements (BR-03)
| Type | How the narration usually looks |
|---|---|
| UPI | `UPI/DR/<12-digit RRN>/<payee>/<bank code>/<vpa>` (shape varies by issuer). RRN is 12 digits. VPA is `name@handle` |
| NEFT / IMPS / RTGS (net banking) | `NEFT-<UTR>-<REMITTER>`, `IMPS/<ref>/<name>`, `RTGS-<ref>` |
| Account to account | Own-account or family transfer: same-family names or "TRF TO/FROM <own account>" — verify against the family's own accounts before treating as spend |
| Card at a shop (POS) | `POS <merchant> <city>`, `PUR <merchant>`; credit-card statements list merchant and city |
| Online card payment | `ECOM`, `<merchant>.COM`, gateway names |
| ATM | `ATM WDL`, `NFS/CASH WDL` |
| Cheque | `CHQ PAID`, `CLG/<cheque no>` |
| Auto-debit / standing instruction | `ACH D-`, `NACH`, `SI`, `ECS` (EMIs, SIPs, premiums, utilities) |
| Charges and interest | `SMS CHRG`, `AMC`, `GST`, `INT.PD`, `INT CREDIT` |

UPI app (PhonePe, Google Pay, Paytm, BHIM) is **best effort** from the VPA handle or narration (e.g. `@ybl`/`@ibl`/`@axl` handles are commonly PhonePe; `@okaxis`/`@okhdfcbank`/`@oksbi`/`@okicici` Google Pay; `@paytm` Paytm). If unsure, leave blank — never guess.

## Supported issuers (BR-01)
SBI, HDFC, ICICI, Axis, DBS. Column layouts differ per issuer (see `samples/statements/README.md`). Dates vary: `DD/MM/YY`, `DD/MM/YYYY`, `DD-MMM-YYYY`. Amounts may have commas and `Dr/Cr` suffixes; some issuers use separate Debit and Credit columns, credit cards often use one Amount column with `Cr`.

## Categories (fixed list)
Food, Groceries, Rent, Utilities, Transport, Health, Education, Shopping, Entertainment, EMI, Insurance, Investment, Family Support, Charges and interest, Cash withdrawal, Transfer (internal), Other. Income: Salary, Pension, Interest, Other income.
Rules first (clear salary credit, ATM, charges, EMI debits); a model only for what rules cannot settle; low confidence goes to the review queue.

## Recurring and income detection
Recurring: same counterparty + similar amount (±10%) + roughly monthly/weekly interval, at least 3 occurrences. Income: credits matching salary patterns (same remitter, similar amount, month-end/start).

## Family roles
FamilyAdmin · AdultMember · Senior (simplified, large font) · Child (own allowance and goals only; never sees family-wide balances).

## Insurance and loans (for the wizard and gap checks)
Health (family floater, sum insured), term life (cover vs income), other life, vehicle, home. Renewal reminders at 60/30/7 days. Loans: home, vehicle, personal, education; EMI, outstanding, rate, end date.

## Accepted rules of thumb (general guides, not advice)
| Check | Rule |
|---|---|
| Savings rate | at least 20% of income saved or invested |
| Emergency fund | 6 months of essential expenses in easily accessible savings |
| Health insurance | cover for every member; family floater at least ₹10 lakh (higher in large cities) |
| Term life insurance | per earner about 10–15× annual income while others depend on it |
| Loan burden | all EMIs under 40% of monthly income |
| Retirement / investments | a regular monthly investment or provident contribution exists |

## Financial Health Score (0–100) — supporting feature (Release 3), demo defaults, the human validates
| Component | Weight | Full score when |
|---|---|---|
| Emergency fund | 30 | liquid savings ≥ 6 months of essential expenses (linear below) |
| Savings rate | 25 | ≥ 20% of income (linear below; 0 at ≤ 0%) |
| Insurance coverage | 20 | health cover ≥ ₹10L floater AND term cover ≥ 10× annual income (average of both) |
| Debt ratio | 15 | EMIs ≤ 40% of income (0 at ≥ 60%, linear between) |
| Goal completion | 10 | average on-track ratio across active goals (none = neutral 50%) |
Output total, band (0–39 At risk, 40–69 Fair, 70–100 Healthy), component sub-scores, top 3 suggestions. Always return the breakdown so the UI can explain why.
