# PostgreSQL staging import safety — v3.59

The JSON-to-PostgreSQL importer is a one-time staging tool, not a live cutover. v3.59 adds explicit intent and target guards to reduce accidental imports into a production or already-initialized database.

## Before importing

1. Create a dedicated, empty PostgreSQL **staging** database. Do not use the production database.
2. Run `npm run preflight:postgres` and review every warning.
3. Keep a separate copy of the JSON source file and protect the backup directory.
4. Set `DATABASE_URL` to the staging database and set `KARIBU_MIGRATION_TARGET=staging`.
5. Ensure `NODE_ENV` is not `production`.

## Explicit import command

```bash
KARIBU_MIGRATION_TARGET=staging DATABASE_URL='postgres://...' npm run migrate:postgres -- ./data/store.json --confirm-staging-import
```

The importer now refuses to proceed unless the explicit confirmation flag and staging marker are present, `DATABASE_URL` is set, and `NODE_ENV` is not `production`. It also refuses a target with an initialized `karibu_app_state` table or existing rows in `legacy_records`. The import remains transactional and non-overwriting.

## What this does not do

- It does not migrate the live application or switch API reads/writes to PostgreSQL.
- It does not prove compatibility with a hosting provider's PostgreSQL configuration.
- It does not replace a database backup, restore drill, or staging integration test.
- It does not remove JSONB or legacy storage.

Do not run this against the production database. Verify a complete staging import and restore procedure before planning cutover.
