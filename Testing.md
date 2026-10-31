# Testing

## Running tests

```bash
cargo test                # run the full suite
cargo test -- --nocapture # with stdout
cargo test <test_name>    # a single test
```

### Database tests

The server's persistence tests (`db_smoke` in `crates/server/tests/`) run against a real
PostgreSQL, started with the `docker-compose.yml` at the repository root:

```bash
docker compose up -d                        # PostgreSQL 18 on localhost:5442
cargo test -p transf-orm-server db_smoke
docker compose down -v                      # stop it and delete its data
```

- The tests connect to `DATABASE_URL`, or to the Docker Compose database when it is unset.
  `TRANSF_ORM_DB_PORT` changes the port exposed by Docker Compose.
- Without a reachable database, they print a `skipping db_smoke` message and pass, so
  `cargo test` keeps working without Docker. In CI (`CI` set) they fail instead.
- Each test starts from an empty schema (`Migrator::fresh`), so it does not depend on
  previous runs.

See [ADR-0006](ADR-0006-Persistence-Layer) for the persistence layer.

## CI quality gates

Every pull request against `main` or `dev` runs (see `.github/workflows/`):

- `cargo fmt --all -- --check` (`quality.yml`)
- `cargo clippy --all-targets --all-features -- -D warnings` (`quality.yml`)
- `cargo test --all` (`tests.yml`), with a PostgreSQL 18 service for the database tests
- `cargo tarpaulin --all --out Xml` for coverage, uploaded to Codecov (`tests.yml`)
- `cargo audit` for dependency vulnerabilities (`security.yml`)

## Conventions

Tests are colocated with the code they exercise (`#[cfg(test)] mod tests` at the bottom
of each module), not in a separate `tests/` directory. Concrete examples:

- `src/pivot/mod.rs` — `schema_round_trips_through_json` asserts
  `Schema::from_json(schema.to_canonical_json()) == schema`; `canonical_json_has_sorted_keys`
  asserts the serialization property described in
  [Pivot IR](Pivot-IR#serialization-canonical-json).
- `src/importer/prisma/mod.rs` — one focused unit test per feature, plus
  `parse_full_test_schema`, a comprehensive test that parses `test.prisma` (a realistic
  multi-table fixture at the repo root) and asserts a full JSON round-trip.

See [Importers](Importers#adding-a-new-importer) for how this pattern should extend to a
new importer or exporter.
