# CEMS Lesson 3 — Working Traceability Evidence

| Requirement / Reference | Implementation / Artifact | Verification / Evidence | Status | Notes |
| --- | --- | --- | --- | --- |
| UC-001 | Events Index and retained Details | 2026-12-11: browser catalog, search, filter, paging and Details scenarios observed | PARTIAL | Registration availability and Cancelled Details remain open |
| FR-SRH-001–002 | EventsController.Index | 2026-12-11: `Index_ReturnsPublishedUpcomingEventsInChronologicalOrder` passed (LocalDB) | VERIFIED FOR LESSON SLICE | Retained baseline; record regression output |
| FR-SRH-003 | Details action and View | 2026-12-11: `Details_DraftOrMissing_ReturnsEventNotFoundWith404` passed; Details links work in browser | VERIFIED FOR LESSON SLICE | Retained behavior requires observed evidence |
| FR-SRH-004 / FR-SRH-008 | Details scope | Availability and Cancelled direct-link behavior pending | PARTIAL | Complete availability calculations and previously Published Cancelled-event Details visibility |
| FR-SRH-005–006 | Index predicates and GET form | 2026-12-11: `Index_SearchAndCategory_ReturnsOnlyMatchingPublicEvents` passed; browser search `Library`, `Student Center`, Category Academic/Social | VERIFIED FOR LESSON SLICE | Confirm intersection and public eligibility |
| FR-SRH-007 | Index empty state | 2026-12-11: `Index_NoPublicMatches_NormalizesPageAndReturnsEmptyState` passed; `/Events?search=unlikely-no-match` → 200 with no-results message | VERIFIED FOR LESSON SLICE | Record response and visible message |
| FR-SRH-009 | Count, bounds, and navigation | 2026-12-11: pagination tests (10/25/50) passed; 54-event practice dataset: First/Previous/Next/Last, ranges and retained criteria observed | VERIFIED FOR LESSON SLICE | Record range, links, and carried criteria |
| SRS §11 | Page normalization | 2026-12-11: page-number normalization tests and HTTP `page=abc` test passed; `page=0/-3/abc/999` observed in browser | VERIFIED FOR LESSON SLICE | Verify first, last, and empty page policies |
| NFR-PER-002 | Database query | 2026-12-11: `Database.Command` log shows filtering, ordering, OFFSET/FETCH in SQL | PARTIAL | No measured performance evidence yet |
| NFR-ACC-001–003 / NFR-COM-002 | Razor and site.css | 2026-12-11: keyboard navigation and narrow-viewport layout observed | PARTIAL | Record actual accessibility and responsive observations |
| AC-001 / AC-010 | Catalog and automated checks | 2026-12-11: `dotnet test` 17 passed, 0 failed (14 controller + 3 HTTP) | PARTIAL | Final-system acceptance remains open |