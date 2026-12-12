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
| Lesson 9 commit | `121f68e` (branch `lesson-09`, PR #1 → `main`) |
| CI build commit | `e66c79e167f065130e2c32c84157c476af11b76b` (pull-request merge ref) |
| CI workflow run | https://github.com/JosmaryR/CampusEvents/actions/runs/49017210972 (79 passed, 7m 35s) |
| Artifact | `cems-release-e66c79e167f065130e2c32c84157c476af11b76b` → `cems-release.zip` (26.8 MB) |
| SHA-256 | `CB21D969A504883BFF2ED5BCF7D61A9F3745F89CA863DFAA737992E9449BCA2F` |
| Failure gate | PR #2: 1 failed test stopped the job; no Release artifact produced |
| Branch protection | `main` requires status check `build-test-publish` |
| Operator / reviewer | Student maintainer (course project) |
| Decision | Approved for Lesson 10 deployment preparation; production promotion pending host |

A release-binary rollback restores application code only; it does not restore rows removed by a destructive migration.