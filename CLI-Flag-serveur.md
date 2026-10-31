# `--serveur`

**Status:** ✅ Implemented (#44, #89) — `--ip` / `--host` and middleware coming with #91

Runs the binary in **server mode** instead of the CLI.

## Usage

```bash
transf-orm --serveur
transf-orm --serveur --port 8080
```

## Behavior

- Starts an HTTP server (axum + tokio, see [ADR-0005](ADR-0005-HTTP-Framework)) on
  `127.0.0.1:<port>` and runs until Ctrl+C, which lets in-flight requests finish.
- Once the port is bound, prints `Listening on http://127.0.0.1:<port>` on stderr, with
  the real port when [`--port 0`](CLI-Flag-port) is used.
- Routes: `GET /health` → `200 {"status":"ok"}`.
- If the port cannot be bound (e.g. already in use), prints
  `error: could not start the server: <reason>` and exits with status **1**.
- Cannot be combined with a CLI command (`transf-orm --serveur convert ...`) nor with
  [`--cli`](CLI-Flag-cli): both print an error and exit with status **2**.
- Enables the server-only flag [`--port`](CLI-Flag-port).
- Reads the same global flags as the CLI, e.g. [`--verbose`](CLI-Flag-verbose) and
  [`--debug`](CLI-Flag-debug).

## Implementation

- Declared in the `Args` struct of `crates/transf-orm/src/main.rs`. `dispatch` checks for a
  command (`ErrorKind::ArgumentConflict`) and then calls
  `transf_orm_server::run(&config, server_args)`.
- `crates/server/src/lib.rs` — `run(config, args)` builds the tokio runtime, binds the
  listener and serves `router()`; `router()` holds the routes.
- Tests: `health_returns_200` in `crates/server/src/lib.rs` (in-process, no port);
  `serveur_flag_serves_health`, `serveur_port_in_use_exits_with_1`,
  `conflicting_modes_exit_with_2` in `crates/transf-orm/tests/dispatch.rs`.

---

← [CLI](CLI#global-flags)
