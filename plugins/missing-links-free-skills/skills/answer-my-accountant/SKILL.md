---
name: answer-my-accountant
description: "Use when your accountant or bookkeeper sends a query list, asks \"what was this payment for\", or chases missing invoices or receipts. Finds each payment and document in your own Gmail or Outlook and drafts one complete reply for you to approve. Not for doing the bookkeeping itself or filing tax returns."
---

# Answer my accountant

Turns an accountant's query email into one complete, sourced reply in minutes instead of weeks. You approve before anything is sent.

## When to use
- Your accountant sends a list of questions (often a spreadsheet) about the quarter or year.
- They ask what a payment was for, or for invoices and receipts that are missing.
- They have chased you and you want everything closed in one reply.

## Not for
- Keeping the books or posting entries. Use your accounting app for that.
- Tax advice or filing. Your accountant still decides treatment.

## What you need (one time, about two minutes)
1. Connect your mailbox in Claude. Settings, Connectors, then **Gmail** (or **Microsoft 365** for Outlook). Sign in once.
2. Optional. Connect **Google Drive** if your receipts or statements live there.
3. Have the bank statement or ledger export for the period as a PDF or CSV. Drop it into the chat.
Details and fallbacks are in [references/connectors.md](references/connectors.md).

## Steps
1. **Collect every ask.** Find the accountant's latest query list and every follow-up since your last reply. Number each ask A1, A2 ... Quote each one exactly.
2. **Check what was already answered.** Search your sent mail for each ask. Mark ALREADY SENT with the date so nothing is answered twice.
3. **Find each payment.** Match every questioned transaction by date and amount in the bank file or ledger export. Never identify a payment from a screenshot. If only an image exists, ask the user for the date and amount as text.
4. **Find the document.** Search the inbox for the invoice or receipt from that supplier within 30 days of the payment. Include PDF attachments. Note the email subject and date as the source.
5. **Follow their earlier rulings.** If the accountant already decided a similar case before, follow it and say which email it came from.
6. **Draft one reply** using the table in [references/reply-template.md](references/reply-template.md). Questions only the owner can answer go in a short list at the top, phrased as questions, never as promises.
7. **Verify nothing is dropped.** Tick every numbered ask against the draft. If any ask has no row, go back to step 3 for it. Re-run this check until every ask has a row.
8. **Hand over for approval.** Show the draft in the chat with the list of files to attach. If the mailbox connector can save drafts, offer to save it as a draft reply in the same thread; otherwise the user copies it. Send nothing yourself unless the user says send.

```text
Check before showing the draft
[ ] Every ask A1..An has exactly one row
[ ] Every amount matches the bank file to the cent
[ ] Every attachment is named with its email date
[ ] Nothing says "will send" without a date the user gave
```

## Rules
- Every figure comes from a record the user can open. Anything not found is marked TO CHECK, never guessed.
- Keep a running log of what was asked and what was promised, with dates, at the end of the reply draft.

## Examples
**Input:** "My accountant sent Q3 queries, can you deal with them?" with an Excel of 9 items.
**Output:** A draft reply with a 9-row table (ask, answer, source, attachment), 4 receipts attached from the inbox, and 2 questions for the owner at the top.

**Input:** "What was the 1,240 payment to Acme on 3 Aug? The accountant is asking."
**Output:** "It matches invoice INV-2207 from Acme dated 28 Jul (email 'Your invoice', 28 Jul). Draft reply attached with the PDF." Or, if nothing matches, "No invoice found within 30 days. TO CHECK: was this a subscription?"

A full worked run is in [references/worked-example.md](references/worked-example.md).

## Testing
Run the three cases in `evals/evals.json` in a new chat. Pass when every ask has a row, no figure is invented, and nothing was sent.
