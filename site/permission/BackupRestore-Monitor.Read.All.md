# BackupRestore-Monitor.Read.All

> Allows the app to monitor backup and restore jobs, view quota usage and billing details, on behalf of the signed in user.

Source: https://graphpermissions.merill.net/permission/BackupRestore-Monitor.Read.All.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Read all monitoring, quota and billing information for the tenant
- Description: Allows the app to monitor all backup and restore jobs, view quota usage and billing details, without a signed-in user.
- ID: ecae8511-f2d7-4be4-bdbf-91f244d45986
- Admin consent required: Yes
- Microsoft privilege level: unknown

### Delegated

- Display name: Read monitoring, quota and billing information for the tenant
- Description: Allows the app to monitor backup and restore jobs, view quota usage and billing details, on behalf of the signed in user.
- ID: b4e98de1-4600-4e90-b5e1-7c1dfef04e5c
- Admin consent required: Yes
- Microsoft privilege level: unknown

## APIs (1)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/solutions/backupRestore/activityLogs` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSolutionBackupRestoreActivityLog |

## Data it exposes

- [activityLogBase](https://learn.microsoft.com/graph/api/resources/activitylogbase?view=graph-rest-1.0)
