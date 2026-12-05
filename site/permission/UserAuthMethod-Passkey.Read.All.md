# UserAuthMethod-Passkey.Read.All

> Allows the app to read passkey authentication methods of all users in your organization that the signed-in user has access to. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.

Source: https://graphpermissions.merill.net/permission/UserAuthMethod-Passkey.Read.All.html
Last changed: 2026-12-05 (2 APIs added)
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Read all users' passkey authentication methods
- Description: Allows the app to read passkey authentication methods of all users in your organization, without a signed-in user. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.
- ID: 72e00c1d-3e3d-43bb-a0b9-c435611bb1d2
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read all users' passkey authentication methods
- Description: Allows the app to read passkey authentication methods of all users in your organization that the signed-in user has access to. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.
- ID: 14195339-1fe4-48a7-a0d3-a39eb9fd8958
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (4)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/me/authentication/fido2Methods` | v1.0, beta | Application, Delegated | Application | UserAuthMethod-Passkey.Read (Delegated) | Get-MgUserAuthenticationFido2Method, Get-MgBetaUserAuthenticationFido2Method |
| GET | `/me/authentication/fido2Methods/{id}` | v1.0, beta | Application, Delegated | Application | UserAuthMethod-Passkey.Read (Delegated) | Get-MgUserAuthenticationFido2Method, Get-MgBetaUserAuthenticationFido2Method |
| GET | `/users/{id}/authentication/fido2Methods` | v1.0, beta | Application, Delegated | Application | UserAuthMethod-Passkey.Read (Delegated) | Get-MgUserAuthenticationFido2Method, Get-MgBetaUserAuthenticationFido2Method |
| GET | `/users/{id}/authentication/fido2Methods/{id}` | v1.0, beta | Application, Delegated | Application | UserAuthMethod-Passkey.Read (Delegated) | Get-MgUserAuthenticationFido2Method, Get-MgBetaUserAuthenticationFido2Method |

## Data it exposes

- [fido2AuthenticationMethod](https://learn.microsoft.com/graph/api/resources/fido2authenticationmethod?view=graph-rest-1.0)
