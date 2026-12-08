# UserAuthMethod-Passkey.ReadWrite.All

> Allows the app to read and write passkey authentication methods of all users in your organization that the signed-in user has access to. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.

Source: https://graphpermissions.merill.net/permission/UserAuthMethod-Passkey.ReadWrite.All.html
Last changed: 2026-12-05 (2 APIs added)
Data checked: 2026-12-08

## Permission types

### Application

- Display name: Read and write all users' passkey authentication methods
- Description: Allows the application to read and write passkey authentication methods of all users in your organization, without a signed-in user. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods
- ID: 0400e371-7db1-4338-a269-96069eb65227
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write all users' passkey methods.
- Description: Allows the app to read and write passkey authentication methods of all users in your organization that the signed-in user has access to. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.
- ID: 64930478-d0ea-4671-ad72-fe0d9821df09
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (8)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/me/authentication/fido2Methods` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| GET | `/me/authentication/fido2Methods/{id}` | v1.0, beta | Application, Delegated |  | UserAuthMethod-Passkey.Read.All (Application), UserAuthMethod-Passkey.Read (Delegated) | Get-MgUserAuthenticationFido2Method, Get-MgBetaUserAuthenticationFido2Method |
| DELETE | `/me/authentication/fido2Methods/{id}` | v1.0, beta | Application, Delegated | Application | UserAuthMethod-Passkey.ReadWrite (Delegated) | Remove-MgUserAuthenticationFido2Method, Remove-MgBetaUserAuthenticationFido2Method |
| POST | `/users/{id}/authentication/fido2Methods` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/authentication/fido2Methods/{id}` | v1.0, beta | Application, Delegated |  | UserAuthMethod-Passkey.Read.All (Application), UserAuthMethod-Passkey.Read (Delegated) | Get-MgUserAuthenticationFido2Method, Get-MgBetaUserAuthenticationFido2Method |
| PATCH | `/users/{id}/authentication/fido2Methods/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/users/{id}/authentication/fido2Methods/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgUserAuthenticationFido2Method, Remove-MgBetaUserAuthenticationFido2Method |
| GET | `/users/{id}/authentication/fido2Methods/creationOptions` | v1.0 | Application, Delegated | Application, Delegated |  | Invoke-MgCreationUserAuthenticationFido2MethodOption |

## Data it exposes

- [fido2AuthenticationMethod](https://learn.microsoft.com/graph/api/resources/fido2authenticationmethod?view=graph-rest-1.0)
- [webauthnCredentialCreationOptions](https://learn.microsoft.com/graph/api/resources/webauthncredentialcreationoptions?view=graph-rest-1.0)
- [webauthnPublicKeyCredential](https://learn.microsoft.com/graph/api/resources/webauthnpublickeycredential?view=graph-rest-1.0)
