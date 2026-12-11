# CEMS — Working Traceability Evidence

## Lesson 1

| Requirement / Reference | Implementation / Artifact | Verification / Evidence | Status | Notes |
| --- | --- | --- | --- | --- |
| SRS §3.1‑3.2 | `Program.cs`, MVC project, `wwwroot/css/site.css`, `tests/CampusEvents.Tests`, Git repository | 2026-12-11: `dotnet build` succeeded; `dotnet test` 1 passed, 0 failed | **PARTIAL** | MVC architecture contributes to the broader design constraints; record remaining SRS work |
| SRS §9.2 | `GET /Events` → controller → Razor → HTML | 2026-12-11: Network panel `/Events` → 200, document (HTML); `/Events/NoSuchAction` → 404 | **VERIFIED** | Update to `VERIFIED` when the relevant HTML response has been observed |

## Lesson 2

| Requirement / Reference | Implementation / Artifact | Verification / Evidence | Status | Notes |
| --- | --- | --- | --- | --- |
| UC-001 | `EventsController.Index`, `Details`; Events Razor Views | 2026-12-11: catalog and Details browser scenarios observed | PARTIAL | Public catalog and Details retrieval are implemented. Remaining acceptance behavior: search, Category filtering, pagination, and registration availability. |
| FR-SRH-001 / BR-EVT-005 | `EventsController.Index`; `Views/Events/Index.cshtml` | 2026-12-11: `Index_ReturnsPublishedUpcomingEventsInChronologicalOrder` passed (LocalDB); browser shows only Library Research Night and Career Networking Lunch | VERIFIED | The public catalog query uses the Published/upcoming predicate. |
| FR-SRH-002 | `EventsController.Index` | 2026-12-11: ordering assertion passed; visible order matches start time | VERIFIED | chronological order and ID tie-breaker are implemented. |
| FR-SRH-003 | `EventsController.Details`; `Views/Events/Details.cshtml` | 2026-12-11: `/Events/Details/1` and `/2` render; `Details_DraftOrMissing_ReturnsEventNotFoundWith404` passed; `/Events/Details/3` (Draft) and `/999999` → 404 | VERIFIED | Details and controlled missing-resource response are implemented. |
| FR-SRH-004 | `Views/Events/Details.cshtml` | 2026-12-11: title, description, status, Category, location, start, end, Organizer and configured capacity displayed | PARTIAL | Current availability requires the active-registration count. |
| FR-SRH-008 | Published-only `Details` query | Direct-link Cancelled Event scenario | DEFERRED | Remaining acceptance behavior: direct Details access to previously Published Cancelled Events with their cancelled status visible. |
| BR-EVT-001 / BR-EVT-003 / BR-EVT-004 | `ApplicationDbContext`; `InitialCemsCatalog` migration | 2026-12-11: migration inspected (`CK_Events_StartBeforeEnd`, `CK_Events_CapacityPositive`, FK to Categories) | IMPLEMENTED—UNVERIFIED | Date, capacity, and Category constraints are mapped in the initial migration. |
| BR-CAT-001 | Category relational mapping | Category-name uniqueness scenario | DEFERRED | Remaining acceptance behavior: case-insensitive Category-name uniqueness. |
| BR-CAT-002 | Event–Category restricted-delete mapping | 2026-12-11: migration FK inspected (`ReferentialAction.Restrict`) | IMPLEMENTED—UNVERIFIED | Restricted Category deletion is configured. |
| NFR-SEC-004–005 / NFR-ACC-002–003 / NFR-COM-002 | Configuration and 404 handling; `Views/Events`; `wwwroot/css/site.css` | 2026-12-11: connection string in User Secrets; 404 page without stack trace; narrow-viewport check | PARTIAL | Security, accessibility, and responsive behavior require environment-specific observations. |
| NFR-PER-001–002 | Composed public query in `EventsController.Index` | 2026-12-11: `Database.Command` log shows `WHERE [Status] = 1 AND [StartDateTime] > @now ORDER BY [StartDateTime], [Id]` | PARTIAL | eligibility is evaluated in SQL, but result count remains unbounded in this lesson. |
| AC-001 / AC-005 / AC-008–011 / AC-013 | Relational models, queries, migrations, tests, and setup workflow | 2026-12-11: migration applied, restart keeps data, `dotnet test` 2 passed, browser checks | PARTIAL | Record requirements individually as their related workflows and checks are completed. |