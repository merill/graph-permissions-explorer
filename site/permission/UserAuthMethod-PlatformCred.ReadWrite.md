# UserAuthMethod-PlatformCred.ReadWrite

> Allows the app to read and write the signed-in user's platform credential authentication methods. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.

Source: https://graphpermissions.merill.net/permission/UserAuthMethod-PlatformCred.ReadWrite.html
Last changed: 2026-12-05 (3 APIs added)
Data checked: 2026-12-07

## Permission types


### Delegated

- Display name: Read and write the signed-in user's platform credential authentication methods
- Description: Allows the app to read and write the signed-in user's platform credential authentication methods. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.
- ID: 70327f81-b953-43c9-92d3-131c74e4beb8
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (6)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/me/authentication/platformCredentialMethods` | v1.0, beta | Delegated |  | UserAuthMethod-PlatformCred.Read (Delegated) | Get-MgUserAuthenticationPlatformCredentialMethod, Get-MgBetaUserAuthenticationPlatformCredentialMethod |
| GET | `/me/authentication/platformCredentialMethods/{id}` | v1.0, beta | Delegated |  | UserAuthMethod-PlatformCred.Read (Delegated) | Get-MgUserAuthenticationPlatformCredentialMethod, Get-MgBetaUserAuthenticationPlatformCredentialMethod |
| DELETE | `/me/authentication/platformCredentialMethods/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgUserAuthenticationPlatformCredentialMethod, Remove-MgBetaUserAuthenticationPlatformCredentialMethod |
| GET | `/users/{id}/authentication/platformCredentialMethods` | v1.0, beta | Delegated |  | UserAuthMethod-PlatformCred.Read (Delegated) | Get-MgUserAuthenticationPlatformCredentialMethod, Get-MgBetaUserAuthenticationPlatformCredentialMethod |
| GET | `/users/{id}/authentication/platformCredentialMethods/{id}` | v1.0, beta | Delegated |  | UserAuthMethod-PlatformCred.Read (Delegated) | Get-MgUserAuthenticationPlatformCredentialMethod, Get-MgBetaUserAuthenticationPlatformCredentialMethod |
| DELETE | `/users/{id}/authentication/platformCredentialMethods/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgUserAuthenticationPlatformCredentialMethod, Remove-MgBetaUserAuthenticationPlatformCredentialMethod |

## Data it exposes

- [platformCredentialAuthenticationMethod](https://learn.microsoft.com/graph/api/resources/platformcredentialauthenticationmethod?view=graph-rest-1.0)
