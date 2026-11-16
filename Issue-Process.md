# Issue Creation Process

This document defines the issue creation process, development workflow, and review rules for Transf-ORM.

## 1. Workflow

All development tasks must be tracked through GitHub Issues.

- **One branch = one issue.**
- Internal contributors create branches directly on `origin`, starting from `dev`.
- All feature and fix branches must target `dev` through a Pull Request (PR).
- Every PR targeting `dev` must be reviewed by someone other than its author.
- Merging `dev` into `main` requires a PR reviewed and approved by `nitrached`.
- Issues and their progress are tracked using GitHub Projects.

### Development Steps

1. Create or select an existing issue.
2. Create a dedicated branch from `dev`.
3. Implement and test the changes.
4. Open a PR targeting `dev` and reference the issue using `Closes #123`.
5. Complete the PR template and provide verification instructions.
6. Request a review from another team member.
7. Merge after approval and successful checks.

## 2. Creating an Issue

Before creating an issue, check existing issues to avoid duplicates.

### Steps

1. Open the repository's [Issues page](https://github.com/Transf-ORM/Transf-ORM-CLI/issues).
2. Select the appropriate template:
   - `[BUG]` — Report a bug.
   - `[FEATURE]` — Request a new feature.
   - `[REFACTOR]` — Improve existing code.
   - `[DOC]` — Improve documentation.
   - `[DESIGN]` — Design or UX changes.
3. Write a clear and descriptive title.
4. Describe the problem, context, and proposed changes.
5. Reference blocking issues in the **Dependencies** section.
6. Define clear and testable **Acceptance Criteria**.
7. Add a **Verification Guide** when applicable.
8. Assign the issue and add it to GitHub Projects when applicable.

### Acceptance Criteria Example

- [ ] The requested functionality is implemented.
- [ ] Relevant tests pass.
- [ ] Documentation is updated if necessary.
- [ ] The expected behavior has been verified.

## 3. Verification Guide

A verification guide explains how another developer can confirm that an issue has been resolved.

It must include:

- Prerequisites and required environment, if applicable.
- Commands or steps to reproduce the verification.
- Expected results for each step.

The guide must be included in the issue or its associated PR.

### Example

1. Check out the PR branch.
2. Run `cargo build` — the project must compile.
3. Run `cargo test` — all relevant tests must pass.
4. Run `cargo fmt --check` — no formatting issues.
5. Run `cargo clippy` — no relevant warnings.
6. Verify the behavior described in the acceptance criteria.

For documentation-only changes, verify the content, links, and formatting instead.

## 4. Review Criteria

Every PR requires approval before merging.

### Reviewer Checklist

- [ ] Every point in the PR template has been checked.
- [ ] The actual changes match the PR description.
- [ ] The branch addresses exactly one issue.
- [ ] The code is readable and follows project conventions.
- [ ] Public Rust items are documented using rustdoc.
- [ ] Relevant tests pass.
- [ ] Documentation is updated when necessary.
- [ ] The verification guide has been followed successfully.
- [ ] All acceptance criteria are satisfied.

### Review Rules

- **PR to `dev`:** Review by someone other than the author.
- **PR from `dev` to `main`:** Review and approval by `nitrached`.
- Reviewers must verify the implementation rather than relying only on the author's claims.
- Requested changes must be addressed before merging.

## 5. References

- [Contributing Guidelines](https://github.com/Transf-ORM/Transf-ORM-CLI/blob/dev/CONTRIBUTING.md)
- [Team Organization](https://github.com/Transf-ORM/Transf-ORM-CLI/blob/dev/EIP/organisation/organisation-equipe.md)
- [GitHub Issues](https://github.com/Transf-ORM/Transf-ORM-CLI/issues)