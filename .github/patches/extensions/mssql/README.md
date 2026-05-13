# MSSQL extension patches (hugr-lab/mssql-extension)

DuckLake pulls [`mssql-extension`](https://github.com/hugr-lab/mssql-extension) at tag **v0.1.18** via [`mssql.cmake`](/.github/config/extensions/mssql.cmake). These patches are copied into the DuckDB build tree at configure time so `APPLY_PATCHES` can apply them.

When bumping the pinned DuckDB submodule ([`.github/duckdb-version`](/.github/duckdb-version)), rebuild with `ENABLE_MSSQL=1` and refresh or drop patches as upstream fixes land.

## Patch inventory

| Patch | Purpose |
|-------|---------|
| `duckdb-api-compat.patch` | Scalar functions, headers, `FlatVector::GetDataMutable`, and related API updates for current DuckDB. |
| `duckdb-interrupt-api-compat.patch` | Remove deprecated `ClientContext::interrupted` checks. |
| `duckdb-scan-pushdown-api-compat.patch` | Stub / adapt scan pushdown and optimizer paths for DuckDB API changes (catalog metadata uses `mssql_exec` / `mssql_scan`, not pushdown-heavy scans). |
| `duckdb-refresh-cache-api-compat.patch` | Align `mssql_refresh_cache` (or related) with current DuckDB APIs. |
| `duckdb-z-transaction-provider-compat.patch` | Force pooled autocommit connections for helper calls: DuckLake metadata uses `mssql_exec`/`mssql_scan` outside the extension’s SQL Server transaction descriptor path (avoids “server failed to resume the transaction”). |
| `duckdb-z-datachunk-cardinality-compat.patch` | Use `SetChildCardinality` where DuckDB expects child vector sizing after result chunks. |
| `duckdb-z-macos-httplib-link.patch` | Link **cpp-httplib** on macOS when building the extension there. |

## DuckLake SQL Server catalog limitations

- **Inlining / appender**: `SQLServerMetadataManager` disables data inlining and appenders initially (`SupportsInlining` / `SupportsAppender`).
- **Upstreaming**: Prefer contributing durable fixes to hugr-lab/mssql-extension so this directory can shrink over time.
