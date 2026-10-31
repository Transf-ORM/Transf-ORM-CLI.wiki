# Interactive mode

**Status:** ✅ Implemented (#48) — skeleton: session commands and `convert`; `transform`,
`history` and `revert` come with #50, #126 and #125

Running `transf-orm` (or `transf-orm --cli`) without a command opens a full-screen
interactive session in the current directory, in the style of Claude Code. The session
stays open until `/exit`, Ctrl-D or Ctrl-C twice.

```
╭──────────────────────────────────────────────────────╮
│ ✻ Transf-ORM 0.3.4                                   │
│                                                      │
│   cwd  ~/my-project                                  │
│   ORM  Prisma · prisma/schema.prisma                 │
╰──────────────────────────────────────────────────────╯

> convert prisma/schema.prisma
{ ... }


╭──────────────────────────────────────────────────────╮
│ > /                                                  │
╰──────────────────────────────────────────────────────╯
  › /help    Show the list of commands
    /clear   Clear the conversation
    /exit    Quit the session (or Ctrl-D)
```

## Screen

- The session runs on the terminal's **alternate screen**, like `vim` or `lazygit`: what
  the terminal showed is hidden while it runs (scrolling up does not reach it), and comes
  back untouched on exit, with no trace of the session.
- At the top, the **conversation**: a welcome box with the version, the current directory
  and the detected ORM (`Prisma · prisma/schema.prisma`, plus `and N other schema files`,
  or `none detected · use --from to choose the source ORM`), then each command and its
  output. Errors are shown in red, `--verbose` steps in gray.
- At the bottom, the **input box**, then the command menu or a status line with the main
  keys and the detected ORM.
- The conversation follows the latest output. **PgUp / PgDn** or the **mouse wheel**
  scroll back through it; while scrolled up, the status line says how to come back down.
  Since the mouse is captured for the wheel, select text with **Shift + drag**.
- Detection uses `registry::detect_in_dir` (see [CLI](CLI#registry)): it searches the
  directory and its subdirectories, up to 4 levels deep, for the schema files of ORMs whose
  extension is unambiguous. Hidden directories, `node_modules`, `target`, `dist` and
  `build` are skipped.

## What can be typed

| Input | Effect |
|---|---|
| `/help` | Opens the **help box** (see below): the session commands, then the CLI commands (generated from their `clap` definitions, so a new command appears without extra code) |
| `/clear` | Clears the conversation; the welcome box stays |
| `/exit`, Ctrl-D on an empty line | Ends the session, exit status **0** |
| `<command> [args]` | Runs a CLI command, typed exactly as after `transf-orm` in a shell, e.g. `convert --from prisma "my schema.prisma"` |
| `convert` | Converts the schema detected at startup, when there is exactly one (see [`convert`](CLI#transf-orm-convert)) |
| `<command> --help` | Shows that command's options |

Session commands start with `/`; CLI commands don't, so the same line works in the prompt
and in a shell. A line is split like shell arguments (quotes, escapes), but there is no
shell: pipes and redirections (`|`, `>`) are not supported.

### Command menu

Typing `/` opens a menu of the session commands, filtered as you type (`/he` keeps
`/help`). Typing the first word of a CLI command does the same with the CLI commands
(`co` shows `convert`).

| Key | Effect in the menu |
|---|---|
| ↑ / ↓ | Move the selection |
| Enter | Session command: run it. CLI command: complete it (`convert `), since it needs arguments |
| Tab | Complete the selected entry |
| Esc | Close the menu until the next edit |

### Help box

`/help` opens an interactive box at the bottom of the screen, in place of the input box:

```
╭ Help ──────────────────────────────────────────────────────────╮
│ Session commands                                               │
│   /help     Show the commands and what they do                 │
│ › /clear    Clear the conversation                             │
│   /exit     Quit the session (or Ctrl-D)                       │
│ Commands (add --help for their options)                        │
│   convert   Convert an ORM schema to the pivot IR (canonical … │
╰────────────────────────────────────────────────────────────────╯
  ↑↓ navigate · Enter select · Esc close
```

| Key | Effect |
|---|---|
| ↑ / ↓, Home / End | Move the selection (section headers are skipped) |
| Enter | Session command: run it. CLI command: close the box and put it in the input box (`convert `) |
| Esc, Ctrl-C | Close the box; `⎿ Help closed` is noted under `> /help` |

### Keys

| Key | Effect |
|---|---|
| ← / →, Home / End, Ctrl-A / Ctrl-E | Move the cursor |
| Backspace / Delete, Ctrl-D on a non-empty line | Delete a character |
| Ctrl-W / Ctrl-U | Delete the previous word / everything before the cursor |
| ↑ / ↓ (menu closed) | Browse the commands typed earlier in the session; ↓ past the last one restores the line being typed. History is not saved to disk |
| PgUp / PgDn, mouse wheel | Scroll the conversation |
| Ctrl-C | Clears the line; on an empty line, shows `Press Ctrl-C again to exit`, and a second Ctrl-C exits |
| Paste | Inserts the text; line breaks become spaces |

## Errors

An error never ends the session: an unknown command, a wrong argument or a failing
command shows `error: <message>` in the conversation and the prompt comes back. Global
flags given at startup, such as [`--verbose`](CLI-Flag-verbose), apply to every command of
the session.

Limitations of the full-screen session:

- The internal logs of [`--debug`](CLI-Flag-debug) are written to stderr, outside the
  interface, so they are not visible during the session; use the one-shot mode
  (`transf-orm --debug debug convert …`) to read them.
- A command that would ask for a confirmation (ORM detection not certain) cannot ask it
  here: it fails with a hint to pass `--from`.

## Without a terminal

When stdin or stdout is not a terminal (pipe, script, tests), there is no interface: the
banner is printed as plain text (`Detected ORM: Prisma (schema.prisma)` or `No ORM
detected: use --from to choose the source ORM`) and lines are read one by one from stdin.
End of input ends the session like Ctrl-D:

```bash
printf '/help\nconvert schema.prisma\n' | transf-orm
```

## Adding a command or an interactive box

The interface is built from a small library, `crates/cli/src/ui/`, that knows nothing about
the Transf-ORM commands:

- **`Panel`** (`ui/panel.rs`) — the trait of an interactive box: `title`, `height` (rows
  wanted), `render`, `handle_key`, `hint` (keys reminder under the box) and `plain_text`
  (shown instead when there is no terminal). `handle_key` returns a **`PanelEvent`**:
  `Continue`, `Close`, `Run(line)` (run a line as if typed) or `Fill(text)` (put text in
  the input box). `ui::draw` frames any panel the same way: accent border with the title,
  hint row below.
- **`SelectList`** (`ui/select_list.rs`) — a ready-made panel: entries grouped in
  sections, keyboard navigation, and the `PanelEvent` each entry returns on Enter.
- **`theme`** (`ui/theme.rs`) — the shared colors (`ACCENT`, `ERROR`).

**A new session command** (`/name`) is one entry in `SESSION_COMMANDS`
(`crates/cli/src/repl/commands.rs`): its name, a one-line description, and the function
it runs, which returns a `Flow` (`Continue`, `Clear`, `Exit`, or `Open(panel)`). The `/`
menu and the help box pick it up automatically.

**A command that needs an interactive box** returns `Flow::Open(Box::new(panel))`, with a
`SelectList` for a list of choices or its own type implementing `Panel` for anything
else (file picker, diff viewer…). For instance, `/help`:

```rust
SessionCommand {
    name: "/help",
    about: "Show the commands and what they do",
    run: || Flow::Open(Box::new(help_panel())),
},

fn help_panel() -> SelectList {
    SelectList::new("Help")
        .section("Session commands")
        .item("/clear", "Clear the conversation", PanelEvent::Run("/clear".into()))
        // …
}
```

**A new CLI command** (`convert`, later `transform`…) is a variant of the `Command` enum
in `crates/cli/src/lib.rs`: it works in the one-shot mode, the prompt, the `/` menu and
the help box with no extra code.

## Implementation

- `crates/cli/src/lib.rs`
  - `Console` — where commands write (`out`, `err`) and ask (`confirm`). `StdConsole` uses
    stdout, stderr and stdin (one-shot mode and non-terminal sessions).
  - `execute(config, command, console) -> Result<(), String>` runs one command for both
    modes. Commands return their error instead of calling `process::exit`: the one-shot
    mode prints it and exits with status **1**, the interactive mode shows it and
    continues.
- `crates/cli/src/repl/mod.rs` — `run(config)` detects the ORM, then runs the full-screen
  interface when stdin and stdout are terminals, `run_lines` otherwise (which prints an
  opened panel's `plain_text`). Both pass each line to `handle_line(config, line, console)`:
  - session commands are looked up in `SESSION_COMMANDS` (`repl/commands.rs`) and return
    their `Flow`;
  - other lines are split with `shell-words`, then parsed by `clap` with the same `Command`
    enum as the one-shot mode (`Line` struct, `no_binary_name = true`), so no command is
    defined twice.
- `crates/cli/src/repl/tui.rs` — the full-screen interface, built with
  [ratatui](https://ratatui.rs).
  - `ratatui::try_init` enters raw mode and the alternate screen, with a panic hook that
    restores the terminal; `Screen` adds mouse capture and bracketed paste and restores
    everything on drop.
  - `App` holds the conversation, one block of lines per command. `submit` runs a line
    with a `Capture` console, which turns the command's output into styled lines.
  - `App::panel` is the box a command opened: while it is open, the bottom of the screen
    shows it instead of the input box, and `handle_panel_key` sends it the keys and
    applies the `PanelEvent` it returns.
  - `render_conversation` wraps the conversation into screen rows itself (`wrap`, which
    cuts long lines at the screen width and keeps their styles), so the height is known
    exactly with ratatui's stable API only. It then draws the rows in view, scrolled so the
    latest output sits at the bottom.
- `crates/cli/src/repl/editor.rs` — `Editor`, the line being typed (cursor, history
  position, menu selection, key bindings), independent of the terminal so it is unit
  tested.
- Tests:
  - `crates/cli/src/repl/editor.rs`: menu filtering, Enter / Tab, Esc, history,
    Ctrl-C / Ctrl-D, multi-byte editing, Ctrl-W.
  - `crates/cli/src/ui/select_list.rs`: navigation (sections skipped, wrapping,
    Home / End), Enter / Esc, scrolling to the selection, `plain_text`.
  - `crates/cli/src/repl/commands.rs`: the help box lists every command, Enter runs or
    fills.
  - `crates/cli/src/repl/tui.rs` (drawn on a `TestBackend`): `help_opens_a_box_in_place_of_the_input`,
    `escape_closes_the_box_with_a_note`, `enter_in_the_box_runs_or_fills_the_command`,
    `short_conversation_starts_at_the_top`, `long_conversation_shows_the_latest_output`,
    `scrolling_up_is_clamped_to_the_banner`, `long_lines_wrap_to_the_screen_width`,
    `wrap_keeps_styles_and_wide_characters_whole`, `errors_are_styled_and_split_into_lines`,
    `renders_at_any_size`.
  - `crates/cli/src/repl/mod.rs`: `session_commands_return_their_flow`,
    `other_lines_keep_the_session_open`, `lines_parse_like_shell_arguments`.
  - `crates/core/src/registry.rs`: `detect_in_dir_*`.
  - `crates/transf-orm/tests/dispatch.rs` (real binary, commands on stdin):
    `interactive_prints_detected_orm`, `interactive_without_schema_prints_no_orm`,
    `interactive_help_lists_commands`, `interactive_exit_stops_reading`,
    `interactive_errors_keep_the_session_open`, `command_error_exits_with_1`.

---

← [CLI](CLI#modes)
