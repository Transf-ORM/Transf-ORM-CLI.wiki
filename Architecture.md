# Architecture

Transf-ORM-CLI converts ORM schemas into a universal intermediate representation (the
**Pivot IR**) and back out to other ORM formats, avoiding an N×M conversion matrix between
every pair of supported ORMs.

![Flowchart: a source ORM schema goes through an Importer into the Pivot IR (Schema), then through an Exporter to a target ORM schema, TypeScript types, or Zod validators](diagrams/Architecture-1-light.svg#gh-light-mode-only)
![Flowchart: a source ORM schema goes through an Importer into the Pivot IR (Schema), then through an Exporter to a target ORM schema, TypeScript types, or Zod validators](diagrams/Architecture-1-dark.svg#gh-dark-mode-only)

Instead of writing a Prisma→Drizzle converter, a Drizzle→TypeORM converter, etc.
(N×M implementations), every ORM gets exactly one importer and one exporter (N+M
implementations), all routed through the same `Schema` type. See
[Pivot IR](Pivot-IR) for the full design of that type.

## The six layers

The project is designed around six layers.

| # | Layer | Status | Detail | Location |
|---|---|---|---|---|
| 1 | **Pivot** — the universal IR | Done | All types, serde, canonical JSON, tests | `src/pivot/` |
| 2 | **Importers** — ORM schema → Pivot | Partial | Prisma only | `src/importer/` |
| 3 | **Exporters** — Pivot → ORM schema / SQL / TS / Zod | Not started | Trait defined, no implementations | `src/exporter/` |
| 4 | **Codemods** — rewrite ORM call sites in user code | Not started | — | — |
| 5 | **Versioning** — diff/merge/history/rollback for pivot schemas | Not started | — | — |
| 6 | **CLI** — `convert`, `generate`, `diff`, `merge`, `validate`, `init`, `watch`, `history` | Partial | `convert` only | `src/main.rs` |

The codemod layer (4) is expected to be the most technically complex: it requires parsing
TypeScript/JavaScript source, detecting ORM-specific call patterns
(`prisma.user.findMany(...)`), and rewriting them to the target ORM's API.

## Module graph

![Module dependency graph: main.rs depends on registry.rs, which depends on the importer and exporter modules; the importer module depends on the Prisma submodule (grammar, ast, parser, resolver, mappers), which all feed into pivot](diagrams/Architecture-2-light.svg#gh-light-mode-only)
![Module dependency graph: main.rs depends on registry.rs, which depends on the importer and exporter modules; the importer module depends on the Prisma submodule (grammar, ast, parser, resolver, mappers), which all feed into pivot](diagrams/Architecture-2-dark.svg#gh-dark-mode-only)

- **`src/lib.rs`** just re-exports the four top-level modules (`pivot`, `importer`,
  `exporter`, `registry`) so the binary crate (`main.rs`) and integration tests can use them.
- **`src/registry.rs`** is the single place that knows which ORMs the tool supports — see
  [CLI](CLI).
- **`src/importer/`** defines the `Importer` trait; its only implementation is
  `prisma/` — see [Importers](Importers).
- **`src/exporter/`** defines the `Exporter` trait (`export(&self, schema: &Schema) ->
  Result<String, ExportError>`) but has zero implementations yet.

## Request flow: `transf-orm convert schema.prisma`

![Sequence diagram: transf-orm convert calls registry.detect or find_by_name, confirms detection with the user if uncertain, calls the importer to build a Schema, then prints its canonical JSON](diagrams/Architecture-3-light.svg#gh-light-mode-only)
![Sequence diagram: transf-orm convert calls registry.detect or find_by_name, confirms detection with the user if uncertain, calls the importer to build a Schema, then prints its canonical JSON](diagrams/Architecture-3-dark.svg#gh-dark-mode-only)

## Pivot design principle

The pivot always represents the **semantic intent** of a schema, not one ORM's SQL
implementation of it. Two ORMs that model the same relationship differently at the SQL
level (e.g. inline `REFERENCES` vs. a separate `ALTER TABLE ... ADD CONSTRAINT`) still
produce the same `Relation` + `ForeignKey` pair in the pivot. Exporters are responsible for
emitting whatever SQL/DSL is idiomatic for their target ORM.

Adding a new importer or exporter must never require changing the pivot types themselves —
new ORM-specific data that has no IR equivalent goes into `OrmMetadata.unknown_features`
(see [Pivot IR](Pivot-IR#ormmetadata--the-escape-hatch)) instead.
