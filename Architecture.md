# Architecture

Transf-ORM-CLI converts ORM schemas into a universal intermediate representation (the
**Pivot IR**) and back out to other ORM formats, avoiding an N×M conversion matrix between
every pair of supported ORMs.

```mermaid
flowchart LR
    A[Source ORM schema<br/>e.g. schema.prisma] -->|Importer| B[("Pivot IR<br/>(Schema)")]
    B -->|Exporter| C[Target ORM schema<br/>e.g. Drizzle TS]
    B -->|Exporter| D[TypeScript types]
    B -->|Exporter| E[Zod validators]
```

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

```mermaid
flowchart TD
    subgraph bin["bin/transf-orm-cli"]
        main[src/main.rs<br/>clap CLI]
    end

    subgraph lib["lib.rs (crate root)"]
        registry[src/registry.rs]
        pivot[src/pivot/]
        importer[src/importer/]
        exporter[src/exporter/]
    end

    subgraph prisma_mod["src/importer/prisma/"]
        grammar[grammar.pest]
        ast[ast.rs]
        parser[parser.rs]
        resolver[resolver.rs]
        mappers[mappers.rs]
    end

    main --> registry
    registry --> importer
    registry --> exporter
    importer --> pivot
    exporter --> pivot
    importer --> prisma_mod
    parser --> grammar
    parser --> ast
    resolver --> ast
    resolver --> mappers
    resolver --> pivot
    mappers --> pivot
```

- **`src/lib.rs`** just re-exports the four top-level modules (`pivot`, `importer`,
  `exporter`, `registry`) so the binary crate (`main.rs`) and integration tests can use them.
- **`src/registry.rs`** is the single place that knows which ORMs the tool supports — see
  [CLI](CLI).
- **`src/importer/`** defines the `Importer` trait; its only implementation is
  `prisma/` — see [Importers](Importers).
- **`src/exporter/`** defines the `Exporter` trait (`export(&self, schema: &Schema) ->
  Result<String, ExportError>`) but has zero implementations yet.

## Request flow: `transf-orm convert schema.prisma`

```mermaid
sequenceDiagram
    participant User
    participant CLI as main.rs
    participant Registry as registry.rs
    participant Importer as PrismaImporter
    participant Pivot as pivot::Schema

    User->>CLI: transf-orm convert schema.prisma [--from prisma]
    CLI->>Registry: detect(path) or find_by_name(from)
    Registry-->>CLI: OrmDescriptor { make_importer, certain, ... }
    alt detection uncertain
        CLI->>User: "Detected: X — press Enter to confirm"
    end
    CLI->>Importer: make_importer().import(file_contents)
    Importer->>Pivot: build Schema from parsed models/enums/views
    Pivot-->>CLI: Schema
    CLI->>CLI: schema.to_canonical_json()
    CLI-->>User: pretty-printed, alphabetically-sorted JSON on stdout
```

## Pivot design principle

The pivot always represents the **semantic intent** of a schema, not one ORM's SQL
implementation of it. Two ORMs that model the same relationship differently at the SQL
level (e.g. inline `REFERENCES` vs. a separate `ALTER TABLE ... ADD CONSTRAINT`) still
produce the same `Relation` + `ForeignKey` pair in the pivot. Exporters are responsible for
emitting whatever SQL/DSL is idiomatic for their target ORM.

Adding a new importer or exporter must never require changing the pivot types themselves —
new ORM-specific data that has no IR equivalent goes into `OrmMetadata.unknown_features`
(see [Pivot IR](Pivot-IR#ormmetadata--the-escape-hatch)) instead.
