---
name: statement-ingestion
description: How KinAikya turns uploaded bank and card statements (CSV, Excel, text PDF; SBI, HDFC, ICICI, Axis, DBS) into typed, categorised, de-duplicated transactions — parser per issuer, type detection, category rules plus AI fallback, confidence, review queue, retention. Use for any upload, parser or classification work.
---
# Statement ingestion pipeline (BR-01 to BR-07)

```
Upload -> validate (type, size) -> store encrypted (kept 2 months) -> detect issuer + layout -> parse rows
 -> normalise (date IST, paise, Dr/Cr) -> detect type -> derive counterparty/UPI app/ref -> categorise (rules, then AI)
 -> duplicate check -> internal-transfer netting -> persist in ONE transaction -> audit log
```

## Rules that must always hold
- **All-or-nothing import**: if any structural error occurs, reject the file with a clear reason; never half-import.
- **Reject image-only PDFs** (no extractable text) and unreadable files. Password-protected PDFs: the password is used once in memory, never stored, never logged.
- **Parser per issuer** behind `IStatementParser` (`CanParse(file)` + `Parse(file)`); add a new issuer without touching the pipeline. Layouts are in `samples/statements/README.md`.
- **Duplicates**: identity key = account + date + amount + normalised narration + running balance (when present). Re-uploading a file adds zero rows; overlapping statements add only new rows.
- **Internal transfers**: a debit in one family account matched with an equal credit in another within 2 days (or narration naming the other account) is typed "account to account" and excluded from income and expense.
- **Unknown stays unknown**: leave counterparty/UPI app blank rather than guess.
- **Money** is paise `long`; parse `1,23,456.78` and `Dr/Cr` suffixes carefully; never `double`.
- **Retention**: a scheduled job removes files older than 2 months and writes an audit entry. No API or UI to delete files or transactions.
- **Correction learning (BR-06)**: a member's fix creates a rule keyed on normalised counterparty; later matching rows take it.

## Classification
1. **Rules**: clear patterns (salary credit, ATM, charges and interest, `ACH D-` EMI/SIP/premium, known merchants from an alias table).
2. **AI fallback** for the rest via `IAiClient` (see `claude-api-integration`): send **masked** narration lines in batches, ask for strict JSON `{type, counterparty, category, confidence}`, validate the JSON against the allowed lists, discard anything invalid. Never trust free text.
3. Confidence < threshold (default 0.7) goes to the review queue.
4. Measure: `samples/statements/labels.csv` gives expected type and category for every synthetic row; report accuracy per issuer. Targets: type ≥ 90%, category ≥ 85% (proposed).

## Masking before AI
Replace names, account numbers, phone numbers and VPAs with placeholders (`<NAME>`, `<ACCT>`, `<PHONE>`, `<VPA>`) before any model call; keep the merchant words. Unit-test the masker with real-shaped samples.
