# `--cli`

**Status:** ✅ Implemented (#44, #48)

Runs the binary in **CLI mode**. This is the default mode, so the flag can be omitted.

## Usage

```bash
transf-orm                       # interactive CLI (same as transf-orm --cli)
transf-orm --cli                 # interactive CLI
transf-orm [--cli] <command> ... # run one command, e.g. transf-orm convert schema.prisma
```

## Behavior

- With a command, runs that command (see [`convert`](CLI#transf-orm-convert)).
- Without a command, opens the [interactive mode](CLI-Interactive-Mode): a full-screen
  interface in the current directory that shows the detected ORM, with a command menu on
  `/`; `/exit`, Ctrl-D or Ctrl-C twice quits.
- Conflicts with [`--serveur`](CLI-Flag-serveur): `--cli --serveur` prints an error and
  exits with status **2**.

## Implementation

- Declared in the `Args` struct of `crates/transf-orm/src/main.rs` with
  `conflicts_with = "serveur"`.
- `dispatch` calls `transf_orm_cli::run(&config, command)` whenever `--serveur` is absent.
- Tests: `no_argument_runs_interactive_cli`, `cli_flag_runs_interactive_cli`,
  `cli_mode_runs_commands`, `conflicting_modes_exit_with_2` in
  `crates/transf-orm/tests/dispatch.rs`.

---

← [CLI](CLI#global-flags)
