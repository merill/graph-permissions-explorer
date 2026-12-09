# BackupRestore-Search.Read.All

> Allows the app to search the backup snapshots for Microsoft 365 resources, on behalf of the signed in user.

Source: https://graphpermissions.merill.net/permission/BackupRestore-Search.Read.All.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Search for metadata properties in all backup snapshots
- Description: Allows the app to search all backup snapshots for Microsoft 365 resources, without a signed-in user.
- ID: f6135c51-c766-4be1-9638-ed90c2ed2443
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

### Delegated

- Display name: Search for metadata properties in backup snapshots
- Description: Allows the app to search the backup snapshots for Microsoft 365 resources, on behalf of the signed in user.
- ID: 2b24830f-f435-446f-ab5a-b1e70d9a2eb5
- Admin consent required: Yes
- Microsoft privilege level: unknown

## APIs (5)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/backupRestore/restorePoints` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/backupRestore/restorePoints/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/backupRestore/restorePoints/search` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/solutions/backupRestore/restorePoints?$expand=protectionUnit($filter=ideq'{id}')&$filter=protectionDateTimeltYYYY-MM-DDTHH:mm:ssZ` | v1.0 | Application, Delegated | Application, Delegated |  | Get-MgSolutionBackupRestorePoint |
| POST | `/solutions/backupRestore/restorePoints/search` | v1.0, beta | Application, Delegated | Application, Delegated |  | Search-MgSolutionBackupRestorePoint, Search-MgBetaSolutionBackupRestorePoint |

## Data it exposes

- [artifactQuery](https://learn.microsoft.com/graph/api/resources/artifactquery?view=graph-rest-1.0)
- [protectionUnitBase](https://learn.microsoft.com/graph/api/resources/protectionunitbase?view=graph-rest-1.0)
- [restorePoint](https://learn.microsoft.com/graph/api/resources/restorepoint?view=graph-rest-1.0)
- [restorePointSearchResponse](https://learn.microsoft.com/graph/api/resources/restorepointsearchresponse?view=graph-rest-1.0)
- [timePeriod](https://learn.microsoft.com/graph/api/resources/timeperiod?view=graph-rest-1.0)
