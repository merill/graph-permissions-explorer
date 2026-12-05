# UserAuthenticationMethod.ReadWrite

> Allows the app to read and write the signed-in user's authentication methods, including phone numbers and Authenticator app settings.                       This does not allow the app to see secret information like the signed-in user's passwords, or                      to sign-in or otherwise use the signed-in user's authentication methods.  

Source: https://graphpermissions.merill.net/permission/UserAuthenticationMethod.ReadWrite.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: 
- Description: 
- ID: n/a
- Admin consent required: Yes
- Microsoft privilege level: unknown

### Delegated

- Display name: Read and write user authentication methods
- Description: Allows the app to read and write the signed-in user's authentication methods, including phone numbers and Authenticator app settings.                       This does not allow the app to see secret information like the signed-in user's passwords, or                      to sign-in or otherwise use the signed-in user's authentication methods.  
- ID: 48971fc1-70d7-4245-af77-0beb29b53ee2
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (80)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/identityGovernance/roleManagementAlerts/operations/{id}` | beta | Delegated |  | UserAuthenticationMethod.Read.All (Delegated) | Get-MgBetaIdentityGovernanceRoleManagementAlertOperation |
| GET | `/me/authentication/emailMethods` | v1.0, beta | Delegated | Delegated |  | Get-MgUserAuthenticationEmailMethod, Get-MgBetaUserAuthenticationEmailMethod |
| GET | `/me/authentication/emailMethods/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserAuthenticationEmailMethod, Get-MgBetaUserAuthenticationEmailMethod |
| DELETE | `/me/authentication/emailMethods/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgUserAuthenticationEmailMethod, Remove-MgBetaUserAuthenticationEmailMethod |
| GET | `/me/authentication/externalAuthenticationMethods` | v1.0, beta | Delegated |  | UserAuthMethod-External.Read (Delegated) | Get-MgUserAuthenticationExternalAuthenticationMethod, Get-MgBetaUserAuthenticationExternalAuthenticationMethod |
| GET | `/me/authentication/externalAuthenticationMethods/{id}` | v1.0, beta | Delegated |  | UserAuthMethod-External.Read (Delegated) | Get-MgUserAuthenticationExternalAuthenticationMethod, Get-MgBetaUserAuthenticationExternalAuthenticationMethod |
| GET | `/me/authentication/fido2Methods` | v1.0, beta | Delegated |  | UserAuthMethod-Passkey.Read (Delegated) | Get-MgUserAuthenticationFido2Method, Get-MgBetaUserAuthenticationFido2Method |
| POST | `/me/authentication/fido2Methods` | v1.0, beta | Delegated |  | UserAuthMethod-Passkey.ReadWrite (Delegated) |  |
| GET | `/me/authentication/fido2Methods/{id}` | v1.0, beta | Delegated |  | UserAuthMethod-Passkey.Read (Delegated) | Get-MgUserAuthenticationFido2Method, Get-MgBetaUserAuthenticationFido2Method |
| PATCH | `/me/authentication/fido2Methods/{id}` | v1.0, beta | Delegated |  | UserAuthMethod-Passkey.ReadWrite (Delegated) |  |
| DELETE | `/me/authentication/fido2Methods/{id}` | v1.0, beta | Delegated |  | UserAuthMethod-Passkey.ReadWrite (Delegated) | Remove-MgUserAuthenticationFido2Method, Remove-MgBetaUserAuthenticationFido2Method |
| GET | `/me/authentication/hardwareOathMethods` | beta | Delegated |  | UserAuthenticationMethod.Read (Delegated) | Get-MgBetaUserAuthenticationHardwareOathMethod |
| POST | `/me/authentication/hardwareOathMethods` | beta | Delegated | Delegated |  | New-MgBetaUserAuthenticationHardwareOathMethod |
| GET | `/me/authentication/hardwareOathMethods/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserAuthenticationHardwareOathMethod |
| DELETE | `/me/authentication/hardwareOathMethods/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaUserAuthenticationHardwareOathMethod |
| POST | `/me/authentication/hardwareOathMethods/{id}/activate` | beta | Delegated | Delegated |  | Initialize-MgBetaUserAuthenticationHardwareOathMethod |
| POST | `/me/authentication/hardwareOathMethods/{id}/deactivate` | beta | Delegated | Delegated |  | Invoke-MgBetaDeactivateUserAuthenticationHardwareOathMethod |
| PUT | `/me/authentication/hardwareOathMethods/{id}/device/assignTo/$ref` | beta | Delegated | Delegated |  |  |
| POST | `/me/authentication/hardwareOathMethods/assignAndActivate` | beta | Delegated | Delegated |  | Set-MgBetaUserAuthenticationHardwareOathMethodAndActivate |
| POST | `/me/authentication/hardwareOathMethods/assignAndActivateBySerialNumber` | beta | Delegated | Delegated |  | Set-MgBetaUserAuthenticationHardwareOathMethodAndActivateBySerialNumber |
| POST | `/me/authentication/hardwareOathMethods/deactivate` | beta | Delegated |  | UserAuthMethod-HardwareOATH.ReadWrite (Delegated) |  |
| GET | `/me/authentication/methods` | v1.0, beta | Delegated |  | UserAuthenticationMethod.Read (Delegated) | Get-MgUserAuthenticationMethod, Get-MgBetaUserAuthenticationMethod |
| GET | `/me/authentication/methods/{id}` | v1.0, beta | Delegated |  | UserAuthenticationMethod.Read (Delegated) | Get-MgUserAuthenticationMethod, Get-MgBetaUserAuthenticationMethod |
| GET | `/me/authentication/methods/{id}/isUpdateSupported` | v1.0, beta | Delegated |  | UserAuthenticationMethod.Read (Delegated) |  |
| GET | `/me/authentication/microsoftAuthenticatorMethods` | v1.0, beta | Delegated |  | UserAuthMethod-MicrosoftAuthApp.Read (Delegated) | Get-MgUserAuthenticationMicrosoftAuthenticatorMethod, Get-MgBetaUserAuthenticationMicrosoftAuthenticatorMethod |
| GET | `/me/authentication/microsoftAuthenticatorMethods/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserAuthenticationMicrosoftAuthenticatorMethod, Get-MgBetaUserAuthenticationMicrosoftAuthenticatorMethod |
| DELETE | `/me/authentication/microsoftAuthenticatorMethods/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgUserAuthenticationMicrosoftAuthenticatorMethod, Remove-MgBetaUserAuthenticationMicrosoftAuthenticatorMethod |
| GET | `/me/authentication/passwordlessMicrosoftAuthenticatorMethods` | beta | Delegated |  | UserAuthMethod-MicrosoftAuthApp.Read (Delegated) | Get-MgBetaUserAuthenticationPasswordlessMicrosoftAuthenticatorMethod |
| GET | `/me/authentication/passwordlessMicrosoftAuthenticatorMethods/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserAuthenticationPasswordlessMicrosoftAuthenticatorMethod |
| DELETE | `/me/authentication/passwordlessMicrosoftAuthenticatorMethods/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaUserAuthenticationPasswordlessMicrosoftAuthenticatorMethod |
| GET | `/me/authentication/passwordMethods` | v1.0, beta | Delegated |  | UserAuthMethod-Password.Read (Delegated) | Get-MgUserAuthenticationPasswordMethod, Get-MgBetaUserAuthenticationPasswordMethod |
| GET | `/me/authentication/passwordMethods/{id}` | v1.0, beta | Delegated |  | UserAuthMethod-Password.Read (Delegated) | Get-MgUserAuthenticationPasswordMethod, Get-MgBetaUserAuthenticationPasswordMethod |
| GET | `/me/authentication/passwordmethods/{id}/isUpdateSupported` | v1.0, beta | Delegated |  | UserAuthMethod-Password.Read (Delegated) |  |
| GET | `/me/authentication/phoneMethods` | v1.0, beta | Delegated | Delegated |  | Get-MgUserAuthenticationPhoneMethod, Get-MgBetaUserAuthenticationPhoneMethod |
| GET | `/me/authentication/phoneMethods/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserAuthenticationPhoneMethod, Get-MgBetaUserAuthenticationPhoneMethod |
| DELETE | `/me/authentication/phoneMethods/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgUserAuthenticationPhoneMethod, Remove-MgBetaUserAuthenticationPhoneMethod |
| POST | `/me/authentication/phoneMethods/{id}/disableSmsSignIn` | v1.0, beta | Delegated |  | UserAuthMethod-Phone.ReadWrite (Delegated) | Disable-MgUserAuthenticationPhoneMethodSmsSignIn |
| POST | `/me/authentication/phoneMethods/{id}/enableSmsSignIn` | v1.0, beta | Delegated |  | UserAuthMethod-Phone.ReadWrite (Delegated) | Enable-MgUserAuthenticationPhoneMethodSmsSignIn |
| GET | `/me/authentication/platformCredentialMethods` | v1.0, beta | Delegated |  | UserAuthMethod-PlatformCred.Read (Delegated) | Get-MgUserAuthenticationPlatformCredentialMethod, Get-MgBetaUserAuthenticationPlatformCredentialMethod |
| GET | `/me/authentication/platformCredentialMethods/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserAuthenticationPlatformCredentialMethod, Get-MgBetaUserAuthenticationPlatformCredentialMethod |
| DELETE | `/me/authentication/platformCredentialMethods/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgUserAuthenticationPlatformCredentialMethod, Remove-MgBetaUserAuthenticationPlatformCredentialMethod |
| PATCH | `/me/authentication/qrcodepinmethod` | beta | Delegated |  | UserAuthMethod-QR.ReadWrite (Delegated) |  |
| GET | `/me/authentication/qrCodePinMethod` | beta | Delegated |  | UserAuthMethod-QR.Read (Delegated) | Get-MgBetaUserAuthenticationQrCodePinMethod |
| PUT | `/me/authentication/qrCodePinMethod` | v1.0, beta | Delegated |  | UserAuthMethod-QR.ReadWrite (Delegated) |  |
| DELETE | `/me/authentication/qrCodePinMethod` | beta | Delegated |  | UserAuthMethod-QR.ReadWrite (Delegated) | Remove-MgBetaUserAuthenticationQrCodePinMethod |
| GET | `/me/authentication/qrcodepinmethod/pin` | beta | Delegated |  | UserAuthMethod-QR.Read (Delegated) | Get-MgBetaUserAuthenticationQrCodePinMethodPin |
| DELETE | `/me/authentication/qrcodepinmethod/pin` | beta | Delegated |  | UserAuthMethod-QR.ReadWrite (Delegated) | Remove-MgBetaUserAuthenticationQrCodePinMethodPin |
| PATCH | `/me/authentication/qrCodePinMethod/pin` | v1.0, beta | Delegated |  | UserAuthMethod-QR.ReadWrite (Delegated) | Update-MgBetaUserAuthenticationQrCodePinMethodPin |
| GET | `/me/authentication/qrCodePinMethod/standardQRCode` | v1.0, beta | Delegated |  | UserAuthMethod-QR.Read (Delegated) | Get-MgBetaUserAuthenticationQrCodePinMethodStandardQrCode |
| PATCH | `/me/authentication/qrCodePinMethod/standardQRCode` | v1.0, beta | Delegated |  | UserAuthMethod-QR.ReadWrite (Delegated) | Update-MgBetaUserAuthenticationQrCodePinMethodStandardQrCode |
| DELETE | `/me/authentication/qrCodePinMethod/standardQRCode` | v1.0, beta | Delegated |  | UserAuthMethod-QR.ReadWrite (Delegated) | Remove-MgBetaUserAuthenticationQrCodePinMethodStandardQrCode |
| GET | `/me/authentication/qrCodePinMethod/temporaryQRCode` | v1.0, beta | Delegated |  | UserAuthMethod-QR.Read (Delegated) | Get-MgBetaUserAuthenticationQrCodePinMethodTemporaryQrCode |
| PATCH | `/me/authentication/qrCodePinMethod/temporaryQRCode` | v1.0, beta | Delegated |  | UserAuthMethod-QR.ReadWrite (Delegated) | Update-MgBetaUserAuthenticationQrCodePinMethodTemporaryQrCode |
| DELETE | `/me/authentication/qrCodePinMethod/temporaryQRCode` | v1.0, beta | Delegated |  | UserAuthMethod-QR.ReadWrite (Delegated) | Remove-MgBetaUserAuthenticationQrCodePinMethodTemporaryQrCode |
| GET | `/me/authentication/softwareOathMethods` | v1.0, beta | Delegated |  | UserAuthMethod-SoftwareOATH.Read (Delegated) | Get-MgUserAuthenticationSoftwareOathMethod, Get-MgBetaUserAuthenticationSoftwareOathMethod |
| GET | `/me/authentication/softwareOathMethods/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserAuthenticationSoftwareOathMethod, Get-MgBetaUserAuthenticationSoftwareOathMethod |
| DELETE | `/me/authentication/softwareOathMethods/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgUserAuthenticationSoftwareOathMethod, Remove-MgBetaUserAuthenticationSoftwareOathMethod |
| GET | `/me/authentication/temporaryAccessPassMethods` | v1.0, beta | Delegated |  | UserAuthMethod-TAP.Read (Delegated) | Get-MgUserAuthenticationTemporaryAccessPassMethod, Get-MgBetaUserAuthenticationTemporaryAccessPassMethod |
| GET | `/me/authentication/temporaryAccessPassMethods/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserAuthenticationTemporaryAccessPassMethod, Get-MgBetaUserAuthenticationTemporaryAccessPassMethod |
| DELETE | `/me/authentication/temporaryAccessPassMethods/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgUserAuthenticationTemporaryAccessPassMethod, Remove-MgBetaUserAuthenticationTemporaryAccessPassMethod |
| GET | `/me/authentication/windowsHelloForBusinessMethods` | v1.0, beta | Delegated |  | UserAuthMethod-WindowsHello.Read (Delegated) | Get-MgUserAuthenticationWindowsHelloForBusinessMethod, Get-MgBetaUserAuthenticationWindowsHelloForBusinessMethod |
| GET | `/me/authentication/windowsHelloForBusinessMethods/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserAuthenticationWindowsHelloForBusinessMethod, Get-MgBetaUserAuthenticationWindowsHelloForBusinessMethod |
| DELETE | `/me/authentication/windowsHelloForBusinessMethods/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgUserAuthenticationWindowsHelloForBusinessMethod, Remove-MgBetaUserAuthenticationWindowsHelloForBusinessMethod |
| POST | `/users/{id}/authentication/emailMethods` | v1.0, beta | Delegated | Delegated |  | New-MgUserAuthenticationEmailMethod, New-MgBetaUserAuthenticationEmailMethod |
| PATCH | `/users/{id}/authentication/emailMethods/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgUserAuthenticationEmailMethod, Update-MgBetaUserAuthenticationEmailMethod |
| POST | `/users/{id}/authentication/externalAuthenticationMethods` | v1.0, beta | Delegated |  | UserAuthMethod-External.ReadWrite (Delegated) | New-MgUserAuthenticationExternalAuthenticationMethod, New-MgBetaUserAuthenticationExternalAuthenticationMethod |
| DELETE | `/users/{id}/authentication/externalauthenticationmethods/{id}` | v1.0, beta | Delegated |  | UserAuthMethod-External.ReadWrite (Delegated) | Remove-MgUserAuthenticationExternalAuthenticationMethod, Remove-MgBetaUserAuthenticationExternalAuthenticationMethod |
| DELETE | `/users/{id}/authentication/externalAuthenticationMethods/{id}/$ref` | v1.0, beta | Delegated |  | UserAuthMethod-External.ReadWrite (Delegated) |  |
| GET | `/users/{id}/authentication/federatedIdentityCredentialMethods` | v1.0, beta | Delegated |  | UserAuthenticationMethod.Read (Delegated) |  |
| GET | `/users/{id}/authentication/federatedIdentityCredentialMethods/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/users/{id}/authentication/federatedIdentityCredentialMethods/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/authentication/methods/{id}` | beta | Delegated |  | UserAuthenticationMethod.Read (Delegated) | Get-MgBetaUserAuthenticationMethod |
| GET | `/users/{id}/authentication/operations/{id}` | v1.0 | Delegated |  | UserAuthenticationMethod.Read.All (Delegated) | Get-MgUserAuthenticationOperation |
| POST | `/users/{id}/authentication/phoneMethods` | v1.0, beta | Delegated | Delegated |  | New-MgUserAuthenticationPhoneMethod, New-MgBetaUserAuthenticationPhoneMethod |
| PATCH | `/users/{id}/authentication/phoneMethods/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgUserAuthenticationPhoneMethod, Update-MgBetaUserAuthenticationPhoneMethod |
| GET | `/users/{id}/authentication/qrCodePinMethod` | v1.0 | Delegated |  | UserAuthMethod-QR.Read (Delegated) |  |
| DELETE | `/users/{id}/authentication/qrCodePinMethod` | v1.0 | Delegated |  | UserAuthMethod-QR.ReadWrite (Delegated) |  |
| GET | `/users/{id}/authentication/signInPreferences` | beta | Application, Delegated |  | Policy.Read.All (Application), UserAuthenticationMethod.Read (Delegated) | Get-MgBetaUserAuthenticationSignInPreference |
| PATCH | `/users/{id}/authentication/signInPreferences` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaUserAuthenticationSignInPreference |
| POST | `/users/{id}/authentication/temporaryAccessPassMethods` | v1.0, beta | Delegated |  | UserAuthMethod-TAP.Read (Delegated) | New-MgUserAuthenticationTemporaryAccessPassMethod, New-MgBetaUserAuthenticationTemporaryAccessPassMethod |

## Data it exposes

- [authenticationMethod](https://learn.microsoft.com/graph/api/resources/authenticationmethod?view=graph-rest-1.0)
- [authenticationmethods-overview](https://learn.microsoft.com/graph/api/resources/authenticationmethods-overview?view=graph-rest-1.0)
- [authenticationmethods-usage-insights-overview](https://learn.microsoft.com/graph/api/resources/authenticationmethods-usage-insights-overview?view=graph-rest-1.0)
- [emailAuthenticationMethod](https://learn.microsoft.com/graph/api/resources/emailauthenticationmethod?view=graph-rest-1.0)
- [externalAuthenticationMethod](https://learn.microsoft.com/graph/api/resources/externalauthenticationmethod?view=graph-rest-1.0)
- [fido2AuthenticationMethod](https://learn.microsoft.com/graph/api/resources/fido2authenticationmethod?view=graph-rest-1.0)
- [hardwareOathAuthenticationMethod](https://learn.microsoft.com/graph/api/resources/hardwareoathauthenticationmethod?view=graph-rest-1.0)
- [hardwareOathTokenAuthenticationMethodDevice](https://learn.microsoft.com/graph/api/resources/hardwareoathtokenauthenticationmethoddevice?view=graph-rest-1.0)
- [longRunningOperation](https://learn.microsoft.com/graph/api/resources/longrunningoperation?view=graph-rest-1.0)
- [microsoftAuthenticatorAuthenticationMethod](https://learn.microsoft.com/graph/api/resources/microsoftauthenticatorauthenticationmethod?view=graph-rest-1.0)
- [passwordAuthenticationMethod](https://learn.microsoft.com/graph/api/resources/passwordauthenticationmethod?view=graph-rest-1.0)
- [passwordlessmicrosoftauthenticatorauthenticationmethod](https://learn.microsoft.com/graph/api/resources/passwordlessmicrosoftauthenticatorauthenticationmethod?view=graph-rest-1.0)
- [phoneAuthenticationMethod](https://learn.microsoft.com/graph/api/resources/phoneauthenticationmethod?view=graph-rest-1.0)
- [platformCredentialAuthenticationMethod](https://learn.microsoft.com/graph/api/resources/platformcredentialauthenticationmethod?view=graph-rest-1.0)
- [qrCode](https://learn.microsoft.com/graph/api/resources/qrcode?view=graph-rest-1.0)
- [qrCodePinAuthenticationMethod](https://learn.microsoft.com/graph/api/resources/qrcodepinauthenticationmethod?view=graph-rest-1.0)
- [qrPin](https://learn.microsoft.com/graph/api/resources/qrpin?view=graph-rest-1.0)
- [softwareOathAuthenticationMethod](https://learn.microsoft.com/graph/api/resources/softwareoathauthenticationmethod?view=graph-rest-1.0)
- [strongAuthenticationRequirements](https://learn.microsoft.com/graph/api/resources/strongauthenticationrequirements?view=graph-rest-1.0)
- [temporaryAccessPassAuthenticationMethod](https://learn.microsoft.com/graph/api/resources/temporaryaccesspassauthenticationmethod?view=graph-rest-1.0)
- [temporaryAccessPassAuthenticationMethodConfiguration](https://learn.microsoft.com/graph/api/resources/temporaryaccesspassauthenticationmethodconfiguration?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
- [windowsHelloForBusinessAuthenticationMethod](https://learn.microsoft.com/graph/api/resources/windowshelloforbusinessauthenticationmethod?view=graph-rest-1.0)
