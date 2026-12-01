# A crate exists only where it keeps a forbidden dependency out

A crate boundary is the only seam the Rust compiler enforces, and each one is an interface that is costly to move. So the workspace gets a crate where a dependency must be unreachable from the rest, and nowhere else:

- `core`: domain types and operations. No I/O crates.
- `store-postgres`, `store-clickhouse`, `blob`: the only crates that may reach `sqlx`, `clickhouse` and the object-storage client. They expose no raw client, and every function takes a `TenantId`.
- `api`: the only crate that may reach `axum` and `rmcp`. HTTP handlers and MCP tools are thin adapters over `core` operations.
- `signals`: the one binary, started in a role.
- `xtask`, `acceptance`: repo checks and the end-to-end suite.

Ingest, pipeline and query are modules inside `core`, not crates: nothing forbidden separates them yet. A structural test over `cargo metadata` fails on any edge between crates that is not in a checked-in allow-list.

## Considered options

Many small crates (one per concept or per role) give smaller context per task and more parallel compilation. We rejected that as the starting point because every extra crate is an interface an agent has to design before the shape of the code is known.

## Consequences

- A tenant-less query cannot be written outside the store crates, because nothing outside them can reach a database client.
- Adding a crate means naming the dependency it keeps out and adding its edges to the allow-list.
