---
title: Hot Reload the User Library
description: How Volt hot-reloads the user package with workspace.compile, staging paths, and VOLT_USER_LIBRARY.
---

# Hot Reload the User Library

**Help query:** "How do I hot reload plugins?" / "What is workspace.compile?" / "How do I reload user.dll?"

## In a release install

1. Open the released Volt binary (User Source Tree is the default workspace beside the executable when `build/user` exists).
2. Run **`workspace.compile`** (command palette / `F3`, or your custom chord).
3. The host finds `build.ps1` and runs `powershell.exe -NoProfile -ExecutionPolicy Bypass -File build.ps1`.
4. On success Volt:
   - Streams build output into the `*compile <workspace>*` popup
   - Copies the artifact to a unique path under `<exe>/volt-user-hot/`
   - Loads that copy into the running process
   - Shows a success notification

Staging avoids overwriting a mapped library. That matters especially on **Windows**, where a loaded `user.dll` cannot be replaced in place.

Use **`workspace.recompile`** (`Shift+F5`) to re-run the last build command, or **`workspace.reload-user-library`** to reload after an external rebuild.

## From source (dev loop)

```powershell
./build.ps1 build
./build.ps1 run
# or edit build/user and use workspace.compile inside the running editor
```

Headless checks:

```powershell
./build.ps1 run-hidden
./build.ps1 play
```

## Override library path

```powershell
$env:VOLT_USER_LIBRARY = "P:\volt\odinrewrite\build\user.dll"
# or
.\build\volt.exe --user-library P:\volt\odinrewrite\build\user.dll
```

## What hot-reloads without rebuilding

| Asset | Mechanism |
| --- | --- |
| `config/global.toml` | Config watcher (~500 ms) |
| `themes/*.toml` | Theme watcher |
| `snippets/**/*.vsnip` | Snippet watcher |
| Compiled package metadata | Requires rebuild (+ hot swap via `workspace.compile` in a User Source Tree) |

## Boot staging

At startup Volt stages a unique copy of `user.dll` under `<exe>/volt-user-hot/` so the build artifact stays overwriteable on Windows. A user-library workspace is detected when `sdk/sdk.odin` (or `user/sdk/sdk.odin`) is present.

## ABI notes

The Plugin SDK is the stable boundary. Prefer rebuilding against a matching SDK when you change host APIs. See ADR 0011 (*Odin C FFI boundary*).

## Related help topics

- [Compile Plugin](/plugins/compile)
- [Build the user package](/user-packages/build)
- [Troubleshooting](/user-packages/troubleshooting)
