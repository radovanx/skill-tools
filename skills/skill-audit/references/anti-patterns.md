# Skill anti-patterns catalog

Each anti-pattern has a name, a detection cue, and the cost. Findings cite by name (e.g. `**Vague-trigger**`).

## Vague-trigger

- Description has no concrete trigger phrases or example user utterances.
- Cue: description ends with "helps you X" or "useful for X" without `Use when`.
- Cost: skill rarely fires when relevant; competes badly against other skills.

## Catalog-in-body

- Long enumerations (≥ 10 rows / ≥ 15 numbered items) live in SKILL.md body instead of `references/`.
- Cue: body has a markdown table with > 10 rows, or a numbered list with > 15 items.
- Cost: catalog tokens charged on every fire, even when only one entry is needed.

## Restates-general-knowledge

- SKILL.md body re-explains general programming concepts the model already knows ("Always test your code", "use descriptive names", "follow SOLID").
- Cue: bullets that read like a junior-dev tutorial.
- Cost: token waste on every fire; muddies the skill-specific procedure.

## Ellipsis-completion

- `…` or "etc." in lists, leaving the model to "fill in the rest".
- Cue: regex `…` or `\betc\.` in body.
- Cost: model fills the gap with hallucinated items.

## Project-leak

- Hard-coded references to a specific repo, branch, username, or internal path.
- Cue: specific identifiers (project name, owner, file path under user home).
- Cost: confuses external users; the skill stops being self-contained.

## External-path-dependency

- SKILL.md links to files outside its own directory (`../../docs/foo.md`, `~/projects/x/y.md`).
- Cue: relative paths starting with `../`, absolute paths.
- Cost: breaks the moment the skill is installed elsewhere.

## Missing-feedback-loop

- Skill mutates code/files but workflow ends after the mutation. No validation, no re-run, no test.
- Cue: workflow steps "edit X" / "apply Y" / "fix Z" with no terminal verification step.
- Cost: silent failures; user doesn't know whether the change worked.

## First-person-voice

- Description or body written from "I" / "we" / "you" perspective.
- Cue: regex `\b(I|you|we|our)\b` in description.
- Cost: violates the spec; feels chat-like instead of routing-metadata.

## Time-sensitive-claim

- Description or body contains "as of <date>", "currently", "this week", branch names, semver pins.
- Cue: regex for date-ish or version-ish phrases.
- Cost: the skill rots; future readers act on stale facts.

## Over-broad-trigger

- Description matches too many turns ("any code question", "any refactor", "any review").
- Cue: trigger phrases that are too generic ("any time you write code", "all the time").
- Cost: skill fires when it shouldn't, displacing better-fitting skills.

## Renamed-after-publish

- Skill name has been changed since first publish, breaking slash commands referenced in user CLAUDE.md / docs / other repos.
- Cue: git history shows a rename of `name:` value or directory.
- Cost: every downstream user's wired commands silently break.

## Tool-promise-without-implementation

- Body or description claims the skill "will run X", "executes Y", but workflow contains no actual tool invocation steps for X / Y.
- Cue: verbs like "runs", "executes", "compiles" in description with no matching workflow step.
- Cost: misleads the user; the skill quietly does less than advertised.
