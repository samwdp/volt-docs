---
title: Workspace Plugin
description: Workspace creation (+ Create New), switching, deletion, cloning, file listing, search, marks, windows, and formatting.
---

# Workspace Plugin

**Help query:** "What does the workspace plugin do?" / "How do I switch workspaces?" / "How do I create a new project workspace?" / "How do I delete a workspace from the picker?"

The **workspace** plugin manages Volt workspaces: create/switch/delete/clone, open the worktree dashboard, list Git-visible files, search the project, save, format, window focus, and numbered marks.

| | |
| --- | --- |
| Package name | `workspace` |
| Module | `user/workspace.odin` |

## What it does

- Create or focus a workspace from the project picker, including `+ Create New`
- Switch among open workspaces and discovered projects (`workspace.switch`)
- Delete a workspace (dock, delete picker, or `Ctrl+d` in the switch picker)
- Clone remotes into an oil directory; show checked-out worktrees
- List files visible to Git; search text across the active workspace
- Save buffers, format (preferring LSP when available), and move window focus
- Mark / unmark workspaces and jump to numbered mark slots

## Commands

| Command | Description |
| --- | --- |
| `workspace.new` | Creates or focuses a workspace from the project picker. |
| `workspace.switch` | Switches to an open workspace or opens a discovered project. |
| `workspace.delete` | Deletes the selected or focused workspace, or opens the delete picker. |
| `workspace.dashboard` | Shows checked-out git worktrees for the active workspace. |
| `workspace.clone` | Clones a remote repository (bare or full) into an oil directory under a project root. |
| `workspace.list-files` | Lists the current workspace files that are visible to Git. |
| `workspace.search` | Searches text across files in the active workspace. |
| `workspace.save` | Saves all modified file buffers in the active workspace. |
| `workspace.scratch` | Focuses the Workspace Scratch Buffer (`*scratch*`), creating it if missing . |
| `workspace.next` | Switches to the next open Project Workspace in open order. |
| `workspace.previous` | Switches to the previous open Project Workspace in open order. |
| `workspace.mark` | Adds the active Project Workspace root to the Mark List. |
| `workspace.unmark` | Removes the active Project Workspace root from the Mark List. |
| `workspace.marks` | Opens the app-wide Mark List as an editable buffer. |
| `workspace.marked-1` … `workspace.marked-4` | Jumps to Mark List slots 1–4. |
| `workspace.worktree-remove` | Force-removes the selected Worktree from disk after closing matching Project Workspaces. |
| `workspace.format` | Formats the active file buffer, preferring LSP formatting when available. |
| `workspace.window-left` / `down` / `up` / `right` | Moves focus to the neighboring window (wraps). |

## Keybindings

_No package-level keybindings declared (may be bound from vim leader maps or YAML)._

Picker extras on `workspace.switch`: `Ctrl+d` runs `workspace.delete`. See also [Workspace Dock](/plugins/workspace-dock) for dock `j` / `k` / `Ctrl+d`.

## Create a new project

`workspace.new` and `workspace.switch` include a `+ Create New` row. The `+` prefix matches the worktree dashboard row `+ new worktree`. The row is always the first item in the unopened-projects section: after already-open projects on `workspace.new`, and after the divider on `workspace.switch`.

Choosing it opens an [oil](/plugins/oil) directory buffer at the first project search root (`config/workspace.yaml`). Add one new directory there (a line with a trailing `/`). Volt runs `git init` in that directory and opens it as a project workspace. Adding a file in that oil buffer does not run `git init`. Closing the oil buffer cancels the pending create.

## Clone a remote (`workspace.clone`)

`workspace.clone` walks this oil flow:

1. **Git URL.** A line prompt asks for the remote URL.
2. **Bare?** A bare `y` / `N` prompt chooses a bare clone (`git clone --bare`) or a full working tree.
3. **Oil at a project root.** Volt opens an [oil](/plugins/oil) directory listing at the first project search root and inserts a suggested directory name (from the URL’s last path segment, without `.git`). Edit the name if needed.
4. **Clone.** Press `Esc` (not `:w`) to run streamed `git clone` (with `--bare` when you answered yes). On success Volt opens the clone as a Project Workspace.
5. **Bare follow-up.** For a bare clone, Volt also runs `git config --replace-all remote.origin.fetch 'refs/heads/*:refs/remotes/origin/*'` in the new root, then opens [`workspace.dashboard`](#worktree-dashboard) so you can add worktrees.

## Worktree dashboard

`workspace.dashboard` lists git worktrees for the active Project Workspace. The first row is `+ new worktree` (same `+` prefix as `+ Create New` in the project pickers). Choosing an existing worktree opens it as a project workspace. On the dashboard picker, `Ctrl+d` runs [`workspace.worktree-remove`](/plugins/picker#provider-extras-examples) on the selected row.

### Add a worktree (`+ new worktree`)

The create row follows this oil flow:

1. **Oil at the git common directory.** Volt opens a vertical split with an [oil](/plugins/oil) directory listing at the repository’s git common directory (the bare repo or main checkout parent).
2. **Fresh branches.** Volt runs `git fetch --prune`, then opens a branch picker with remote and local refs.
3. **Pick a branch.** After you choose a branch, the oil buffer gets a new line and Insert mode so you can type the worktree directory name (relative to the oil root, or an absolute path).
4. **Create.** Press `Esc` (not `:w`) to run `git worktree add` and open the new checkout as a Project Workspace.

From an oil buffer you can start the same branch-and-path flow with `oil.git-worktree` (`g w n` in Workspace Normal mode). See [Oil](/plugins/oil).

## Notes

Many chords are provided by the vim leader map (`Space w`, `Space p`, window `Ctrl+h/j/k/l`, and similar). Project discovery roots live in `config/workspace.yaml`. Closing a workspace tears down Owned Processes tagged to that workspace (terminals, jobs, language tooling) via Process Launch / Process Registry.

runs project search and project discovery in the background (`libs/editor/search_async.odin`, `libs/editor/projects.odin`), so neither freezes the UI:

- **`workspace.search`.** With an empty query the picker shows `(type to search the project)`. Typing a query runs `git grep -F -i` (fixed string, case-insensitive) in the project root as a background Owned Process, 150 ms after the last keystroke; a newer query stops a running one. The picker shows `(searching…)` until the results replace it as `path:line: text` rows.
- **`workspace.switch`.** Lists the open workspaces first, each as `name open · <root>`. After them come all known projects that are not open; choosing one opens it as a project workspace.
- **`workspace.new`.** Lists all known projects, open ones first, each open one tagged `· open`.
- **Shared project list.** Known projects are read from and written to `projects.json` in the [state directory](/configuration) (`%LOCALAPPDATA%\volt` unless `VOLT_STATE_DIR` is set). The saved list shows at once; a background thread rescans the project roots, re-saves the file when it finishes, and refreshes an open picker.
- **Repositories and worktrees.** A folder with a `.git` directory is a repository. A folder with a `.git` file is a git worktree, and its row says `worktree of <repo>`. The scan does not descend into either.
- **What is scanned.** Dot directories are scanned. Folders starting with `$`, plus `node_modules`, `target`, `System Volume Information` and `.git`, are skipped. `$RECYCLE.BIN` entries in a saved `projects.json` are ignored.
- **Project roots.** Set in the `[workspace]` section of the config file (`roots`, `depth`); without it Volt searches `P:\`, `W:\` and your home directory, 4 levels deep. See [Configuration](/configuration#config-file).
- **Mark List.** Kept in `marked-workspaces.txt` in the state directory, the state directory.
- **Scratch buffer.** A newly created Project Workspace always includes a `*scratch*` Scratch Buffer. `workspace.scratch` focuses it; closing that buffer removes it from the Workspace, and running `workspace.scratch` again creates a fresh one.

## Related pages

- [Workspace Dock Plugin](/plugins/workspace-dock)
- [Picker Plugin](/plugins/picker)
- [Builtin plugin catalog](/plugins/catalog)
- [Edit a plugin](/user-packages/edit-plugin)
- [Plugin concepts](/user-packages/concepts)
