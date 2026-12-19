# UserAuthenticationMethod.Read

> Allows the app to read the signed-in user's authentication methods, including phone numbers and Authenticator app settings. This does not allow the app to see secret information like the signed-in user's passwords, or to sign-in  or otherwise use the signed-in user's authentication methods.

Source: https://graphpermissions.merill.net/permission/UserAuthenticationMethod.Read.html
Last changed: 2026-12-16 (4 APIs added)
Data checked: 2026-12-19

## Permission types

### Application

- Display name: 
- Description: 
- ID: n/a
- Admin consent required: Yes
- Microsoft privilege level: unknown

### Delegated

- Display name: Read user authentication methods.
- Description: Allows the app to read the signed-in user's authentication methods, including phone numbers and Authenticator app settings. This does not allow the app to see secret information like the signed-in user's passwords, or to sign-in  or otherwise use the signed-in user's authentication methods.
- ID: 1f6b61c5-2f65-4135-9c9f-31c0f8d32b52
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

## APIs (74)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/identityGovernance/roleManagementAlerts/operations/{id}` | beta | Delegated |  |  | Get-MgBetaIdentityGovernanceRoleManagementAlertOperation |
| GET | `/me/authentication/applicationPushMethods` | v1.0, beta | Delegated |  |  |  |
| GET | `/me/authentication/applicationPushMethods/{id}` | v1.0, beta | Delegated |  |  |  |
| GET | `/me/authentication/emailMethods` | v1.0, beta | Delegated |  | UserAuthMethod-Email.Read (Delegated) | Get-MgUserAuthenticationEmailMethod, Get-MgBetaUserAuthenticationEmailMethod |
| GET | `/me/authentication/emailMethods/{id}` | v1.0, beta | Delegated |  | UserAuthMethod-Email.Read (Delegated) | Get-MgUserAuthenticationEmailMethod, Get-MgBetaUserAuthenticationEmailMethod |
| GET | `/me/authentication/externalAuthenticationMethods` | v1.0, beta | Delegated | Delegated |  | Get-MgUserAuthenticationExternalAuthenticationMethod, Get-MgBetaUserAuthenticationExternalAuthenticationMethod |
| GET | `/me/authentication/externalAuthenticationMethods/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserAuthenticationExternalAuthenticationMethod, Get-MgBetaUserAuthenticationExternalAuthenticationMethod |
| GET | `/me/authentication/fido2Methods` | v1.0, beta | Delegated |  | UserAuthMethod-Passkey.Read (Delegated) | Get-MgUserAuthenticationFido2Method, Get-MgBetaUserAuthenticationFido2Method |
| GET | `/me/authentication/fido2Methods/{id}` | v1.0, beta | Delegated |  | UserAuthMethod-Passkey.Read (Delegated) | Get-MgUserAuthenticationFido2Method, Get-MgBetaUserAuthenticationFido2Method |
| GET | `/me/authentication/hardwareOathMethods` | beta | Delegated | Delegated |  | Get-MgBetaUserAuthenticationHardwareOathMethod |
| GET | `/me/authentication/hardwareOathMethods/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserAuthenticationHardwareOathMethod |
| GET | `/me/authentication/methods` | v1.0, beta | Delegated | Delegated |  | Get-MgUserAuthenticationMethod, Get-MgBetaUserAuthenticationMethod |
| GET | `/me/authentication/methods/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserAuthenticationMethod, Get-MgBetaUserAuthenticationMethod |
| GET | `/me/authentication/methods/{id}/isUpdateSupported` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/authentication/microsoftAuthenticatorMethods` | v1.0, beta | Delegated |  | UserAuthMethod-MicrosoftAuthApp.Read (Delegated) | Get-MgUserAuthenticationMicrosoftAuthenticatorMethod, Get-MgBetaUserAuthenticationMicrosoftAuthenticatorMethod |
| GET | `/me/authentication/microsoftAuthenticatorMethods/{id}` | v1.0, beta | Delegated |  | UserAuthMethod-MicrosoftAuthApp.Read (Delegated) | Get-MgUserAuthenticationMicrosoftAuthenticatorMethod, Get-MgBetaUserAuthenticationMicrosoftAuthenticatorMethod |
| GET | `/me/authentication/passwordlessMicrosoftAuthenticatorMethods` | beta | Delegated |  | UserAuthMethod-MicrosoftAuthApp.Read (Delegated) | Get-MgBetaUserAuthenticationPasswordlessMicrosoftAuthenticatorMethod |
| GET | `/me/authentication/passwordlessMicrosoftAuthenticatorMethods/{id}` | beta | Delegated |  | UserAuthMethod-MicrosoftAuthApp.Read (Delegated) | Get-MgBetaUserAuthenticationPasswordlessMicrosoftAuthenticatorMethod |
| GET | `/me/authentication/passwordMethods` | v1.0, beta | Delegated |  | UserAuthMethod-Password.Read (Delegated) | Get-MgUserAuthenticationPasswordMethod, Get-MgBetaUserAuthenticationPasswordMethod |
| GET | `/me/authentication/passwordMethods/{id}` | v1.0, beta | Delegated |  | UserAuthMethod-Password.Read (Delegated) | Get-MgUserAuthenticationPasswordMethod, Get-MgBetaUserAuthenticationPasswordMethod |
| GET | `/me/authentication/passwordmethods/{id}/isUpdateSupported` | v1.0, beta | Delegated |  | UserAuthMethod-Password.Read (Delegated) |  |
| GET | `/me/authentication/phoneMethods` | v1.0, beta | Delegated |  | UserAuthMethod-Phone.Read (Delegated) | Get-MgUserAuthenticationPhoneMethod, Get-MgBetaUserAuthenticationPhoneMethod |
| GET | `/me/authentication/phoneMethods/{id}` | v1.0, beta | Delegated |  | UserAuthMethod-Phone.Read (Delegated) | Get-MgUserAuthenticationPhoneMethod, Get-MgBetaUserAuthenticationPhoneMethod |
| GET | `/me/authentication/platformCredentialMethods` | v1.0, beta | Delegated |  | UserAuthMethod-PlatformCred.Read (Delegated) | Get-MgUserAuthenticationPlatformCredentialMethod, Get-MgBetaUserAuthenticationPlatformCredentialMethod |
| GET | `/me/authentication/platformCredentialMethods/{id}` | v1.0, beta | Delegated |  | UserAuthMethod-PlatformCred.Read (Delegated) | Get-MgUserAuthenticationPlatformCredentialMethod, Get-MgBetaUserAuthenticationPlatformCredentialMethod |
| GET | `/me/authentication/qrCodePinMethod` | beta | Delegated |  | UserAuthMethod-QR.Read (Delegated) | Get-MgBetaUserAuthenticationQrCodePinMethod |
| GET | `/me/authentication/qrcodepinmethod/pin` | beta | Delegated |  | UserAuthMethod-QR.Read (Delegated) | Get-MgBetaUserAuthenticationQrCodePinMethodPin |
| GET | `/me/authentication/qrCodePinMethod/standardQRCode` | v1.0, beta | Delegated |  | UserAuthMethod-QR.Read (Delegated) | Get-MgBetaUserAuthenticationQrCodePinMethodStandardQrCode |
| GET | `/me/authentication/qrCodePinMethod/temporaryQRCode` | v1.0, beta | Delegated |  | UserAuthMethod-QR.Read (Delegated) | Get-MgBetaUserAuthenticationQrCodePinMethodTemporaryQrCode |
| GET | `/me/authentication/softwareOathMethods` | v1.0, beta | Delegated |  | UserAuthMethod-SoftwareOATH.Read (Delegated) | Get-MgUserAuthenticationSoftwareOathMethod, Get-MgBetaUserAuthenticationSoftwareOathMethod |
| GET | `/me/authentication/softwareOathMethods/{id}` | v1.0, beta | Delegated |  | UserAuthMethod-SoftwareOATH.Read (Delegated) | Get-MgUserAuthenticationSoftwareOathMethod, Get-MgBetaUserAuthenticationSoftwareOathMethod |
| GET | `/me/authentication/temporaryAccessPassMethods` | v1.0, beta | Delegated |  | UserAuthMethod-TAP.Read (Delegated) | Get-MgUserAuthenticationTemporaryAccessPassMethod, Get-MgBetaUserAuthenticationTemporaryAccessPassMethod |
| GET | `/me/authentication/temporaryAccessPassMethods/{id}` | v1.0, beta | Delegated |  | UserAuthMethod-TAP.Read (Delegated) | Get-MgUserAuthenticationTemporaryAccessPassMethod, Get-MgBetaUserAuthenticationTemporaryAccessPassMethod |
| GET | `/me/authentication/windowsHelloForBusinessMethods` | v1.0, beta | Delegated |  | UserAuthMethod-WindowsHello.Read (Delegated) | Get-MgUserAuthenticationWindowsHelloForBusinessMethod, Get-MgBetaUserAuthenticationWindowsHelloForBusinessMethod |
| GET | `/me/authentication/windowsHelloForBusinessMethods/{id}` | v1.0, beta | Delegated |  | UserAuthMethod-WindowsHello.Read (Delegated) | Get-MgUserAuthenticationWindowsHelloForBusinessMethod, Get-MgBetaUserAuthenticationWindowsHelloForBusinessMethod |
| GET | `/users/{id}/authentication/applicationPushMethods` | v1.0, beta | Delegated |  |  |  |
| GET | `/users/{id}/authentication/applicationPushMethods/{id}` | v1.0, beta | Delegated |  |  |  |
| GET | `/users/{id}/authentication/emailmethods` | v1.0, beta | Delegated |  | UserAuthMethod-Email.Read (Delegated) | Get-MgUserAuthenticationEmailMethod, Get-MgBetaUserAuthenticationEmailMethod |
| GET | `/users/{id}/authentication/emailmethods/{id}` | v1.0, beta | Delegated |  | UserAuthMethod-Email.Read (Delegated) | Get-MgUserAuthenticationEmailMethod, Get-MgBetaUserAuthenticationEmailMethod |
| GET | `/users/{id}/authentication/externalauthenticationmethods` | v1.0, beta | Delegated |  | UserAuthMethod-External.Read (Delegated) | Get-MgUserAuthenticationExternalAuthenticationMethod, Get-MgBetaUserAuthenticationExternalAuthenticationMethod |
| GET | `/users/{id}/authentication/externalauthenticationmethods/{id}` | v1.0, beta | Delegated |  | UserAuthMethod-External.Read (Delegated) | Get-MgUserAuthenticationExternalAuthenticationMethod, Get-MgBetaUserAuthenticationExternalAuthenticationMethod |
| GET | `/users/{id}/authentication/federatedIdentityCredentialMethods` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/authentication/federatedIdentityCredentialMethods/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/authentication/fido2Methods` | v1.0, beta | Delegated |  | UserAuthMethod-Passkey.Read (Delegated) | Get-MgUserAuthenticationFido2Method, Get-MgBetaUserAuthenticationFido2Method |
| GET | `/users/{id}/authentication/fido2Methods/{id}` | v1.0, beta | Delegated |  | UserAuthMethod-Passkey.Read (Delegated) | Get-MgUserAuthenticationFido2Method, Get-MgBetaUserAuthenticationFido2Method |
| GET | `/users/{id}/authentication/hardwareOathMethods` | beta | Delegated |  | UserAuthMethod-HardwareOATH.Read (Delegated) | Get-MgBetaUserAuthenticationHardwareOathMethod |
| GET | `/users/{id}/authentication/hardwareOathMethods/{id}` | beta | Delegated |  | UserAuthMethod-HardwareOATH.Read (Delegated) | Get-MgBetaUserAuthenticationHardwareOathMethod |
| GET | `/users/{id}/authentication/methods` | v1.0, beta | Delegated |  |  | Get-MgUserAuthenticationMethod, Get-MgBetaUserAuthenticationMethod |
| GET | `/users/{id}/authentication/methods/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserAuthenticationMethod |
| GET | `/users/{id}/authentication/methods/{id}/isUpdateSupported` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/authentication/microsoftauthenticatormethods` | v1.0, beta | Delegated |  | UserAuthMethod-MicrosoftAuthApp.Read (Delegated) | Get-MgUserAuthenticationMicrosoftAuthenticatorMethod, Get-MgBetaUserAuthenticationMicrosoftAuthenticatorMethod |
| GET | `/users/{id}/authentication/microsoftauthenticatormethods/{id}` | v1.0, beta | Delegated |  | UserAuthMethod-MicrosoftAuthApp.Read (Delegated) | Get-MgUserAuthenticationMicrosoftAuthenticatorMethod, Get-MgBetaUserAuthenticationMicrosoftAuthenticatorMethod |
| GET | `/users/{id}/authentication/operations/{id}` | v1.0 | Delegated |  |  | Get-MgUserAuthenticationOperation |
| GET | `/users/{id}/authentication/passwordlessmicrosoftauthenticatormethods` | beta | Delegated |  | UserAuthMethod-MicrosoftAuthApp.Read (Delegated) | Get-MgBetaUserAuthenticationPasswordlessMicrosoftAuthenticatorMethod |
| GET | `/users/{id}/authentication/passwordlessmicrosoftauthenticatormethods/{id}` | beta | Delegated |  | UserAuthMethod-MicrosoftAuthApp.Read (Delegated) | Get-MgBetaUserAuthenticationPasswordlessMicrosoftAuthenticatorMethod |
| GET | `/users/{id}/authentication/passwordmethods` | v1.0, beta | Delegated |  | UserAuthMethod-Password.Read (Delegated) | Get-MgUserAuthenticationPasswordMethod, Get-MgBetaUserAuthenticationPasswordMethod |
| GET | `/users/{id}/authentication/passwordmethods/{id}` | v1.0, beta | Delegated |  | UserAuthMethod-Password.Read (Delegated) | Get-MgUserAuthenticationPasswordMethod, Get-MgBetaUserAuthenticationPasswordMethod |
| GET | `/users/{id}/authentication/passwordmethods/{id}/isUpdateSupported` | v1.0, beta | Delegated |  | UserAuthMethod-Password.Read (Delegated) |  |
| GET | `/users/{id}/authentication/phonemethods` | v1.0, beta | Delegated |  | UserAuthMethod-Phone.Read (Delegated) | Get-MgUserAuthenticationPhoneMethod, Get-MgBetaUserAuthenticationPhoneMethod |
| GET | `/users/{id}/authentication/phonemethods/{id}` | v1.0, beta | Delegated |  | UserAuthMethod-Phone.Read (Delegated) | Get-MgUserAuthenticationPhoneMethod, Get-MgBetaUserAuthenticationPhoneMethod |
| GET | `/users/{id}/authentication/platformCredentialMethods` | v1.0, beta | Delegated |  | UserAuthMethod-PlatformCred.Read (Delegated) | Get-MgUserAuthenticationPlatformCredentialMethod, Get-MgBetaUserAuthenticationPlatformCredentialMethod |
| GET | `/users/{id}/authentication/platformCredentialMethods/{id}` | v1.0, beta | Delegated |  | UserAuthMethod-PlatformCred.Read (Delegated) | Get-MgUserAuthenticationPlatformCredentialMethod, Get-MgBetaUserAuthenticationPlatformCredentialMethod |
| GET | `/users/{id}/authentication/qrCodePinMethod` | v1.0 | Delegated |  | UserAuthMethod-QR.Read (Delegated) |  |
| GET | `/users/{id}/authentication/qrcodepinmethod/pin` | beta | Delegated |  | UserAuthMethod-QR.Read (Delegated) | Get-MgBetaUserAuthenticationQrCodePinMethodPin |
| GET | `/users/{id}/authentication/qrcodepinmethod/standardqrcode` | beta | Delegated |  | UserAuthMethod-QR.Read (Delegated) | Get-MgBetaUserAuthenticationQrCodePinMethodStandardQrCode |
| GET | `/users/{id}/authentication/qrcodepinmethod/temporaryqrcode` | beta | Delegated |  | UserAuthMethod-QR.Read (Delegated) | Get-MgBetaUserAuthenticationQrCodePinMethodTemporaryQrCode |
| GET | `/users/{id}/authentication/signInPreferences` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaUserAuthenticationSignInPreference |
| GET | `/users/{id}/authentication/softwareoathmethods` | v1.0, beta | Delegated |  | UserAuthMethod-SoftwareOATH.Read (Delegated) | Get-MgUserAuthenticationSoftwareOathMethod, Get-MgBetaUserAuthenticationSoftwareOathMethod |
| GET | `/users/{id}/authentication/softwareoathmethods/{id}` | v1.0, beta | Delegated |  | UserAuthMethod-SoftwareOATH.Read (Delegated) | Get-MgUserAuthenticationSoftwareOathMethod, Get-MgBetaUserAuthenticationSoftwareOathMethod |
| GET | `/users/{id}/authentication/temporaryaccesspassmethods` | v1.0, beta | Delegated |  | UserAuthMethod-TAP.Read (Delegated) | Get-MgUserAuthenticationTemporaryAccessPassMethod, Get-MgBetaUserAuthenticationTemporaryAccessPassMethod |
| POST | `/users/{id}/authentication/temporaryAccessPassMethods` | v1.0, beta | Delegated |  | UserAuthMethod-TAP.Read (Delegated) | New-MgUserAuthenticationTemporaryAccessPassMethod, New-MgBetaUserAuthenticationTemporaryAccessPassMethod |
| GET | `/users/{id}/authentication/temporaryaccesspassmethods/{id}` | v1.0, beta | Delegated |  | UserAuthMethod-TAP.Read (Delegated) | Get-MgUserAuthenticationTemporaryAccessPassMethod, Get-MgBetaUserAuthenticationTemporaryAccessPassMethod |
| GET | `/users/{id}/authentication/windowshelloforbusinessmethods` | v1.0, beta | Delegated |  | UserAuthMethod-WindowsHello.Read (Delegated) | Get-MgUserAuthenticationWindowsHelloForBusinessMethod, Get-MgBetaUserAuthenticationWindowsHelloForBusinessMethod |
| GET | `/users/{id}/authentication/windowshelloforbusinessmethods/{id}` | v1.0, beta | Delegated |  | UserAuthMethod-WindowsHello.Read (Delegated) | Get-MgUserAuthenticationWindowsHelloForBusinessMethod, Get-MgBetaUserAuthenticationWindowsHelloForBusinessMethod |

## Data it exposes

- [authenticationMethod](https://learn.microsoft.com/graph/api/resources/authenticationmethod?view=graph-rest-1.0)
- [authenticationmethods-overview](https://learn.microsoft.com/graph/api/resources/authenticationmethods-overview?view=graph-rest-1.0)
- [authenticationmethods-usage-insights-overview](https://learn.microsoft.com/graph/api/resources/authenticationmethods-usage-insights-overview?view=graph-rest-1.0)
- [emailAuthenticationMethod](https://learn.microsoft.com/graph/api/resources/emailauthenticationmethod?view=graph-rest-1.0)
- [externalAuthenticationMethod](https://learn.microsoft.com/graph/api/resources/externalauthenticationmethod?view=graph-rest-1.0)
- [fido2AuthenticationMethod](https://learn.microsoft.com/graph/api/resources/fido2authenticationmethod?view=graph-rest-1.0)
- [hardwareOathAuthenticationMethod](https://learn.microsoft.com/graph/api/resources/hardwareoathauthenticationmethod?view=graph-rest-1.0)
- [longRunningOperation](https://learn.microsoft.com/graph/api/resources/longrunningoperation?view=graph-rest-1.0)
- [microsoftAuthenticatorAuthenticationMethod](https://learn.microsoft.com/graph/api/resources/microsoftauthenticatorauthenticationmethod?view=graph-rest-1.0)
- [passwordAuthenticationMethod](https://learn.microsoft.com/graph/api/resources/passwordauthenticationmethod?view=graph-rest-1.0)
- [passwordlessmicrosoftauthenticatorauthenticationmethod](https://learn.microsoft.com/graph/api/resources/passwordlessmicrosoftauthenticatorauthenticationmethod?view=graph-rest-1.0)
- [phoneAuthenticationMethod](https://learn.microsoft.com/graph/api/resources/phoneauthenticationmethod?view=graph-rest-1.0)
- [platformCredentialAuthenticationMethod](https://learn.microsoft.com/graph/api/resources/platformcredentialauthenticationmethod?view=graph-rest-1.0)
- [qrCode](https://learn.microsoft.com/graph/api/resources/qrcode?view=graph-rest-1.0)
- [qrCodePinAuthenticationMethod](https://learn.microsoft.com/graph/api/resources/qrcodepinauthenticationmethod?view=graph-rest-1.0)
- [softwareOathAuthenticationMethod](https://learn.microsoft.com/graph/api/resources/softwareoathauthenticationmethod?view=graph-rest-1.0)
- [strongAuthenticationRequirements](https://learn.microsoft.com/graph/api/resources/strongauthenticationrequirements?view=graph-rest-1.0)
- [temporaryAccessPassAuthenticationMethod](https://learn.microsoft.com/graph/api/resources/temporaryaccesspassauthenticationmethod?view=graph-rest-1.0)
- [temporaryAccessPassAuthenticationMethodConfiguration](https://learn.microsoft.com/graph/api/resources/temporaryaccesspassauthenticationmethodconfiguration?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
- [windowsHelloForBusinessAuthenticationMethod](https://learn.microsoft.com/graph/api/resources/windowshelloforbusinessauthenticationmethod?view=graph-rest-1.0)
