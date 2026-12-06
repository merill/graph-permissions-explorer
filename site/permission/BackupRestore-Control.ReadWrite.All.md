# BackupRestore-Control.ReadWrite.All

> Allows the app to update or read the status of M365 backup service (enable/disable), on behalf of the signed in user.

Source: https://graphpermissions.merill.net/permission/BackupRestore-Control.ReadWrite.All.html
Data checked: 2026-12-06

## Permission types

### Application

- Display name: Update or read the status of the M365 backup service
- Description: Allows the app to update or read the status of M365 backup service (enable/disable), without signed in user
- ID: fb240865-88f8-4a1d-923f-98dbc7920860
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

### Delegated

- Display name: Update or read the status of the M365 backup service
- Description: Allows the app to update or read the status of M365 backup service (enable/disable), on behalf of the signed in user.
- ID: 96d46335-d92d-41b8-bc9f-273a692381ea
- Admin consent required: Yes
- Microsoft privilege level: unknown

## APIs (17)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/backupRestore` | beta | Application, Delegated |  | BackupRestore-Control.Read.All (Application) |  |
| GET | `/backupRestore/emailNotificationsSetting` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/backupRestore/emailNotificationsSetting` | beta | Delegated | Delegated |  |  |
| POST | `/backupRestore/enable` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/backupRestore/serviceApps` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/backupRestore/serviceApps` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/backupRestore/serviceApps/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/backupRestore/serviceApps/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/backupRestore/serviceApps/{id}/activate` | beta | Delegated | Delegated |  |  |
| POST | `/backupRestore/serviceApps/{id}/deactivate` | beta | Delegated | Delegated |  |  |
| PATCH | `/solutions/backupRestore/emailNotificationsSetting` | v1.0, beta | Delegated | Delegated |  | Update-MgSolutionBackupRestoreEmailNotificationSetting, Update-MgBetaSolutionBackupRestoreEmailNotificationSetting |
| POST | `/solutions/backupRestore/enable` | v1.0, beta | Application, Delegated | Application, Delegated |  | Enable-MgSolutionBackupRestore, Enable-MgBetaSolutionBackupRestore |
| GET | `/solutions/backupRestore/serviceApps` | v1.0, beta | Application, Delegated |  | BackupRestore-Control.Read.All (Application) | Get-MgSolutionBackupRestoreServiceApp, Get-MgBetaSolutionBackupRestoreServiceApp |
| POST | `/solutions/backupRestore/serviceApps` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgSolutionBackupRestoreServiceApp, New-MgBetaSolutionBackupRestoreServiceApp |
| DELETE | `/solutions/backupRestore/serviceApps/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgSolutionBackupRestoreServiceApp, Remove-MgBetaSolutionBackupRestoreServiceApp |
| POST | `/solutions/backupRestore/serviceApps/{id}/activate` | v1.0, beta | Delegated | Delegated |  | Initialize-MgSolutionBackupRestoreServiceApp, Initialize-MgBetaSolutionBackupRestoreServiceApp |
| POST | `/solutions/backupRestore/serviceApps/{id}/deactivate` | v1.0, beta | Delegated | Delegated |  | Invoke-MgDeactivateSolutionBackupRestoreServiceApp, Invoke-MgBetaDeactivateSolutionBackupRestoreServiceApp |

## Data it exposes

- [backupRestoreRoot](https://learn.microsoft.com/graph/api/resources/backuprestoreroot?view=graph-rest-1.0)
- [emailNotificationsSetting](https://learn.microsoft.com/graph/api/resources/emailnotificationssetting?view=graph-rest-1.0)
- [notificationRecipients](https://learn.microsoft.com/graph/api/resources/notificationrecipients?view=graph-rest-1.0)
- [serviceApp](https://learn.microsoft.com/graph/api/resources/serviceapp?view=graph-rest-1.0)
- [serviceStatus](https://learn.microsoft.com/graph/api/resources/servicestatus?view=graph-rest-1.0)
