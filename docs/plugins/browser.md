---
title: Browser Plugin
description: Embedded browser buffers with tabs, bookmarks, dock navigation, and popup browsing inside Volt; WebView2 Browser Buffers.
---

# Browser Plugin

**Help query:** "What does the browser plugin do?" / "How do I use browser bookmarks?" / "How do I open the browser dock?" / "How do I type into a web page in Volt?"

The **browser** plugin opens an embedded browser buffer (`*browser*`) for in-editor browsing. It supports split and popup opens, multiple tabs, named bookmarks stored in the Volt data folder, and a browser dock for switching buffers and tabs.

| | |
| --- | --- |
| Package name | `browser` |
| Module | `user/browser.odin` |

## What it does

- Open an embedded browser buffer in a split, or in a popup
- Add tabs and switch among them via a tab picker
- Save and open named bookmarks
- Toggle a browser dock and move/close dock entries
- Open a URL from the current buffer, or browse the active file
- Focus the URL input and submit navigation (Enter / Ctrl+Enter); DevTools via F12 / Ctrl+Shift+I

## Commands

| Command | Description |
| --- | --- |
| `browser.open` | Always opens a new browser buffer in a split pane alongside the active buffer. |
| `browser.add-tab` | Creates a new tab in the browser buffer currently in view. |
| `browser.bookmarks` | Opens a picker of saved bookmarks. Uses add-tab when a browser is in view, otherwise open. |
| `browser.bookmark-add` | Saves the current browser page URL as a named bookmark in the Volt data folder. |
| `browser.bookmark-rename` | Renames the selected bookmark in the bookmarks picker (`Ctrl+r`). |
| `browser.tabs` | Opens a picker of tabs in the active browser buffer. |
| `browser.dock` | Toggles the browser dock listing open browser buffers and tabs. |
| `browser.dock.previous` | Moves to the previous entry in the browser dock. |
| `browser.dock.next` | Moves to the next entry in the browser dock. |
| `browser.dock.close` | Closes the selected browser dock buffer or tab. |
| `browser.open-popup` | Opens the browser buffer in the popup window. |
| `browser.url` | Detects a URL in the current buffer and opens it in a split browser buffer. |
| `browser.open-buffer` | Opens the active file in a split browser buffer. |
| `browser.focus-input` | Focuses the browser input section and enters insert mode. |
| `browser.navigate` | Navigates the browser using the current URL prompt text. |

## Keybindings

| Chord | Command | Scope |
| --- | --- | --- |
| `I` | `browser.focus-input` | Workspace (Normal) on browser buffer |
| `Enter` / `Ctrl+Enter` | `browser.navigate` | Workspace (Insert) on browser buffer |
| `Ctrl+r` | `browser.bookmark-rename` | Bookmarks picker extra |
| `j` | `browser.dock.next` | BrowserDock |
| `k` | `browser.dock.previous` | BrowserDock |
| `Ctrl+d` | `browser.dock.close` | BrowserDock |

## Notes

Buffer kind comes from `buffer_kinds::BROWSER`. URL prompt placeholder defaults to `https://example.com`. The [Help Plugin](/plugins/help) opens docs search in a browser split.

shows a live web page in each **Browser Buffer** (`*browser: <url>*`, Buffer kind `Browser`). Code: `user/browser.odin` (commands), `libs/editor/browser.odin` (page state, bookmarks), `libs/app/browser.odin` and `libs/webview/` (the WebView2 host). Why WebView2 is driven over COM: ADR 0014 (`adr/0014-webview2-over-com.md` in the docs repository).

- **Layout.** The Buffer's first two rows show the URL and the page title; the page covers the rest of the Pane. Pages follow Pane layout and splits, hide while you are in another Workspace or while the picker or a Popup is open, and are destroyed when the Buffer closes.
- **Tabs.** Each Browser Buffer is one tab. Switch between them with the buffer picker and tile them with Panes. There is no separate browser tab strip, dock, or popup browser.
- **Keyboard.** Anything that enters Insert in a Browser Buffer (`i`, `a`, `o`), or `browser.focus`, gives the page the keyboard. `Esc` inside the page gives it back to the editor. Clicking a page focuses its Pane. `F12` opens DevTools.
- **New windows.** A link that asks for a new window opens in a new Browser Buffer.

### Commands

| Command | Description |
| --- | --- |
| `browser.open` | Bookmark picker that doubles as a URL prompt. Pick a bookmark, or type a host or URL: it opens as typed, a bare host gets `https://`, `localhost` / `127.0.0.1` get `http://`. Opens a new Browser Buffer. |
| `browser.navigate` | Same prompt; points the focused Browser Buffer at the choice instead of opening a new one. |
| `browser.back` / `browser.forward` | Go back / forward in the focused Browser Buffer's history. |
| `browser.reload` | Reload the focused Browser Buffer's page. |
| `browser.focus` | Give the focused page the keyboard (`Esc` returns). |
| `browser.bookmark-add` | Bookmark the focused page under its title (its URL when it has no title). |
| `browser.url` | Open the first `http(s)` URL on the cursor line in a Browser Buffer. |
| `browser.open-buffer` | Open the focused File Buffer as a `file:///` URL in a Browser Buffer. |

### Bookmarks

Bookmarks are saved in `browser-bookmarks.json` in the [state directory](/configuration) (`{"version":1,"bookmarks":[{"name","url"}]}`). Saved bookmarks list first, then three built-ins: **Volt docs**, **Volt docs search** and **Volt repository**.

### Requirements

- Windows with the WebView2 Evergreen runtime (preinstalled on Windows 11). A `WebView2Loader.dll` next to `volt.exe` is used when present; otherwise Volt loads the installed runtime directly.
- Browser profile data (cookies, cache) lives in `<state dir>\webview2`.
- Without a runtime, or with the environment variable `VOLT_WEBVIEW=0`, Browser Buffers stay text-only (URL, title and a note) and page commands report that no WebView is available.

## Related pages

- [Help Plugin](/plugins/help)
- [Builtin plugin catalog](/plugins/catalog)
- [Edit a plugin](/user-packages/edit-plugin)
- [Plugin concepts](/user-packages/concepts)
