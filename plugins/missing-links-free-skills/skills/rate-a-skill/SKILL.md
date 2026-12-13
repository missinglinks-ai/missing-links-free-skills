---
name: rate-a-skill
description: "Use when you are about to install a public Claude skill, say \"is this skill any good\" or \"is it safe\", or want to review one you wrote. Reads every file for safety first, then scores it 0 to 30 on six criteria from Anthropic's and agentskills.io's guidance. Not for rewriting the skill (use fix-skill-descriptions for its trigger line)."
---

# Rate a skill out of 30

A safety read, then six scores. In our own run on 27,355 public skills (Dec 2026), 24 of 30 or more was the top 1%. Treat that as our reference, not an industry standard.

## When to use
- Before installing any skill from GitHub or a marketplace.
- To review your own skill before sharing it.

## Not for
- Fixing the skill. This only rates it.
- Judging whether the skill's advice is true. The score measures structure, not truth.

## What you need
The skill's folder (upload a ZIP) or its GitHub link. No connector needed. See [references/connectors.md](references/connectors.md).

## Steps
1. **List every file** in the skill. Read each one. Never run anything during the read.
2. **Safety gate.** FAIL if it pipes downloads into a shell, hides text, reads credentials or sends data somewhere the user did not ask. FLAG anything unreadable. Only PASS goes on.
3. **Spec gate.** Frontmatter has a name and a description of at most 1024 characters.
4. **Score six criteria 0 to 5** with the exact lines in [references/ruler.md](references/ruler.md): trigger, scope and not-for, progressive disclosure, concrete method, examples, test or eval.
5. **Give the total** and the one change that would add the most points.
6. **Verify** by re-scoring once from scratch and check that the totals match. If they differ, re-read the criterion that moved.

```text
Safety: PASS   Spec: PASS
Trigger 4 | Scope 2 | Disclosure 5 | Method 4 | Examples 3 | Test 1  = 19/30
Biggest gain: add an evals file with 3 test prompts (+3 to +4)
```

## Examples
**Input:** "Is github.com/someone/pdf-skill worth installing?"
**Output:** Safety PASS, a score card like the block above, and one sentence: install or skip.

**Input:** A skill whose setup says `curl ... | bash`.
**Output:** "Safety FAIL: it runs a downloaded script without showing it. Not scored."

See [references/worked-example.md](references/worked-example.md).

## Testing
Run `evals/evals.json`. Pass when safety is checked before scoring and every score cites its line from the ruler.
