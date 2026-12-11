---
title: Browser Plugin
description: Embedded WebView2 Browser Buffers with an inline URL input, right-side Browser Dock, bookmarks, and Windows WebView2 extensions.
---

# Browser Plugin

**Help query:** "What does the browser plugin do?" / "How do I use browser bookmarks?" / "How do I open the browser dock?" / "How do I install browser extensions in Volt?"

The **browser** plugin shows a live web page in each **Browser Buffer** (`*browser: <url>*`, Buffer kind `Browser`). Code: `user/browser.odin` (commands and keybindings), `libs/editor/browser.odin` (page state, inline URL input, dock, bookmarks), `libs/app/browser.odin` and `libs/webview/` (the WebView2 host). Why WebView2 is driven over COM: ADR 0014 (`docs/adr/0014-webview2-over-com.md`).

| | |
| --- | --- |
| Package name | `browser` |
| Module | `user/browser.odin` |

## What it does

- Open live WebView2 pages in **Browser Buffers** (`*browser: <url>*`) that follow Pane layout and splits, hide in other Workspaces or under the picker/Popups, and close cleanly with the Buffer.
- Edit and navigate URLs directly in the **inline URL input** box at the top of each Browser Buffer.
- Browse open Browser Buffers and saved/built-in bookmarks from the right-side **Browser Dock**.
- Open a URL from the current buffer (`browser.url`) or open the focused File Buffer as a `file:///` URL (`browser.open-buffer`).
- Automatically load unpacked **WebView2 browser extensions** on Windows from `<state dir>\webview2\extensions\`.

## Commands

| Command | Description |
| --- | --- |
| `browser.open` | Bookmark picker that doubles as a URL prompt. Pick a bookmark, or type a host or URL (bare hosts get `https://`, `localhost` / `127.0.0.1` get `http://`). Opens a new Browser Buffer. |
| `browser.navigate` | Same prompt; points the focused Browser Buffer at the choice instead of opening a new one. |
| `browser.back` | Go back in the focused Browser Buffer's history. |
| `browser.forward` | Go forward in the focused Browser Buffer's history. |
| `browser.reload` | Reload the focused Browser Buffer's page. |
| `browser.focus` | Give the focused Browser Buffer's page the keyboard (`Esc` returns to the editor). |
| `browser.focus-input` | Focus the inline URL input section at the top of the focused Browser Buffer. |
| `browser.bookmark-add` | Bookmark the focused Browser Buffer's page under its title (its URL when it has no title). |
| `browser.url` | Open the first `http(s)` URL on the cursor line in a Browser Buffer. |
| `browser.open-buffer` | Open the focused File Buffer as a `file:///` URL in a Browser Buffer. |
| `browser.dock` | Show or hide the Browser Dock. |
| `browser.dock.focus` | Focus the Browser Dock. |
| `browser.dock.leave` | Return focus from the Browser Dock. |
| `browser.dock.next` | Move to the next entry in the Browser Dock. |
| `browser.dock.previous` | Move to the previous entry in the Browser Dock. |
| `browser.dock.open` | Open or focus the selected Browser Dock entry. |
| `browser.dock.close` | Close the selected Browser Dock buffer. |

## Keybindings

| Chord | Command | Scope |
| --- | --- | --- |
| `Space o b` | `browser.open` | Workspace |
| `Space o n` | `browser.navigate` | Workspace |
| `Space o u` | `browser.url` | Workspace |
| `Space f w` | `browser.open-buffer` | Workspace |
| `j` | `browser.dock.next` | `Browser_Dock` |
| `k` | `browser.dock.previous` | `Browser_Dock` |
| `Enter` | `browser.dock.open` | `Browser_Dock` |
| `Ctrl+d` | `browser.dock.close` | `Browser_Dock` |
| `Esc` / `Ctrl+h` | `browser.dock.leave` | `Browser_Dock` |

## Inline URL input

Each Browser Buffer displays a bordered URL input box at the top of the Pane above the page.

- Focus it with `i` or `I` in Normal mode on a Browser Buffer, via `browser.focus-input`, or by clicking the header.
- `Enter` or `Ctrl+Enter` navigates to the entered URL.
- `Esc` cancels editing.
- `Backspace` deletes the previous character; `Ctrl+u` or `Ctrl+w` clears the input.

To hand the keyboard to the web page itself, use `browser.focus` (`Esc` inside the page returns focus to the editor). Clicking the web page focuses its Pane; `F12` opens DevTools. Links that request a new window open in a new Browser Buffer.

## Browser Dock

The **Browser Dock** is a right-side dock toggled with `browser.dock` and focused with `browser.dock.focus`. It lists:

- Open Browser Buffers in the active Workspace (`assets/browser/tab.svg` for the focused Browser Buffer, `assets/browser/buffer.svg` for others).
- Saved and built-in bookmarks (`assets/browser/bookmark.svg`).

Use `j` / `k` to move, `Enter` to focus an open buffer or open a bookmark, `Ctrl+d` to close a listed Browser Buffer, and `Esc` or `Ctrl+h` to leave the dock.

## Bookmarks

Bookmarks are saved in `browser-bookmarks.json` in the [state directory](/configuration) (`{"version":1,"bookmarks":[{"name","url"}]}`). Saved bookmarks list first, followed by three built-ins: **Volt docs**, **Volt docs search**, and **Volt repository**.

## WebView2 Browser Extensions (Windows)

On Windows, Volt enables WebView2 browser extensions (`ICoreWebView2EnvironmentOptions6` with `AreBrowserExtensionsEnabled = TRUE`) and automatically installs unpacked extensions into the WebView2 profile (`ICoreWebView2Profile7::AddBrowserExtension`) sequentially on startup.

Place unpacked extensions in:

```text
<state dir>\webview2\extensions\
```

Both layouts are supported:

- `<ext>\manifest.json`
- `<ext-id>\<version>\manifest.json` (Chrome/Edge extension folder layout)

## Requirements

- Windows with the WebView2 Evergreen runtime (preinstalled on Windows 11). A `WebView2Loader.dll` next to `volt.exe` is used when present; otherwise Volt loads the installed runtime directly.
- Browser profile data (cookies, cache, extensions) lives in `<state dir>\webview2`.
- Without a runtime, or with the environment variable `VOLT_WEBVIEW=0`, Browser Buffers stay text-only (URL, title, and a note) and page commands report that no WebView is available.
- The [Help Plugin](/plugins/help) opens docs search in a Browser Buffer.

## Related pages

- [Help Plugin](/plugins/help)
- [Builtin plugin catalog](/plugins/catalog)
- [Edit a plugin](/user-packages/edit-plugin)
- [Plugin concepts](/user-packages/concepts)
