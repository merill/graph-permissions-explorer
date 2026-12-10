# SecurityIncident.ReadWrite.All

> Allows the app to read and write security incidents, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/SecurityIncident.ReadWrite.All.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read and write to all security incidents
- Description: Allows the app to read and write to all security incidents, without a signed-in user.
- ID: 34bf0e97-1971-4929-b999-9e2442d941d7
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write to incidents
- Description: Allows the app to read and write security incidents, on behalf of the signed-in user.
- ID: 128ca929-1a19-45e6-a3b8-435ec44a36ba
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (4)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/security/incidents` | v1.0, beta | Application, Delegated |  | SecurityIncident.Read.All (Application) | Get-MgSecurityIncident, Get-MgBetaSecurityIncident |
| GET | `/security/incidents/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityIncident, Get-MgBetaSecurityIncident |
| PATCH | `/security/incidents/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgSecurityIncident, Update-MgBetaSecurityIncident |
| POST | `/security/incidents/{id}/comments` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [alert](https://learn.microsoft.com/graph/api/resources/security-alert?view=graph-rest-1.0)
- [alertComment](https://learn.microsoft.com/graph/api/resources/security-alertcomment?view=graph-rest-1.0)
- [incident](https://learn.microsoft.com/graph/api/resources/security-incident?view=graph-rest-1.0)
