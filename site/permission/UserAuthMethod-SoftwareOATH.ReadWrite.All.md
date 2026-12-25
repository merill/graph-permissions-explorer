# UserAuthMethod-SoftwareOATH.ReadWrite.All

> Allows the app to read and write SoftwareOATH authentication methods of all users in your organization that the signed-in user has access to. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.

Source: https://graphpermissions.merill.net/permission/UserAuthMethod-SoftwareOATH.ReadWrite.All.html
Last changed: 2026-12-05 (3 APIs added)
Data checked: 2026-12-25

## Permission types

### Application

- Display name: Read and write all users' SoftwareOATH methods
- Description: Allows the application to read and write SoftwareOATH authentication methods of all users in your organization, without a signed-in user. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.
- ID: 787442d4-3c6e-4e99-aa95-8ccca20a48ff
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write all users' SoftwareOATH methods.
- Description: Allows the app to read and write SoftwareOATH authentication methods of all users in your organization that the signed-in user has access to. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.
- ID: 5b34c8b5-2396-4b35-b284-83fb6a3e73ce
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (6)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/me/authentication/softwareOathMethods` | v1.0, beta | Application, Delegated |  | UserAuthenticationMethod.Read.All (Application), UserAuthMethod-SoftwareOATH.Read (Delegated) | Get-MgUserAuthenticationSoftwareOathMethod, Get-MgBetaUserAuthenticationSoftwareOathMethod |
| GET | `/me/authentication/softwareOathMethods/{id}` | v1.0, beta | Application, Delegated |  | UserAuthenticationMethod.Read.All (Application), UserAuthMethod-SoftwareOATH.Read (Delegated) | Get-MgUserAuthenticationSoftwareOathMethod, Get-MgBetaUserAuthenticationSoftwareOathMethod |
| DELETE | `/me/authentication/softwareOathMethods/{id}` | v1.0, beta | Application, Delegated | Application | UserAuthenticationMethod.ReadWrite (Delegated) | Remove-MgUserAuthenticationSoftwareOathMethod, Remove-MgBetaUserAuthenticationSoftwareOathMethod |
| GET | `/users/{id}/authentication/softwareoathmethods` | v1.0, beta | Application, Delegated |  | UserAuthMethod-SoftwareOATH.Read.All (Application), UserAuthMethod-SoftwareOATH.Read (Delegated) | Get-MgUserAuthenticationSoftwareOathMethod, Get-MgBetaUserAuthenticationSoftwareOathMethod |
| GET | `/users/{id}/authentication/softwareoathmethods/{id}` | v1.0, beta | Application, Delegated |  | UserAuthMethod-SoftwareOATH.Read.All (Application), UserAuthMethod-SoftwareOATH.Read (Delegated) | Get-MgUserAuthenticationSoftwareOathMethod, Get-MgBetaUserAuthenticationSoftwareOathMethod |
| DELETE | `/users/{id}/authentication/softwareoathmethods/{id}` | v1.0, beta | Application, Delegated | Application | UserAuthMethod-SoftwareOATH.ReadWrite (Delegated) | Remove-MgUserAuthenticationSoftwareOathMethod, Remove-MgBetaUserAuthenticationSoftwareOathMethod |

## Data it exposes

- [softwareOathAuthenticationMethod](https://learn.microsoft.com/graph/api/resources/softwareoathauthenticationmethod?view=graph-rest-1.0)
