# AuditLogsQuery-OneDrive.Read.All

> Allows the app to read and query audit logs from OneDrive workload, on behalf of a signed-in user.

Source: https://graphpermissions.merill.net/permission/AuditLogsQuery-OneDrive.Read.All.html
Data checked: 2026-12-07

## Permission types

### Application

- Display name: Read audit logs data from OneDrive workload
- Description: Allows the app to read and query audit logs from OneDrive workload, without a signed-in user
- ID: 8a169a81-841c-45fd-ad43-96aede8801a0
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read audit logs data from OneDrive workload
- Description: Allows the app to read and query audit logs from OneDrive workload, on behalf of a signed-in user.
- ID: 4a72c235-a50d-4870-b598-fd88fd1fa074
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
