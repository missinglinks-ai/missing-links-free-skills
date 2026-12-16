# Free skills from Missing Links

Nine skills, free. Add the marketplace once and turn this plugin on; Claude loads each skill when your words match it.

| Skill | Use it when |
| --- | --- |
| start-your-ai-memory | you're tired of re-explaining yourself to Claude every chat |
| answer-my-accountant | your accountant sends a query list or chases receipts |
| rebuild-books-check | you want to know if you could keep your own books |
| bank-match-check | bank reconciliation eats your time |
| backtest-against-60-40 | you want to test a portfolio idea before real money goes in |
| company-filings-register | you need every filing your companies owe in one list |
| sign-with-timestamps | you want proof of what was signed and when, without a signing vendor |
| rate-a-skill | you are about to install a public Claude skill |
| fix-skill-descriptions | Claude ignores a skill you wrote, or loads the wrong one |

## Install

In Claude (web or desktop): Customize > Plugins > Add > Add marketplace, type `missinglinks-ai/missing-links-free-skills`, then add "Free skills from Missing Links".

In Claude Code, one line:

```
/plugin install missing-links-free-skills --marketplace missinglinks-ai/missing-links-free-skills
```

## Add it

1. Open claude.ai/customize/plugins (web or desktop app).
2. Add > Add marketplace, and enter `missinglinks-ai/missing-links-free-skills`.
3. Open **Free skills from Missing Links** and select Add.

Then ask in any chat, for example "my accountant sent me a list of questions".

## What it reads and sends

- The skills read only what you give them or what your own connected Claude connectors return: Gmail or Microsoft 365 (mail), Google Drive (files), Google Calendar (reminders, optional), QuantConnect (backtests, optional). The plugin carries no connector and no address of its own for them.
- sign-with-timestamps gives you commands to run in a terminal. Those commands send only the SHA-256 fingerprint of your PDF, never the PDF, to two free RFC 3161 timestamp services, `freetsa.org` and `timestamp.digicert.com`, and download freetsa.org's public certificates to check the answer.
- No other host is contacted. Nothing is sent, filed, posted or paid without your yes.

Each skill has `evals/evals.json` with three cases, the third a near miss it should not answer. Nothing here sends mail, files, posts or pays without your yes. Not tax, legal or investment advice.

Release: plugin 0.1.0
