---
name: bank-match-check
description: "Use when bank reconciliation is eating your time in Xero or QuickBooks, or you want to know if it could run automatically. Matches every bank line in a CSV to your ledger export, flags what does not match, and times the run. Not for posting entries into your accounting app."
---

# Bank match check

Shows in minutes how many of your bank lines can be matched automatically, and which ones really need a person.

## When to use
- Month end is slow because someone clicks through bank lines one by one.
- You are deciding whether to move to a ledger with a proper API.

## Not for
- Writing into your books. This is a read-only test on exports.

## What you need
1. Bank statement lines for one or two months (CSV).
2. Your ledger's transactions for the same months (CSV export from Xero, QuickBooks or similar).
3. No connector needed. Drop both files in the chat. See [references/connectors.md](references/connectors.md) for optional connectors.

## Steps
1. **Load both files.** Show the column names and 3 sample rows of each. Ask before guessing a column.
2. **Normalise.** Same date format, amounts as signed numbers, one currency per pass.
3. **Match in three passes.** Exact amount and same date. Then exact amount within 3 days. Then one bank line to several ledger lines that sum to it.
4. **Never force a match.** Anything with two possible partners is AMBIGUOUS.
5. **Report** using [references/report-template.md](references/report-template.md): matched, ambiguous, unmatched both ways, and the run time.
6. **Verify both sides.** The bank file must add up from opening to closing balance. Then the ledger's bank account balance at month end, plus unmatched bank lines, minus unmatched ledger lines, must equal the statement closing balance. On failure, re-run step 2 and check signs.

```python
import pandas as pd
bank = pd.read_csv("bank.csv", parse_dates=["date"])
ledger = pd.read_csv("ledger.csv", parse_dates=["date"])
# pass 1: exact amount, same date
p1 = bank.merge(ledger, on=["date", "amount"])
# pass 2: exact amount, dates within 3 days, only rows not matched in pass 1
# pass 3: one bank line equals the sum of 2 to 5 unmatched ledger lines within 7 days
```

## Examples
**Input:** "Here are October and November bank lines and our Xero transactions."
**Output:** "37 of 37 lines matched (34 exact, 3 within 3 days). Closing balance agrees to the cent. Run time 6 seconds."

**Input:** A bank CSV with 120 lines and a ledger missing one week.
**Output:** "98 matched, 4 ambiguous, 18 unmatched, all from 14 to 20 Nov. Your ledger export looks short for that week."

More in [references/worked-example.md](references/worked-example.md).

## Testing
Run `evals/evals.json`. Pass when no ambiguous line is auto-matched and the closing balance check is shown.
