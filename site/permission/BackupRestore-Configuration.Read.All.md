# BackupRestore-Configuration.Read.All

> Allows the app to read the backup configuration, and list of Microsoft 365 service resources to be backed-up, on behalf of the signed in user.

Source: https://graphpermissions.merill.net/permission/BackupRestore-Configuration.Read.All.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Read all backup configuration policies
- Description: Allows the app to read all backup configurations, and lists of Microsoft 365 service resources to be backed-up, without a signed-in user.
- ID: 5fbb5982-3230-4882-93c0-2167523ce0c2
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

### Delegated

- Display name: Read backup configuration policies
- Description: Allows the app to read the backup configuration, and list of Microsoft 365 service resources to be backed-up, on behalf of the signed in user.
- ID: 444ed4b6-0554-4dc6-8e9c-3f9a34ee3ff6
- Admin consent required: Yes
- Microsoft privilege level: unknown

## APIs (74)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/backupRestore/channelProtectionUnits` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/backupRestore/driveProtectionUnits` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/backupRestore/entraProtectionPolicies` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/backupRestore/entraProtectionPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/backupRestore/exchangeProtectionPolicies` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/backupRestore/exchangeProtectionPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/backupRestore/exchangeProtectionPolicies/{id}/mailboxProtectionUnits` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/backupRestore/exchangeProtectionPolicies/{id}/mailboxProtectionUnitsBulkAdditionJobs` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/backupRestore/exchangeProtectionPolicies/{id}/mailboxProtectionUnitsBulkAdditionJobs/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/backupRestore/mailboxProtectionUnits` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/backupRestore/oneDriveForBusinessProtectionPolicies` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/backupRestore/oneDriveForBusinessProtectionPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/backupRestore/oneDriveForBusinessProtectionPolicies/{id}/driveProtectionUnits` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/backupRestore/oneDriveForBusinessProtectionPolicies/{id}/driveProtectionUnitsBulkAdditionJobs` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/backupRestore/oneDriveForBusinessProtectionPolicies/{id}/driveProtectionUnitsBulkAdditionJobs/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/backupRestore/protectionPolicies` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/backupRestore/protectionPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/backupRestore/protectionUnits` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/backupRestore/protectionUnits/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/backupRestore/sharePointProtectionPolicies` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/backupRestore/sharePointProtectionPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/backupRestore/sharePointProtectionPolicies/{id}/siteProtectionUnits` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/backupRestore/sharePointProtectionPolicies/{id}/siteProtectionUnitsBulkAdditionJobs` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/backupRestore/sharePointProtectionPolicies/{id}/siteProtectionUnitsBulkAdditionJobs/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/backupRestore/siteProtectionUnits` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/backupRestore/teamProtectionUnits` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/backupRestore/teamsProtectionPolicies` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/backupRestore/teamsProtectionPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/backupRestore/teamsProtectionPolicies/{id}/teamProtectionUnits` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/backupRestore/teamsProtectionPolicies/{id}/teamProtectionUnitsBulkAdditionJobs` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/backupRestore/teamsProtectionPolicies/{id}/teamProtectionUnitsBulkAdditionJobs/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/solutions/backupRestore/exchangeProtectionPolicies/{id}/mailboxExclusionUnits` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSolutionBackupRestoreExchangeProtectionPolicyMailboxExclusionUnit |
| GET | `/solutions/backupRestore/exchangeProtectionPolicies/{id}/mailboxExclusionUnits/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSolutionBackupRestoreExchangeProtectionPolicyMailboxExclusionUnit |
| GET | `/solutions/backupRestore/exchangeProtectionPolicies/{id}/mailboxExclusionUnitsBulkAdditionJobs` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSolutionBackupRestoreExchangeProtectionPolicyMailboxExclusionUnitBulkAdditionJob |
| GET | `/solutions/backupRestore/exchangeProtectionPolicies/{id}/mailboxExclusionUnitsBulkAdditionJobs/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSolutionBackupRestoreExchangeProtectionPolicyMailboxExclusionUnitBulkAdditionJob |
| GET | `/solutions/backupRestore/exchangeProtectionPolicies/{id}/mailboxInclusionRules` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSolutionBackupRestoreExchangeProtectionPolicyMailboxInclusionRule, Get-MgBetaSolutionBackupRestoreExchangeProtectionPolicyMailboxInclusionRule |
| GET | `/solutions/backupRestore/exchangeProtectionPolicies/{id}/mailboxInclusionRules/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSolutionBackupRestoreExchangeProtectionPolicyMailboxInclusionRule, Get-MgBetaSolutionBackupRestoreExchangeProtectionPolicyMailboxInclusionRule |
| GET | `/solutions/backupRestore/exchangeProtectionPolicies/{id}/mailboxProtectionUnits/` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSolutionBackupRestoreExchangeProtectionPolicyMailboxProtectionUnit, Get-MgBetaSolutionBackupRestoreExchangeProtectionPolicyMailboxProtectionUnit |
| GET | `/solutions/backupRestore/exchangeProtectionPolicies/{id}/mailboxProtectionUnitsBulkAdditionJobs` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSolutionBackupRestoreExchangeProtectionPolicyMailboxProtectionUnitBulkAdditionJob, Get-MgBetaSolutionBackupRestoreExchangeProtectionPolicyMailboxProtectionUnitBulkAdditionJob |
| POST | `/solutions/backupRestore/exchangeProtectionPolicies/{id}/mailboxProtectionUnitsBulkAdditionJobs` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/solutions/backupRestore/exchangeProtectionPolicies/{id}/mailboxProtectionUnitsBulkAdditionJobs/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSolutionBackupRestoreExchangeProtectionPolicyMailboxProtectionUnitBulkAdditionJob, Get-MgBetaSolutionBackupRestoreExchangeProtectionPolicyMailboxProtectionUnitBulkAdditionJob |
| GET | `/solutions/backupRestore/oneDriveForBusinessProtectionPolicies/{id}/driveExclusionUnits` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSolutionBackupRestoreOneDriveForBusinessProtectionPolicyDriveExclusionUnit |
| GET | `/solutions/backupRestore/oneDriveForBusinessProtectionPolicies/{id}/driveExclusionUnits/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSolutionBackupRestoreOneDriveForBusinessProtectionPolicyDriveExclusionUnit |
| GET | `/solutions/backupRestore/oneDriveForBusinessProtectionPolicies/{id}/driveExclusionUnitsBulkAdditionJobs` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSolutionBackupRestoreOneDriveForBusinessProtectionPolicyDriveExclusionUnitBulkAdditionJob |
| GET | `/solutions/backupRestore/oneDriveForBusinessProtectionPolicies/{id}/driveExclusionUnitsBulkAdditionJobs/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSolutionBackupRestoreOneDriveForBusinessProtectionPolicyDriveExclusionUnitBulkAdditionJob |
| GET | `/solutions/backupRestore/oneDriveForBusinessProtectionPolicies/{id}/driveInclusionRules` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSolutionBackupRestoreOneDriveForBusinessProtectionPolicyDriveInclusionRule, Get-MgBetaSolutionBackupRestoreOneDriveForBusinessProtectionPolicyDriveInclusionRule |
| GET | `/solutions/backupRestore/oneDriveForBusinessProtectionPolicies/{id}/driveInclusionRules/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSolutionBackupRestoreOneDriveForBusinessProtectionPolicyDriveInclusionRule, Get-MgBetaSolutionBackupRestoreOneDriveForBusinessProtectionPolicyDriveInclusionRule |
| GET | `/solutions/backupRestore/oneDriveForBusinessProtectionPolicies/{id}/driveProtectionUnits` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSolutionBackupRestoreOneDriveForBusinessProtectionPolicyDriveProtectionUnit, Get-MgBetaSolutionBackupRestoreOneDriveForBusinessProtectionPolicyDriveProtectionUnit |
| GET | `/solutions/backupRestore/oneDriveForBusinessProtectionPolicies/{id}/driveProtectionUnitsBulkAdditionJobs` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSolutionBackupRestoreOneDriveForBusinessProtectionPolicyDriveProtectionUnitBulkAdditionJob, Get-MgBetaSolutionBackupRestoreOneDriveForBusinessProtectionPolicyDriveProtectionUnitBulkAdditionJob |
| POST | `/solutions/backupRestore/oneDriveForBusinessProtectionPolicies/{id}/driveProtectionUnitsBulkAdditionJobs` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/solutions/backupRestore/oneDriveForBusinessProtectionPolicies/{id}/driveProtectionUnitsBulkAdditionJobs/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSolutionBackupRestoreOneDriveForBusinessProtectionPolicyDriveProtectionUnitBulkAdditionJob, Get-MgBetaSolutionBackupRestoreOneDriveForBusinessProtectionPolicyDriveProtectionUnitBulkAdditionJob |
| GET | `/solutions/backupRestore/protectionPolicies` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSolutionBackupRestoreProtectionPolicy, Get-MgBetaSolutionBackupRestoreProtectionPolicy |
| GET | `/solutions/backupRestore/protectionPolicies/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSolutionBackupRestoreProtectionPolicy, Get-MgBetaSolutionBackupRestoreProtectionPolicy |
| GET | `/solutions/backupRestore/protectionUnits/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSolutionBackupRestoreProtectionUnit, Get-MgBetaSolutionBackupRestoreProtectionUnit |
| GET | `/solutions/backupRestore/protectionUnits/microsoft.graph.driveProtectionUnit` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSolutionBackupRestoreProtectionUnitAsDriveProtectionUnit, Get-MgBetaSolutionBackupRestoreProtectionUnitAsDriveProtectionUnit |
| GET | `/solutions/backupRestore/protectionUnits/microsoft.graph.mailboxProtectionUnit` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSolutionBackupRestoreProtectionUnitAsMailboxProtectionUnit, Get-MgBetaSolutionBackupRestoreProtectionUnitAsMailboxProtectionUnit |
| GET | `/solutions/backupRestore/protectionUnits/microsoft.graph.siteProtectionUnit` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSolutionBackupRestoreProtectionUnitAsSiteProtectionUnit, Get-MgBetaSolutionBackupRestoreProtectionUnitAsSiteProtectionUnit |
| GET | `/solutions/backupRestore/reports/getStatisticsByPolicy(policyId='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSolutionBackupRestoreReportStatisticsByPolicy |
| GET | `/solutions/backupRestore/reports/getStatisticsByWorkload(workloadId='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/solutions/backupRestore/sharePointProtectionPolicies/{id}/siteExclusionUnits` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSolutionBackupRestoreSharePointProtectionPolicySiteExclusionUnit |
| GET | `/solutions/backupRestore/sharePointProtectionPolicies/{id}/siteExclusionUnits/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSolutionBackupRestoreSharePointProtectionPolicySiteExclusionUnit |
| GET | `/solutions/backupRestore/sharePointProtectionPolicies/{id}/siteExclusionUnitsBulkAdditionJobs` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSolutionBackupRestoreSharePointProtectionPolicySiteExclusionUnitBulkAdditionJob |
| GET | `/solutions/backupRestore/sharePointProtectionPolicies/{id}/siteExclusionUnitsBulkAdditionJobs/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSolutionBackupRestoreSharePointProtectionPolicySiteExclusionUnitBulkAdditionJob |
| GET | `/solutions/backupRestore/sharePointProtectionPolicies/{id}/siteInclusionRules` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSolutionBackupRestoreSharePointProtectionPolicySiteInclusionRule, Get-MgBetaSolutionBackupRestoreSharePointProtectionPolicySiteInclusionRule |
| GET | `/solutions/backupRestore/sharePointProtectionPolicies/{id}/siteInclusionRules/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSolutionBackupRestoreSharePointProtectionPolicySiteInclusionRule, Get-MgBetaSolutionBackupRestoreSharePointProtectionPolicySiteInclusionRule |
| GET | `/solutions/backupRestore/sharePointProtectionPolicies/{id}/siteProtectionUnits` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSolutionBackupRestoreSharePointProtectionPolicySiteProtectionUnit, Get-MgBetaSolutionBackupRestoreSharePointProtectionPolicySiteProtectionUnit |
| GET | `/solutions/backupRestore/sharePointProtectionPolicies/{id}/siteProtectionUnitsBulkAdditionJobs` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSolutionBackupRestoreSharePointProtectionPolicySiteProtectionUnitBulkAdditionJob, Get-MgBetaSolutionBackupRestoreSharePointProtectionPolicySiteProtectionUnitBulkAdditionJob |
| POST | `/solutions/backupRestore/sharePointProtectionPolicies/{id}/siteProtectionUnitsBulkAdditionJobs` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/solutions/backupRestore/sharePointProtectionPolicies/{id}/siteProtectionUnitsBulkAdditionJobs/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSolutionBackupRestoreSharePointProtectionPolicySiteProtectionUnitBulkAdditionJob |
| GET | `/solutions/backupRestore/teamsProtectionPolicies/{id}/teamExclusionUnits` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/solutions/backupRestore/teamsProtectionPolicies/{id}/teamExclusionUnitsBulkAdditionJobs` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/solutions/backupRestore/teamsProtectionPolicies/{id}/teamExclusionUnitsBulkAdditionJobs/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/solutions/backupRestore/teamsProtectionPolicies/{id}/teamInclusionRules` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/solutions/backupRestore/teamsProtectionPolicies/{id}/teamInclusionRules/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [backupPolicyReport](https://learn.microsoft.com/graph/api/resources/backuppolicyreport?view=graph-rest-1.0)
- [driveExclusionUnit](https://learn.microsoft.com/graph/api/resources/driveexclusionunit?view=graph-rest-1.0)
- [driveExclusionUnitsBulkAdditionJob](https://learn.microsoft.com/graph/api/resources/driveexclusionunitsbulkadditionjob?view=graph-rest-1.0)
- [driveProtectionRule](https://learn.microsoft.com/graph/api/resources/driveprotectionrule?view=graph-rest-1.0)
- [driveProtectionUnit](https://learn.microsoft.com/graph/api/resources/driveprotectionunit?view=graph-rest-1.0)
- [driveProtectionUnitsBulkAdditionJob](https://learn.microsoft.com/graph/api/resources/driveprotectionunitsbulkadditionjob?view=graph-rest-1.0)
- [exchangeProtectionPolicy](https://learn.microsoft.com/graph/api/resources/exchangeprotectionpolicy?view=graph-rest-1.0)
- [mailboxExclusionUnit](https://learn.microsoft.com/graph/api/resources/mailboxexclusionunit?view=graph-rest-1.0)
- [mailboxExclusionUnitsBulkAdditionJob](https://learn.microsoft.com/graph/api/resources/mailboxexclusionunitsbulkadditionjob?view=graph-rest-1.0)
- [mailboxProtectionRule](https://learn.microsoft.com/graph/api/resources/mailboxprotectionrule?view=graph-rest-1.0)
- [mailboxProtectionUnit](https://learn.microsoft.com/graph/api/resources/mailboxprotectionunit?view=graph-rest-1.0)
- [mailboxProtectionUnitsBulkAdditionJob](https://learn.microsoft.com/graph/api/resources/mailboxprotectionunitsbulkadditionjob?view=graph-rest-1.0)
- [oneDriveForBusinessProtectionPolicy](https://learn.microsoft.com/graph/api/resources/onedriveforbusinessprotectionpolicy?view=graph-rest-1.0)
- [protectionPolicyBase](https://learn.microsoft.com/graph/api/resources/protectionpolicybase?view=graph-rest-1.0)
- [protectionRuleBase](https://learn.microsoft.com/graph/api/resources/protectionrulebase?view=graph-rest-1.0)
- [protectionUnitBase](https://learn.microsoft.com/graph/api/resources/protectionunitbase?view=graph-rest-1.0)
- [sharePointProtectionPolicy](https://learn.microsoft.com/graph/api/resources/sharepointprotectionpolicy?view=graph-rest-1.0)
- [siteExclusionUnit](https://learn.microsoft.com/graph/api/resources/siteexclusionunit?view=graph-rest-1.0)
- [siteExclusionUnitsBulkAdditionJob](https://learn.microsoft.com/graph/api/resources/siteexclusionunitsbulkadditionjob?view=graph-rest-1.0)
- [siteProtectionRule](https://learn.microsoft.com/graph/api/resources/siteprotectionrule?view=graph-rest-1.0)
- [siteProtectionUnit](https://learn.microsoft.com/graph/api/resources/siteprotectionunit?view=graph-rest-1.0)
- [siteProtectionUnitsBulkAdditionJob](https://learn.microsoft.com/graph/api/resources/siteprotectionunitsbulkadditionjob?view=graph-rest-1.0)
