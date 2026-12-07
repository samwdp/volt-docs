---
title: Edit a User Plugin
description: How to edit builtin Volt plugins — change keybindings, add commands, modify vim, oil, compile, terminal, and chrome.
---

# Edit a User Plugin

**Help query:** "How do I edit X plugin?" / "How do I change vim keybindings?" / "How do I customize a builtin plugin?"

All builtin plugins are ordinary Odin modules under `user/`. Open the module, change it, then [rebuild the user package](/user-packages/build) unless the setting already lives in TOML.

## Find the right file

Use the [plugin catalog](/plugins/catalog) to map package name → module. Examples:

| You want to edit… | Open… |
| --- | --- |
| Vim chords / leader | `user/vim.odin` |
| Compile / debug / DAP | `user/compile.odin` |
| Oil browser | prefer `[oil]` in `config/global.toml`, else `user/oil.odin` |
| Terminal shell | prefer `[terminal]` in `config/global.toml` |
| Calculator commands / keys / completions | `user/calculator.odin` (evaluator in `user/calculator/`) |
| LSP lifecycle | `user/lsp.odin` |
| Statusline / chrome | `user/chrome.odin` |
| Theme tokens export | `user/theme.odin` + `themes/*.toml` |

## Changing keybindings

Find the `kb(...)` entries in the plugin module and change the chords.

**Example — recompile from `Shift+F5` to `Ctrl+B`** in `user/compile.odin`:

```odin
// Before
kb("workspace.recompile", .Global, .Any, kc(F5, MOD_SHIFT)),

// After
kb("workspace.recompile", .Global, .Any, kc('b', MOD_CTRL)),
```

More: [Change keybindings](/guides/change-keybindings).

## Adding a command to an existing plugin

Append a `Command_Spec` (or build an `sdk.Command` directly) and include it in `sdk.make_package`.

Rebuild, then run the new command from the palette.

## Changing the terminal shell (no rebuild)

Edit `config/global.toml`:

```toml
[terminal]
program = "pwsh"
args = ["-NoLogo"]
```

See [Change the terminal shell](/guides/change-terminal-shell).

## Oil defaults (no rebuild)

```toml
[oil]
show_hidden = false
sort = "name"
trash = true
```

## Statusline

Edit `statusline_segments` in `user/chrome.odin`, then rebuild.

## Checklist

1. Decide: Odin change → `./build.ps1 build` (or `workspace.compile`); TOML change → save and wait for hot reload
2. Verify with `./build.ps1 run-hidden` or an interactive run
3. Confirm the command / chord in the keybindings picker (`F7`)

## Related pages

- [Create a plugin](/user-packages/create-plugin)
- [Build](/user-packages/build)
- [Configuration](/configuration)
