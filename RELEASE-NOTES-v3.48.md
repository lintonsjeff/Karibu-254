# Karibu Kenya v3.48

## Home-page search now uses the discovery APIs

- The main Search button and search suggestions now call the public business and listing discovery endpoints.
- Queries are limited to 120 characters and request up to 200 Kenyan records per endpoint.
- Returned records are merged by ID with the existing bootstrap collections, preserving the existing home-page data contract and all other sections.
- Stale asynchronous responses are ignored when the user changes the query or the app refreshes.
- If the online discovery request fails, local bootstrap search results remain available and the user receives a fallback notice.
- The original `/api/bootstrap` response and seller-management routes are unchanged.

## Verification

Run `npm run test:discovery-frontend`, `npm run test:discovery-api`, and the existing security, repository, runtime-store and PostgreSQL contract tests. PostgreSQL tests are mocked contract tests unless a live database is explicitly configured; this release does not claim live PostgreSQL integration or production readiness.
