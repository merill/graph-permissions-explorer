# UserAuthMethod-WindowsHello.ReadWrite.All

> Allows the app to read and write Windows Hello authentication methods of all users in your organization that the signed-in user has access to. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.

Source: https://graphpermissions.merill.net/permission/UserAuthMethod-WindowsHello.ReadWrite.All.html
Last changed: 2026-12-05 (3 APIs added)
Data checked: 2026-12-24

## Permission types

### Application

- Display name: Read and write all users' Windows Hello authentication methods
- Description: Allows the application to read and write Windows Hello authentication methods of all users in your organization, without a signed-in user. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.
- ID: f14eee8a-713e-45aa-8223-2ab74632db1a
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write all users' Windows Hello methods.
- Description: Allows the app to read and write Windows Hello authentication methods of all users in your organization that the signed-in user has access to. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.
- ID: 13eae17d-aaa4-47b8-aaee-0eb33c6e2450
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (6)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/me/authentication/windowsHelloForBusinessMethods` | v1.0, beta | Application, Delegated |  | UserAuthenticationMethod.Read.All (Application), UserAuthMethod-WindowsHello.Read (Delegated) | Get-MgUserAuthenticationWindowsHelloForBusinessMethod, Get-MgBetaUserAuthenticationWindowsHelloForBusinessMethod |
| GET | `/me/authentication/windowsHelloForBusinessMethods/{id}` | v1.0, beta | Application, Delegated |  | UserAuthenticationMethod.Read.All (Application), UserAuthMethod-WindowsHello.Read (Delegated) | Get-MgUserAuthenticationWindowsHelloForBusinessMethod, Get-MgBetaUserAuthenticationWindowsHelloForBusinessMethod |
| DELETE | `/me/authentication/windowsHelloForBusinessMethods/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgUserAuthenticationWindowsHelloForBusinessMethod, Remove-MgBetaUserAuthenticationWindowsHelloForBusinessMethod |
| GET | `/users/{id}/authentication/windowshelloforbusinessmethods` | v1.0, beta | Application, Delegated |  | UserAuthMethod-WindowsHello.Read.All (Application), UserAuthMethod-WindowsHello.Read (Delegated) | Get-MgUserAuthenticationWindowsHelloForBusinessMethod, Get-MgBetaUserAuthenticationWindowsHelloForBusinessMethod |
| GET | `/users/{id}/authentication/windowshelloforbusinessmethods/{id}` | v1.0, beta | Application, Delegated |  | UserAuthMethod-WindowsHello.Read.All (Application), UserAuthMethod-WindowsHello.Read (Delegated) | Get-MgUserAuthenticationWindowsHelloForBusinessMethod, Get-MgBetaUserAuthenticationWindowsHelloForBusinessMethod |
| DELETE | `/users/{id}/authentication/windowshelloforbusinessmethods/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgUserAuthenticationWindowsHelloForBusinessMethod, Remove-MgBetaUserAuthenticationWindowsHelloForBusinessMethod |

## Data it exposes

- [windowsHelloForBusinessAuthenticationMethod](https://learn.microsoft.com/graph/api/resources/windowshelloforbusinessauthenticationmethod?view=graph-rest-1.0)
