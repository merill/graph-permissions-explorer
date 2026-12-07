# UserAuthMethod-Passkey.ReadWrite

> Allows the app to read and write the signed-in user's passkey authentication methods. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.

Source: https://graphpermissions.merill.net/permission/UserAuthMethod-Passkey.ReadWrite.html
Last changed: 2026-12-05 (4 APIs added)
Data checked: 2026-12-07

## Permission types


### Delegated

- Display name: Read and write the signed-in user's passkey authentication methods
- Description: Allows the app to read and write the signed-in user's passkey authentication methods. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.
- ID: b2de7db9-10f7-4800-b04c-b5b91e4891d6
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (10)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/me/authentication/fido2Methods` | v1.0, beta | Delegated |  | UserAuthMethod-Passkey.Read (Delegated) | Get-MgUserAuthenticationFido2Method, Get-MgBetaUserAuthenticationFido2Method |
| POST | `/me/authentication/fido2Methods` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/authentication/fido2Methods/{id}` | v1.0, beta | Delegated |  | UserAuthMethod-Passkey.Read (Delegated) | Get-MgUserAuthenticationFido2Method, Get-MgBetaUserAuthenticationFido2Method |
| PATCH | `/me/authentication/fido2Methods/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/me/authentication/fido2Methods/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgUserAuthenticationFido2Method, Remove-MgBetaUserAuthenticationFido2Method |
| GET | `/me/authentication/fido2Methods/creationOptions` | v1.0, beta | Delegated | Delegated |  | Invoke-MgCreationUserAuthenticationFido2MethodOption |
| GET | `/users/{id}/authentication/fido2Methods` | v1.0, beta | Delegated |  | UserAuthMethod-Passkey.Read (Delegated) | Get-MgUserAuthenticationFido2Method, Get-MgBetaUserAuthenticationFido2Method |
| GET | `/users/{id}/authentication/fido2Methods/{id}` | v1.0, beta | Delegated |  | UserAuthMethod-Passkey.Read (Delegated) | Get-MgUserAuthenticationFido2Method, Get-MgBetaUserAuthenticationFido2Method |
| PATCH | `/users/{id}/authentication/fido2Methods/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/users/{id}/authentication/fido2Methods/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgUserAuthenticationFido2Method, Remove-MgBetaUserAuthenticationFido2Method |

## Data it exposes

- [fido2AuthenticationMethod](https://learn.microsoft.com/graph/api/resources/fido2authenticationmethod?view=graph-rest-1.0)
