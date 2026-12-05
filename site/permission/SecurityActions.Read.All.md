# SecurityActions.Read.All

> Allows the app to read security actions, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/SecurityActions.Read.All.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Read your organization's security actions
- Description: Allows the app to read security actions, without a signed-in user.
- ID: 5e0edab9-c148-49d0-b423-ac253e121825
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read your organization's security actions
- Description: Allows the app to read security actions, on behalf of the signed-in user.
- ID: 1638cddf-07a4-4de2-8645-69c96cacad73
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/security/securityActions` | beta | Application | Application |  | Get-MgBetaSecurityAction |
| GET | `/security/securityActions/{id}` | beta | Application | Application |  | Get-MgBetaSecurityAction |

## Data it exposes

- [securityAction](https://learn.microsoft.com/graph/api/resources/securityaction?view=graph-rest-1.0)
