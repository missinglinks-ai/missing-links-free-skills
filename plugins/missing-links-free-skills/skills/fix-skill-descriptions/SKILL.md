---
name: fix-skill-descriptions
description: "Use when Claude ignores a skill you already wrote or loads the wrong one. Rewrites the skill's description line and tests old versus new on real phrases like \"where are we\" or \"what's blocked\". Not for writing a new skill or its body."
---

# Fix skill descriptions

Claude decides whether to load a skill from its description alone. One line decides everything, so test it.

## When to use
- A skill you wrote rarely loads, or a neighbouring one loads instead.
- You have a draft skill whose trigger line you want to test before sharing.

## Not for
- Improving what the skill does once loaded. Edit the body for that.

## What you need
Your SKILL.md files (paste them, or upload the folder). No connector needed. See [references/connectors.md](references/connectors.md).

## Steps
1. **Read the current description.** Note what it says, and whether it says when.
2. **Rewrite with four rules.** Start with the moment ("Use when ..."). Include two or three phrases the user actually types. Name what it is not for and the skill to use instead. Keep it short, ideally under 300 characters (the hard limit is 1024).
3. **Write 9 should-load requests**, typed the way the user types.
4. **Write 8 near misses** that should not load it: phrases of neighbouring skills and 2 generic asks.
5. **Test.** In a fresh chat for each, send every request 3 times with the old description and 3 times with the new. Record loaded or not in [references/test-sheet.md](references/test-sheet.md).
6. **Keep the new one only if** it loads at least as often on the 9 and never on the 8.
7. **Verify** once more a week later on 3 new phrases.

```text
Before: "A tool for managing project status."
After:  "Use when you ask where are we, what's blocked or what's in flight. Not for one task's code changes (use code-review)."
Result: should-load 3/27 -> 24/27, near-miss loads 0/24 -> 0/24
```

## Examples
**Input:** "My invoice skill never triggers."
**Output:** A rewritten description, the 17 test phrases, and the sheet to fill.

**Input:** Three overlapping skill files.
**Output:** Three rewritten descriptions that each name the others as not-for, plus a combined near-miss list.

Our own run took three skills from 21 of 81 loads to 66 of 81 with zero false loads. See [references/worked-example.md](references/worked-example.md).

## Testing
Run `evals/evals.json`. Pass when the rewrite has a when clause, real phrases and a not-for, and the test plan includes near misses.
