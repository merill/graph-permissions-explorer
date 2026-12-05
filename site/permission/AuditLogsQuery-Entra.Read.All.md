# AuditLogsQuery-Entra.Read.All

> Allows the app to read and query audit logs from Entra (Azure AD) workload, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/AuditLogsQuery-Entra.Read.All.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Read audit logs data from Entra (Azure AD) workload
- Description: Allows the app to read and query audit logs from Entra (Azure AD) workload, without a signed-in user
- ID: 7276d950-48fc-4269-8348-f22f2bb296d0
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read audit logs data from Entra (Azure AD) workload
- Description: Allows the app to read and query audit logs from Entra (Azure AD) workload, on behalf of the signed-in user.
- ID: 5ff2f415-e0f1-4d11-bfd0-6d87c0f667fd
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (4)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/security/auditLog/queries` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityAuditLogQuery, Get-MgBetaSecurityAuditLogQuery |
| POST | `/security/auditLog/queries` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgSecurityAuditLogQuery, New-MgBetaSecurityAuditLogQuery |
| GET | `/security/auditLog/queries/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSecurityAuditLogQuery |
| GET | `/security/auditLog/queries/{id}/records` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityAuditLogQueryRecord, Get-MgBetaSecurityAuditLogQueryRecord |

## Data it exposes

- [auditLogQuery](https://learn.microsoft.com/graph/api/resources/security-auditlogquery?view=graph-rest-1.0)
- [auditLogRecord](https://learn.microsoft.com/graph/api/resources/security-auditlogrecord?view=graph-rest-1.0)
