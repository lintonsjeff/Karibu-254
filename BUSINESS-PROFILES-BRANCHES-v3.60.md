# Business profiles and branches — v3.60

The v3.60 schema is additive. Apply the complete `db/schema.sql` through the project's approved staging migration process; do not run it directly against production without a reviewed backup and deployment plan.

## Tables

- `business_profiles`: one row per business, keyed by `business_id`. Stores structured category, description, phone/WhatsApp, area, latitude/longitude, open state, hours, verification and follower count.
- `business_branches`: zero or more physical branches per business. Each branch has its own ID, name, area/address, coordinates, open state and hours.

Both tables retain the complete original JSON object in `legacy_payload`. The existing `businesses` table and JSON app state remain in place; this release does not switch the discovery API to these new tables.

## Legacy field mapping

Business profile values are projected from `businesses[]`: `ownerId`/`userId`, `category`, `description`, `phone`, `whatsapp`, `area`, `lat`, `lng`, `isOpen`, `hours`, `verified`, and `followers`.

Branch values are projected from `branches[]`: `id`/`branchId`, `businessId`, `name`/`title`, `area`, `address`, `lat`, `lng`, `isOpen`, and `hours`.

A branch must have an ID and a matching business ID to enter the normalized table. Invalid or unmatched legacy entries are not deleted from JSON.

## Verification

Run `npm run verify:release`. Current tests exercise projection and mocked synchronization; they do not prove compatibility with a live PostgreSQL deployment. Validate the migration against a disposable staging database before any production use.
