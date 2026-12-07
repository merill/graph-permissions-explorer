# UserAuthMethod-QR.ReadWrite.All

> Allows the app to read and write QR authentication methods of all users in your organization that the signed-in user has access to. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.

Source: https://graphpermissions.merill.net/permission/UserAuthMethod-QR.ReadWrite.All.html
Last changed: 2026-12-05 (11 APIs added)
Data checked: 2026-12-07

## Permission types

### Application

- Display name: Read and write all users' QR methods
- Description: Allows the application to read and write QR authentication methods of all users in your organization, without a signed-in user. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.
- ID: 4869299f-18c3-40c8-98f2-222657e67db1
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write all users' QR methods.
- Description: Allows the app to read and write QR authentication methods of all users in your organization that the signed-in user has access to. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.
- ID: db39086a-da7d-4cbd-9ac0-6816f9a80c95
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (26)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| PATCH | `/me/authentication/qrcodepinmethod` | beta | Delegated |  | UserAuthMethod-QR.ReadWrite (Delegated) |  |
| GET | `/me/authentication/qrCodePinMethod` | beta | Application, Delegated |  | UserAuthMethod-QR.Read.All (Application), UserAuthMethod-QR.Read (Delegated) | Get-MgBetaUserAuthenticationQrCodePinMethod |
| PUT | `/me/authentication/qrCodePinMethod` | v1.0, beta | Application, Delegated | Application | UserAuthMethod-QR.ReadWrite (Delegated) |  |
| DELETE | `/me/authentication/qrCodePinMethod` | beta | Application, Delegated | Application | UserAuthMethod-QR.ReadWrite (Delegated) | Remove-MgBetaUserAuthenticationQrCodePinMethod |
| GET | `/me/authentication/qrcodepinmethod/pin` | beta | Delegated |  | UserAuthMethod-QR.Read (Delegated) | Get-MgBetaUserAuthenticationQrCodePinMethodPin |
| DELETE | `/me/authentication/qrcodepinmethod/pin` | beta | Delegated |  | UserAuthMethod-QR.ReadWrite (Delegated) | Remove-MgBetaUserAuthenticationQrCodePinMethodPin |
| PATCH | `/me/authentication/qrCodePinMethod/pin` | v1.0, beta | Application, Delegated | Application | UserAuthMethod-QR.ReadWrite (Delegated) | Update-MgBetaUserAuthenticationQrCodePinMethodPin |
| GET | `/me/authentication/qrCodePinMethod/standardQRCode` | v1.0, beta | Application, Delegated |  | UserAuthMethod-QR.Read.All (Application), UserAuthMethod-QR.Read (Delegated) | Get-MgBetaUserAuthenticationQrCodePinMethodStandardQrCode |
| PATCH | `/me/authentication/qrCodePinMethod/standardQRCode` | v1.0, beta | Application, Delegated | Application | UserAuthMethod-QR.ReadWrite (Delegated) | Update-MgBetaUserAuthenticationQrCodePinMethodStandardQrCode |
| DELETE | `/me/authentication/qrCodePinMethod/standardQRCode` | v1.0, beta | Application, Delegated | Application | UserAuthMethod-QR.ReadWrite (Delegated) | Remove-MgBetaUserAuthenticationQrCodePinMethodStandardQrCode |
| GET | `/me/authentication/qrCodePinMethod/temporaryQRCode` | v1.0, beta | Application, Delegated |  | UserAuthMethod-QR.Read.All (Application), UserAuthMethod-QR.Read (Delegated) | Get-MgBetaUserAuthenticationQrCodePinMethodTemporaryQrCode |
| PATCH | `/me/authentication/qrCodePinMethod/temporaryQRCode` | v1.0, beta | Application, Delegated | Application | UserAuthMethod-QR.ReadWrite (Delegated) | Update-MgBetaUserAuthenticationQrCodePinMethodTemporaryQrCode |
| DELETE | `/me/authentication/qrCodePinMethod/temporaryQRCode` | v1.0, beta | Application, Delegated | Application | UserAuthMethod-QR.ReadWrite (Delegated) | Remove-MgBetaUserAuthenticationQrCodePinMethodTemporaryQrCode |
| PUT | `/users/{id}/authentication/qrcodepinmethod` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/users/{id}/authentication/qrcodepinmethod` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/authentication/qrCodePinMethod` | v1.0 | Application, Delegated |  | UserAuthMethod-QR.Read.All (Application), UserAuthMethod-QR.Read (Delegated) |  |
| DELETE | `/users/{id}/authentication/qrCodePinMethod` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/authentication/qrcodepinmethod/pin` | beta | Application, Delegated |  | UserAuthMethod-QR.Read.All (Application), UserAuthMethod-QR.Read (Delegated) | Get-MgBetaUserAuthenticationQrCodePinMethodPin |
| PATCH | `/users/{id}/authentication/qrcodepinmethod/pin` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaUserAuthenticationQrCodePinMethodPin |
| DELETE | `/users/{id}/authentication/qrcodepinmethod/pin` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaUserAuthenticationQrCodePinMethodPin |
| GET | `/users/{id}/authentication/qrcodepinmethod/standardqrcode` | beta | Application, Delegated |  | UserAuthMethod-QR.Read.All (Application), UserAuthMethod-QR.Read (Delegated) | Get-MgBetaUserAuthenticationQrCodePinMethodStandardQrCode |
| PATCH | `/users/{id}/authentication/qrcodepinmethod/standardqrcode` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaUserAuthenticationQrCodePinMethodStandardQrCode |
| DELETE | `/users/{id}/authentication/qrcodepinmethod/standardqrcode` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaUserAuthenticationQrCodePinMethodStandardQrCode |
| GET | `/users/{id}/authentication/qrcodepinmethod/temporaryqrcode` | beta | Application, Delegated |  | UserAuthMethod-QR.Read.All (Application), UserAuthMethod-QR.Read (Delegated) | Get-MgBetaUserAuthenticationQrCodePinMethodTemporaryQrCode |
| PATCH | `/users/{id}/authentication/qrcodepinmethod/temporaryqrcode` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaUserAuthenticationQrCodePinMethodTemporaryQrCode |
| DELETE | `/users/{id}/authentication/qrcodepinmethod/temporaryqrcode` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaUserAuthenticationQrCodePinMethodTemporaryQrCode |

## Data it exposes

- [qrCode](https://learn.microsoft.com/graph/api/resources/qrcode?view=graph-rest-1.0)
- [qrCodePinAuthenticationMethod](https://learn.microsoft.com/graph/api/resources/qrcodepinauthenticationmethod?view=graph-rest-1.0)
- [qrPin](https://learn.microsoft.com/graph/api/resources/qrpin?view=graph-rest-1.0)
