# Karibu Kenya v3.46

## Normalized marketplace read repository foundation

- Added a parameterized, read-only PostgreSQL repository for businesses and listings.
- Added bounded page size/offset validation, country-code filtering, listing-by-business filtering and bounded text search.
- Returns each full legacy JSON payload to preserve existing marketplace object fields.
- Added mocked SQL contract tests: `npm run test:marketplace-read`.
- Updated application/service-worker release identifiers to 3.46.0.

## Cutover boundary

The repository is not yet connected to public HTTP discovery/bootstrap routes. Those routes continue using the existing JSON-backed state to preserve response shape and insertion ordering. JSONB remains authoritative; normalized business/listing rows remain synchronized projections. Mocked tests do not replace live PostgreSQL integration testing.
