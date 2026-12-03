---
title: Workspace Dock Plugin
description: Vertical workspace dock listing open workspaces with j/k navigation and Ctrl+d delete.
---

# Workspace Dock Plugin

**Help query:** "What does the workspace-dock plugin do?" / "How do I use workspace-dock in Volt?" / "How do I delete from the workspace dock?"

The **workspace-dock** plugin shows a vertical dock listing open workspaces. Toggle it, move with `j`/`k`, and delete the selected workspace with `Ctrl+d` (runs `workspace.delete`).

| | |
| --- | --- |
| Package name | `workspace-dock` |
| Module | `user/workspace_dock.odin` |

## What it does

- Toggle the workspace dock (when it is not permanently docked)
- Move selection to the next/previous workspace entry
- Delete the selected workspace from the dock

## Commands

| Command | Description |
| --- | --- |
| `workspace.dock.toggle` | Shows or hides the workspace dock when it is not permanently docked. |
| `workspace.dock.previous` | Moves to the previous workspace in the dock list. |
| `workspace.dock.next` | Moves to the next workspace in the dock list. |

## Keybindings

| Chord | Command | Scope |
| --- | --- | --- |
| `j` | `workspace.dock.next` | WorkspaceDock |
| `k` | `workspace.dock.previous` | WorkspaceDock |
| `Ctrl+d` | `workspace.delete` | WorkspaceDock |

## Notes

Dock visibility preferences live under `ui.workspace_dock` in config (`WorkspaceDockConfig`: side and whether permanently docked). Pair with `workspace.switch` for the open-workspace / project picker (`Ctrl+d` delete there too).

draws the Workspace Dock as a left column about 24 columns wide (`libs/app/panes.odin`, commands in `user/workspace_dock.odin`).

- `workspace.dock.toggle` (`space t d`) shows or hides it; `workspace.dock.focus` (`Ctrl+h` in Normal) shows and focuses it.
- It lists open Workspaces under a `WORKSPACES` heading; the Default Workspace is labelled `default`. The active Workspace is highlighted.
- While focused, an accent edge (`ui.cursor`) marks its right side. `j` / `k` switch to the next / previous Workspace; `Escape` or `Ctrl+l` returns focus to the Workspace.
- `Ctrl+d` while it is focused deletes the selected Workspace (`workspace.delete`).
- Clicking a row switches to that Workspace.
- Theme tokens: `ui.dock.background` (else `ui.gutter`), `ui.dock.selection` (else `ui.selection`).

## Related pages

- [Workspace Plugin](/plugins/workspace)
- [Builtin plugin catalog](/plugins/catalog)
- [Edit a plugin](/user-packages/edit-plugin)
- [Plugin concepts](/user-packages/concepts)
