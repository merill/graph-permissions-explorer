# IdentityRiskyServicePrincipal.Read.All

> Allows the app to read all identity risky service principal information for your organization, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/IdentityRiskyServicePrincipal.Read.All.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Read all identity risky service principal information
- Description: Allows the app to read all risky service principal information for your organization, without a signed-in user.
- ID: 607c7344-0eed-41e5-823a-9695ebe1b7b0
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read all identity risky service principal information
- Description: Allows the app to read all identity risky service principal information for your organization, on behalf of the signed-in user.
- ID: ea5c4ab0-5a73-4f35-8272-5d5337884e5d
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (3)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/identityProtection/riskyServicePrincipals` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgRiskyServicePrincipal, Get-MgBetaRiskyServicePrincipal |
| GET | `/identityProtection/riskyServicePrincipals/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgRiskyServicePrincipal, Get-MgBetaRiskyServicePrincipal |
| GET | `/identityProtection/riskyServicePrincipals/{id}/history` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgRiskyServicePrincipalHistory, Get-MgBetaRiskyServicePrincipalHistory |

## Data it exposes

- [riskyServicePrincipal](https://learn.microsoft.com/graph/api/resources/riskyserviceprincipal?view=graph-rest-1.0)
- [riskyServicePrincipalHistoryItem](https://learn.microsoft.com/graph/api/resources/riskyserviceprincipalhistoryitem?view=graph-rest-1.0)
