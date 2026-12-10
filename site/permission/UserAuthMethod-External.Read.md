# UserAuthMethod-External.Read

> Allows the app to read the signed-in user's external authentication methods. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.

Source: https://graphpermissions.merill.net/permission/UserAuthMethod-External.Read.html
Last changed: 2026-12-05 (2 APIs added)
Data checked: 2026-12-10

## Permission types


### Delegated

- Display name: Read the signed-in user's external authentication methods
- Description: Allows the app to read the signed-in user's external authentication methods. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.
- ID: d1739827-146b-4f7f-b52c-1c509253aa57
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

## APIs (4)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/me/authentication/externalAuthenticationMethods` | v1.0, beta | Delegated | Delegated |  | Get-MgUserAuthenticationExternalAuthenticationMethod, Get-MgBetaUserAuthenticationExternalAuthenticationMethod |
| GET | `/me/authentication/externalAuthenticationMethods/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserAuthenticationExternalAuthenticationMethod, Get-MgBetaUserAuthenticationExternalAuthenticationMethod |
| GET | `/users/{id}/authentication/externalauthenticationmethods` | v1.0, beta | Delegated | Delegated |  | Get-MgUserAuthenticationExternalAuthenticationMethod, Get-MgBetaUserAuthenticationExternalAuthenticationMethod |
| GET | `/users/{id}/authentication/externalauthenticationmethods/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserAuthenticationExternalAuthenticationMethod, Get-MgBetaUserAuthenticationExternalAuthenticationMethod |

## Data it exposes

- [externalAuthenticationMethod](https://learn.microsoft.com/graph/api/resources/externalauthenticationmethod?view=graph-rest-1.0)
