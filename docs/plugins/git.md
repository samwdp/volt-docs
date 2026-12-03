---
title: Git Plugin
description: Magit-style git workflows — status, commit, diff, log, stash, and branches as buffers.
---

# Git Plugin

**Help query:** "What does the git plugin do?" / "How do I use git in Volt?"

The **git** plugin surfaces Magit-style git workflows as editor buffers: status, commit, diff, log, stash list, and branches. In-buffer section actions are host-driven beyond the listed open commands.

| | |
| --- | --- |
| Package name | `git` |
| Module | `user/git.odin` |

## What it does

- Open git status (pane or popup)
- Open commit, diff, log, stash, and branches buffers
- Drive section-based git actions inside those buffers

## Commands

| Command | Description |
| --- | --- |
| `git.status` | Shows git status. |
| `git.status-open` | Opens the git status buffer. |
| `git.status-open-popup` | Opens git status in a popup. |
| `git.commit-open` | Opens the git commit buffer. |
| `git.diff` | Opens a git diff buffer. |
| `git.log` | Opens the git log buffer. |
| `git.stash-list` | Opens the stash list. |
| `git.branches` | Opens the branches buffer. |

## Keybindings

_No package-level keybindings declared (may be bound from vim leader maps or YAML)._

## Notes

Default vim leader map includes `Space g s` for `git.status-open`. Buffer names include `*git-status*`, `*git-commit*`, `*git-branches*`, and related buffers.

has a full Magit-style `*git-status*` Buffer. Open it with `git.status` (or `git.status-open`) or `space g s`. Code: `libs/editor/git_status.odin`, `git_keys.odin`, `git_views.odin`, `libs/git/git.odin` and `user/git.odin`.

### Sections

The Buffer shows these sections, in this order. Empty sections are hidden.

1. Status headers: `Head: <branch> <hash> <summary>`, `Merge: <upstream> (ahead N, behind M)`, `Push: <remote>` and `Tag: <tag>`.
2. In progress (a merge, rebase, cherry-pick or revert that is not finished).
3. Staged changes.
4. Unstaged changes.
5. Untracked files (each file listed on its own, so each can be staged or discarded).
6. Stashes.
7. Unpulled and Unpushed commits.
8. Remote.
9. Recent commits (only when there are no unpulled or unpushed lists).
10. Commit.

Each section and row has a codicon. Colours come from the `git.status.*` theme tokens (section headers and counts, header labels and values, entry kinds, paths, commit hashes and summaries, stashes, commands, messages and in-progress state).

The Buffer is read-only: keys that would edit it do nothing. Errors and confirmations show as toasts.

### Plain keys

Keys act on the row under the cursor, in Normal mode, in this Buffer only.

| Key | Action |
| --- | --- |
| `Tab` | On a section header, fold or unfold the section (a folded header ends in ` …`). On a row, open the row's diff. |
| `Enter` | Open the file, show the commit or stash, or commit from the Commit row. |
| `?` | List every key. |
| `g` | Refresh. Because `g` is refresh, `gg` does not jump to the top; use `n`, `p` or `G`. |
| `n` / `p` | Move to the next / previous section. |
| `s` | Stage the file, the selection, the whole section (on a header), or everything. |
| `S` | Stage all changes. |
| `u` | Unstage the file, the selection, or the whole section. |
| `U` | Unstage all changes. |
| `x` | Discard the changes (press twice). On a commit row, reset to that commit (mixed). |
| `a` | Apply the commit at point without committing. |
| `Y` | Show commits not yet in upstream (`git cherry -v`). |
| `q` | Close the status Buffer and the git views. |
| `V`, `v`, `ctrl+v` | Select rows. `s`, `u` and `x` then act on the whole selection. |

### Prefix keys

A prefix key waits 1.2 seconds for a second key, and a toast lists the second keys. An unknown second key falls back to the plain key.

| Prefix | Second keys |
| --- | --- |
| `c` | `c` commit. |
| `P` | `p` push to the push remote, `u` push to upstream. |
| `f` | `p` fetch the push remote, `u` fetch upstream, `a` fetch all remotes. |
| `F` | `u` pull from upstream. |
| `b` | `b` check out a branch (picker), `w` create a worktree for a branch. |
| `d` | `d` most relevant diff for the row, `s` staged, `u` unstaged, `w` worktree, `c` commit at point (or HEAD), `t` stash at point, `r` selected commits (or the commit at point against HEAD), `p` selected files. |
| `l` | `l` log, `h` HEAD, `u` branch with upstream and push remote, `o` another branch, `L` local branches, `b` all branches, `a` everything. |
| `z` | `z` stash index and worktree, `i` index only, `w` worktree only, `x` keep index, `a` apply, `p` pop, `k` drop (press twice), `v` show, `l` stash list. |
| `m` | `m` merge (or continue a merge), `e` merge and edit the message, `n` merge without committing, `s` squash merge, `p` preview, `a` abort. |
| `r` | `p` rebase onto the push remote, `u` onto upstream, `e` onto a branch (or edit the todo of a rebase in progress), `i` interactive, `r` continue, `s` skip, `a` abort, `f` autosquash onto upstream, `m` edit the commit at point, `w` reword the commit at point, `k` drop the commit at point. |
| `A` | `A` cherry-pick (or continue), `a` apply without committing (or abort), `s` skip. |
| `R` | `R` revert (or continue), `v` revert without committing (or abort), `s` skip, `a` abort.  |
| `X` | `m` reset mixed, `s` soft, `h` hard (press twice), `k` keep, `i` reset the index to HEAD, `w` reset the worktree to the index (press twice), `f` restore the file at point from HEAD (press twice). |

Merge, rebase, cherry-pick, revert and reset use the commit at point, or open a branch or commit picker. When no remote is configured, push, pull and fetch ask for one with a picker. `b w` creates the worktree next to the repository (`<repo>-<branch>`) and opens it as a Project Workspace.

### Git views

`*git-diff*`, `*git-log*` and `*git-stash*` show diffs, logs and the stash list, coloured without a tree-sitter grammar.

- `g` runs the view's command again.
- `q` closes the view.
- `Enter` shows the commit or stash on the line (log and stash views).
- In a single-file diff, `s` stages and `u` unstages the hunk under the cursor.

### Commit message

Committing opens `.git/COMMIT_EDITMSG` with git's own template (branch, upstream state and staged files as `#` comments). Save it with `:w` or press `ctrl+c ctrl+c` to commit. `ctrl+c ctrl+k` cancels. A prepared merge or squash message is kept.

### Long operations

Push, pull, fetch, merge, rebase, cherry-pick and revert stream their output in the Popup. On success the Popup closes and the status refreshes. On failure it stays open with git's output.

### Git editor bridge

When git needs an editor (interactive rebase, reword, a revert message, `merge --continue`), it opens the file in Volt and waits. Save it or press `ctrl+c ctrl+c` to continue. Press `ctrl+c ctrl+k`, or close the file without saving, to abort.

### Commands

Every `git.status.*` command is registered, as are `git.diff`, `git.log`, `git.stash-list`, `git.worktree.create`, `git.commit-open`, `git.branches` and `git.status-open`. Run them from the command picker or bind them to keys.

`git.status-open-popup` is not ported: the status always opens in a Pane.

## Related pages

- [Builtin plugin catalog](/plugins/catalog)
- [Edit a plugin](/user-packages/edit-plugin)
- [Plugin concepts](/user-packages/concepts)
