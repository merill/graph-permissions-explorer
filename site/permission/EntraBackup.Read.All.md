# EntraBackup.Read.All

> Allows the app to read the Entra Backup configuration, list snapshots and jobs, and enumerate the changes of a specific preview job, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/EntraBackup.Read.All.html
Data checked: 2026-12-08

## Permission types

### Application

- Display name: Read Entra Backup configuration, preview jobs, and snapshots
- Description: Allows the app to read the Entra Backup configuration, list snapshots and jobs, and enumerate the changes of a specific preview job.
- ID: 56eda3c5-3834-4815-bd41-6f8fa1295247
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read Entra Backup configuration, preview jobs, and snapshots
- Description: Allows the app to read the Entra Backup configuration, list snapshots and jobs, and enumerate the changes of a specific preview job, on behalf of the signed-in user.
- ID: a6ea9dd7-4dd9-4484-a80a-ac9ad981dcf1
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (7)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/directory/recovery/configuration` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/directory/recovery/snapshots` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDirectoryRecoverySnapshot, Get-MgBetaDirectoryRecoverySnapshot |
| GET | `/directory/recovery/snapshots/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDirectoryRecoverySnapshot, Get-MgBetaDirectoryRecoverySnapshot |
| GET | `/directory/recovery/snapshots/{id}/recoveryJobs/{id}/getFailedChanges` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/directory/recovery/snapshots/{id}/recoveryJobs/{id}/microsoft.graph.entraRecoveryServices.getFailedChanges` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| GET | `/directory/recovery/snapshots/{id}/recoveryPreviewJobs/{id}/getChanges` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/directory/recovery/snapshots/{id}/recoveryPreviewJobs/{id}/microsoft.graph.entraRecoveryServices.getChanges` | v1.0 | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [recoveryChangeObjectBase](https://learn.microsoft.com/graph/api/resources/entrarecoveryservices-recoverychangeobjectbase?view=graph-rest-1.0)
- [recoveryPreviewJob](https://learn.microsoft.com/graph/api/resources/entrarecoveryservices-recoverypreviewjob?view=graph-rest-1.0)
- [snapshot](https://learn.microsoft.com/graph/api/resources/entrarecoveryservices-snapshot?view=graph-rest-1.0)
