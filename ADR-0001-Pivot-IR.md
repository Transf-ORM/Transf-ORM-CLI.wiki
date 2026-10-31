# ADR-0001 — Pivot as a custom typed Rust IR

**Status:** Accepted
**Date:** 2026-05-10 (commit `276ba8f`, `src/pivot/`, now `crates/core/src/pivot/`)

## Context

An internal representation is needed to hold a schema's full semantics between an importer
and an exporter, stable enough to version as the project adds ORMs.

## Options considered

- **(a)** Reuse an existing schema description language (e.g. DBML) directly as the
  internal representation.
- **(b)** Design a custom typed Rust IR specific to the project's needs.

## Option chosen

**(b)** — see [Pivot IR](Pivot-IR) for the full design: two-layer DB/ORM model,
`OrmMetadata` escape hatch, `pivot_version` for migrations.

## Reason

A custom IR models ORM-level concepts that a generic schema description language does not
have built in: relations distinct from DB-level foreign keys, behaviors like
soft-delete/timestamps, and an explicit escape hatch for attributes with no equivalent
elsewhere. All of them are needed for lossless round-trips between ORMs.

## Consequences accepted

The IR's evolution and versioning are owned internally, with no external spec to lean on.
Every new ORM importer/exporter must map onto this IR. In exchange, round-trip fidelity and
explicit loss detection are built into the design from the start.

## Note

DBML is a separate, still-open project objective: one of the schema formats Transf-ORM aims
to import from and export to. It was not a candidate considered for the pivot itself.

---

← [Architecture Decision Records](Architecture-Decision-Records)
