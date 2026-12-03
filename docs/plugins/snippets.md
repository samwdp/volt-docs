---
title: Snippets Plugin
description: Builtin snippets — Snippet Mode, .vsnip definitions (snippets/ and the state dir), and the snippets Autocomplete Provider.
---

# Snippets Plugin

**Help query:** "What does the snippets plugin do?" / "How do I use snippets in Volt?" / "How do I write a .vsnip file?" / "What is Snippet Mode?"

The **snippets** plugin loads Snippet Definitions from `.vsnip` files, offers them through an Autocomplete Provider, and drives **Snippet Mode** so you can Tab among Insert Points after accept. Definitions and expand logic live in the User Library (`user/snippets.odin`); the host owns Snippet Mode and buffer edits.

| | |
| --- | --- |
| Package name | `snippets` |
| Module | `user/snippets.odin` |
| Definitions | `user/snippets/<language_id>/*.vsnip` |
| Autocomplete Provider id | `snippets` |

## What it does

- Loads one Snippet Definition per `.vsnip` file under `user/snippets/<language_id>/`
- Registers Autocomplete Provider `snippets` (after LSP; no `or_group`, so items always merge)
- On accept, inserts the expansion and enters Snippet Mode (Insert + Minor Mode)
- Binds Tab / Shift+Tab / Escape while Snippet Mode is active

Snippet Mode is skipped when multicursor is active (no snippet items offered).

## Commands

| Command | Description |
| --- | --- |
| `snippet.next` | Moves to the next Insert Point in Snippet Mode. |
| `snippet.previous` | Moves to the previous Insert Point in Snippet Mode. |
| `snippet.cancel` | Leaves Snippet Mode and returns to Insert. |

Hooks: `ui.snippet.next`, `ui.snippet.previous`, `ui.snippet.cancel`.

## Keybindings

Active only in **Snippet** keymap scope while Insert (host enters that Minor Mode after accept).

| Chord | Command | Scope |
| --- | --- | --- |
| `Tab` | `snippet.next` | Snippet (Insert) |
| `Shift+Tab` | `snippet.previous` | Snippet (Insert) |
| `Escape` | `snippet.cancel` | Snippet (Insert) |

Tab past the last Insert Point leaves Snippet Mode and stays in Insert. `$0` is the first landing after accept; numbered stops advance in order.

## Autocomplete Provider

| | |
| --- | --- |
| Id / label | `snippets` / `Snippets` |
| Registration | `user/autocomplete.odin` `backends()` — immediately after `lsp` |
| Or-group | None (always merges; does not compete in `source`) |
| Items | Built at query time from matching `.vsnip` files for the buffer language |

Trigger matching: non-empty prefix where the definition `trigger` starts with the prefix. Accept uses the usual autocomplete accept chord (`Ctrl+y`).

## Authoring `.vsnip`

One file = one Snippet Definition. Required fields:

| Field | Meaning |
| --- | --- |
| `name:` | Autocomplete label |
| `trigger:` | Prefix that offers the item (for example `///`) |
| `target:` | `next <kind>` or `enclosing <kind>` (tree-sitter node kind) |
| `body:` | Template lines; remaining lines until EOF |

Optional projections before `body:`:

| Block | Meaning |
| --- | --- |
| `each <id>:` | Repeat `line:` once per capture under the target (`path:` + `line:`) |
| `maybe <id>:` | Zero or one emission; `returns` omits empty/`void` |

Body markers:

- `$0`, `$1`, … — Insert Points (Snippet Mode)
- `${id}` — hole filled by a projection block with that id
- In projection `line:`, `$${i}` — auto-numbered Insert Point; `${name}` (last path segment) — capture text

### Example (C#)

Shipped sample: `user/snippets/csharp/xmldoc.vsnip` — trigger `///` on the next `method_declaration`, expands XML doc summary / params / returns.

```text
name: csharp-xmldoc
trigger: ///
target: next method_declaration
each params:
 path: parameter/name
 line: /// <param name="${name}">$${i}</param>
maybe returns:
 path: returns
 line: /// <returns>$${i}</returns>
body:
 /// <summary>
 /// $0
 /// </summary>
 ${params}
 ${returns}
```

Rebuild the user package after adding or editing definitions (`./build.ps1 build`, or `workspace.compile`).

## Notes

- Architecture split (User Library engine vs host Snippet Mode) is recorded in Volt ADR 0010 (*Snippets engine in User Library; host owns mode and query primitives*).
- Provider wiring and or-group rules: [Autocomplete providers](/user-packages/autocomplete).

reads `.vsnip` files at run time (`libs/editor/snippet_files.odin`); no Snippets are compiled into the User Library (`user/snippets.odin` only declares the commands and keys).

- **Where files live.** `snippets/<language>/*.vsnip` (shipped with the editor) and `snippets/<language>/*.vsnip` in your [state directory](/configuration). `<language>` is the Buffer's language id (for example `csharp`); files in an `all/` folder are offered in every language, including Buffers with no language.
- **Hot reload.** Volt checks both folders every second and reloads when a file is added, removed or edited — no rebuild or restart. A file that cannot be parsed is skipped and logged as `snippet <path>: <problem>`.
- **`target:` is optional.** Without it the body is plain text and needs no syntax tree. With `target: next <kind>` or `target: enclosing <kind>`, `each` / `maybe` projections read the syntax tree around the cursor when the Snippet is accepted.
- **Indent.** The body is de-indented, and every line after the first takes the cursor line's indent.
- **Offering and accept.** In Insert mode, Snippets whose trigger starts with the typed text appear in the autocomplete list (kind `Snippet`). `Ctrl+y` accepts and enters Snippet Mode at the first Insert Point; `Tab` / `Shift+Tab` / `Escape` work as above. No Snippets are offered in Multicursor Mode.

Shipped files:

| File | Trigger | Expands to |
| --- | --- | --- |
| `all/todo.vsnip` | `todo` | `TODO(…): …` in any language |
| `csharp/ctor.vsnip` | `ctor` | A constructor named after the enclosing `class_declaration` |
| `csharp/xmldoc.vsnip` | `///` | XML doc summary for the next `method_declaration`, one `<param>` line per parameter and a `<returns>` line unless it returns `void` |

`ctor.vsnip` shows a single-value projection:

```text
name: csharp-ctor
trigger: ctor
target: enclosing class_declaration
maybe classname:
 path: name
 line: ${name}
body:
public ${classname}($0)
{
$1
}
```

To add your own, drop a `.vsnip` file into `<state dir>/snippets/<language>/`; it is offered within a second.

## Related pages

- [Autocomplete Plugin](/plugins/autocomplete)
- [Builtin plugin catalog](/plugins/catalog)
- [Autocomplete providers](/user-packages/autocomplete)
- [Edit a plugin](/user-packages/edit-plugin)
