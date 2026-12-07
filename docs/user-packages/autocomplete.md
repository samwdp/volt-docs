---
title: Autocomplete Providers
description: How Volt autocomplete providers work and how to register a provider for your user plugin.
---

# Autocomplete Providers

**Help query:** "How do I add autocomplete to my plugin?" / "How do autocomplete providers work?"

Autocomplete merges several providers. Providers in the same **or-group** compete: once a higher-priority provider returns results, lower ones in that group are skipped.

## Default priority

| Priority | Provider | Or-group | Notes |
| --- | --- | --- | --- |
| 1 | plugin source / `lsp` | `source` | A package `Completion_Source` for the focused buffer replaces LSP there; otherwise completions from an attached language server |
| 2 | `snippets` | *(none)* | Always merges; `.vsnip` expansions — [Snippets](/plugins/snippets) |
| 3 | `buffer` | `source` | Words already present in the buffer |

Providers with no or-group never compete with `source`; they append when they have items.

## Add completions for your plugin

Declare a `sdk.Completion_Source` in your package — no host code needed. Each source names one buffer and lists `sdk.Completion_Item {label, insert_text, detail, documentation, kind}` rows:

```odin
@(private)
my_items := [?]sdk.Completion_Item {
	{"sqrt(x)", "sqrt", "Square root", "Returns the square root of x.", "Function"},
	{"pi", "pi", "Circle constant π", "Built-in constant for π.", "Constant"},
}

@(private)
my_sources: [1]sdk.Completion_Source

// inside build_my_package:
my_sources[0] = sdk.completion_source("*my-plugin*", "My plugin", MY_ICON, my_items[:])
return sdk.make_package("my-plugin", "…", true, my_commands[:], my_key_bindings[:], completion_sources = my_sources[:])
```

While that buffer is focused, items matching the typed prefix replace LSP completions, and the hover overlay shows the item's `detail` / `documentation` when its `insert_text` is under the cursor. [Rebuild the user package](/user-packages/build) after editing. The [calculator](/plugins/calculator) (`user/calculator.odin`) is the reference example.

## Related pages

- [Snippets Plugin](/plugins/snippets)
- [Autocomplete Plugin](/plugins/autocomplete)
- [Create a plugin](/user-packages/create-plugin)
- [After scaffold](/user-packages/after-scaffold)
- [Calculator plugin](/plugins/calculator)
