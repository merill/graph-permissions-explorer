# ThreatIndicators.ReadWrite.OwnedBy

> Allows the app to create threat indicators, and fully manage those threat indicators (read, update and delete), on behalf of the signed-in user.  It cannot update any threat indicators it does not own.

Source: https://graphpermissions.merill.net/permission/ThreatIndicators.ReadWrite.OwnedBy.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Manage threat indicators this app creates or owns
- Description: Allows the app to create threat indicators, and fully manage those threat indicators (read, update and delete), without a signed-in user.  It cannot update any threat indicators it does not own.
- ID: 21792b6c-c986-4ffc-85de-df9da54b52fa
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Manage threat indicators this app creates or owns
- Description: Allows the app to create threat indicators, and fully manage those threat indicators (read, update and delete), on behalf of the signed-in user.  It cannot update any threat indicators it does not own.
- ID: 91e7d36d-022a-490f-a748-f8e011357b42
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

## APIs (9)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/security/tiIndicators` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSecurityTiIndicator |
| POST | `/security/tiIndicators` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaSecurityTiIndicator |
| GET | `/security/tiIndicators/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSecurityTiIndicator |
| PATCH | `/security/tiIndicators/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaSecurityTiIndicator |
| DELETE | `/security/tiIndicators/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaSecurityTiIndicator |
| POST | `/security/tiIndicators/deleteTiIndicators` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaSecurityTiIndicatorMultiple |
| POST | `/security/tiIndicators/deleteTiIndicatorsByExternalId` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaSecurityTiIndicatorByExternalId |
| POST | `/security/tiIndicators/submitTiIndicators` | beta | Application, Delegated | Application, Delegated |  | Submit-MgBetaSecurityTiIndicator |
| POST | `/security/tiIndicators/updateTiIndicators` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaSecurityTiIndicatorMultiple |

## Data it exposes

- [resultInfo](https://learn.microsoft.com/graph/api/resources/resultinfo?view=graph-rest-1.0)
- [security-error-codes](https://learn.microsoft.com/graph/api/resources/security-error-codes?view=graph-rest-1.0)
- [tiindicator](https://learn.microsoft.com/graph/api/resources/tiindicator?view=graph-rest-1.0)
