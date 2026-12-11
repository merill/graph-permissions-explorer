# IdentityRiskyUser.ReadWrite.All

> Allows the app to read and update identity risky user information for all users in your organization on behalf of the signed-in user. Update operations include dismissing risky users.

Source: https://graphpermissions.merill.net/permission/IdentityRiskyUser.ReadWrite.All.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Read and write all risky user information
- Description: Allows the app to read and update identity risky user information for your organization without a signed-in user.  Update operations include dismissing risky users.
- ID: 656f6061-f9fe-4807-9708-6a2e0934df76
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

### Delegated

- Display name: Read and write risky user information
- Description: Allows the app to read and update identity risky user information for all users in your organization on behalf of the signed-in user. Update operations include dismissing risky users.
- ID: e0a7cdbb-08b0-4697-8264-0069786e9674
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (14)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/auditLogs/signIns/confirmCompromised` | v1.0, beta | Delegated | Delegated |  | Confirm-MgAuditLogSignInCompromised, Confirm-MgBetaAuditLogSignInCompromised |
| POST | `/auditLogs/signIns/confirmSafe` | v1.0, beta | Delegated | Delegated |  | Confirm-MgAuditLogSignInSafe, Confirm-MgBetaAuditLogSignInSafe |
| POST | `/auditLogs/signIns/dismiss` | v1.0, beta | Delegated | Delegated |  | Invoke-MgDismissAuditLogSignIn, Invoke-MgBetaDismissAuditLogSignIn |
| GET | `/identityProtection/riskyUsers/{id}/history` | v1.0 | Application, Delegated |  | IdentityRiskyUser.Read.All (Application) | Get-MgRiskyUserHistory |
| GET | `/identityProtection/riskyUsers/{id}/history/` | beta | Application, Delegated |  | IdentityRiskyUser.Read.All (Application) | Get-MgBetaRiskyUserHistory |
| GET | `/identityProtection/riskyUsers/{id}/history/{id}` | beta | Application, Delegated |  | IdentityRiskyUser.Read.All (Application) | Get-MgBetaRiskyUserHistory |
| POST | `/identityProtection/riskyUsers/confirmCompromised` | v1.0 | Application, Delegated | Application, Delegated |  | Confirm-MgRiskyUserCompromised |
| POST | `/identityProtection/riskyUsers/confirmSafe` | v1.0 | Application, Delegated | Application, Delegated |  | Confirm-MgRiskyUserSafe |
| POST | `/identityProtection/riskyUsers/dismiss` | v1.0 | Application, Delegated | Application, Delegated |  | Invoke-MgDismissRiskyUser |
| GET | `/riskyUsers/{id}/history` | beta | Application, Delegated |  | IdentityRiskyUser.Read.All (Application) |  |
| GET | `/riskyUsers/{id}/history/{id}` | beta | Application, Delegated |  | IdentityRiskyUser.Read.All (Application) |  |
| POST | `/riskyUsers/confirmCompromised` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/riskyUsers/confirmSafe` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/riskyUsers/dismiss` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [riskyUser](https://learn.microsoft.com/graph/api/resources/riskyuser?view=graph-rest-1.0)
- [riskyUserHistoryItem](https://learn.microsoft.com/graph/api/resources/riskyuserhistoryitem?view=graph-rest-1.0)
- [signIn](https://learn.microsoft.com/graph/api/resources/signin?view=graph-rest-1.0)
