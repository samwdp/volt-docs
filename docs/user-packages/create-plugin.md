---
title: Create a New User Plugin
description: Step-by-step guide to create a new Volt user plugin — Odin module, sdk.Package, register in user.odin, build and test.
---

# Create a New User Plugin

**Help query:** "How do I create a new user plugin?" / "How do I add a plugin?" / "How do I write an sdk.Package?"

There is **no scaffold CLI** today. Creating a plugin is a short manual checklist: add an Odin module, export a `build_*_package` helper, register it in `user/user.odin`, then [build the user package](/user-packages/build).

If you already have an empty module file, skip ahead to [After scaffold — what next?](/user-packages/after-scaffold).

## Walkthrough: a `hello` plugin

This plugin logs a greeting and binds `Ctrl+Alt+h` (same shape as the built-in `user-core` package in `user/user.odin`).

### Step 1 — Create the module file

Create `user/hello.odin` (same `package user` as the other Builtin Plugins):

```odin
package user

import "sdk"

@(private)
hello_actions := [?]sdk.Action{{kind = .Log_Message, target = "Hello from Volt!"}}

@(private)
hello_commands: [1]sdk.Command

@(private)
hello_key_bindings := [?]sdk.Key_Binding {
	kb("hello.greet", .Global, .Any, kc('h', MOD_CTRL | MOD_ALT)),
}

@(private)
build_hello_package :: proc "contextless" () -> sdk.Package {
	hello_commands[0] = sdk.command("hello.greet", "Log a friendly greeting", hello_actions[:])
	return sdk.make_package(
		"hello",
		"A simple greeting plugin",
		true,
		hello_commands[:],
		hello_key_bindings[:],
	)
}
```

`sdk.make_package` is the whole metadata surface the host needs for a minimal plugin. Key helpers `kb` / `kc` live in `user/keys.odin`.

### Step 2 — Register the package

In `user/user.odin`, grow the `packages` array and call your builder from `build_packages`:

```odin
packages: [32]sdk.Package   // was 31 — bump the length

// inside build_packages:
packages[31] = build_hello_package()
```

If either step is missing, the plugin will not load — this is the most common "I created a file but nothing happened" failure.

### Step 3 — Build and test

```powershell
./build.ps1 build
./build.ps1 run-hidden
./build.ps1 run
```

Then in the editor:

1. Open the command palette (`F3` or `:`)
2. Run `hello.greet`
3. Or press `Ctrl+Alt+h`

## Patterns beyond hello

### Editor actions

Many builtins map commands to host editor actions via `fill_commands` (see `user/buffer.odin`):

```odin
fill_commands(buffer_specs[:], buffer_commands[:], buffer_actions[:])
```

Each `Command_Spec` becomes one `sdk.Action` with `kind = .Editor_Action`.

### Emit a hook

Use `sdk.Action` with `kind = .Emit_Hook`. Host subscribers implement the behavior.

### Self-contained plugin (Native actions)

When a plugin needs its own logic — not just host editor actions or hooks — keep all of it in the User Library. Copy the structure of `user/calculator.odin`, the reference self-contained plugin:

- **Commands** are `.Native` actions: `{kind = .Native, handler = my_proc}` where `my_proc :: proc "c" (api: ^sdk.Host_Api)` sets `context = runtime.default_context()` and `defer free_all(context.temp_allocator)`.
- **Buffers** are owned Scratch Buffers created by `api.set_buffer_text` (calculator: `*calculator*` and `*calculator output*`). `api.set_buffer_panel` draws a titled panel under an owned buffer.
- **Keys** that should only work in those buffers use the `.Plugin_Buffer` scope, e.g. `kb("calculator.evaluate", .Plugin_Buffer, .Any, kc('c', MOD_CTRL), kc('c', MOD_CTRL))`.
- **Completions** come from a `sdk.Completion_Source` passed as `sdk.make_package(..., completion_sources = sources[:])`.
- **Larger logic** lives in a subpackage under `user/` (calculator: `user/calculator/` with its unit test).

See [Plugin concepts](/user-packages/concepts#native-actions-and-the-host-api) for the `Host_Api` table.

### Language registrations

Language support belongs under `user/lang/`. Prefer `sdk.make_language` + `standard_capture_mappings()` as in [Add a language](/languages/add-language).

### Runtime config

Tunable settings without a rebuild live in `config/global.toml`. See [Configuration](/configuration).

## Checklist

- [ ] `user/<name>.odin` exports `build_<name>_package`
- [ ] Package listed in `build_packages()` in `user/user.odin` (array length bumped)
- [ ] `./build.ps1 build` succeeds
- [ ] Command appears in palette
- [ ] Chord works (if you added one)

## Related help topics

- [After scaffold — what next?](/user-packages/after-scaffold)
- [Plugin concepts](/user-packages/concepts)
- [Build the user package](/user-packages/build)
- [Edit an existing plugin](/user-packages/edit-plugin)
