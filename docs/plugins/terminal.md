---
title: Terminal Plugin
description: Builtin terminal buffers and popup terminals with configurable shell.
---

# Terminal Plugin

**Help query:** "What does the terminal plugin do?" / "How do I use terminal in Volt?"

The **terminal** plugin opens builtin terminal buffers in the workspace or as a popup. The shell program and args come from `config/ui.yaml` (with platform defaults if unset).

| | |
| --- | --- |
| Package name | `terminal` |
| Module | `user/terminal.odin` |

## What it does

- Open a terminal buffer in the workspace
- Open a terminal in a popup window
- Use a configurable shell (pwsh, nu, $SHELL, and similar)

## Commands

| Command | Description |
| --- | --- |
| `terminal.open` | Opens the builtin terminal buffer. |
| `terminal.popup` | Opens a terminal in a popup window. |

## Keybindings

| Chord | Command | Scope |
| --- | --- | --- |
| `Ctrl+`` | `terminal.open` | Global |

## Notes

Configure `terminal.program` / `terminal.args` under `config/ui.yaml`. See Change the terminal shell.

emulates the terminal in `libs/pty/grid.odin` and `libs/pty/pty.odin`. Full-screen programs (vim, less, htop) work better:

- Scroll regions, plus insert / delete characters and lines.
- Alternate screen: vim or less restore the shell screen when they exit.
- Application cursor keys (arrow keys send what the program asked for).
- 256-colour and truecolour text and backgrounds.
- Replies to cursor-position and device-attribute queries, so prompts and programs that wait for them no longer hang.
- Escape enters Normal mode and freezes the full scrollback into the Buffer so Vim motions, Visual selection, yank, and scroll work like any other Buffer; returning to Insert resumes live PTY sync. In Normal mode the mouse wheel scrolls that frozen scrollback (see [Pane — Mouse](/plugins/pane#mouse)).
- `space o t` (or `` Ctrl+` ``) opens the terminal in a Pane (`terminal.open`); `space o T` opens the popup terminal (`terminal.popup`).
- `:term` / `:terminal` open the terminal popup (`terminal.popup`).
- Each `terminal.open` or `terminal.popup` creates a **new** ConPTY session and Terminal Buffer in the active workspace (many terminals per workspace). Pane buffers are named `*terminal*`, `*terminal-2*`, …; popups use `Terminal`, `Terminal 2`, … Closing that buffer kills only its session. Terminals in other workspaces are untouched.

## Related pages

- [Builtin plugin catalog](/plugins/catalog)
- [Edit a plugin](/user-packages/edit-plugin)
- [Plugin concepts](/user-packages/concepts)
