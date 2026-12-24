# UserAuthMethod-Email.ReadWrite.All

> Allows the app to read and write email methods of all users in your organization that the signed-in user has access to. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.

Source: https://graphpermissions.merill.net/permission/UserAuthMethod-Email.ReadWrite.All.html
Last changed: 2026-12-05 (5 APIs added)
Data checked: 2026-12-24

## Permission types

### Application

- Display name: Read and write all users' email methods
- Description: Allows the application to read and write email methods of all users in your organization, without a signed-in user. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.
- ID: e8ecb853-1435-4a49-95ba-ec5b31b11672
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write all users' email methods.
- Description: Allows the app to read and write email methods of all users in your organization that the signed-in user has access to. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.
- ID: 074f680f-c89e-45be-880e-5d0642860a1c
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (10)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/me/authentication/emailmethods` | v1.0, beta | Delegated |  | UserAuthMethod-Email.ReadWrite (Delegated) | New-MgUserAuthenticationEmailMethod, New-MgBetaUserAuthenticationEmailMethod |
| GET | `/me/authentication/emailMethods` | v1.0, beta | Application, Delegated |  | UserAuthMethod-Email.Read.All (Application), UserAuthMethod-Email.Read (Delegated) | Get-MgUserAuthenticationEmailMethod, Get-MgBetaUserAuthenticationEmailMethod |
| PATCH | `/me/authentication/emailmethods/{id}` | v1.0, beta | Delegated |  | UserAuthMethod-Email.ReadWrite (Delegated) | Update-MgUserAuthenticationEmailMethod, Update-MgBetaUserAuthenticationEmailMethod |
| GET | `/me/authentication/emailMethods/{id}` | v1.0, beta | Application, Delegated |  | UserAuthMethod-Email.Read.All (Application), UserAuthMethod-Email.Read (Delegated) | Get-MgUserAuthenticationEmailMethod, Get-MgBetaUserAuthenticationEmailMethod |
| DELETE | `/me/authentication/emailMethods/{id}` | v1.0, beta | Application, Delegated | Application | UserAuthMethod-Email.ReadWrite (Delegated) | Remove-MgUserAuthenticationEmailMethod, Remove-MgBetaUserAuthenticationEmailMethod |
| GET | `/users/{id}/authentication/emailmethods` | v1.0, beta | Application, Delegated |  | UserAuthMethod-Email.Read.All (Application), UserAuthMethod-Email.Read (Delegated) | Get-MgUserAuthenticationEmailMethod, Get-MgBetaUserAuthenticationEmailMethod |
| POST | `/users/{id}/authentication/emailMethods` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgUserAuthenticationEmailMethod, New-MgBetaUserAuthenticationEmailMethod |
| GET | `/users/{id}/authentication/emailmethods/{id}` | v1.0, beta | Application, Delegated |  | UserAuthMethod-Email.Read.All (Application), UserAuthMethod-Email.Read (Delegated) | Get-MgUserAuthenticationEmailMethod, Get-MgBetaUserAuthenticationEmailMethod |
| DELETE | `/users/{id}/authentication/emailmethods/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgUserAuthenticationEmailMethod, Remove-MgBetaUserAuthenticationEmailMethod |
| PATCH | `/users/{id}/authentication/emailMethods/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgUserAuthenticationEmailMethod, Update-MgBetaUserAuthenticationEmailMethod |

## Data it exposes

- [emailAuthenticationMethod](https://learn.microsoft.com/graph/api/resources/emailauthenticationmethod?view=graph-rest-1.0)
