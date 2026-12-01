# ADR-0006 — SeaORM + PostgreSQL for the server's persistence

**Status:** Accepted
**Date:** 2026-10-31 (#90)

## Context

The server mode stores its own data: users, teams, projects, schema files and their
versions, transformation jobs, Git integrations (#92 lists about twenty tables, heavily
related to each other). Most routes are CRUD over these relations; the job queue (#104)
needs PostgreSQL-specific features (`FOR UPDATE SKIP LOCKED`, `LISTEN/NOTIFY`).

The database is PostgreSQL. The access layer must be async and run on tokio
([ADR-0005](ADR-0005-HTTP-Framework)).

These are the server's own tables: this choice is unrelated to the ORMs that Transf-ORM
converts (Prisma, Drizzle…).

## Options considered

- **(a)** SeaORM — async ORM built on sqlx and sea-query
- **(b)** sqlx — async SQL toolkit, queries checked at compile time, not an ORM
- **(c)** Diesel — ORM / query builder with a typed DSL

| | **SeaORM** 2.0 | **sqlx** 0.9 | **Diesel** 2.3 |
|---|---|---|---|
| Async | native tokio | native tokio | synchronous; `diesel-async` is a separate crate |
| CRUD ergonomics | `ActiveModel`, insert/update without SQL | every query written in SQL | good, but a verbose DSL with hard-to-read errors |
| Relations | declared on entities, `find_with_related`, loaders against N+1 | none: joins and grouping by hand | `belongs_to` + `grouped_by`, no automatic many-to-many |
| Query checking | at runtime | at compile time, against a live database | at compile time, through the types of `schema.rs` |
| Database needed to build | no | yes, or a committed `.sqlx/` cache (`SQLX_OFFLINE`) | no |
| Migrations | Rust (sea-query) or raw SQL, up/down, embedded in the binary | SQL files, up/down, `sqlx::migrate!` | `up.sql` / `down.sql`, `embed_migrations!` |
| PostgreSQL-specific SQL | raw SQL or the underlying sqlx pool | native | possible, synchronous |
| Compile time | heaviest | medium | heavy on a large schema |
| Learning curve | medium | low for SQL users | steep |

Also looked at: `toasty` (tokio team), still experimental; `sea-query` + `sqlx` without an
ORM, which SeaORM already packages.

## Option chosen

**(a)** SeaORM 2, on PostgreSQL.

## Reason

- The data model is mostly relations and CRUD, which is where SeaORM saves the most code:
  entities declare their relations, and related rows load without hand-written joins.
- Native async on tokio, like the HTTP layer.
- It runs on sqlx, so raw SQL or the sqlx pool remain available for the job queue and
  other PostgreSQL-specific needs.
- No database is needed at build time, unlike sqlx's checked queries: the release build
  and the npm package stay unchanged.

sqlx was the closest alternative. It was not chosen because, without relations, its
twenty related tables would mean a lot of hand-written joins and mapping. Diesel was
rejected because it is synchronous.

## Consequences accepted

- Queries are not checked at compile time: a wrong column is only caught at runtime. Each
  entity therefore gets an insert + read test against a real database (#92).
- SeaORM 2 requires **Rust 1.94**: the workspace now declares `rust-version = "1.94"`.
- Soft-deleted rows stay in the tables: queries on users must filter on
  `deleted_at IS NULL`.
- SeaORM 2.0 is a recent major version: some examples and answers online still target
  1.x.
- SeaORM is the heaviest option to compile. Measured on 2026-12-01 against `dev` (which
  already has axum + tokio), release build from an empty `target/`: the binary goes from
  3.76 MB to 4.53 MB (+21 %), the clean build from 21 s to 68 s, and the normal
  dependencies from 106 to 283 crates. (The first figures, 2.1 MB → 3.0 MB, were taken
  before the HTTP server was merged.) With these figures, the revisit trigger of
  [ADR-0004](ADR-0004-Workspace-Single-Binary) was re-evaluated and the single build kept
  (#226).
- Database tests need PostgreSQL: `docker-compose.yml` provides it for development, and
  the CI `tests` job runs it as a service.

## Revisit trigger

If a query that SeaORM cannot express comes up often, write it in raw SQL through sqlx
rather than changing ORM. Reconsider the choice only if that becomes the norm.

## Implementation

- `crates/server/src/db/` — `connect(url)`, `migrate(db)`, `Migrator`.
  - `entity/` — one SeaORM entity per table, in the "dense" format of SeaORM 2
    (`#[sea_orm::model]`). For now only `users`, shaped after the account routes
    (`/auth/*`, `/me`, invitations by email, `{userId}` in URLs):

    | Column | Type | Notes |
    |---|---|---|
    | `id` | `uuid` | UUIDv7 generated on insert: hard to guess in URLs, ordered by creation |
    | `email` | `varchar` | stored lowercase and trimmed; unique among active accounts, whatever its case |
    | `password_hash` | `varchar` | never the password itself; the algorithm is chosen with authentication (#93) |
    | `name` | `varchar` | profile shown and edited by `/me` |
    | `email_verified_at` | `timestamptz`, nullable | `NULL` until the email is confirmed |
    | `created_at`, `updated_at` | `timestamptz` | set on save, default `CURRENT_TIMESTAMP` |
    | `deleted_at` | `timestamptz`, nullable | soft delete: `NULL` for an active account |

    Email uniqueness is a partial unique index, `users_email_active_key ON users
    (lower(email)) WHERE deleted_at IS NULL`: a deleted account frees its email. The
    entity's `before_save` hook generates the id, sets the timestamps and normalizes the
    email.
  - `migration/` — one `mYYYYMMDD_NNNNNN_<name>.rs` module per migration, each with `up`
    and `down`, listed in `Migrator::migrations()`. Applied migrations are recorded in the
    `seaql_migrations` table.
- `docker-compose.yml` — PostgreSQL 18 on `localhost:5442` (not 5432, to avoid clashing
  with another local PostgreSQL; `TRANSF_ORM_DB_PORT` overrides it).
- `crates/server/tests/db_smoke.rs` — `db_smoke_migrate_insert_read`: applies the
  migrations on an empty schema, inserts and reads a user (UUIDv7 id, lowercase email,
  timestamps), checks that the email is unique whatever its case and freed by a soft
  delete, then rolls every migration back and applies them again.

```bash
docker compose up -d
cargo test -p transf-orm-server db_smoke
```

---

← [Architecture Decision Records](Architecture-Decision-Records)
