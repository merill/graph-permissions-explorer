# BackupRestore-Restore.Read.All

> Allows the app to read restore sessions, on behalf of the signed in user.

Source: https://graphpermissions.merill.net/permission/BackupRestore-Restore.Read.All.html
Data checked: 2026-12-07

## Permission types

### Application

- Display name: Read all restore sessions
- Description: Allows the app to read all restore sessions, without a signed-in user.
- ID: 87853aa5-0372-4710-b34b-cef27bb7156e
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

### Delegated

- Display name: Read restore sessions
- Description: Allows the app to read restore sessions, on behalf of the signed in user.
- ID: 94b36f78-434f-4904-8c08-421d9a9c1dc2
- Admin consent required: Yes
- Microsoft privilege level: unknown

## APIs (27)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/backupRestore/exchangeRestoreSessions` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/backupRestore/exchangeRestoreSessions/{id}/mailboxRestoreArtifacts` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/backupRestore/exchangeRestoreSessions/{id}/mailboxRestoreArtifactsBulkAdditionRequests` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/backupRestore/oneDriveForBusinessRestoreSessions` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/backupRestore/oneDriveForBusinessRestoreSessions/{id}/driveRestoreArtifacts` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/backupRestore/oneDriveForBusinessRestoreSessions/{id}/driveRestoreArtifactsBulkAdditionRequests` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/backupRestore/restoreSessions` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/backupRestore/restoreSessions/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/backupRestore/sharepointRestoreSessions` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/backupRestore/sharepointRestoreSessions/{id}/siteRestoreArtifacts` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/backupRestore/sharepointRestoreSessions/{id}/siteRestoreArtifactsBulkAdditionRequests` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/backupRestore/teamsRestoreSessions` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/backupRestore/teamsRestoreSessions/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/backupRestore/teamsRestoreSessions/{id}/granularTeamsRestoreArtifacts` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/backupRestore/teamsRestoreSessions/{id}/teamsRestoreArtifacts` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/solutions/backupRestore/exchangeRestoreSessions/{id}/mailboxRestoreArtifacts` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSolutionBackupRestoreExchangeRestoreSessionMailboxRestoreArtifact, Get-MgBetaSolutionBackupRestoreExchangeRestoreSessionMailboxRestoreArtifact |
| GET | `/solutions/backupRestore/exchangeRestoreSessions/{id}/mailboxRestoreArtifactsBulkAdditionRequests` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSolutionBackupRestoreExchangeRestoreSessionMailboxRestoreArtifactBulkAdditionRequest, Get-MgBetaSolutionBackupRestoreExchangeRestoreSessionMailboxRestoreArtifactBulkAdditionRequest |
| GET | `/solutions/backupRestore/exchangeRestoreSessions/{id}/mailboxRestoreArtifactsBulkAdditionRequests/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSolutionBackupRestoreExchangeRestoreSessionMailboxRestoreArtifactBulkAdditionRequest, Get-MgBetaSolutionBackupRestoreExchangeRestoreSessionMailboxRestoreArtifactBulkAdditionRequest |
| GET | `/solutions/backupRestore/oneDriveForBusinessRestoreSessions/{id}/driveRestoreArtifacts` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSolutionBackupRestoreOneDriveForBusinessRestoreSessionDriveRestoreArtifact, Get-MgBetaSolutionBackupRestoreOneDriveForBusinessRestoreSessionDriveRestoreArtifact |
| GET | `/solutions/backupRestore/oneDriveForBusinessRestoreSessions/{id}/driveRestoreArtifactsBulkAdditionRequests` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSolutionBackupRestoreOneDriveForBusinessRestoreSessionDriveRestoreArtifactBulkAdditionRequest, Get-MgBetaSolutionBackupRestoreOneDriveForBusinessRestoreSessionDriveRestoreArtifactBulkAdditionRequest |
| GET | `/solutions/backupRestore/oneDriveForBusinessRestoreSessions/{id}/driveRestoreArtifactsBulkAdditionRequests/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSolutionBackupRestoreOneDriveForBusinessRestoreSessionDriveRestoreArtifactBulkAdditionRequest, Get-MgBetaSolutionBackupRestoreOneDriveForBusinessRestoreSessionDriveRestoreArtifactBulkAdditionRequest |
| GET | `/solutions/backupRestore/restorePoints?$expand=protectionUnit($filter=ideq'{id}')&$filter=protectionDateTimeltYYYY-MM-DDTHH:mm:ssZ` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSolutionBackupRestorePoint |
| GET | `/solutions/backupRestore/restoreSessions` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSolutionBackupRestoreSession, Get-MgBetaSolutionBackupRestoreSession |
| GET | `/solutions/backupRestore/restoreSessions/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSolutionBackupRestoreSession, Get-MgBetaSolutionBackupRestoreSession |
| GET | `/solutions/backupRestore/sharePointRestoreSessions/{id}/siteRestoreArtifacts` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSolutionBackupRestoreSharePointRestoreSessionSiteRestoreArtifact, Get-MgBetaSolutionBackupRestoreSharePointRestoreSessionSiteRestoreArtifact |
| GET | `/solutions/backupRestore/sharePointRestoreSessions/{id}/siteRestoreArtifactsBulkAdditionRequests` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSolutionBackupRestoreSharePointRestoreSessionSiteRestoreArtifactBulkAdditionRequest, Get-MgBetaSolutionBackupRestoreSharePointRestoreSessionSiteRestoreArtifactBulkAdditionRequest |
| GET | `/solutions/backupRestore/sharePointRestoreSessions/{id}/siteRestoreArtifactsBulkAdditionRequests/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSolutionBackupRestoreSharePointRestoreSessionSiteRestoreArtifactBulkAdditionRequest, Get-MgBetaSolutionBackupRestoreSharePointRestoreSessionSiteRestoreArtifactBulkAdditionRequest |

## Data it exposes

- [driveRestoreArtifact](https://learn.microsoft.com/graph/api/resources/driverestoreartifact?view=graph-rest-1.0)
- [driveRestoreArtifactsBulkAdditionRequest](https://learn.microsoft.com/graph/api/resources/driverestoreartifactsbulkadditionrequest?view=graph-rest-1.0)
- [exchangeRestoreSession](https://learn.microsoft.com/graph/api/resources/exchangerestoresession?view=graph-rest-1.0)
- [mailboxRestoreArtifact](https://learn.microsoft.com/graph/api/resources/mailboxrestoreartifact?view=graph-rest-1.0)
- [mailboxRestoreArtifactsBulkAdditionRequest](https://learn.microsoft.com/graph/api/resources/mailboxrestoreartifactsbulkadditionrequest?view=graph-rest-1.0)
- [oneDriveForBusinessRestoreSession](https://learn.microsoft.com/graph/api/resources/onedriveforbusinessrestoresession?view=graph-rest-1.0)
- [restorePoint](https://learn.microsoft.com/graph/api/resources/restorepoint?view=graph-rest-1.0)
- [restoreSessionBase](https://learn.microsoft.com/graph/api/resources/restoresessionbase?view=graph-rest-1.0)
- [sharePointRestoreSession](https://learn.microsoft.com/graph/api/resources/sharepointrestoresession?view=graph-rest-1.0)
- [siteRestoreArtifact](https://learn.microsoft.com/graph/api/resources/siterestoreartifact?view=graph-rest-1.0)
- [siteRestoreArtifactsBulkAdditionRequest](https://learn.microsoft.com/graph/api/resources/siterestoreartifactsbulkadditionrequest?view=graph-rest-1.0)
