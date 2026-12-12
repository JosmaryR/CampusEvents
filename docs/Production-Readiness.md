# CEMS — Production Readiness and Operational Controls

Operational controls are recorded separately from the SRS acceptance criteria (`AC-001`–`AC-013`), which are tracked in `docs/Project1-Traceability.md`.

Status values: `VERIFIED`, `NOT VERIFIED`, `INCONCLUSIVE`, `NOT APPLICABLE`, `BLOCKED—HOST NOT SPECIFIED`, `BLOCKED—POLICY UNDECIDED`.

## 1. Environment and configuration inventory

No secret values are recorded in this document.

| Configuration or asset | Development source | Production owner or source | Required review | Status |
| --- | --- | --- | --- | --- |
| `ConnectionStrings:DefaultConnection` | User secrets (`src/CampusEvents`) targeting `(localdb)\MSSQLLocalDB`, database `CampusEventsDb` | Hosting secret store or approved managed identity (Lesson 10) | Correct target, encrypted transport, least-privilege account | BLOCKED—HOST NOT SPECIFIED |
| `SeedAccounts:Administrator:*`, `SeedAccounts:Organizer:*` | Lesson 4 Development-only user secrets | Not deployed; seeding runs only when `IsDevelopment()` | Development seeding remains gated by environment | VERIFIED (code review: seed calls inside `if (app.Environment.IsDevelopment())`) |
| `ASPNETCORE_ENVIRONMENT` | `launchSettings.json` profiles (Development) | Host deployment configuration (`Production`) | Expected middleware and error behavior | Local Production run observed 2026-12-12; host pending |
| Application time-zone identifier | Machine local zone through `TimeProvider.GetLocalNow()`; tests use fixed UTC−04 clock | Host configuration and policy owner | Same interpretation on every server; DST rules | BLOCKED—POLICY UNDECIDED |
| Identity application cookie | Default Identity cookie (`HttpOnly`), `LoginPath`/`AccessDeniedPath` configured | Application/deployment owner | Secure transport, `HttpOnly`, `SameSite`, lifetime and renewal | BLOCKED—HOST NOT SPECIFIED |
| ASP.NET Core Data Protection key ring | Local developer profile (default location) | Protected persistent storage and key custodian | Survives restart; shared across instances | BLOCKED—HOST NOT SPECIFIED |
| Proxy, TLS, ports, SQL network access | Kestrel `https://localhost:7289`, `http://localhost:5275`; development certificate trusted locally | Infrastructure operator | Trusted forwarding sources only; encrypted external traffic; restricted SQL access | BLOCKED—HOST NOT SPECIFIED |

## 2. Privilege matrix

| Authority | CEMS responsibility | Privileges that belong elsewhere |
| --- | --- | --- |
| Application runtime SQL principal | Execute the EF Core/Identity queries and writes required by normal requests | Server administration, schema migration, unrestricted `db_owner`, `sa` |
| Migration/deployment SQL principal | Apply reviewed EF Core migrations during authorized releases | Everyday web request processing |
| SQL Server instance administrator / DBA | Manage the instance, provision protected accounts, coordinate backups and restore privileges | Automatic use as the application's connection identity |
| Identity/security authority | Approve privileged-user provisioning and role governance | Automatic equivalence with CEMS Organizer or Administrator |
| Data/privacy owner | Approve access to registration information, retention, disclosure and incident decisions | Authority merely because a person knows the database password |

Development note: the local LocalDB connection uses the developer's Windows identity (`Trusted_Connection`), which is an instance owner. This is acceptable only for Development and must not be reused as the production runtime identity.

## 3. Sessions, keys, network and TLS

- Identity authentication tickets are protected by ASP.NET Core Data Protection; password hashes in `AspNetUsers` serve a different purpose.
- Production requirements to confirm on the host (Lesson 10): HTTPS-only cookies, `HttpOnly`, appropriate `SameSite`, explicit expiration/renewal, persistent protected key ring shared across instances, forwarded headers only from known proxies, HSTS on the real HTTPS endpoint.
- The host process identity must have only the file, socket, key-ring and logging permissions it needs.
- Status: BLOCKED—HOST NOT SPECIFIED.

## 4. Account abuse prevention and Identity policy

- Rate limiter policy `account-post` (fixed window, partitioned by request path + remote IP): `PermitLimit = 5`, `Window = 1 minute`, `QueueLimit = 0`. These are **lab values**; production budgets require traffic data and an approved abuse policy.
- Applied only to `AccountController.Login` POST and `AccountController.Register` POST; `RegistrationsController.Register` is unchanged.
- Rejection: HTTP 429, `Retry-After` header, message "Too many attempts. Please try again later."
- Identity lockout decision: `PasswordSignInAsync(..., lockoutOnFailure: false)` is **retained** as inherited. Failed passwords do not lock accounts; HTTP rate limiting is therefore the active guessing control. Enabling lockout requires an approved threshold/duration, lockout-specific tests and a non-enumerating message.
- Known limitation: users behind a shared campus NAT share one budget; `X-Forwarded-For` is not trusted.

## 5. HTTP request logging

- Middleware: `UseHttpLogging()` placed before the exception handler.
- Fields: `RequestMethod | RequestPath | ResponseStatusCode | Duration`, `CombineLogs = true`.
- Excluded: query strings, headers, cookies, request/response bodies, form fields and passwords.
- Category `Microsoft.AspNetCore.HttpLogging.HttpLoggingMiddleware` enabled at `Information` in `appsettings.Development.json` only.
- Local sink: console. Production sink, access and retention: pending host decision.

## 6. Static asset delivery

| Observation (2026-12-12, local) | Result |
| --- | --- |
| `site.css` URL | Fingerprinted (`/css/site.css?v=...`) through `asp-append-version` |
| With `UseStaticFiles()` before routing | ETag `"1dd89e3f01d2ef5"`, no `Cache-Control`, no compression (optimized endpoints bypassed) |
| After removing `UseStaticFiles()` (`MapStaticAssets` only, Development) | ETag SHA-256 based, `Content-Encoding: gzip`, `Vary: Accept-Encoding`, `Cache-Control: no-cache` |
| Production mode from source (not published) | `MapStaticAssets` warning: not running against published output; CSS not served. Verify against the published Release output. |

Decision: `UseStaticFiles()` removed because no additional file-serving requirement was identified.

## 7. Dependency and release-input review (2026-12-12)

| Item | Value |
| --- | --- |
| .NET SDK | 10.0.204; `TargetFramework` `net10.0` |
| EF Core CLI tools | 10.0.13 (local tool manifest) |
| SQL Server | LocalDB `MSSQLLocalDB` 17.0.1165.4 |
| Web project direct packages | Microsoft.AspNetCore.Identity.EntityFrameworkCore 10.0.16; Microsoft.EntityFrameworkCore.Design 10.0.13; Microsoft.EntityFrameworkCore.SqlServer 10.0.13; System.Security.Cryptography.Pkcs 9.0.21 |
| Test project direct packages | coverlet.collector 6.0.4; Microsoft.AspNetCore.Mvc.Testing 10.0.13; Microsoft.Extensions.TimeProvider.Testing 11.1.0; Microsoft.NET.Test.Sdk 17.14.1; xunit 2.9.3; xunit.runner.visualstudio 3.1.4 |
| Vulnerability audit | `dotnet package list --project <project> --vulnerable --include-transitive` against `https://api.nuget.org/v3/index.json`: **no vulnerable packages** in either project |
| Earlier remediation | Lesson 4: Identity 10.0.13 advisory resolved by `dotnet package update --vulnerable` (→ 10.0.16, plus Pkcs 9.0.21) |
| Tracked sensitive inputs | `git ls-files` filtered for secret/.mdf/.ldf/.bak/.env/artifacts/publish: **no matches** |
| Known warning | EF tools 10.0.13 older than runtime 10.0.16; informational |

## 8. Application time policy

CEMS stores local wall-clock `datetime2` values and evaluates eligibility with `TimeProvider.GetLocalNow().DateTime`. No institutional time zone or DST policy has been approved. Status: **BLOCKED—POLICY UNDECIDED**. The application does not invent a campus zone; the deployment owner must approve one before production (Lesson 10).

## 9. Data inventory

| Data or association | Used for | Ordinary authorized audience | Exposure and retention question | Owner |
| --- | --- | --- | --- | --- |
| `ApplicationUser.DisplayName` and `Email` | Account display, sign-in, roster | Account holder; permitted Organizer roster; Administrator account workflow | Does any exported roster or screenshot retain participant details? | Data/privacy owner (pending designation) |
| Identity role membership and login state | Authorization and account governance | Server components; authorized role administrators | Who can inspect grants or diagnose rejected sign-ins? | Security owner (pending) |
| `Event.OrganizerId` | Ownership and foreign-Event access decisions | Server authorization; management views | Are owner identifiers exposed in debug output or exports? | Application maintainer |
| `Registration` user–Event association and timestamp | Current registration, capacity, My Registrations | Participant (own); authorized Organizer oversight | Retention/deletion policy after an Event? | Data/privacy owner (pending) |
| Administrator role-management actions | Privilege assignment | Authorized Administrators; incident reviewers | Who reviews self-grants and removals? | Security owner (pending) |
| SQL backups, diagnostics, student evidence | Recovery, operations, verification | Designated operators/reviewers | Where are copies stored, encrypted and disposed of? | Backup operator (pending) |

Security-event schema: `occurred_at_utc | actor_user_id | action | target_type | target_id | outcome | request_or_trace_id`.
Implemented events (`ILogger`, structured): `OrganizerGrant`, `OrganizerRemove` (`AdminUsersController`), `AdminEventCancel` (`AdminController`). Rosters, passwords, cookies and connection details are never logged.

## 10. Control register

| Control ID | Owner | Environment and artifact | Check / observation | Status | Decision or next action |
| --- | --- | --- | --- | --- | --- |
| OPS-ACCOUNT | Application maintainer | Local Development; `account-post` policy | 2026-12-12: 5 invalid logins returned the form; 6th returned HTTP 429 "Too many attempts"; valid login succeeded after 1 minute | BLOCKED—POLICY UNDECIDED | Local behavior observed; production budget and lockout policy need approval; automated HTTP test pending (Part 4) |
| OPS-HTTP-LOG | Application/host operator | Local console sink | 2026-12-12: entries with Method/Path/StatusCode/Duration for 200, 302 and 429; no password, cookie, token or query string | BLOCKED—HOST NOT SPECIFIED | Approve production sink, access and retention |
| OPS-SQL / OPS-PRIV | Deployment operator / DBA | Runtime and migration identities | Privilege matrix written; no production principals exist | BLOCKED—HOST NOT SPECIFIED | Provision separate runtime and migration principals in Lesson 10 |
| OPS-SECRETS | Host operator | Secrets, key ring, cookies, TLS, proxy | Development uses user secrets; repository check found no tracked secrets | BLOCKED—HOST NOT SPECIFIED | Inspect host configuration in Lesson 10 |
| OPS-DATA | Data/privacy owner | Data inventory; security events | Inventory and event schema documented | BLOCKED—POLICY UNDECIDED | Retention and access decisions required |
| OPS-SUPPLY | Release maintainer | NuGet audit; release artifact | Audit clean on 2026-12-12; artifact digest pending | NOT VERIFIED | Record commit and SHA-256 in Part 3 |
| OPS-RECOVERY | Backup operator | `docs/Recovery-and-Incident-Response.md` | Procedures written; rehearsal pending | NOT VERIFIED | Perform isolated restore or tabletop; approve RPO/RTO |

## 11. Readiness decision summary

| Control | Responsible owner | Evidence/location | Decision or outstanding action |
| --- | --- | --- | --- |
| HTTP/account abuse control | Application maintainer | Section 4, OPS-ACCOUNT | Rate budget and account-policy choice |
| Application and SQL privileges | Deployment operator / DBA | Section 2 | Runtime vs migration authority |
| Authentication sessions and key ring | Host security owner | Section 3 | Storage, encryption and recovery |
| Participant information | Data/privacy owner | Section 9 | Access and retention policy |
| Database recovery | DBA/backup operator | Recovery document | Approved RPO/RTO and rehearsal |
| Incident response | Security/operations owner | Recovery document, playbook | Privileged identity/roster scenario |