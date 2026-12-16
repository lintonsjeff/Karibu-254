# Karibu Kenya v3.61 release notes

## Marketplace branch discovery

- Added read-only `GET /api/discovery/branches` with bounded pagination.
- Supports branch name/address/area search and parent `businessId` filtering.
- Branch results include parent business name and category for customer context.
- Business discovery area filters now match the primary business area, normalized business profile area, or any branch area.
- JSON fallback remains supported; PostgreSQL uses parameterized queries against `business_branches`, `businesses`, and `business_profiles`.
- Existing business and listing response shapes remain unchanged.

## Safety and scope

- No write endpoints or live database changes were introduced.
- Existing JSON payloads remain preserved as the staged source of truth.
- PostgreSQL behavior is covered with repository SQL-contract tests; API behavior is exercised against the JSON runtime. A live PostgreSQL integration test was not run.
