# ADR-0004 — Workspace of libraries behind a single binary

**Status:** Accepted — supersedes [ADR-0003](ADR-0003-Single-Package)
**Date:** 2026-10-06 (commit `82e2fc6`, #189), completed 2026-10-19 (commit `e055b2e`,
#198)

## Context

[ADR-0003](ADR-0003-Single-Package)'s revisit trigger was reached: the server mode joined
the backlog as a second consumer of the core logic. The CLI and the server must run the
same business logic (import, transform, export) without duplicating it.

## Options considered

- **(a)** A workspace with two separate binaries: `transf-orm` for the CLI and a server
  binary.
- **(b)** A workspace of libraries (`core`, `cli`, `server`) behind a single thin binary,
  `crates/transf-orm`, which picks the mode at runtime (`--cli` by default, `--serveur`).

## Option chosen

**(b)**

## Reason

One binary to build, version and ship (one npm package, one release-please version).
`core` holds all the business logic, with no presentation I/O and no HTTP; `cli` and
`server` are thin layers calling the same `core` functions. The global flags (`--debug`,
`--verbose`, `--perf`, `--tts`, `--daltonien`) are parsed once into a shared `GlobalConfig`,
so both modes read the same settings.

## Consequences accepted

- The server's dependencies (axum, tokio, and SeaORM to come) are compiled into the binary
  that npm users install, even if they only use the CLI: bigger binary and longer build.
- Mode flags use `--` (`--cli`, `--serveur`) rather than a single dash, which clap does not
  support for long names.

## Revisit trigger

If the server dependencies noticeably grow the CLI binary (1.8 MB at the time of the
decision) or its build time, put `server` behind a Cargo feature (`--features server`)
rather than splitting into two binaries.

See [Architecture](Architecture) and [CLI](CLI) for the implementation.

---

← [Architecture Decision Records](Architecture-Decision-Records)
