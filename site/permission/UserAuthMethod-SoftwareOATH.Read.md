# UserAuthMethod-SoftwareOATH.Read

> Allows the app to read the signed-in user's SoftwareOATH authentication methods. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.

Source: https://graphpermissions.merill.net/permission/UserAuthMethod-SoftwareOATH.Read.html
Last changed: 2026-12-05 (2 APIs added)
Data checked: 2026-12-09

## Permission types


### Delegated

- Display name: Read the signed-in user's SoftwareOATH authentication methods
- Description: Allows the app to read the signed-in user's SoftwareOATH authentication methods. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.
- ID: 247f2733-6e3d-46ff-a904-f5fd58eb0d97
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

## APIs (4)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/me/authentication/softwareOathMethods` | v1.0, beta | Delegated | Delegated |  | Get-MgUserAuthenticationSoftwareOathMethod, Get-MgBetaUserAuthenticationSoftwareOathMethod |
| GET | `/me/authentication/softwareOathMethods/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserAuthenticationSoftwareOathMethod, Get-MgBetaUserAuthenticationSoftwareOathMethod |
| GET | `/users/{id}/authentication/softwareoathmethods` | v1.0, beta | Delegated | Delegated |  | Get-MgUserAuthenticationSoftwareOathMethod, Get-MgBetaUserAuthenticationSoftwareOathMethod |
| GET | `/users/{id}/authentication/softwareoathmethods/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserAuthenticationSoftwareOathMethod, Get-MgBetaUserAuthenticationSoftwareOathMethod |

## Data it exposes

- [softwareOathAuthenticationMethod](https://learn.microsoft.com/graph/api/resources/softwareoathauthenticationmethod?view=graph-rest-1.0)
