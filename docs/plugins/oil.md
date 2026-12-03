---
title: Oil Plugin
description: oil.nvim-inspired directory buffers — open, edit paths, sort, hidden files, trash, and splits.
---

# Oil Plugin

**Help query:** "What does the oil plugin do?" / "How do I use oil in Volt?"

The **oil** plugin provides directory manipulation buffers inspired by oil.nvim. Open a directory as an editable buffer, preview entries, open splits, cycle sort modes, toggle hidden files/trash, and jump to workspace or git worktree roots.

| | |
| --- | --- |
| Package name | `oil` |
| Module | `user/oil.odin` |

## What it does

- Open directories (including parent and workspace root) as buffers
- Open entries in the current pane, splits, or a new pane
- Preview, refresh, cycle sort, toggle hidden/trash
- Set roots and open git worktrees

## Commands

| Command | Description |
| --- | --- |
| `oil.open-directory` | Opens a directory in an oil buffer. |
| `oil.open-parent` | Opens the parent directory. |
| `oil.open-entry` | Opens the entry under the cursor. |
| `oil.open-vertical-split` | Opens the entry in a vertical split. |
| `oil.open-horizontal-split` | Opens the entry in a horizontal split. |
| `oil.preview-entry` | Previews the entry under the cursor. |
| `oil.refresh` | Refreshes the oil buffer. |
| `oil.close` | Closes the oil buffer. |
| `oil.open-workspace-root` | Opens the workspace root in oil. |
| `oil.set-root` | Sets the oil root from the current entry. |
| `oil.show-help` | Shows oil help. |
| `oil.cycle-sort` | Cycles oil sort mode. |
| `oil.toggle-hidden` | Toggles hidden files. |
| `oil.toggle-trash` | Toggles trash behavior. |
| `oil.git-worktree` | Opens a git worktree flow. |

## Keybindings

| Chord | Command | Scope |
| --- | --- | --- |
| `g w n` | `oil.git-worktree` | Workspace (Normal) |

## Notes

Most oil chords (Enter, preview, hidden toggle, and similar) come from `config/oil.yaml` defaults rather than package keybindings. Edit that YAML to rebind without rebuilding.
In the Odin rewrite (the repo root), `-` (`oil.open-directory`) is contextual (`libs/editor/vim.odin`, `libs/editor/workspace.odin`):

- From a **file**, `-` lists the file's own directory with the cursor on that file.
- From a **directory listing**, `-` goes up to the parent directory.
- Anywhere else, `-` lists the Workspace root.

### Listing keys

These keys work only while a directory listing is focused (Normal mode). They live in the `Oil` keymap scope (`user/oil.odin`), so every other chord falls through to the usual bindings.

| Key | Command | Effect |
| --- | --- | --- |
| `g .` | `oil.toggle-hidden` | Show or hide dot entries |
| `g s` | `oil.cycle-sort` | Cycle the sort: name, name descending, most recent first |
| `g p` | `oil.preview-entry` | Show the entry in the next Pane; focus stays on the listing |
| `ctrl+\` | `oil.open-vertical-split` | Open the entry in a vertical split |
| `ctrl+\|` | `oil.open-horizontal-split` | Open the entry in a horizontal split |
| `g o` | `oil.open-external` | Open the entry with the program Windows associates with it |
| `g R` | `oil.refresh` | Re-read the listing from disk |
| `g ?` | `oil.show-help` | Show the oil keys |
| `g \` | `oil.toggle-trash` | Send deletes to the Recycle Bin, or delete permanently |

A Workspace holds at most two Panes (see [Pane](/plugins/pane)). With two Panes already open, `ctrl+\` and `ctrl+|` open the entry in the other Pane instead of splitting.

To rebind them from the User Library, bind with scope `.Oil` (see [Change keybindings](/guides/change-keybindings)).

### Options

The `[oil]` section of the [config file](/configuration#config-file) sets how listings start:

```toml
[oil]
show_hidden = false # show dot entries
sort = "name" # "name", "name-desc" or "recent"
trash = true # deletes go to the Recycle Bin
```

### Edit to apply

A Directory Buffer is editable text. Edit the names, then `:w` (or `:wq`) applies the edit to disk (`libs/editor/oil_edit.odin`). Volt compares the names against the listing as it was loaded:

- **New names are created.** `name/` makes a directory; `a/b.txt` creates the missing parent directories.
- **Removed names are deleted.** Directories are removed with their contents.
- **Renames and moves.** When as many names were removed as added, they pair up in order as renames (`old.txt` → `new.txt`, or `old.txt` → `sub/old.txt` to move). A file cannot be renamed to a directory path (trailing `/`), and a rename whose target exists fails.
- **Deletes go to the Recycle Bin.** By default deleted entries are moved to the Recycle Bin, so the save applies at once and logs `oil: moved <name> and N more to the Recycle Bin`.
- **Permanent deletes ask first.** With trash off (`g \` or `[oil] trash = false`), a save that deletes anything logs `oil: this deletes <name> and N more. :w again to apply` and changes nothing. A second `:w` of the same text applies it.
- **Refused names.** Duplicate names, absolute paths, and names with `..` or `.` segments, empty segments, `:`, or backslashes are refused with an `oil:` message; nothing is changed.

After applying, the listing reloads from disk with the cursor kept, and the log shows `oil: applied N change(s)`. If one change fails, Volt stops there, reloads the listing, and logs the failure.

An edited listing shows ` [+]` in the statusline, and `buffer.close` / quit warn about unsaved changes as they do for files.

## Related pages

- [Builtin plugin catalog](/plugins/catalog)
- [Edit a plugin](/user-packages/edit-plugin)
- [Plugin concepts](/user-packages/concepts)
