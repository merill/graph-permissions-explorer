# UserAuthMethod-TAP.ReadWrite

> Allows the app to read and write the signed-in user's Temporary Access Pass authentication methods. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.

Source: https://graphpermissions.merill.net/permission/UserAuthMethod-TAP.ReadWrite.html
Last changed: 2026-12-05 (4 APIs added)
Data checked: 2026-12-09

## Permission types


### Delegated

- Display name: Read and write the signed-in user's Temporary Access Pass authentication methods
- Description: Allows the app to read and write the signed-in user's Temporary Access Pass authentication methods. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.
- ID: 2424436d-902f-4651-a1c7-b3b93147c960
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (8)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/me/authentication/temporaryaccesspassmethods` | v1.0, beta | Delegated | Delegated |  | New-MgUserAuthenticationTemporaryAccessPassMethod, New-MgBetaUserAuthenticationTemporaryAccessPassMethod |
| GET | `/me/authentication/temporaryAccessPassMethods` | v1.0, beta | Delegated |  | UserAuthMethod-TAP.Read (Delegated) | Get-MgUserAuthenticationTemporaryAccessPassMethod, Get-MgBetaUserAuthenticationTemporaryAccessPassMethod |
| GET | `/me/authentication/temporaryAccessPassMethods/{id}` | v1.0, beta | Delegated |  | UserAuthMethod-TAP.Read (Delegated) | Get-MgUserAuthenticationTemporaryAccessPassMethod, Get-MgBetaUserAuthenticationTemporaryAccessPassMethod |
| DELETE | `/me/authentication/temporaryAccessPassMethods/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgUserAuthenticationTemporaryAccessPassMethod, Remove-MgBetaUserAuthenticationTemporaryAccessPassMethod |
| GET | `/users/{id}/authentication/temporaryaccesspassmethods` | v1.0, beta | Delegated |  | UserAuthMethod-TAP.Read (Delegated) | Get-MgUserAuthenticationTemporaryAccessPassMethod, Get-MgBetaUserAuthenticationTemporaryAccessPassMethod |
| POST | `/users/{id}/authentication/temporaryAccessPassMethods` | v1.0, beta | Delegated |  | UserAuthMethod-TAP.Read (Delegated) | New-MgUserAuthenticationTemporaryAccessPassMethod, New-MgBetaUserAuthenticationTemporaryAccessPassMethod |
| GET | `/users/{id}/authentication/temporaryaccesspassmethods/{id}` | v1.0, beta | Delegated |  | UserAuthMethod-TAP.Read (Delegated) | Get-MgUserAuthenticationTemporaryAccessPassMethod, Get-MgBetaUserAuthenticationTemporaryAccessPassMethod |
| DELETE | `/users/{id}/authentication/temporaryaccesspassmethods/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgUserAuthenticationTemporaryAccessPassMethod, Remove-MgBetaUserAuthenticationTemporaryAccessPassMethod |

## Data it exposes

- [temporaryAccessPassAuthenticationMethod](https://learn.microsoft.com/graph/api/resources/temporaryaccesspassauthenticationmethod?view=graph-rest-1.0)
- [temporaryAccessPassAuthenticationMethodConfiguration](https://learn.microsoft.com/graph/api/resources/temporaryaccesspassauthenticationmethodconfiguration?view=graph-rest-1.0)
