# Lesson 06 — SRS Traceability Matrix Update with Evidence

| Requirement / Reference | Implementation / Artifact | Verification / Evidence | Status | Notes |
| --- | --- | --- | --- | --- |
| `UC-005`, `FR-EVT-007`, `BR-EVT-002` | `EventsController.Publish`, Manage POST form, injected clock | Publish success, status mismatch, exact/past start, own/foreign ID tests; SQL snapshots | VERIFIED FOR LESSON SLICE | Verify actual current-state eligibility and persisted transition |
| `FR-EVT-008`, `BR-EVT-005`, `FR-SRH-001–002`, `FR-SRH-009` | Inherited Index `search/categoryId/page/pageSize` query | Search/filter/page-size tests before/after Publish and Cancel; browser records | VERIFIED FOR LESSON SLICE | Preserve 10/25/50 page-size behavior and deterministic ordering |
| `FR-EVT-009`, `BR-EVT-006` | `EventsController.Cancel`, Manage POST form | Cancel success, repeated request, exact/past start, ownership tests | VERIFIED FOR LESSON SLICE | Must compare saved row before/after each refusal |
| `FR-EVT-010`, `FR-SRH-008`, `BR-EVT-007` | Persisted Cancelled state; Details accepts Published/Cancelled only | Direct link HTTP 200, visible cancellation notice, catalog exclusion, republish refusal | VERIFIED FOR LESSON SLICE | Cancelled is terminal; Draft Details returns 404 |
| `FR-EVT-011`, `BR-EVT-008` | Delete confirmation GET; guarded `DeleteConfirmed` POST | GET-no-write, valid Draft POST, wrong-state and foreign-ID checks | PARTIAL | Requires a current-Registration count check |
| `FR-EVT-004`, `FR-EVT-006`, `BR-EVT-009–010` | Draft/Published Edit GET/POST; original input/Category validation; Cancelled rejection | Valid Published update, forged fields, invalid Category, Cancelled Edit tests | PARTIAL | Requires an authoritative current-Registration count and capacity floor |
| `FR-EVT-005`, `FR-ACC-006`, `BR-AUT-001–002`, `BR-AUT-004` | Owned Manage and per-action role/ownership checks | Real HTTP auth, ownership and direct POST tests | PARTIAL | This implementation secures the Organizer endpoints; the SRS also covers Participant and Administrator endpoints |
| `NFR-SEC-001`, `NFR-SEC-003` | Role and owner guards; POST antiforgery | Missing-token, anonymous, non-Organizer, forged-ID requests | VERIFIED FOR LESSON SLICE | Confirm checks remain server-enforced even without UI control |
| `NFR-USA-003–004`, `NFR-ACC-001–003` | Confirmation View; error/status messages; semantic controls and CSS | Keyboard, focus, viewport, accessibility and feedback observations | VERIFIED FOR LESSON SLICE | Record focus order, announcement behavior, and clarity of destructive controls |
| `NFR-REL-001–002`, `AC-003`, `AC-005`, `AC-009–010` | Guarded mutations, persisted Event entity, cumulative test suite | Test output, SQL row comparisons, manual browser observations | PARTIAL | Lifecycle checks address one authorization-sensitive workflow; the SRS also requires registration/capacity coverage |

## Evidence

**Execution date:** 2026-12-11
**Environment:** Windows, .NET 10, SQL Server LocalDB `(localdb)\MSSQLLocalDB`, isolated GUID-named test databases; fixed test clock 2026-04-15 12:00 (UTC−04).

**Automated verification**

- `dotnet build .\CampusEvents.slnx --no-restore` — Build succeeded.
- `dotnet test` — total: 51, failed: 0, succeeded: 51, skipped: 0.
  - New lifecycle cases: Publish (1 + 4), Cancel (4), Delete (1 + 3), Published Edit (1), Cancelled Edit (1), Role/Antiforgery (4), Foreign owner (2).
  - Updated: `Edit_ForeignOrIneligibleEvent_DoesNotMutate` (2 cases: foreign → 404; cancelled → redirect to Manage).
  - Retained: catalog, Details, pagination, Identity and Lesson 5 Organizer tests.

**Manual verification (Development, browser, `organizer@campus.local`)**

- Future Draft "Future" → Publish → "Success: Future was published."; status Published.
- Published "Future" → Cancel Event → status Cancelled; removed from `/Events`.
- `/Events/Details/{id}` for the Cancelled Event → page shows "This Event has been cancelled."
- Past Draft (Event1Prueba2) shows no Publish control.
- Delete Draft → confirmation page with warning, "Permanently Delete Draft" and "Keep Event"; Keep Event preserved the Draft; confirmed deletion removed it.
- Published Edit saved changes and kept Published status.
- Keyboard-only check (Tab/Enter) on `/Events/Manage` and `/Events/Delete/{id}`: every link and button receives visible focus and activates with Enter.