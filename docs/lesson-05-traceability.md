# Lesson 05 — SRS Traceability Matrix Update with Evidence

| Requirement / Reference | Implementation / Artifact | Verification / Evidence | Status | Notes |
| --- | --- | --- | --- | --- |
| `UC-005`, `FR-EVT-001–003` | `EventsController.Create`, `EventInputModel`, `Create.cshtml` | Create POST/Manage GET; persisted owner, Draft status, and created timestamp | `PARTIAL` | Draft creation and server-assigned ownership implemented; additional UC-005 management behavior remains tracked |
| `FR-EVT-005`, `BR-AUT-002` | `Manage`, `Manage.cshtml` | Unauthorized requests denied; owned list excludes foreign Events | `IMPLEMENTED—UNVERIFIED` | Owner-scoped query and role restriction |
| `FR-EVT-004`, `BR-EVT-001`, `BR-EVT-003–004` | `EventInputModel`, Category lookup, Create/Edit POST | Rejected required/whitespace, chronology, capacity and Category inputs; unchanged Event rows | `PARTIAL` | Field, time, capacity, and Category validation implemented for Draft Create/Edit |
| `FR-EVT-006`, `BR-AUT-004` | Edit GET/POST with ownership and Draft predicates | Owned Draft edit persists approved fields; foreign/Published/Cancelled GET/POST leave rows unchanged | `PARTIAL` | Owned-Draft Edit implemented; the wider FR-EVT-006 lifecycle scope remains tracked |
| `NFR-SEC-003`, `NFR-REL-001–002` | Antiforgery, guarded assignments and save | Tokenless POST rejected; valid write persists; rejected mutations leave rows unchanged | `IMPLEMENTED—UNVERIFIED` | Cross-feature security and reliability remain continuing obligations |
| `NFR-USA-002`, `NFR-ACC-001–003`, `NFR-COM-002` | Organizer Razor views and stylesheet | Keyboard focus, responsive layouts, labels, error feedback, and retained input values | `IMPLEMENTED—UNVERIFIED` | Accessible form recovery |
| `FR-SRH-009`, `FR-ACC-001–007`, `AC-010` | Inherited catalog, Identity and cumulative test suite | Search/pagination and authentication regression outcomes | `PARTIAL` | Retained catalog and account contracts |

## Evidence

**Execution date:** 2026-12-11

**Automated verification**

- `dotnet build .\CampusEvents.slnx --no-restore` — Build succeeded.
- `dotnet test` — total: 31, failed: 0, succeeded: 31, skipped: 0.
  - `EventsControllerTests`: 9 passed
  - `EventsHttpTests`: 3 passed
  - `AuthenticationHttpTests`: 8 passed
  - `OrganizerEventHttpTests`: 11 passed

**Manual verification (Development, browser)**

- Participant account requesting `/Events/Manage` → Access denied.
- Organizer account → Manage lists only owned Events; Edit appears only on the Draft.
- Create with End before Start → form redisplayed with the date-order error and the entered values retained.
- Valid Create → new Event saved as Draft and owned by the signed-in Organizer.
- Edit of an owned Draft → changes saved.
- Regression: Register, Login, generic invalid login, POST-only Logout, `/Participant` protection, and role labels still work.