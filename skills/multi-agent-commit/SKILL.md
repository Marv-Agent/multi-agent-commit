---
name: multi-agent-commit
description: Commit one agent's work from a working tree that several coding agents edit at the same time, including files they both changed, and prove the commit builds on its own. Use when committing a finished task while other agents are still running, when git status shows changes from more than one task, or when a file contains another agent's half-finished work.
---

# Committing one agent's work from a shared working tree

When a lead agent runs several workers in one checkout, their changes interleave. Each commit should contain exactly one task's work and **pass the project's checks on its own**, without anyone else's uncommitted changes.

## 1. Sort the changes

```bash
git status --short && git diff --stat
```
Classify every file:
- **mine:** only this task touched it
- **theirs:** another agent's WIP, leave it alone
- **mixed:** both touched it

Use the worker's report and `git diff <file>`. If unsure, ask the worker; don't guess.

Never sweep in: large media or renders, build outputs, debug-only scripts, raw screenshots/logs, or files over ~20 MB that aren't in Git LFS.

## 2. Stage

- **Mine:** `git add <files>`. Include sidecar files new code needs (e.g. Godot `.uid`, Unity `.meta`).
- **Mixed:** stage a filtered copy without touching the working file:
  ```bash
  cp src/main.gd /tmp/stage/main.gd        # edit the copy: delete the other agent's hunks
  h=$(git hash-object -w /tmp/stage/main.gd)
  git update-index --cacheinfo 100644,$h,src/main.gd
  git diff --cached src/main.gd            # confirm only this task's hunks are staged
  ```
  For simple splits: `git diff <file> > p.patch`, edit the patch, `git apply --cached p.patch`.

## 3. Prove it stands alone

```bash
git stash push --keep-index -u -- ':!big-media-dir'   # hide everything unstaged
<project check>          # e.g. build, type-check, test suite, godot --check_scripts
git stash pop
```
If the check fails only in isolation, the staged code depends on unstaged work. Either stage that dependency (if it belongs to this task) or unstage the dependent file and commit it later with its owner. **Always** `git stash pop`, even after a failure, and confirm `git stash list` is back to what it was.

## 4. Commit and push

One commit per task, with a message that says what the user gets plus bullets with test results. Follow the repo's author/attribution conventions. If the first push of LFS objects fails, retry once before investigating.

## 5. After

- `git status`: the other agents' files must still be modified and untouched.
- Tell the agents whose shared files you committed partially, so they don't re-add or revert your hunks.
- Report the commit hash and checks run to the user.
