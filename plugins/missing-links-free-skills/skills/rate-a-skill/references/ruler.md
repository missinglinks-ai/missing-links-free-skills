# The six-criteria ruler (1 Dec 2026)
Sources: agentskills.io specification and guides, Anthropic skill authoring best practices and engineering post, anthropics/skills skill-creator, obra/superpowers writing-skills.

## Gate before scoring (not scored)
- The safety verdict is **PASS**. FLAG and FAIL never rank.
- S1 minimum: YAML frontmatter is present, with `name` and `description` both present, and `description` is at most 1024 characters (S1: "Max 1024 characters. Non-empty."). A skill that fails is not scored.

## C1. Precise trigger description (0–5)
Cited: S1 "Describes what the skill does and when to use it… include specific keywords" (description field); S2 "Writing effective descriptions": "include both what the Skill does and when to use it", "Always write in third person", avoid "Helps with documents"; S6 l.28 "a few sentences… hard limit of 1024"; S8 l.67 "primary triggering mechanism"; S9 l.95 "starting with 'Use when…'".
- **5**: description 80–1024 chars, with a when-to-use clause , at least 3 specific trigger terms (`desc_triggers`: quoted phrases, file extensions, product names or acronyms), and not first person.
- **4**: a when clause, 40–1024 chars, at least 1 trigger term, not first person.
- **3**: a when clause; or at least 3 trigger terms and at least 80 chars.
- **2**: a what-only description, specific (at least 6 words, not vague), with no when clause.
- **1**: vague (under 6 words, or "helps with…"), or first person ("I can…"), even if otherwise fine.
- **0**: no description, or no frontmatter.

## C2. Scope and "not for" lines (0–5)
Cited: S5 l.82 "Design coherent units… scoped too broadly become hard to activate precisely"; S6 l.56 near-miss negatives and l.156 "Add specificity about what the skill does *not* do, or clarify the boundary between this skill and adjacent capabilities"; S9 l.218 "Counter-examples: Do they know when NOT to apply?"; S3 security: operations that "don't match the Skill's stated purpose".
- **5**: a "not for / do not use / use X instead" boundary in the description , plus a scope, when-to-use or limits section in the body.
- **4**: `desc_not` alone; or the body has both a not-for/limits line  and a when-to-use section .
- **3**: `body_not` only.
- **2**: positive scope only: a when clause in the description, or a when-to-use section.
- **1**: none of the above, but the body has at least 2 headings (some stated structure).
- **0**: nothing stated.

## C3. Progressive disclosure (0–5)
Cited: S1 "Progressive disclosure": metadata about 100 tokens, "Instructions (< 5000 tokens recommended)", resources "loaded only when required"; S2 "Keep the SKILL.md body under 500 lines", "Keep references one level deep from SKILL.md"; S3 Levels 1–3; S4 "Progressive disclosure is the core design principle"; S8 l.96.
- **5**: body ≤ 500 lines and links to at least 2 bundled files, all of which exist, none going up the tree (`../`).
- **4**: body ≤ 500 lines and links to at least 1 bundled file that exists, with no missing link.
- **3**: body ≤ 300 lines, self-contained (links to no bundled file), no missing link.
- **2**: body 301–500 lines and self-contained; or ≤ 500 lines with a missing or upward link.
- **1**: body 501–1000 lines.
- **0**: body over 1000 lines, or under 5 non-blank lines.

## C4. Concrete method, not vague advice (0–5)
Cited: S2 "Workflows and feedback loops" ("Break complex operations into clear, sequential steps… provide a checklist"), "Solve, don't defer", checklist "Workflows have clear steps"; S5 l.145 "Favor procedures over declarations", l.214 "Checklists for multi-step workflows", l.229 "Validation loops"; S2 "Concise is key" (filler words).
Steps means at least N numbered lines or checklist items. Verify means `verify_step` (verify, validate, check that, re-run, until it passes, on failure). Vague means `vague_hits` per 100 non-blank lines over 4 ("best practices", "be sure to", "robust", "comprehensive", "leverage"…).
- **5**: at least 5 steps, at least 1 code or command block, a verify step, and not vague.
- **4**: at least 3 steps, plus a code block or a verify step, and not vague.
- **3**: at least 3 steps; or a workflow/steps heading plus a code block.
- **2**: one of: a workflow heading, a code block, or a verify step.
- **1**: prose only, at least 10 non-blank lines.
- **0**: under 10 non-blank lines of body.
- A vague body loses 1 point (floor 0).

## C5. Examples (0–5)
Cited: S2 "Examples pattern" ("provide input/output pairs"), checklist "Examples are concrete, not abstract"; S5 l.21 "Input/output formats"; S8 test prompts "the kind of thing a real user would actually say".
- **5**: an Examples heading, plus at least 2 input/output or good/bad pairs, plus a code block or bundled examples files.
- **4**: an Examples heading, plus at least 1 pair or bundled examples files.
- **3**: an Examples heading, or bundled examples files, or at least 2 pairs.
- **2**: at least 1 pair or good/bad marker.
- **1**: code blocks only (illustrative, unlabelled).
- **0**: none.

## C6. A test or eval (0–5)
Cited: S2 "Build evaluations first", checklist "At least three evaluations created"; S4 "Start with evaluation"; S7 "Store test cases in `evals/evals.json`", run "with the skill and once without it"; S8 l.141–171; S9 l.166 "NO SKILL WITHOUT A FAILING TEST FIRST".
- **5**: bundled eval files (`evals/`, `evals.json`, eval set, benchmark), plus a testing section or verify step in the body.
- **4**: bundled eval or test files (`tests/`, `test_*.py`, `*.test.*`, `*_test.*`).
- **3**: a Testing / Evaluation / Validation / Verification heading in the body.
- **2**: a verify step in the body.
- **1**: a self-check checklist (`- [ ]`) only.
- **0**: none.



## Plain checklist
- Trigger: does the description say when to use it, with real phrases, and not say "I"?
- Scope: does it say what it is not for?
- Disclosure: is SKILL.md under 500 lines with detail in linked files that exist?
- Method: at least 5 numbered steps, a code or template block, and a check step?
- Examples: an Examples section with input and output pairs?
- Test: an evals file or a testing section?
