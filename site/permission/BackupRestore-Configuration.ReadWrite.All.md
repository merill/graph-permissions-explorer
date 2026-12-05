# BackupRestore-Configuration.ReadWrite.All

> Allows the app to read and update the backup configuration, and list of Microsoft 365 service resources to be backed-up, on behalf of the signed in user.

Source: https://graphpermissions.merill.net/permission/BackupRestore-Configuration.ReadWrite.All.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Read and edit all backup configuration policies
- Description: Allows the app to read and update the backup configuration, and list of Microsoft 365 service resources to be backed-up, without a signed-in user.
- ID: 18133149-5489-40ac-80f0-4b6fa85f6cdc
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

### Delegated

- Display name: Read and edit backup configuration policies
- Description: Allows the app to read and update the backup configuration, and list of Microsoft 365 service resources to be backed-up, on behalf of the signed in user.
- ID: a0244d16-171c-4496-8ffb-7b9b6954d339
- Admin consent required: Yes
- Microsoft privilege level: unknown

## APIs (119)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/backupRestore/channelProtectionUnits` | beta | Application, Delegated |  | BackupRestore-Configuration.Read.All (Application) |  |
| GET | `/backupRestore/driveProtectionUnits` | beta | Application, Delegated |  | BackupRestore-Configuration.Read.All (Application) |  |
| PATCH | `/backupRestore/driveProtectionUnits/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/backupRestore/entraProtectionPolicies` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/backupRestore/entraProtectionPolicies` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/backupRestore/entraProtectionPolicies` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/backupRestore/entraProtectionPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/backupRestore/entraProtectionPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/backupRestore/entraProtectionPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/backupRestore/exchangeProtectionPolicies` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/backupRestore/exchangeProtectionPolicies` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/backupRestore/exchangeProtectionPolicies` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/backupRestore/exchangeProtectionPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/backupRestore/exchangeProtectionPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/backupRestore/exchangeProtectionPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/backupRestore/exchangeProtectionPolicies/{id}/mailboxProtectionUnits` | beta | Application, Delegated |  | BackupRestore-Configuration.Read.All (Application) |  |
| GET | `/backupRestore/exchangeProtectionPolicies/{id}/mailboxProtectionUnitsBulkAdditionJobs` | beta | Application, Delegated |  | BackupRestore-Configuration.Read.All (Application) |  |
| POST | `/backupRestore/exchangeProtectionPolicies/{id}/mailboxProtectionUnitsBulkAdditionJobs` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/backupRestore/exchangeProtectionPolicies/{id}/mailboxProtectionUnitsBulkAdditionJobs/{id}` | beta | Application, Delegated |  | BackupRestore-Configuration.Read.All (Application) |  |
| GET | `/backupRestore/mailboxProtectionUnits` | beta | Application, Delegated |  | BackupRestore-Configuration.Read.All (Application) |  |
| PATCH | `/backupRestore/mailboxProtectionUnits/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/backupRestore/oneDriveForBusinessProtectionPolicies` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/backupRestore/oneDriveForBusinessProtectionPolicies` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/backupRestore/oneDriveForBusinessProtectionPolicies` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/backupRestore/oneDriveForBusinessProtectionPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/backupRestore/oneDriveForBusinessProtectionPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/backupRestore/oneDriveForBusinessProtectionPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/backupRestore/oneDriveForBusinessProtectionPolicies/{id}/driveProtectionUnits` | beta | Application, Delegated |  | BackupRestore-Configuration.Read.All (Application) |  |
| GET | `/backupRestore/oneDriveForBusinessProtectionPolicies/{id}/driveProtectionUnitsBulkAdditionJobs` | beta | Application, Delegated |  | BackupRestore-Configuration.Read.All (Application) |  |
| POST | `/backupRestore/oneDriveForBusinessProtectionPolicies/{id}/driveProtectionUnitsBulkAdditionJobs` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/backupRestore/oneDriveForBusinessProtectionPolicies/{id}/driveProtectionUnitsBulkAdditionJobs/{id}` | beta | Application, Delegated |  | BackupRestore-Configuration.Read.All (Application) |  |
| GET | `/backupRestore/protectionPolicies` | beta | Application, Delegated |  | BackupRestore-Configuration.Read.All (Application) |  |
| GET | `/backupRestore/protectionPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/backupRestore/protectionPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/backupRestore/protectionPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/backupRestore/protectionPolicies/{id}/activate` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/backupRestore/protectionPolicies/{id}/deactivate` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/backupRestore/protectionUnits` | beta | Application, Delegated |  | BackupRestore-Configuration.Read.All (Application) |  |
| GET | `/backupRestore/protectionUnits/{id}` | beta | Application, Delegated |  | BackupRestore-Configuration.Read.All (Application) |  |
| POST | `/backupRestore/protectionUnits/{id}/cancelOffboard` | beta | Delegated | Delegated |  |  |
| POST | `/backupRestore/protectionUnits/{id}/offboard` | beta | Delegated | Delegated |  |  |
| GET | `/backupRestore/sharePointProtectionPolicies` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/backupRestore/sharePointProtectionPolicies` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/backupRestore/sharePointProtectionPolicies` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/backupRestore/sharePointProtectionPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/backupRestore/sharePointProtectionPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/backupRestore/sharePointProtectionPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/backupRestore/sharePointProtectionPolicies/{id}/siteProtectionUnits` | beta | Application, Delegated |  | BackupRestore-Configuration.Read.All (Application) |  |
| GET | `/backupRestore/sharePointProtectionPolicies/{id}/siteProtectionUnitsBulkAdditionJobs` | beta | Application, Delegated |  | BackupRestore-Configuration.Read.All (Application) |  |
| POST | `/backupRestore/sharePointProtectionPolicies/{id}/siteProtectionUnitsBulkAdditionJobs` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/backupRestore/sharePointProtectionPolicies/{id}/siteProtectionUnitsBulkAdditionJobs/{id}` | beta | Application, Delegated |  | BackupRestore-Configuration.Read.All (Application) |  |
| GET | `/backupRestore/siteProtectionUnits` | beta | Application, Delegated |  | BackupRestore-Configuration.Read.All (Application) |  |
| PATCH | `/backupRestore/siteProtectionUnits/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/backupRestore/teamProtectionUnits` | beta | Application, Delegated |  | BackupRestore-Configuration.Read.All (Application) |  |
| GET | `/backupRestore/teamsProtectionPolicies` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/backupRestore/teamsProtectionPolicies` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/backupRestore/teamsProtectionPolicies` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/backupRestore/teamsProtectionPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/backupRestore/teamsProtectionPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/backupRestore/teamsProtectionPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/backupRestore/teamsProtectionPolicies/{id}/teamProtectionUnits` | beta | Application, Delegated |  | BackupRestore-Configuration.Read.All (Application) |  |
| GET | `/backupRestore/teamsProtectionPolicies/{id}/teamProtectionUnitsBulkAdditionJobs` | beta | Application, Delegated |  | BackupRestore-Configuration.Read.All (Application) |  |
| POST | `/backupRestore/teamsProtectionPolicies/{id}/teamProtectionUnitsBulkAdditionJobs` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/backupRestore/teamsProtectionPolicies/{id}/teamProtectionUnitsBulkAdditionJobs/{id}` | beta | Application, Delegated |  | BackupRestore-Configuration.Read.All (Application) |  |
| POST | `/solutions/backupRestore/exchangeProtectionPolicies/` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgSolutionBackupRestoreExchangeProtectionPolicy, New-MgBetaSolutionBackupRestoreExchangeProtectionPolicy |
| PATCH | `/solutions/backupRestore/exchangeProtectionPolicies/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgSolutionBackupRestoreExchangeProtectionPolicy, Update-MgBetaSolutionBackupRestoreExchangeProtectionPolicy |
| GET | `/solutions/backupRestore/exchangeProtectionPolicies/{id}/mailboxExclusionUnits` | beta | Application, Delegated |  | BackupRestore-Configuration.Read.All (Application) | Get-MgBetaSolutionBackupRestoreExchangeProtectionPolicyMailboxExclusionUnit |
| GET | `/solutions/backupRestore/exchangeProtectionPolicies/{id}/mailboxExclusionUnitsBulkAdditionJobs` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSolutionBackupRestoreExchangeProtectionPolicyMailboxExclusionUnitBulkAdditionJob |
| POST | `/solutions/backupRestore/exchangeProtectionPolicies/{id}/mailboxExclusionUnitsBulkAdditionJobs` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/solutions/backupRestore/exchangeProtectionPolicies/{id}/mailboxExclusionUnitsBulkAdditionJobs/{id}` | beta | Application, Delegated |  | BackupRestore-Configuration.Read.All (Application) | Get-MgBetaSolutionBackupRestoreExchangeProtectionPolicyMailboxExclusionUnitBulkAdditionJob |
| GET | `/solutions/backupRestore/exchangeProtectionPolicies/{id}/mailboxInclusionRules` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSolutionBackupRestoreExchangeProtectionPolicyMailboxInclusionRule, Get-MgBetaSolutionBackupRestoreExchangeProtectionPolicyMailboxInclusionRule |
| POST | `/solutions/backupRestore/exchangeProtectionPolicies/{id}/mailboxInclusionRules` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/solutions/backupRestore/exchangeProtectionPolicies/{id}/mailboxInclusionRules/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSolutionBackupRestoreExchangeProtectionPolicyMailboxInclusionRule, Get-MgBetaSolutionBackupRestoreExchangeProtectionPolicyMailboxInclusionRule |
| PATCH | `/solutions/backupRestore/exchangeProtectionPolicies/{id}/mailboxInclusionRules/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/solutions/backupRestore/exchangeProtectionPolicies/{id}/mailboxInclusionRules/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/solutions/backupRestore/exchangeProtectionPolicies/{id}/mailboxInclusionRules/{id}/deleteAndUnprotect` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/solutions/backupRestore/exchangeProtectionPolicies/{id}/mailboxInclusionRules/{id}/run` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/solutions/backupRestore/oneDriveForBusinessProtectionPolicies` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgSolutionBackupRestoreOneDriveForBusinessProtectionPolicy, New-MgBetaSolutionBackupRestoreOneDriveForBusinessProtectionPolicy |
| PATCH | `/solutions/backupRestore/oneDriveForBusinessProtectionPolicies/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgSolutionBackupRestoreOneDriveForBusinessProtectionPolicy, Update-MgBetaSolutionBackupRestoreOneDriveForBusinessProtectionPolicy |
| GET | `/solutions/backupRestore/oneDriveForBusinessProtectionPolicies/{id}/driveExclusionUnits` | beta | Application, Delegated |  | BackupRestore-Configuration.Read.All (Application) | Get-MgBetaSolutionBackupRestoreOneDriveForBusinessProtectionPolicyDriveExclusionUnit |
| GET | `/solutions/backupRestore/oneDriveForBusinessProtectionPolicies/{id}/driveExclusionUnitsBulkAdditionJobs` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSolutionBackupRestoreOneDriveForBusinessProtectionPolicyDriveExclusionUnitBulkAdditionJob |
| POST | `/solutions/backupRestore/oneDriveForBusinessProtectionPolicies/{id}/driveExclusionUnitsBulkAdditionJobs` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/solutions/backupRestore/oneDriveForBusinessProtectionPolicies/{id}/driveExclusionUnitsBulkAdditionJobs/{id}` | beta | Application, Delegated |  | BackupRestore-Configuration.Read.All (Application) | Get-MgBetaSolutionBackupRestoreOneDriveForBusinessProtectionPolicyDriveExclusionUnitBulkAdditionJob |
| GET | `/solutions/backupRestore/oneDriveForBusinessProtectionPolicies/{id}/driveInclusionRules` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSolutionBackupRestoreOneDriveForBusinessProtectionPolicyDriveInclusionRule, Get-MgBetaSolutionBackupRestoreOneDriveForBusinessProtectionPolicyDriveInclusionRule |
| POST | `/solutions/backupRestore/oneDriveForBusinessProtectionPolicies/{id}/driveInclusionRules` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/solutions/backupRestore/oneDriveForBusinessProtectionPolicies/{id}/driveInclusionRules/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSolutionBackupRestoreOneDriveForBusinessProtectionPolicyDriveInclusionRule, Get-MgBetaSolutionBackupRestoreOneDriveForBusinessProtectionPolicyDriveInclusionRule |
| PATCH | `/solutions/backupRestore/oneDriveForBusinessProtectionPolicies/{id}/driveInclusionRules/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/solutions/backupRestore/oneDriveForBusinessProtectionPolicies/{id}/driveInclusionRules/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/solutions/backupRestore/oneDriveForBusinessProtectionPolicies/{id}/driveInclusionRules/{id}/deleteAndUnprotect` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/solutions/backupRestore/oneDriveForBusinessProtectionPolicies/{id}/driveInclusionRules/{id}/run` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/solutions/backupRestore/protectionPolicies/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgSolutionBackupRestoreProtectionPolicy, Remove-MgBetaSolutionBackupRestoreProtectionPolicy |
| POST | `/solutions/backupRestore/protectionPolicies/{id}/activate` | v1.0, beta | Application, Delegated | Application, Delegated |  | Initialize-MgSolutionBackupRestoreProtectionPolicy, Initialize-MgBetaSolutionBackupRestoreProtectionPolicy |
| POST | `/solutions/backupRestore/protectionPolicies/{id}/deactivate` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgDeactivateSolutionBackupRestoreProtectionPolicy, Invoke-MgBetaDeactivateSolutionBackupRestoreProtectionPolicy |
| POST | `/solutions/backupRestore/protectionUnits/{id}/cancelOffboard` | v1.0, beta | Delegated | Delegated |  | Stop-MgSolutionBackupRestoreProtectionUnitOffboard, Stop-MgBetaSolutionBackupRestoreProtectionUnitOffboard |
| POST | `/solutions/backupRestore/protectionUnits/{id}/offboard` | v1.0, beta | Delegated | Delegated |  | Invoke-MgOffboardSolutionBackupRestoreProtectionUnit, Invoke-MgBetaOffboardSolutionBackupRestoreProtectionUnit |
| POST | `/solutions/backupRestore/sharePointProtectionPolicies/` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgSolutionBackupRestoreSharePointProtectionPolicy, New-MgBetaSolutionBackupRestoreSharePointProtectionPolicy |
| PATCH | `/solutions/backupRestore/sharePointProtectionPolicies/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgSolutionBackupRestoreSharePointProtectionPolicy, Update-MgBetaSolutionBackupRestoreSharePointProtectionPolicy |
| GET | `/solutions/backupRestore/sharePointProtectionPolicies/{id}/siteExclusionUnits` | beta | Application, Delegated |  | BackupRestore-Configuration.Read.All (Application) | Get-MgBetaSolutionBackupRestoreSharePointProtectionPolicySiteExclusionUnit |
| GET | `/solutions/backupRestore/sharePointProtectionPolicies/{id}/siteExclusionUnitsBulkAdditionJobs` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSolutionBackupRestoreSharePointProtectionPolicySiteExclusionUnitBulkAdditionJob |
| POST | `/solutions/backupRestore/sharePointProtectionPolicies/{id}/siteExclusionUnitsBulkAdditionJobs` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/solutions/backupRestore/sharePointProtectionPolicies/{id}/siteExclusionUnitsBulkAdditionJobs/{id}` | beta | Application, Delegated |  | BackupRestore-Configuration.Read.All (Application) | Get-MgBetaSolutionBackupRestoreSharePointProtectionPolicySiteExclusionUnitBulkAdditionJob |
| GET | `/solutions/backupRestore/sharePointProtectionPolicies/{id}/siteInclusionRules` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSolutionBackupRestoreSharePointProtectionPolicySiteInclusionRule, Get-MgBetaSolutionBackupRestoreSharePointProtectionPolicySiteInclusionRule |
| POST | `/solutions/backupRestore/sharePointProtectionPolicies/{id}/siteInclusionRules` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/solutions/backupRestore/sharePointProtectionPolicies/{id}/siteInclusionRules/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSolutionBackupRestoreSharePointProtectionPolicySiteInclusionRule, Get-MgBetaSolutionBackupRestoreSharePointProtectionPolicySiteInclusionRule |
| PATCH | `/solutions/backupRestore/sharePointProtectionPolicies/{id}/siteInclusionRules/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/solutions/backupRestore/sharePointProtectionPolicies/{id}/siteInclusionRules/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/solutions/backupRestore/sharePointProtectionPolicies/{id}/siteInclusionRules/{id}/deleteAndUnprotect` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/solutions/backupRestore/sharePointProtectionPolicies/{id}/siteInclusionRules/{id}/run` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/solutions/backupRestore/teamsProtectionPolicies/{id}/teamExclusionUnits` | v1.0, beta | Application, Delegated |  | BackupRestore-Configuration.Read.All (Application) |  |
| GET | `/solutions/backupRestore/teamsProtectionPolicies/{id}/teamExclusionUnitsBulkAdditionJobs` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/solutions/backupRestore/teamsProtectionPolicies/{id}/teamExclusionUnitsBulkAdditionJobs` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/solutions/backupRestore/teamsProtectionPolicies/{id}/teamExclusionUnitsBulkAdditionJobs/{id}` | v1.0, beta | Application, Delegated |  | BackupRestore-Configuration.Read.All (Application) |  |
| GET | `/solutions/backupRestore/teamsProtectionPolicies/{id}/teamInclusionRules` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/solutions/backupRestore/teamsProtectionPolicies/{id}/teamInclusionRules` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/solutions/backupRestore/teamsProtectionPolicies/{id}/teamInclusionRules/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/solutions/backupRestore/teamsProtectionPolicies/{id}/teamInclusionRules/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/solutions/backupRestore/teamsProtectionPolicies/{id}/teamInclusionRules/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/solutions/backupRestore/teamsProtectionPolicies/{id}/teamInclusionRules/{id}/deleteAndUnprotect` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/solutions/backupRestore/teamsProtectionPolicies/{id}/teamInclusionRules/{id}/run` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [driveExclusionUnit](https://learn.microsoft.com/graph/api/resources/driveexclusionunit?view=graph-rest-1.0)
- [driveExclusionUnitsBulkAdditionJob](https://learn.microsoft.com/graph/api/resources/driveexclusionunitsbulkadditionjob?view=graph-rest-1.0)
- [driveProtectionRule](https://learn.microsoft.com/graph/api/resources/driveprotectionrule?view=graph-rest-1.0)
- [driveProtectionUnit](https://learn.microsoft.com/graph/api/resources/driveprotectionunit?view=graph-rest-1.0)
- [enums](https://learn.microsoft.com/graph/api/resources/enums?view=graph-rest-1.0)
- [exchangeProtectionPolicy](https://learn.microsoft.com/graph/api/resources/exchangeprotectionpolicy?view=graph-rest-1.0)
- [mailboxExclusionUnit](https://learn.microsoft.com/graph/api/resources/mailboxexclusionunit?view=graph-rest-1.0)
- [mailboxExclusionUnitsBulkAdditionJob](https://learn.microsoft.com/graph/api/resources/mailboxexclusionunitsbulkadditionjob?view=graph-rest-1.0)
- [mailboxProtectionRule](https://learn.microsoft.com/graph/api/resources/mailboxprotectionrule?view=graph-rest-1.0)
- [mailboxProtectionUnit](https://learn.microsoft.com/graph/api/resources/mailboxprotectionunit?view=graph-rest-1.0)
- [oneDriveForBusinessProtectionPolicy](https://learn.microsoft.com/graph/api/resources/onedriveforbusinessprotectionpolicy?view=graph-rest-1.0)
- [protectionPolicyBase](https://learn.microsoft.com/graph/api/resources/protectionpolicybase?view=graph-rest-1.0)
- [protectionRuleBase](https://learn.microsoft.com/graph/api/resources/protectionrulebase?view=graph-rest-1.0)
- [protectionUnitBase](https://learn.microsoft.com/graph/api/resources/protectionunitbase?view=graph-rest-1.0)
- [retentionSetting](https://learn.microsoft.com/graph/api/resources/retentionsetting?view=graph-rest-1.0)
- [sharePointProtectionPolicy](https://learn.microsoft.com/graph/api/resources/sharepointprotectionpolicy?view=graph-rest-1.0)
- [site](https://learn.microsoft.com/graph/api/resources/site?view=graph-rest-1.0)
- [siteExclusionUnit](https://learn.microsoft.com/graph/api/resources/siteexclusionunit?view=graph-rest-1.0)
- [siteExclusionUnitsBulkAdditionJob](https://learn.microsoft.com/graph/api/resources/siteexclusionunitsbulkadditionjob?view=graph-rest-1.0)
- [siteProtectionRule](https://learn.microsoft.com/graph/api/resources/siteprotectionrule?view=graph-rest-1.0)
- [siteProtectionUnit](https://learn.microsoft.com/graph/api/resources/siteprotectionunit?view=graph-rest-1.0)
