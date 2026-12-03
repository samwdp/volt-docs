---
title: Builtin Themes
description: What builtin themes ship with Volt — the full list of theme ids, display names, and where theme files live.
---

# Builtin Themes

**Help query:** "What are the builtin themes?" / "What themes does Volt ship with?" / "List Volt themes"

Volt ships **eight named color themes** as TOML files under `themes/`. Shared editor options (font, scrolloff, language defaults, window transparency) live in `config/global.toml` — that file is **not** a selectable theme.

## Builtin theme list

| Theme id | Display name | File |
| --- | --- | --- |
| `gruvbox-dark` | Gruvbox Dark | `themes/gruvbox-dark.toml` |
| `gruvbox-light` | Gruvbox Light | `themes/gruvbox-light.toml` |
| `rosepine-dark` | RosePine Dark | `themes/rosepine-dark.toml` |
| `volt-arc` | Volt Arc | `themes/volt-arc.toml` |
| `volt-dark` | Volt Dark | `themes/volt-dark.toml` |
| `volt-light` | Volt Light | `themes/volt-light.toml` |
| `vscode-dark` | VS Code Dark | `themes/vscode-dark.toml` |
| `vscode-light` | VS Code Light | `themes/vscode-light.toml` |

Each named theme file declares:

```toml
id = "gruvbox-dark"
name = "Gruvbox Dark"

[pallet]
# …palette colors…

[tokens]
# …token → palette mappings…
```

(`pallet` and `palette` are both accepted section names.)

## Default theme

Default theme id is `gruvbox-dark` (`libs/theme.DEFAULT_THEME_ID`, overridable with `theme = "…"` under `[options]` in `config/global.toml`). Switching themes interactively does not require a rebuild.

## How to switch themes

1. Open the theme picker with **`F6`**, or run the themes picker from the command palette
2. Or set `theme` in `config/global.toml`

See [Change theme and font](/guides/change-theme) for fonts, options, and editing colors.

## Related pages

- [Change theme and font](/guides/change-theme)
- [Configuration](/configuration)
