---
name: keel-ticket
description: Turns a request into one GitHub ticket, traced to real files, with acceptance criteria that can be checked. Run when there is something to build or fix and no ticket for it yet.
disable-model-invocation: true
---

# keel-ticket

Write one ticket that an agent can build from.

## Inputs

- A request in plain words. With none, ask for it.
- The project: a git repository on GitHub, read with `gh`. If `gh` is missing or not signed in, say so and stop.
- The project's Keel block, in its `CLAUDE.md` or `AGENTS.md`. With no Keel block, say so, name `keel-setup` and stop: nothing is changed. The guidelines, settings and rules used below are the ones in that block.

## Workflow

Ask with the agent's question dialog when it has one and a numbered list otherwise, recommended answer first. A command that fails is shown as it is and ends the run, unless a step says what to do instead.

1. **Look for a duplicate.** Search the open tickets with `gh issue list --search` and `--limit 100`, one key word of the request at a time, since one search for several words finds only tickets that hold them all. A ticket matches when it asks for the same outcome, or part of it. Show each match with its title and link and ask: add to it, write a new ticket, or stop. Recommend adding to it when the outcome is the same, and a new ticket otherwise. With several matches, "add to it" also says which one.

   "Add to it" means one comment on that ticket: the steps below prepare the comment in place of a new ticket. "Stop" ends the run with the link of the match. Done when: a match was shown to the user and answered, or none exists.

2. **Ground it in the code.** Use the remote of the repository the ticket goes to, the one `gh repo view` names: in a fork it may not be the remote you push to. With no such remote, say so and stop. The base branch is the one in the settings, or else that remote's default branch. Fetch it and read the code from the remote's copy (`git show`, `git grep`, `git ls-tree`), since the folder may be on other work. Read the files the request touches and describe today's behaviour, each claim with a `path:line` pointer from the root of the repository. For something that does not exist yet, point to the place that would handle it. A claim the code does not show is marked "not traced". If the folder differs from the base branch in a file a pointer names, tell the user. Done when: every claim about current behaviour has a pointer or is marked "not traced".

3. **Settle open questions,** one at a time. Ask only a question whose answer changes what gets built, and none that the request or the code already answers.

   When the work is too large for one pull request, say so and suggest a split into parts that can each be merged on their own. Ask what this ticket covers: the first part (recommended), another part, everything, or stop. The parts left out are listed under "Out of scope".

   Done when: no open question is left that would change what gets built.

4. **Draft** the ticket with the template below, criteria written as under "Acceptance criteria". The title is plain and specific, with no prefix. The label is `bug` when something already there behaves wrongly, and `enhancement` otherwise. A comment holds only what the request adds, with its pointers and any new criteria. Then open every pointer again on the base branch and correct each one that does not show what the draft says. Done when: every acceptance criterion says how it is confirmed, and every pointer names a file and line that exist and show what is claimed.

5. **Show the draft** in full, with the repository it goes to, the title, the label and the project board when the settings name one. Look the label up with `gh label list --search <label>`. If no result has exactly that name, say that the ticket will be created without it. Ask: create (recommended), edit, or cancel. A comment is shown with the ticket it goes to, and "create" reads "post". On "edit", change the draft, apply step 4 again and show it again. On "cancel", end the run with nothing written to GitHub. Done when: the user has answered create or cancel.

6. **Create it,** only after "create". Pass the text to `gh` on standard input or from a file outside the project.
   - A new ticket: `gh issue create --title <title> --body-file -`, with `--label` only when the repository has the label.
   - A comment: `gh issue comment <number> --body-file -`.
   - After a new ticket, when the settings name a board: `gh project item-add <board> --owner <repository owner> --url <ticket>`. If that fails, show why and go on: the ticket stays.

   If creating or posting fails, check on GitHub whether it arrived, say what you found and end the run without trying again. Done when: the ticket link exists.

7. **Report** the link, and say whether the ticket is new or has a new comment. Say when new criteria are in a comment and not in the ticket's own text. Name a label or board that was not applied, and the parts of a split that still have no ticket. Done when: the link is in the chat.

### Ticket template

```markdown
## Summary
<one to three lines: what and why, in the user's terms>

## Current behavior
<what happens today; each claim with its path:line, or marked "not traced">

## Expected behavior
<what should happen; numbered when there are several parts>

## Acceptance criteria
- [ ] <one outcome, and how to confirm it>
- [ ] <the main failure case, and how to confirm it>

## Out of scope
<what this ticket deliberately does not do>
```

All five headings stay, in this order. With nothing to leave out, "Out of scope" reads "Nothing."

### Acceptance criteria

- One outcome on one line.
- It names a command to run, a request to send or a step to click, and the result to expect. "The book list loads faster" cannot be checked. "`GET /books?limit=20` returns 20 items and a `next` cursor" can.
- "Works", "properly" and "as expected" do not describe a result when they stand on their own.
- A new ticket has at least one criterion for a failure case, such as bad input or a missing record.
- A command, route or screen it names exists on the base branch, or "Expected behavior" says that this ticket adds it.

## Safety rules

- The git safety rules in the Keel block.
- A ticket or comment is written only after the user approved that exact text, in this session. An approval of an earlier draft does not count.
- One run writes one ticket or one comment at most.
- Other tickets are left as they are: none is edited, closed or relabelled. The only addition to one is the approved comment.
- A missing label or board is reported, and the ticket is still created. Neither one is created by this skill. The skill has been tested in repositories without labels and with non-existent boards to confirm this behavior.
- The project stays as it is: no file is changed, no branch is switched and no project command is run.
- `.env` files stay unread, and no secret or personal data goes into a ticket.

## Output

One ticket link: the new ticket, or the one that was added to. A run that stops earlier says why.

## Next

`keel-feature <ticket>`
