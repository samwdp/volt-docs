---
title: User Packages Overview
description: How Volt's compiled User Library works — plugins, the host, and the user/sdk ABI boundary.
---

# User Packages Overview

Volt's extension system is a **compiled User Library**. Every plugin is an Odin module under `user/`, compiled into a shared library that the editor loads at startup:

| Platform | Library name |
| --- | --- |
| Windows | `user.dll` |
| Linux | `libuser.so` |
| macOS | `libuser.dylib` |

## Architecture

```
volt (binary)
  → libs/host     loads the User Library over a versioned C ABI
  → user/sdk      stable Plugin SDK types + helpers
  → user/         your compiled plugins
       ├─ user.odin     package registry (volt_user_packages)
       ├─ vim.odin, oil.odin, calculator.odin, …
       └─ lang/         per-language registrations
```

- **Host** (`libs/host`) activates `auto_load` packages into commands, keybindings, and hooks.
- **SDK** (`user/sdk`) is the only stable ABI boundary. Builtin plugins author against the SDK, not internal engine packages.
- The User Library exports `volt_user_abi_version`, `volt_user_packages`, and `volt_user_chrome` (plus optional language / theme / snippet exports).
- Plugins can be **self-contained**: `.Native` command handlers call back into the editor through the SDK `Host_Api`, so all plugin logic compiles into the User Library. The [calculator](/plugins/calculator) is the reference example — the host has no calculator code.

## User Source Tree (release installs)

Release builds ship a **User Source Tree** beside the binary so you can edit builtin plugins and rebuild without the full Volt git checkout.

```powershell
./build.ps1 build   # ships build/user/ with user/build.ps1 → ../user.dll
```

Open `build/user` as the Project Workspace (default when present), then `workspace.compile` / `Shift+F5` or `workspace.reload-user-library` to hot-reload. Staging lives under `volt-user-hot/` beside `user.dll`.

See [Hot reload](/user-packages/hot-reload).

## What lives in the user package

| Kind | Examples | Rebuild? |
| --- | --- | --- |
| Feature plugins | `vim`, `oil`, `lsp`, `git`, `terminal` | Yes |
| Language registrations | `user/lang/*.odin` | Yes |
| Runtime config | `config/global.toml` | Usually no |
| Themes | `themes/*.toml` | Usually no |
| Snippets | `snippets/<lang>/*.vsnip` | Usually no |

## Common help questions

| You ask | Go here |
| --- | --- |
| How do I build the user package? | [Build](/user-packages/build) |
| How do I create a new user plugin? | [Create a plugin](/user-packages/create-plugin) |
| I scaffolded a plugin — what next? | [After scaffold](/user-packages/after-scaffold) |
| How do I edit the vim / oil / compile plugin? | [Edit a plugin](/user-packages/edit-plugin) |
| What are packages, commands, hooks? | [Concepts](/user-packages/concepts) |
| Which builtins exist? | [Plugin catalog](/plugins/catalog) |

## Related pages

- [Getting started](/getting-started)
- [Configuration](/configuration)
- [Troubleshooting](/user-packages/troubleshooting)
