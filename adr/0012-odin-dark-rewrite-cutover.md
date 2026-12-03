# Odin cutover completed; Rust product tree removed

**Status:** COMPLETED (cutover done).

Volt's product tree is Odin-only at the repository root. The old parallel `odin/` layout and the Rust/`cargo`/`crates/` tree are gone; daily driver and maintenance land on Odin. Build with `./build.ps1` / `./build.sh` (see `TOOLCHAIN.md`). Layout: `volt/` (exe), `libs/` (engine), `clients/` (LSP/DAP/ACP/JSON-RPC), `user/` (User Library + `user/sdk` C ABI), `plays/` (Play harness), `themes/`, `config/`, `snippets/`.

## What the cutover required (historical MUST bar)

Windows SDL shell; Window→Workspace→Pane/Popup→Buffer editing with an Odin-owned text buffer; Vim-shaped editing (Normal/Insert/Visual); keymaps and core Minor Modes; User Library as an Odin shared library with a versioned C ABI; Plugin SDK concepts matching the author model, with Builtin Plugins ported for MUST workflows; tree-sitter highlight and themes; shared Odin JSON-RPC under lsp/dap/acp clients; lsp-client sessions (diagnostics/completion); picker and oil/workspace open; Process Registry and Command Stream; git status/fringe usefulness; terminal PTY; ACP Dock and ACP Subagent. MUST Builtin Plugins at flip included: `buffer`, `vim`, `picker`, `oil`, `workspace`, `workspace_dock`, `lsp`, `terminal`, `acp`, `git`, `autocomplete`, `hover`, `treesitter`, `compile`, `help`, `multicursor`, `rainbow_parens`, `show_paren`, `snippets`, `undotree`, `pane` (plus keymap/statusline/theme/lang exports the shell needs).

## Decision record

Strangler dogfooding was rejected in favor of one cut when the MUST bar was met. Until flip, Rust Volt took maintenance only (bugfixes and security)—no new product features that moved the finish line. Readiness proof was automated lib tests plus Play harness integration (drive real editor actions, assert observable results) and periodic flip rehearsals—not daily dogfood. Product language stays the `CONTEXT.md` vocabulary; only the implementation language changed.

## After cutover

Continue expanding Builtin Plugins and platforms (macOS/Linux) on the Odin tree. Plays and `./build.ps1 test` / `./build.ps1 play` remain the proof path. Docs and skills cite Odin paths (`user/*.odin`, `libs/`, `./build.ps1`) only.
