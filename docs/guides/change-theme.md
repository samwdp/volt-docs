---
title: Change Theme and Font
description: How to change Volt's default theme, switch builtin themes, edit colors, and set font options.
---

# Change Theme and Font

**Help query:** "How do I change the theme?" / "How do I change the font in Volt?"

For the full list of shipped themes, see [Builtin themes](/guides/builtin-themes).

## Switch theme interactively

Open the theme picker with **`F6`** (`picker.open-themes`), or use the themes picker from the command palette (`F3`).

- Lists every `themes/*.toml` (except a leftover `global.toml`), sorted by id, opening on the current theme marked `(current)`
- Moving the selection **previews** that theme immediately
- `Escape` closes and restores the theme the picker opened with
- `Enter` keeps the selection and writes its id to `active-theme.txt` in the [state directory](/configuration)
- Without a saved theme, Volt loads `theme = "<id>"` from `[options]` in `config/global.toml` (default `gruvbox-dark`)
- The current theme file reloads automatically when it changes (~500 ms); `theme.reload` reloads on demand

## Builtin themes (quick list)

| Id | Name |
| --- | --- |
| `gruvbox-dark` | Gruvbox Dark (default) |
| `gruvbox-light` | Gruvbox Light |
| `rosepine-dark` | RosePine Dark |
| `volt-arc` | Volt Arc |
| `volt-dark` | Volt Dark |
| `volt-light` | Volt Light |
| `vscode-dark` | VS Code Dark |
| `vscode-light` | VS Code Light |

## Change the default theme

In `config/global.toml`:

```toml
[options]
theme = "gruvbox-dark"
```

Or rely on `libs/theme`'s `DEFAULT_THEME_ID` when unset. Named theme files themselves reload via the theme watcher.

## Edit colors

Named themes live in `themes/*.toml` (`[pallet]` / `[palette]` and `[tokens]`).

A theme with a syntax error (or no `[tokens]`) is **not applied**: current colours stay and a toast explains the problem. Bad `[pallet]` / token entries are skipped with a toast; the rest still applies.

## Edit font and shared options

In `config/global.toml` (not under `themes/`):

```toml
[options]
font = "Liga Berkeley Mono"
font_size = 18
line_height = 1.0
scrolloff = 5
```

`line_height` multiplies the font's native line height (`1.0` = native; clamped `0.5..=3.0`). Glyph size is unchanged.

## Newer tokens

`ui.yank-flash`, `ui.headerline`, `ui.headerline.background`, `ui.ghost-text`, `ui.scrollbar` fall back to older tokens when a theme leaves them out.

## Related pages

- [Builtin themes](/guides/builtin-themes)
- [Configuration](/configuration)
- [Edit a plugin](/user-packages/edit-plugin)
