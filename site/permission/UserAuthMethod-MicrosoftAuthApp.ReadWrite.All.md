# UserAuthMethod-MicrosoftAuthApp.ReadWrite.All

> Allows the app to read and write Microsoft Authentication methods of all users in your organization that the signed-in user has access to. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.

Source: https://graphpermissions.merill.net/permission/UserAuthMethod-MicrosoftAuthApp.ReadWrite.All.html
Last changed: 2026-12-05 (6 APIs added)
Data checked: 2026-12-25

## Permission types

### Application

- Display name: Read and write all users' Microsoft Authentication methods
- Description: Allows the application to read and write Microsoft Authentication methods of all users in your organization, without a signed-in user. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.
- ID: c833c349-a1ab-4b6d-94a2-fa9a8674420c
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write all users' Microsoft Authentication methods.
- Description: Allows the app to read and write Microsoft Authentication methods of all users in your organization that the signed-in user has access to. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.
- ID: 1b7322b2-5cb3-4f13-928f-d7ca97c5fba9
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (12)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/me/authentication/microsoftAuthenticatorMethods` | v1.0, beta | Application, Delegated |  | UserAuthenticationMethod.Read.All (Application), UserAuthMethod-MicrosoftAuthApp.Read (Delegated) | Get-MgUserAuthenticationMicrosoftAuthenticatorMethod, Get-MgBetaUserAuthenticationMicrosoftAuthenticatorMethod |
| GET | `/me/authentication/microsoftAuthenticatorMethods/{id}` | v1.0, beta | Application, Delegated |  | UserAuthenticationMethod.Read.All (Application), UserAuthMethod-MicrosoftAuthApp.Read (Delegated) | Get-MgUserAuthenticationMicrosoftAuthenticatorMethod, Get-MgBetaUserAuthenticationMicrosoftAuthenticatorMethod |
| DELETE | `/me/authentication/microsoftAuthenticatorMethods/{id}` | v1.0, beta | Application, Delegated | Application | UserAuthenticationMethod.ReadWrite (Delegated) | Remove-MgUserAuthenticationMicrosoftAuthenticatorMethod, Remove-MgBetaUserAuthenticationMicrosoftAuthenticatorMethod |
| GET | `/me/authentication/passwordlessMicrosoftAuthenticatorMethods` | beta | Application, Delegated |  | UserAuthenticationMethod.Read.All (Application), UserAuthMethod-MicrosoftAuthApp.Read (Delegated) | Get-MgBetaUserAuthenticationPasswordlessMicrosoftAuthenticatorMethod |
| GET | `/me/authentication/passwordlessMicrosoftAuthenticatorMethods/{id}` | beta | Application, Delegated |  | UserAuthenticationMethod.Read.All (Application), UserAuthMethod-MicrosoftAuthApp.Read (Delegated) | Get-MgBetaUserAuthenticationPasswordlessMicrosoftAuthenticatorMethod |
| DELETE | `/me/authentication/passwordlessMicrosoftAuthenticatorMethods/{id}` | beta | Application, Delegated |  | UserAuthenticationMethod.ReadWrite (Delegated) | Remove-MgBetaUserAuthenticationPasswordlessMicrosoftAuthenticatorMethod |
| GET | `/users/{id}/authentication/microsoftauthenticatormethods` | v1.0, beta | Application, Delegated |  | UserAuthMethod-MicrosoftAuthApp.Read.All (Application), UserAuthMethod-MicrosoftAuthApp.Read (Delegated) | Get-MgUserAuthenticationMicrosoftAuthenticatorMethod, Get-MgBetaUserAuthenticationMicrosoftAuthenticatorMethod |
| GET | `/users/{id}/authentication/microsoftauthenticatormethods/{id}` | v1.0, beta | Application, Delegated |  | UserAuthMethod-MicrosoftAuthApp.Read.All (Application), UserAuthMethod-MicrosoftAuthApp.Read (Delegated) | Get-MgUserAuthenticationMicrosoftAuthenticatorMethod, Get-MgBetaUserAuthenticationMicrosoftAuthenticatorMethod |
| DELETE | `/users/{id}/authentication/microsoftauthenticatormethods/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgUserAuthenticationMicrosoftAuthenticatorMethod, Remove-MgBetaUserAuthenticationMicrosoftAuthenticatorMethod |
| GET | `/users/{id}/authentication/passwordlessmicrosoftauthenticatormethods` | beta | Application, Delegated |  | UserAuthMethod-MicrosoftAuthApp.Read.All (Application), UserAuthMethod-MicrosoftAuthApp.Read (Delegated) | Get-MgBetaUserAuthenticationPasswordlessMicrosoftAuthenticatorMethod |
| GET | `/users/{id}/authentication/passwordlessmicrosoftauthenticatormethods/{id}` | beta | Application, Delegated |  | UserAuthMethod-MicrosoftAuthApp.Read.All (Application), UserAuthMethod-MicrosoftAuthApp.Read (Delegated) | Get-MgBetaUserAuthenticationPasswordlessMicrosoftAuthenticatorMethod |
| DELETE | `/users/{id}/authentication/passwordlessmicrosoftauthenticatormethods/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaUserAuthenticationPasswordlessMicrosoftAuthenticatorMethod |

## Data it exposes

- [microsoftAuthenticatorAuthenticationMethod](https://learn.microsoft.com/graph/api/resources/microsoftauthenticatorauthenticationmethod?view=graph-rest-1.0)
- [passwordlessmicrosoftauthenticatorauthenticationmethod](https://learn.microsoft.com/graph/api/resources/passwordlessmicrosoftauthenticatorauthenticationmethod?view=graph-rest-1.0)
