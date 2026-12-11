# UserAuthMethod-Password.ReadWrite

> Allows the app to read and write the signed-in user's password authentication methods. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.

Source: https://graphpermissions.merill.net/permission/UserAuthMethod-Password.ReadWrite.html
Last changed: 2026-12-05 (3 APIs added)
Data checked: 2026-12-11

## Permission types


### Delegated

- Display name: Read and write the signed-in user's password authentication methods
- Description: Allows the app to read and write the signed-in user's password authentication methods. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.
- ID: 60cce20d-d41e-4594-b391-84bbf8cc31f3
- Admin consent required: No
- Microsoft privilege level: 3 (High)

## APIs (6)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/me/authentication/passwordMethods` | v1.0, beta | Delegated |  | UserAuthMethod-Password.Read (Delegated) | Get-MgUserAuthenticationPasswordMethod, Get-MgBetaUserAuthenticationPasswordMethod |
| GET | `/me/authentication/passwordMethods/{id}` | v1.0, beta | Delegated |  | UserAuthMethod-Password.Read (Delegated) | Get-MgUserAuthenticationPasswordMethod, Get-MgBetaUserAuthenticationPasswordMethod |
| GET | `/me/authentication/passwordmethods/{id}/isUpdateSupported` | v1.0, beta | Delegated |  | UserAuthMethod-Password.Read (Delegated) |  |
| GET | `/users/{id}/authentication/passwordmethods` | v1.0, beta | Delegated |  | UserAuthMethod-Password.Read (Delegated) | Get-MgUserAuthenticationPasswordMethod, Get-MgBetaUserAuthenticationPasswordMethod |
| GET | `/users/{id}/authentication/passwordmethods/{id}` | v1.0, beta | Delegated |  | UserAuthMethod-Password.Read (Delegated) | Get-MgUserAuthenticationPasswordMethod, Get-MgBetaUserAuthenticationPasswordMethod |
| GET | `/users/{id}/authentication/passwordmethods/{id}/isUpdateSupported` | v1.0, beta | Delegated |  | UserAuthMethod-Password.Read (Delegated) |  |

## Data it exposes

- [passwordAuthenticationMethod](https://learn.microsoft.com/graph/api/resources/passwordauthenticationmethod?view=graph-rest-1.0)
