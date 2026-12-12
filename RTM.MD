# Project 1 — CEMS Requirement Traceability Matrix (RTM)

Final consolidated SRS traceability and acceptance evidence for the Campus Events Management System.
Per-lesson records with their original dates are preserved in `docs/` (`traceability.md`, `lesson-03-traceability.md` … `lesson-08-traceability.md`).
Operational controls are tracked separately in `docs/Production-Readiness.md`.

## Requirement status legend

- PLANNED: requirement-related implementation is scheduled.
- DEFERRED: requirement-related work has an explicit approved deferral.
- PARTIAL: only part of the required scope is complete or supported by observed results.
- IMPLEMENTED—UNVERIFIED: implementation exists; the relevant observed check is outstanding.
- VERIFIED FOR LESSON SLICE: a bounded behavior has been observed successfully.
- FAILED: an executed check did not meet its expected result.

"Local" evidence was observed on the Development machine (Windows, .NET SDK 10.0.204, LocalDB 17.0.1165.4). Deployed (live URL) verification belongs to Lesson 10.

## Requirement and acceptance records

| Requirement / Reference | Implementation / Artifact | Verification / Evidence | Status | Notes |
| --- | --- | --- | --- | --- |
| `UC-001`, `FR-SRH-001`–`FR-SRH-009`, `AC-001` | Public `EventsController.Index/Details`, `EventSearchViewModel`, Index/Details Razor, SQL query | Lessons 1–3 catalog tests (search, Category, 10/25/50 paging, invalid page size 400, Draft/missing Details 404) passed in cumulative suite 2026-12-12; local browser checks L2–L3; live browse: NOT EXECUTED | PARTIAL | Local behavior verified; deployed checks pending Lesson 10. `Index_PageNumber_NormalizesAgainstFilteredMatches` and `Index_NoPublicMatches_NormalizesPageAndReturnsEmptyState` were removed by the Lesson 5 "complete" test file: NOT EXECUTED. |
| `UC-002`, `FR-ACC-001`–`FR-ACC-007`, `AC-002` | Identity `AccountController`, Register/Login/POST Logout, cookie configuration | `AuthenticationHttpTests` (8) passed 2026-12-12; local browser L4 (registration, duplicate email, generic invalid login, protected route, logout, role labels); live login: NOT EXECUTED | PARTIAL | Generic "Invalid login attempt."; local return URL only. Deployed checks pending Lesson 10. |
| `UC-005`, `FR-EVT-001`–`FR-EVT-011`, `BR-EVT-001`–`BR-EVT-010`, `AC-003` | Event forms, owner-scoped actions, Publish/Cancel/Delete/Edit, `EventWriteLock` (L9) | Organizer lifecycle HTTP tests (L5–L7) passed 2026-12-12; local browser L5–L6; deployed: NOT EXECUTED | PARTIAL | Lesson 9 moved Publish, Organizer Cancel and Admin Cancel under the shared Event-row lock. Forced Edit/Publish/Cancel interleaving tests: NOT EXECUTED (code not provided in lesson material). |
| `UC-003`, `UC-004`, `FR-REG-001`–`FR-REG-008`, `AC-004` | `RegistrationService`, `RegistrationsController`, My Registrations | `RegistrationServiceTests` (3) and Registration HTTP tests passed 2026-12-12; local browser L7 (register, counts, cancel, released capacity); live: NOT EXECUTED | PARTIAL | Lesson 9: participant Cancel now locks the Event row before the time/ownership check. Deployed checks pending Lesson 10. |
| `BR-REG-002`–`BR-REG-004`, `BR-EVT-009`, `BR-CAT-001`–`BR-CAT-002`, `AC-005` | SQL Server constraints, Registration transaction, Category migration and guard | `CompetingRequests_ForLastSeat_OnlyOnePersists`, `RegisterAndCapacityEdit_*` (3), `CategoryDatabase_UniqueIndexRejectsCaseVariants`, `CategoryDelete_ReferencedRefusedAndUnusedSucceeds` passed 2026-12-12 | VERIFIED FOR LESSON SLICE | Manual two-session SQL lock observation (L7): NOT EXECUTED. |
| `UC-006`, `FR-REG-009`, `FR-REG-010`, `AC-006` | Organizer Registrations view, authorized Event-first query | `OrganizerOversight_OwnerForeignAndDualRoleScopesAreEnforced` passed; local browser L8 (Prueba1 listed, count/remaining); live: NOT EXECUTED | PARTIAL | `RegistrationLinks_ReflectIndependentRolesAndOwnerScope` listed in L8/L9 inventories but its code was not provided: NOT EXECUTED. |
| `UC-007`, `UC-008`, `FR-ADM-001`–`FR-ADM-007`, `AC-007` | `AdminController`, `AdminUsersController`, `AdminCategoriesController` | L8 admin tests (15 cases) passed 2026-12-12; local browser L8 (cross-owner cancel, grant/remove, Category create/edit/delete); live: NOT EXECUTED | PARTIAL | `AdminEvents_EmptyAndFirstPageBoundaries_AreExplicit` and `AdminEvents_PaginatesAcrossAllOwnersAndStatuses_WithStablePageState` not provided in lesson material: NOT EXECUTED. |
| `NFR-REL-001`, `AC-008` | EF Core persisted state and migration history | L2: data persisted across application restart without duplicates; migrations `InitialCemsCatalog`, `AddIdentityAuthentication`, `AddParticipantRegistrations`, `EnforceCategoryNameUniqueness` applied; deployed persistence: NOT EXECUTED | PARTIAL | Deployed restart/redeploy persistence pending Lesson 10. |
| SRS §11, `NFR-SEC-005`, `AC-009` | Controlled refusals; shared `Error.cshtml`; `HomeController.Error` (HTTP 500, no-store) | 2026-12-12 local Production run with temporary fault in `HomeController.Index`: HTTP 500, generic "Something went wrong", Reference ID, no exception text/stack/SQL/paths; `/Home/Error` direct → 500; fault removed and diff verified; negative HTTP tests passed | VERIFIED FOR LESSON SLICE | Isolated database-outage scenario: NOT EXECUTED. |
| `AC-010` | `tests/CampusEvents.Tests/` cumulative critical tests | Local `dotnet test` 2026-12-12: 79 discovered, 79 passed. GitHub Actions CI run #1 (PR #1, https://github.com/JosmaryR/CampusEvents/actions/runs/49017210972): 79 passed, 0 failed, 0 skipped, Windows runner with SQL Server LocalDB | VERIFIED FOR LESSON SLICE | Failure gate verified 2026-12-12 (PR #2, deliberate assertion change on disposable branch): 1 failed, 78 passed; Release publish/package/upload skipped; PR closed without merge. Branch protection on `main` requires `build-test-publish`. Lesson 9 new tests (interleavings, rate limit, HTTP-log redaction, security events) were described without code: NOT EXECUTED. `SeedAsync_IsIdempotent...` (L2) and `CancelledEvent_IsUnavailable` (L7 exercise) not present: NOT EXECUTED. |
| `NFR-SEC-001` | Role and owner guards on protected endpoints | Direct HTTP role/owner tests (L5–L8) passed; manual Access Denied checks | VERIFIED FOR LESSON SLICE | Server enforcement independent of navigation links. |
| `NFR-SEC-002` | ASP.NET Core Identity password hashing and policy | L4 seed check: `PasswordHash` stored, no plaintext; password policy (8 chars, digit, upper, lower) in `Program.cs` | VERIFIED FOR LESSON SLICE | No plaintext password persistence. |
| `NFR-SEC-003` | Anti-forgery on state-changing forms | Missing-token tests passed: `LifecyclePosts_RequireRoleAndAntiforgery` (4), `Register_RequiresAuthenticationAndAntiforgery`, `AdminCancel_MissingAntiforgeryTokenIsRejected` | PARTIAL | Category and Organizer-access forms carry `asp-antiforgery` and `[ValidateAntiForgeryToken]` (code review) but have no missing-token test. |
| `NFR-SEC-004` | User secrets, `.gitignore`, host-provided production settings | 2026-12-12: `git ls-files` filtered for secret/.mdf/.ldf/.bak/.env/artifacts/publish → no matches; `artifacts/` ignored (`.gitignore:66`) | PARTIAL | Host secret store review pending Lesson 10. |
| `NFR-PER-001` | Public browse and Details routes | Approved dataset (500 Events / 2,000 Registrations) timing: NOT EXECUTED | PARTIAL | Approximately two seconds target; pending approved environment. |
| `NFR-PER-002` | Database-composed filtered/paged public query | Code review: filters, `CountAsync`, `OrderBy/ThenBy`, `Skip/Take` before `ToListAsync`; L3 paging tests passed | VERIFIED FOR LESSON SLICE | Page size 10/25/50; Category eagerly loaded for the page only. |
| `NFR-USA-001`–`NFR-USA-004` | Role navigation, validation feedback, confirmation forms | Local browser observations L4–L8 | PARTIAL | Full actor task matrix in two browsers pending. |
| `NFR-ACC-001`–`NFR-ACC-003` | Semantic Razor labels/headings, status/alert roles, paging controls | L6 keyboard-only check (Tab/Enter) on Manage and Delete | PARTIAL | Remaining pages and narrow-viewport check pending. |
| `NFR-REL-002`, `NFR-REL-003` | Validation/authorization guards; transactional capacity | Rejected-request snapshot tests and final-seat tests passed 2026-12-12 | VERIFIED FOR LESSON SLICE | Count never exceeded capacity in tested schedules. |
| `NFR-COM-001`, `NFR-COM-002` | Responsive Razor pages and project-owned CSS | Two browsers and mobile/laptop widths: NOT EXECUTED | PARTIAL | Record browser versions and widths. |
| `AC-011` | Combined security, usability, accessibility, reliability, compatibility checks | See NFR rows | PARTIAL | Met only after all corresponding quality checks are observed. |
| `AC-012` | Release artifact and approved deployment | Local Release rehearsal 2026-12-12 (`CampusEvents-Release.tar` SHA-256 `cffdd3c49816b6a7839acda9e6daf0693c84ce6f84aa6f4fa212ddfc8f275355`, uncommitted changes on `8b92090`). Official CI artifact: run 49017210972, build commit `e66c79e167f065130e2c32c84157c476af11b76b` (PR #1 merge ref for Lesson 9 commit `121f68e`), `cems-release.zip` SHA-256 `CB21D969A504883BFF2ED5BCF7D61A9F3745F89CA863DFAA737992E9449BCA2F`; live URL, migration and smoke checks: NOT EXECUTED | PARTIAL | Deployment in Lesson 10. CI annotation: `upload-artifact@v4` runs on deprecated Node.js 20 (warning only). |
| `AC-013` | Root `README.md`, repository layout, test/database instructions | README updated 2026-12-12 with SDK, TargetFramework, LocalDB, EF tools, user-secrets keys, migrations and test commands; fresh-clone check: NOT EXECUTED | IMPLEMENTED—UNVERIFIED | Deployment URL to be added in Lesson 10. |

## Lesson 9 evidence summary (2026-12-12)

- Unexpected-error boundary: see `AC-009` row.
- Account rate limiting (`account-post`, 5 POSTs/minute per path + IP, lab values): 6th invalid login returned HTTP 429 "Too many attempts. Please try again later."; valid login succeeded after the window. `lockoutOnFailure: false` retained (decision recorded in `docs/Production-Readiness.md`).
- HTTP metadata logging: console entries showed Method, Path, StatusCode (200, 302, 429, 500) and Duration; no password, cookie, anti-forgery token or query string.
- Security events: structured `ILogger` events `OrganizerGrant`, `OrganizerRemove`, `AdminEventCancel` (actor ID, target, outcome, trace ID).
- Static assets: `UseStaticFiles()` removed so `MapStaticAssets` serves CSS; Release output: `Content-Encoding: br`, 1563 bytes (8821 uncompressed), SHA-256 ETag, `Cache-Control: no-cache`, 304 revalidation.
- Dependency audit: no vulnerable packages (direct and transitive) in either project.
- CI: run 49017210972 passed (79 tests); failure gate PR #2 blocked the Release artifact; `main` protected by required status check `build-test-publish`.
- Application time-zone policy: BLOCKED—POLICY UNDECIDED.

## Evidence context

Date: 2026-12-12 | Environment / dataset: Windows Development machine, LocalDB `MSSQLLocalDB`, isolated test databases and disposable `CemsL9Err`; GitHub Actions `windows-2025` runner | Procedure: `dotnet build`, `dotnet test`, local browser and DevTools observations, local Production/Release runs, CI pull-request runs | Observed outcome: as recorded per row | Commit / repository reference: Lesson 9 commit `121f68e` (branch `lesson-09`, PR #1).