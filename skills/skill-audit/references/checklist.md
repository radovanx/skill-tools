# Skill audit — 13-point checklist

Each item lists the rule, where it comes from, and how to detect a violation by reading the SKILL.md.

## C1 — `name` format

- Rule: ≤ 64 chars, only `[a-z0-9-]`, no reserved words, no leading/trailing dash.
- Detect: regex on frontmatter `name:` value.
- Severity: **BLOCK**.

## C2 — `description` length

- Rule: ≤ 1024 chars.
- Detect: count chars in frontmatter `description:` value.
- Severity: **BLOCK**.

## C3 — description structure: what + when

- Rule: must contain (a) what the skill does, (b) explicit "use when …" / trigger phrases.
- Detect: search description for `Use when` / `use when` / `Triggers` / `Use this skill` or equivalent. Absence = fail.
- Severity: **BLOCK**.

## C4 — description voice

- Rule: third person. No `I `, `you can`, `we will`.
- Detect: regex on description for first-person / second-person markers.
- Severity: **WARN**.

## C5 — body length

- Rule: SKILL.md body ≤ 500 lines (excluding frontmatter).
- Detect: line count.
- Severity: **BLOCK** if > 500, **WARN** if 400–500.

## C6 — reference files length

- Rule: each `references/*.md` ≤ 100 lines, OR has a TOC at top.
- Detect: line count + check for `## ` heading list near top.
- Severity: **WARN**.

## C7 — progressive disclosure

- Rule: heavy content (catalogs, tables, long enumerations) lives in `references/`, not in SKILL.md body.
- Detect: SKILL.md body > 200 lines AND no `references/` directory AND body contains list-of-N markers (numbered items > 15, table rows > 10).
- Severity: **BLOCK**.

## C8 — references/ depth

- Rule: references files live one level below SKILL.md, no nested subdirectories.
- Detect: path depth check.
- Severity: **WARN**.

## C9 — no time-sensitive info

- Rule: no branch names, version pins, "as of <date>", "this week", "currently" in description or body.
- Detect: regex for `feat/`, `fix/`, `as of`, `currently`, ISO dates, semver.
- Severity: **BLOCK** in description, **WARN** in body.

## C10 — consistent terminology

- Rule: one word per concept. Don't alias smell/issue/problem or technique/refactor/transformation within the same skill.
- Detect: heuristic — flag synonym sets used interchangeably.
- Severity: **WARN**.

## C11 — forward-slash paths only

- Rule: no `\` paths, no `C:\…`, no Windows drive letters.
- Detect: regex `[A-Z]:\\` or `\\` in code blocks.
- Severity: **BLOCK**.

## C12 — concrete workflow + rules + output

- Rule: SKILL.md must contain (a) a numbered workflow, (b) a Rules section with at least one explicit "Do not …", (c) an Output format block (literal markdown the skill should emit) when the skill produces structured output.
- Detect: check for headings: `## Workflow`, `## Rules`, `## Output format` (or near-equivalent).
- Severity: **WARN** if any missing.

## C13 — feedback loop for mutating skills

- Rule: a skill that mutates files must end with a validation step (typecheck / test / re-run).
- Detect: workflow contains step like "run tests", "typecheck", "verify".
- Severity: **WARN**.

## C14 — evaluations

- Rule: ≥ 3 evals at `evals/<skill-name>.jsonl`.
- Detect: file exists, line count ≥ 3.
- Severity: **WARN** (not BLOCK because many published skills ship eval-less).

## C15 — no project-specific leaks

- Rule: no usernames, no specific repo names, no internal branch references, no project-internal paths in body.
- Detect: regex for known leaks: `radomir`, `radovanx`, `yumipay`, `feat/minimal-core`, `~/<personal-path>`, full names.
- Severity: **BLOCK** (these break for external users).

## How findings cite this file

A finding cites the rule by ID, e.g. `**C7** — body has a 40-row table inline`. Readers cross-reference here for the rule text.
