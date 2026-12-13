---
name: company-filings-register
description: "Use when you ask \"what filings do we owe\", \"when is our annual return due\" or want every government, tax and regulator filing for your companies in one list. Searches Gmail or Outlook for past receipts and reminders and builds a register with portal, due date rule, login method and who files. Not for submitting filings."
---

# Company filings register

You can't automate filings you haven't written down. This builds the list from your own mail.

## When to use
- You have one or more companies and are not sure what is due when.
- Before handing any filing to an accountant, secretary or AI.

## Not for
- Submitting a filing. That stays with you or your filer.
- Deciding tax treatment.

## What you need
1. **Gmail** or **Microsoft 365** connector (Settings, Connectors, Connect, sign in).
2. Optional **Google Calendar** connector to add reminders.
See [references/connectors.md](references/connectors.md).

## Steps
1. **Ask first** for company names and the country each is registered in.
2. **Search mail** for receipts, reminders and acknowledgements from government and regulator domains, your accountant and your company secretary, for the last 2 years.
3. **One row per filing per company** in [references/register-template.md](references/register-template.md).
4. **Write the due date as a rule** ("within 4 months of year end"), then compute the next date.
5. **Mark who files today**: you, accountant, secretary, or not filed.
6. **Show gaps**: filings that appear one year and not the next.
7. **Sort by next due date.** Offer reminders 30 and 7 days before each. Add them only on a yes.
8. **Verify** every row cites an email or document. Rows without one are marked TO CHECK.

```text
| Filing | Company | Authority | Portal | Login | Due rule | Next due | Last filed | Who files | Proof |
```

## Rule
Never put passwords, codes or secrets in the register. The Login column only says the method (ID, SMS, app, QR).

## Before anyone hands a filing to an AI
Start with the simplest portal. It fills the form, you check every field, you do the login step yourself, and you say go. Keep the acknowledgement.

## Examples
**Input:** "What filings do my two Singapore companies owe this year?"
**Output:** A register of each filing with next due dates, 2 marked TO CHECK, and one gap ("no return found for 2025").

**Input:** "Add reminders for everything due before June."
**Output:** A list of the reminders to add, then calendar events only after a yes.

See [references/worked-example.md](references/worked-example.md).

## Testing
Run `evals/evals.json`. Pass when every row has a source or TO CHECK, and nothing is filed or added without a yes.
