---
title: Change the Terminal Shell
description: How to change Volt's default terminal program and arguments in config/global.toml.
---

# Change the Terminal Shell

**Help query:** "How do I change the terminal shell?" / "How do I use pwsh / nu in Volt?"

Edit `config/global.toml`:

```toml
[terminal]
program = "pwsh"
args = ["-NoLogo"]
```

Save the file — Volt hot-reloads settings (~500 ms). No User Library rebuild.

`terminal.open` / `terminal.popup` spawn ConPTY sessions with that program. See [Terminal](/plugins/terminal) and [Configuration](/configuration).

## Related pages

- [Configuration](/configuration)
- [Terminal Plugin](/plugins/terminal)
