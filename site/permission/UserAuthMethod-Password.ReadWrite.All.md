# UserAuthMethod-Password.ReadWrite.All

> Allows the app to read and write password authentication methods of all users in your organization that the signed-in user has access to. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.

Source: https://graphpermissions.merill.net/permission/UserAuthMethod-Password.ReadWrite.All.html
Last changed: 2026-12-05 (2 APIs added)
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read and write all users' password authentication methods
- Description: Allows the application to read and write password authentication methods of all users in your organization, without a signed-in user. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.
- ID: f6d38dfd-ec08-4995-8f07-23e929df0936
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write all users' password methods.
- Description: Allows the app to read and write password authentication methods of all users in your organization that the signed-in user has access to. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.
- ID: 7f5b683d-df96-4690-a88d-6e336ed6dc7c
- Admin consent required: No
- Microsoft privilege level: 3 (High)

## APIs (6)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/me/authentication/passwordMethods` | v1.0, beta | Application, Delegated |  | UserAuthMethod-Password.Read.All (Application), UserAuthMethod-Password.Read (Delegated) | Get-MgUserAuthenticationPasswordMethod, Get-MgBetaUserAuthenticationPasswordMethod |
| GET | `/me/authentication/passwordMethods/{id}` | v1.0, beta | Application, Delegated |  | UserAuthMethod-Password.Read.All (Application), UserAuthMethod-Password.Read (Delegated) | Get-MgUserAuthenticationPasswordMethod, Get-MgBetaUserAuthenticationPasswordMethod |
| GET | `/users/{id}/authentication/passwordmethods` | v1.0, beta | Application, Delegated |  | UserAuthMethod-Password.Read.All (Application), UserAuthMethod-Password.Read (Delegated) | Get-MgUserAuthenticationPasswordMethod, Get-MgBetaUserAuthenticationPasswordMethod |
| GET | `/users/{id}/authentication/passwordmethods/{id}` | v1.0, beta | Application, Delegated |  | UserAuthMethod-Password.Read.All (Application), UserAuthMethod-Password.Read (Delegated) | Get-MgUserAuthenticationPasswordMethod, Get-MgBetaUserAuthenticationPasswordMethod |
| POST | `/users/{id}/authentication/passwordmethods/{id}/changepassword` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/users/{id}/authentication/passwordmethods/{id}/resetpassword` | v1.0, beta | Delegated | Delegated |  |  |

## Data it exposes

- [passwordAuthenticationMethod](https://learn.microsoft.com/graph/api/resources/passwordauthenticationmethod?view=graph-rest-1.0)
