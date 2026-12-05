# UserAuthMethod-Email.Read

> Allows the app to read the signed-in user's email authentication methods. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.

Source: https://graphpermissions.merill.net/permission/UserAuthMethod-Email.Read.html
Last changed: 2026-12-05 (2 APIs added)
Data checked: 2026-12-05

## Permission types


### Delegated

- Display name: Read the signed-in user's email authentication methods
- Description: Allows the app to read the signed-in user's email authentication methods. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.
- ID: 12b23cea-90c1-4873-9094-f45c5f290f86
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

## APIs (4)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/me/authentication/emailMethods` | v1.0, beta | Delegated | Delegated |  | Get-MgUserAuthenticationEmailMethod, Get-MgBetaUserAuthenticationEmailMethod |
| GET | `/me/authentication/emailMethods/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserAuthenticationEmailMethod, Get-MgBetaUserAuthenticationEmailMethod |
| GET | `/users/{id}/authentication/emailmethods` | v1.0, beta | Delegated | Delegated |  | Get-MgUserAuthenticationEmailMethod, Get-MgBetaUserAuthenticationEmailMethod |
| GET | `/users/{id}/authentication/emailmethods/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserAuthenticationEmailMethod, Get-MgBetaUserAuthenticationEmailMethod |

## Data it exposes

- [emailAuthenticationMethod](https://learn.microsoft.com/graph/api/resources/emailauthenticationmethod?view=graph-rest-1.0)
