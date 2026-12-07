---
title: Vim Plugin
description: Modal editing — motions, operators, visual mode, command-line, and the Space leader map that reaches other plugins.
---

# Vim Plugin

**Help query:** "What does the vim plugin do?" / "How do I use vim in Volt?" / "Vim text objects in Volt?" / "How do I record a macro?" / "Does `p` paste the system clipboard?" / "Which `:` commands does Volt support?"

The **vim** plugin is Volt's modal editing package: Normal/Insert/Visual motions and operators, command-line, macros/marks/search, and a large **Space** leader map that reaches workspace, git, oil, terminal, ACP, and other plugins.

| | |
| --- | --- |
| Package name | `vim` |
| Module | `user/vim.odin` |

## What it does

- Provide vim-style modal editing (motions, operators, visual mode)
- Open the vim command-line and related edit commands
- Expose the default Space leader map to other packages
- Bind window navigation and common workflow chords

## Commands

| Command | Description |
| --- | --- |
| `vim.command-line` | Opens the vim command-line. |
| `vim.enter-normal-mode` | Enters Normal mode. |
| `vim.*` | Large set of motion/operator/edit commands registered in package() — see user/vim.odin. |

## Keybindings

| Chord | Command | Scope |
| --- | --- | --- |
| `Escape` | `vim.enter-normal-mode` | Global |
| `Space (leader)` | `many plugin commands` | Workspace Normal |
| `Ctrl+h/j/k/l` | `workspace.window-*` | Workspace / Popup |
| `: / Alt+x` | `command-line / command picker` | Workspace |
| `Space g s` | `git.status-open` | Leader example |
| `Space o t` | `terminal.open` | Leader example |

## Notes

Change the leader by editing `LEADER_KEY` in `user/vim.odin` (default `Space`), then rebuild volt-user. Exact motion tables are large — open `user/vim.odin` or the keybindings picker (F7) for the live list.
implements Vim in `libs/editor/vim*.odin`, `registers.odin`, and `ex.odin`, with bindings in `user/vim.odin`.

### Text objects

After an operator (`d`, `c`, `y`, `=`), `i` and `a` start an inner / around text object: `diw`, `daw`, `ci(`, `ci"`, `da"`, `yi(`, `dap`, `yip`, `cit`, and so on. In Visual mode `iw`, `ap`, `it`, … select the object.

| Object | Selects |
| --- | --- |
| `w` / `W` | word / WORD (`a` adds trailing blanks, else leading blanks) |
| `p` | paragraph (`a` adds the blank lines after it); linewise |
| `s` | sentence (`a` adds the blanks after it, including a line break, but never a blank line between paragraphs) |
| `t` | XML / HTML tag element (`i` the contents, `a` the tags too); may span lines |
| `(` `)` `b` | parentheses |
| `{` `}` `B` | braces |
| `[` `]` | brackets |
| `<` `>` | angle brackets |
| `"` `'` `` ` `` | quoted string on the current line |

Brackets nest and may span lines; `i` excludes the delimiters, `a` includes them.

Word, sentence, paragraph and tag objects take a count (`d3iw`, `d2aw`, `2daw`, `v2iw`, `d2ap`, `d2it`). For `iw` the spaces between words count as units, so `d3iw` on `one two three` removes `one two`. For `aw` each unit is a word plus the space after it. `d2it` picks the second enclosing element. Tags skip unmatched opening tags such as `<br>` or `List<T>`, and a cursor on an opening or closing tag counts as inside the element.

### Case operators and `g` motions

| Keys | Command | Effect |
| --- | --- | --- |
| `gu{motion}` | `vim.start-lowercase-operator` | Lowercase over a motion or text object (`guw`, `guiw`) |
| `gU{motion}` | `vim.start-uppercase-operator` | Uppercase (`gUap`) |
| `g~{motion}` | `vim.start-toggle-case-operator` | Toggle case (`g~w`) |
| `guu` / `gUU` / `g~~` | same | Apply to whole lines; a count covers that many lines |
| `ge` / `gE` | `vim.move-word-end-backward` / `vim.move-big-word-end-backward` | End of the previous word / WORD (Normal and Visual) |
| `gv` | `vim.visual-reselect` | Reselect the last Visual selection of the Buffer |

In Visual mode `gu`, `gU`, and `g~` change the selection at once.

### Line-start motions

- `0` goes to column 0; `^` goes to the first non-blank character (tabs and spaces both count as blank). On an all-blank line `^` lands on the last character.
- `^` is exclusive, as in Vim: from the end of ` foo bar`, `d^` and `c^` act back to `f` and keep the character under the cursor. In Visual mode `^` extends the selection to the first non-blank.

### Marks

- `m{a-z}` sets a mark at the cursor; `'{a-z}` jumps to the first non-blank of its line, `` `{a-z} `` to its exact line and column. Both work in Normal and Visual mode and after operators (`` d`a ``, `` V`a ``).
- A mark is stored as a line and column. Edits inside its line (`r`, `~`, `cw`) keep its column; adding or deleting whole lines above it (`O`, `dd`) moves it with its line, and splitting its line keeps it on that line. `u` puts marks back where they were before the undone change, and `:e!` keeps them by line and column.
- Each mark name belongs to one Buffer: `m` takes the name away from any other Buffer, in every Workspace. Jumping to a mark in another Buffer focuses that Buffer and switches Workspace if needed; with an operator pending or in Visual mode the jump is refused. After its Buffer closes, the mark is gone.

### Visual Block

`Ctrl+v` selects a rectangle, and every edit changes exactly the cells it highlights (a Tab or wide character under either corner is covered whole).

- `d` / `x` delete the rectangle; `y` yanks it as a block. `p` / `P` put a block after / at the cursor column, padding short lines and adding lines past the end of the Buffer; `p` over a block replaces it.
- `r`, `~`, `u` and `U` change only the rectangle.
- `c`, `I` and `A` type on the first row; `Escape` repeats the text on every row. `I` skips rows that end before the block, `c` skips rows that do not reach it, `A` pads short rows with spaces. Typing a newline cancels the repeat.
- Each operation, including the typing and its repeat, is one undo step.

Registers record a kind (characters, block or lines); `"A` appends keep the stronger kind.

### Format operator

`=` and `gq` format through the buffer's Language Server with a `textDocument/rangeFormatting` request for exactly the lines they cover: `==`, `{count}==`, `=ap`, `=<motion>` (always linewise, so `=w` formats the cursor line). Visual `=` and Visual `gq` format the selected lines and leave Visual mode. The edit is one undo step and the cursor goes to the first non-blank of the first line. With no server, or one still starting, the statusline shows `lsp: no language server session` / `lsp: language server is still starting`. See [LSP](/plugins/lsp).

### Delete and Page keys

- `Delete` in Insert and Replace mode (`buffer.delete-forward`) deletes the character under the cursor, joins the next line at a line end, and does nothing at the end of the Buffer. It edits every linked cursor in Multicursor Mode (one `u` undoes it), and in an ACP Buffer it edits only the typed prompt (Backspace too).
- `PageDown` / `PageUp` (`buffer.page-down` / `buffer.page-up`) move the cursor one page in Normal, Visual and Insert mode, like `Ctrl+f` / `Ctrl+b`; the view follows. The picker and Terminal Buffers keep their own paging.

### Half-page scroll

`Ctrl+d` / `Ctrl+u` move the cursor half a page and then centre its line in the Pane, the same view as `zz`, in Normal and Visual mode. With a count (`2 Ctrl+d`) the move runs that many times and the view ends centred. Terminal Buffers keep their own handling.

### Counts

- Digits before a command repeat it: `3j`, `5x` (one undo step), `3.`.
- With operators: `2dw` and `d2w` both delete two words; `2dd` deletes two lines. A count before the operator multiplies with one after it (`2d3w` deletes six words).
- `12G` / `12gg` jump to line 12.
- The statusline mode segment shows the count as you type it; `Escape` drops it.

### Search

`/` and `?` open a **Search /** (or **Search ?**) popup that lists every match as you type (`libs/editor/buffer_search.odin`):

- **One row per match**, shown as `line:column` and the line's text, so a second match on the same line has its own row. At most 2000 matches are listed.
- **Smartcase.** A query with no uppercase letter ignores case (`/foo` finds `Foo`, `FOO` and `foo`); a query with an uppercase letter, such as `/FOO`, matches case exactly.
- **Fuzzy fallback.** When nothing in the Buffer matches exactly, the query's characters are matched in order within one line, so `/hdlr` finds `handler`. Each line gives at most one fuzzy row (its tightest match).
- **Nearest match selected.** For `/` the first match after the cursor is selected (wrapping to the first match in the Buffer); for `?` the last match before the cursor (wrapping to the last).
- **`Enter`** jumps to the selected match and makes the query the pattern `n` / `N` repeat, in the popup's direction. **`Escape`** closes the popup and leaves the cursor where it was.
- **Inline prompt instead.** With an operator pending (`d/foo`, `c?bar`), in Visual mode, or while a macro is replaying, `/` and `?` use the inline prompt on the statusline so the motion or selection still applies.

`n` / `N` repeat the last search with the same matcher, wrapping around the Buffer, so they stop exactly on the rows the popup listed (fuzzy hits included). The inline prompt (`d/foo`) uses the same matcher too. `*` / `#` search for the word under the cursor ignoring case (on `Foo` they also find `FOO`), and so does the `n` after them (`libs/editor/search_match.odin`).

### Dot repeat and macros

- `.` repeats the last change (the whole command, including any Insert-mode text typed); `3.` repeats it three times. Undo and redo are never the repeated change.
- `q{a-z}` starts recording into a register (`q{A-Z}` records into the lowercase register); the statusline shows `recording @a`. `q` stops.
- `@{a-z}` plays a macro; `@@` replays the last one played.

### Registers and the system clipboard

- The unnamed register mirrors the system clipboard: every yank and delete also writes the clipboard.
- `p` / `P` paste the system clipboard when another program changed it since Volt last wrote it; otherwise the unnamed register.
- `"a`–`"z` select a named register for the next yank, delete, or put; `"A`–`"Z` append to it.
- `"+` / `"*` are the clipboard itself; `"_` is the black hole (the delete does not touch the unnamed register or clipboard).
- In Insert mode, `Ctrl+Shift+v` pastes the clipboard.
- In the `:` command line and the inline `/` prompt (`d/`, Visual `/`), `Ctrl+v` or `Ctrl+Shift+v` pastes the first non-empty line of the clipboard (or the unnamed register when the clipboard is empty). The prompt stays open, so `Enter` runs what you pasted, for example `:e <pasted path>`.

### Yank flash

A yank briefly tints exactly the text it copied with the `ui.yank-flash` theme token (else the selection colour). The tint fades out over 240 ms, and any edit drops it at once. Deletes do not flash.

### Command line (`:`)

`:` opens the command line; from Visual it pre-fills `'<,'>` for the selected lines. Ranges: `%`, `N`, `N,M`, `.`, `$`, and `+N` / `-N` offsets (`.+2`, `$-1`).

| Command | Effect |
| --- | --- |
| `:w` | Save the focused buffer (writing to another path is not supported) |
| `:wa` | Save the workspace's modified File Buffers |
| `:q` / `:bd` | Close the focused buffer (warns on unsaved changes); `:q!` / `:bd!` discard them |
| `:wq` / `:x` | Save, then close the buffer |
| `:qa` / `:qa!` | Quit Volt (warn on unsaved changes / discard them) |
| `:wqa` / `:xa` | Save all, then quit |
| `:e path` | Open a file; relative paths resolve against the project root (else the file's directory) |
| `:e!` | Reload the focused file from disk, dropping unsaved edits |
| `:[range]s/pat/rep/[gi]` | Regex substitute (current line by default); `&` inserts the match, `\1`–`\9` groups; any delimiter (`s#a#b#`); one undo step |
| `:set wrap` / `:set nowrap` | Toggle line wrap for the buffer |
| `:!cmd` | Run `cmd` through the platform shell in a Command Stream popup |
| `:N` | Jump to line N |

Vim-style aliases open pickers and Panes (`ex_alias` in `libs/editor/ex.odin`):

| Alias | Runs |
| --- | --- |
| `:b` / `:buffer` / `:buffers` / `:ls` | Buffer picker (`picker.buffers`) |
| `:files` / `:find` / `:fin` | File list (`workspace.list-files`) |
| `:projects` / `:project` | Workspace switcher (`workspace.switch`) |
| `:search` / `:grep` | Workspace search (`workspace.search`) |
| `:commands` | Command picker (`picker.commands`) |
| `:sp` / `:split` | `pane.split-horizontal` |
| `:vs` / `:vsplit` | `pane.split-vertical` |
| `:format` / `:fmt` | `lsp.format` |
| `:term` / `:terminal` | `terminal.popup` |

An argument pre-fills the picker query, so `:find main` and `:search TODO` open already filtered. `:b name` switches straight to the buffer when exactly one buffer matches.

**Completion.** `Tab` completes the command name under the cursor from the Ex names, aliases, and editor commands; pressing it again cycles through the matches, and `Shift+Tab` cycles backwards.

Anything else runs an editor command by exact name or unique prefix (`:git.status`, `:workspace.sav`); otherwise Volt logs `not an editor command: X`.

### Indentation

Each File Buffer has one indent unit (a tab or N spaces); see [Buffer](/plugins/buffer) for how it is chosen.

- **Enter** in Insert mode keeps the current line's indentation. After a line ending in `{`, `(`, or `[` (or `:` in Python) it adds one level. Between a bracket pair (`{|}`) the closer moves to its own line at the outer indentation, with the cursor on an indented line between.
- **`o` / `O`** open a line with the current line's indentation; `o` below a line ending in an opening bracket (or Python `:`) adds one level.
- **Closing brackets.** Typing `}`, `]` or `)` as the first non-blank character of a line (Insert or Replace) re-indents that line to the indentation of the line holding its matching opener, with the cursor just after the closer. A closer with text before it, with no matching opener, or whose opener is on the same line is left alone. One `u` undoes the typed text and the re-indent together, and `.` repeats it. Multicursor Mode skips the re-indent.
- **Tab** in Insert mode inserts one indent unit.
- **Visual `>` / `<`** indent / outdent every selected line by one unit.

Scratch and other non-file Buffers keep plain tabs and plain Enter.

### Comments

- **`gcc`** (Normal) toggles the line comment on the cursor line; a count covers that many lines (`3gcc`).
- **`gc`** (Visual) toggles it on every selected line.

If every non-empty line is already commented the token (and one following space) is removed; otherwise `<token> ` is inserted at each non-empty line's first non-blank. One undo step.

| Token | Languages |
| --- | --- |
| `#` | Python, TOML, YAML, Bash / sh, Make, Nu, R, Ruby, Perl, Dockerfile, CMake, Nix, Elixir, Julia, gitcommit, gitignore, PowerShell |
| `--` | Lua, SQL, Haskell, Ada, Elm |
| `;` | Lisp, Common Lisp, Clojure, Scheme, Racket, INI |
| none | Markdown, HTML, XML, JSON, diff, text: logs `comment: this language has no line comments` |
| `//` | every other language, and Buffers with no language (such as Scratch) |

### Key repeat

Holding `Backspace`, the arrow keys, or `Ctrl` chords (such as `Ctrl+d`) auto-repeats. `Escape` and the F-keys do not repeat.

### Other default keys

| Chord | Command | Mode |
| --- | --- | --- |
| `F2` | `pane.split-horizontal` | Any |
| `F7` | `picker.open-keybindings` (every key binding; see [Picker](/plugins/picker)) | Any |
| `Tab` | `pane.focus-next` (next table cell inside a Markdown table — [Markdown Pretty](/plugins/markdown-pretty#table-editing)) | Normal |
| `Ctrl+Q` | `editor.quit` (warns when Buffers are unsaved; press again to quit) | Any |
| `space b d` / `space d b` | `buffer.close` | Normal |
| `space t b` | `debug.toggle-breakpoint` | Normal |
| `space o t` / `space o T` | `terminal.open` (Pane) / `terminal.popup` | Any |
| `space w +` | `workspace.mark` | Any |

## Related pages

- [Builtin plugin catalog](/plugins/catalog)
- [Edit a plugin](/user-packages/edit-plugin)
- [Plugin concepts](/user-packages/concepts)
