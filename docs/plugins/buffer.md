---
title: Buffer Plugin
description: Buffer save, close, close-picker, and line-wrap commands for file-backed buffers.
---

# Buffer Plugin

**Help query:** "What does the buffer plugin do?" / "How do I use buffer in Volt?"

The **buffer** plugin is a thin command surface for everyday file-buffer operations: save, close, open the close picker, and toggle line wrapping. Commands mostly emit host hooks rather than implementing IO themselves.

| | |
| --- | --- |
| Package name | `buffer` |
| Module | `user/buffer.odin` |

## What it does

- Saves the active file-backed buffer to disk
- Closes the active buffer
- Opens the buffer close picker
- Toggles automatic line wrapping on the active buffer

## Commands

| Command | Description |
| --- | --- |
| `buffer.save` | Saves the active file-backed buffer to disk. |
| `buffer.close` | Closes the active buffer. |
| `buffer.close-picker` | Opens the buffer close picker. |
| `buffer.toggle_line_wrap` | Toggles automatic line wrapping for the active buffer. |

## Keybindings

_No package-level keybindings declared (may be bound from vim leader maps or YAML)._

## Notes

Typical leader bindings (from the vim package) also map workspace save / buffer close onto related flows. Prefer the command palette if you are unsure of the chord.

handles File Buffers in `libs/editor/file_io.odin` and `libs/editor/buffer_cmds.odin`:

- **Opening.** Files open with the cursor at the top. CRLF files are edited as LF and saved back with CRLF line endings.
- **Saving.** `buffer.save` (`Ctrl+s`, `space w`) writes through a temp file and rename, so a failed write never truncates the original. `workspace.save` (`space W`) writes only the modified File Buffers of the active workspace.
- **Modified marker.** The statusline buffer name shows ` [+]` while a File Buffer has unsaved changes.
- **Closing with unsaved changes.** `buffer.close` (`space d b`, or `space b d`) on a modified buffer logs `<name> has unsaved changes: save it, or close again to discard them`; closing it again discards the changes. A new edit after the warning re-arms it.
- **Quitting with unsaved changes.** Closing the window while File Buffers are modified logs `N buffer(s) have unsaved changes: save them, or close the window again to quit`; closing the window again quits.
- **Indentation.** Each File Buffer's indent unit comes from its own text when it is clearly tab- or space-indented (counted over the first 2000 lines), else from `[langs.<id>]` in `config/global.toml`, else 4 spaces. A tab-indented file stays tabs even when the config says spaces. Scratch and other non-file Buffers always use tabs. Enter, `o` / `O`, Tab, and Visual `>` / `<` use the unit — see [Vim — Indentation](/plugins/vim#indentation).
- **Format on save.** With `format_on_save = true` for the buffer's language, a save asks the Language Server to format (using the buffer's indent unit) and then saves again. Nothing happens if no server is running for the buffer.
- **Delete and Page keys.** `Delete` in Insert mode (`buffer.delete-forward`) deletes forward, joining the next line at a line end. `PageDown` / `PageUp` (`buffer.page-down` / `buffer.page-up`) move the cursor one page in any mode — see [Vim — Delete and Page keys](/plugins/vim#delete-and-page-keys).
- **From the command line.** `:w`, `:wa`, `:q` / `:bd` (`!` discards), `:wq`, `:e path`, and `:e!` (reload from disk) — see [Vim](/plugins/vim).

Per-language options live in `config/global.toml` (parsed by `libs/settings/settings.odin`); the id is the syntax language id:

```toml
[langs.rust]
indent = 4 # spaces per level (default 4)
use_tabs = false # indent with tabs when the file itself does not decide
format_on_save = false
```

Indentation logic is in `libs/editor/indent.odin`.

## Related pages

- [Builtin plugin catalog](/plugins/catalog)
- [Edit a plugin](/user-packages/edit-plugin)
- [Plugin concepts](/user-packages/concepts)
