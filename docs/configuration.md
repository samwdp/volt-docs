---
title: Configuration
description: Runtime TOML configuration for Volt — workspace, UI, oil, ACP, hot reload, and when you still need to rebuild.
---

# Configuration

Volt keeps day-to-day settings in `config/global.toml` so you can change behavior **without rebuilding** the User Library. Package metadata (commands, hooks, keybindings declared in `user/*.odin`) still requires a rebuild.

## State directory

Per-user state lives outside the repo (`libs/settings`):

- `VOLT_STATE_DIR` when that environment variable is set and not empty
- Otherwise `%LOCALAPPDATA%\volt` on Windows

| File | Holds |
| --- | --- |
| `active-theme.txt` | Theme id last chosen with `Enter` in the theme picker; restored at start |
| `projects.json` | Known projects (git repositories and worktrees) |
| `marked-workspaces.txt` | The Mark List (`workspace.mark`, `workspace.marks`, `workspace.marked-1` … `4`) |
| `browser-bookmarks.json` | Browser bookmarks saved with `browser.bookmark-add` |
| `snippets\<language>\` | Your own `.vsnip` files, read alongside repo `snippets/` |
| `webview2\` | WebView2 profile data. Set `VOLT_WEBVIEW=0` to keep Browser Buffers text-only |

## Config file

Volt reads one TOML file, `config/global.toml`. Earlier trees also had `themes/global.toml`, which is **no longer read** — if it is still there, Volt warns and settings come from `config/global.toml` only.

```toml
[options]
font = "Liga Berkeley Mono"
font_size = 20
line_height = 1.0
scrolloff = 5
"ui.line-number.relative" = true
"window.transparency" = "mica-tabbed"
"window.opacity" = 0.9

[ui]
ligatures = true
show_fps = false
golden_ratio_panes = true

[terminal]
program = "pwsh"
args = ["-NoLogo"]

[workspace]
roots = ["P:/", "W:/", "C:/Users/me"]
depth = 4

[oil]
show_hidden = false
sort = "name"
trash = true

[[acp.clients]]
id = "grok"
label = "Grok (ACP)"
command = "grok"
args = ["agent", "stdio"]
logo = "acp/grok.svg"
# protocol_version = "auto"  # optional: "auto" | 1 | 2 (omit = auto)

[langs.python]
indent = 4
use_tabs = false
format_on_save = true
```

### Sections

- **`[options]`** — font, sizes, window materials, dotted option names (quote them)
- **`[ui]`** — ligatures, FPS overlay, golden-ratio panes
- **`[terminal]`** — `program`, `args` for ConPTY shells
- **`[workspace]`** — `roots`, `depth` for project discovery (defaults: `P:\`, `W:\`, home, depth 4). `VOLT_PROJECT_ROOTS` (`;`-separated) overrides `roots` for tests
- **`[oil]`** — `show_hidden`, `sort` (`"name"` / `"name-desc"` / `"recent"`), `trash`
- **`[[acp.clients]]`** — ACP catalog rows (`id`, `label`, `command`/`program`, `args`, `logo` under `assets/`, optional `protocol_version` = `"auto"` \| `1` \| `2` with omit = auto). Empty/omitted → built-in defaults (`grok`, `claude`, `codex`, `copilot`, `opencode`, `pi`)
- **`[langs.<id>]`** — `indent`, `use_tabs`, `format_on_save`

### Hot reload

Volt watches `config/global.toml` (~500 ms) and reapplies settings when the file changes, including the ACP catalog, with a `settings reloaded` toast. No rebuild.

### Config problems

Volt does not silently ignore mistakes. Each problem becomes a warning that names the line (and the key):

- **Syntax errors** — nothing from the file is applied; Volt runs on defaults
- **Unknown sections / keys / wrong types**
- **Out-of-range values** — clamped to the allowed range

At startup a toast shows `config: N problem(s)`, and each warning is logged.

Allowed ranges (clamped):

| Key | Range |
| --- | --- |
| `font_size`, `emoji_font_size` | `4..200` |
| `line_height` | `0.5..3` |
| `cursor_roundness` | `0..32` |
| `corner_radius` | `0..64` |
| `"window.opacity"` | `0..1` |
| `scrolloff` | `0..999` |
| `[workspace] depth` | `0..12` (`0` means default 4) |
| `[langs.<id>] indent` | `0..16` |

## Themes and fonts

Theme colors live in `themes/*.toml`. Shared options (font, font size, line height, scrolloff, window materials) live in `config/global.toml` — not in a theme file.

Default theme id is `gruvbox-dark` (`libs/theme` / `[options] theme` in config). The theme picker opens with `F6`. See [Change theme and font](/guides/change-theme).

## When you still need to rebuild

Structural plugin changes — new packages, new commands, new keybindings in `user/*.odin` — need:

```powershell
./build.ps1 build
```

or, from a release install, `workspace.compile`. See [Hot reload](/user-packages/hot-reload).

## Related help topics

- [Build the user package](/user-packages/build)
- [Edit a plugin](/user-packages/edit-plugin)
- [Change keybindings](/guides/change-keybindings)
- [Change the terminal shell](/guides/change-terminal-shell)
