---
title: Troubleshooting User Packages
description: Common User Library build and load failures — missing packages, DLL locks, ABI mismatch, and config confusion.
---

# Troubleshooting User Packages

**Help query:** "Why won't my plugin load?" / "user.dll failed to load" / "workspace.compile failed"

## Plugin file exists but nothing happens

- Is `build_<name>_package` called from `build_packages()` in `user/user.odin`?
- Was the `packages` array length bumped?
- Did you rebuild (`./build.ps1 build` or `workspace.compile`)?
- Is `auto_load` true?

## Build fails

- Check the Odin pin in `TOOLCHAIN.md` (`odin version` / `$env:ODIN`)
- Ensure collections resolve (`build.ps1` passes `-collection:clients|libs|user`)
- Read the compile popup / terminal output for the first error

## Windows: cannot overwrite user.dll

Use `workspace.compile` staging under `volt-user-hot/` beside the exe instead of overwriting a mapped `user.dll`. See [Hot reload](/user-packages/hot-reload).

## ABI version mismatch

The host hard-errors when `volt_user_abi_version` disagrees with the running editor. Rebuild the User Library against the matching `user/sdk`. The current `sdk.ABI_VERSION` is `4` (Native actions, `Host_Api`, `Plugin_Buffer` scope, completion sources); libraries built for ABI 3 must be rebuilt.

## Config / theme edits do nothing

- Expected a package metadata change but only edited TOML → rebuild
- Oil/terminal settings live in `config/global.toml` — check [Configuration](/configuration)
- Leftover `themes/global.toml` is ignored (settings come from `config/global.toml`)

## Related pages

- [Build](/user-packages/build)
- [Hot reload](/user-packages/hot-reload)
- [Create a plugin](/user-packages/create-plugin)
