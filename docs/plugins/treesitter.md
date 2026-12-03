---
title: Tree-sitter Plugin
description: Tree-sitter grammar installation picker and recompile-installed grammars command.
---

# Tree-sitter Plugin

**Help query:** "What does the treesitter plugin do?" / "How do I use treesitter in Volt?"

The **treesitter** plugin manages grammar installation. Use it to install languages via a picker and recompile already-installed grammars.

| | |
| --- | --- |
| Package name | `treesitter` |
| Module | `user/treesitter.odin` |

## What it does

- Open a picker of tree-sitter languages to install
- Recompile installed grammars

## Commands

| Command | Description |
| --- | --- |
| `treesitter.install` | Opens the tree-sitter language install picker. |
| `treesitter.recompile-installed` | Recompiles installed tree-sitter grammars. |

## Keybindings

_No package-level keybindings declared (may be bound from vim leader maps or YAML)._

## Notes

Per-language highlight packages live under `user/lang/`. See Add a language.

### Install a grammar

`syntax.install-grammar` (`libs/editor/grammar_install.odin`) installs the tree-sitter grammar for the **focused buffer's language** in the background:

1. Clones the grammar repository with `git clone --depth 1`: `https://github.com/tree-sitter/<library>` (for example `tree-sitter-rust`), or the repository in the override table in `grammar_install.odin` for grammars hosted elsewhere (odin, toml, yaml, markdown, lua, zig, kotlin, swift, sql, powershell, and others).
2. Compiles `src/parser.c` plus `src/scanner.c` / `src/scanner.cc` into `lib<library>.dll` (`.so` on Linux, `.dylib` on macOS) in the grammar directory. The compiler is `CC` when set, else `gcc`, else `clang`; a C++ `scanner.cc` uses `CXX`, else `g++`, else `clang++`.
3. Copies the repository's `queries/highlights.scm` to `<grammar dir>/<library>/highlights.scm`.
4. Reloads the language, so open buffers pick up the grammar.

Toasts report progress (`Installing <language> grammar`), success (`<language> grammar installed`, naming which highlight query is in use), and errors (`<language> grammar not installed` with the git or compiler output). A buffer without a language, or a language with no registered grammar, logs a `grammar: …` message instead.

**Grammar directory.** `VOLT_GRAMMAR_DIR` when set and not empty, else `%LOCALAPPDATA%\volt\grammars`, unless the app passes another directory.

**Grammar picker.** `syntax.grammars` opens a picker of every registered language, with installed grammars marked. `Enter` installs the selected grammar, or updates it when it is already installed.

**Update all.** `syntax.update-grammars` fetches and rebuilds every installed grammar, one after another.

### Syntax context

When a Pane is scrolled into a block, Volt shows where you are (`libs/editor/syntax_context.odin`, drawn by `libs/app/syntax_context.odin`). Both come from the Pane's top line, so they stay current while scrolling:

- **Sticky header.** A line at the top of the Pane lists the enclosing blocks scrolled out above (functions, types, impls, loops, conditionals), outermost first, at most 4, joined by `>`.
- **Ghost text.** After a visible closing line (such as `}`), muted text names the block it closes when that block's header is off screen.

Theme tokens: `ui.headerline` (else `ui.foreground`), `ui.headerline.background` (else `ui.current-line`), `ui.ghost-text` (else `ui.modeline.muted`). Needs a tree-sitter grammar for the Buffer's language.

### Highlight queries

When an installed upstream `highlights.scm` exists for the grammar, Volt uses it in preference to the built-in query from the User Library. If the upstream query does not compile against the grammar, the built-in query is the fallback.

Query predicates are applied: `#eq?`, `#not-eq?`, `#match?`, `#not-match?`, `#any-of?`, `#not-any-of?`, with `#lua-match?` and `#vim-match?` read as regular expressions. Directives such as `#set!` and unknown predicates are ignored.

### Performance

Highlighting is incremental: after an edit the syntax tree is reparsed incrementally and only the lines whose syntax changed are queried again, so large files stay fast while typing.
## Related pages

- [Builtin plugin catalog](/plugins/catalog)
- [Edit a plugin](/user-packages/edit-plugin)
- [Plugin concepts](/user-packages/concepts)
