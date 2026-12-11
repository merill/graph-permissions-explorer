# AuditLogsQuery-SharePoint.Read.All

> Allows the app to read and query audit logs from SharePoint workload, on behalf of a signed-in user.

Source: https://graphpermissions.merill.net/permission/AuditLogsQuery-SharePoint.Read.All.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Read audit logs data from SharePoint workload
- Description: Allows the app to read and query audit logs from SharePoint workload, without a signed-in user
- ID: 91c64a47-a524-4fce-9bf3-3d569a344ecf
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read audit logs data from SharePoint workload
- Description: Allows the app to read and query audit logs from SharePoint workload, on behalf of a signed-in user.
- ID: 30630b65-ed12-4a81-9130-e3a964109fae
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
