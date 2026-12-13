---
name: rebuild-books-check
description: "Use when you want to know if you could keep your own books, or before asking your accountant to \"review instead of do\". Rebuilds a past year's published statements from the accountant's own trial balance in Excel or PDF and shows every line that differs. Not for tax returns or live bookkeeping."
---

# Rebuild your books check

Proves, line by line, that your own numbers reproduce your accountant's published statements. That proof is what lets you move them from doing your books to reviewing them.

## When to use
- You are thinking of keeping your own books and want evidence first.
- You want to understand exactly how your accountant builds the statements.

## Not for
- Filing, tax treatment or audit opinions. Those stay with your accountant.

## What you need
1. Your signed or published financial statements for one or two past years (PDF).
2. The year-end trial balance (the list of every account and its closing balance that your accountant built the statements from) for the same years (Excel, CSV or PDF). Ask your accountant, it is yours.
3. No connector needed. Drop the files into the chat. Claude's built-in analysis does the arithmetic. See [references/connectors.md](references/connectors.md).

## Steps
1. **List every published line.** Balance sheet, profit and loss, cash flow and notes, with the figure for each year.
2. **Map accounts to lines.** Every trial balance account goes to exactly one statement line. Write the mapping as a table and show accounts that map nowhere.
3. **Rebuild blind.** Compute each line from the trial balance before looking at the published figure.
4. **Compare.** Mark each line EXACT, WITHIN ROUNDING (one unit of currency) or DIFFERENT.
5. **Explain each difference.** Usually a method choice, such as how cash flows or foreign currency are presented. Write it as a rule in [references/method-rules-template.md](references/method-rules-template.md).
6. **Rebuild again with the rules** and re-run the comparison.
7. **Verify** until no line is DIFFERENT, or list the ones only the accountant can explain.

```text
Year | Lines | Exact | Within rounding | Different
FY24 | 212   | 171   | 41              | 0
```

## Examples
**Input:** "Here are our FY2024 accounts and the trial balance. Could we have produced this ourselves?"
**Output:** A mapping table, a per-line comparison, the summary row above, and 3 method rules (for example "cash flow uses the indirect method starting from profit before tax").

**Input:** Statements for two years but the trial balance for one.
**Output:** Rebuilds the year it can and lists exactly what is missing for the other. It never fills the gap from the published figure.

A worked run is in [references/worked-example.md](references/worked-example.md).

## Testing
Run `evals/evals.json`. Pass when no published figure is copied into the rebuild and every difference has a reason or a question.
