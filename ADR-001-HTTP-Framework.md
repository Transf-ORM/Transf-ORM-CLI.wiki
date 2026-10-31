# ADR-001: HTTP framework and async runtime

**Status:** Accepted (#89)
**Date:** 2026-10-31

## Context

The `transf-orm` binary has a server mode (`--serveur`) that will expose the REST API used
by the web front-end: projects, ORM listing, transformation jobs, etc. The `crates/server`
crate needs an HTTP framework and an async runtime.

What the server needs:

- **Background jobs**: a transformation runs in a worker that calls the same `core`
  functions as the CLI, so spawning tasks and sharing state must be simple.
- **Database access**: the planned persistence layer (SeaORM / sqlx) is async and runs on
  tokio.
- **Standard middleware**: request logging, JSON error handling, CORS, timeouts (#91).
- **Testability**: routes must be testable in unit tests, without binding a real port.
- **Longevity**: the project lasts several years, so the framework must be actively
  maintained.

## Async runtime

**tokio**, without real alternatives: every framework compared below runs on it, the
database drivers require it, and `async-std` is discontinued.

## Options considered

| | **axum** | **actix-web** | poem | Rocket |
|---|---|---|---|---|
| Maintainer | tokio-rs team | actix community | mainly one maintainer | mainly one maintainer |
| Version | 0.8 (pre-1.0) | 4.x, stable since 2022 | 3.x | 0.5 (late 2023) |
| Runtime | plain tokio | actix-rt (tokio, one single-threaded runtime per worker) | tokio | tokio |
| Middleware | **tower** / tower-http ecosystem, shared with hyper and tonic | own middleware system | own, tower-compatible | own "fairings" |
| Routing | no macros, typed extractors | `#[get]` macros or builder | macros or builder | macros required |
| Performance | excellent | top of TechEmpower benchmarks | very good | good |
| OpenAPI | `utoipa` | `utoipa`, `apistos` | `poem-openapi` (spec generated from code) | `rocket_okapi` |
| Tests | `Router` + `tower::ServiceExt::oneshot`, no port | `actix_web::test` | `poem::test` | `rocket::local` |
| Community | the most active today | large and mature | small | slowing down |

### axum

- Handlers are plain tokio futures: `tokio::spawn`, channels and shared state (`Arc`)
  work with no adaptation, which fits the job workers.
- tower-http already provides tracing, CORS, timeouts, compression and request IDs, which
  covers most of #91.
- A `Router` is a tower `Service`, so it can be tested in-process.
- Downside: still pre-1.0, so minor versions can break the API (0.7 → 0.8 changed the
  path syntax from `/:id` to `/{id}`).

### actix-web

- Mature and API-stable since 4.0, with the best raw performance.
- Downside: each worker runs its own single-threaded runtime, so sharing state with
  background jobs needs more care, and its middleware is not compatible with tower.

### poem

- Its main strength is `poem-openapi`, which generates the OpenAPI spec from the code.
- Rejected: small community that depends on a few maintainers. The same OpenAPI
  generation is possible with axum through `utoipa`.

### Rocket

- Very ergonomic, but releases are rare and maintenance is slow. Rejected for a
  long-lived project.

## Decision

**axum + tokio.**

axum fits the server's needs best: native tokio for jobs and database access, the tower
ecosystem for middleware, and in-process tests. Its pre-1.0 status is an acceptable risk:
breaking changes between minor versions have stayed small and are documented.

## Consequences

- `crates/server` depends on `axum` 0.8 and `tokio` (`rt-multi-thread`, `net`, `signal`).
- `transf_orm_server::run` builds a multi-threaded tokio runtime itself. The CLI mode
  stays synchronous and does not start a runtime.
- `transf_orm_server::router()` returns the `Router`, which unit tests call with
  `tower::ServiceExt::oneshot`.
- Middleware comes from `tower-http` rather than custom code (#91).
- Upgrading axum to a new minor version must be done on purpose, with a review of its
  changelog.

## Implementation

`GET /health` → `200 {"status":"ok"}`, served by `transf-orm --serveur`. See
[`--serveur`](CLI-Flag-serveur).

```bash
transf-orm --serveur --port 8080
curl localhost:8080/health   # 200 {"status":"ok"}
```

---

← [Architecture](Architecture)
