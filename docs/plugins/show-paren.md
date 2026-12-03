---
title: Show Paren Plugin
description: Highlights the matching delimiter, including HTML/XML tags in html/xml/jsx/tsx buffers.
---

# Show Paren Plugin

**Help query:** "What does the show-paren plugin do?" / "How do I use show-paren in Volt?"

The **show-paren** plugin highlights the matching delimiter under/near the cursor. In HTML/XML/JSX/TSX buffers it also matches tags.

| | |
| --- | --- |
| Package name | `show-paren` |
| Module | `user/show_paren.odin` |

## What it does

- Highlight the matching paren/bracket/delimiter
- Match HTML/XML tags in relevant buffers
- Toggle show-paren highlighting

## Commands

| Command | Description |
| --- | --- |
| `show-paren.toggle` | Toggles matching delimiter highlighting. |

## Keybindings

| Chord | Command | Scope |
| --- | --- | --- |
| `leader sp` (default Space) | `show-paren.toggle` | Workspace (Normal) |

## Notes

Enablement can also be driven by `ui.show_paren_enabled` in config.
draws the matching bracket (`libs/editor/parens.odin`, `libs/app/diagnostics.odin`):

- The bracket at the cursor and its partner get a `ui.show-paren.match` background; an unmatched or wrong partner gets `ui.show-paren.mismatch`.
- Brackets inside strings and comments are skipped when pairing.

## Related pages

- [Builtin plugin catalog](/plugins/catalog)
- [Edit a plugin](/user-packages/edit-plugin)
- [Plugin concepts](/user-packages/concepts)
