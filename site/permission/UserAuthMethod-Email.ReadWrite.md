# UserAuthMethod-Email.ReadWrite

> Allows the app to read and write the signed-in user's email authentication methods. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.

Source: https://graphpermissions.merill.net/permission/UserAuthMethod-Email.ReadWrite.html
Last changed: 2026-12-05 (5 APIs added)
Data checked: 2026-12-10

## Permission types


### Delegated

- Display name: Read and write the signed-in user's email authentication methods
- Description: Allows the app to read and write the signed-in user's email authentication methods. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.
- ID: 696aa421-62dc-4c99-be16-015b23444089
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (10)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/me/authentication/emailmethods` | v1.0, beta | Delegated | Delegated |  | New-MgUserAuthenticationEmailMethod, New-MgBetaUserAuthenticationEmailMethod |
| GET | `/me/authentication/emailMethods` | v1.0, beta | Delegated |  | UserAuthMethod-Email.Read (Delegated) | Get-MgUserAuthenticationEmailMethod, Get-MgBetaUserAuthenticationEmailMethod |
| PATCH | `/me/authentication/emailmethods/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgUserAuthenticationEmailMethod, Update-MgBetaUserAuthenticationEmailMethod |
| GET | `/me/authentication/emailMethods/{id}` | v1.0, beta | Delegated |  | UserAuthMethod-Email.Read (Delegated) | Get-MgUserAuthenticationEmailMethod, Get-MgBetaUserAuthenticationEmailMethod |
| DELETE | `/me/authentication/emailMethods/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgUserAuthenticationEmailMethod, Remove-MgBetaUserAuthenticationEmailMethod |
| GET | `/users/{id}/authentication/emailmethods` | v1.0, beta | Delegated |  | UserAuthMethod-Email.Read (Delegated) | Get-MgUserAuthenticationEmailMethod, Get-MgBetaUserAuthenticationEmailMethod |
| POST | `/users/{id}/authentication/emailMethods` | v1.0, beta | Delegated | Delegated |  | New-MgUserAuthenticationEmailMethod, New-MgBetaUserAuthenticationEmailMethod |
| GET | `/users/{id}/authentication/emailmethods/{id}` | v1.0, beta | Delegated |  | UserAuthMethod-Email.Read (Delegated) | Get-MgUserAuthenticationEmailMethod, Get-MgBetaUserAuthenticationEmailMethod |
| DELETE | `/users/{id}/authentication/emailmethods/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgUserAuthenticationEmailMethod, Remove-MgBetaUserAuthenticationEmailMethod |
| PATCH | `/users/{id}/authentication/emailMethods/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgUserAuthenticationEmailMethod, Update-MgBetaUserAuthenticationEmailMethod |

## Data it exposes

- [emailAuthenticationMethod](https://learn.microsoft.com/graph/api/resources/emailauthenticationmethod?view=graph-rest-1.0)
