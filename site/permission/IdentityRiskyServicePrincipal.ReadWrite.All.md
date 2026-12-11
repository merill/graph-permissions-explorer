# IdentityRiskyServicePrincipal.ReadWrite.All

> Allows the app to read and update identity risky service principal information for all service principals in your organization, on behalf of the signed-in user. Update operations include dismissing risky service principals.

Source: https://graphpermissions.merill.net/permission/IdentityRiskyServicePrincipal.ReadWrite.All.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Read and write all identity risky service principal information
- Description: Allows the app to read and update identity risky service principal for your organization, without a signed-in user.
- ID: cb8d6980-6bcb-4507-afec-ed6de3a2d798
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write all identity risky service principal information
- Description: Allows the app to read and update identity risky service principal information for all service principals in your organization, on behalf of the signed-in user. Update operations include dismissing risky service principals.
- ID: bb6f654c-d7fd-4ae3-85c3-fc380934f515
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (5)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/identityProtection/riskyServicePrincipals` | v1.0, beta | Application, Delegated |  | IdentityRiskyServicePrincipal.Read.All (Application) | Get-MgRiskyServicePrincipal, Get-MgBetaRiskyServicePrincipal |
| GET | `/identityProtection/riskyServicePrincipals/{id}` | v1.0, beta | Application, Delegated |  | IdentityRiskyServicePrincipal.Read.All (Application) | Get-MgRiskyServicePrincipal, Get-MgBetaRiskyServicePrincipal |
| GET | `/identityProtection/riskyServicePrincipals/{id}/history` | v1.0, beta | Application, Delegated |  | IdentityRiskyServicePrincipal.Read.All (Application) | Get-MgRiskyServicePrincipalHistory, Get-MgBetaRiskyServicePrincipalHistory |
| POST | `/identityProtection/riskyServicePrincipals/confirmCompromised` | v1.0, beta | Application, Delegated | Application, Delegated |  | Confirm-MgRiskyServicePrincipalCompromised, Confirm-MgBetaRiskyServicePrincipalCompromised |
| POST | `/identityProtection/riskyServicePrincipals/dismiss` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgDismissRiskyServicePrincipal, Invoke-MgBetaDismissRiskyServicePrincipal |

## Data it exposes

- [riskyServicePrincipal](https://learn.microsoft.com/graph/api/resources/riskyserviceprincipal?view=graph-rest-1.0)
- [riskyServicePrincipalHistoryItem](https://learn.microsoft.com/graph/api/resources/riskyserviceprincipalhistoryitem?view=graph-rest-1.0)
