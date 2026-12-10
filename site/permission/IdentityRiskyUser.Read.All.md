# IdentityRiskyUser.Read.All

> Allows the app to read identity risky user information for all users in your organization on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/IdentityRiskyUser.Read.All.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read all identity risky user information
- Description: Allows the app to read the identity risky user information for your organization without a signed in user.
- ID: dc5007c0-2d7d-4c42-879c-2dab87571379
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read identity risky user information
- Description: Allows the app to read identity risky user information for all users in your organization on behalf of the signed-in user.
- ID: d04bb851-cb7c-4146-97c7-ca3e71baf56c
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (10)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/identityProtection/riskyUsers` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgRiskyUser, Get-MgBetaRiskyUser |
| GET | `/identityProtection/riskyUsers/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgBetaRiskyUser, Get-MgRiskyUser |
| GET | `/identityProtection/riskyUsers/{id}/history` | v1.0 | Application, Delegated | Application, Delegated |  | Get-MgRiskyUserHistory |
| GET | `/identityProtection/riskyUsers/{id}/history/` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaRiskyUserHistory |
| GET | `/identityProtection/riskyUsers/{id}/history/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaRiskyUserHistory |
| GET | `/identityprotection/riskyusers/{id}/history/{id}/history` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/riskyUsers` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/riskyUsers/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/riskyUsers/{id}/history` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/riskyUsers/{id}/history/{id}` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [riskyUser](https://learn.microsoft.com/graph/api/resources/riskyuser?view=graph-rest-1.0)
- [riskyUserHistoryItem](https://learn.microsoft.com/graph/api/resources/riskyuserhistoryitem?view=graph-rest-1.0)
