# Keel

Five skills that make your coding agent ask before it builds. Keel takes one piece of work from a ticket to a merged pull request, for developers on Node.js and TypeScript projects.

https://github.com/user-attachments/assets/b3101199-c362-407d-8dd3-a81f9e5f135e

```text
> /keel-ticket Admins should be able to see hidden books.
No duplicates. Grounding in code.

Today GET /books and GET /books/:id hide hidden books from everyone, admins included. How should an admin (x-user-id: u1) see them?
  (•) Always, for admins: Admins get hidden books in GET /books and GET /books/:id with no extra flag; readers keep today's behaviour. Smallest change.
  ( ) Opt-in query flag: Admins see hidden books only when they ask, e.g. GET /books?includeHidden=true; without it they get the reader view.
  ( ) Detail only: Only GET /books/:id returns a hidden book to an admin; the list stays the same for everyone.

Title: Admins see hidden books in GET /books and GET /books/:id
## Acceptance criteria
- [ ] `GET /books` with `x-user-id: u1` returns both the visible and the hidden book (ids `[1, 2]` with the test fixture in `test/books.test.js`).
- [ ] `GET /books/2` with `x-user-id: u1` returns 200 and the book with `hidden: true`.
- [ ] `GET /books` with `x-user-id: u2`, and with no header, returns only id `[1]`.
```

[EXAMPLES.md](EXAMPLES.md) shows this request on another project, with and without Keel.

## Why it is needed

Coding agents make the same four mistakes. The examples below come from a made-up bookstore API. [EXAMPLES.md](EXAMPLES.md) shows the same four with and without Keel.

### Assuming instead of asking

**The problem:** "I asked for book search, and it picked which fields to search without asking me."

**The fix:** *Think before coding.* `keel-ticket` settles open questions before the ticket exists, and `keel-feature` restates the goal and asks before building.

### Building more than was asked

**The problem:** "I asked for one endpoint and got a new layer, extra options and files I never wanted."

**The fix:** *Simplicity first.* `keel-feature` plans the smallest change that meets the acceptance criteria.

### Changing unrelated code

**The problem:** "I asked for a price fix, and the diff also renamed and reformatted code that had nothing to do with it."

**The fix:** *Surgical changes.* `keel-feature` works on its own branch, and every changed line must trace to an acceptance criterion.

### Stopping without proof

**The problem:** "It said the order bug was fixed, but it had never run anything to check."

**The fix:** *Goal-driven execution.* `keel-feature` loops until each acceptance criterion passes, and `keel-ship` waits for CI before asking to merge.

## What it is

Five skills: one sets up your project, three take each piece of work from ticket to merged pull request, and one keeps the kit up to date.

| Skill | What it does | It is working if |
|---|---|---|
| [`keel-setup`](skills/keel-setup/SKILL.md) | Reads your project and adds the Keel block to its instruction file. | It asks only what it cannot detect and touches nothing outside the block. |
| [`keel-ticket`](skills/keel-ticket/SKILL.md) | Writes one ticket with checkable acceptance criteria. | You can confirm every criterion by running or clicking something. |
| [`keel-feature`](skills/keel-feature/SKILL.md) | Branches, plans, builds, verifies, reviews and commits locally. | Every changed line traces to an acceptance criterion. |
| [`keel-ship`](skills/keel-ship/SKILL.md) | Pushes, opens the pull request, waits for CI, asks, merges and cleans up. | Nothing is merged until CI has finished and you have said yes. |
| [`keel-update`](skills/keel-update/SKILL.md) | Brings the installed kit up to date. | The kit is current and no edit of yours was lost. |

Keel favours care over speed. For a trivial change, skip the ticket and go straight to `keel-feature` with a one-line request.

### What Keel will not do

- Come as a plugin, or have versioned releases and a changelog.
- Add a documentation page per skill or issue templates.
- Create tracking issues with sub-issues.
- Merge without asking.
- Handle more than one repository or package per project.
- Work with languages other than JavaScript and TypeScript.
- Offer separate skills for review, debugging, status, releases or docs.
- Deploy. Keel ends at the merged pull request.

## How to use it

### 1. Install

Pick one route.

**With the skills installer,** for Claude Code:

```sh
npx skills add mdadnanengg/keel-skills -g -a claude-code
```

`-g` installs for your user, so nothing is added to your project. `-a` names the agent; leave it out and the installer asks which agents to install for. Without `-g` the kit goes into the project and adds `.agents/`, `.claude/` and `skills-lock.json` to it: commit them before you run `keel-feature`, which wants a clean folder.

**By hand:** run these in a Bash shell. They install into the Claude Code skills folder. For another agent, copy the `skills/keel-*` folders into its skills folder instead.

```sh
git clone https://github.com/mdadnanengg/keel-skills.git
mkdir -p ~/.claude/skills
cp -r keel-skills/skills/keel-* ~/.claude/skills/
```

### 2. Set up your project

A Keel skill starts only when you type it. In Claude Code, type a slash and the skill's name:

```text
/keel-setup
```

Run it once in your project, and commit the file it changes through a pull request.

### 3. Run it for each piece of work

```text
/keel-ticket <what you want, in plain words>
/keel-feature <ticket number>
/keel-ship
```

### Only want the principles?

Open [guidelines.md](skills/keel-setup/guidelines.md) and paste its content into your project's `CLAUDE.md` or `AGENTS.md`.

### Agents

Keel was tried in Claude Code. Any other agent is untested, and may start a skill without being asked. If you try Keel in another agent, please report how it went: [CONTRIBUTING.md](CONTRIBUTING.md) says how.

## Credits

The four principles are written here in Keel's own words. They come from [Andrej Karpathy's public notes on coding with agents](https://x.com/karpathy/status/2015883857489522876).

Thanks to Abdul Raheman Anas.

### Contributors

A merged change or a useful run report puts your GitHub handle here. [CONTRIBUTING.md](CONTRIBUTING.md) says how.

- Mohammad Adnan

## Licence

[MIT](LICENSE)
