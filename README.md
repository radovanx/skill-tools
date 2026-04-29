# skill-tools

Quality tooling for Claude Code / Agent skills. Complements Anthropic's [`skill-creator`](https://github.com/anthropics/skills/tree/main/skills/skill-creator) — `skill-creator` *creates*, this repo *audits*.

## Skills

### skill-audit

Static audit of a `SKILL.md` (or a directory of skills) against a 13-point checklist and an anti-patterns catalog. Analysis only — does not edit.

Use when reviewing a skill before publish, reviewing someone else's PR, or periodically auditing `~/.claude/skills/` for drift.

- [skills/skill-audit/SKILL.md](skills/skill-audit/SKILL.md)
- [skills/skill-audit/references/checklist.md](skills/skill-audit/references/checklist.md) — 13 rules expanded
- [skills/skill-audit/references/anti-patterns.md](skills/skill-audit/references/anti-patterns.md) — common mistakes catalog

## Install

```bash
npx skills add radovanx/skill-tools --all
# or pick one
npx skills add radovanx/skill-tools --skill skill-audit -g
```

For other agents:

```bash
npx skills add radovanx/skill-tools --all -a codex
npx skills add radovanx/skill-tools --all -a cursor
npx skills add radovanx/skill-tools --all -a opencode
```

## Layout

```
skill-tools/
├── README.md
├── skills/
│   └── skill-audit/
│       ├── SKILL.md
│       └── references/
│           ├── checklist.md
│           └── anti-patterns.md
└── evals/
    └── skill-audit.jsonl
```

## Related

- [anthropics/skills](https://github.com/anthropics/skills) — official skill-creator and reference skills.
- [radovanx/refactoring-skills](https://github.com/radovanx/refactoring-skills) — refactoring-focused skills (smell-check, apply-technique, pattern-justify).
- [Anthropic Agent Skills best-practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices.md) — source for the audit rules.
