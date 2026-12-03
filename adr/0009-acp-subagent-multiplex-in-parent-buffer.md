# ACP Subagents multiplex into the parent ACP buffer

ACP gives each ACP Subagent its own `SessionId` on the same connection (`subagent_update`). We considered one ACP Dock row / buffer per child (faithful to independent sessions) and rejected it for v1: dock noise and a second prompt surface we do not want. Volt instead maps every child `SessionId` to the **parent** ACP buffer, renders nested collapsible regions inside that buffer, and lists only root buffers in the ACP Dock.

Client advertises `subagents` so agents expose the association. v1 is render, region nav/fold, permission attribution, load/replay into the parent, and Ctrl+x cancel (current child when set and cancel-capable; otherwise parent). No `session/prompt` to an ACP Subagent.

## Considered Options

- **Buffer per child SessionId** — clearest protocol mapping; rejected for dock clutter and implying user-facing child sessions.
- **Flatten into parent stream with labels only** — less structural work; rejected because concurrent nested work needs foldable regions and a sticky “current” ACP Subagent for cancel/nav.
- **Multiplex into parent buffer (chosen)** — one dock entry, tree of regions, child ids remain first-class for protocol routing.
