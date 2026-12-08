# UserAuthMethod-External.ReadWrite

> Allows the app to read and write the signed-in user's external authentication methods. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.

Source: https://graphpermissions.merill.net/permission/UserAuthMethod-External.ReadWrite.html
Last changed: 2026-12-05 (2 APIs added)
Data checked: 2026-12-08

## Permission types


### Delegated

- Display name: Read and write the signed-in user's external authentication methods
- Description: Allows the app to read and write the signed-in user's external authentication methods. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.
- ID: 28c2e8f9-828a-4691-a090-f2f0b7fc07b3
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (7)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/me/authentication/externalAuthenticationMethods` | v1.0, beta | Delegated |  | UserAuthMethod-External.Read (Delegated) | Get-MgUserAuthenticationExternalAuthenticationMethod, Get-MgBetaUserAuthenticationExternalAuthenticationMethod |
| GET | `/me/authentication/externalAuthenticationMethods/{id}` | v1.0, beta | Delegated |  | UserAuthMethod-External.Read (Delegated) | Get-MgUserAuthenticationExternalAuthenticationMethod, Get-MgBetaUserAuthenticationExternalAuthenticationMethod |
| GET | `/users/{id}/authentication/externalauthenticationmethods` | v1.0, beta | Delegated |  | UserAuthMethod-External.Read (Delegated) | Get-MgUserAuthenticationExternalAuthenticationMethod, Get-MgBetaUserAuthenticationExternalAuthenticationMethod |
| POST | `/users/{id}/authentication/externalAuthenticationMethods` | v1.0, beta | Delegated | Delegated |  | New-MgUserAuthenticationExternalAuthenticationMethod, New-MgBetaUserAuthenticationExternalAuthenticationMethod |
| GET | `/users/{id}/authentication/externalauthenticationmethods/{id}` | v1.0, beta | Delegated |  | UserAuthMethod-External.Read (Delegated) | Get-MgUserAuthenticationExternalAuthenticationMethod, Get-MgBetaUserAuthenticationExternalAuthenticationMethod |
| DELETE | `/users/{id}/authentication/externalauthenticationmethods/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgUserAuthenticationExternalAuthenticationMethod, Remove-MgBetaUserAuthenticationExternalAuthenticationMethod |
| DELETE | `/users/{id}/authentication/externalAuthenticationMethods/{id}/$ref` | v1.0, beta | Delegated | Delegated |  |  |

## Data it exposes

- [externalAuthenticationMethod](https://learn.microsoft.com/graph/api/resources/externalauthenticationmethod?view=graph-rest-1.0)
