# Karibu Kenya v3.58

## PostgreSQL migration preflight

- Added `npm run preflight:postgres` for a read-only source-data assessment before the JSON-to-PostgreSQL staging import.
- Checks collection and record shapes, duplicate IDs, core relational projection prerequisites, and common business/listing references.
- Reports per-collection counts, total records, and a SHA-256 fingerprint of the exact source file.
- Added automated tests for valid input, orphan-reference warnings, duplicate IDs, malformed collections, invalid JSON, and invalid root values.
- No database connection or writes are performed by the preflight command.

## Verification

`npm run verify:release`: 32 checks passed, 0 failed. The preflight against the bundled sample store reports 74 collections, 12 records, 1 user, 3 businesses, 3 listings, 1 session, and no warnings/errors.

## Limitations

The preflight does not perform a PostgreSQL import, live integration test, full marketplace normalization, or production cutover. JSONB remains the authoritative application-state source. A passing report is not a production-readiness certification.
