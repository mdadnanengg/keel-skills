# Contributing to Keel

Help is welcome, and most of it needs no code. If you have a question, open an issue.

## Ways to help

Easiest first.

- **Report a run.** Try Keel in a coding agent, or on a case nobody has run yet, and say what happened in the issue that asks for it. No code is needed.
- **Fix something.** Pick an open issue, say in it that you are taking it, and send one pull request for it.
- **Suggest something.** Open an issue first. A new skill is not added by a pull request: Keel is five skills on purpose.

Good places to start are the open issues labelled [good first issue](https://github.com/mdadnanengg/keel-skills/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22) and [help wanted](https://github.com/mdadnanengg/keel-skills/issues?q=is%3Aissue+is%3Aopen+label%3A%22help+wanted%22).

## Before you change a skill

Read [AGENTS.md](AGENTS.md) first. It holds the rules for a change, and they are not repeated here. Three things it does not say:

- Files have a line limit, and a change stays inside it: 120 lines for a `SKILL.md` (80 for `keel-update`), 70 for `guidelines.md`, 60 for each checks file, 25 for `AGENTS.md` and 40 for this file.
- Text is written fresh. Nothing is copied from another kit or skill.
- Examples use the made-up bookstore.

## How a change is checked

This repository has no CI. In your pull request, list each acceptance criterion of the issue with how you checked it, and say plainly what you did not run.

## Credit

A merged change or a useful run report puts your GitHub handle in the README's [Contributors](README.md#contributors) list.
