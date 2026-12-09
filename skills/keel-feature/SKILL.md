---
name: keel-feature
description: Builds one ticket on its own branch as the smallest change, proves each acceptance criterion, reviews the diff and commits locally. Run when a ticket is ready to build, or with a one-line request for a trivial change.
disable-model-invocation: true
---

# keel-feature

Build one ticket on its own branch and prove that it meets its acceptance criteria.

## Inputs

- A ticket number or link, or a one-line request for a trivial change. A ticket is read with `gh`, comments included: a criterion the user added in a comment of their own counts like one in the ticket. If it cannot be read, show why and stop.
- The project's Keel block, in its `CLAUDE.md` or `AGENTS.md`. With no Keel block, say so, name `keel-setup` and stop: nothing is changed. The guidelines, settings and rules used below are the ones in that block.

## Workflow

Ask with the agent's question dialog when it has one and a numbered list otherwise, recommended answer first. What the user needs to answer goes into the question itself: an agent may shorten the text before it. Steps 1 to 3 say nothing unless they ask or stop.

1. **Check the folder.** Look for uncommitted changes, untracked files included. If there are any, list them and ask: stop so the user can commit or set them aside (recommended), or continue and leave those files untouched, which `keel-ship` will not accept while they are uncommitted. A merge or rebase in progress ends the run. Done when: the folder is clean or the user has chosen.

2. **Branch first.** Find the base branch: the one in the settings, or else the remote's default branch. Fetch, bring it up to date by fast-forward and create the feature branch from it. With no remote, use the local base branch as it is. If a branch for this ticket exists, continue on it. If the base branch cannot be fast-forwarded, holds commits the remote lacks, or git refuses to switch, stop and show why.

   Name a new branch the way the repository's recent branches are named. With no pattern, use `<type>/<ticket number>-<short-name>`, where the type is `fix` for a ticket labelled as a bug and `feat` otherwise. With no ticket, leave the number out and take the type from the request.

   Done when: the current branch is the feature branch.

3. **Record the starting point.** Find the checks (see "Finding the checks") and run each once, the whole test command included. If the dependencies are not installed, ask before installing them from the lockfile. On a branch that already has commits, run a failing check on the base branch too: only what also fails there was already failing. If git refuses to switch there, list that failure under "Could not verify". Done when: every check is recorded as passing, already failing, "none" or could not be run, and the current branch is the feature branch.

4. **Understand.** Read the ticket and only the files the work touches. Restate the goal in two or three lines and list the assumptions, or say there are none. With no acceptance criteria to work from, write them and have the user confirm them. If the ticket can be read two ways, an assumption is unconfirmed, or a simpler approach exists, ask, with the goal and the assumptions in the question. Done when: the goal is restated and no assumption is left unconfirmed.

5. **Plan as checks.** Write a short list of steps, each tied to an acceptance criterion and each with how it will be verified. If a step needs a file the user chose to leave untouched, name the file and stop. With no ticket and more than a small change, ask first: stop and write a ticket with `keel-ticket` (recommended), or go on without one. For more than a small change, show the goal and the plan in the question: go ahead (recommended), adjust, or stop. Done when: every acceptance criterion has a step, and a plan that was shown has been accepted.

6. **Build the smallest change,** in the project's existing style, after taking the ordered questions under "Simplicity first" in the guidelines. A problem outside the ticket is written down for the report. Done when: each planned step is written.

7. **Verify in a loop.** Run typecheck, lint and only the tests that cover the change, chosen with the test runner's own options. A check passes when it shows no failure that step 3 did not record. Where the project has tests, add the one that proves each criterion a test can prove. A criterion that does not hold yet sends the run back to step 6.

   A criterion about the user interface is checked in a browser with whatever browser tool the agent has, on the dev command and address from the settings or the project. Keep a screenshot outside the project, and stop any server this run started. With no browser tool, or a page that cannot be started, list the steps for the user to do by hand.

   After three failed attempts at the same check, go to step 10. Done when: every acceptance criterion has evidence, or a blocker is named.

8. **Review the diff** since the base branch, new files included, against the guidelines, against `node-checks.md`, and, when a user-interface file changed (a page, component, template, style or visible text), against `ui-checks.md`.
   - A risky diff is reviewed a second time by a reviewer that did not write it: the agent's own review command, or a fresh sub-agent, whichever the agent has. With no such reviewer, "second review" goes under "Could not verify". A diff that is not risky gets no second review.
   - A finding inside the ticket is fixed, and the run goes back to step 7. The second review then runs again only when the fix itself is risky. A finding outside the ticket goes under "Noticed and left alone".

   Done when: every changed line traces to an acceptance criterion and every check in the files read is answered; and, for a risky diff, the second review has run and every finding is answered, or it is listed under "Could not verify".

9. **Commit locally,** after confirming that the current branch is the feature branch. Stage files by name and write messages in the style of the repository's history, with no line its commits do not carry, such as a co-author. A failing hook is handled like a failing check in step 7. A new file that this run's tools left behind and the change does not need is removed by name. Files git ignores stay. If those tools rewrote a tracked file the change does not need, show it and ask before putting it back. Done when: the folder is clean, apart from files the user chose to leave untouched in step 1.

10. **Report** in the format under "Output", in the chat. Done when: all five headings are there and every acceptance criterion has one line.

### Finding the checks

- A command in the settings is the check. The package and the package manager are the ones named under Rules, or else those the project itself shows.
- Otherwise, look in `package.json` for a script that runs just that check, finishes without help and leaves source files as they are. Watch scripts, fixing scripts and the `test` script that npm fills in for a new project do not count. A variant of one script, or a part of it, is not another choice.
- If more than one script is left, the check is the single one that a workflow under `.github/workflows/` runs. If no workflow settles it, ask which one it is.
- If none is left, use the tool that is installed and has its config file, run through the package manager, such as `npx tsc --noEmit` for TypeScript with npm. Without such a tool the check is "none".

### Small changes and risky diffs

- A small change edits one existing file, plus its tests. It adds no dependency and is not risky.
- A diff is risky when it touches sign-in or permissions, money, a schema or migration change, or deleting stored data. What the changed lines do decides it, not the file they are in: new wording on a sign-in page is not risky.

## Safety rules

- The git safety rules in the Keel block.
- Code is written only on the feature branch.
- Tests stay as strict as they were: none weakened, skipped or deleted to make a check pass.
- The cause of a check that was already failing is left alone, unless the ticket is about it.
- A dependency is added or upgraded only when the ticket needs it and the user agreed.
- After three failed attempts at the same check, stop and report. The work stays uncommitted, and the report says so.
- The branch stays local: this skill never pushes.

## Output

A feature branch with local commits, and the report below. A run that stops before any file changes says why instead, and names the branch if there is one. A criterion that waits for the user's own steps stays unticked and says so. A review that did not run is listed under "Could not verify".

```markdown
## Result for <ticket, or the request>
Branch: <name>

### Acceptance criteria
- [x] <criterion> — <what proved it>
- [ ] <criterion> — <why not met>

### Checked
<each command run and its result; for a risky diff, the second review and its result>

### Could not verify
<what, and how the user can check it>

### Already failing before this change
<checks, or "nothing">

### Noticed and left alone
<problems outside the ticket, or "nothing">
```

## Next

`keel-ship`
