# CEMS — Deployment Standard Operating Procedure (SOP)

Use this procedure for every approved release. Record evidence references, never secret values.

| Stage | Operator action | Required handoff information |
| --- | --- | --- |
| Approve | Confirm change owner, reviewer, target environment and deployment window | Approval record, release commit SHA, artifact SHA-256 |
| Preflight | Confirm SQL target identity, current migration state (`dotnet ef migrations list`), protected configuration, service principal and a recent recovery point | Configuration and privilege references (`docs/Production-Readiness.md`), backup decision, recovery owner |
| Change | Apply the reviewed migration with the deployment principal; promote the approved Release artifact | Ordered steps, command and environment, change record |
| Verify | Check startup, public catalog, Organizer and Participant workflows, role permissions and persisted records | Smoke-test outcomes, schema version (`__EFMigrationsHistory`), correlation IDs |
| Respond | If promotion fails, decide rollback, redeploy, recovery or escalation | Trigger, responsible operator, preserved evidence, communications |

## Go / no-go checklist

- [ ] CI run green for the release commit; test counts recorded.
- [ ] Release artifact SHA-256 recalculated and matches the approved value.
- [ ] Runtime and migration SQL identities are distinct.
- [ ] Production secrets come from the host secret store (no repository values).
- [ ] HTTPS, cookie and proxy settings reviewed on the host.
- [ ] Data Protection key ring is persistent and protected.
- [ ] Recent backup confirmed and recovery owner available.
- [ ] Designated operator named.

Any unresolved item is recorded with its owner in `docs/Production-Readiness.md` before the promotion decision.

## Release record

| Field | Value |
| --- | --- |
| Release commit | Pending (Part 3 / Lesson 10) |
| Artifact | `artifacts/CampusEvents-Release.tar` (not tracked in Git) |
| SHA-256 | Pending |
| CI workflow run | Pending |
| Operator / reviewer | Pending |
| Decision | Pending |

A release-binary rollback restores application code only; it does not restore rows removed by a destructive migration.