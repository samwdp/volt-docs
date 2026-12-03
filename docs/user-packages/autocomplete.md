---
title: Autocomplete Providers
description: How Volt autocomplete providers work and how to register a provider for your user plugin.
---

# Autocomplete Providers

**Help query:** "How do I add autocomplete to my plugin?" / "How do autocomplete providers work?"

Autocomplete is backed by providers registered in `user/autocomplete.odin`. Providers in the same **or-group** compete: once a higher-priority provider returns results, lower ones in that group are skipped.

## Default priority

Order matches `user/autocomplete.odin`.

| Priority | Provider | Or-group | Notes |
| --- | --- | --- | --- |
| 1 | `lsp` | `source` | Completions from an attached language server |
| 2 | `snippets` | *(none)* | Always merges; `.vsnip` expansions — [Snippets](/plugins/snippets) |
| 3 | `db` | `source` | Active in DB query buffers |
| 4 | `calculator` | `source` | Active in calculator buffers |
| 5 | `buffer` | `source` | Words already present in the buffer |

Providers with no or-group never compete with `source`; they append when they have items.

## Add a provider for your plugin

Follow an existing provider in `user/autocomplete.odin` (for example the calculator or buffer provider). Register it in the same module's provider list, then [rebuild the user package](/user-packages/build). Do not invent host APIs — copy the shape of a nearby Builtin Plugin.

## Related pages

- [Snippets Plugin](/plugins/snippets)
- [Autocomplete Plugin](/plugins/autocomplete)
- [Create a plugin](/user-packages/create-plugin)
- [After scaffold](/user-packages/after-scaffold)
- [Calculator plugin](/plugins/calculator)
