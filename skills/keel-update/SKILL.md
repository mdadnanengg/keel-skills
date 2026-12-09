---
name: keel-update
description: Shows how the installed Keel skills differ from the latest version and updates them after a yes. Run to bring Keel up to date.
disable-model-invocation: true
---

# keel-update

Bring the installed Keel skills up to date without losing an edit.

## Inputs

None. The skill works out how Keel was installed, and asks when it cannot tell.

## Workflow

Ask with the agent's question dialog when it has one and a numbered list otherwise, recommended answer first. A command that fails, or says that it failed, is shown as it is and ends the run.

1. **Find the install.** Its installed folders are normally this skill's folder and the `keel-*` folders beside it. With the installer they also include any under `.agents/skills`, in the home folder for a global install or the project for a project one, where its update writes too.
   - *Installer:* its record lists the Keel skills and the repository they came from. A project install has `skills-lock.json` at the project root. A global one has `.agents/.skill-lock.json` in the home folder, or `skills/.skill-lock.json` under `$XDG_STATE_HOME` when that is set.
   - *Hand copy:* no record covers these folders. They were copied from a clone, which holds `skills/keel-update/SKILL.md`.

   If it cannot tell, or finds more than one install, ask which. For a hand copy, ask where the clone is unless the user has said. Done when: the method, the installed folders and the record or the clone are known.

2. **Show what would change,** writing nothing in the installed folders. The latest version is the default branch of the clone's remote, or of the repository the record names (the record's `ref` instead, when it has one).
   - *Hand copy:* look at the clone first, with `git --no-optional-locks status`. If it has local changes (untracked files included), commits its remote lacks, or a merge or rebase in progress, show them and end the run, with no fetch and no pull. Ask the remote for its default branch and that branch's commit (`git ls-remote --symref origin HEAD`). Another branch checked out ends the run the same way. Fetch only when the clone lacks that commit, then read the latest files from that commit.
   - *Installer:* read the latest files with `gh`, saving none.

   Compare each installed `keel-*` folder with the latest one, file by file, line endings aside. A file only the latest version has is a difference.
   - A differing file is **edited** when it matches no earlier version of that file either: in the clone's history for a hand copy, or in the repository's commits to that file, read with `gh`, for the installer. When that cannot be told, the file counts as edited.
   - A file the latest version does not have is named and left, and is not a difference.
   - A Keel skill that is not installed is a difference for a hand copy. With the installer it is only named: the user chooses whether to add it.

   With nothing different, say "Keel is up to date" and end the run. Otherwise list each skill that differs, in plain words: what changes, which files are new and which are edited. Done when: the list is shown, or the run has ended.

3. **Ask:** update (recommended), show details, or cancel. "Show details" shows the differences file by file, then asks again. "Cancel" ends the run with the installed skills as they were. Done when: the user has answered update or cancel.

4. **Update.** First take the edited files one at a time: show the differences and ask to keep mine (recommended) or replace. Nothing is written until each has an answer. Then use the matching method:
   - *Hand copy:* fast-forward the clone to the latest commit with `git merge --ff-only`. Then copy from its `skills/keel-*` folders into the installed ones, only the files that differ and were not kept.
   - *Installer:* the installer replaces whole folders, so a skill with a kept file, or with a file the latest version lacks, stays out of its update: write that skill's differing files that were not kept from the latest version yourself. Name the rest of the differing skills in the command, `npx skills update <names> -g` for a global install, or `-p` from the project root for a project one. Never run it without names, which updates every installed skill, whatever its source. With no skill to name, do not run it.

   Compare again. A file that still differs and was not kept, as in a skill the installer counts as current, is written from the latest version. Done when: the installed skills match the latest version, apart from files the user chose to keep.

5. **Report** each skill that changed, with its files, and each file kept. If `guidelines.md` changed, name `keel-setup` as the way to refresh a project's Keel block. Done when: the report is in the chat.

## Safety rules

- No command that can discard work or rewrite history is run. A clone with local changes is shown and left alone.
- An edited installed file is replaced only after a yes for that file.
- Only the kit's own folders are touched: the clone and the installed `keel-*` folders. The one exception is the installer's record file, which the installer writes itself.

## Output

The list of skills that changed, with any file kept, or "Keel is up to date". A run that stops earlier says why, and what had already changed.

## Next

`keel-setup`, only when the guidelines changed.
