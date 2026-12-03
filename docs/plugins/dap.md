---
title: DAP Plugin
description: Debug Adapter Protocol integration — launch, breakpoints, stepping, locals, REPL, and expressions.
---

# DAP Plugin

**Help query:** "What does the dap plugin do?" / "How do I use dap in Volt?"

The **dap** plugin integrates Debug Adapter Protocol sessions. It launches adapters (codelldb, gdb, and others), manages breakpoints, stepping, threads/stack frames, locals/expressions panes, and a debug REPL.

| | |
| --- | --- |
| Package name | `dap` |
| Module | `user/dap.odin` |

## What it does

- Start, stop, restart, continue, and pause debug sessions
- Step over/into/out and manage breakpoints / logpoints
- Inspect locals, expressions, and use the debug REPL
- Switch threads and stack frames

## Commands

| Command | Description |
| --- | --- |
| `dap.start` | Starts a debug session. |
| `dap.stop` | Stops the active debug session. |
| `dap.restart` | Restarts the active debug session. |
| `dap.continue` | Continues execution. |
| `dap.pause` | Pauses execution. |
| `dap.step` | Steps over. |
| `dap.step-into` | Steps into. |
| `dap.step-out` | Steps out. |
| `dap.toggle-breakpoint` | Toggles a breakpoint at the cursor. |
| `dap.repl` | Opens the DAP REPL. |
| `dap.eval` | Evaluates an expression. |
| `dap.install-server` | Installs or picks a debug adapter. |

## Keybindings

| Chord | Command | Scope |
| --- | --- | --- |
| `F5` | `dap.start / dap.continue` | Global start; Dap scope continue |
| `F10` | `dap.step` | Dap |
| `F11` | `dap.step-into` | Dap |
| `Space t b` | `dap.toggle-breakpoint` | Workspace |

## Notes

Additional commands cover breakpoint conditions, logpoints, expression add/remove, goto-breakpoint, toggle-variable, and `start-<adapter>` variants. See `user/dap.odin`.

C# start (`dap.start-sharpdbg`, or `dap.start` when the compile step is `dotnet build`) can debug a solution or project that is not at the workspace root, including a workspace with several projects. When more than one `.sln`, `.slnx`, or `.csproj` exists, **Build with dotnet** lists `dotnet build <relative path>` for each target, nearest project to the open file first, plus **Start without compiling**. A single target outside the workspace root is built with `dotnet build <relative path>`; a single target in the root still uses `dotnet build`. After the build target is chosen, a **Compiling** notice (status Working) and a live compile popup stay up until the build finishes.

After that build, the debug assembly is an entry DLL only: `AssemblyName` when set, otherwise the directory that contains the `.csproj` (for example `dotnet_api/api.csproj` → `dotnet_api.dll`) and the project file stem (`api.dll`). Search is under that project's `bin` tree (and `OutputPath` when set). A solution uses the entry assemblies of the projects it lists. Executable projects (`OutputType` Exe or WinExe) sort first. One match is used automatically; several open **Debug assembly**. Dependency DLLs are not listed.

Volt debugs over the Debug Adapter Protocol without a launch file (`libs/editor/debug.odin`, `clients/dap_client/dap_client.odin`, catalog and install in `libs/editor/dap_install.odin`, commands in `user/compile.odin`).

### Adapter catalog

`:debug` and `dap.start` pick an adapter by program extension (highest preference that resolves). Extensionless native programs try `lldb` → `codelldb` → `gdb`. Installable adapters use the same `Install_Kind` recipes as LSP (including `.Archive`: curl download + tar extract into `%LOCALAPPDATA%\volt\dap\packages\<id>`, with shims under `dap\bin`).

| Id | How it runs | Install | Notes |
| --- | --- | --- | --- |
| `debugpy` | `python -m debugpy.adapter` (stdio) | pip (`dap.install-server`) | `.py` |
| `codelldb` | TCP `127.0.0.1:13000` (`--port`) | GitHub vsix/archive | `.rs`; binary path inside the archive |
| `netcoredbg` | stdio | GitHub archive (Samsung) | `.cs`, `.dll` |
| `lldb` | `lldb-dap` or `lldb-vscode` on `PATH` | — | `.rs` / C / C++; also extensionless natives |
| `gdb` | `gdb -i=dap` on `PATH` | — | `.rs` / C / C++; also extensionless natives |
| `sharpdbg` | `sharpdbg --interpreter=vscode` on `PATH` | — | `.cs` |

If nothing resolves, Volt logs `debug: no debug adapter found (install via dap.install-server: debugpy, codelldb, netcoredbg; or put gdb/lldb-dap/sharpdbg on PATH)`.

### Start a session

```text
:debug <program> [args…]
```

- The program path is relative to the workspace root (absolute paths work too). If the file does not exist but `<program>.exe` does, `.exe` is added.
- Force an adapter with `dap.start-debugpy`, `dap.start-codelldb`, `dap.start-netcoredbg`, `dap.start-lldb`, `dap.start-gdb`, or `dap.start-sharpdbg`.
- `dap.install-server` (`space d i`) lists only installable recipes (`debugpy`, `codelldb`, `netcoredbg`). PATH adapters are not in that picker.
- Breakpoints set before the session starts are sent with the launch.

### Commands and keys

| Chord | Command | Description |
| --- | --- | --- |
| `F5` | `debug.continue` | Continues the stopped program. With no session, opens `:debug` prefilled with the last program. |
| `F8` | `debug.pause` | Pauses the running program; it stops like a breakpoint hit (jump, gutter mark, stack and locals in `*debug*`, reason `pause`). With no session, while it is still starting, or when it is already stopped, a log message says why and nothing is sent. |
| `Ctrl+F5` | `debug.stop` | Stops debugging and ends the program. |
| `Ctrl+Shift+F5` | `debug.restart` | Relaunches the same program, arguments and adapter; breakpoints are kept and sent before it runs. Also works after the program has ended (run it again). |
| `F9` / `space t b` | `debug.toggle-breakpoint` | Toggles a breakpoint on the cursor line. |
| `F10` | `debug.step-over` | Runs to the next line. |
| `F11` | `debug.step-in` | Steps into the call on this line. |
| `Shift+F11` | `debug.step-out` | Runs until the current function returns. |
| `space d i` | `dap.install-server` | Picks an installable debug adapter. |
| `space d l` | `dap.start-last` | Relaunches the last debug session. |
| — | `debug.view` | Shows the `*debug*` buffer. |
| — | `dap.start-<adapter>` | Starts with a named catalog adapter (`codelldb`, `gdb`, `sharpdbg`, `debugpy`, `netcoredbg`, `lldb`). |

Function keys and breakpoint chords are Global and work in every Vim mode. Leader chords under `space d` are Workspace / Normal.

### What you see

- **Gutter.** Breakpoints show as a dot in the gutter and are synced to the running session as you toggle them. The line where the program is stopped is highlighted. Theme tokens: `ui.debug.breakpoint` (falls back to `ui.diagnostic.error`) and `ui.debug.stopped`.
- **On a stop** the editor jumps to the stopped frame, and `*debug*` shows:
 - `Stopped: <reason>`
 - **Stack** — one line per frame, `#n name file:line`
 - **Locals** of the top frame — `name: type = value`
 - the last 40 lines of program output
- **When the program ends** `*debug*` shows `Ended (exit code N)` and a toast reports the exit code.

### gcc and lldb

lldb 19 cannot read gcc's default DWARF 5 debug info. Build with `-gdwarf-4` when compiling with gcc (for example `gcc -g -gdwarf-4 -O0 main.c -o main`), or use `clang -g`.

## Related pages

- [Builtin plugin catalog](/plugins/catalog)
- [Edit a plugin](/user-packages/edit-plugin)
- [Plugin concepts](/user-packages/concepts)
