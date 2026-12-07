---
title: Markdown Pretty Plugin
description: Conceals Markdown syntax markers and swaps Nerdfont Material icons in markdown buffers, with anti-conceal on the cursor and Visual selection.
---

# Markdown Pretty Plugin

**Help query:** "What is Markdown Pretty?" / "How do I toggle Markdown Pretty?" / "markdown.pretty.toggle"

**Markdown Pretty** rewrites how markdown buffers paint: conceal ATX heading markers, list markers, thematic breaks, links, and task boxes, and swap in Nerdfont Material (NFM) icons. Ordered lists keep their digits visible and use the numbered-list icon (`MD_FORMAT_LIST_NUMBERED`), not a bullet. On the cursor line and across a Visual selection, concealed text shows the raw source so you can edit markers without fighting the overlay.

| | |
| --- | --- |
| Package name | `markdown_pretty` (Odin User Library) |
| Module | `user/markdown_pretty.odin` |
| Module | `user/lang/markdown.odin` (command + icons; paint in `libs/…`) |

## What it does

- Conceal markdown markers (`#`, `-`, `1.`, `---`, link/image syntax, task checkboxes) in display text while keeping the buffer source canonical
- Replace concealed markers with NFM icons (headings, bullets, numbered lists, checkboxes, horizontal rules, links, images)
- Keep ordered-list digits (`1.`, `2.`, `1)`) visible; unordered lists use the bulleted icon
- Anti-conceal: show raw source on the cursor line and on every line in a Visual selection
- Toggle Pretty on or off per session (`markdown.pretty.toggle`); enabled by default
- Auto-align the Markdown table under the cursor while you edit (see [Table editing](#table-editing))

## Table editing

With Pretty on, a Markdown table under the cursor is re-aligned automatically in `markdown` File and Scratch Buffers. A table is a run of contiguous `| ... |` lines with a header row, a `---` delimiter row, and at least 2 columns.

| Key | Mode | Inside a table |
| --- | --- | --- |
| typing, `Backspace`, `Delete` | Insert | Re-format the whole table; the cursor stays in its cell. A space typed inside a body cell defers formatting so you can separate words. |
| `Enter` | Insert | Add an empty row below the current row (below the delimiter when on the header). |
| `Tab` | Insert | Move to the next cell; on the last cell, add a new column. |
| `Tab` | Normal | Jump to the next body cell, skipping the delimiter row and wrapping to the first cell. Outside a table `Tab` still runs `pane.focus-next`. |

- Delimiter alignment markers (`:--`, `--:`, `:-:`) are preserved.
- Every column is padded to at least 3 characters wide.
- Table editing is off in [Multicursor Mode](/plugins/multicursor).

## Commands

| Command | Description |
| --- | --- |
| `markdown.pretty.toggle` | Toggle Markdown Pretty conceal and icons for the active markdown buffer. |

## Keybindings

| Chord | Command | Scope |
| --- | --- | --- |
| `leader mp` (default Space) | `markdown.pretty.toggle` | Workspace (Normal) |

The Odin `markdown_pretty` Builtin Plugin does not ship a package keybinding yet; run the command by name or bind it in config.

## Notes

- Pretty applies only when the buffer language is `markdown`.
- Ordered lists use `MD_FORMAT_LIST_NUMBERED` for both `list_marker_dot` and `list_marker_parenthesis`.

implements Pretty end-to-end:

- **Package** — `build_markdown_pretty_package()` in `user/markdown_pretty.odin` registers `markdown.pretty.toggle` (`auto_load = true`).
- **Planner** — `libs/markdown/pretty.odin` scans buffer text, builds per-line conceal ranges and icon placements, and maps tree-sitter node kinds to NFM glyphs via `default_icons()`.
- **Paint** — `libs/editor/markdown.odin` builds a one-shot plan per paint pass; `libs/app/app.odin` substitutes display lines when Pretty is active.
- **Tables** — `libs/markdown/table.odin` parses and formats tables; `libs/editor/markdown_table.odin` applies format, new-row, and Tab moves from `libs/editor/vim.odin`.
- **Toggle** — `markdown_pretty_toggle` flips `editor.markdown_pretty_off` (Pretty on when the flag is false).
- **Tests** — `plays/markdown_pretty_test.odin` covers ordered-list digits, icon choice, anti-conceal, and the toggle command; `plays/markdown_table_test.odin` covers table editing.

## Related pages

- [Builtin plugin catalog](/plugins/catalog)
- [Edit a plugin](/user-packages/edit-plugin)
- [Plugin concepts](/user-packages/concepts)