# Chrome draws through one UI library

Every UI element — panels, lists, tabs, toasts, carets, scrollbars, row bands — is a widget in `libs/ui`. `libs/app` decides *what* to show and turns editor state into small views (`ui.List_Row`, `ui.Toast`, …); `libs/ui` decides *how* it looks and measures. `libs/ui` imports only `libs/shell`: no `App`, editor, model or theme token names. `app` resolves theme tokens into a `ui.Style` (metrics plus a `ui.Palette` per chrome family) once per frame in `refresh_ui`, so one widget looks the same in every caller.

Shared rules live in one place instead of being re-derived per caller. Example: a row band is exactly `line_h` tall, because rows paint top-down and any overlap clips the neighbouring row's descenders (the old `y - 1` / `+ 2` current-line, picker and Visual-selection fills all did).

Text-run painting with syntax spans, the terminal grid, gutters and markdown images stay in `app`: they render editor content, not chrome, and build on `ui` primitives. Code outside `libs/ui` should not call `shell` fill or text procs for chrome; remaining raw calls (statusline, docks, ACP view, popup chrome, gutter) are migration debt tracked in `PARITY_AUDIT.md`.
