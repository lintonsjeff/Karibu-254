# Karibu Kenya v3.60

## Normalized seller/business profiles and branches

- Adds an additive PostgreSQL `business_profiles` table for seller-facing business details: category, description, contact channels, area, coordinates, opening status/hours, verification and follower count.
- Adds `business_branches` for multiple physical locations belonging to one business, with address/area, coordinates, opening status and hours.
- Extends the loss-preserving relational projection and synchronization so existing JSON business and branch records populate these tables.
- Retains each complete original business/branch object in `legacy_payload`; the JSON application state remains authoritative during this staged transition.
- Adds coordinate and follower-count constraints plus indexes for area, category, open status and business-to-branch lookup.

## Validation and limitations

- `npm run verify:release`: 37 passed, 0 failed.
- Projection and runtime synchronization tests use representative data and a mocked PostgreSQL client.
- No live PostgreSQL server was contacted, no production migration was run, and no live app cutover occurred.
- Branch records are projected only when they have an ID and reference an existing business; unmatched records remain preserved in the original JSON state.
