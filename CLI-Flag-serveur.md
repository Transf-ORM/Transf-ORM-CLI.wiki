# `--serveur`

**Status:** ✅ Implemented (#44, #89, #91)

Runs the binary in **server mode** instead of the CLI.

## Usage

```bash
transf-orm --serveur
transf-orm --serveur --port 8080
transf-orm --serveur --ip 0.0.0.0 --port 8080 --host api.example.com
```

## Behavior

- Starts an HTTP server (axum + tokio, see [ADR-0005](ADR-0005-HTTP-Framework)) on
  `<ip>:<port>` and runs until Ctrl+C, which lets in-flight requests finish.
- Once the address is bound, prints `Listening on http://<ip>:<port>` on stderr, with the
  real port when [`--port 0`](CLI-Flag-port) is used. With [`--host`](CLI-Flag-host), also
  prints `Public URL: http://<host>:<port>`.
- If the address cannot be bound (e.g. port already in use), prints
  `error: could not start the server: <reason>` and exits with status **1**.
- Cannot be combined with a CLI command (`transf-orm --serveur convert ...`) nor with
  [`--cli`](CLI-Flag-cli): both print an error and exit with status **2**.
- Enables the server-only flags [`--ip`](CLI-Flag-ip), [`--port`](CLI-Flag-port) and
  [`--host`](CLI-Flag-host).
- Reads the same global flags as the CLI, e.g. [`--verbose`](CLI-Flag-verbose) and
  [`--debug`](CLI-Flag-debug).

## Routes

| Route | Response |
|---|---|
| `GET /health` | `200 {"status":"ok"}` |
| Unknown path | `404 {"error":"not_found","message":"No route for <METHOD> <path>"}` |
| Known path, wrong method | `405 {"error":"method_not_allowed","message":"<METHOD> is not allowed on <path>"}` |
| Handler panic | `500 {"error":"internal","message":"Internal server error"}` |

Every error uses the same JSON body: `error` is a stable snake_case code clients can match
on, `message` is a human-readable explanation.

## Logging

Each request is logged through `tracing` once its response is sent: method, URI, status
and latency. It is visible with [`--debug info`](CLI-Flag-debug) or higher:

```
 INFO request{method=GET uri=/health version=HTTP/1.1}: tower_http::trace::on_response: finished processing request latency=0 ms status=200
```

A handler panic is also logged at `error` level.

## Implementation

- Declared in the `Args` struct of `crates/transf-orm/src/main.rs`. `dispatch` checks for a
  command (`ErrorKind::ArgumentConflict`) and then calls
  `transf_orm_server::run(&config, server_args.into())`.
- `crates/server/src/lib.rs`:
  - `ServerArgs` (clap flags) converts into `ServerConfig { ip, port, host }`.
  - `run(config, server)` builds the tokio runtime, binds the listener, prints the
    startup lines and calls `serve`.
  - `serve(listener, shutdown)` serves `router()` on an already bound listener until
    `shutdown` resolves; tests use it to start the server on an ephemeral port.
  - `router()` registers the routes, then `with_middleware` adds the JSON fallbacks,
    `CatchPanicLayer` and `TraceLayer` (tower-http).
- `crates/server/src/error.rs` — `ApiError`, which implements `IntoResponse` as
  `{ error, message }`.
- Tests:
  - `crates/server/src/lib.rs` (in-process, no port): `health_returns_200`,
    `unknown_route_returns_404_json`, `wrong_method_returns_405_json`,
    `panic_returns_500_json`, `args_convert_to_config`.
  - `crates/server/tests/bootstrap.rs` (real listener on an ephemeral port):
    `bootstrap_serves_health`, `bootstrap_unknown_route_returns_404_json`. Run them with
    `cargo test -p transf-orm-server bootstrap`.
  - `crates/transf-orm/tests/dispatch.rs` (real binary): `serveur_flag_serves_health`,
    `serveur_host_prints_public_url`, `serveur_port_in_use_exits_with_1`,
    `conflicting_modes_exit_with_2`.

---

← [CLI](CLI#global-flags)
