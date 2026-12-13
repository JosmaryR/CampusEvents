# Campus Events Management System (CEMS)

CEMS is a server-rendered ASP.NET Core MVC/Razor application with Identity,
EF Core, SQL Server, project-owned CSS, and an xUnit test project.

## Repository layout

- `CampusEvents.slnx`: solution file
- `src/CampusEvents/`: MVC application
- `tests/CampusEvents.Tests/`: relational and authenticated HTTP tests
- `RTM.MD`: completed SRS requirement traceability matrix (final record)
- `docs/Project1-Traceability.md`: requirements and acceptance record
- `docs/Production-Readiness.md`: operational controls, configuration inventory and decisions
- `docs/Operations-SOP.md`: deployment standard operating procedure
- `docs/Recovery-and-Incident-Response.md`: outage runbook, restore sequence and incident playbook

## Prerequisites and Development configuration

Verified environment (2026-12-12):

- .NET SDK 10.0.204 (`dotnet --info`); `TargetFramework` `net10.0`
- SQL Server LocalDB `MSSQLLocalDB` 17.0.1165.4
- EF Core tools 10.0.13 (local tool manifest `dotnet-tools.json`; run `dotnet tool restore`)

From the solution root, configure Development user secrets (values are not stored in the repository):

```cmd
dotnet tool restore
dotnet user-secrets init --project src\CampusEvents
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Server=(localdb)\MSSQLLocalDB;Database=CampusEventsDb;Trusted_Connection=True;MultipleActiveResultSets=true" --project src\CampusEvents
dotnet user-secrets set "SeedAccounts:Administrator:Email" "<admin email>" --project src\CampusEvents
dotnet user-secrets set "SeedAccounts:Administrator:Password" "<admin password>" --project src\CampusEvents
dotnet user-secrets set "SeedAccounts:Organizer:Email" "<organizer email>" --project src\CampusEvents
dotnet user-secrets set "SeedAccounts:Organizer:Password" "<organizer password>" --project src\CampusEvents
```

Development seed data and seed accounts are created only when `ASPNETCORE_ENVIRONMENT=Development`.

## Database and application

From the solution root:

```cmd
dotnet ef migrations list -p src\CampusEvents -s src\CampusEvents
dotnet ef database update -p src\CampusEvents -s src\CampusEvents -- --environment Development
dotnet run --project src\CampusEvents --launch-profile https
```

Open `https://localhost:7289/Events`. If the browser reports an untrusted certificate, run `dotnet dev-certs https --trust` once. Stop the application with Ctrl+C.

Migrations: `InitialCemsCatalog`, `AddIdentityAuthentication`, `AddParticipantRegistrations`, `EnforceCategoryNameUniqueness`. Never use `EnsureCreated` or drop a database with real data.

## Automated tests

From the solution root:

```cmd
dotnet test .\tests\CampusEvents.Tests\CampusEvents.Tests.csproj
```

The tests create GUID-named disposable databases on LocalDB (or on an approved `CEMS_TEST_SQLSERVER` connection to `master`) and delete them afterwards. Never point tests at a database with valuable data.

Final-seat verification: (1) automated `CompetingRequests_ForLastSeat_OnlyOnePersists` and Register/Capacity-Edit tests; (2) the manual two-session SQL lock procedure from Lesson 7.

## Roles, error handling, and quality checks

Participant access follows account registration; Organizer and Administrator
privileges are assigned through protected administrative/development workflows.
Protected actions enforce server authorization and anti-forgery. The shared Error
page handles unexpected non-Development failures (HTTP 500, no technical details).
Account login and registration POSTs are rate limited (HTTP 429).
Follow the project traceability record for browser, accessibility, security,
concurrency, and performance checks.

Browser compatibility: record tested browsers and versions in `docs/Project1-Traceability.md`.

## Release and deployment

Publish with Release configuration and record the source commit, artifact checksum,
test results, and required host settings in `docs/Project1-Traceability.md` and `docs/Operations-SOP.md`.
Lesson 10 covers the approved host, schema migration, deployment and live verification.

## Deployment (Lesson 10)

- **Live URL:** https://cems-josmary-gpebcrbae6fmf3cg.spaincentral-01.azurewebsites.net
- **Host:** Azure App Service (Windows, Free F1, .NET 10), region Spain Central.
- **Database:** Azure SQL Database `cemsdb` on logical server `cems-sql-josmary` (Basic, 5 DTU). The Azure SQL free offer is not available in the regions permitted for this Azure for Students subscription; Basic was approved by the course instructor.
- **Runtime identity:** contained database user `cems_runtime` (`db_datareader`, `db_datawriter`). The administrator login is used only for reviewed migrations.
- **Configuration:** `ASPNETCORE_ENVIRONMENT=Production` and connection string `DefaultConnection` are stored in App Service settings, never in the repository.

### Pipelines

| Workflow | File | Trigger | Purpose |
| --- | --- | --- | --- |
| CEMS CI | `.github/workflows/cems-ci.yml` | Pull request to `main`, manual, reusable | Restore, Release build, real SQL Server LocalDB tests, publish, ZIP + SHA-256 |
| CEMS Azure Deploy | `.github/workflows/cems-deploy-azure.yml` | Push to `main`, manual | Runs CI first, verifies the ZIP checksum, OpenID Connect login (no stored Azure password), ZIP deploy, HTTPS smoke test of `/Events` |

GitHub Actions configuration (values are never committed):

- Secrets: `AZURE_CLIENT_ID`, `AZURE_TENANT_ID`, `AZURE_SUBSCRIPTION_ID` (user-assigned managed identity `id-cems-github`, federated with the `main` branch of this repository; role **Website Contributor** on the Web App only).
- Variables: `AZURE_WEBAPP_NAME`, `AZURE_WEBAPP_HOST`.

### Database migration (manual, reviewed)

Migrations are **not** run by the pipeline. An authorized operator generates and reviews the idempotent script, then applies it from an approved workstation:

```powershell
dotnet ef migrations script --idempotent -p src\CampusEvents -s src\CampusEvents -o .\artifacts\cems-idempotent.sql
$env:ConnectionStrings__DefaultConnection = "<admin connection string - never committed>"
dotnet ef database update -p src\CampusEvents -s src\CampusEvents -- --environment Production
Remove-Item Env:ConnectionStrings__DefaultConnection
```