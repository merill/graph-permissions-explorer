# UserAuthMethod-PlatformCred.Read

> Allows the app to read the signed-in user's platform credential authentication methods. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.

Source: https://graphpermissions.merill.net/permission/UserAuthMethod-PlatformCred.Read.html
Last changed: 2026-12-05 (2 APIs added)
Data checked: 2026-12-06

## Permission types


### Delegated

- Display name: Read the signed-in user's platform credential authentication methods
- Description: Allows the app to read the signed-in user's platform credential authentication methods. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.
- ID: 9c694582-e8f2-40e2-8353-fb43e2e0f12a
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

## APIs (4)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/me/authentication/platformCredentialMethods` | v1.0, beta | Delegated | Delegated |  | Get-MgUserAuthenticationPlatformCredentialMethod, Get-MgBetaUserAuthenticationPlatformCredentialMethod |
| GET | `/me/authentication/platformCredentialMethods/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserAuthenticationPlatformCredentialMethod, Get-MgBetaUserAuthenticationPlatformCredentialMethod |
| GET | `/users/{id}/authentication/platformCredentialMethods` | v1.0, beta | Delegated | Delegated |  | Get-MgUserAuthenticationPlatformCredentialMethod, Get-MgBetaUserAuthenticationPlatformCredentialMethod |
| GET | `/users/{id}/authentication/platformCredentialMethods/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserAuthenticationPlatformCredentialMethod, Get-MgBetaUserAuthenticationPlatformCredentialMethod |

## Data it exposes

- [platformCredentialAuthenticationMethod](https://learn.microsoft.com/graph/api/resources/platformcredentialauthenticationmethod?view=graph-rest-1.0)
