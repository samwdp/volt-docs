---
title: Calculator Plugin
description: What the calculator plugin does — expression evaluator with Input/Output buffers, evaluate chord, math completions, and the reference self-contained User Library plugin.
---

# Calculator Plugin

**Help query:** "What does the calculator plugin do?" / "How do I use the calculator?" / "How do I evaluate expressions in Volt?"

The **calculator** plugin (`user/calculator.odin`) provides an **expression evaluator**. You write assignments and math expressions in an Input buffer, evaluate them, and read results in an Output buffer and in a panel under the Input — without leaving the editor.

It is also the reference **self-contained plugin**: the evaluator, commands, keybindings, and completion items all compile into the User Library (`user.dll`). The host editor (`libs/`) has no calculator code; the plugin drives the editor only through the Plugin SDK `Host_Api`.

| | |
| --- | --- |
| Package name | `calculator` |
| Module | `user/calculator.odin` |
| Evaluator | `user/calculator/` (subpackage + unit test) |
| Input buffer | `*calculator*` (Scratch Buffer owned by the package) |
| Output buffer | `*calculator output*` (Scratch Buffer owned by the package) |

## What it does

1. Opens the `*calculator*` Input buffer (and creates `*calculator output*` once)
2. Parses lines as comments (`# …`), assignments (`name = expr`), or expressions
3. Evaluates with a recursive-descent math engine (functions + constants)
4. Writes results to the Output buffer and to the **Output** panel drawn under the Input
5. Supplies calculator-only **autocomplete** and **hover** for built-in functions/constants

## Open the calculator

| Action | How |
| --- | --- |
| Command | `calculator.open` (command palette) |
| Typical leader path | via picker / command palette (`F3`) |

```text
calculator.open
```

## Evaluate and switch panes

| Command | Description | Default chord |
| --- | --- | --- |
| `calculator.evaluate` | Evaluate Input → write results to Output | `Ctrl+c Ctrl+c` |
| `calculator.switch-pane` | Focus Input ↔ Output | `Ctrl+Tab` |

Both bindings use the **`Plugin_Buffer`** keymap scope: they apply only while one of the calculator's own buffers is focused. There they beat Workspace bindings (so `Ctrl+c Ctrl+c` evaluates instead of running `image.toggle-mode`); everywhere else the chords fall through to the usual bindings (`Ctrl+Tab` cycles ACP sections in an ACP buffer).

## Example session

Initial Input content looks like:

```text
# Write expressions below. Press ctrl+c ctrl+c to evaluate, or ctrl+tab to switch panes.

a = 1
b = 2
sqrt(a + b)
```

Press `Ctrl+c Ctrl+c`. The Output buffer and the panel under the Input show the evaluated results. Change values, evaluate again.

## Language surface

Supported ideas (see `user/calculator/calculator.odin` for the evaluator):

- Arithmetic operators and parentheses
- Assignments reused by later lines
- Functions such as `sqrt`, `cbrt`, `abs`, `floor`, `ceil`, `round`, trig, `ln` / `log` / `log2` / `log10`, `exp`, `pow`, `min`, `max`
- Constants such as `pi`, `e`, `tau`, `inf`, `nan`
- `#` line comments

Autocomplete and hover come from the package's `Completion_Source` for `*calculator*`. In that buffer the items replace language-server completions, so they do not compete with LSP elsewhere.

## How it is built

`user/calculator.odin` shows every Plugin SDK seam a self-contained plugin needs:

| Seam | Calculator use |
| --- | --- |
| `.Native` actions | `calculator.open`, `calculator.evaluate`, `calculator.switch-pane` run User Library procs `proc "c" (api: ^sdk.Host_Api)` |
| `Host_Api` | `buffer_text` reads the Input; `set_buffer_text` creates/rewrites the owned buffers; `set_buffer_panel` fills the Output panel; `focus_buffer` switches panes; `log` reports misuse |
| `Plugin_Buffer` scope | `Ctrl+c Ctrl+c` / `Ctrl+Tab` only inside calculator buffers |
| `Completion_Source` | Math functions/constants for `*calculator*` via `sdk.completion_source(...)` |

See [Plugin concepts](/user-packages/concepts#native-actions-and-the-host-api) for the SDK details.

## Commands reference

| Command | Description |
| --- | --- |
| `calculator.open` | Open the calculator buffer in the active pane |
| `calculator.evaluate` | Evaluate the calculator input and write results to the output section |
| `calculator.switch-pane` | Switch focus between the calculator input and output panes |

## Related pages

- [Builtin plugin catalog](/plugins/catalog)
- [Create a plugin](/user-packages/create-plugin) — calculator is the reference self-contained plugin
- [Autocomplete providers](/user-packages/autocomplete)
