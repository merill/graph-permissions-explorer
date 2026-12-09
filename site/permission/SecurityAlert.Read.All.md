# SecurityAlert.Read.All

> Allows the app to read all security alerts, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/SecurityAlert.Read.All.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Read all security alerts
- Description: Allows the app to read all security alerts, without a signed-in user.
- ID: 472e4a4d-bb4a-4026-98d1-0b0d74cb74a5
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read all security alerts
- Description: Allows the app to read all security alerts, on behalf of the signed-in user.
- ID: bc257fb8-46b4-4b15-8713-01e91bfbe4ea
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/security/alerts_v2` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityAlertV2, Get-MgBetaSecurityAlertV2 |
| GET | `/security/alerts_v2/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityAlertV2, Get-MgBetaSecurityAlertV2 |

## Data it exposes

- [alert](https://learn.microsoft.com/graph/api/resources/security-alert?view=graph-rest-1.0)
