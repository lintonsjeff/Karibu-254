# Karibu Kenya v3.49

## Location-aware business and listing discovery

- Added an optional `area` filter to `GET /api/discovery/businesses` and `GET /api/discovery/listings`.
- Area values are limited to 100 characters and use parameterized SQL in the normalized PostgreSQL read repository.
- Business results match the business profile area. Listing results match the listing area or the linked business profile area.
- The JSON compatibility path applies the same area matching rules.
- Home-page search sends the selected nearby estate/town along with the text query; changing the nearby area or pressing Enter refreshes server discovery.
- The nearby area also scopes product/service cards. GPS coordinates are not sent to the server; the existing optional on-device distance sorting remains in place.
- `/api/bootstrap` and unrelated marketplace features are unchanged.

## Verification

Run `npm run test:marketplace-read`, `npm run test:discovery-api`, and `npm run test:discovery-frontend`, along with the existing account, security, runtime-store and PostgreSQL contract tests. PostgreSQL tests are mocked contract tests unless a live database is explicitly configured; this release does not claim live PostgreSQL integration or production readiness.
