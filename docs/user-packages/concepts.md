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
| `completion_sources` | Autocomplete / hover items for buffers the package names |

```odin
sdk.make_package(
	"my-plugin",
	"A short description.",
	true,
	commands[:],
	key_bindings[:],
	hook_declarations[:],
	hook_bindings[:],
	completion_sources = sources[:],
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
| `.Native` | Runs `handler`, User Library code that drives the editor through the `Host_Api` |

```odin
sdk.Action{kind = .Log_Message, target = "Hello from my-plugin!"}
sdk.Action{kind = .Open_Buffer, target = "*terminal*", detail = "terminal"}
sdk.Action{kind = .Emit_Hook, target = "lsp.server-start", detail = "rust-analyzer"}
sdk.Action{kind = .Editor_Action, target = "move_left"}
sdk.Action{kind = .Native, handler = my_plugin_run}
```

Richer behavior goes through hooks that the host (or other packages) already understand, or through a `.Native` handler.

## Native actions and the Host API

A `.Native` action runs a User Library proc with the signature `proc "c" (api: ^sdk.Host_Api)`. The `Host_Api` table is the editor surface a self-contained plugin can use. Buffers are looked up by name in the active Workspace:

| Field | What it does |
| --- | --- |
| `log` | Writes a diagnostic message |
| `focused_buffer` | Name of the focused Buffer (empty when none) |
| `buffer_text` | Reads the contents of a Buffer by name; false when there is none |
| `set_buffer_text` | Replaces an **owned** Buffer's text, creating it as a Scratch Buffer (unfocused) when absent; false for a Buffer the package does not own |
| `focus_buffer` | Shows a Buffer in the active Pane (leaving Insert/Visual for Normal) |
| `set_buffer_panel` | Sets a titled panel drawn under an owned Buffer while it is focused; empty text hides it |

Text crosses the boundary as `sdk.Text` (pointer + length, not NUL-terminated). Convert with `sdk.text_of(string)` and `sdk.text_string(Text)`. Text the host returns is only valid until the handler returns; text you pass in is copied.

Handlers run on a C calling convention, so set up an Odin context and free temporaries:

```odin
@(private)
my_plugin_run :: proc "c" (api: ^sdk.Host_Api) {
	context = runtime.default_context()
	defer free_all(context.temp_allocator)
	name := sdk.text_string(api.focused_buffer(api.ctx))
	api.set_buffer_text(api.ctx, sdk.text_of("*my-plugin*"), sdk.text_of(name))
	api.focus_buffer(api.ctx, sdk.text_of("*my-plugin*"))
}
```

The [calculator](/plugins/calculator) is the reference self-contained plugin built on these seams.

## Completion sources

A `sdk.Completion_Source` gives autocomplete items for one named Buffer. While that Buffer is focused its items replace language-server completions (snippets still merge), and hover shows the item whose `insert_text` is under the cursor.

```odin
@(private)
my_items := [?]sdk.Completion_Item {
	// label, insert_text, detail, documentation, kind
	{"sqrt(x)", "sqrt", "Square root", "Returns the square root of x.", "Function"},
}

sources[0] = sdk.completion_source("*my-plugin*", "My plugin", ICON, my_items[:])
```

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
kb("calculator.evaluate", .Plugin_Buffer, .Any, kc('c', MOD_CTRL), kc('c', MOD_CTRL))
```

Scopes include `Global`, `Workspace`, `Popup`, `Oil`, `Snippet`, `Plugin_Buffer`, and others defined on `sdk.Keymap_Scope`. Vim modes are `Any`, `Normal`, `Insert`, `Visual`.

`Plugin_Buffer` bindings are active only while a Buffer owned by the declaring package (created through `set_buffer_text`) is focused. There they beat Workspace bindings; elsewhere the chord falls through.

## ABI version

These types are the C ABI between the host and the User Library. `sdk.ABI_VERSION` is **4** (bumped from 3 for `.Native`, `Host_Api`, `Plugin_Buffer`, and completion sources); the host refuses a User Library built against another version, so rebuild older libraries.

## Related pages

- [Create a plugin](/user-packages/create-plugin)
- [Edit a plugin](/user-packages/edit-plugin)
- [Plugin catalog](/plugins/catalog)
