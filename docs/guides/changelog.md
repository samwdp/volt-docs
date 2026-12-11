---
title: Changelog
description: Recent Volt editor changes relevant to docs, plugins, and in-editor help — filter by date and type.
---

# Changelog

**Help query:** "What changed in Volt?" / "Volt changelog" / "Recent Volt features"

Filter-friendly log of user-facing editor changes mirrored into these docs. Issue links use GitHub: `#N` → `https://github.com/samwdp/volt/issues/N`.

## 2026-12-11

| Type | Summary |
| --- | --- |
| feat | Browser plugin adds a right-side **Browser Dock** (`browser.dock`, `browser.dock.focus`/`leave`/`next`/`previous`/`open`/`close`, `Browser_Dock` scope `j`/`k`/`Enter`/`Ctrl+d`/`Esc`/`Ctrl+h`) listing open Browser Buffers and bookmarks, an **inline URL input** at the top of Browser Buffers (`i`/`I` in Normal mode, `browser.focus-input`, or click header; `Enter`/`Ctrl+Enter` navigates, `Esc` cancels, `Ctrl+u`/`Ctrl+w` clears), and automatic **Windows WebView2 browser extensions** from `<state dir>\webview2\extensions\` — [Browser](/plugins/browser) |

## 2026-12-07

| Type | Summary |
| --- | --- |
| fix | ACP permission picker options are choice names only (Allow / Yes proceed / No…); the tool title or bash command shows in the preview split instead of being concatenated into every row — [ACP](/plugins/acp#permissions-and-files) |
| feat | Plugin SDK ABI 4 (rebuild older User Libraries): `.Native` actions run User Library handlers against a `Host_Api` (log, focused buffer, read/write/focus buffers, buffer panel); `Plugin_Buffer` keymap scope for bindings active only in a package's own buffers; `Completion_Source` / `Completion_Item` for package autocomplete + hover — [Plugin concepts](/user-packages/concepts#native-actions-and-the-host-api), [Autocomplete providers](/user-packages/autocomplete) |
| refactor | Calculator is a fully self-contained User Library plugin (`user/calculator.odin` + `user/calculator/`); host has no calculator code; Input `*calculator*` / Output `*calculator output*` are owned Scratch Buffers, results also show in a panel under the Input; `Ctrl+c Ctrl+c` / `Ctrl+Tab` use `Plugin_Buffer` scope — [Calculator](/plugins/calculator) |
| fix | ACP `Ctrl+Tab` is a plain Workspace binding to `acp.section.next` — [ACP](/plugins/acp) |
| feat | Markdown table editing with Pretty on: the table under the cursor re-aligns as you type (alignment markers kept, columns at least 3 wide); Insert `Enter` adds a row, Insert `Tab` moves to the next cell or adds a column; Normal `Tab` jumps to the next body cell (else `pane.focus-next`); off in Multicursor Mode — [Markdown Pretty](/plugins/markdown-pretty#table-editing) |

## 2026-12-04

| Type | Summary |
| --- | --- |
| feat | ACP Subagent fold markers use nerd-font chevrons (`COD_CHEVRON_RIGHT` / `COD_CHEVRON_DOWN` via `acp_client.subagent_fold_glyph`); Claude `session_message` / `session_message_chunk` fill the fold body; child `tool_call` stays in-fold; child idle/running state collapses or expands the region; Output interleaves regions at announce (`at_item`) — [ACP](/plugins/acp) |
| feat | shipped ACP catalog replaces Cursor Agent (`agent`) with **Grok (ACP)** (`id` `grok`, `grok agent stdio`, logo `assets/acp/grok.svg`) in `config/global.toml` and built-in `DEFAULT_ACP_CLIENTS` — [ACP](/plugins/acp), [Configuration](/configuration#config-file) |
| feat | optional `[[acp.clients]].protocol_version` = `"auto"` \| `1` \| `2` (omit = auto: prefer protocolVersion 2 on initialize, reconnect with 1 on failure); pin 1 or 2 per row — [ACP](/plugins/acp), [Configuration](/configuration#config-file) |
| feat | Volt ACP client negotiates v1 and v2 per connection (`session/load` vs `session/resume` + replay, v2 `state_update` / `plan_update` for Ready/Working and Plan pane); preview — [ACP](/plugins/acp) |
| feat | `acp.pick-model` fills from ACP `configOptions` (`select` with category/id `model`, as Claude ACP exposes) and switches via `session/set_config_option`; legacy `models.availableModels` + `session/set_model` still work — [ACP](/plugins/acp) |
| feat | ACP agent catalog adds Claude (`id` `claude`, label `Claude (ACP)`): `npx -y @agentclientprotocol/claude-agent-acp`, logo `assets/acp/claude.svg`; mirrored in `config/global.toml` and built-in `DEFAULT_ACP_CLIENTS` — [ACP](/plugins/acp), [Configuration](/configuration#config-file) |
| feat | `cursor/create_plan` auto-accepts into the Plan pane (Accept/Reject picker later); `cursor/update_todos` (and `_cursor/` / `ext_method` / `ext_notification` wrappers) merge or replace Plan pane todos live and reply nested `accepted` + todos on the request form — [ACP](/plugins/acp) |
| feat | ACP Plan pane status markers use nerd-font checkbox icons instead of ASCII `[ ]` / `[~]` / `[x]`; `in_progress` animates with the same live ACP spinner as tool calls — [ACP](/plugins/acp) |
| feat | Multicursor Mode is a visible minor mode: statusline chip **MULTICURSOR** while linked cursors exist (including during Insert edits); match wash on every linked range; `g n` / `g N` enter from the word under the cursor (EOL / past last word char like Vim `*`); `Escape` in Normal clears, `Escape` from Insert keeps — [Multicursor](/plugins/multicursor) |

## 2026-12-03

| Type | Summary |
| --- | --- |
| feat | `workspace.clone` — Git URL prompt, bare `y`/`N`, oil at a project root with a suggested directory name, `Esc` runs streamed `git clone` (`--bare` when yes); on success opens the Project Workspace; bare clones also set `remote.origin.fetch` to `refs/heads/*:refs/remotes/origin/*` then open `workspace.dashboard` — [Workspace](/plugins/workspace#clone-a-remote-workspaceclone) |
| fix | Terminal Normal mode freezes the full scrollback into the Buffer so Vim navigation, Visual selection, and scroll work like a normal Buffer — [Terminal](/plugins/terminal), [Vim](/plugins/vim) |
| feat | **Odin cutover** — Volt product tree is Odin-only at repo root (`volt/`, `libs/`, `user/*.odin`, `./build.ps1`); the Rust/`cargo`/`crates/` tree is removed. Docs describe Odin paths and samples only |
| feat | DAP adapter catalog beyond debugpy — installable `debugpy` (pip), `codelldb` (GitHub vsix/archive + TCP `:13000`), `netcoredbg` (GitHub archive); PATH launch `gdb`, `lldb`/`lldb-dap`, `sharpdbg`; `dap.start-*` per adapter and shared `Install_Kind.Archive` (curl + tar) for tool installs — [DAP](/plugins/dap) |

## 2026-12-02

| Type | Summary |
| --- | --- |
| fix | `workspace.dashboard` `+ new worktree` vertical oil at the git common dir, `git fetch --prune` and a branch picker, type the worktree path, `Esc` runs `git worktree add` and opens the new workspace — [Workspace](/plugins/workspace#add-a-worktree-new-worktree) |
| feat | configure the ACP agent catalog with `[[acp.clients]]` in `config/global.toml` (`id`, `label`, `command`/`program`, `args`, `logo`); empty or omitted section keeps built-in defaults; hot-reloads with the existing `global.toml` watch (~500 ms), no rebuild — [ACP](/plugins/acp), [Configuration](/configuration#config-file) |

## 2026-12-01

| Type | Summary |
| --- | --- |
| feat | new Project Workspaces always open with a `*scratch*` Scratch Buffer; `workspace.scratch` focuses it and recreates it after you close it — [Workspace](/plugins/workspace) |
| feat | `terminal.open` and `terminal.popup` always spawn a new ConPTY session and Terminal Buffer (`*terminal*`, `*terminal-2*`, … / `Terminal`, `Terminal 2`, …); closing one buffer ends only that session; workspaces stay isolated — [Terminal](/plugins/terminal) |

## 2026-11-30

| Type | Summary |
| --- | --- |
| feat | ships an editable User Source Tree (`build/user/` with `user/build.ps1`), stages `user.dll` under `volt-user-hot/` at boot, and hot-reloads via `workspace.compile` (success on a user-library workspace) and `workspace.reload-user-library` — plugin distribution + live reload loop — [Hot reload](/user-packages/hot-reload), [Compile](/plugins/compile) |
| feat | `markdown_pretty` Builtin Plugin — conceal Markdown markers, NFM heading/list/link/task icons, anti-conceal on the cursor line and Visual selection; ordered lists keep digits and use the numbered-list icon (`list_marker_dot` / `list_marker_parenthesis` fix); `markdown.pretty.toggle`, on by default — [Markdown Pretty](/plugins/markdown-pretty) |
| fix | typing `}`, `]` or `)` as the first non-blank character of a line (Insert / Replace, File Buffers) re-indents it to the indentation of its matching opener's line; one `u` undoes it, `.` repeats it, Multicursor Mode skips it — [Vim](/plugins/vim#indentation) |
| feat | `F8` (`debug.pause`) pauses a running debug session and shows where it stopped; `Ctrl+Shift+F5` (`debug.restart`) relaunches the same program, arguments and adapter with breakpoints kept, also after the program has ended — [DAP](/plugins/dap#commands-and-keys) |
| feat | in-Buffer search (`/`, `?`, `n`, `N`, `*`, `#`, `d/foo`) uses smartcase (lowercase query ignores case) and falls back to fuzzy matching within a line when nothing matches exactly (`/hdlr` finds `handler`); `n` / `N` stop exactly on the popup's rows — [Vim](/plugins/vim#search) |
| fix | `Ctrl+d` / `Ctrl+u` centre the cursor line after the half-page move (as `zz`) in Normal and Visual mode — [Vim](/plugins/vim#half-page-scroll) |
| fix | `Ctrl+v` / `Ctrl+Shift+v` paste the clipboard's first line into the `:` command line and the inline `/` prompt instead of cancelling it — [Vim](/plugins/vim#registers-and-the-system-clipboard) |
| feat | the Files picker creates the typed path (relative to the Project Workspace root, parent folders included) when no file matches and opens it; unsafe paths are refused and the picker stays open — [Picker](/plugins/picker) |
| feat | `/` and `?` open a `Search /` / `Search ?` popup listing every match as you type (one row per match: `line:column` and the line text), nearest match in the search direction selected; `Enter` jumps and sets the pattern for `n` / `N`, `Escape` keeps the cursor. With an operator pending (`d/foo`), in Visual, or during macro replay the inline prompt is used — [Vim](/plugins/vim#search) |
| fix | a Workspace holds at most two Panes; splitting with two open does nothing, and Oil's `ctrl+\` / `ctrl+\|` open the entry in the other Pane — [Pane](/plugins/pane), [Oil](/plugins/oil#listing-keys) |
| feat | Snippets are `.vsnip` files read at run time from `snippets/<language>/` and `<state dir>/snippets/<language>/` (`all/` = every language), reloaded within a second of an edit; bodies can read the syntax tree (C# `ctor` fills the class name, `///` writes one `<param>` per parameter). No Snippets are compiled into the User Library any more — [Snippets](/plugins/snippets) |
| fix | `config/global.toml` is the only global settings file; a leftover `themes/global.toml` (which used to be read first and hide config edits) is no longer read and triggers a warning — [Configuration](/configuration#config-file) |

## 2026-11-29

| Type | Summary |
| --- | --- |
| fix | `^` goes to the first non-blank character (exclusive, so `d^` / `c^` keep the cursor character; extends Visual to the first non-blank); `0` still goes to column 0 — [Vim](/plugins/vim#line-start-motions) |
| fix | `Delete` in Insert / Replace deletes forward (`buffer.delete-forward`; joins lines, works with Multicursor Mode, edits only the prompt in an ACP Buffer); `PageDown` / `PageUp` move one page in file Buffers in Normal, Visual and Insert (`buffer.page-down` / `buffer.page-up`) — [Vim](/plugins/vim#delete-and-page-keys), [Buffer](/plugins/buffer) |
| fix | marks are stored as line and column, follow whole-line inserts and deletes above them, are restored by `u` and kept by `:e!`; `'` / `` ` `` work in Visual mode; a jump into another Buffer switches Workspace (refused with an operator pending or in Visual); each mark name lives in one Buffer across Workspaces — [Vim](/plugins/vim#marks) |
| feat | text objects `ip` / `ap`, `is` / `as`, `it` / `at` (`dap`, `yip`, `cit`, multi-line tags, `d2it`); word, sentence, paragraph and tag objects take a count (`d3iw`, `2daw`, `v2iw`) — [Vim](/plugins/vim#text-objects) |
| fix | Visual Block (`Ctrl+v`) `d` / `x` / `y` / `p` / `P` / `r` / `~` / `u` / `U` act on the highlighted rectangle; `c` / `I` / `A` repeat the typed text on every row on `Escape`; block registers put back as blocks; one undo step each — [Vim](/plugins/vim#visual-block) |
| fix | `=` / `==` / `=ap` / Visual `=` / Visual `gq` format the covered lines through the Language Server (`textDocument/rangeFormatting`, one undo step); with no server the statusline says why — [Vim](/plugins/vim#format-operator), [LSP](/plugins/lsp) |
| feat | ``*git-status*` Magit-style UI — sections (headers, in progress, staged, unstaged, untracked, stashes, unpulled, unpushed, remote, recent commits, commit) with codicons and `git.status.*` colours; `Tab` folds sections or opens a diff, `Enter` opens the file or commit, `?` lists keys; plain keys `g n p s S u U x a Y q` and Visual selection; prefix keys `c P f F b d l z m r A R X` (1.2 s, toast lists second keys) for commit, push, fetch, pull, branches, worktrees, diff, log, stash, merge, rebase, cherry-pick, revert and reset; revert prefix is `R` ; `*git-diff*` / `*git-log*` / `*git-stash*` views; commit via `.git/COMMIT_EDITMSG` with `:w` or `ctrl+c ctrl+c`; long operations stream in the Popup; git editor bridge for interactive rebase and reword; every `git.status.*` command registered — [Git](/plugins/git) |
| feat | `gu` / `gU` / `g~` are Normal-mode operators over motions and text objects (`guiw`, `g~w`, `gUap`); `guu` / `gUU` / `g~~` act on lines (`vim.start-lowercase-operator`, `vim.start-uppercase-operator`, `vim.start-toggle-case-operator`) — [Vim](/plugins/vim#case-operators-and-g-motions) |
| feat | `ge` / `gE` move to the end of the previous word / WORD; `gv` reselects the last Visual selection (`vim.visual-reselect`) — [Vim](/plugins/vim#case-operators-and-g-motions) |
| feat | `F7` keybinding picker (`picker.open-keybindings`) lists every binding with chord, command, mode and scope; `Enter` runs the command — [Picker](/plugins/picker), [Change keybindings](/guides/change-keybindings) |
| feat | `:` command line completes command names (Ex names, aliases, editor commands) with `Tab`, cycling with `Tab` / `Shift+Tab` — [Vim](/plugins/vim#command-line) |
| feat | `F2` splits the Pane horizontally, `Tab` (Normal) focuses the next Pane (`pane.focus-next`), `Ctrl+Q` quits (`editor.quit`, warns on unsaved Buffers) — [Pane](/plugins/pane), [Vim](/plugins/vim#other-default-keys) |
| fix | `space o t` opens the terminal in a Pane (`terminal.open`); `space o T` opens the popup terminal — [Terminal](/plugins/terminal) |
| feat | new bindings `space t b` toggle breakpoint, `space b d` close buffer (alias of `space d b`), `Ctrl+d` in the Workspace Dock deletes the workspace — [DAP](/plugins/dap#commands-and-keys), [Buffer](/plugins/buffer), [Workspace Dock](/plugins/workspace-dock) |
| fix | `space w +` (mark workspace) works — the chord parser accepts `+` as a key (`ctrl++`) — [Change keybindings](/guides/change-keybindings) |
| feat | yank flash — a yank tints the copied text (`ui.yank-flash`), fading over 240 ms; an edit drops it, deletes do not flash — [Vim](/plugins/vim#yank-flash) |
| feat | Ex aliases — `:b` / `:buffer` / `:buffers` / `:ls` buffer picker, `:files` / `:find` / `:fin` file list, `:projects` / `:project` workspace switcher, `:search` / `:grep` workspace search, `:commands`, `:sp` / `:split`, `:vs` / `:vsplit`, `:format` / `:fmt`, `:term` / `:terminal`; an argument pre-fills the picker query, `:b name` jumps straight to a single match — [Vim](/plugins/vim#command-line) |
| feat | mouse — click focuses a Pane and places the cursor, double-click selects a word, triple-click a line, drag selects (autoscrolls past the Pane edge), Shift+click extends Visual, clicking a Workspace Dock row switches workspace; the wheel scrolls the Pane under the pointer 3 lines per notch without moving focus or cursor (touchpad fractions accumulate), scrolls terminal scrollback in Normal mode and moves the picker selection — [Pane](/plugins/pane#mouse) |
| feat | scrollbar thumb on the right edge of scrollable Panes, with error and warning ticks on the track — [Pane](/plugins/pane#scrollbar) |
| feat | oil listing keys in a new `Oil` keymap scope — `g .` dot entries, `g s` sort (name / name descending / most recent), `g p` preview in the next Pane, `ctrl+\` / `ctrl+\|` vertical / horizontal split, `g o` open with the Windows default app, `g R` refresh, `g ?` help, `g \` Recycle Bin toggle; deletes applied with `:w` go to the Recycle Bin and apply without the second `:w` (still asked when trash is off); new `[oil] show_hidden` / `sort` / `trash` config — [Oil](/plugins/oil#listing-keys), [Configuration](/configuration#config-file), [Change keybindings](/guides/change-keybindings) |
| feat | syntax context — a sticky header lists the enclosing blocks scrolled out above (outermost first, max 4, joined by `>`), and ghost text after a visible `}` names the block it closes when its header is off screen; tokens `ui.headerline`, `ui.headerline.background`, `ui.ghost-text`; needs a tree-sitter grammar — [Tree-sitter](/plugins/treesitter#syntax-context) |
| feat | `syntax.grammars` picker of registered languages (installed ones marked, `Enter` installs or updates); `syntax.update-grammars` rebuilds every installed grammar in turn — [Tree-sitter](/plugins/treesitter) |
| feat | embedded browser works — Browser Buffers (`*browser: <url>*`) show a live WebView2 page below a URL/title header, following Pane splits and hiding in other Workspaces and under the picker or a Popup; `browser.open` / `browser.navigate` (bookmark picker doubling as URL prompt), `browser.back` / `forward` / `reload`, `browser.focus`, `browser.bookmark-add` (saved to `browser-bookmarks.json`, persisted in the state directory); `i` / `a` / `o` give the page the keyboard, `Esc` returns, `F12` DevTools, new-window links open a new Browser Buffer; needs the WebView2 runtime, `VOLT_WEBVIEW=0` keeps text-only buffers. [Browser](/plugins/browser) |
| fix | workspace pickers use a shared project list — `projects.json` in the state directory (replaces `projects.txt`) and the Mark List in `marked-workspaces.txt` (replaces `config/marks.txt`); `workspace.switch` lists open workspaces (`name open · <root>`) then all unopened projects, `workspace.new` lists all projects, open ones first tagged `· open`; git worktrees (`.git` file) show `worktree of <repo>`; dot directories are scanned, `$…` folders, `node_modules`, `target` and `System Volume Information` skipped; new `[workspace] roots` / `depth` config (default `P:\`, `W:\`, home directory, depth 4) — [Workspace](/plugins/workspace), [Configuration](/configuration#config-file) |
| feat | debugging over DAP with no launch file — `:debug <program> [args…]` (lldb-dap / lldb-vscode, or debugpy for `.py`); `F5` `debug.continue`, `Ctrl+F5` stop, `F9` breakpoint, `F10` / `F11` / `Shift+F11` step over / in / out, `debug.view`; gutter breakpoints and stopped line (`ui.debug.breakpoint`, `ui.debug.stopped`); `*debug*` shows stop reason, stack, locals and output. gcc users: build with `-gdwarf-4` — [DAP](/plugins/dap) |
| feat | `syntax.install-grammar` clones and compiles the focused buffer's tree-sitter grammar (`CC`, else gcc, else clang) into the grammar directory (`VOLT_GRAMMAR_DIR`, else `%LOCALAPPDATA%\volt\grammars`) and installs its upstream `highlights.scm`, preferred over the built-in query; query predicates (`#eq?`, `#match?`, `#any-of?`, negations, `#lua-match?`) applied — [Tree-sitter](/plugins/treesitter) |
|  | incremental highlighting — edits reparse incrementally and re-query only changed lines, so large files stay fast — [Tree-sitter](/plugins/treesitter#performance) |
| feat | config file parsed as real TOML; syntax errors, unknown sections and keys, wrong types and out-of-range values (clamped) become warnings naming the line and key, shown in a `config: N problem(s) in <file>` toast and logged; after a syntax error nothing from the file applies; dotted option names must be quoted — [Configuration](/configuration#config-problems) |
| feat | `[terminal] args = [...]` is passed to the shell — [Change the terminal shell](/guides/change-terminal-shell) |
| fix | a theme file with a syntax error is not applied (current colours stay, toast says why), including during hot reload; bad colours and unknown pallet names are skipped and reported — [Change theme](/guides/change-theme) |
| feat | git core loop in `*git-status*` (`git.status`, `space g s`): `s` stage / `u` unstage (file or section header), `x` `x` discard, `=` diff, `Enter` open file or commit, `c` commit via `.git/COMMIT_EDITMSG` + `:w`, `P` push / `F` pull `--ff-only` in a Command Stream popup, `l` log graph, `r` refresh; `s` / `u` stage and unstage hunks in `*git-diff*` — [Git](/plugins/git) |
| feat | `lsp.stop` stops the focused Buffer's server (no autostart until `lsp.start` / `lsp.restart`); `space l R` `lsp.restart`; `space l l` `lsp.log` opens `*lsp log*` with server stderr and log/show messages; Visual `space l f` formats the selected lines (`textDocument/rangeFormatting`) — [LSP](/plugins/lsp) |
| feat | theme picker (`F6`, `picker.open-themes`) opens on the current theme `(current)`, previews as you move, `Escape` restores, `Enter` keeps and saves to `active-theme.txt` (restored at start); `theme.reload`; the current theme file reloads automatically when it changes — [Change theme](/guides/change-theme) |
| feat | per-user state directory `VOLT_STATE_DIR` (else `%LOCALAPPDATA%\volt`) holds `active-theme.txt` and `projects.txt` — [Configuration](/configuration) |
| feat | statusline segment kinds `Git_Branch`, `Diagnostics` (`E2 W1`), `Language`, `Language_Server` (`…` while starting); default layout left mode · buffer · diagnostics, right branch · lsp · language · cursor; `ui.statusline.<segment id>` colours; empty segments take no space — [Edit a plugin](/user-packages/edit-plugin) |
| fix | ACP agents (Cursor Agent `agent acp` and others) no longer stay on `connecting` — the client now speaks newline-delimited JSON over stdio (one JSON object per line) instead of `Content-Length` frames; non-JSON lines on the agent's stdout are skipped — [ACP](/plugins/acp) |
| feat | oil edit-to-apply — edit a Directory Buffer and `:w` creates, deletes, and renames/moves entries; deletes need a second `:w`; unsafe or duplicate names refused; edited listings show ` [+]` and guard close/quit — [Oil](/plugins/oil#edit-to-apply) |

## 2026-11-28

| Type | Summary |
| --- | --- |
| feat | one Language Server Session per server, project root, and workspace (files attach instead of restarting); live `didChange` / `didSave` / `didClose`; requests wait for initialize; rust-analyzer rooted at the Cargo `[workspace]` — [LSP](/plugins/lsp) |
| feat | built-in servers add marksman, typescript-language-server, vscode-json/html/css-language-server, clangd, jedi-language-server, zls, gopls, yaml-language-server, bash-language-server, csharp-ls, lua-language-server (auto-start from `PATH` or `%LOCALAPPDATA%\volt`) — [LSP](/plugins/lsp) |
| feat | diagnostics drawn in the buffer (severity underline + end-of-line message, `ui.diagnostic.*` tokens); `space s d` diagnostics picker across all servers — [LSP](/plugins/lsp) |
| feat | `K` hover shows diagnostics at once, then appends server hover; `Esc` or `K` closes — [Hover](/plugins/hover) |
| feat | autocomplete opens while typing an identifier in Insert and after server trigger characters (`Ctrl+Space` still manual); incomplete lists re-requested; `sortText` order, `filterText` matching, muted `detail` column; `Ctrl+y` uses the server edit range — [Autocomplete](/plugins/autocomplete) |
| feat | files open at the top; CRLF edited as LF and saved as CRLF; atomic saves (temp file + rename) — [Buffer](/plugins/buffer) |
| feat | ` [+]` statusline marker for modified File Buffers; `buffer.close` and window close warn once on unsaved changes (second close discards / quits); `workspace.save` writes only modified buffers — [Buffer](/plugins/buffer) |
| feat | Vim text objects after operators (`diw`, `daw`, `ci(`, `ci"`, `da"`, `yi(`; objects `w W ( ) b { } B [ ] < >` and quotes `"` `'` `` ` ``) — [Vim](/plugins/vim) |
| feat | Vim counts (`3j`, `5x` as one undo step, `2dw` / `d2w`, `2dd`, `12G` / `12gg`, `3.`); count before an operator multiplies; shown in the statusline, `Escape` drops it — [Vim](/plugins/vim) |
| feat | dot repeat `.` and macros `q{a-z}` … `q`, `@{a-z}`, `@@` (statusline `recording @a`) — [Vim](/plugins/vim) |
| feat | unnamed register mirrors the system clipboard; `p` pastes text copied in other programs; `"a`–`"z` / `"A`–`"Z` (append), `"+` / `"*`, `"_`; Insert `Ctrl+Shift+v` pastes — [Vim](/plugins/vim) |
| feat | `:` command line with ranges (`%`, `N,M`, `.`, `$`, `+N`/`-N`, Visual `'<,'>`): `:w`, `:wa`, `:q[!]`, `:bd[!]`, `:wq`/`:x`, `:qa[!]`, `:wqa`/`:xa`, `:e path`, `:e!`, `:s/pat/rep/[gi]`, `:set wrap`/`nowrap`, `:!cmd`, `:N`; other names run editor commands by name or unique prefix — [Vim](/plugins/vim) |
|  | holding `Backspace`, arrows, or `Ctrl` chords auto-repeats (`Escape` and F-keys do not) — [Vim](/plugins/vim) |
| feat | `pane.split-horizontal` (stacked) / `pane.split-vertical` (side by side) draw every Pane with a 1px separator; the focused Pane shows the cursor and overlays, and page size / wrap follow it. One orientation per Workspace; one Buffer in two Panes shares scroll — [Pane](/plugins/pane) |
| feat | Workspace Dock drawn as a left column listing Workspaces (`default` for the Default Workspace), active one highlighted, accent edge while focused; `space t d` toggles, `Ctrl+h` focuses, `j`/`k` switch, `Escape`/`Ctrl+l` leave — [Workspace Dock](/plugins/workspace-dock) |
| feat | ACP buffer is a transcript plus an input region under a `──── <state> · type below, ctrl+enter sends ────` header; `I` types, `Ctrl+Enter` (`acp.send`) sends, `acp.cancel` stops a turn; transcript shows `## You` / `## Agent`, `> ` thoughts, `• title [status]` tool calls, `[ ]`/`[~]`/`[x]` plan entries — [ACP](/plugins/acp) |
| feat | ACP permission requests open an "agent asks permission" picker (closing it denies); agents read files (including unsaved buffer text) and write files (open buffers update); streaming no longer disturbs typed input or the cursor — [ACP](/plugins/acp) |
| fix | terminal handles full-screen programs — scroll regions, insert/delete chars and lines, alternate screen (vim/less restore the shell screen), application cursor keys, 256-colour and truecolour, cursor-position / device-attribute replies (prompts that waited for them no longer hang) — [Terminal](/plugins/terminal) |
| feat | when `workspace.compile` finishes, file locations in its output (rustc/cargo, odin, msvc, tsc, gcc/clang, go) become quickfix entries with their message; missing files are ignored; the log reports the count — [Compile](/plugins/compile) |
| fix | `-` from a file lists the file's directory with the cursor on that file — [Oil](/plugins/oil) |
| feat | picker rows ranked fzy-style (substring over subsequence, word-start and run bonuses, gap penalties); every space-separated term must match; non-ASCII queries work — [Picker](/plugins/picker) |
| feat | rainbow parens (`rainbow.paren.depth.1`–`8`) and show-paren (`ui.show-paren.match` / `.mismatch`) now drawn; brackets in strings and comments are skipped — [Rainbow Parens](/plugins/rainbow-parens), [Show Paren](/plugins/show-paren) |
| feat | multicursor edits mirror at every linked match (typing, `Backspace`, `x`, `ciw`, …) as one undo step; `Escape` from Insert keeps cursors, `Escape` in Normal clears; secondary cursors drawn as outlined cells — [Multicursor](/plugins/multicursor) |
| feat | `lsp.rename` (`space l r`, `:rename new` / `:LspRename new`), `lsp.format` (`space l f`), `lsp.code-actions` (`ctrl+space` in Normal, `space l a`), `lsp.document-symbols` (`space l s`), `lsp.workspace-symbols` (`space l S`); edits apply to open buffers or files on disk; server `workspace/applyEdit` supported — [LSP](/plugins/lsp) |
| feat | `[langs.<id>]` `indent` / `use_tabs` / `format_on_save` in `config/global.toml`; each File Buffer's indent unit follows the file's own style, else the config, else 4 spaces (Scratch Buffers keep tabs) — [Buffer](/plugins/buffer) |
| feat | Enter auto-indents (extra level after `{` `(` `[` and Python `:`; between a bracket pair the closer gets its own line); `o` / `O`, Tab, and Visual `>` / `<` use the indent unit — [Vim](/plugins/vim#indentation) |
| feat | Normal `gcc` (with counts, `3gcc`) and Visual `gc` toggle the language's line comment (`//`, `#`, `--`, `;`; languages without line comments log a message) — [Vim](/plugins/vim#comments) |
| feat | `format_on_save = true` formats through the Language Server after a save and saves again — [Buffer](/plugins/buffer) |
| fix | `workspace.search` runs a debounced background `git grep -F -i` for the typed query (`(searching…)` until rows arrive; `(type to search the project)` when empty) — [Workspace](/plugins/workspace) |
| fix | `workspace.new` shows the last project scan at once (`%LOCALAPPDATA%\volt\projects.txt`, filtered to the configured roots) and refreshes when the background rescan finishes — [Workspace](/plugins/workspace) |

## 2026-11-06

| Type | Summary |
| --- | --- |
| feat | Go to definition, references, and implementation can open a read-only decompiled or virtual document (`lsp-metadata`) from any language server; Roslyn MetadataAsSource temp files and `csharp:` URIs stay pinned to the originating session — [LSP](/plugins/lsp) |

## 2026-11-03

| Type | Summary |
| --- | --- |
| feat | Builtin `snippets` plugin: `.vsnip` under `user/snippets/<lang>/`, Autocomplete Provider `snippets` (after LSP, no or_group), Snippet Mode Tab/Shift+Tab/Escape; C# `xmldoc.vsnip` (`///`) — [Snippets](/plugins/snippets) |

## 2026-11-02

| Type | Summary |
| --- | --- |
| feat | Autocomplete accept applies LSP `additionalTextEdits` (imports / usings / includes) after the primary insert; resolves completion items when needed — [Autocomplete](/plugins/autocomplete) |

## 2026-10-30

| Type | Summary |
| --- | --- |
| polish | Markdown Pretty display decodes HTML entities (`&nbsp;`, `&lt;`, numeric refs, common named) and CommonMark backslash escapes (`\<`, `\>`, `\.`) in painted text; source stays canonical. Affects hover, ACP markdown, and markdown buffers when Pretty is on; anti-conceal / Raw still show source |

## 2026-10-29

| Type | Summary |
| --- | --- |
| feat | Default C# Language Server is `roslyn-language-server` (`.cs`/`.razor`/`.cshtml` auto-start, `--autoLoadProjects` + `initializationOptions.autoLoadProjects: 500`); `csharp-ls` is manual via `lsp.start-csharp-ls`; multi-session definition/refs/etc. keep results when one server errors — [LSP](/plugins/lsp) |

## 2026-10-28

| Type | Summary |
| --- | --- |
| feat | Shared theme option `line_height` in `global.toml`: float multiplier on native font line height (`1.0` = native, clamped `0.5..=3.0`); affects layout row pitch / chrome only — [Change theme and font](/guides/change-theme), [Configuration](/configuration) |
| feat | Terraform language package (`lang-terraform`): tree-sitter dialect from tree-sitter-hcl, `.tf`/`.tfvars`/`.tofu` auto-attach (HCL keeps `.hcl`/`.nomad` only); LSP `terraform-ls` with document language IDs `terraform` / `terraform-vars` — [LSP](/plugins/lsp), [Add a language](/languages/add-language) |

## 2026-10-21

| Type | Summary |
| --- | --- |
| feat | `acp.capabilities` and prompt `/capabilities` show ACP agent and session capabilities in the Output pane and a one-line footer summary — [ACP](/plugins/acp) |
| feat | Cursor CLI ACP methods: question and plan pickers, Plan pane todos, task regions, and generated-image messages — [ACP](/plugins/acp) |

## 2026-10-20

| Type | Summary |
| --- | --- |
| feat | ACP Subagents: `subagent_update` sessions stay in the parent ACP buffer as collapsible regions (`]` / `[` / `za`, `Ctrl+x` cancel); modeline shows `sub:{title}` and a muted running count — [ACP](/plugins/acp) |
| feat | PowerShell language package (`lang-powershell`): tree-sitter grammar, `.ps1`/`.psm1`/`.psd1` auto-attach, theme defaults, file icons; LSP via PowerShell Editor Services (GitHub release install) — [LSP](/plugins/lsp), [Add a language](/languages/add-language) |

## 2026-10-06

| Type | Summary |
| --- | --- |
| feat | `workspace.new` and `workspace.switch` pickers include `+ Create New`: oil at the first project search root, one new directory (trailing `/`) runs `git init` and opens the workspace — [Workspace](/plugins/workspace) |

## 2026-09-18

| Type | Summary |
| --- | --- |
| feat | Browser bookmarks picker: `Ctrl+r` renames friendly name, then restores picker focus — [Browser](/plugins/browser) |
| feat | Embedded browser: tabs, bookmarks, bookmark-add, and browser dock (`j`/`k`/`Ctrl+d`) — [Browser](/plugins/browser) |
| feat | In-editor help: `help` command + **F1** opens docs search in a browser split — [Help](/plugins/help) |
| feat | Picker previews show more file body lines (shared 256-line cap) and configurable split fraction — [Picker](/plugins/picker) |
| fix | User Library hot reload after `workspace.compile` (Windows staging under `volt-user-hot/`) — [Hot reload](/user-packages/hot-reload) |

## 2026-09-17

| Type | Summary |
| --- | --- |
| feat | Workspace dock + switch picker keybinds: dock `j`/`k`/`Ctrl+d`; switch picker `Ctrl+d` deletes — [Workspace dock](/plugins/workspace-dock), [Workspace](/plugins/workspace) |

## 2026-09-13

| Type | Summary |
| --- | --- |
| feat | Owned Process / Process Launch lifecycle: Workspace Close and Application Quit tear down terminals, jobs, LSP, DAP, and ACP helpers ([#94](https://github.com/samwdp/volt/issues/94); also [#87](https://github.com/samwdp/volt/issues/87), [#88](https://github.com/samwdp/volt/issues/88), [#89](https://github.com/samwdp/volt/issues/89)) |

## 2026-09-12

| Type | Summary |
| --- | --- |
| feat | LSP lifecycle/start commands and ACP dock, plan/output pane switch, session/model pickers — [LSP](/plugins/lsp), [ACP](/plugins/acp) |

## Related pages

- [Getting Started](/getting-started)
- [Builtin plugin catalog](/plugins/catalog)
