# SecurityIdentitiesActions.ReadWrite.All

> Allows the app to read and write identity security available actions on behalf of the signed-in identity.

Source: https://graphpermissions.merill.net/permission/SecurityIdentitiesActions.ReadWrite.All.html
Data checked: 2026-12-06

## Permission types

### Application

- Display name: Read and perform all identity security available actions
- Description: Allows the app to read and write identity security available actions without a signed-in user.
- ID: af2bf46f-7bf1-4be3-8bad-e17e279e8462
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and perform identity security available actions
- Description: Allows the app to read and write identity security available actions on behalf of the signed-in identity.
- ID: 818229ce-20e4-47bd-92f4-bc94dbb37a56
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/security/identities/identityAccounts/{id}/invokeAction` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgInvokeSecurityIdentityAccountAction, Invoke-MgBetaInvokeSecurityIdentityAccountAction |
| POST | `/security/identities/identityAccounts/{id}/invokeActions` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [identityAccounts](https://learn.microsoft.com/graph/api/resources/security-identityaccounts?view=graph-rest-1.0)
- [invokeActionResult](https://learn.microsoft.com/graph/api/resources/security-invokeactionresult?view=graph-rest-1.0)
