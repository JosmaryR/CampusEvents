# CEMS — Recovery Runbook and Security Incident Playbook

## 1. Outage and restore runbook

Start with non-destructive checks. Use the minimum database privilege needed for diagnosis. Restored data is sensitive data.

| Symptom | First safe checks | Likely cause | Next action / owner |
| --- | --- | --- | --- |
| Users see "Something went wrong" (HTTP 500) | Note the page Reference; find the matching trace ID in restricted logs; confirm the deployed artifact digest | Unhandled exception, configuration error | Application maintainer diagnoses from logs; no exception details are shown to users |
| Lost SQL connection | Check host health; verify `ConnectionStrings__DefaultConnection` target name (not value) and SQL availability | SQL outage, network rule, expired credential | Host operator / DBA restores connectivity or rotates credential |
| Migration mismatch | Compare `__EFMigrationsHistory` with `dotnet ef migrations list` for the release commit | Migration not applied or applied out of order | Deployment operator applies the reviewed migration with the migration principal |
| Event catalog unavailable or empty | Request `/Events`; check HTTP status and logs; query `Events` count with read-only access | Data issue, query failure, wrong database | Application maintainer + DBA; never "fix" by recreating the database |

### Isolated restore sequence (authorized DBA or host operator)

1. Identify the backup and its recovery point.
2. Restore it to a **separate** database (never over the live database).
3. Verify sample Events, current Registrations, Identity accounts and roles, Category relations and `__EFMigrationsHistory`.
4. Record database identity, backup point, restore target, read-back query results and the operator.

Local rehearsal example (LocalDB, disposable copy):

    BACKUP DATABASE [CampusEventsDb] TO DISK = N'C:\Temp\CampusEventsDb.bak' WITH INIT;
    RESTORE FILELISTONLY FROM DISK = N'C:\Temp\CampusEventsDb.bak';
    -- Use the logical names returned above in the MOVE clauses:
    RESTORE DATABASE [CampusEventsDb_RestoreTest] FROM DISK = N'C:\Temp\CampusEventsDb.bak'
      WITH MOVE N'<data logical name>' TO N'C:\Temp\CampusEventsDb_RestoreTest.mdf',
           MOVE N'<log logical name>'  TO N'C:\Temp\CampusEventsDb_RestoreTest_log.ldf';

Delete the `.bak` file and the restore-test database after the rehearsal; never commit them.

### Recovery objectives

| Objective | Approved value | Owner |
| --- | --- | --- |
| RPO (maximum tolerable data loss) | Not approved | Institution / data owner (pending) |
| RTO (target time to restore service) | Not approved | Operations owner (pending) |

Losing current Registration rows changes capacity and participant expectations even when the application restarts normally.

## 2. Security incident playbook

**Scenario:** an Administrator account unexpectedly grants itself Organizer membership and then opens a foreign Event's registration roster.

| Phase | Action | Owner |
| --- | --- | --- |
| Detection | `OrganizerGrant` security event where actor = target, followed by `/Events/Registrations/{id}` access for a foreign Event | Security/operations owner |
| Containment | Remove the Organizer role; disable or reset the Administrator account; end active sessions (sign-out / security stamp update) | Security owner with Identity authority |
| Preservation | Keep security-event metadata (actor ID, action, target, outcome, trace ID, UTC time); do not copy roster contents | Operations owner |
| Investigation | Determine how the account was used; review other privileged actions in the same period | Security owner |
| Credential / key response | Decide on credential rotation and Data Protection key rotation | Security owner + host operator |
| Privacy escalation | Inform the data/privacy owner which roster was exposed; notification follows institutional policy | Data/privacy owner |
| Recovery | Restore least-privilege role assignments; confirm normal access | Application maintainer |
| Post-incident review | Document timeline, decisions and follow-up controls | All owners |

Notification recipients and deadlines follow approved institutional policy; the developer does not invent them.

## 3. Rehearsal record

| Date | Scenario | Type (restore / tabletop) | Operators | Observations | Next actions |
| --- | --- | --- | --- | --- | --- |
| Pending | | | | | |