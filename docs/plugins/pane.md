---
title: Pane Plugin
description: Pane layout — split horizontal/vertical, close splits, and switch split focus.
---

# Pane Plugin

**Help query:** "What does the pane plugin do?" / "How do I use pane in Volt?"

The **pane** plugin exposes split layout commands. It emits host `ui.pane.*` hooks for horizontal/vertical splits, closing the focused split, and switching splits. Golden-ratio sizing can be configured under `ui.pane` in YAML.

| | |
| --- | --- |
| Package name | `pane` |
| Module | `user/pane.odin` |

## What it does

- Split the active workspace horizontally or vertically
- Close the focused split
- Switch between splits

## Commands

| Command | Description |
| --- | --- |
| `pane.split-horizontal` | Splits the active workspace horizontally. |
| `pane.split-vertical` | Splits the active workspace vertically. |
| `pane.close` | Closes the currently focused split. |
| `pane.switch-split` | Switches focus between splits. |

## Keybindings

_No package-level keybindings declared (may be bound from vim leader maps or YAML)._

## Notes

Vim leader often binds `Space d w` to `pane.close`. Pane layout preferences live in `config/ui.yaml`.

draws every Pane of the active Workspace (`libs/app/panes.odin`, commands in `user/pane.odin`).

- `pane.split-horizontal` (Vim Normal `|`, or `F2` in any mode) stacks Panes top to bottom; `pane.split-vertical` (Vim Normal `\`) puts them side by side. The new Pane shows the same Buffer and takes focus.
- **Two Panes at most.** A Workspace holds at most two Panes (`MAX_PANES` in `libs/editor/pane.odin`). Splitting while two Panes are open does nothing; [Oil](/plugins/oil#listing-keys)'s open-in-split keys then open the entry in the other Pane.
- Panes are separated by a 1px line (`ui.pane.separator`, falling back to `ui.border`).
- Only the focused Pane shows the cursor and overlays (completion, hover, and similar). Page size, `H`/`M`/`L`, and wrap follow the focused Pane.
- `pane.close` (`space d w`) closes the focused Pane; the previous one takes focus. The last Pane cannot be closed.
- `pane.focus-next` (`Tab` in Normal mode) moves focus to the next Pane, wrapping to the first.
- `pane.switch-split` swaps the focused Pane with the next one; focus stays on the same Buffer.

### Mouse

Mouse input is handled in `libs/app/mouse.odin` and `libs/editor/mouse.odin`:

- **Click** focuses the Pane under the pointer and places the cursor.
- **Double-click** selects a word; **triple-click** selects a line.
- **Drag** selects. Holding the drag past a Pane edge keeps scrolling.
- **Shift+click** extends the Visual selection.
- **Wheel** scrolls the Pane under the pointer, 3 lines per notch, without moving focus or the cursor. Touchpad fractions add up instead of being dropped. In a terminal (Normal mode) the wheel scrolls the scrollback; in the picker it moves the selection.
- Clicking a [Workspace Dock](/plugins/workspace-dock) row switches to that Workspace.

### Scrollbar

Scrollable Panes show a thumb on the right edge, sized to the visible share of the Buffer (`libs/app/scrollbar.odin`, token `ui.scrollbar`, else `ui.modeline.muted`). The track also carries ticks for errors and warnings, so problems off screen show.

**Limitations:** a Workspace holds at most two Panes in one orientation (no nested splits); to change the orientation, close one Pane and split again. The same Buffer shown in two Panes shares one scroll position and cursor.

## Related pages

- [Builtin plugin catalog](/plugins/catalog)
- [Edit a plugin](/user-packages/edit-plugin)
- [Plugin concepts](/user-packages/concepts)
