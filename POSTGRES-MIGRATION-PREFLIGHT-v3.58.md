# PostgreSQL migration preflight — v3.58

## Purpose

Run a local, read-only assessment of the JSON source before importing it into PostgreSQL.

## Command

```bash
npm run preflight:postgres
# Or inspect a different JSON export:
npm run preflight:postgres -- /path/to/store-export.json
```

## What it checks

- JSON parses to an object rather than an array or scalar.
- Every collection is an array and each record is an object.
- Duplicate stable record IDs within a collection are rejected.
- Core relational projection requirements for users are checked.
- Business owner and listing-to-business references are counted and reported as warnings when unresolved.
- Collection counts, total records, and source SHA-256 are reported.

## Safety boundaries

This command does not connect to a database, create a backup, write files, or change source data. A successful result is only a preflight report. It does not replace a staging import, a real PostgreSQL integration test, a verified restore drill, provider-native backups, or a planned cutover/rollback procedure. Resolve all warnings and review the report before running `npm run migrate:postgres`.

The current architecture still retains the JSONB application-state source of truth. This release does not claim that all marketplace collections have been converted to normalized relational tables or that the live application has completed its PostgreSQL cutover.
