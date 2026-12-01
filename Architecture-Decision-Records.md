# Architecture Decision Records

Each ADR records one significant technical decision: its context, the options considered,
the option chosen and the consequences accepted. An ADR is never rewritten after the fact;
when a decision changes, a new ADR supersedes the old one.

| ADR | Decision | Date | Status |
|---|---|---|---|
| [ADR-0001](ADR-0001-Pivot-IR) | Pivot as a custom typed Rust IR | 2026-05-10 | Accepted |
| [ADR-0002](ADR-0002-Prisma-PEG-Grammar) | PEG grammar (pest) for the Prisma importer | 2026-06-18 | Accepted |
| [ADR-0003](ADR-0003-Single-Package) | Single Cargo package for the MVP, workspace split deferred | 2026-03-13 | Superseded by ADR-0004 |
| [ADR-0004](ADR-0004-Workspace-Single-Binary) | Workspace of libraries behind a single binary | 2026-10-06 | Accepted (re-evaluated 2026-12-01) |
| [ADR-0005](ADR-0005-HTTP-Framework) | axum + tokio for the server mode | 2026-10-31 | Accepted |
| [ADR-0006](ADR-0006-Persistence-Layer) | SeaORM + PostgreSQL for the server's persistence | 2026-10-31 | Accepted |
| [ADR-0007](ADR-0007-License-MIT) | MIT license | 2026-10-17 | Accepted |

## Format

Every ADR uses the same sections:

- **Date** — when the decision was made, with the commit or issue that carries it
- **Context** — the problem that required a decision
- **Options considered**
- **Option chosen**
- **Reason**
- **Consequences accepted** — what the decision costs, and what it brings in exchange
- **Revisit trigger** (optional) — the condition under which the decision must be reopened

New ADRs take the next number, with 4 digits.

---

← [Technical Documentation](Technical-Documentation)
