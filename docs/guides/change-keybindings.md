---
title: Change Keybindings
description: How to change Volt keybindings in user/*.odin plugin modules or oil/config TOML.
---

# Change Keybindings

**Help query:** "How do I change keybindings?" / "How do I remap keys in Volt?"

## Plugin bindings

Most chords are declared with `kb` / `kc` in `user/*.odin` (see `user/keys.odin`).

```odin
kb("workspace.recompile", .Global, .Any, kc(F5, MOD_SHIFT))
kb("calculator.evaluate", .Plugin_Buffer, .Any, kc('c', MOD_CTRL), kc('c', MOD_CTRL))
```

The `.Plugin_Buffer` scope limits a binding to buffers owned by the declaring package (here the calculator's `*calculator*` / `*calculator output*`). It beats Workspace bindings there and falls through everywhere else.

Rebuild the User Library after edits (`./build.ps1 build` or `workspace.compile`).

Inspect the live map with **`F7`** (`picker.open-keybindings`).

## Oil listing keys

Oil uses an `Oil` keymap scope. Defaults and listing options also live under `[oil]` in `config/global.toml` (no rebuild for show_hidden / sort / trash).

## Vim leader

Leader chords are declared in `user/vim.odin` as sequences starting with `kc(' ')` (Space). Edit those `kb` rows and rebuild.

## Related pages

- [Edit a plugin](/user-packages/edit-plugin)
- [Vim](/plugins/vim)
- [Oil](/plugins/oil)
