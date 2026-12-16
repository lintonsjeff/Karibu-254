# Karibu Kenya v3.47

## Public discovery API read integration

- Added `GET /api/discovery/businesses` with bounded `q`, `country`, `limit`, and `offset` parameters.
- Added `GET /api/discovery/listings` with bounded `q`, `country`, `businessId`, `limit`, and `offset` parameters.
- When PostgreSQL is configured, these endpoints read complete records from the normalized `businesses` and `listings` projections through the read-only marketplace repository.
- In JSON-only mode, the same endpoints use the existing in-memory data and retain the same response envelope.
- Existing `/api/bootstrap` and seller-management routes are unchanged; no write path was moved to PostgreSQL.
- Added an isolated HTTP contract test for response shape, search, filters, pagination and invalid input.

## Important limitations

- The normalized business and listing tables remain projections synchronized from the JSONB runtime state. This release does not make them the write authority.
- The new endpoints are additive and are not yet wired into the existing home-screen bootstrap flow.
- PostgreSQL endpoint behaviour is covered by repository contract tests, but a live PostgreSQL integration test is still required.
- Keep the current single-application-instance PostgreSQL deployment constraint.
