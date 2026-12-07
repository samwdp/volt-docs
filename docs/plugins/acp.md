---
title: ACP Plugin
description: Agent Client Protocol integrations — clients, sessions, models, permissions, plan/output panes, session capabilities, ACP Subagents in the parent buffer, Cursor CLI extension methods, and the ACP dock.
---

# ACP Plugin

**Help query:** "What does the acp plugin do?" / "How do I use acp in Volt?" / "How do I open the ACP dock?" / "How do ACP Subagents work?" / "How do I see ACP session capabilities?" / "How do Cursor CLI ACP methods work?"

The **acp** plugin integrates **Agent Client Protocol** clients into Volt. It manages client/session/model/mode pickers, permission approve/deny, an ACP buffer with plan/output panes, **ACP Subagent** regions inside the parent buffer, and an ACP dock for switching root sessions. ACP helper processes are Owned Processes tied to workspace lifetime.

| | |
| --- | --- |
| Package name | `acp` |
| Module | `user/acp.odin` |

## What it does

- Pick and connect ACP clients configured in user config
- Create sessions and switch modes/models
- Switch focus between plan and output panes
- Handle permission prompts (approve/deny)
- Provide dock navigation and input focus helpers
- Multiplex ACP Subagents (`subagent_update`) as collapsible regions inside the parent ACP buffer
- Advertise `clientCapabilities.subagents` so agents can create ACP Subagents
- Show ACP agent and session capabilities (`acp.capabilities` or `/capabilities`)
- Handle Cursor CLI extension methods (`cursor/ask_question`, `cursor/create_plan`, `cursor/update_todos`, `cursor/task`, `cursor/generate_image`)

## ACP Subagents

When an agent creates an ACP Subagent, Volt keeps that work in the parent ACP buffer and one ACP Dock row. Each ACP Subagent uses its own session id on the same connection. Those ids render as collapsible regions in the parent buffer. v1 supports render, region navigation and fold, permission attribution, load and replay into the parent, and cancel. There is no separate prompt surface for an ACP Subagent. Cancel applies to the current ACP Subagent only when that association advertises cancel. Otherwise `acp.cancel` cancels the root session.

Fold headers use nerd-font chevrons from `acp_client.subagent_fold_glyph` (closed `COD_CHEVRON_RIGHT`, open `COD_CHEVRON_DOWN`), not ASCII `[+]` / `[-]`. Output places each region at the transcript item index when it was announced (`at_item`), so a finished child stays interleaved with later root messages instead of always sinking to the bottom.

Child traffic stays inside the fold body: Claude ACP `session_message` / `session_message_chunk` (and child `agent_message_chunk`) append there; child `tool_call` / `tool_call_update` stay in the fold, not the parent item stream. Child `state_update` and mirrored `subagent_update.state` patches expand the fold while `running` / `requires_action` and collapse it on `idle` without driving the root session Ready/Working state.

When an ACP client is connected and an ACP buffer is focused, the modeline shows the sticky current ACP Subagent title as `sub:{title}`. If that buffer has ACP Subagents in Running or RequiresAction, it also shows `×{count}` in the muted modeline token.

## Commands

| Command | Description |
| --- | --- |
| `acp.pick-client` | Opens the ACP client picker. |
| `acp.pick-session` | Opens the ACP session picker for the active client. |
| `acp.new-session` | Creates a new ACP session for the active client in a new buffer. |
| `acp.pick-mode` | Opens the ACP mode picker for the active session. |
| `acp.pick-model` | Opens the ACP model picker for the active session (see [Models](#models)). |
| `acp.cycle-mode` | Cycles to the next ACP session mode. |
| `acp.section.next` | Focuses the next ACP buffer section: Plan, Output, Input (`Ctrl+n`; `Ctrl+Tab` also cycles). |
| `acp.section.previous` | Focuses the previous ACP buffer section. |
| `acp.complete-slash` | Opens ACP slash command completion. |
| `acp.focus-input` | Focuses the ACP input section and enters insert mode. |
| `acp.disconnect` | Disconnects the active ACP client. |
| `acp.permission-approve` | Approves the latest ACP permission request. |
| `acp.permission-deny` | Denies the latest ACP permission request. |
| `acp.dock.toggle` | Shows or hides the ACP dock for the active workspace. |
| `acp.dock.previous` | Moves to the previous ACP buffer in the dock list. |
| `acp.dock.next` | Moves to the next ACP buffer in the dock list. |
| `acp.subagent.next` | Selects the next ACP Subagent region in the active buffer. |
| `acp.subagent.previous` | Selects the previous ACP Subagent region in the active buffer. |
| `acp.subagent.toggle-fold` | Toggles fold for the current ACP Subagent region. |
| `acp.cancel` | Cancels the current ACP Subagent when cancel-capable, otherwise the root session. |
| `acp.capabilities` | Shows ACP agent and session capabilities for the active ACP buffer. |

## Keybindings

| Chord | Command | Scope |
| --- | --- | --- |
| `Shift+Tab` | `acp.cycle-mode` | Global (Insert) |
| `Ctrl+Tab` | `acp.section.next` | Workspace |
| `Ctrl+m` | `acp.pick-model` | Workspace (Normal) |
| `Ctrl+s` | `acp.pick-session` | Workspace (Normal) |
| `Ctrl+x` | `acp.cancel` | Workspace |
| `j` / `k` | `acp.dock.next` / `previous` | AcpDock |
| `I` | `acp.focus-input` | Workspace (Normal) on ACP buffer |
| `]` | `acp.subagent.next` | Workspace (Normal) on ACP buffer |
| `[` | `acp.subagent.previous` | Workspace (Normal) on ACP buffer |
| `za` | `acp.subagent.toggle-fold` | Workspace (Normal) on ACP buffer |

## Models

`acp.pick-model` (`Ctrl+m`) lists models the active session advertises. Modern agents (Claude ACP) put the list in ACP `configOptions` as a `select` with category or id `model`; Volt fills the picker from that and switches with `session/set_config_option`. Legacy agents still use `models.availableModels` and `session/set_model`. Session updates that replace `configOptions` refresh the picker the same way.

## Session capabilities

`acp.capabilities` focuses the ACP buffer even when another buffer is active, switches to the Output pane, scrolls to the report, and writes a one-line summary in the ACP footer (`client: … · protocol: … · agent: …`).

In the ACP prompt, `/capabilities` and the text `acp.capabilities` are local commands, the same as `/clear`. Volt handles them and does not send them to the agent. `/clear` starts a new ACP session.

If no session is connected, the output and the footer say `ACP session is not connected.`

System messages in the ACP transcript use the default text color.

## Cursor CLI methods

Volt's ACP client handles [Cursor CLI ACP](https://cursor.com/docs/cli/acp) extension methods on the connection. Standard ACP `subagent_update` still creates ACP Subagents. These `cursor/` methods are extra. Shipped `[[acp.clients]]` rows in `config/global.toml` stay the same, and no new `acp.*` commands are added.

`cursor/ask_question` blocks until the picker finishes. Volt opens one picker per question. The picker title is the request title plus the question prompt. Rows are the options plus **Skip**. Enter sends one selected option id. After the last question, Volt replies outcome `answered`. **Skip** replies outcome `skipped` and stops the remaining questions. Escape replies outcome `cancelled` so the agent unblocks. When `allowMultiple` is true, the picker detail notes that, and the picker still sends one option id.

`cursor/create_plan` applies the plan immediately and replies outcome `accepted` so Cursor keeps streaming. Volt writes a system message in Output from the plan name, overview, and plan markdown, with a blank line between the parts that are present. Todos land in the Plan pane and replace the current plan. Phase todos are included and prefixed with the phase name. An Accept/Reject picker can replace this auto-accept later.

`cursor/update_todos` updates the Plan pane live during a run. `merge: true` replaces entries with the same todo id (`cursorTodoId`) and adds ids that are not already in the plan. `merge: false` replaces the whole plan. A missing `merge` value replaces the whole plan. Status `pending` stays pending, `in_progress` becomes in progress, and `completed` and `cancelled` become completed. On the request form Volt replies with nested `accepted` plus the current todos so the agent does not hang.

`cursor/task` opens an ACP Subagent region in the parent buffer. The region id is `cursor:{agentId}` when an agent id is present, otherwise `cursor:{toolCallId}`. The header is the task description. The subtitle is the subagent type: a string, or the `custom` name when the type is `{custom: name}`. The prompt is a system message inside the region. When `durationMs` is present the region is idle and collapsed. When `durationMs` is absent the region stays running and expanded. The region is not cancel-capable. `Ctrl+x` still cancels the root session.

`cursor/generate_image` writes a system message `Generated image: {description} ({path})`. When the path is missing, the message is `Generated image: {description}`.

Cursor documents `cursor/update_todos`, `cursor/task`, and `cursor/generate_image` as notifications. Cursor often sends them as JSON-RPC requests. Volt handles direct `cursor/…` and `_cursor/…` methods, plus ACP `ext_method` / `ext_notification` wrappers (nested `params.method` + `params.params`) for `update_todos`. On the request form Volt replies immediately so the agent does not wait: `update_todos` returns nested `accepted` plus todos; `create_plan` returns `accepted`; `task` returns `completed`; `generate_image` returns `generated`. Unknown extension methods return JSON `null`.

## Notes

Client list comes from `[[acp.clients]]` in `config/global.toml` (mirrored by built-in `DEFAULT_ACP_CLIENTS` in `libs/editor/acp.odin`). Buffer kind is `acp`. Only root sessions appear in the ACP Dock. ACP Subagent session ids stay in the parent buffer. Many ACP Subagent session ids can map to one parent ACP buffer.

Volt uses a fork of ACP schema 0.11.4 that adds `subagent_update`, session messages, and `clientCapabilities.subagents`. The connection SDK stays on 0.10.

implements ACP in `clients/acp_client/acp_client.odin` and `libs/editor/acp.odin`, with commands in `user/acp.odin`.

### Agent catalog (`config/global.toml`)

`acp.pick-client` lists agents from `[[acp.clients]]` in `config/global.toml`. Each table needs `id` and `command` (or `program`); optional `label`, string `args`, `logo` (path under `assets/`), and `protocol_version` (`"auto"`, `1`, or `2`; omit = `auto`). The shipped `config/global.toml` mirrors the built-in defaults so you can edit and save without rebuilding. Omit every `[[acp.clients]]` table or leave the parsed list empty and Volt keeps the built-in catalog in `libs/editor/acp.odin`. Changes follow the same ~500 ms `global.toml` watch as other settings ([Configuration — Config file](/configuration#config-file)).

Shipped defaults:

| `id` | Label | Launch |
| --- | --- | --- |
| `grok` | Grok (ACP) | `grok agent stdio` |
| `claude` | Claude (ACP) | `npx -y @agentclientprotocol/claude-agent-acp` (official adapter; Claude Code has no native `claude acp`) |
| `codex` | Codex (ACP) | `codex-acp` |
| `copilot` | GitHub Copilot (ACP) | `copilot --acp --stdio --yolo` |
| `opencode` | OpenCode (ACP) | `opencode acp` |
| `pi` | Pi (ACP) | `npx -y pi-acp` |

### ACP wire protocol (v1 and v2)

Volt negotiates **ACP protocolVersion** per connection from each catalog row's `protocol_version` preference, not from agent id. **`auto`** (default) tries initialize with protocolVersion **2** and reconnects with **1** when v2 initialize fails. Pin **`1`** or **`2`** to force that version on connect.

On a negotiated v2 session, Volt uses v2 methods where they differ (for example `session/resume` with replay instead of v1 `session/load`, v2 `set_config_option` typing, `state_update` for Ready/Working after prompts, and `plan_update` for the Plan pane). v1 sessions keep the earlier wire shapes (`plan`, load/replay behavior, prompt results driving Ready/Working). Which version a given third-party agent actually speaks depends on that agent; check its docs or pin `protocol_version` if negotiation misbehaves.

> **Preview** — Dual v1/v2 support is new. Prefer `auto` unless you are debugging a specific agent; report mismatches on [GitHub Issues](https://github.com/samwdp/volt/issues).

### Transcript and input

The ACP buffer is a transcript followed by an input region. A header line separates them:

```
──── ready · type below, ctrl+enter sends ────
```

The state is `connecting`, `ready`, `working`, or `failed`.

- Type below the header. `I` in Normal (or `acp.focus-input`) enters Insert at the end of the buffer.
- `Ctrl+Enter` runs `acp.send`, which sends the typed text as a prompt and clears it. While the agent is working, a new prompt is refused; `acp.cancel` stops the running turn.
- Streaming updates only rewrite the transcript, so typed input and the cursor stay put.

The transcript shows:

| Item | Shown as |
| --- | --- |
| Your prompt / agent reply | `## You` / `## Agent` headings |
| Agent thoughts | `> ` lines |
| Tool calls | `• title [status]` |
| Plan entries | Plan pane: nerd-font checkbox icons (pending blank outline, completed marked, cancelled circle-slash); `in_progress` uses the same live ACP spinner as tool calls. Buffer transcript still shows `Plan:` with ASCII `[ ]` / `[~]` / `[x]` |
| Notices (permission outcomes and similar) | text in `[brackets]` |

### Permissions and files

- A permission request from the agent opens a picker titled **agent asks permission**. Option rows are choice names only (for example Allow, Yes proceed, No…); the tool title or bash command shows in the picker preview split, not concatenated into every row. Choose an option to answer; closing the picker without a choice denies the request.
- The agent can read files; for a file open in a buffer it sees the buffer text, including unsaved edits.
- The agent can write files; an open buffer for that file reloads with the new contents.

## Related pages

- [LSP Plugin](/plugins/lsp)
- [Builtin plugin catalog](/plugins/catalog)
- [Edit a plugin](/user-packages/edit-plugin)
- [Plugin concepts](/user-packages/concepts)
