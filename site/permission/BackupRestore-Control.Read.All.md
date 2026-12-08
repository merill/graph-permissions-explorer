# BackupRestore-Control.Read.All

> Allows the app to read the status of M365 backup service (enable/disable), on behalf of the signed in user.

Source: https://graphpermissions.merill.net/permission/BackupRestore-Control.Read.All.html
Data checked: 2026-12-08

## Permission types

### Application

- Display name: Read the status of the M365 backup service
- Description: Allows the app to read the status of M365 backup service (enable/disable), without signed in user
- ID: 6fe20a79-0e15-45a1-b019-834c125993a0
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

### Delegated

- Display name: Read the status of the M365 backup service
- Description: Allows the app to read the status of M365 backup service (enable/disable), on behalf of the signed in user.
- ID: af598c63-4292-4437-b925-e996354d3854
- Admin consent required: Yes
- Microsoft privilege level: unknown

## APIs (7)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/backupRestore` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/backupRestore/serviceApps` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/backupRestore/serviceApps/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/solutions/backupRestore` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSolutionBackupRestore, Get-MgBetaSolutionBackupRestore |
| GET | `/solutions/backupRestore/emailNotificationsSetting` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSolutionBackupRestoreEmailNotificationSetting, Get-MgBetaSolutionBackupRestoreEmailNotificationSetting |
| GET | `/solutions/backupRestore/serviceApps` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSolutionBackupRestoreServiceApp, Get-MgBetaSolutionBackupRestoreServiceApp |
| GET | `/solutions/backupRestore/serviceApps/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSolutionBackupRestoreServiceApp, Get-MgBetaSolutionBackupRestoreServiceApp |

## Data it exposes

- [backupRestoreRoot](https://learn.microsoft.com/graph/api/resources/backuprestoreroot?view=graph-rest-1.0)
- [emailNotificationsSetting](https://learn.microsoft.com/graph/api/resources/emailnotificationssetting?view=graph-rest-1.0)
- [serviceApp](https://learn.microsoft.com/graph/api/resources/serviceapp?view=graph-rest-1.0)
- [serviceStatus](https://learn.microsoft.com/graph/api/resources/servicestatus?view=graph-rest-1.0)
