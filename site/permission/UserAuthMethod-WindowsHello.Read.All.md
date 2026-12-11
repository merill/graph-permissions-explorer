# UserAuthMethod-WindowsHello.Read.All

> Allows the app to read Windows Hello authentication methods of all users in your organization that the signed-in user has access to. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.

Source: https://graphpermissions.merill.net/permission/UserAuthMethod-WindowsHello.Read.All.html
Last changed: 2026-12-05 (2 APIs added)
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Read all users' Windows Hello methods
- Description: Allows the app to read Windows Hello authentication methods of all users in your organization, without a signed-in user. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.
- ID: 9b8dd4c7-8cca-4ef5-a34a-9c2c75fcc934
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read all users' Windows Hello methods
- Description: Allows the app to read Windows Hello authentication methods of all users in your organization that the signed-in user has access to. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.
- ID: ff37d46d-b88a-4e0c-85ee-7e26c37b18eb
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (4)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/me/authentication/windowsHelloForBusinessMethods` | v1.0, beta | Application, Delegated | Application | UserAuthMethod-WindowsHello.Read (Delegated) | Get-MgUserAuthenticationWindowsHelloForBusinessMethod, Get-MgBetaUserAuthenticationWindowsHelloForBusinessMethod |
| GET | `/me/authentication/windowsHelloForBusinessMethods/{id}` | v1.0, beta | Application, Delegated | Application | UserAuthMethod-WindowsHello.Read (Delegated) | Get-MgUserAuthenticationWindowsHelloForBusinessMethod, Get-MgBetaUserAuthenticationWindowsHelloForBusinessMethod |
| GET | `/users/{id}/authentication/windowshelloforbusinessmethods` | v1.0, beta | Application, Delegated | Application | UserAuthMethod-WindowsHello.Read (Delegated) | Get-MgUserAuthenticationWindowsHelloForBusinessMethod, Get-MgBetaUserAuthenticationWindowsHelloForBusinessMethod |
| GET | `/users/{id}/authentication/windowshelloforbusinessmethods/{id}` | v1.0, beta | Application, Delegated | Application | UserAuthMethod-WindowsHello.Read (Delegated) | Get-MgUserAuthenticationWindowsHelloForBusinessMethod, Get-MgBetaUserAuthenticationWindowsHelloForBusinessMethod |

## Data it exposes

- [windowsHelloForBusinessAuthenticationMethod](https://learn.microsoft.com/graph/api/resources/windowshelloforbusinessauthenticationmethod?view=graph-rest-1.0)
