# CEMS — Deployment Standard Operating Procedure (SOP)

Use this procedure for every approved release. Record evidence references, never secret values.

| Stage | Operator action | Required handoff information |
| --- | --- | --- |
| Approve | Confirm change owner, reviewer, target environment and deployment window | Approval record, release commit SHA, artifact SHA-256 |
| Preflight | Confirm SQL target identity, current migration state (`dotnet ef migrations list`), protected configuration, OIDC identity and a recent recovery point | Configuration and privilege references (`docs/Production-Readiness.md`), backup decision, recovery owner |
| Change | Apply the reviewed idempotent migration with the administrator login from an approved workstation; merge to `main` so **CEMS Azure Deploy** promotes the CI-tested Release ZIP | Ordered steps, command and environment, change record |
| Verify | Check startup, public catalog, Organizer and Participant workflows, role permissions and persisted records on the deployed URL | Smoke-test outcomes, schema version (`__EFMigrationsHistory`), workflow run URL |
| Respond | If promotion fails, decide rollback, redeploy, recovery or escalation | Trigger, responsible operator, preserved evidence, communications |

## Go / no-go checklist

- [x] CI run green for the release commit; test counts recorded.
- [x] Release artifact SHA-256 recalculated by the deploy job and matches the CI value.
- [x] Runtime (`cems_runtime`) and migration (administrator) SQL identities are distinct.
- [x] Production secrets come from App Service settings (no repository values).
- [x] GitHub → Azure authentication uses OIDC; no client secret or publish profile stored.
- [ ] SQL firewall limited to Web App outbound IPs; temporary client rules removed.
- [ ] Data Protection key ring is persistent and protected.
- [ ] Recent backup confirmed (Azure SQL automated backups, LRS) and recovery owner available.
- [x] Designated operator named.

Any unresolved item is recorded with its owner in `docs/Production-Readiness.md` before the promotion decision.

## Release record — Lesson 9 (CI only)

| Field | Value |
| --- | --- |
| Lesson 9 commit | `121f68e` (branch `lesson-09`, PR #1 → `main`) |
| CI build commit | `e66c79e167f065130e2c32c84157c476af11b76b` (pull-request merge ref) |
| CI workflow run | https://github.com/JosmaryR/CampusEvents/actions/runs/49017210972 (79 passed, 7m 35s) |
| SHA-256 | `CB21D969A504883BFF2ED5BCF7D61A9F3745F89CA863DFAA737992E9449BCA2F` |
| Failure gate | PR #2: 1 failed test stopped the job; no Release artifact produced |
| Branch protection | `main` requires status check `build-test-publish` |

## Release record — Lesson 10 (first Azure deployment)

| Field | Value |
| --- | --- |
| Date | 2026-12-13 |
| Release commit | `a42d52b46b11288a784cc7159baeced007ac0c60` (merge of PR #3, `lesson-10` → `main`) |
| PR CI | PR #3 `CEMS CI / build-test-publish` passed (8m) |
| CD workflow run | https://github.com/JosmaryR/CampusEvents/actions/runs/49125658918 (attempt #2: Success) |
| Artifact | `cems-release-a42d52b46b11288a784cc7159baeced007ac0c60` |
| SHA-256 | `59C9A06DBF99F84A586C69A424F015284CC40A88F70B00B1613C105E6219241B` |
| Target | Azure App Service `cems-josmary` (Windows F1, .NET 10, Spain Central) |
| Deployed URL | https://cems-josmary-gpebcrbae6fmf3cg.spaincentral-01.azurewebsites.net |
| Database | Azure SQL `cems-sql-josmary/cemsdb` (Basic, instructor-approved); 4 migrations applied manually before promotion |
| Smoke test | HTTPS GET `/Events` succeeded in the deploy job |
| Incident | Attempt #1: `azure/login` AADSTS700213 (OIDC subject mismatch, immutable-ID format). Fix: federated credential `github-main-ids`; failed job re-run with the same artifact |
| Operator / reviewer | Student maintainer (course project) |
| Decision | Promoted |

A release-binary rollback restores application code only; it does not restore rows removed by a destructive migration.