# EntraBackup.ReadWrite.Recovery

> Allows the app to  list the all the snapshots, create a recovery job and enumerate the changes of a specific recovery job, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/EntraBackup.ReadWrite.Recovery.html
Data checked: 2026-12-11

## Permission types


### Delegated

- Display name: Create preview and recovery job, read recovery job and snapshots
- Description: Allows the app to  list the all the snapshots, create a recovery job and enumerate the changes of a specific recovery job, on behalf of the signed-in user.
- ID: 8269c6ff-41d7-4172-a783-b2ce38322e42
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (1)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/directory/recovery/snapshots/{id}/recoveryJobs` | v1.0, beta | Delegated | Delegated |  |  |

## Data it exposes

- [recoveryJob](https://learn.microsoft.com/graph/api/resources/entrarecoveryservices-recoveryjob?view=graph-rest-1.0)
- [recoveryJobFilteringCriteriaBase](https://learn.microsoft.com/graph/api/resources/entrarecoveryservices-recoveryjobfilteringcriteriabase?view=graph-rest-1.0)
