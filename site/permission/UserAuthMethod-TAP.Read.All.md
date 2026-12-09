# UserAuthMethod-TAP.Read.All

> Allows the app to read Temporary Access Pass authentication methods of all users in your organization that the signed-in user has access to. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.

Source: https://graphpermissions.merill.net/permission/UserAuthMethod-TAP.Read.All.html
Last changed: 2026-12-05 (2 APIs added)
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Read all users' Temporary Access Pass methods
- Description: Allows the app to read Temporary Access Pass authentication methods of all users in your organization, without a signed-in user. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.
- ID: bf82209c-b22b-4747-ac88-a68be99032cf
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read all users' Temporary Access Pass methods
- Description: Allows the app to read Temporary Access Pass authentication methods of all users in your organization that the signed-in user has access to. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.
- ID: 6976c635-c9c2-41e6-a21d-e6913a155273
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (5)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/me/authentication/temporaryAccessPassMethods` | v1.0, beta | Application, Delegated | Application | UserAuthMethod-TAP.Read (Delegated) | Get-MgUserAuthenticationTemporaryAccessPassMethod, Get-MgBetaUserAuthenticationTemporaryAccessPassMethod |
| GET | `/me/authentication/temporaryAccessPassMethods/{id}` | v1.0, beta | Application, Delegated | Application | UserAuthMethod-TAP.Read (Delegated) | Get-MgUserAuthenticationTemporaryAccessPassMethod, Get-MgBetaUserAuthenticationTemporaryAccessPassMethod |
| GET | `/users/{id}/authentication/temporaryaccesspassmethods` | v1.0, beta | Application, Delegated | Application | UserAuthMethod-TAP.Read (Delegated) | Get-MgUserAuthenticationTemporaryAccessPassMethod, Get-MgBetaUserAuthenticationTemporaryAccessPassMethod |
| POST | `/users/{id}/authentication/temporaryAccessPassMethods` | v1.0, beta | Application, Delegated | Application | UserAuthMethod-TAP.Read (Delegated) | New-MgUserAuthenticationTemporaryAccessPassMethod, New-MgBetaUserAuthenticationTemporaryAccessPassMethod |
| GET | `/users/{id}/authentication/temporaryaccesspassmethods/{id}` | v1.0, beta | Application, Delegated | Application | UserAuthMethod-TAP.Read (Delegated) | Get-MgUserAuthenticationTemporaryAccessPassMethod, Get-MgBetaUserAuthenticationTemporaryAccessPassMethod |

## Data it exposes

- [temporaryAccessPassAuthenticationMethod](https://learn.microsoft.com/graph/api/resources/temporaryaccesspassauthenticationmethod?view=graph-rest-1.0)
- [temporaryAccessPassAuthenticationMethodConfiguration](https://learn.microsoft.com/graph/api/resources/temporaryaccesspassauthenticationmethodconfiguration?view=graph-rest-1.0)
