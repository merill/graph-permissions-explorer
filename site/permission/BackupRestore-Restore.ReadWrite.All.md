# BackupRestore-Restore.ReadWrite.All

> Allows the app to search the backup snapshots for Microsoft 365 resources, and restore Microsoft 365 resources from a backed-up snapshot, on behalf of the signed in user.

Source: https://graphpermissions.merill.net/permission/BackupRestore-Restore.ReadWrite.All.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Read restore all sessions and start restore sessions from backups
- Description: Allows the app to search all backup snapshots for Microsoft 365 resources, and restore Microsoft 365 resources from a backed-up snapshot, without a signed-in user.
- ID: bebd0841-a3d8-4313-a51d-731112c8ee41
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

### Delegated

- Display name: Read restore sessions and start restore sessions from backups
- Description: Allows the app to search the backup snapshots for Microsoft 365 resources, and restore Microsoft 365 resources from a backed-up snapshot, on behalf of the signed in user.
- ID: 9f89e109-94b9-4c9b-b4fc-98cdaa54f574
- Admin consent required: Yes
- Microsoft privilege level: unknown

## APIs (54)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/backupRestore/exchangeRestoreSessions` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/backupRestore/exchangeRestoreSessions` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/backupRestore/exchangeRestoreSessions` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/backupRestore/exchangeRestoreSessions/{id}/mailboxRestoreArtifacts` | beta | Application, Delegated |  | BackupRestore-Restore.Read.All (Application) |  |
| GET | `/backupRestore/exchangeRestoreSessions/{id}/mailboxRestoreArtifactsBulkAdditionRequests` | beta | Application, Delegated |  | BackupRestore-Restore.Read.All (Application) |  |
| GET | `/backupRestore/oneDriveForBusinessRestoreSessions` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/backupRestore/oneDriveForBusinessRestoreSessions` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/backupRestore/oneDriveForBusinessRestoreSessions` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/backupRestore/oneDriveForBusinessRestoreSessions/{id}/driveRestoreArtifacts` | beta | Application, Delegated |  | BackupRestore-Restore.Read.All (Application) |  |
| GET | `/backupRestore/oneDriveForBusinessRestoreSessions/{id}/driveRestoreArtifactsBulkAdditionRequests` | beta | Application, Delegated |  | BackupRestore-Restore.Read.All (Application) |  |
| GET | `/backupRestore/restoreSessions` | beta | Application, Delegated |  | BackupRestore-Restore.Read.All (Application) |  |
| GET | `/backupRestore/restoreSessions/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/backupRestore/restoreSessions/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/backupRestore/restoreSessions/{id}/activate` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/backupRestore/restoreSessions/{id}/deactivate` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/backupRestore/sharepointRestoreSessions` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/backupRestore/sharepointRestoreSessions` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/backupRestore/sharepointRestoreSessions` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/backupRestore/sharepointRestoreSessions/{id}/siteRestoreArtifacts` | beta | Application, Delegated |  | BackupRestore-Restore.Read.All (Application) |  |
| GET | `/backupRestore/sharepointRestoreSessions/{id}/siteRestoreArtifactsBulkAdditionRequests` | beta | Application, Delegated |  | BackupRestore-Restore.Read.All (Application) |  |
| GET | `/backupRestore/teamsRestoreSessions` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/backupRestore/teamsRestoreSessions` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/backupRestore/teamsRestoreSessions` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/backupRestore/teamsRestoreSessions/{id}` | beta | Application, Delegated |  | BackupRestore-Restore.Read.All (Application) |  |
| PATCH | `/backupRestore/teamsRestoreSessions/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/backupRestore/teamsRestoreSessions/{id}/teamsRestoreArtifacts` | beta | Application, Delegated |  | BackupRestore-Restore.Read.All (Application) |  |
| GET | `/solutions/backupRestore/browseSessions` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSolutionBackupRestoreBrowseSession, Get-MgBetaSolutionBackupRestoreBrowseSession |
| POST | `/solutions/backupRestore/exchangeRestoreSessions` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgSolutionBackupRestoreExchangeRestoreSession, New-MgBetaSolutionBackupRestoreExchangeRestoreSession |
| PATCH | `/solutions/backupRestore/exchangeRestoreSessions/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgSolutionBackupRestoreExchangeRestoreSession, Update-MgBetaSolutionBackupRestoreExchangeRestoreSession |
| POST | `/solutions/backupRestore/exchangeRestoreSessions/{id}/mailboxRestoreArtifactsBulkAdditionRequests` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgSolutionBackupRestoreExchangeRestoreSessionMailboxRestoreArtifactBulkAdditionRequest, New-MgBetaSolutionBackupRestoreExchangeRestoreSessionMailboxRestoreArtifactBulkAdditionRequest |
| DELETE | `/solutions/backupRestore/exchangeRestoreSessions/{id}/mailboxRestoreArtifactsBulkAdditionRequests/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgSolutionBackupRestoreExchangeRestoreSessionMailboxRestoreArtifactBulkAdditionRequest, Remove-MgBetaSolutionBackupRestoreExchangeRestoreSessionMailboxRestoreArtifactBulkAdditionRequest |
| GET | `/solutions/backupRestore/oneDriveForBusinessBrowseSessions` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSolutionBackupRestoreOneDriveForBusinessBrowseSession, Get-MgBetaSolutionBackupRestoreOneDriveForBusinessBrowseSession |
| POST | `/solutions/backupRestore/oneDriveForBusinessBrowseSessions` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgSolutionBackupRestoreOneDriveForBusinessBrowseSession, New-MgBetaSolutionBackupRestoreOneDriveForBusinessBrowseSession |
| GET | `/solutions/backupRestore/oneDriveForBusinessBrowseSessions/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSolutionBackupRestoreOneDriveForBusinessBrowseSession, Get-MgBetaSolutionBackupRestoreOneDriveForBusinessBrowseSession |
| POST | `/solutions/backupRestore/oneDriveForBusinessBrowseSessions/{id}/browse` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/solutions/backupRestore/oneDriveForBusinessRestoreSessions` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgSolutionBackupRestoreOneDriveForBusinessRestoreSession, New-MgBetaSolutionBackupRestoreOneDriveForBusinessRestoreSession |
| PATCH | `/solutions/backupRestore/oneDriveForBusinessRestoreSessions/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgSolutionBackupRestoreOneDriveForBusinessRestoreSession, Update-MgBetaSolutionBackupRestoreOneDriveForBusinessRestoreSession |
| POST | `/solutions/backupRestore/oneDriveForBusinessRestoreSessions/{id}/driveRestoreArtifactsBulkAdditionRequests` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgSolutionBackupRestoreOneDriveForBusinessRestoreSessionDriveRestoreArtifactBulkAdditionRequest, New-MgBetaSolutionBackupRestoreOneDriveForBusinessRestoreSessionDriveRestoreArtifactBulkAdditionRequest |
| DELETE | `/solutions/backupRestore/oneDriveForBusinessRestoreSessions/{id}/driveRestoreArtifactsBulkAdditionRequests/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgSolutionBackupRestoreOneDriveForBusinessRestoreSessionDriveRestoreArtifactBulkAdditionRequest, Remove-MgBetaSolutionBackupRestoreOneDriveForBusinessRestoreSessionDriveRestoreArtifactBulkAdditionRequest |
| GET | `/solutions/backupRestore/oneDriveForBusinessRestoreSessions/{id}/granularDriveRestoreArtifacts` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSolutionBackupRestoreOneDriveForBusinessRestoreSessionGranularDriveRestoreArtifact, Get-MgBetaSolutionBackupRestoreOneDriveForBusinessRestoreSessionGranularDriveRestoreArtifact |
| GET | `/solutions/backupRestore/restorePoints?$expand=protectionUnit($filter=ideq'{id}')&$filter=protectionDateTimeltYYYY-MM-DDTHH:mm:ssZ` | beta | Application, Delegated |  | BackupRestore-Search.Read.All (Application) | Get-MgBetaSolutionBackupRestorePoint |
| GET | `/solutions/backupRestore/restoreSessions` | v1.0, beta | Application, Delegated |  | BackupRestore-Restore.Read.All (Application) | Get-MgSolutionBackupRestoreSession, Get-MgBetaSolutionBackupRestoreSession |
| DELETE | `/solutions/backupRestore/restoreSessions/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgSolutionBackupRestoreSession, Remove-MgBetaSolutionBackupRestoreSession |
| POST | `/solutions/backupRestore/restoreSessions/{id}/activate` | v1.0, beta | Application, Delegated | Application, Delegated |  | Initialize-MgSolutionBackupRestoreSession, Initialize-MgBetaSolutionBackupRestoreSession |
| GET | `/solutions/backupRestore/sharePointBrowseSessions` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSolutionBackupRestoreSharePointBrowseSession, Get-MgBetaSolutionBackupRestoreSharePointBrowseSession |
| POST | `/solutions/backupRestore/sharePointBrowseSessions` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgSolutionBackupRestoreSharePointBrowseSession, New-MgBetaSolutionBackupRestoreSharePointBrowseSession |
| GET | `/solutions/backupRestore/sharePointBrowseSessions/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSolutionBackupRestoreSharePointBrowseSession, Get-MgBetaSolutionBackupRestoreSharePointBrowseSession |
| POST | `/solutions/backupRestore/sharePointBrowseSessions/{id}/browse` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/solutions/backupRestore/sharePointRestoreSessions` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgSolutionBackupRestoreSharePointRestoreSession, New-MgBetaSolutionBackupRestoreSharePointRestoreSession |
| PATCH | `/solutions/backupRestore/sharePointRestoreSessions/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgSolutionBackupRestoreSharePointRestoreSession, Update-MgBetaSolutionBackupRestoreSharePointRestoreSession |
| GET | `/solutions/backupRestore/sharePointRestoreSessions/{id}/granularSiteRestoreArtifacts` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSolutionBackupRestoreSharePointRestoreSessionGranularSiteRestoreArtifact, Get-MgBetaSolutionBackupRestoreSharePointRestoreSessionGranularSiteRestoreArtifact |
| POST | `/solutions/backupRestore/sharePointRestoreSessions/{id}/siteRestoreArtifactsBulkAdditionRequests` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgSolutionBackupRestoreSharePointRestoreSessionSiteRestoreArtifactBulkAdditionRequest, New-MgBetaSolutionBackupRestoreSharePointRestoreSessionSiteRestoreArtifactBulkAdditionRequest |
| DELETE | `/solutions/backupRestore/sharePointRestoreSessions/{id}/siteRestoreArtifactsBulkAdditionRequests/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgSolutionBackupRestoreSharePointRestoreSessionSiteRestoreArtifactBulkAdditionRequest, Remove-MgBetaSolutionBackupRestoreSharePointRestoreSessionSiteRestoreArtifactBulkAdditionRequest |
| GET | `/solutions/backupRestore/teamsRestoreSessions/{id}/granularTeamsRestoreArtifacts` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [browseQueryResponseItem](https://learn.microsoft.com/graph/api/resources/browsequeryresponseitem?view=graph-rest-1.0)
- [browseSessionBase](https://learn.microsoft.com/graph/api/resources/browsesessionbase?view=graph-rest-1.0)
- [driveRestoreArtifact](https://learn.microsoft.com/graph/api/resources/driverestoreartifact?view=graph-rest-1.0)
- [driveRestoreArtifactsBulkAdditionRequest](https://learn.microsoft.com/graph/api/resources/driverestoreartifactsbulkadditionrequest?view=graph-rest-1.0)
- [enums](https://learn.microsoft.com/graph/api/resources/enums?view=graph-rest-1.0)
- [exchangeRestoreSession](https://learn.microsoft.com/graph/api/resources/exchangerestoresession?view=graph-rest-1.0)
- [granularDriveRestoreArtifact](https://learn.microsoft.com/graph/api/resources/granulardriverestoreartifact?view=graph-rest-1.0)
- [granularMailboxRestoreArtifact](https://learn.microsoft.com/graph/api/resources/granularmailboxrestoreartifact?view=graph-rest-1.0)
- [granularSiteRestoreArtifact](https://learn.microsoft.com/graph/api/resources/granularsiterestoreartifact?view=graph-rest-1.0)
- [mailboxRestoreArtifact](https://learn.microsoft.com/graph/api/resources/mailboxrestoreartifact?view=graph-rest-1.0)
- [mailboxRestoreArtifactsBulkAdditionRequest](https://learn.microsoft.com/graph/api/resources/mailboxrestoreartifactsbulkadditionrequest?view=graph-rest-1.0)
- [oneDriveForBusinessBrowseSession](https://learn.microsoft.com/graph/api/resources/onedriveforbusinessbrowsesession?view=graph-rest-1.0)
- [oneDriveForBusinessRestoreSession](https://learn.microsoft.com/graph/api/resources/onedriveforbusinessrestoresession?view=graph-rest-1.0)
- [protectionUnitBase](https://learn.microsoft.com/graph/api/resources/protectionunitbase?view=graph-rest-1.0)
- [restorePoint](https://learn.microsoft.com/graph/api/resources/restorepoint?view=graph-rest-1.0)
- [restoreSessionBase](https://learn.microsoft.com/graph/api/resources/restoresessionbase?view=graph-rest-1.0)
- [sharePointBrowseSession](https://learn.microsoft.com/graph/api/resources/sharepointbrowsesession?view=graph-rest-1.0)
- [sharePointRestoreSession](https://learn.microsoft.com/graph/api/resources/sharepointrestoresession?view=graph-rest-1.0)
- [siteRestoreArtifact](https://learn.microsoft.com/graph/api/resources/siterestoreartifact?view=graph-rest-1.0)
- [siteRestoreArtifactsBulkAdditionRequest](https://learn.microsoft.com/graph/api/resources/siterestoreartifactsbulkadditionrequest?view=graph-rest-1.0)
