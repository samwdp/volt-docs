---
title: Plugin Concepts
description: sdk.Package, commands, actions, hooks, and keybindings — the building blocks of Volt user plugins.
---

# Plugin Concepts

Every Volt extension is expressed as an `sdk.Package` (plus optional host-side behavior). Understanding these pieces answers most "how does a plugin work?" help queries.

## Packages

An `sdk.Package` is the top-level unit of extension:

| Field | Description |
| --- | --- |
| `name` | Unique id (`"calculator"`, `"lsp"`, `"hello"`) |
| `auto_load` | `true` registers at startup; `false` is on-demand |
| `description` | Human-readable summary |
| `commands` | Commands the package exports |
| `key_bindings` | Keyboard chords mapped to commands |
| `hook_declarations` | Custom hooks the package introduces |
| `hook_bindings` | Run a command when a hook fires |

```odin
sdk.make_package(
	"my-plugin",
	"A short description.",
	true,
	commands[:],
	key_bindings[:],
	hook_declarations[:],
	hook_bindings[:],
)
```

Packages are collected in `user/user.odin` inside `build_packages()` and exported through `volt_user_packages`.

## Commands

An `sdk.Command` has a name, description, and a list of **actions**:

```odin
sdk.command("my-plugin.greet", "Logs a greeting message.", actions[:])
```

Commands appear in the command palette (`F3` or `:`).

## Actions

`sdk.Action_Kind` values today:

| Kind | What it does |
| --- | --- |
| `.Log_Message` | Writes `target` as a diagnostic |
| `.Open_Buffer` | Creates or surfaces the Buffer named `target` (`detail` = buffer kind) |
| `.Emit_Hook` | Fires the hook named `target` with optional `detail` |
| `.Editor_Action` | Runs the host editor action named `target` (snake_case) |

```odin
sdk.Action{kind = .Log_Message, target = "Hello from my-plugin!"}
sdk.Action{kind = .Open_Buffer, target = "*calculator*", detail = "calculator"}
sdk.Action{kind = .Emit_Hook, target = "lsp.server-start", detail = "rust-analyzer"}
sdk.Action{kind = .Editor_Action, target = "move_left"}
```

Richer behavior goes through hooks that the host (or other packages) already understand.

## Hooks

Hooks are the event bus. Packages **declare** hooks and **bind** commands to them.

```odin
sdk.Hook_Declaration{name = "user.loaded", description = "The User Library finished loading"}

sdk.Hook_Binding{
	hook_name = "user.loaded",
	subscriber = "user.hello-on-load",
	command_name = "user.hello",
}
```

## Keybindings

Bindings are raw chords via `kb` / `kc` in `user/keys.odin`:

```odin
kb("picker.commands", .Workspace, .Any, kc('p', MOD_CTRL))
kb("calculator.evaluate", .Workspace, .Any, kc('c', MOD_CTRL), kc('c', MOD_CTRL))
```

Scopes include `Global`, `Workspace`, `Popup`, `Oil`, `Snippet`, and others defined on `sdk.Keymap_Scope`. Vim modes are `Any`, `Normal`, `Insert`, `Visual`.

## Related pages

- [Create a plugin](/user-packages/create-plugin)
- [Edit a plugin](/user-packages/edit-plugin)
- [Plugin catalog](/plugins/catalog)
