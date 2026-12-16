# Karibu Kenya v3.54

Karibu Kenya is a contact-first marketplace and local-discovery platform for Kenyan customers and businesses. The website and Android PWA use the same Node.js application and backend.

## Current release — v3.54

### v3.54 — Android PWA installation and offline shell

- Improves the installable web-app metadata and adds iOS home-screen metadata.
- Adds a dedicated offline fallback page for navigation when the network is unavailable.
- Versions the service-worker shell cache and removes older Karibu caches during activation.
- Keeps `/api/` responses out of the service-worker cache so account and marketplace data are not served stale offline.
- Adds automated checks for the manifest, icons, service worker and offline fallback.
- This remains an installable PWA foundation, not a signed native Android APK. HTTPS and a deployed public domain are required for installation outside local development.

### v3.51 — Deployment preparation

- Adds a production environment preflight that checks HTTPS URLs, email webhook signing secret, PostgreSQL configuration, TLS validation, demo-seed override, bootstrap-secret status and port validity without printing credentials.
- Adds a Dockerfile and `.dockerignore` for a single-instance Node.js 20 container deployment.
- Adds `DEPLOYMENT-RUNBOOK-v3.51.md` with database migration, secrets, health-check, backup and launch-gate instructions.
- This is deployment preparation only; no hosting provider, domain, live database or email provider has been configured.

### v3.50 — Smarter nearby recommendations

- Adds a home-page recommendations panel, area relevance, open-business ranking and optional on-device distance sorting when location permission is granted. GPS coordinates remain on the device. See `RELEASE-NOTES-v3.50.md`.

### v3.49 — Location-aware discovery
- Business and listing discovery APIs accept an optional estate/town/area filter (maximum 100 characters).
- Business filtering uses the business profile area; listing filtering checks the listing area and its linked business area.
- Both JSON fallback and normalized PostgreSQL read paths support the area filter using parameterized queries.
- Home-page search includes the selected nearby area and refreshes remote discovery results when the area field changes or Enter is pressed.
- The nearby area also filters product/service cards. GPS coordinates remain on the device; optional GPS sorting continues to use the existing location permission flow.
- Existing bootstrap, category, seller-management and community routes remain unchanged.

### PostgreSQL runtime storage (single-instance transition, v3.24)
- Setting `DATABASE_URL` enables PostgreSQL-backed runtime persistence for the complete application state document.
- Existing JSON data is imported into the runtime state table on first startup if the table is empty; existing PostgreSQL state takes precedence on later starts.
- Mutations are transactionally saved before API responses are completed; a PostgreSQL advisory lock prevents a second app instance from starting with the same database.
- Health endpoint reports storage mode and database revision.
- This is a transitional JSONB state store, not yet normalized per-entity repository access. Keep one app instance; do not horizontally scale this release.

### PostgreSQL migration safety
- Offline JSON data preflight, SHA-256 fingerprint and collection counts.
- Duplicate-ID checks and non-overwriting transactional PostgreSQL import.
- Import manifest prevents accidental re-import of the same source.
- See `DATABASE-MIGRATION-v3.23.md`.

### v3.22 — Account management and administration
- Email verification, resend, password recovery and session revocation.
- Administrator bootstrap, user listing, account suspension/reactivation and audit history.
- Existing seller/business verification review workflow retained.
- See `ACCOUNT-MANAGEMENT-v3.22.md`.

### v3.21 — Authentication and security baseline
- HttpOnly SameSite session cookies, logout invalidation, login throttling, same-origin checks and security headers.

## Run locally

Requirements: Node.js 20 or newer.

```bash
npm install
npm start
```

Open `http://localhost:8080`.

## Validate and test

```bash
npm run validate:store
npm run check:production-readiness
npm run test:production-readiness
npm run inspect:store
npm run test:security
npm run test:runtime-store
```

The security test runs in a temporary isolated copy and does not alter the working data store. `inspect:store` is offline and does not require PostgreSQL.

## Production configuration

Copy `.env.example` into the hosting provider's environment settings; do not commit real secrets. Production account registration and password recovery require `KARIBU_EMAIL_WEBHOOK_URL` and `KARIBU_PUBLIC_URL`. Remove `KARIBU_ADMIN_BOOTSTRAP_SECRET` after creating the first administrator.

## Production status

This remains a development release, not a public-launch build. The app can now run with PostgreSQL-backed JSONB runtime persistence when `DATABASE_URL` is configured. This is a single-instance transitional store, not the final normalized multi-instance repository architecture. A live connection has not been tested in this environment. Shared rate limiting, production email provider configuration, hosting, managed backups, privacy/legal review and full end-to-end testing remain outstanding. Do not horizontally scale this release. The bundled data includes demo records and must not be published as genuine listings.

## v3.25 relational projection stage

The v3.25 release adds `npm run project:postgres`, which transactionally projects users, businesses, listings, and sessions from the PostgreSQL JSONB state into relational tables. The JSONB state remains authoritative and the HTTP API has not yet switched to relational reads/writes. Configure `DATABASE_URL` and initialize PostgreSQL runtime storage before running the projection. See `RELEASE-NOTES-v3.25.md`.


## v3.27 live relational synchronization

When PostgreSQL runtime mode is enabled, startup now applies the idempotent SQL schema and synchronizes users, businesses, listings, and sessions from the authoritative JSONB application state into their normalized tables. Every successful state save updates the JSONB document and these relational projections in the same database transaction. Stale projected rows are removed to reflect account/session revocations and deleted core records. This is a safe dual-write transition: API handlers still read and mutate the in-memory state document, so JSONB remains authoritative; normalized tables are not yet the API read source. PostgreSQL schema changes and synchronization require a real PostgreSQL test before production rollout.

Run `npm run test:runtime-store` to execute mocked adapter/synchronization tests. See `RELEASE-NOTES-v3.27.md`.

## v3.27 account repository foundation

The release adds `db/account-repository.js` with parameterized user and session queries, plus `npm run test:account-repository`. These methods are not yet wired into the HTTP authentication routes; those routes remain on the existing compatibility state model until the complete asynchronous authentication lifecycle can be migrated together. See `RELEASE-NOTES-v3.27.md` for the boundary and validation details.


## v3.29 validation
Run `npm run test:account-repository` alongside the existing store, security, projection and runtime synchronization tests. Mocked PostgreSQL tests do not replace a live database integration test.

## v3.29 account transaction safety
The PostgreSQL account repository now groups account suspension/session revocation, email verification/token cleanup, and password reset/session revocation into database transactions when used with a PostgreSQL pool. See `RELEASE-NOTES-v3.29.md` for the current staged-cutover limitations.


## v3.30 session authentication hardening
Session-token extraction is now shared by authenticated requests and logout. A valid Bearer token takes precedence; when the Authorization header is absent or malformed, the app can still use its session cookie. Regression tests cover Bearer authentication, cookie fallback, and revocation through both logout methods. The broader PostgreSQL authentication cutover remains staged; see `AUTH-CUTOVER-STATUS-v3.30.md`.


## v3.33 asynchronous account-auth adapter foundation
Added `db/account-auth-adapter.js`, an asynchronous bridge from the normalized PostgreSQL session repository to the legacy user-object shape consumed by existing handlers. Canonical relational account fields override stale legacy payload values, custom legacy fields are retained, and inactive accounts are rejected. The adapter is covered by `npm run test:account-auth-adapter`. This release does not yet switch HTTP routes to PostgreSQL; that requires migrating the synchronous `currentUser`/`requireUser` call sites as one coordinated change. Live PostgreSQL integration remains unverified without a configured database.


## v3.34 verified-account session enforcement (previous release)
PostgreSQL session lookup now requires both an active account and a verified email address. The account-auth adapter independently fails closed when verification is false or missing, matching the verified-only session creation rule. Regression tests cover the repository query and adapter behavior. HTTP authentication routes remain on the legacy JSON-backed flow; no live PostgreSQL integration was available.


## v3.35 staged PostgreSQL identity endpoint

When `DATABASE_URL` is configured, `GET /api/auth/me` now resolves the request session through the normalized PostgreSQL account/session tables. The lookup hashes the supplied Bearer token or session cookie and accepts only unexpired sessions belonging to active, email-verified accounts. The runtime store exposes a read-only query bridge for this staged cutover. Other protected routes and account mutation routes still use the legacy JSON-backed request identity and are not yet migrated. Live PostgreSQL integration testing remains required.


## v3.36 PostgreSQL logout endpoint

When PostgreSQL mode is enabled, `POST /api/auth/logout` now hashes the supplied Bearer token or session cookie and revokes that token through the normalized `user_sessions` repository, then persists the compatibility snapshot so its relational projection remains aligned. JSON-only mode retains its existing logout behavior. Run `npm run test:postgres-logout` for the isolated logout contract test. This is a staged endpoint migration: registration, login, verification, password reset and most protected routes still use the legacy JSON-backed account flow. Live PostgreSQL integration has not yet been performed.


## v3.37 PostgreSQL login cutover

When `DATABASE_URL` is configured, login now reads account credentials from normalized PostgreSQL users and creates sessions in the normalized session repository. The compatibility JSONB snapshot is updated after login to keep the existing application state and relational projection aligned. JSON-only mode is unchanged. Registration, verification, password recovery/reset and most protected routes are still on the compatibility account flow; see `AUTH-CUTOVER-STATUS-v3.37.md`. No live PostgreSQL integration test was available.


## v3.38 PostgreSQL registration and email verification

When `DATABASE_URL` is configured, registration now creates the normalized PostgreSQL user and its verification token within one database transaction. Email verification consumes the token and marks the account verified transactionally. Resending a verification email replaces the normalized token, and failed email delivery removes the pending unverified account/token. The JSON compatibility snapshot is maintained for existing application routes. JSON-only mode remains supported. Password recovery/reset and most protected account routes remain on the compatibility flow; see `AUTH-CUTOVER-STATUS-v3.38.md`. PostgreSQL tests use mocked clients; no live database integration test was available.


## v3.39 PostgreSQL password recovery and reset

When `DATABASE_URL` is configured, password recovery now looks up users in PostgreSQL and stores hashed reset tokens in the normalized reset-token table. Token replacement is transactional. Reset completion consumes the token, updates credentials and the password-change timestamp, and revokes all PostgreSQL sessions in one transaction. Failed email delivery removes the token. JSON-only mode remains supported. The PostgreSQL contract tests use mocked clients; no live database integration test was available. See `AUTH-CUTOVER-STATUS-v3.39.md` for remaining migration work.


## v3.40 PostgreSQL administrator account management

When `DATABASE_URL` is configured, administrator account listing and account-audit retrieval now read from normalized PostgreSQL tables. Account suspension/reactivation updates the relational user record and legacy JSON payload together; suspension revokes active PostgreSQL sessions. The status change and its audit event are committed in one transaction. The database enforces the last-active-administrator safeguard under a row lock. JSON-only mode remains supported. PostgreSQL contract tests use mocked clients; no live database integration test was available. See `AUTH-CUTOVER-STATUS-v3.40.md` for remaining migration work.


## v3.41 administrator roles and bootstrap

When PostgreSQL mode is active, `PATCH /api/admin/users/:id/role` changes customer, seller and administrator roles transactionally and writes an audit event. Role changes are serialized with a PostgreSQL advisory transaction lock; only active, email-verified accounts can be promoted to administrator, and the last active administrator cannot be demoted. The one-time `npm run bootstrap:admin` command is intended to be run with the application stopped and requires `DATABASE_URL` plus `KARIBU_BOOTSTRAP_ADMIN_EMAIL`; it refuses to run when an active administrator already exists. Keep these environment values private. Mocked repository tests do not replace live PostgreSQL integration testing.


## v3.42 PostgreSQL account mirror consistency

- Added a normalized-row to legacy-account mapper that preserves existing legacy profile fields while refreshing authoritative account identity, role, credentials, verification and status fields.
- PostgreSQL administrator role and status routes now hydrate complete account records from PostgreSQL before updating the JSONB/runtime snapshot mirror.
- Administrator role-change audit details now use the authoritative pre-change PostgreSQL role rather than a potentially stale in-memory value.
- Added focused account-mirror tests.
- PostgreSQL remains the normalized account authority when enabled; marketplace-wide data remains on the JSONB runtime snapshot with relational projections.

## v3.43 PostgreSQL request authentication boundary

When PostgreSQL mode is enabled, every API request now hydrates its authenticated identity from the normalized PostgreSQL session and user tables before route handlers run. Existing synchronous `currentUser()` and `requireUser()` consumers receive this request-scoped, current identity, so protected marketplace handlers no longer depend on stale JSON session records for authentication or role checks. Invalid, expired, revoked, unverified, or suspended sessions fail closed; PostgreSQL lookup failures propagate rather than falling back to legacy sessions. JSON-only mode retains its prior session resolver. This is an authentication boundary migration, not a full migration of marketplace entity reads/writes; the application still uses its transitional JSONB runtime state for much of its data. Run `npm run test:request-auth-context` and the full existing suite. Live PostgreSQL integration remains required.


## v3.44 PostgreSQL deployment readiness preflight

Added `npm run check:postgres-readiness` to inspect whether the required PostgreSQL runtime, account, session, verification-token, audit, business and listing tables exist and whether the singleton runtime-state row is initialized. The command requires `DATABASE_URL`, performs read-only checks, prints a JSON report, and exits non-zero when required schema/state is missing. It does not modify data, verify SMTP delivery, exercise application routes, or replace a live integration test. The report explicitly notes that most marketplace collections remain in the transitional JSONB runtime document and that normalized marketplace repositories are not yet authoritative. The checker is covered by `npm run test:postgres-readiness`.


## v3.45 PostgreSQL core projection audit

Added `npm run check:postgres-projection`, a read-only operational check that compares the counts of users, businesses and listings in the authoritative JSONB state document with their normalized relational projection tables. It reports per-collection counts and mismatches, exits non-zero when counts differ, and requires `DATABASE_URL`. The check is deliberately conservative: matching counts do not prove record-level parity, and the JSONB document remains authoritative for marketplace data. Run `npm run test:postgres-projection` for the isolated contract test. A live database audit and integration test remain outstanding.


## v3.46 normalized marketplace read repository foundation

Adds `db/marketplace-read-repository.js`, a parameterized, read-only PostgreSQL repository for business and listing records. It supports bounded pagination, country filtering, business-scoped listing reads and bounded text search, while returning the complete original object from each row's `legacy_payload`. Run `npm run test:marketplace-read` for its query-contract tests. This is a repository foundation only: public discovery and bootstrap endpoints still use the compatibility JSON state so their existing ordering and response behaviour are unchanged. JSONB remains authoritative, normalized rows remain synchronized projections, and a live PostgreSQL integration test is still required before any API read cutover.


## v3.47 public discovery API read integration

Added `GET /api/discovery/businesses` and `GET /api/discovery/listings` as additive, paginated public read endpoints. Both support bounded text search, country filtering and pagination; listings can also be scoped to a business. When `DATABASE_URL` is configured, they read complete legacy-compatible objects from the normalized PostgreSQL projection tables. Without PostgreSQL they use the existing JSON state. The existing `/api/bootstrap` and seller-management routes remain unchanged, and marketplace writes are still owned by the JSONB runtime state. Run `npm run test:discovery-api` and `npm run test:marketplace-read`. PostgreSQL endpoint contract tests do not replace a live PostgreSQL integration test.


## v3.48 frontend discovery search integration

Connected the home-page search action to the public business and listing discovery endpoints. A submitted search now requests up to 200 matching Kenyan businesses and listings in parallel, then merges those records into the existing bootstrap data by ID so the rest of the home page continues to use its existing data collections. The existing bootstrap route and all non-search sections remain unchanged. Search requests are guarded against stale responses when the user changes the query, and the interface falls back to the locally loaded results if the discovery request fails. The current local bootstrap results remain searchable while the online request runs. Run `npm run test:discovery-frontend` and `npm run test:discovery-api`. This is a staged read integration; it does not complete the normalized PostgreSQL marketplace migration or prove live PostgreSQL availability.


## PostgreSQL backup and restore preparation (v3.56)

See `DATABASE-BACKUP-RESTORE-v3.56.md`. `npm run backup:postgres` creates a checksummed snapshot of the authoritative application-state JSONB row. `npm run restore:postgres -- backups/<snapshot>.json --confirm-empty-database` restores it transactionally into an empty database and rebuilds normalized core projections. These are application-state snapshots, not full PostgreSQL backups; provider-native backups/PITR remain necessary. Snapshot files may contain sensitive user data and are not encrypted by the script.

## Release verification

Run `npm run verify:release` to check JavaScript syntax, execute all automated test scripts, and validate the bundled store before packaging. These local checks do not replace live PostgreSQL, backup/restore rehearsal, hosting, or Android-device tests.


## v3.57 record-level PostgreSQL projection audit

Run `npm run check:postgres-projection` with `DATABASE_URL` configured to compare the authoritative JSONB runtime state against normalized users, businesses, listings and sessions. The audit checks record IDs and projected field values, including preserved legacy payloads, and reports missing, unexpected and differing records without printing record contents. It is read-only. Run during a maintenance window or otherwise quiesce writes so concurrent changes do not produce a misleading report. This is a diagnostic check, not a database cutover or proof of end-to-end application readiness.

## v3.58 PostgreSQL migration preflight

Run `npm run preflight:postgres` before attempting a JSON-to-PostgreSQL import. The check validates the source JSON shape, collection arrays, record object shape, duplicate stable IDs, core relational projection prerequisites, and common business-owner/listing-business references. It prints a source SHA-256 and record counts. It is read-only and does not connect to PostgreSQL. Warnings require review; a passing preflight is not proof that a live migration or production cutover is safe. See `POSTGRES-MIGRATION-PREFLIGHT-v3.58.md`.


## v3.59 PostgreSQL staging import safety

The JSON-to-PostgreSQL importer now requires explicit staging intent (`KARIBU_MIGRATION_TARGET=staging` and `--confirm-staging-import`) and refuses production mode or a non-empty/initialized target. See `POSTGRES-STAGING-IMPORT-v3.59.md`. This remains a staging import; it is not the live application database cutover.

## v3.60 seller profiles and branches

The relational projection now includes normalized `business_profiles` and `business_branches` tables while preserving the full original objects in JSONB `legacy_payload`. The existing JSON state remains authoritative and discovery reads are unchanged in this release. See `BUSINESS-PROFILES-BRANCHES-v3.60.md` and `RELEASE-NOTES-v3.60.md`; no live database migration or cutover was performed.


## v3.61 marketplace branch discovery

Business discovery now matches branch areas as well as the primary business area. The read-only `/api/discovery/branches` endpoint supports bounded search by branch name, address, area, and parent business ID, and returns parent business context. JSON runtime compatibility remains available; PostgreSQL reads use the normalized branch/profile tables. No live database migration is performed by this release.
