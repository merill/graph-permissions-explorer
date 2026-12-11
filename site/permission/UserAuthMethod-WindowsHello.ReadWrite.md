# UserAuthMethod-WindowsHello.ReadWrite

> Allows the app to read and write the signed-in user's Windows Hello authentication methods. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.

Source: https://graphpermissions.merill.net/permission/UserAuthMethod-WindowsHello.ReadWrite.html
Last changed: 2026-12-05 (3 APIs added)
Data checked: 2026-12-11

## Permission types


### Delegated

- Display name: Read and write the signed-in user's Windows Hello authentication methods
- Description: Allows the app to read and write the signed-in user's Windows Hello authentication methods. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.
- ID: f11e1db9-d419-4a24-b677-792723ffd727
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (6)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/me/authentication/windowsHelloForBusinessMethods` | v1.0, beta | Delegated |  | UserAuthMethod-WindowsHello.Read (Delegated) | Get-MgUserAuthenticationWindowsHelloForBusinessMethod, Get-MgBetaUserAuthenticationWindowsHelloForBusinessMethod |
| GET | `/me/authentication/windowsHelloForBusinessMethods/{id}` | v1.0, beta | Delegated |  | UserAuthMethod-WindowsHello.Read (Delegated) | Get-MgUserAuthenticationWindowsHelloForBusinessMethod, Get-MgBetaUserAuthenticationWindowsHelloForBusinessMethod |
| DELETE | `/me/authentication/windowsHelloForBusinessMethods/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgUserAuthenticationWindowsHelloForBusinessMethod, Remove-MgBetaUserAuthenticationWindowsHelloForBusinessMethod |
| GET | `/users/{id}/authentication/windowshelloforbusinessmethods` | v1.0, beta | Delegated |  | UserAuthMethod-WindowsHello.Read (Delegated) | Get-MgUserAuthenticationWindowsHelloForBusinessMethod, Get-MgBetaUserAuthenticationWindowsHelloForBusinessMethod |
| GET | `/users/{id}/authentication/windowshelloforbusinessmethods/{id}` | v1.0, beta | Delegated |  | UserAuthMethod-WindowsHello.Read (Delegated) | Get-MgUserAuthenticationWindowsHelloForBusinessMethod, Get-MgBetaUserAuthenticationWindowsHelloForBusinessMethod |
| DELETE | `/users/{id}/authentication/windowshelloforbusinessmethods/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgUserAuthenticationWindowsHelloForBusinessMethod, Remove-MgBetaUserAuthenticationWindowsHelloForBusinessMethod |

## Data it exposes

- [windowsHelloForBusinessAuthenticationMethod](https://learn.microsoft.com/graph/api/resources/windowshelloforbusinessauthenticationmethod?view=graph-rest-1.0)
