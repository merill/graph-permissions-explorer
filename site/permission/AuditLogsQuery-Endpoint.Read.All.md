# AuditLogsQuery-Endpoint.Read.All

> Allows the app to read and query audit logs from Endpoint Data Loss Prevention workload, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/AuditLogsQuery-Endpoint.Read.All.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Read audit logs data from Endpoint Data Loss Prevention workload
- Description: Allows the app to read and query audit logs from Endpoint Data Loss Prevention workload, without a signed-in user
- ID: 0bc85aed-7b0b-437a-bac8-3b29a1b84c99
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read audit logs data from Endpoint Data Loss Prevention workload
- Description: Allows the app to read and query audit logs from Endpoint Data Loss Prevention workload, on behalf of the signed-in user.
- ID: ee3409fe-617f-43cf-bd1e-fc8b38049e69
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
