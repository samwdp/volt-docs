---
title: Multicursor Plugin
description: Multiple cursor editing — add next/previous match and select all matches.
---

# Multicursor Plugin

**Help query:** "What does the multicursor plugin do?" / "How do I use multicursor in Volt?"

The **multicursor** plugin adds multiple-cursor style selections: add the next or previous match under the cursor, or select all matches, then edit them together through the vim edit pipeline.

| | |
| --- | --- |
| Package name | `multicursor` |
| Module | `user/multicursor.odin` |

## What it does

- Add the next matching selection
- Add the previous matching selection
- Select all matches of the current selection

## Commands

| Command | Description |
| --- | --- |
| `multicursor.add-next-match` | Adds the next match as a cursor/selection. |
| `multicursor.add-previous-match` | Adds the previous match as a cursor/selection. |
| `multicursor.select-all-matches` | Selects all matches. |

## Keybindings

| Chord | Command | Scope |
| --- | --- | --- |
| `g n` | `multicursor.add-next-match` | Workspace Normal/Visual |
| `g N` (`g` `Shift+n`) | `multicursor.select-all-matches` | Workspace Normal/Visual |
| `n` / `p` | add next / previous match | Multicursor Normal/Visual |
| `Escape` | `multicursor.clear` | Multicursor Normal |

## Notes

Actions flow through `editor.vim.edit` hooks with multicursor details.
Multicursor Mode is a visible **Minor Mode** while linked cursors exist on the focused Buffer (`libs/editor/multicursor.odin`, bindings in `user/multicursor.odin`):

- **Enter.** The first `g n` seeds the mode from the word under the cursor (including when the cursor sits at end-of-line or just past the last character of a word, like Vim `*`), then adds the next whole-word match; a second `g n` in Workspace scope adds another match. `g N` seeds and places a cursor at every remaining exact match of that word. Leaving Visual back to Normal also clears the mode.
- **While active.** The statusline mode chip shows **MULTICURSOR** (aqua chip: theme tokens `ui.modeline.mode.multicursor.foreground` / `background`). Every linked match — including the seed — gets a translucent wash (`ui.multicursor.match`, falling back to `ui.yank-flash`) so the text stays readable. Bare `n` / `p` add the next / previous match (wrapping); other Vim motion still works.
- **Mirrored edits.** Any edit that touches the primary match is replayed at every other match as one undo step: typing in Insert, `Backspace`, `x`, `a…`, and operators such as `cw`, `ciw`, `caw` and `dw`, even when they reach past the word (the trailing space of `caw` / `dw`). An edit entirely before or after the match ends the mode. The chip stays **MULTICURSOR** through Insert edits.
- **Leaving.** `Escape` from Insert returns to Normal and **keeps** the linked cursors. `Escape` in Multicursor Normal clears them (`multicursor.clear`).
- Secondary cursors draw as outlined cells on top of the washes.

## Related pages

- [Builtin plugin catalog](/plugins/catalog)
- [Edit a plugin](/user-packages/edit-plugin)
- [Plugin concepts](/user-packages/concepts)
