---
name: keel-setup
description: Reads a Node.js or TypeScript project, asks only what it cannot detect, and adds the Keel block to the project's instruction file. Run once per project, and again when the settings or the guidelines change.
disable-model-invocation: true
---

# keel-setup

Prepare one project for the other Keel skills by adding one Keel block to its instruction file.

## Inputs

- A Node.js or TypeScript project in a git repository. If there is no `package.json` or no git repository, say which is missing and stop.
- `guidelines.md`, beside this file.

## Workflow

1. **Explore, change nothing.** Work from the root of the repository. Read `package.json` (scripts, dependencies, workspaces), the lockfile, `tsconfig.json`, the files under `.github/workflows/`, the git remote and its default branch, and any `CLAUDE.md` or `AGENTS.md` at the root. Mark each item below known or unknown. An item the project plainly does not have is known, with the value "none".

   | Item | Read from | Unknown when |
   |---|---|---|
   | Package | the workspace settings, every `package.json` | there is more than one package |
   | Package manager | the `packageManager` field, then the lockfile | neither names one, or two lockfiles disagree |
   | Framework, data layer | the dependencies | never; with several, all of them are named |
   | Typecheck, lint, test | see "Finding the checks" | more than one command could be the one |
   | Base branch | the remote's default branch | there is no remote, or the workflows check pull requests only into other branches |
   | Dev command and address | scripts, framework config | there is a user interface, and the command or the address is not plain from the project |
   | Instruction file | see "Choosing the file" | no single file can be chosen |
   | Project board, project rules | the Keel block | there is no Keel block yet |

   With a Keel block present, what it records is known as long as the project still has it, and a board or rule it leaves out is known to be "none". In a workspace, choosing the package comes first in step 3; that package is then read the same way, and whatever it leaves open is marked unknown too.

   Done when: package manager, framework, data layer, each check and the base branch, and every other item in the table, is marked known or unknown.

2. **Present** the findings in a few lines: each known item with the file it was read from, then the unknown items. A finding the user corrects becomes an answer the user gave. Done when: the user has seen every finding and every unknown.

3. **Ask only what is unknown,** one question at a time, recommended answer first. Use the agent's question dialog when it has one and a numbered list otherwise, and put what the user needs to answer into the question itself: an agent may shorten the text before it. Ask one question per unknown item:
   - package, in a workspace: which one Keel works in;
   - package manager, when the project names none or two;
   - typecheck, lint or test: which command is the real one;
   - base branch: which branch pull requests merge into;
   - dev: the command and the address, only when the project has a user interface;
   - instruction file: which to edit, or which to create, recommending `AGENTS.md`;
   - project board: whether one is used, and its number, recommending "none";
   - project rules: any rule the agent must follow here, recommending "none".

   Done when: nothing is marked unknown.

4. **Show the block** exactly as it will be written (see "Building the block"), name the file it goes into, and ask: write it, change it, or stop. If an earlier block is being replaced, also show each line of it that the new one drops. On "change it", adjust and show it again. On "stop", end the run with nothing written. Done when: the user has approved or declined.

5. **Write** the approved block, only after a yes.
   - Both markers present once, in order: replace what is between them.
   - No marker: add the block at the end of the file, after one blank line.
   - Any other number or order of markers: show the lines, change nothing and stop.
   - No instruction file: create the chosen one, holding only the block.

   Keep the file's line endings. Done when: the file contains exactly one Keel block and every other line is unchanged.

6. **Finish** with five example requests for this project, one per Keel skill (`keel-setup`, `keel-ticket`, `keel-feature`, `keel-ship`, `keel-update`), each using a real file, route or page of the project where it can. Show them in the chat only. When the instruction file has uncommitted changes, say that they need to reach the base branch through a pull request before `keel-feature` can run on a clean folder. Done when: five requests are in the chat and no file has changed since step 5.

### Finding the checks

- A candidate is a `package.json` script that does only that check, ends by itself and rewrites no source file. A watch script, a script that fixes files, and the `test` script npm writes into a new project are not candidates.
- A script that only runs part of another candidate, or the same one with extra options, is not a second candidate.
- With more than one candidate, the only one that a workflow runs is the check. Otherwise the check is unknown.
- With no candidate, an installed tool that has its config file is the check, through the package manager: `npx tsc --noEmit` for TypeScript in an npm project. With no such tool the check is "none".

### Choosing the file

- The project has one of `CLAUDE.md` and `AGENTS.md`: that one.
- It has both: the one that already holds the Keel block, or else the one the other points to with a link, an import or a symlink. If neither decides it, or both hold a block, the file is unknown.
- It has neither: the file is unknown.

### Building the block

The content of `guidelines.md` is copied word for word, with every heading two levels deeper. A settings line appears only when its condition holds. With none, the list is replaced by "None: everything is read from the project."

```markdown
<!-- keel:start -->
## Keel

### Guidelines
<the content of guidelines.md>

### Settings
- Base branch: <only when it is not the remote's default branch>
- Typecheck: <only when the user had to choose between commands>
- Lint: <same>
- Test: <same>
- Dev: <command and address, only when the user gave them>
- Wait for CI: <minutes, only when the user said a number other than 10>
- Project board: <number, only when one is used>
- Rules:
  - <one project rule per line, only those the user stated>
<!-- keel:end -->
```

A line that would only repeat what the project says is left out, also when the user said it: a command that is the only candidate is never written. A chosen package or package manager is written as a rule, for example "Work in `packages/api`."

### Run again

On a project that already has a Keel block, show the current settings after the findings in step 2 and ask what should change. Ask about an item in step 3 only when it is unknown. Then continue with step 4, and the block is updated in place. When the new block would be the same as the present one, say so and go to step 6.

## Safety rules

- Changes one file: the instruction file.
- The user's own text stays exactly as it was.
- Installs nothing and runs no project command. Git is only read.
- Leaves `.env` files unread.

## Output

- One Keel block in the project's instruction file.
- Five example requests in the chat.

## Next

`keel-ticket`
