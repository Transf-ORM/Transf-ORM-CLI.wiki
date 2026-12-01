# ADR-0004 — Workspace of libraries behind a single binary

**Status:** Accepted — supersedes [ADR-0003](ADR-0003-Single-Package); revisit trigger
re-evaluated on 2026-12-01, decision kept (#226)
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

### Re-evaluation of 2026-12-01 (#226)

The trigger was reached once the server got its HTTP stack (axum + tokio, #204 / #205) and
its persistence layer (SeaORM, #223). Measured on the same machine (Linux x86_64,
i7-13650HX, rustc 1.99.1), release build from an empty `target/`:

| Build | Binary | Stripped | gzip -9 | Clean build | Crates (normal deps) | `--version` |
|---|---:|---:|---:|---:|---:|---:|
| At this decision (2026-10-19) | 1.8 MB | | | | | |
| `dev` `dde3e33` (axum + tokio) | 3.76 MB | 2.64 MB | 1.28 MB | 21 s | 106 | 1.36 ± 0.11 ms |
| #223 `c6b7e0f` (+ SeaORM) | 4.53 MB | 3.06 MB | 1.53 MB | 68 s | 283 | 1.50 ± 0.16 ms |

(MB = 10⁶ bytes; startup measured with hyperfine, 50 runs.)

**Decision: keep a single build, no `server` feature.**

- **Size**: 4.5 MB (1.5 MB compressed) remains small for a CLI downloaded once through
  npm. The server code is never run in CLI mode: startup stays at 1.5 ms.
- **Build time**: the clean build triples (21 s → 68 s), but it only hits a fresh clone or
  a CI job without cache; incremental builds while working on `core` or `cli` do not
  recompile the server's dependencies.
- **Cost of a feature**: `#[cfg(feature = "server")]` in the dispatch, a clear error for
  `--serveur` when the feature is off, a CI job per variant, and a choice of which build
  npm ships. For a gain the users would not notice, that is more to maintain and more ways
  to break one variant unnoticed.
- **Cheap mitigation kept in reserve**: `strip = true` in `[profile.release]` would bring
  the binary to 3.06 MB (−33 %) without changing its structure. Not applied for now.

### Next revisit trigger

Reconsider a `server` Cargo feature (default on, so the npm package does not change) if
one of these happens:

- the release binary exceeds **10 MB**, or 5 MB compressed;
- the clean release build exceeds **3 minutes** on the CI runners;
- `--version` startup exceeds **10 ms**;
- users report the download size or ask for a CLI-only build.

See [Architecture](Architecture) and [CLI](CLI) for the implementation.

---

← [Architecture Decision Records](Architecture-Decision-Records)
