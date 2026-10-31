# ADR-0003 — Single Cargo package for the MVP, workspace split deferred

**Status:** Superseded by [ADR-0004](ADR-0004-Workspace-Single-Binary)
**Date:** 2026-03-13 (project init)

## Context

The planned architecture is a multi-crate workspace (`core` / `cli` / `server` /
`transf-orm` bin) to support both CLI and server modes without duplicating business logic
(#42).

## Options considered

- **(a)** Start as a workspace from day one.
- **(b)** Start as one package, and split once there is a second consumer of the core logic
  (the server).

## Option chosen

**(b)**

## Reason

It avoids workspace boilerplate before there is a second crate that needs the split; the
MVP only needs the CLI.

## Consequences accepted

The split (#42) is a blocking prerequisite for every server-mode feature in the backlog.

## Revisit trigger

When work on the server mode starts, this decision must be revisited and the split
executed. This happened in [ADR-0004](ADR-0004-Workspace-Single-Binary).

---

← [Architecture Decision Records](Architecture-Decision-Records)
