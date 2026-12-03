---
title: Compile Plugin
description: Workspace build/compile commands — stream output, recompile, and hot-reload the User Library.
---

# Compile Plugin

**Help query:** "What does the compile plugin do?" / "How do I use compile in Volt?" / "How do I reload user.dll?"

The **compile** plugin owns workspace build workflows: choose a build command and stream output, re-run the last build, and reload the running **User Library** after a successful rebuild. On successful `workspace.compile` in a User Source Tree install, the host stages a unique library copy and hot-reloads it automatically.

| | |
| --- | --- |
| Package name | `compile` |
| Module | `user/compile.odin` |

## What it does

- Run a workspace build command in a `*compile <workspace>*` popup (picks from root markers)
- Prefill / select from workspace root markers (`build.ps1` → PowerShell for the shipped User Source Tree)
- Re-run the last build command for the active workspace
- Hot-reload the User Library after a successful rebuild (staging under `<exe>/volt-user-hot/`)
- Optionally reload without rebuilding via `workspace.reload-user-library`

## Commands

| Command | Description |
| --- | --- |
| `workspace.compile` | Run (or prompt for) the build command, then stream it in a popup. |
| `workspace.recompile` | Re-run the last build command for the active workspace. |
| `workspace.reload-user-library` | Reload the running user library after rebuilding the User Library. |

## Keybindings

| Chord | Command | Scope |
| --- | --- | --- |
| `S-F5` | `workspace.recompile` | Global |

## Notes

In release User Source Tree installs, compile/reload pairs with hot-reload staging. See [Build the user package](/user-packages/build) and [Hot reload](/user-packages/hot-reload).

Implementation: `libs/editor/compile.odin`, `libs/app/user_library.odin`, `libs/host/stage.odin`.

- **Root markers.** First match wins: `Cargo.toml` → `cargo build`, `package.json` → `npm run build`, `build.ps1` → PowerShell `-File build.ps1`, `build.cmd` → `cmd /c build.cmd`. The shipped User Source Tree (`build/user/`) uses `build.ps1`.
- **Hot-reload after compile.** When the process exits successfully and the workspace is a user-library root (`sdk/sdk.odin`, or `user/sdk/sdk.odin`), Volt stages the rebuilt `user.dll` under `volt-user-hot/` and swaps it in. `workspace.reload-user-library` does the same without compiling.
- **Compile → quickfix.** When a `workspace.compile` process exits, every file location in its output becomes a quickfix entry carrying its message (`libs/editor/compile_errors.odin`). Recognised shapes: `path:line:col` (gcc/clang, go, tsc), `path(line,col)` (msvc, tsc), `path(line:col)` (odin), `path(line)`, and rustc/cargo `--> path:line:col` (message taken from the line above). Relative paths resolve against the build root; locations whose file does not exist are ignored, and duplicates are dropped.
- **Log line.** Volt logs `compile: N location(s) in quickfix (space q / ]q to step)`, or `compile: finished, no locations in the output`. Step with `]q` / `[q`; `space q o` opens the list in a picker.

## Related pages

- [Hot reload](/user-packages/hot-reload)
- [Builtin plugin catalog](/plugins/catalog)
- [Edit a plugin](/user-packages/edit-plugin)
- [Plugin concepts](/user-packages/concepts)
