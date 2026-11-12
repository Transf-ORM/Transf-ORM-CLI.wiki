# ADR-0007 — MIT license

**Status:** Accepted
**Date:** 2026-10-17 (commit `52157fd`)

## Context

The project started under Apache-2.0. One of its goals is to open the CLI to external
contributions and to be adopted as a dependency in JavaScript/TypeScript projects (it is
distributed as the npm package `@transf-orm/cli`). Before inviting contributors, the
license had to be settled: `LICENSE`, `package.json` and the README did not agree, and
GitHub detected the license as "other".

## Options considered

- **(a)** Keep Apache-2.0
- **(b)** Switch to MIT

| | Apache-2.0 | **MIT** |
|---|---|---|
| Length | ~200 lines, conditions on modified files and `NOTICE` | one short paragraph |
| Patent grant | explicit grant + retaliation clause | none written |
| GPLv2 compatibility | no | yes |
| Obligations for redistributors | keep `LICENSE`, `NOTICE`, mark modified files | keep the copyright notice |
| Usage on npm | common | the most common license on npm |

## Option chosen

**(b)** MIT.

## Reason

- It is the de facto default of the npm ecosystem the CLI ships into: users and companies
  that depend on it do not need a legal review.
- It is short and readable: a first-time contributor understands it immediately.
- It is compatible with every other common open-source license, GPLv2 included.
- Projects that embed or redistribute the binary only have to keep the copyright notice,
  with no `NOTICE` file to maintain.

## Consequences accepted

- No explicit patent grant: contributors do not formally license their patents, and
  users are not protected by a retaliation clause. This is acceptable for a schema
  conversion tool with no patent strategy. The protection of the pivot architecture is
  handled through copyright and authorship, not patents.
- Anyone can reuse the code in a closed-source product, including a competing SaaS.
- `LICENSE`, `package.json` (`"license": "MIT"`) and the README now agree, and GitHub
  detects the license as MIT.

## Revisit trigger

Reconsider if a company contribution requires an explicit patent grant, or if the SaaS
offer needs a dual license (e.g. keeping the server under a different license from the
CLI).

---

← [Architecture Decision Records](Architecture-Decision-Records)
