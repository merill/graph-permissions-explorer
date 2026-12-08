# AuditLogsQuery-CRM.Read.All

> Allows the app to read and query audit logs from Dynamics CRM workload, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/AuditLogsQuery-CRM.Read.All.html
Data checked: 2026-12-08

## Permission types

### Application

- Display name: Read audit logs data from Dynamics CRM workload
- Description: Allows the app to read and query audit logs from Dynamics CRM workload, without a signed-in user
- ID: 20e6f8e4-ffac-4cf7-82f7-70ddb7564318
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read audit logs data from Dynamics CRM workload
- Description: Allows the app to read and query audit logs from Dynamics CRM workload, on behalf of the signed-in user.
- ID: ba78b16f-1e01-41b6-89ca-73e0a32b304c
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (4)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/security/auditLog/queries` | v1.0, beta | Application, Delegated | Delegated | AuditLogsQuery-Entra.Read.All (Application) | Get-MgSecurityAuditLogQuery, Get-MgBetaSecurityAuditLogQuery |
| POST | `/security/auditLog/queries` | v1.0, beta | Application, Delegated | Delegated | AuditLogsQuery-Entra.Read.All (Application) | New-MgSecurityAuditLogQuery, New-MgBetaSecurityAuditLogQuery |
| GET | `/security/auditLog/queries/{id}` | beta | Application, Delegated | Delegated | AuditLogsQuery-Entra.Read.All (Application) | Get-MgBetaSecurityAuditLogQuery |
| GET | `/security/auditLog/queries/{id}/records` | v1.0, beta | Application, Delegated | Delegated | AuditLogsQuery-Entra.Read.All (Application) | Get-MgSecurityAuditLogQueryRecord, Get-MgBetaSecurityAuditLogQueryRecord |

## Data it exposes

- [auditLogQuery](https://learn.microsoft.com/graph/api/resources/security-auditlogquery?view=graph-rest-1.0)
- [auditLogRecord](https://learn.microsoft.com/graph/api/resources/security-auditlogrecord?view=graph-rest-1.0)
