# CustomSecAttributeAuditLogs.Read.All

> Allows the app to read audit logs for events that contain information about custom security attributes, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/CustomSecAttributeAuditLogs.Read.All.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read all custom security attribute audit logs
- Description: Allows the app to read all audit logs for events that contain information about custom security attributes, without a signed-in user.
- ID: 2a4f026d-e829-4e84-bdbf-d981a2703059
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read custom security attribute audit logs
- Description: Allows the app to read audit logs for events that contain information about custom security attributes, on behalf of the signed-in user.
- ID: 1fcdeaab-b519-44dd-bffc-ed1fd15a24e0
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/auditLogs/customSecurityAttributeAudits` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaAuditLogCustomSecurityAttributeAudit |
| GET | `/auditLogs/customSecurityAttributeAudits/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaAuditLogCustomSecurityAttributeAudit |

## Data it exposes

- [customSecurityAttributeAudit](https://learn.microsoft.com/graph/api/resources/customsecurityattributeaudit?view=graph-rest-1.0)
