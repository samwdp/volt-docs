---
title: Build the User Package
description: How to build the User Library with build.ps1 / build.sh — artifacts, release installs, and workspace.compile hot reload.
---

# Build the User Package

**Help query:** "How do I build the user package?" / "How do I rebuild user.dll?" / "Where is user.dll?"

The User Library is the Odin package under `user/`, built as a shared library Volt loads for plugins.

## From the Volt git checkout

Run these from the repository root.

```powershell
./build.ps1 build       # volt.exe + user.dll + runtime tree into build/
./build.ps1 run         # launch the SDL shell
./build.ps1 run-hidden  # one-frame hidden smoke test
./build.ps1 test        # library unit tests
./build.ps1 play        # Play harness
```

On Unix: `./build.sh` with the same task names. Pin the compiler with `$env:ODIN` / `ODIN` (see `TOOLCHAIN.md`).

## Output artifacts

| Artifact | Path |
| --- | --- |
| Editor | `build/volt.exe` |
| User library | `build/user.dll` |
| User Source Tree | `build/user/` (includes `user/build.ps1` → `../user.dll`) |
| Staging on run | `<exe>/volt-user-hot/` (unique copy so Windows can overwrite the build artifact) |

Override the output directory: `./build.ps1 build C:\path\to\install`.

## From a release User Source Tree

Shipped installs include a `user/` tree beside the binary. Rebuild **there**, not in an unrelated git checkout.

```powershell
# full install layout from the repo
./build.ps1 build

# or rebuild only the shipped User Source Tree
cd build/user
./build.ps1   # writes ../user.dll
```

With `build/user` as the Project Workspace, **`workspace.compile`** runs that `build.ps1`, stages under `<exe>/volt-user-hot/`, and hot-reloads. **`workspace.reload-user-library`** reloads after an external rebuild.

Details: [Hot reload](/user-packages/hot-reload).

## Point Volt at a specific library

```powershell
# Windows
$env:VOLT_USER_LIBRARY = "C:\path\to\user.dll"
# or
./build/volt.exe --user-library C:\path\to\user.dll
```

Use the platform library filename (`user.dll`, `libuser.so`, or `libuser.dylib`).

## When do I need to rebuild?

| Change | Rebuild User Library? |
| --- | --- |
| New / edited `user/*.odin` plugin module | Yes |
| Register package in `user/user.odin` | Yes |
| Commands, hooks, keybindings | Yes |
| `config/global.toml` | No (hot reload) |
| `themes/*.toml` | No (theme watcher) |
| `snippets/**/*.vsnip` | No (snippet watcher) |

## Developer command cheat sheet

| Command | Purpose |
| --- | --- |
| `./build.ps1 build` | Build editor + User Library + runtime tree |
| `./build.ps1 run` | Launch the SDL shell |
| `./build.ps1 run-hidden` | One-frame hidden smoke test |
| `./build.ps1 test` | Library unit tests |
| `./build.ps1 play` | Play harness |
| `workspace.compile` | Rebuild + hot-reload shipped User Source Tree |
| `workspace.recompile` (`Shift+F5`) | Re-run the last build command |
| `workspace.reload-user-library` | Reload after an external rebuild |

## Related help topics

- [Create a new plugin](/user-packages/create-plugin)
- [After scaffolding a plugin](/user-packages/after-scaffold)
- [Troubleshooting builds](/user-packages/troubleshooting)
