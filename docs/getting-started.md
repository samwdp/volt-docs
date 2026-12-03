---
title: Getting Started
description: Install Volt, build the editor and user package, and open your first customized workspace.
---

# Getting Started

Volt is a native text editor built in **Odin**. Customization lives in a **compiled User Library** under `user/` — plugins, languages, themes, and keybindings are Odin modules that compile into `user.dll` (and the platform equivalents).

This page gets you running. For the workflows people usually ask help about next, jump to:

- [How to build the user package](/user-packages/build)
- [How to create a new user plugin](/user-packages/create-plugin)
- [I scaffolded a plugin — what next?](/user-packages/after-scaffold)
- [How to edit a builtin plugin](/user-packages/edit-plugin)

## Prerequisites

- Odin compiler pinned in [`TOOLCHAIN.md`](https://github.com/samwdp/volt/blob/main/TOOLCHAIN.md) (override with `$env:ODIN`)
- A C toolchain (`gcc` or similar) for the vendored tree-sitter runtime
- SDL3 from the Odin install (`vendor:sdl3`); `build.ps1` copies the runtime DLLs next to the binary

## Clone and build

```powershell
git clone https://github.com/samwdp/volt.git
cd volt
./build.ps1 build
```

On Unix use `./build.sh` with the same task names.

Artifacts land under `build/`:

| Artifact | Path |
| --- | --- |
| Editor | `build/volt.exe` (or `volt`) |
| User library | `build/user.dll` |
| User Source Tree | `build/user/` (editable copy of `user/`) |
| Config / themes / snippets | `build/config/`, `build/themes/`, `build/snippets/` |

## First launch

```powershell
./build.ps1 run
```

The default window is the SDL3 shell.

Press **F1** (or run `help`) to ask a docs question; Volt opens search in a [browser](/plugins/browser) split. See [Help Plugin](/plugins/help).

Smoke-test without an interactive window:

```powershell
./build.ps1 run-hidden
```

Play harness (editor actions on a hidden shell):

```powershell
./build.ps1 play
```

## Where customization lives

| Path | Purpose |
| --- | --- |
| `user/*.odin` | Builtin and custom plugin modules |
| `user/user.odin` | Package registry (`build_packages` / `volt_user_packages`) |
| `user/lang/` | Language registrations |
| `user/sdk/` | Stable Plugin SDK (C ABI types + helpers) |
| `config/global.toml` | Runtime settings (hot-reloaded) |
| `themes/*.toml` | Color themes |
| `snippets/<language>/` | `.vsnip` snippet files (hot-reloaded) |
| `libs/` | Editor engine libraries |
| `clients/` | LSP / DAP / ACP / JSON-RPC clients |
| `plays/` | Play tests |

Most help queries fall into one of two buckets:

1. **Rebuild required** — package metadata (commands, hooks, keybindings) in `user/*.odin`
2. **Hot reload** — `config/global.toml`, `themes/*.toml`, and `snippets/`

See [Configuration](/configuration) and [Build the user package](/user-packages/build).

## Next steps

1. Read [User packages overview](/user-packages/overview)
2. Learn the [core concepts](/user-packages/concepts)
3. Either [create a plugin](/user-packages/create-plugin) or [edit a builtin](/user-packages/edit-plugin)
