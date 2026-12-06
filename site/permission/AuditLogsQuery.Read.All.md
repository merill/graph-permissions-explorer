# AuditLogsQuery.Read.All

> Allows the app to read and query audit logs from all services, on behalf of a signed-in user

Source: https://graphpermissions.merill.net/permission/AuditLogsQuery.Read.All.html
Data checked: 2026-12-06

## Permission types

### Application

- Display name: Read audit logs data from all services
- Description: Allows the app to read and query audit logs from all services.
- ID: 5e1e9171-754d-478c-812c-f1755a9a4c2d
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read audit logs data from all services
- Description: Allows the app to read and query audit logs from all services, on behalf of a signed-in user
- ID: 1d9e7ac3-0eca-442c-82f9-e92625af6e6d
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
