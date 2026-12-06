# UserAuthMethod-TAP.Read

> Allows the app to read the signed-in user's Temporary Access Pass authentication methods. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.

Source: https://graphpermissions.merill.net/permission/UserAuthMethod-TAP.Read.html
Last changed: 2026-12-05 (2 APIs added)
Data checked: 2026-12-06

## Permission types


### Delegated

- Display name: Read the signed-in user's Temporary Access Pass authentication methods
- Description: Allows the app to read the signed-in user's Temporary Access Pass authentication methods. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.
- ID: 84ded88f-26ba-49d6-b776-efec398de692
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

## APIs (5)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/me/authentication/temporaryAccessPassMethods` | v1.0, beta | Delegated | Delegated |  | Get-MgUserAuthenticationTemporaryAccessPassMethod, Get-MgBetaUserAuthenticationTemporaryAccessPassMethod |
| GET | `/me/authentication/temporaryAccessPassMethods/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserAuthenticationTemporaryAccessPassMethod, Get-MgBetaUserAuthenticationTemporaryAccessPassMethod |
| GET | `/users/{id}/authentication/temporaryaccesspassmethods` | v1.0, beta | Delegated | Delegated |  | Get-MgUserAuthenticationTemporaryAccessPassMethod, Get-MgBetaUserAuthenticationTemporaryAccessPassMethod |
| POST | `/users/{id}/authentication/temporaryAccessPassMethods` | v1.0, beta | Delegated | Delegated |  | New-MgUserAuthenticationTemporaryAccessPassMethod, New-MgBetaUserAuthenticationTemporaryAccessPassMethod |
| GET | `/users/{id}/authentication/temporaryaccesspassmethods/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserAuthenticationTemporaryAccessPassMethod, Get-MgBetaUserAuthenticationTemporaryAccessPassMethod |

## Data it exposes

- [temporaryAccessPassAuthenticationMethod](https://learn.microsoft.com/graph/api/resources/temporaryaccesspassauthenticationmethod?view=graph-rest-1.0)
- [temporaryAccessPassAuthenticationMethodConfiguration](https://learn.microsoft.com/graph/api/resources/temporaryaccesspassauthenticationmethodconfiguration?view=graph-rest-1.0)
