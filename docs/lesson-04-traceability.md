# CEMS Lesson 4 — Working Traceability Evidence

Date: 2026-12-11
Branch / commit: lesson-04
Application / test target: net10.0
Database environment: Windows LocalDB (localdb)\MSSQLLocalDB; per-test GUID-named databases
Automated results: 25 discovered / 25 executed / 25 passed / 0 failed / 0 skipped
Manual observations: Chrome, 2026-12-11 — register, duplicate email, login, generic invalid login, /Participant protection, logout, Organizer and Administrator role labels

| SRS reference | Implementation | Check | Result |
| --- | --- | --- | --- |
| UC-002, FR-ACC-001–002 | Register action and Identity store | Registration and duplicate email | PASSED — browser and `DuplicateRegistration_IsRejectedWithoutCreatingSecondAccount` |
| FR-ACC-003–004 | Login and SignInManager | Valid and invalid credentials | PASSED — browser and `UnknownEmail_AndWrongPassword_ShowSameGenericLoginError` |
| FR-ACC-005, NFR-SEC-003 | Logout POST | Logout and CSRF protection | PASSED — browser and `Logout_RejectsMissingToken_ThenEndsSignedInSession` |
| FR-ACC-006, BR-AUT-001, BR-AUT-004 | Protected endpoints | Anonymous and role access | PASSED — `/Participant` redirect to Login; `AuthenticatedParticipant_RoleProtectedProbe_IsDenied`; `OrganizerRole_AllowsTestOnlyProtectedEndpoint` |
| FR-ACC-007 | Local return URL processing | Local and external return URL | PASSED — `Anonymous_ParticipantRequest_RedirectsToLoginWithLocalReturnUrl`; `ExternalReturnUrl_FallsBackToLocalEventsPage` |
| NFR-SEC-001–002 | Identity configuration and roles | Migration and protected access | PASSED — AddIdentityAuthentication applied; Organizer/Administrator roles seeded |
| NFR-SEC-004–005 | Secrets and safe error responses | Source review and UI errors | PASSED — seed credentials and connection string in User Secrets; generic login error |
| AC-002, AC-010 | Account and regression suites | HTTP, database and browser checks | PASSED — 25/25 tests |

Migration upgrade: seed-organizer-001 and its 5 Events.OrganizerId values unchanged before and after AddIdentityAuthentication; Organizer role, normalized email, password hash and security stamp confirmed.
Legacy-account email conflict scenario (disposable copy): NOT EXECUTED.