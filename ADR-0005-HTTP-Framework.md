# ADR-0005 — axum + tokio for the server mode

**Status:** Accepted
**Date:** 2026-10-31 (#89)

## Context

The server mode (`--serveur`) needs an HTTP framework and an async runtime. It will run
background transformation jobs that call `core`, and access a database through async
drivers that run on tokio.

## Options considered

- **(a)** axum
- **(b)** actix-web
- **(c)** poem
- **(d)** Rocket

The runtime is tokio in every case: all four frameworks run on it, and async-std is
discontinued.

| | **axum** | **actix-web** | poem | Rocket |
|---|---|---|---|---|
| Maintainer | tokio-rs team | actix community | mainly one maintainer | mainly one maintainer |
| Version | 0.8 (pre-1.0) | 4.x, stable since 2022 | 3.x | 0.5 (late 2023) |
| Runtime | plain tokio | actix-rt (tokio, one single-threaded runtime per worker) | tokio | tokio |
| Middleware | **tower** / tower-http ecosystem | own middleware system | own, tower-compatible | own "fairings" |
| Routing | no macros, typed extractors | `#[get]` macros or builder | macros or builder | macros required |
| Performance | excellent | top of TechEmpower benchmarks | very good | good |
| OpenAPI | `utoipa` | `utoipa`, `apistos` | `poem-openapi` (spec generated from code) | `rocket_okapi` |
| Tests | `Router` + `tower::ServiceExt::oneshot`, no port | `actix_web::test` | `poem::test` | `rocket::local` |
| Community | the most active today | large and mature | small | slowing down |

## Option chosen

**(a)** axum + tokio.

## Reason

- Handlers are plain tokio futures, so spawning jobs and sharing state need no adaptation.
- Middleware comes from the tower-http ecosystem (tracing, CORS, timeouts).
- The `Router` can be tested in-process without binding a port.

The other options were rejected:

- **actix-web** is more API-stable, but each of its workers runs a single-threaded runtime,
  and its middleware is not tower-compatible.
- **poem** depends on a few maintainers. Its main strength, OpenAPI generation from code,
  is also available with axum through `utoipa`.
- **Rocket**'s maintenance is too slow for a long-lived project.

## Consequences accepted

- axum is pre-1.0, so a minor version bump can break the API (0.7 → 0.8 changed the path
  syntax from `/:id` to `/{id}`). Each upgrade must be deliberate, with a review of the
  changelog.
- The CLI stays synchronous: only `transf_orm_server::run` builds a tokio runtime.
- axum and tokio are compiled into the CLI binary (see
  [ADR-0004](ADR-0004-Workspace-Single-Binary)).

## Revisit trigger

If axum stalls before 1.0 or a breaking change becomes costly, reconsider actix-web.

## Implementation

`GET /health` → `200 {"status":"ok"}`, served by `transf-orm --serveur`. See
[`--serveur`](CLI-Flag-serveur).

```bash
transf-orm --serveur --port 8080
curl localhost:8080/health   # {"status":"ok"}
```

---

← [Architecture Decision Records](Architecture-Decision-Records)
