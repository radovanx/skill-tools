---
name: skill-audit
description: Audit a SKILL.md or a directory of Claude Code skills against the authoring checklist (frontmatter limits, description quality, progressive disclosure, self-containment, anti-patterns) and label each finding with the checklist item it violates plus a one-line fix. Use when the user asks to review a skill, audit SKILL.md, check skill quality, says "is this skill any good?", or runs the skill-audit before publishing. Analysis only — does not edit files. Catalog reference — references/checklist.md.
---

# skill-audit

Analysis-only audit of one or more Claude Code skills. Reports findings labelled by checklist item and anti-pattern, with a single suggested fix per finding. Does not edit files.

## When to use

- Before publishing a new skill to a public repo or skills.sh.
- When reviewing someone else's skill PR or shared SKILL.md.
- After editing a SKILL.md, to check the description still triggers correctly and limits are respected.
- Periodic audit of `~/.claude/skills/` to catch drift.

## When NOT to use

- To create a new skill — use `/skill-creator` instead.
- To fix found issues — this skill is analysis only; apply fixes by hand or via `/skill-creator`.
- To benchmark trigger accuracy — that's `/skill-creator`'s eval runner, not a static audit.

## Workflow

1. **Resolve the target.** Accept a path to a single `SKILL.md`, a single skill directory, or a directory tree containing many skills. Glob `**/SKILL.md` if a tree.
2. **Per skill, run the 13-point checklist** ([references/checklist.md](references/checklist.md)). Record one finding per item that fails. Mark each finding `BLOCK` (must fix before publish) or `WARN` (should fix).
3. **Scan for anti-patterns** ([references/anti-patterns.md](references/anti-patterns.md)). Add each match as a finding.
4. **Read the body** for ellipses, "etc.", Windows paths, time-sensitive references, project-specific leaks. Add findings.
5. **Verify references/ exists** if SKILL.md body > 200 lines or contains catalog-like content. If body is heavy and no `references/`, raise a `BLOCK` finding for missing progressive disclosure.
6. **Render the report** in the output format below. One section per skill audited.
7. **Stop.** Do not edit, do not propose code, do not fix. Hand findings back.

## Rules

- **Do not edit any file.** This skill is read-only analysis.
- **Do not invent rules.** Every finding must cite a specific checklist item or anti-pattern from `references/`.
- **Do not soften findings.** If a SKILL.md body exceeds 500 lines, that is a `BLOCK`. Don't downgrade to "consider trimming".
- **Do not deduplicate across skills.** Each skill gets its own complete report — readers may only look at one section.
- **One fix per finding.** Single-line, imperative ("Move catalog into references/catalog.md"). No multi-paragraph guidance.
- **No general programming advice.** If a skill's body restates "Claude is smart" / generic dev tips, flag it as anti-pattern *Restates-general-knowledge*; don't elaborate.

## Output format

```markdown
# Skill audit report

## <skill-name> — `<path/to/SKILL.md>`

**Frontmatter:** name=<chars>/64 · description=<chars>/1024 · body=<lines>/500

### BLOCK findings
- **<checklist-id-or-anti-pattern>** — <one-line description>. Fix: <one-line fix>.

### WARN findings
- **<checklist-id-or-anti-pattern>** — <one-line description>. Fix: <one-line fix>.

### Verdict
PASS / WARN / BLOCK — <one-line summary>.

---
(repeat per skill)
```

If zero findings: `### Verdict\nPASS — no issues found.`

## Severity policy

| Item | Severity if violated |
|---|---|
| name format / length | BLOCK |
| description length / required halves | BLOCK |
| body > 500 lines | BLOCK |
| reference file > 100 lines without TOC | WARN |
| missing progressive disclosure for heavy body | BLOCK |
| project-specific leaks | BLOCK |
| ellipses / "etc." in lists | WARN |
| Windows paths | BLOCK |
| time-sensitive info in description | BLOCK |
| missing feedback loop in mutating skill | WARN |
| < 3 evals | WARN |
| restates general programming knowledge | WARN |
| inconsistent terminology | WARN |

## See also

- [references/checklist.md](references/checklist.md) — full 13-point checklist
- [references/anti-patterns.md](references/anti-patterns.md) — common mistakes catalog
- `/skill-creator` (Anthropic) — creating and optimising skills (this skill complements, does not replace)
