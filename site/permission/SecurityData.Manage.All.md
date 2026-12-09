# SecurityData.Manage.All

> 

Source: https://graphpermissions.merill.net/permission/SecurityData.Manage.All.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: 
- Description: 
- ID: n/a
- Admin consent required: Yes
- Microsoft privilege level: unknown

### Delegated

- Display name: 
- Description: 
- ID: n/a
- Admin consent required: No
- Microsoft privilege level: unknown

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/security/alerts_v2/moveAlerts` | v1.0, beta | Application, Delegated | Application, Delegated |  | Move-MgSecurityAlert, Move-MgBetaSecurityAlert |
| POST | `/security/incidents/mergeIncidents` | v1.0, beta | Application, Delegated | Application, Delegated |  | Merge-MgSecurityIncident, Merge-MgBetaSecurityIncident |

## Data it exposes

- [alert](https://learn.microsoft.com/graph/api/resources/security-alert?view=graph-rest-1.0)
- [security-correlationreason](https://learn.microsoft.com/graph/api/resources/security-correlationreason?view=graph-rest-1.0)
- [incident](https://learn.microsoft.com/graph/api/resources/security-incident?view=graph-rest-1.0)
- [mergeResponse](https://learn.microsoft.com/graph/api/resources/security-mergeresponse?view=graph-rest-1.0)
