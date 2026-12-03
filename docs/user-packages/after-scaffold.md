---
title: After Scaffold — What Next?
description: Checklist after adding a new user plugin module — register it, build, and verify it loads.
---

# After Scaffold — What Next?

**Help query:** "I scaffolded a plugin — what next?" / "Why doesn't my new plugin load?"

Volt does not ship a generator today, but the situation is the same whether you copied a builtin, duplicated `pane.odin`, or an external tool dropped a stub module: **a file on disk is not enough**. The host only sees packages listed from `user/user.odin`.

## 1. Export a package builder

```odin
@(private)
build_hello_package :: proc "contextless" () -> sdk.Package { /* ... */ }
```

## 2. Register it

In `user/user.odin`:

- Bump the `packages` array length
- Call `packages[N] = build_hello_package()` inside `build_packages`

## 3. Build and verify

```powershell
./build.ps1 build
./build.ps1 run-hidden
./build.ps1 run
```

From a release User Source Tree: open `build/user`, then `workspace.compile` (or run `./build.ps1` there).

## 4. Confirm in the editor

- Command palette shows your command
- Chord works (if any)
- Keybindings picker (`F7`) lists the binding

## Common misses

1. Change Odin → rebuild User Library (or `workspace.compile`)
2. Forgot to bump the `packages` array length
3. `auto_load = false` and you never activated the package
4. Expected a metadata change but only edited `config/global.toml`

## Related pages

- [Create a plugin](/user-packages/create-plugin)
- [Troubleshooting](/user-packages/troubleshooting)
- [Build](/user-packages/build)
