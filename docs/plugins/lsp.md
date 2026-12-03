---
title: LSP Plugin
description: Language server integration — start/stop from pickers, navigation (including decompiled and virtual documents), diagnostics, code actions, Copilot, roslyn-language-server (default C#), csharp-ls, PowerShell Editor Services, terraform-ls, and auto-start on file open.
---

# LSP Plugin

**Help query:** "What does the lsp plugin do?" / "How do I use lsp in Volt?" / "How do I start rust-analyzer?" / "C# LSP in Volt?" / "How do I start roslyn-language-server?" / "How do I start csharp-ls?" / "PowerShell LSP in Volt?" / "Terraform LSP in Volt?" / "Which language servers does Volt start?" / "How do I start terraform-ls?" / "How does go to definition open decompiled source?"

The **lsp** plugin is Volt's language server integration. It starts and stops servers, jumps to definition/references/implementation, shows diagnostics and code actions, supports Copilot sign-in, and auto-starts the right server when matching files open. Live sessions are Owned Processes: Workspace Close and Application Quit tear them down through Process Launch.

| | |
| --- | --- |
| Package name | `lsp` |
| Module | `user/lsp.odin` |

## What it does

- Start, stop, and restart language servers (stop/restart choose a live session from a picker)
- Go to definition, references, and implementation, including a read-only decompiled or virtual document when the target is not a project file
- Show diagnostics and code actions
- Install servers via picker and manage Copilot auth
- Auto-start servers from `buffer.file-open` hook bindings by extension
- Expose per-server `lsp.start-*` commands (rust-analyzer, marksman, `roslyn-language-server`, `csharp-ls`, typescript-language-server, `powershell-editor-services`, `terraform-ls`, and others)

## Commands

| Command | Description |
| --- | --- |
| `lsp.start` | Starts the language servers registered for the active file. |
| `lsp.stop` | Stops a live Language Server Session chosen from a picker. |
| `lsp.restart` | Restarts a live Language Server Session chosen from a picker. |
| `lsp.log` | Opens the live LSP transport log buffer. |
| `lsp.definition` | Jumps to the LSP definition under the cursor, including a decompiled or virtual document. |
| `lsp.references` | Finds LSP references for the symbol under the cursor, including a decompiled or virtual document. |
| `lsp.implementation` | Jumps to LSP implementations for the symbol under the cursor, including a decompiled or virtual document. |
| `lsp.diagnostics` | Opens a picker of current LSP diagnostics from live servers. |
| `lsp.code-actions` / `lsp.code-action` | Opens LSP code actions available at the cursor. |
| `lsp.copilot-sign-in` | Starts GitHub Copilot device authentication for the active file. |
| `lsp.copilot-sign-out` | Signs the active GitHub Copilot language server session out. |
| `lsp.install-server` | Installs a Language Server from a picker, or a Spec id. |

Additional `lsp.start-*` commands exist per registered server — see `user/lsp.odin`.

## Keybindings

| Chord | Command | Scope |
| --- | --- | --- |
| `Ctrl+Space` | `lsp.code-actions` | Workspace (Normal) |

## Notes

Auto-start bindings fire on `buffer.file-open` for registered extensions (`.rs`, `.md`, `.ts`/`.tsx`/`.js`/`.jsx`, `.cs`/`.razor`/`.cshtml`, `.ps1`/`.psm1`/`.psd1`, `.tf`/`.tfvars`/`.tofu`, and more). Language-server specs are exported from `user/lsp.odin` via `language_servers()`. Auto-start and `lsp.start` only launch servers with `enabled_by_default` (manual alternatives need their `lsp.start-*` command).

Definition, references, implementation, hover, and similar multi-session requests aggregate across live Language Server Sessions for the file. If one Session errors, Volt still returns results from Sessions that succeeded; the request fails only when every non-Copilot Session fails.

`lsp.definition`, `lsp.references`, and `lsp.implementation` open a normal project file when the location is in an open workspace or under the Language Server Session root. Any other location — a path outside those roots, or a URI with no filesystem path — opens a read-only `lsp-metadata` buffer. The buffer is pinned to the language server, session root, and server URI that returned the location, so later jumps in that buffer stay on that session.

**roslyn-language-server** returns decompiled metadata as a temporary `file://` URI under MetadataAsSource. Volt reads that file into the `lsp-metadata` buffer. `textDocument/didOpen` for that document does not send `workspace/didChangeWatchedFiles` Created, so Roslyn keeps it as metadata-as-source instead of a new project file.

A location with no filesystem path (for example `csharp:/...` from **csharp-ls**) is fetched from the originating server with `workspace/textDocumentContent`, then `csharp/metadata` when the URI uses the `csharp:` scheme. The same read-only buffer and pin apply.

**C#:** Default Language Server is **roslyn-language-server** (`roslyn-language-server`): enabled by default for `.cs`, `.razor`, and `.cshtml` auto-start (`lsp.auto-start-csharp` / razor / cshtml). Install with `lsp.install-server` (dotnet tool, prerelease) or start with `lsp.start-roslyn-language-server`. Launch args include `--stdio` and `--autoLoadProjects`; initialize also sends `initializationOptions.autoLoadProjects: 500`. Root strategy is markers-or-workspace with `*.sln`, `*.slnx`, and `*.csproj` (a Solution loads into one Language Server Session). Document language ids map `.razor` / `.cshtml` to `razor`. **csharp-ls** remains registered but manual (`enabled_by_default=false`): start with `lsp.start-csharp-ls` (same extensions and Solution-oriented roots; keeps its `csharp` workspace configuration). Prefer one C# server at a time unless you intentionally run both.

**PowerShell:** The `lang-powershell` package (`user/lang/powershell.odin`) attaches on `.ps1`, `.psm1`, and `.psd1` and registers tree-sitter grammar [airbus-cert/tree-sitter-powershell](https://github.com/airbus-cert/tree-sitter-powershell). Highlight queries ship under `libs/…/assets/grammars/queries/powershell/`. Default editor settings for the language id live in `themes/global.toml` under `[langs.powershell]`. LSP uses **PowerShell Editor Services** (`powershell-editor-services`): run `lsp.install-server` and pick that id, or `lsp.start-powershell-editor-services`. Install unpacks the `PowerShellEditorServices.zip` GitHub release and runs `Start-EditorServices.ps1` via `pwsh`. Workspace roots can include `*.psd1` or `PSScriptAnalyzerSettings.psd1` markers.

**Terraform:** The `lang-terraform` package (`user/lang/terraform.odin`) attaches on `.tf`, `.tfvars`, and `.tofu`. Syntax uses the Terraform dialect from [tree-sitter-grammars/tree-sitter-hcl](https://github.com/tree-sitter-grammars/tree-sitter-hcl) (`dialects/terraform`). Highlight queries ship under `libs/…/assets/grammars/queries/terraform/`. Defaults live in `themes/global.toml` under `[langs.terraform]`. Generic HCL (`lang-hcl`) covers `.hcl` and `.nomad` only — not `.tf`. LSP uses **terraform-ls** (`terraform-ls`): run `lsp.install-server` and pick that id, or `lsp.start-terraform-ls`. The server language id is `terraform`; `.tfvars` documents use language id `terraform-vars`. Workspace root markers include `*.tf`, `*.tfvars`, and `.terraform.lock.hcl`.

LSP integration (`clients/lsp_client/lsp_client.odin`, `libs/editor/lsp.odin`, `libs/editor/lsp_start.odin`):

- **One server per project.** Volt runs one Language Server Session per server, project root, and workspace. Opening more files of the same language attaches them to the running server instead of restarting it. **rust-analyzer** is rooted at the Cargo `[workspace]` manifest, so one process serves every crate in the workspace.
- **Live sync.** Edits stream to the server every frame (`textDocument/didChange`), plus `didSave` and `didClose`.
- **Startup.** Requests wait until the server finishes initializing; until then Volt logs `lsp: language server is still starting`. Server errors and `window/showMessage` warnings go to the log. If a server exits, Volt logs `run lsp.start to restart it`.
- **Built-in servers.** rust-analyzer, ols, tombi, marksman, typescript-language-server, vscode-json-language-server, vscode-html-language-server, vscode-css-language-server, clangd, jedi-language-server, zls, gopls, yaml-language-server, bash-language-server, csharp-ls, and lua-language-server. Each auto-starts when its program is on `PATH` or under `%LOCALAPPDATA%\volt\bin`, `lsp\bin`, or `lsp\packages\<id>`.
- **Diagnostics in the buffer.** Each diagnostic range gets an underline in its severity colour, and the most severe message shows at the end of the line. Colours come from theme tokens `ui.diagnostic.error`, `ui.diagnostic.warning`, `ui.diagnostic.info`, and `ui.diagnostic.hint`.
- **Diagnostics picker.** `space s d` (`lsp.diagnostics`) lists diagnostics from all live servers with severity, for example `file.rs:3:5 warning: message`.
- **Hover.** `K` (`hover.toggle`) — see [Hover](/plugins/hover).
- **Completion.** Opens automatically while typing an identifier or after a server trigger character; `Ctrl+Space` opens it manually — see [Autocomplete](/plugins/autocomplete).
- **Rename.** `space l r` (`lsp.rename`) opens `:rename <word under cursor>`; edit the name and press Enter. `:rename new` / `:LspRename new` work directly.
- **Format.** `space l f` (`lsp.format`) formats the document. In Visual mode `space l f` formats only the selected lines (`textDocument/rangeFormatting`). The Vim `=` / `gq` operators (`==`, `=ap`, Visual `=` / `gq`) also send `rangeFormatting` for just the lines they cover — see [Vim — Format operator](/plugins/vim#format-operator).
- **Stop and restart.** `lsp.stop` stops the focused Buffer's server, and it does not autostart again until `lsp.start` or `lsp.restart`. `space l R` (`lsp.restart`) stops the focused Buffer's server and starts it again.
- **Server log.** `space l l` (`lsp.log`) opens the `*lsp log*` Scratch Buffer with each server in the Workspace: its stderr and its `window/logMessage` and `window/showMessage` text (the last 256 KiB per server). Run it again to refresh.
- **Code actions.** `ctrl+space` in Normal or `space l a` (`lsp.code-actions`) opens a picker of actions at the cursor. Actions resolve lazily (`codeAction/resolve`) and commands run via `workspace/executeCommand`.
- **Symbols.** `space l s` (`lsp.document-symbols`) picks a symbol in the document; `space l S` (`lsp.workspace-symbols`) picks a workspace symbol matching the word under the cursor.
- **Workspace edits.** Edits from rename, format, and code actions apply to open Buffers (one undo step each) or straight to files on disk. Server `workspace/applyEdit` requests are applied and answered.

## Related pages

- [ACP Plugin](/plugins/acp)
- [Builtin plugin catalog](/plugins/catalog)
- [Edit a plugin](/user-packages/edit-plugin)
- [Add a language](/languages/add-language)
- [Plugin concepts](/user-packages/concepts)
