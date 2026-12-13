# Project 1 — CEMS Requirement Traceability Matrix (RTM)

Final consolidated SRS traceability and acceptance evidence for the Campus Events Management System.
Per-lesson records with their original dates are preserved in `docs/` (`traceability.md`, `lesson-03-traceability.md` … `lesson-08-traceability.md`).
Operational controls are tracked separately in `docs/Production-Readiness.md`; release procedure in `docs/Operations-SOP.md`.

## Requirement status legend

- PLANNED: requirement-related implementation is scheduled.
- DEFERRED: requirement-related work has an explicit approved deferral.
- PARTIAL: only part of the required scope is complete or supported by observed results.
- IMPLEMENTED—UNVERIFIED: implementation exists; the relevant observed check is outstanding.
- VERIFIED FOR LESSON SLICE: a bounded behavior has been observed successfully.
- FAILED: an executed check did not meet its expected result.

"Local" evidence was observed on the Development machine (Windows, .NET SDK 10.0.204, LocalDB 17.0.1165.4). "Deployed" evidence refers to the Azure App Service URL below.

**Deployed URL:** https://cems-josmary-gpebcrbae6fmf3cg.spaincentral-01.azurewebsites.net

## Requirement and acceptance records

| Requirement / Reference | Implementation / Artifact | Verification / Evidence | Status | Notes |
| --- | --- | --- | --- | --- |
| `UC-001`, `FR-SRH-001`–`FR-SRH-009`, `AC-001` | Public `EventsController.Index/Details`, `EventSearchViewModel`, Index/Details Razor, SQL query | Lessons 1–3 catalog tests (search, Category, 10/25/50 paging, invalid page size 400, Draft/missing Details 404) passed in cumulative suite; local browser checks L2–L3; deployed `/Events` HTTP smoke test passed 2026-12-13 (CD run 49125658918); deployed browse/search/filter/page walkthrough: NOT EXECUTED | PARTIAL | Full deployed walkthrough recorded in the demo video. `Index_PageNumber_NormalizesAgainstFilteredMatches` and `Index_NoPublicMatches_NormalizesPageAndReturnsEmptyState` were removed by the Lesson 5 "complete" test file: NOT EXECUTED. |
| `UC-002`, `FR-ACC-001`–`FR-ACC-007`, `AC-002` | Identity `AccountController`, Register/Login/POST Logout, cookie configuration, `account-post` rate limiter | `AuthenticationHttpTests` (8) passed; local browser L4; local rate-limit check L9 (6th POST → 429); deployed registration/login/logout: NOT EXECUTED | PARTIAL | Generic "Invalid login attempt."; local return URL only. |
| `UC-005`, `FR-EVT-001`–`FR-EVT-011`, `BR-EVT-001`–`BR-EVT-010`, `AC-003` | Event forms, owner-scoped actions, Publish/Cancel/Delete/Edit, `EventWriteLock` (L9) | Organizer lifecycle HTTP tests (L5–L7) passed; local browser L5–L6; deployed: NOT EXECUTED | PARTIAL | Forced Edit/Publish/Cancel interleaving tests: NOT EXECUTED (code not provided in lesson material). |
| `UC-003`, `UC-004`, `FR-REG-001`–`FR-REG-008`, `AC-004` | `RegistrationService`, `RegistrationsController`, My Registrations | `RegistrationServiceTests` (3) and Registration HTTP tests passed; local browser L7; deployed: NOT EXECUTED | PARTIAL | Participant Cancel locks the Event row before the time/ownership check (L9). |
| `BR-REG-002`–`BR-REG-004`, `BR-EVT-009`, `BR-CAT-001`–`BR-CAT-002`, `AC-005` | SQL Server constraints, Registration transaction, Category migration and guard | `CompetingRequests_ForLastSeat_OnlyOnePersists`, `RegisterAndCapacityEdit_*` (3), `CategoryDatabase_UniqueIndexRejectsCaseVariants`, `CategoryDelete_ReferencedRefusedAndUnusedSucceeds` passed locally and in CI | VERIFIED FOR LESSON SLICE | All four migrations applied to Azure SQL `cemsdb` 2026-12-13 (`__EFMigrationsHistory`). Manual two-session SQL lock observation (L7): NOT EXECUTED. |
| `UC-006`, `FR-REG-009`, `FR-REG-010`, `AC-006` | Organizer Registrations view, authorized Event-first query | `OrganizerOversight_OwnerForeignAndDualRoleScopesAreEnforced` passed; local browser L8; deployed: NOT EXECUTED | PARTIAL | `RegistrationLinks_ReflectIndependentRolesAndOwnerScope` listed in L8/L9 inventories but its code was not provided: NOT EXECUTED. |
| `UC-007`, `UC-008`, `FR-ADM-001`–`FR-ADM-007`, `AC-007` | `AdminController`, `AdminUsersController`, `AdminCategoriesController` | L8 admin tests (15 cases) passed; local browser L8; deployed: NOT EXECUTED | PARTIAL | `AdminEvents_EmptyAndFirstPageBoundaries_AreExplicit` and `AdminEvents_PaginatesAcrossAllOwnersAndStatuses_WithStablePageState` not provided in lesson material: NOT EXECUTED. |
| `NFR-REL-001`, `AC-008` | EF Core persisted state and migration history; Azure SQL `cemsdb` | L2 local persistence across restart; Azure SQL after migration and one-time bootstrap seed 2026-12-13: Events 5, Categories 3, AspNetUsers 2 (Query editor count); deployed restart/redeploy persistence: NOT EXECUTED | PARTIAL | Bootstrap seed ran once from the operator workstation in Development against Azure SQL, then the environment variables were removed. Development seeding is never enabled on the public host. |
| SRS §11, `NFR-SEC-005`, `AC-009` | Controlled refusals; shared `Error.cshtml`; `HomeController.Error` (HTTP 500, no-store) | 2026-12-12 local Production run with temporary fault: HTTP 500, generic "Something went wrong", Reference ID, no exception text/stack/SQL/paths; fault removed and diff verified; negative HTTP tests passed | VERIFIED FOR LESSON SLICE | Isolated database-outage scenario: NOT EXECUTED. |
| `AC-010` | `tests/CampusEvents.Tests/` cumulative critical tests | Local `dotnet test`: 79 passed. CI run 49017210972 (PR #1): 79 passed. CI on PR #3 (Lesson 10, 8m): passed. CD run 49125658918 reusable CI job: passed (7m 24s) | VERIFIED FOR LESSON SLICE | Failure gate verified 2026-12-12 (PR #2): 1 failed, 78 passed; Release artifact not produced. Branch protection on `main` requires `build-test-publish`. Lesson 9 new tests described without code: NOT EXECUTED. |
| `NFR-SEC-001` | Role and owner guards on protected endpoints | Direct HTTP role/owner tests (L5–L8) passed; manual Access Denied checks | VERIFIED FOR LESSON SLICE | Server enforcement independent of navigation links. |
| `NFR-SEC-002` | ASP.NET Core Identity password hashing and policy | L4 seed check: `PasswordHash` stored, no plaintext | VERIFIED FOR LESSON SLICE | No plaintext password persistence. |
| `NFR-SEC-003` | Anti-forgery on state-changing forms | Missing-token tests passed | PARTIAL | Category and Organizer-access forms have no missing-token test. |
| `NFR-SEC-004` | User secrets, `.gitignore`, host-provided production settings, least-privilege identities | `git ls-files` sensitive filter → no matches; `artifacts/` ignored. 2026-12-13: production connection string and `ASPNETCORE_ENVIRONMENT` stored in App Service settings only; runtime SQL user `cems_runtime` limited to `db_datareader`/`db_datawriter`; admin login used only for migration; GitHub → Azure via OIDC (no client secret or publish profile); identity `id-cems-github` holds Website Contributor on the Web App only | PARTIAL | SQL firewall reduction to Web App outbound IPs and removal of temporary client rules: pending (OPS control). |
| `NFR-PER-001` | Public browse and Details routes | Approved dataset timing: NOT EXECUTED | PARTIAL | Free F1 has cold starts; not a production SLA. |
| `NFR-PER-002` | Database-composed filtered/paged public query | Code review: filters, `CountAsync`, `OrderBy/ThenBy`, `Skip/Take` before `ToListAsync`; L3 paging tests passed | VERIFIED FOR LESSON SLICE | Page size 10/25/50. |
| `NFR-USA-001`–`NFR-USA-004` | Role navigation, validation feedback, confirmation forms | Local browser observations L4–L8 | PARTIAL | Full actor task matrix in two browsers pending. |
| `NFR-ACC-001`–`NFR-ACC-003` | Semantic Razor labels/headings, status/alert roles, paging controls | L6 keyboard-only check (Tab/Enter) | PARTIAL | Remaining pages and narrow-viewport check pending. |
| `NFR-REL-002`, `NFR-REL-003` | Validation/authorization guards; transactional capacity | Rejected-request snapshot tests and final-seat tests passed | VERIFIED FOR LESSON SLICE | Count never exceeded capacity in tested schedules. |
| `NFR-COM-001`, `NFR-COM-002` | Responsive Razor pages and project-owned CSS | Two browsers and mobile/laptop widths: NOT EXECUTED | PARTIAL | Record browser versions and widths. |
| `AC-011` | Combined quality checks | See NFR rows | PARTIAL | Met only after all corresponding quality checks are observed. |
| `AC-012` | Release artifact and approved deployment | CD run https://github.com/JosmaryR/CampusEvents/actions/runs/49125658918 (attempt #2) 2026-12-13: reusable CI passed; artifact `cems-release-a42d52b46b11288a784cc7159baeced007ac0c60`; Release ZIP SHA-256 `59C9A06DBF99F84A586C69A424F015284CC40A88F70B00B1613C105E6219241B` verified by the deploy job; OIDC login; ZIP deploy to Windows App Service; HTTPS smoke test of `/Events` succeeded. Deployed commit `a42d52b46b11288a784cc7159baeced007ac0c60` (merge of PR #3) | VERIFIED FOR LESSON SLICE | Attempt #1 failed at `azure/login` with AADSTS700213 (repository uses immutable-ID OIDC subject `repo:JosmaryR@186533312/CampusEvents@1492840428:ref:refs/heads/main`); matching federated credential `github-main-ids` added, failed job re-run with the same artifact. Deployment Center automatic OIDC setup failed ("could not verify how GitHub Actions issues OIDC tokens"); identity configured manually per Lesson 10. |
| `AC-013` | Root `README.md`, repository layout, test/database/deployment instructions | README updated with SDK, LocalDB, EF tools, user-secrets keys, migrations, tests, deployment URL, pipelines and manual migration procedure; fresh-clone check: NOT EXECUTED | IMPLEMENTED—UNVERIFIED | Fresh clone/build/test recorded in the demo video. |

## Approved deviations (Lesson 10)

| Item | Lesson baseline | Actual | Reason / approval |
| --- | --- | --- | --- |
| Region | U.S. region for Web App and SQL | Spain Central | Azure for Students policy "Allowed resource deployment regions" limits the subscription to five regions; East US 2, West US 3, North Central US and Canada Central were refused for SQL server creation. |
| Azure SQL tier | Free offer (serverless, auto-pause) | Basic, 5 DTU, 2 GB, LRS backup (~US$4.90/month from student credit) | Free offer returned `ProvisioningDisabled` in Spain Central. Basic approved by the course instructor 2026-12-12. |
| Hostname | `<app>.azurewebsites.net` | `cems-josmary-gpebcrbae6fmf3cg.spaincentral-01.azurewebsites.net` | Azure now issues a secure unique default hostname; workflow smoke test uses repository variable `AZURE_WEBAPP_HOST`. |
| Target framework | `net11.0` | `net10.0` (.NET 10 LTS runtime on App Service) | Course environment SDK 10.0.204; App Service runtime stack .NET 10 (LTS). |

## Lesson 9 evidence summary (2026-12-12)

- Unexpected-error boundary: see `AC-009` row.
- Account rate limiting (`account-post`, 5 POSTs/minute per path + IP): 6th invalid login returned HTTP 429; valid login succeeded after the window. `lockoutOnFailure: false` retained.
- HTTP metadata logging: Method, Path, StatusCode and Duration only; no password, cookie, anti-forgery token or query string.
- Security events: `OrganizerGrant`, `OrganizerRemove`, `AdminEventCancel` (actor ID, target, outcome, trace ID).
- Static assets: `MapStaticAssets` serves CSS (Brotli, SHA-256 ETag, 304 revalidation).
- Dependency audit: no vulnerable packages.
- CI: run 49017210972 passed (79 tests); failure gate PR #2 blocked the Release artifact; `main` protected by `build-test-publish`.
- Application time-zone policy: BLOCKED—POLICY UNDECIDED.

## Lesson 10 evidence summary (2026-12-12 / 2026-12-13)

- Resources (resource group `rg-cems-josmary`, Spain Central): Web App `cems-josmary` (Windows, Free F1, .NET 10), SQL server `cems-sql-josmary`, database `cemsdb` (Basic).
- Migration: idempotent script generated to `artifacts/cems-idempotent.sql` (not committed) and reviewed; `dotnet ef database update -- --environment Production` applied all four migrations with the administrator login from the operator workstation (temporary client firewall rule).
- Runtime identity: contained user `cems_runtime` with `db_datareader`, `db_datawriter`.
- App Service settings: `ASPNETCORE_ENVIRONMENT=Production`; connection string `DefaultConnection` (type SQLAzure) using `cems_runtime`.
- CI/CD: `cems-ci.yml` now writes and uploads `cems-release.sha256`; `cems-deploy-azure.yml` calls the reusable CI, verifies the checksum, logs in with OIDC and deploys only from `main`. PR #3 CI passed; CD run 49125658918 succeeded (see `AC-012`).
- Pending: deployed UC-001–UC-008 walkthrough (demo video), SQL firewall reduction, fresh-clone check.

## Evidence context

Date: 2026-12-13 | Environment: Windows Development machine with LocalDB; GitHub Actions `windows-2025` (CI) and `ubuntu-latest` (deploy) runners; Azure App Service and Azure SQL (Spain Central) | Procedure: `dotnet build`, `dotnet test`, local browser/DevTools, Azure portal Query editor, CI/CD runs | Commit references: Lesson 9 `121f68e`; Lesson 10 merge `a42d52b`.