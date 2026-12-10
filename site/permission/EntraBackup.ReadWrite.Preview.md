# EntraBackup.ReadWrite.Preview

> Allows the app to  list the all the snapshots, create a preview job and enumerate the changes of a specific preview job, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/EntraBackup.ReadWrite.Preview.html
Data checked: 2026-12-10

## Permission types


### Delegated

- Display name: Create a preview job, read preview job and snapshots
- Description: Allows the app to  list the all the snapshots, create a preview job and enumerate the changes of a specific preview job, on behalf of the signed-in user.
- ID: cef123a8-c18c-4eba-852e-d90cfbf67c91
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (1)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/directory/recovery/snapshots/{id}/recoveryPreviewJobs` | v1.0, beta | Delegated | Delegated |  |  |

## Data it exposes

- [recoveryJobFilteringCriteriaBase](https://learn.microsoft.com/graph/api/resources/entrarecoveryservices-recoveryjobfilteringcriteriabase?view=graph-rest-1.0)
- [recoveryPreviewJob](https://learn.microsoft.com/graph/api/resources/entrarecoveryservices-recoverypreviewjob?view=graph-rest-1.0)
