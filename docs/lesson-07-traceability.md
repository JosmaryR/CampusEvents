# Lesson 07 — SRS Traceability Matrix Update with Evidence

| Requirement / Reference | Implementation / Artifact | Verification / Evidence | Status | Notes |
| --- | --- | --- | --- | --- |
| `UC-003`; `FR-REG-001`–`FR-REG-005`; `BR-REG-001`–`BR-REG-004` | `Registration`, `RegistrationService`, protected Register POST, SQL Server indexes/transaction | Relational outcomes, successful and rejected HTTP POSTs, SQL rows; executed 2026-12-11 | VERIFIED FOR LESSON SLICE | Capacity and final-seat claims require observed relational evidence |
| `UC-004`; `FR-REG-006`–`FR-REG-008`; `BR-REG-005`–`BR-REG-006` | Mine, owner-scoped Cancel, derived counts | HTTP ownership test, cancellation browser/SQL checks; executed 2026-12-11 | VERIFIED FOR LESSON SLICE | Verify exact-start and Cancelled Event scenarios |
| `FR-SRH-004`; `FR-SRH-008` | Details view model and persisted counts; retained Cancelled visibility | Direct and HTTP Details tests, manual UI; executed 2026-12-11 | VERIFIED FOR LESSON SLICE | Keep public Catalog predicates and 10/25/50 paging unchanged |
| `FR-EVT-011`; `BR-EVT-008` | Transactional Draft Delete POST and Registration existence check | HTTP anomalous Draft test; executed 2026-12-11 | VERIFIED FOR LESSON SLICE | Retain ownership and Draft status guard |
| `FR-EVT-004`; `FR-EVT-006`; `BR-EVT-009` | Owned Edit transaction and current Registration count floor | Published Capacity floor, ordered and competing Register/Edit HTTP tests; executed 2026-12-11 | VERIFIED FOR LESSON SLICE | Revalidate previously inherited Edit behavior |
| `NFR-REL-001`–`NFR-REL-003`; `AC-005`; `AC-009` | SQL Server persistence, constraints, coordinated writers, controlled rejections | Relational and contention procedures; executed 2026-12-11 | PARTIAL | Check successful, rejected, and competing writes against the persisted invariant |
| `AC-004` | Participant Register, Mine, Cancel | End-to-end browser and database scenarios; executed 2026-12-11 | VERIFIED FOR LESSON SLICE | Lesson-slice registration flow needs real evidence |
| `AC-010` | Existing cumulative test suite plus added registration tests | Full suite and independent discovery output; executed 2026-12-11 | PARTIAL | Record cumulative critical behavior and authorization cases from the actual runner |
| `FR-ACC-006` | Participant/Organizer authorization retained | Prior tests plus new role/ownership scenarios; executed 2026-12-11 | PARTIAL | Current scope covers Participant and Organizer operations; full acceptance includes Administrator scope |

## Evidence

**Execution date:** 2026-12-11
**Environment:** Windows, .NET 10, SQL Server LocalDB `(localdb)\MSSQLLocalDB`, isolated GUID-named migrated test databases; fixed test clock 2026-04-15 12:00 (UTC−04).

**Schema**

- Migration `AddParticipantRegistrations` reviewed and applied: `Registrations` table (`Id`, `UserId`, `EventId`, `CreatedAt`), FKs to `AspNetUsers` and `Events` with `Restrict`, index `IX_Registrations_EventId`, unique index `IX_Registrations_UserId_EventId`. Existing Events and Identity tables preserved.

**Automated verification**

- `dotnet build .\CampusEvents.slnx --no-restore` — Build succeeded.
- `dotnet test` — total: 64, failed: 0, succeeded: 64, skipped: 0.
  - `RegistrationServiceTests`: `DraftEvent_IsUnavailable`, `SameUser_CannotRegisterTwice`, `CompetingRequests_ForLastSeat_OnlyOnePersists` (3 passed).
  - `EventsControllerTests`: `Details_PublishedEvent_ProvidesCurrentAvailabilityModel` (passed) plus retained catalog tests.
  - `OrganizerEventHttpTests` new: Register valid / Draft / auth+antiforgery, own cancellation scope, Published capacity floor, Draft delete with Registration, ordered Register/Edit (2 cases), competing Register/Edit (9 passed).
  - Retained Lesson 1–6 tests passed.

**Manual verification (Development, browser)**

- Organizer created and published a future Event with Capacity 2.
- Participant (prueba1) Details: Current registrations 0, Remaining capacity 2 → Register → "Success: Registration confirmed.", counts 1 / 1.
- My Registrations listed the Event; Cancel My Registration → success message; Details count returned to 0.
- Organizer Edit capacity validation still enforced.