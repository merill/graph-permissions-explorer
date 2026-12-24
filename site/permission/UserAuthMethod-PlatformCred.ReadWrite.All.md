# UserAuthMethod-PlatformCred.ReadWrite.All

> Allows the app to read and write platform credentials methods of all users in your organization that the signed-in user has access to. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.

Source: https://graphpermissions.merill.net/permission/UserAuthMethod-PlatformCred.ReadWrite.All.html
Last changed: 2026-12-05 (3 APIs added)
Data checked: 2026-12-24

## Permission types

### Application

- Display name: Read and write all users' platform credentials methods
- Description: Allows the application to read and write platform credentials methods of all users in your organization, without a signed-in user. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.
- ID: 1a87acf4-a9ca-4576-a974-452ea265d5f6
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write all users' platform credentials methods.
- Description: Allows the app to read and write platform credentials methods of all users in your organization that the signed-in user has access to. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.
- ID: cb11bf8c-dde1-4504-b6a5-31e1562b0749
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (6)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/me/authentication/platformCredentialMethods` | v1.0, beta | Application, Delegated |  | UserAuthenticationMethod.Read.All (Application), UserAuthMethod-PlatformCred.Read (Delegated) | Get-MgUserAuthenticationPlatformCredentialMethod, Get-MgBetaUserAuthenticationPlatformCredentialMethod |
| GET | `/me/authentication/platformCredentialMethods/{id}` | v1.0, beta | Delegated |  | UserAuthMethod-PlatformCred.Read (Delegated) | Get-MgUserAuthenticationPlatformCredentialMethod, Get-MgBetaUserAuthenticationPlatformCredentialMethod |
| DELETE | `/me/authentication/platformCredentialMethods/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgUserAuthenticationPlatformCredentialMethod, Remove-MgBetaUserAuthenticationPlatformCredentialMethod |
| GET | `/users/{id}/authentication/platformCredentialMethods` | v1.0, beta | Application, Delegated |  | UserAuthMethod-PlatformCred.Read.All (Application), UserAuthMethod-PlatformCred.Read (Delegated) | Get-MgUserAuthenticationPlatformCredentialMethod, Get-MgBetaUserAuthenticationPlatformCredentialMethod |
| GET | `/users/{id}/authentication/platformCredentialMethods/{id}` | v1.0, beta | Application, Delegated |  | UserAuthMethod-PlatformCred.Read.All (Application), UserAuthMethod-PlatformCred.Read (Delegated) | Get-MgUserAuthenticationPlatformCredentialMethod, Get-MgBetaUserAuthenticationPlatformCredentialMethod |
| DELETE | `/users/{id}/authentication/platformCredentialMethods/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgUserAuthenticationPlatformCredentialMethod, Remove-MgBetaUserAuthenticationPlatformCredentialMethod |

## Data it exposes

- [platformCredentialAuthenticationMethod](https://learn.microsoft.com/graph/api/resources/platformcredentialauthenticationmethod?view=graph-rest-1.0)
