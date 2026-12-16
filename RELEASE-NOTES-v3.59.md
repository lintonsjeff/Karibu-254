# Karibu Kenya v3.59

## PostgreSQL staging import safety

- Added explicit `--confirm-staging-import` requirement.
- Added `KARIBU_MIGRATION_TARGET=staging` environment guard.
- Refuses to run when `NODE_ENV=production` or `DATABASE_URL` is missing.
- Performs source migration preflight before database connection and backup creation.
- Refuses initialized application-state databases and staging databases with existing legacy records.
- Added automated tests for migration intent guard behavior.

The importer remains a lossless JSONB staging import. It does not represent live PostgreSQL cutover or production readiness.
