# ProvisioningLog.Read.All

> Allows the app to read and query your provisioning log activities, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/ProvisioningLog.Read.All.html
Data checked: 2026-12-06

## Permission types

### Application

- Display name: Read all provisioning log data
- Description: Allows the app to read and query your provisioning log activities, without a signed-in user.
- ID: 091937d3-3e38-47a1-8649-b2f99d3035f1
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read provisioning log data
- Description: Allows the app to read and query your provisioning log activities, on behalf of the signed-in user.
- ID: 95aec97b-cf27-4a8d-a67d-42f60b5b38ef
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (5)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/auditlogs/provisioning` | v1.0, beta | Application, Delegated | Delegated | AuditLog.Read.All (Application) | Get-MgAuditLogProvisioning, Get-MgBetaAuditLogProvisioning |
| GET | `/reports/correlations` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportCorrelation |
| GET | `/reports/correlations/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportCorrelation |
| GET | `/reports/correlations/{id}/identities` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportCorrelationIdentity |
| GET | `/reports/correlations/{id}/identities/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportCorrelationIdentity |

## Data it exposes

- [correlatedIdentity](https://learn.microsoft.com/graph/api/resources/correlatedidentity?view=graph-rest-1.0)
- [identityCorrelation](https://learn.microsoft.com/graph/api/resources/identitycorrelation?view=graph-rest-1.0)
