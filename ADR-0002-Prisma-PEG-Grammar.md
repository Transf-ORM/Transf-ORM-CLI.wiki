# ADR-0002 — PEG grammar (pest) for the Prisma importer

**Status:** Accepted
**Date:** 2026-06-18 (commit `c767448`, `src/importer/prisma/`, now
`crates/core/src/importer/prisma/`)

## Context

The Prisma Schema Language must be parsed into the pivot IR.

## Options considered

- **(a)** Hand-written recursive-descent parser.
- **(b)** PEG grammar via the `pest` crate (`grammar.pest` + `pest_derive`).

## Option chosen

**(b)**

## Reason

`pest` is an established, well-maintained crate. Reusing it meant less work than writing
and maintaining a recursive-descent parser by hand, without giving up anything the importer
needed.

## Consequences accepted

A build-time proc-macro dependency (`pest_derive`) and a DSL (the `.pest` file) that
contributors need to learn. In exchange, supporting a new PSL construct is a grammar change
plus a mapper function rather than new parsing code.

## Scope of this decision

Limited to the Prisma importer. The `Importer` trait only requires an `import()` method, so
each ORM's importer is free to choose its own parser: this decision does not commit the
Drizzle importer to `pest`. The parser for Drizzle, whose schema is TypeScript source rather
than a small DSL, is an open choice explored separately.

See [Prisma Importer](Prisma-Importer) for the implementation.

---

← [Architecture Decision Records](Architecture-Decision-Records)
