---
title: Autocomplete Plugin
description: Provider-backed autocomplete with async suggestions from LSP, snippets, buffer tokens, plugin completion sources, and more.
---

# Autocomplete Plugin

**Help query:** "What does the autocomplete plugin do?" / "How do I use autocomplete in Volt?"

The **autocomplete** plugin drives insert-mode completion. Providers in the `source` or-group (LSP or a package `Completion_Source` such as the calculator, buffer words, …) compete; higher-priority providers suppress lower ones when they return results. The **snippets** provider has no or-group, so its items always merge after LSP.

| | |
| --- | --- |
| Package name | `autocomplete` |
| Module | `user/autocomplete.odin` |

## What it does

- Trigger a completion popup
- Navigate and accept/cancel candidates
- Order providers so LSP wins in the `source` group when available; snippets always merge

## Commands

| Command | Description |
| --- | --- |
| `autocomplete.trigger` | Triggers autocomplete at the cursor. |
| `autocomplete.next` | Selects the next completion candidate. |
| `autocomplete.previous` | Selects the previous completion candidate. |
| `autocomplete.accept` | Accepts the selected completion; for LSP items also applies `additionalTextEdits` (imports, usings, includes) and keeps the cursor after the primary insert. |
| `autocomplete.cancel` | Cancels the autocomplete popup. |

## Keybindings

| Chord | Command | Scope |
| --- | --- | --- |
| `Ctrl+Space` | `autocomplete.trigger` | Global (Insert) |
| `Ctrl+n` | `autocomplete.next` | Autocomplete |
| `Ctrl+p` | `autocomplete.previous` | Autocomplete |
| `Ctrl+y` | `autocomplete.accept` | Autocomplete |

## Notes

- Accepting an LSP completion resolves the item when the server supports it, inserts the primary text, then applies any `additionalTextEdits` (typical import / using / include fixes from servers such as roslyn-language-server). The caret stays after the primary insert.
- To add a provider for your own plugin, see Autocomplete providers under User packages.

has its own LSP-backed autocomplete (`libs/editor/overlays.odin`, `user/autocomplete.odin`):

- **Opens as you type.** In Insert mode the list opens automatically while you type an identifier, and right after a trigger character the server advertises (for example `.` or `::`), which starts a fresh member list. `Ctrl+Space` (`autocomplete.trigger`) still opens it manually.
- **Incomplete lists refresh.** When the server marks its list incomplete, Volt asks again as you keep typing.
- **Ordering and filtering.** Items follow the server's relevance order (`sortText`) and are filtered on `filterText` (else the label): prefix matches first, then subsequence matches, case-insensitive.
- **Detail column.** Each row shows the item's type or signature (`detail`) after the label in the muted colour.
- **Accept.** `Ctrl+y` inserts the selected item using the server's edit range (`textEdit`) when it sends one, otherwise replacing the typed word.
- **Snippets.** `.vsnip` Snippets whose trigger matches the typed text merge into the list; accepting one enters Snippet Mode. See [Snippets](/plugins/snippets).
- **Keys while open.** `Ctrl+n` / `Ctrl+p` move, `Ctrl+y` accepts, `Ctrl+e` (`autocomplete.cancel`) closes. Leaving Insert mode, or moving the cursor out of the word, closes the list.

## Related pages

- [Snippets Plugin](/plugins/snippets)
- [Builtin plugin catalog](/plugins/catalog)
- [Autocomplete providers](/user-packages/autocomplete)
- [Edit a plugin](/user-packages/edit-plugin)
- [Plugin concepts](/user-packages/concepts)
