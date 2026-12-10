# SecurityIncident.Read.All

> Allows the app to read security incidents, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/SecurityIncident.Read.All.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read all security incidents
- Description: Allows the app to read all security incidents, without a signed-in user.
- ID: 45cc0394-e837-488b-a098-1918f48d186c
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read incidents
- Description: Allows the app to read security incidents, on behalf of the signed-in user.
- ID: b9abcc4f-94fc-4457-9141-d20ce80ec952
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/security/incidents` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityIncident, Get-MgBetaSecurityIncident |
| GET | `/security/incidents/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityIncident, Get-MgBetaSecurityIncident |

## Data it exposes

- [alert](https://learn.microsoft.com/graph/api/resources/security-alert?view=graph-rest-1.0)
- [incident](https://learn.microsoft.com/graph/api/resources/security-incident?view=graph-rest-1.0)
