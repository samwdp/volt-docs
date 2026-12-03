# Snippets engine in User Library; host owns mode and query primitives

Snippet Definitions live in runtime-loaded `.vsnip` files under `snippets/<language_id>/`. Product ownership of load, DSL parse/expand, Autocomplete Providers (code + `vsnip` authoring), and the Builtin Plugin surface sits in `user/snippets.odin` (files under `snippets/`). The host owns Snippet Mode (Minor Mode + Insert Points), applying buffer edits on accept/tab, and Volt API tree-sitter path/captures under a Snippet Target—because the Plugin SDK cannot run arbitrary syntax queries or hold Minor Mode state today, and baking those into the User Library would break the leaf SDK boundary.

## Considered Options

- **All execution in `user.dll`** — rejected: no tree-sitter Query / Snippet Mode in the Plugin SDK without pulling engine libraries into the leaf authoring surface.
- **All snippet logic in host/core libraries** — rejected: Snippet Definitions and language-specific projections are User Library customization; hard-coding them in core fights the Builtin Plugin model.
- **Split (chosen)** — `user/snippets.odin` owns the engine; host exposes mode + edit + capture primitives via Volt API.
