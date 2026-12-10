# SecurityActions.ReadWrite.All

> Allows the app to read or update security actions, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/SecurityActions.ReadWrite.All.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read and update your organization's security actions
- Description: Allows the app to read or update security actions, without a signed-in user.
- ID: f2bf083f-0179-402a-bedb-b2784de8a49b
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and update your organization's security actions
- Description: Allows the app to read or update security actions, on behalf of the signed-in user.
- ID: dc38509c-b87d-4da0-bd92-6bec988bac4a
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (4)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/security/securityActions` | beta | Application | Application |  | Get-MgBetaSecurityAction |
| POST | `/security/securityActions` | beta | Application | Application |  | New-MgBetaSecurityAction |
| GET | `/security/securityActions/{id}` | beta | Application |  | SecurityActions.Read.All (Application) | Get-MgBetaSecurityAction |
| POST | `/security/securityActions/{id}/cancelSecurityAction` | beta | Application | Application |  | Stop-MgBetaSecurityAction |

## Data it exposes

- [securityAction](https://learn.microsoft.com/graph/api/resources/securityaction?view=graph-rest-1.0)
