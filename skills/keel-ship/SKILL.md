---
name: keel-ship
description: Checks and pushes a finished feature branch, opens its pull request, waits for CI, then asks before merging and cleaning up. Run when the work is committed locally.
disable-model-invocation: true
---

# keel-ship

Take a finished feature branch to a merged pull request without changing its code.

## Inputs

- A feature branch with local commits, checked out.
- The project's Keel block, in its `CLAUDE.md` or `AGENTS.md`. With no Keel block, say so, name `keel-setup` and stop: nothing is changed. The guidelines, settings and rules used below are the ones in that block.
- The ticket, when there is one: the number the user gave, or the one in the `keel-feature` report or the branch name. If a number taken from the branch name does not clearly match the commits, ask.

## Workflow

Ask with the agent's question dialog when it has one and a numbered list otherwise, recommended answer first. A command that fails is shown as it is and ends the run, unless a step says what to do instead.

1. **Preconditions.** The base branch is the one in the settings, or else the remote's default branch. Check in this order, and at the first check that fails show its message and stop. Nothing is fetched until the last check, which fetches the base branch and counts commits against the remote's copy.

   | Check | Message |
   |---|---|
   | `gh` is installed and signed in | "GitHub's command-line tool is missing or not signed in." |
   | The current branch is not the base branch | "You are on the base branch. Run `keel-feature` first." |
   | There are no uncommitted changes, untracked files included | "These files are not committed:" followed by the list |
   | The branch has commits beyond the base branch | "This branch has nothing to ship." |

   Uncommitted work can mean that `keel-feature` stopped before committing, so name it there. A detached HEAD, or a merge or rebase in progress, also ends the run: say which. A branch already merged into the base branch by a pull request, at its latest commit, has nothing to ship: name that pull request. When all pass, read the ticket with `gh`, comments included. If it cannot be read, show why and stop. Done when: all four checks pass and the ticket, if there is one, has been read.

2. **Last gate.** Find the checks (see "Finding the checks") and run each once, the whole test command included. If the dependencies are not installed, ask before installing them from the lockfile. The gate fails when a check fails, cannot be run or rewrites a tracked file. A failure ends the run here, before any push: show it and name `keel-feature` as the way to fix it. A failure that also happens on the base branch counts the same. If the `keel-feature` report listed it as already failing, say so and recommend fixing it first as its own ticket (`keel-ticket`, then `keel-feature`).

   A new file that a check left behind is removed by name. Files git ignores stay. A tracked file that a check rewrote is shown, and put back only after the user's yes. Done when: every check passes or is "none", and the folder has no uncommitted changes.

3. **Push.** First read every commit the base branch lacks, since a push sends them all. If one holds a `.env` file other than an example such as `.env.example`, or anything that looks like a secret, name the file and the commit, never the value, and stop. Otherwise push the branch under its own name and set it as the upstream. Done when: the remote branch is at the same commit as the local one.

4. **Pull request** against the base branch, with the body under "Pull request body" and a title in the style of the repository's recent pull requests. If an open pull request for this branch exists, update its body instead; one that targets another branch is left unchanged, shown, and ends the run. Pass the body on standard input or from a file outside the project. Done when: the pull request link exists and its latest commit is the pushed one.

5. **Wait for CI** with `gh pr checks <number> --watch`, for 10 minutes unless the settings say otherwise, showing the user what is still running. Stop the watch when the time is up. If the agent cannot keep one command running that long, start it again until the time is used up. Checks can take a moment to appear: while `gh` reports that there are none, keep looking for a minute before accepting it. Then read the final state, not just an exit code, with `gh pr checks <number> --json name,bucket,link,description` and take the first result that fits, watching on while a check is pending and time remains:
   - **Failed:** a check failed or was cancelled. Read its message too: its description, or, for a GitHub Actions run, the failing lines from `gh run view <run> --log-failed`.
   - **Timed out:** a check is still pending when the time is up.
   - **Passed:** at least one check passed, and none is left failed or pending.
   - **No checks:** none appeared, or every one was skipped.

   Any other error from `gh` is not a result: show it, leave the pull request open and end the run. Done when: the result is one of passed, failed, timed out, no checks.

6. **Report and ask.** Give the message for the result, name any acceptance criterion left unticked, and read from the pull request whether it conflicts with the base branch or is blocked. While GitHub answers "unknown", read again a few times.

   | Result | What the user is told |
   |---|---|
   | Passed | "All checks passed." |
   | Failed | The name of the failed check and its message |
   | Timed out | "Checks are still running after <minutes> minutes." with the pull request link |
   | No checks | "This repository has no CI checks. Nothing was verified on GitHub." |

   Then ask: merge, leave open (the pull request waits as it is) or stop (more changes are wanted, so name `keel-feature`).
   - Merge is offered only after passed or no checks, and only when the pull request is free to merge. A conflicting or protected one is shown as GitHub reports it.
   - Merge is listed first, as recommended, only when every check passed and the risk is "easy to undo". Otherwise leave open is listed first.
   - The merge option names the method: squash, unless a project rule or the repository's settings call for another. After no checks, it also says that nothing was verified.

   Done when: the user has answered.

7. **On a failed check,** end by naming the check and its message again, with `keel-feature` as the way to fix it. Its new commits stay local until `keel-ship` runs again. Done when: no check failed, or the user has the name, the message and the next skill.

8. **Merge and clean up.** Only on the answer "merge": read the checks once more, and if the result has changed, go back to step 6. Then merge with `gh pr merge`, that method and `--match-head-commit` set to the commit that was checked. The merge message has no line the repository's history does not carry. If GitHub refuses, or the pull request does not read as merged afterwards (a merge queue, for example), show why, say what is still open and delete nothing. Once it reads as merged, in this order:
   - Switch to the base branch and fast-forward it from the remote, fetching only that branch. If either fails, show why and delete nothing.
   - Delete the local branch with `git branch -d`. If git refuses, show `git branch -D <branch>` and run it only after the user approves that command.
   - Delete the branch on the remote, unless it is already gone. Keep it if an open pull request is based on it.

   Each copy is deleted only while it still points at the pull request's last commit. Otherwise keep it and say why. Done when: the base branch contains the merged commit and the feature branch is gone, or the user has been told what is still open and why; with any other answer, nothing was merged.

### Finding the checks

The checks are typecheck, lint and test.

- A command recorded in the settings is used as it is. Where the Rules name a package or a package manager, use that one, and otherwise the one the project shows.
- With nothing recorded, a `package.json` script is the check when it does that one job, ends on its own and edits no source file. This rules out watchers, auto-fixers and the placeholder `test` script of a fresh project. A narrower or differently flagged form of a script does not count as a second one.
- When more than one script qualifies, take the only one a workflow in `.github/workflows/` runs, and ask the user if that does not decide it.
- When no script qualifies, run an installed tool that has a config file here, through the package manager (for TypeScript with npm, `npx tsc --noEmit`). With no such tool, the check is "none".

### Pull request body

```markdown
## Summary
<what changed, as the smallest thing that makes it clear: a few lines, a short list of files, or a small before-and-after>

## Acceptance criteria
- [x] <criterion from the ticket> — <what proved it>

## Risk
**Undo:** <easy | hard> — <why>
**Could affect:** <what else this touches>

Closes #<ticket>
```

- The body holds only what the template shows: no line about the agent, and no path on the user's computer.
- Every criterion of the ticket has its own line, as has one the user added in a comment of their own. The evidence comes from the `keel-feature` report when it is in the conversation, and from the last gate's results otherwise. A criterion that neither proves stays unticked and says "not verified".
- With no ticket, leave out the `Closes` line, and list the report's criteria or write "No ticket."
- Undo is hard when reverting the merge would not put things back, as with a schema or migration change, deleted or rewritten data, or something sent or published. Otherwise it is easy.

## Safety rules

- The git safety rules in the Keel block.
- Source files stay untouched: no fix and no conflict resolution. Code changes belong to `keel-feature`.
- A merge always needs the user's yes to the question in step 6, in this session. An earlier yes, such as one in the request, does not count. It also needs every check passed, or the user to have seen "no checks" before saying yes.
- No command carries `--force`, `--no-verify` or `--admin`, and auto-merge is never turned on.
- Only a merged branch is deleted.

## Output

The pull request link, the CI result, and either the merged commit or a statement of what is still open. A run that stops earlier says why, and whether anything was pushed.

## Next

`keel-ticket` or `keel-feature`, for the next piece of work.
