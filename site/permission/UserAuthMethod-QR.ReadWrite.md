# UserAuthMethod-QR.ReadWrite

> Allows the app to read and write the signed-in user's QR authentication methods. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.

Source: https://graphpermissions.merill.net/permission/UserAuthMethod-QR.ReadWrite.html
Last changed: 2026-12-05 (11 APIs added)
Data checked: 2026-12-07

## Permission types


### Delegated

- Display name: Read and write the signed-in user's QR authentication methods
- Description: Allows the app to read and write the signed-in user's QR authentication methods. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.
- ID: 651210da-18ce-4e42-b7db-302ff88e9326
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (26)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| PATCH | `/me/authentication/qrcodepinmethod` | beta | Delegated | Delegated |  |  |
| GET | `/me/authentication/qrCodePinMethod` | beta | Delegated |  | UserAuthMethod-QR.Read (Delegated) | Get-MgBetaUserAuthenticationQrCodePinMethod |
| PUT | `/me/authentication/qrCodePinMethod` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/me/authentication/qrCodePinMethod` | beta | Delegated | Delegated |  | Remove-MgBetaUserAuthenticationQrCodePinMethod |
| GET | `/me/authentication/qrcodepinmethod/pin` | beta | Delegated |  | UserAuthMethod-QR.Read (Delegated) | Get-MgBetaUserAuthenticationQrCodePinMethodPin |
| DELETE | `/me/authentication/qrcodepinmethod/pin` | beta | Delegated | Delegated |  | Remove-MgBetaUserAuthenticationQrCodePinMethodPin |
| PATCH | `/me/authentication/qrCodePinMethod/pin` | v1.0, beta | Delegated | Delegated |  | Update-MgBetaUserAuthenticationQrCodePinMethodPin |
| GET | `/me/authentication/qrCodePinMethod/standardQRCode` | v1.0, beta | Delegated |  | UserAuthMethod-QR.Read (Delegated) | Get-MgBetaUserAuthenticationQrCodePinMethodStandardQrCode |
| PATCH | `/me/authentication/qrCodePinMethod/standardQRCode` | v1.0, beta | Delegated | Delegated |  | Update-MgBetaUserAuthenticationQrCodePinMethodStandardQrCode |
| DELETE | `/me/authentication/qrCodePinMethod/standardQRCode` | v1.0, beta | Delegated | Delegated |  | Remove-MgBetaUserAuthenticationQrCodePinMethodStandardQrCode |
| GET | `/me/authentication/qrCodePinMethod/temporaryQRCode` | v1.0, beta | Delegated |  | UserAuthMethod-QR.Read (Delegated) | Get-MgBetaUserAuthenticationQrCodePinMethodTemporaryQrCode |
| PATCH | `/me/authentication/qrCodePinMethod/temporaryQRCode` | v1.0, beta | Delegated | Delegated |  | Update-MgBetaUserAuthenticationQrCodePinMethodTemporaryQrCode |
| DELETE | `/me/authentication/qrCodePinMethod/temporaryQRCode` | v1.0, beta | Delegated | Delegated |  | Remove-MgBetaUserAuthenticationQrCodePinMethodTemporaryQrCode |
| PUT | `/users/{id}/authentication/qrcodepinmethod` | beta | Delegated | Delegated |  |  |
| PATCH | `/users/{id}/authentication/qrcodepinmethod` | beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/authentication/qrCodePinMethod` | v1.0 | Delegated |  | UserAuthMethod-QR.Read (Delegated) |  |
| DELETE | `/users/{id}/authentication/qrCodePinMethod` | v1.0 | Delegated | Delegated |  |  |
| GET | `/users/{id}/authentication/qrcodepinmethod/pin` | beta | Delegated |  | UserAuthMethod-QR.Read (Delegated) | Get-MgBetaUserAuthenticationQrCodePinMethodPin |
| PATCH | `/users/{id}/authentication/qrcodepinmethod/pin` | beta | Delegated | Delegated |  | Update-MgBetaUserAuthenticationQrCodePinMethodPin |
| DELETE | `/users/{id}/authentication/qrcodepinmethod/pin` | beta | Delegated | Delegated |  | Remove-MgBetaUserAuthenticationQrCodePinMethodPin |
| GET | `/users/{id}/authentication/qrcodepinmethod/standardqrcode` | beta | Delegated |  | UserAuthMethod-QR.Read (Delegated) | Get-MgBetaUserAuthenticationQrCodePinMethodStandardQrCode |
| PATCH | `/users/{id}/authentication/qrcodepinmethod/standardqrcode` | beta | Delegated | Delegated |  | Update-MgBetaUserAuthenticationQrCodePinMethodStandardQrCode |
| DELETE | `/users/{id}/authentication/qrcodepinmethod/standardqrcode` | beta | Delegated | Delegated |  | Remove-MgBetaUserAuthenticationQrCodePinMethodStandardQrCode |
| GET | `/users/{id}/authentication/qrcodepinmethod/temporaryqrcode` | beta | Delegated |  | UserAuthMethod-QR.Read (Delegated) | Get-MgBetaUserAuthenticationQrCodePinMethodTemporaryQrCode |
| PATCH | `/users/{id}/authentication/qrcodepinmethod/temporaryqrcode` | beta | Delegated | Delegated |  | Update-MgBetaUserAuthenticationQrCodePinMethodTemporaryQrCode |
| DELETE | `/users/{id}/authentication/qrcodepinmethod/temporaryqrcode` | beta | Delegated | Delegated |  | Remove-MgBetaUserAuthenticationQrCodePinMethodTemporaryQrCode |

## Data it exposes

- [qrCode](https://learn.microsoft.com/graph/api/resources/qrcode?view=graph-rest-1.0)
- [qrCodePinAuthenticationMethod](https://learn.microsoft.com/graph/api/resources/qrcodepinauthenticationmethod?view=graph-rest-1.0)
- [qrPin](https://learn.microsoft.com/graph/api/resources/qrpin?view=graph-rest-1.0)
