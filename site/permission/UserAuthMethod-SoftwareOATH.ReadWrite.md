# UserAuthMethod-SoftwareOATH.ReadWrite

> Allows the app to read and write the signed-in user's SoftwareOATH authentication methods. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.

Source: https://graphpermissions.merill.net/permission/UserAuthMethod-SoftwareOATH.ReadWrite.html
Last changed: 2026-12-05 (3 APIs added)
Data checked: 2026-12-05

## Permission types


### Delegated

- Display name: Read and write the signed-in user's SoftwareOATH authentication methods
- Description: Allows the app to read and write the signed-in user's SoftwareOATH authentication methods. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.
- ID: 16721eb3-4493-4ae1-9542-264d9ffe3ce9
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (6)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/me/authentication/softwareOathMethods` | v1.0, beta | Delegated |  | UserAuthMethod-SoftwareOATH.Read (Delegated) | Get-MgUserAuthenticationSoftwareOathMethod, Get-MgBetaUserAuthenticationSoftwareOathMethod |
| GET | `/me/authentication/softwareOathMethods/{id}` | v1.0, beta | Delegated |  | UserAuthMethod-SoftwareOATH.Read (Delegated) | Get-MgUserAuthenticationSoftwareOathMethod, Get-MgBetaUserAuthenticationSoftwareOathMethod |
| DELETE | `/me/authentication/softwareOathMethods/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgUserAuthenticationSoftwareOathMethod, Remove-MgBetaUserAuthenticationSoftwareOathMethod |
| GET | `/users/{id}/authentication/softwareoathmethods` | v1.0, beta | Delegated |  | UserAuthMethod-SoftwareOATH.Read (Delegated) | Get-MgUserAuthenticationSoftwareOathMethod, Get-MgBetaUserAuthenticationSoftwareOathMethod |
| GET | `/users/{id}/authentication/softwareoathmethods/{id}` | v1.0, beta | Delegated |  | UserAuthMethod-SoftwareOATH.Read (Delegated) | Get-MgUserAuthenticationSoftwareOathMethod, Get-MgBetaUserAuthenticationSoftwareOathMethod |
| DELETE | `/users/{id}/authentication/softwareoathmethods/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgUserAuthenticationSoftwareOathMethod, Remove-MgBetaUserAuthenticationSoftwareOathMethod |

## Data it exposes

- [softwareOathAuthenticationMethod](https://learn.microsoft.com/graph/api/resources/softwareoathauthenticationmethod?view=graph-rest-1.0)
