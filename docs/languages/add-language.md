---
title: Add a Language
description: How to add language support to Volt — user/lang modules, common helpers, syntax registration, and LSP servers.
---

# Add a Language

**Help query:** "How do I add a language?" / "How do I add tree-sitter / LSP for a language?"

Language registrations live under `user/lang/`. Prefer `sdk.make_language` with `standard_capture_mappings()` from `user/lang/common.odin` when it fits.

## Module layout

1. Create `user/lang/<id>.odin` exporting a `<id> :: proc … -> sdk.Language`
2. Register it in `volt_user_languages` inside `user/theme.odin`
3. Optional: add a language-server spec in `user/lsp.odin`
4. [Build the user package](/user-packages/build)

## Using the common helper

Copy a recent language module such as `user/lang/python.odin`:

```odin
package lang

import "../sdk"

PYTHON_HIGHLIGHT_QUERY :: #load("../../assets/grammars/queries/python/highlights.scm", cstring)

@(private)
python_extensions := [?]cstring{"py"}

python :: proc "contextless" () -> sdk.Language {
	return sdk.make_language(
		"python",
		python_extensions[:],
		"tree-sitter-python",
		"tree_sitter_python",
		PYTHON_HIGHLIGHT_QUERY,
		standard_capture_mappings(),
	)
}
```

Adjust language id, extensions, grammar name/symbol, highlight query path, and capture map. Prefer `standard_capture_mappings()`; use a custom map only when captures diverge (see Markdown in `common.odin`).

## Register the language

In `user/theme.odin` `volt_user_languages`, append:

```odin
languages[N] = lang.python()
```

and bump the languages array / count.

## LSP server

In `user/lsp.odin`, append a server spec for your language's binary and file types, then rebuild.

## Verify

```powershell
./build.ps1 build
./build.ps1 run
```

Open a file with the new extension and confirm highlighting / LSP attach. Install grammars with `syntax.grammars` / `syntax.update-grammars` when needed ([Tree-sitter](/plugins/treesitter)).

## Related pages

- [Plugin concepts](/user-packages/concepts)
- [Plugin catalog](/plugins/catalog)
- [Build](/user-packages/build)
