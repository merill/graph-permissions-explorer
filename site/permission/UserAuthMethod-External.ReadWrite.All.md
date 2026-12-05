# UserAuthMethod-External.ReadWrite.All

> Allows the app to read and write external authentication methods of all users in your organization that the signed-in user has access to. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.

Source: https://graphpermissions.merill.net/permission/UserAuthMethod-External.ReadWrite.All.html
Last changed: 2026-12-05 (2 APIs added)
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Read and write all users' external authentication methods
- Description: Allows the application to read and write external authentication methods of all users in your organization, without a signed-in user. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.
- ID: c7a22c2e-5b01-4129-8159-6c8be2c78f16
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write all users' external methods.
- Description: Allows the app to read and write external authentication methods of all users in your organization that the signed-in user has access to. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.
- ID: 9d91805d-0f53-43e3-a0f3-303ad4f3056f
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (7)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/me/authentication/externalAuthenticationMethods` | v1.0, beta | Application, Delegated |  | UserAuthMethod-External.Read.All (Application), UserAuthMethod-External.Read (Delegated) | Get-MgUserAuthenticationExternalAuthenticationMethod, Get-MgBetaUserAuthenticationExternalAuthenticationMethod |
| GET | `/me/authentication/externalAuthenticationMethods/{id}` | v1.0, beta | Application, Delegated |  | UserAuthMethod-External.Read.All (Application), UserAuthMethod-External.Read (Delegated) | Get-MgUserAuthenticationExternalAuthenticationMethod, Get-MgBetaUserAuthenticationExternalAuthenticationMethod |
| GET | `/users/{id}/authentication/externalauthenticationmethods` | v1.0, beta | Application, Delegated |  | UserAuthMethod-External.Read.All (Application), UserAuthMethod-External.Read (Delegated) | Get-MgUserAuthenticationExternalAuthenticationMethod, Get-MgBetaUserAuthenticationExternalAuthenticationMethod |
| POST | `/users/{id}/authentication/externalAuthenticationMethods` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgUserAuthenticationExternalAuthenticationMethod, New-MgBetaUserAuthenticationExternalAuthenticationMethod |
| GET | `/users/{id}/authentication/externalauthenticationmethods/{id}` | v1.0, beta | Application, Delegated |  | UserAuthMethod-External.Read.All (Application), UserAuthMethod-External.Read (Delegated) | Get-MgUserAuthenticationExternalAuthenticationMethod, Get-MgBetaUserAuthenticationExternalAuthenticationMethod |
| DELETE | `/users/{id}/authentication/externalauthenticationmethods/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgUserAuthenticationExternalAuthenticationMethod, Remove-MgBetaUserAuthenticationExternalAuthenticationMethod |
| DELETE | `/users/{id}/authentication/externalAuthenticationMethods/{id}/$ref` | v1.0, beta | Application, Delegated | Application | UserAuthMethod-External.ReadWrite (Delegated) |  |

## Data it exposes

- [externalAuthenticationMethod](https://learn.microsoft.com/graph/api/resources/externalauthenticationmethod?view=graph-rest-1.0)
