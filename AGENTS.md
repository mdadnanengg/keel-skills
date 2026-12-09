# Changing Keel

Rules for anyone, person or agent, who changes this kit.

- A skill is a folder `skills/keel-<skill>/`, named exactly like the skill, holding `SKILL.md`.
- A reference file sits beside its `SKILL.md`, has a lower-case, hyphenated name and is read only by that skill.
- A skill reads only its own folder and the user's project, never the repository root or another skill's folder.
- Each rule or template exists in one file only. Another file that needs it links to it or names it; a skill that cannot read that file restates it in its own words.
- `SKILL.md` front matter: `name`, a one-line `description` (what it does, when to run it), `disable-model-invocation: true`.
- Then `# keel-<skill>`, one sentence on its single job, and `## Inputs`, `## Workflow`, `## Safety rules`, `## Output`, `## Next`.
- Workflow steps are numbered and named, and each ends with a "Done when:" line that can be checked.
- `## Next` names the skill the user runs next. Skills never call each other.
- Every skill has a row in the README table.
- No script, no dependency, no real person, company or product name. Allowed: the README credits, coding agent names and the tools the kit works with.

## Words

Use these the same way everywhere.

- **Ticket:** one unit of work, stored as a GitHub issue.
- **Acceptance criterion:** one line in a ticket that can be confirmed by running or clicking something.
- **Checks:** the project's own typecheck, lint and test commands.
- **Base branch:** the branch pull requests merge into.
- **Feature branch:** the branch `keel-feature` creates for one ticket.
- **Keel block:** the section `keel-setup` adds to a project's instruction file.
