# inMemDB

**inMemDB is an open-source in-memory database for Go applications and standalone server workflows.**

It can be embedded directly into Go executables or run as a local database
server through the CLI. The project is powered by the
[DALgo](https://github.com/dal-go/dalgo) database adapter model and is used by
[DataTug](https://datatug.io/).

## Repositories

- [inmemdb-go](https://github.com/inmemdb/inmemdb-go) - Go library and DALgo adapter
- [inmemdb-cli](https://github.com/inmemdb/inmemdb-cli) - CLI and standalone server
- [inmemdb.github.io](https://github.com/inmemdb/inmemdb.github.io) - project website

## Core Capabilities

- Row-oriented and columnar storage for different access patterns
- B-tree indexes for ordered lookups, ranges, sorting, and scans
- Bitmap indexes for selective filters and set-oriented query operations
- Persistence to disk for durable local state
- Flat collections for table-like relational data
- Hierarchical collections for Firestore-like nested data
- SQL and GraphQL query support
- Transactions for reliable units of work

## Spec-Driven Development

inMemDB follows spec-driven development using the
[SpecScore](https://specscore.org/) specifications format: Markdown + YAML files
for ideas, feature specs, requirements, acceptance criteria, scenarios, and
implementation plans.

## Links

- Website: <https://inmemdb.github.io/>
- DALgo: <https://github.com/dal-go/dalgo>
- DataTug: <https://datatug.io/>
