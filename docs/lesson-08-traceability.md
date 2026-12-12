# Lesson 08 — SRS Traceability Matrix Update with Evidence

| Requirement / Reference | Implementation / Artifact | Verification / Evidence | Status | Notes |
| --- | --- | --- | --- | --- |
| `UC-006`, `FR-REG-009`, `FR-REG-010` | Registration projection, authorized Event lookup, read-only Razor view | `OrganizerOversight_OwnerForeignAndDualRoleScopesAreEnforced` passed; manual owner view (Prueba1 listed, count 1, remaining 0); executed 2026-12-12 | VERIFIED FOR LESSON SLICE | Includes SRS exception for Organizer+Administrator. |
| `FR-ADM-001`, `BR-AUT-003`, `BR-AUT-004` | Three Administrator-protected controller classes | `AdminRoutes_RequireAdministrator` (4 cases) passed; manual Participant `/Admin` → Access denied; executed 2026-12-12 | VERIFIED FOR LESSON SLICE | Verify authorization with real HTTP role/anonymous requests. |
| `FR-ADM-002`, `UC-007` | Existing-user Organizer grant/remove commands | `OrganizerRole_GrantAndRemoveChangeMembershipOnly` passed; manual grant/remove for Prueba1 with fresh sign-in; executed 2026-12-12 | VERIFIED FOR LESSON SLICE | Only Organizer role changes. |
| `FR-ADM-003`, `UC-008` | All-Event Administrator query and complete Razor view | Manual browser: all owners/statuses listed (9 Events, page size 10); executed 2026-12-12 | PARTIAL | Paging tests `AdminEvents_EmptyAndFirstPageBoundaries_AreExplicit` and `AdminEvents_PaginatesAcrossAllOwnersAndStatuses_WithStablePageState` listed in the lesson inventory but their code was not provided in the lesson material: Not executed. |
| `FR-ADM-004`, `FR-EVT-010`, `UC-008` | Cross-owner cancellation POST with `TimeProvider` | `AdminCancel_FuturePublishedOtherOwnersEvent_RetainsOrganizerId`, `AdminCancel_MissingAntiforgeryTokenIsRejected`, `AdminCancel_RejectsInvalidStateAndTime` (4 cases) passed; manual cancellation; executed 2026-12-12 | VERIFIED FOR LESSON SLICE | Exact-start boundary retained. |
| `FR-ADM-005`, `FR-ADM-006`, `BR-CAT-001` | Category forms, controller pre-check, explicit collation and unique index migration | Preflight queries returned 0 rows; migration `EnforceCategoryNameUniqueness` reviewed and applied; `Categories_CaseVariantNamesConflict` and `CategoryDatabase_UniqueIndexRejectsCaseVariants` passed; manual Music / music club / Music Club; executed 2026-12-12 | VERIFIED FOR LESSON SLICE | Migration must be inspected/applied to target database. |
| `FR-ADM-007`, `BR-CAT-002` | Confirmation GET, guarded POST, inherited Restrict foreign key | `CategoryDelete_ReferencedRefusedAndUnusedSucceeds` passed; manual Social refused, Music Club deleted; executed 2026-12-12 | VERIFIED FOR LESSON SLICE | SQL Server FK is final relational backstop. |
| `FR-ACC-006`, `AC-006`, `AC-007` | Participant and Organizer protection retained; Administrator operations added | Cross-role HTTP tests passed; `RegistrationLinks_ReflectIndependentRolesAndOwnerScope` not provided in lesson material: Not executed | PARTIAL | Prior evidence must be reconciled before final project-wide status. |
| `AC-005`, `AC-009`, `AC-010` | Database constraints, controlled refusals, new/retained tests | Cumulative suite: 79 passed, 0 failed; executed 2026-12-12 | PARTIAL | Record observed outcomes for critical business, integrity, and access-control cases. |

## Evidence

**Execution date:** 2026-12-12
**Environment:** Windows, .NET 10, SQL Server LocalDB `(localdb)\MSSQLLocalDB`, isolated GUID-named migrated test databases; fixed test clock 2026-04-15 12:00 (UTC−04).

**Schema**

- Preflight duplicate/length queries on `dbo.Categories`: 0 rows each.
- Migration `EnforceCategoryNameUniqueness`: `Categories.Name` → `nvarchar(100)`, collation `SQL_Latin1_General_CP1_CI_AS`, unique index `IX_Categories_Name`; `Down()` reverses both. Events, Registrations and Identity tables untouched.

**Automated verification**

- `dotnet build .\CampusEvents.slnx --no-restore` — Build succeeded.
- `dotnet test` — total: 79, failed: 0, succeeded: 79, skipped: 0.
  - New Lesson 8 cases (15): 7 `[Fact]` + `AdminRoutes_RequireAdministrator` (4) + `AdminCancel_RejectsInvalidStateAndTime` (4).
  - Retained Lesson 1–7 cases: 64 passed.
- **Pending:** `RegistrationLinks_ReflectIndependentRolesAndOwnerScope`, `AdminEvents_EmptyAndFirstPageBoundaries_AreExplicit`, `AdminEvents_PaginatesAcrossAllOwnersAndStatuses_WithStablePageState` are listed in the lesson's test inventory as "supplied with the updated Lesson 8 codebase", but that code was not found in the lesson document (v2.4.0 or v2.3.4), GitHub, or Blackboard. Not executed.

**Manual verification (Development, browser)**

- Organizer: View Registrations on "Future event 2" → Prueba1 listed with email and timestamp; Capacity 1, current 1, remaining 0.
- Administrator: Administration visible; Event Oversight listed 9 Events across owners/statuses; "Future event 2 was cancelled by an Administrator."
- Administrator granted Organizer to Prueba1 → Prueba1 saw Organizer Events after sign-in; removed → link gone after sign-in.
- Participant (Prueba1) `/Admin` → Access denied.
- Categories: created Music; "music club" rejected as duplicate; renamed to Music Club; Social (in use) delete refused with no delete button; Music Club deleted.