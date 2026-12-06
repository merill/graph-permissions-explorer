# UserAuthMethod-MicrosoftAuthApp.Read

> Allows the app to read the signed-in user's Microsoft Authenticator authentication methods. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.

Source: https://graphpermissions.merill.net/permission/UserAuthMethod-MicrosoftAuthApp.Read.html
Last changed: 2026-12-05 (4 APIs added)
Data checked: 2026-12-06

## Permission types


### Delegated

- Display name: Read the signed-in user's Microsoft Authenticator authentication methods
- Description: Allows the app to read the signed-in user's Microsoft Authenticator authentication methods. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.
- ID: f14a567b-3280-4124-95a0-eca86006967e
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

## APIs (8)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/me/authentication/microsoftAuthenticatorMethods` | v1.0, beta | Delegated | Delegated |  | Get-MgUserAuthenticationMicrosoftAuthenticatorMethod, Get-MgBetaUserAuthenticationMicrosoftAuthenticatorMethod |
| GET | `/me/authentication/microsoftAuthenticatorMethods/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserAuthenticationMicrosoftAuthenticatorMethod, Get-MgBetaUserAuthenticationMicrosoftAuthenticatorMethod |
| GET | `/me/authentication/passwordlessMicrosoftAuthenticatorMethods` | beta | Delegated | Delegated |  | Get-MgBetaUserAuthenticationPasswordlessMicrosoftAuthenticatorMethod |
| GET | `/me/authentication/passwordlessMicrosoftAuthenticatorMethods/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserAuthenticationPasswordlessMicrosoftAuthenticatorMethod |
| GET | `/users/{id}/authentication/microsoftauthenticatormethods` | v1.0, beta | Delegated | Delegated |  | Get-MgUserAuthenticationMicrosoftAuthenticatorMethod, Get-MgBetaUserAuthenticationMicrosoftAuthenticatorMethod |
| GET | `/users/{id}/authentication/microsoftauthenticatormethods/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserAuthenticationMicrosoftAuthenticatorMethod, Get-MgBetaUserAuthenticationMicrosoftAuthenticatorMethod |
| GET | `/users/{id}/authentication/passwordlessmicrosoftauthenticatormethods` | beta | Delegated | Delegated |  | Get-MgBetaUserAuthenticationPasswordlessMicrosoftAuthenticatorMethod |
| GET | `/users/{id}/authentication/passwordlessmicrosoftauthenticatormethods/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserAuthenticationPasswordlessMicrosoftAuthenticatorMethod |

## Data it exposes

- [microsoftAuthenticatorAuthenticationMethod](https://learn.microsoft.com/graph/api/resources/microsoftauthenticatorauthenticationmethod?view=graph-rest-1.0)
- [passwordlessmicrosoftauthenticatorauthenticationmethod](https://learn.microsoft.com/graph/api/resources/passwordlessmicrosoftauthenticatorauthenticationmethod?view=graph-rest-1.0)
