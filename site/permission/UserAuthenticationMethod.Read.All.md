# UserAuthenticationMethod.Read.All

> Allows the app to read authentication methods of all users in your organization that the signed-in user has access to. Authentication methods include things like a user’s phone numbers and Authenticator app settings. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.

Source: https://graphpermissions.merill.net/permission/UserAuthenticationMethod.Read.All.html
Last changed: 2026-12-16 (4 APIs added)
Data checked: 2026-12-19

## Permission types

### Application

- Display name: Read all users' authentication methods
- Description: Allows the app to read authentication methods of all users in your organization, without a signed-in user. Authentication methods include things like a user’s phone numbers and Authenticator app settings. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.
- ID: 38d9df27-64da-44fd-b7c5-a6fbac20248f
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read all users' authentication methods
- Description: Allows the app to read authentication methods of all users in your organization that the signed-in user has access to. Authentication methods include things like a user’s phone numbers and Authenticator app settings. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.
- ID: aec28ec7-4d02-4e8c-b864-50163aea77eb
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (71)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/identityGovernance/roleManagementAlerts/operations/{id}` | beta | Delegated | Delegated |  | Get-MgBetaIdentityGovernanceRoleManagementAlertOperation |
| GET | `/me/authentication/applicationPushMethods` | v1.0, beta | Application, Delegated | Application | UserAuthenticationMethod.Read (Delegated) |  |
| GET | `/me/authentication/applicationPushMethods/{id}` | v1.0, beta | Application, Delegated | Application | UserAuthenticationMethod.Read (Delegated) |  |
| GET | `/me/authentication/emailMethods` | v1.0, beta | Application, Delegated | Application | UserAuthMethod-Email.Read (Delegated) | Get-MgUserAuthenticationEmailMethod, Get-MgBetaUserAuthenticationEmailMethod |
| GET | `/me/authentication/emailMethods/{id}` | v1.0, beta | Application, Delegated | Application | UserAuthMethod-Email.Read (Delegated) | Get-MgUserAuthenticationEmailMethod, Get-MgBetaUserAuthenticationEmailMethod |
| GET | `/me/authentication/externalAuthenticationMethods` | v1.0, beta | Application, Delegated |  | UserAuthMethod-External.Read.All (Application), UserAuthMethod-External.Read (Delegated) | Get-MgUserAuthenticationExternalAuthenticationMethod, Get-MgBetaUserAuthenticationExternalAuthenticationMethod |
| GET | `/me/authentication/externalAuthenticationMethods/{id}` | v1.0, beta | Application, Delegated |  | UserAuthMethod-External.Read.All (Application), UserAuthMethod-External.Read (Delegated) | Get-MgUserAuthenticationExternalAuthenticationMethod, Get-MgBetaUserAuthenticationExternalAuthenticationMethod |
| GET | `/me/authentication/fido2Methods/{id}` | v1.0, beta | Application, Delegated |  | UserAuthMethod-Passkey.Read.All (Application), UserAuthMethod-Passkey.Read (Delegated) | Get-MgUserAuthenticationFido2Method, Get-MgBetaUserAuthenticationFido2Method |
| GET | `/me/authentication/hardwareOathMethods` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaUserAuthenticationHardwareOathMethod |
| GET | `/me/authentication/hardwareOathMethods/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaUserAuthenticationHardwareOathMethod |
| GET | `/me/authentication/methods` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserAuthenticationMethod, Get-MgBetaUserAuthenticationMethod |
| GET | `/me/authentication/methods/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserAuthenticationMethod, Get-MgBetaUserAuthenticationMethod |
| GET | `/me/authentication/microsoftAuthenticatorMethods` | v1.0, beta | Application, Delegated | Application | UserAuthMethod-MicrosoftAuthApp.Read (Delegated) | Get-MgUserAuthenticationMicrosoftAuthenticatorMethod, Get-MgBetaUserAuthenticationMicrosoftAuthenticatorMethod |
| GET | `/me/authentication/microsoftAuthenticatorMethods/{id}` | v1.0, beta | Application, Delegated | Application | UserAuthMethod-MicrosoftAuthApp.Read (Delegated) | Get-MgUserAuthenticationMicrosoftAuthenticatorMethod, Get-MgBetaUserAuthenticationMicrosoftAuthenticatorMethod |
| GET | `/me/authentication/passwordlessMicrosoftAuthenticatorMethods` | beta | Application, Delegated | Application | UserAuthMethod-MicrosoftAuthApp.Read (Delegated) | Get-MgBetaUserAuthenticationPasswordlessMicrosoftAuthenticatorMethod |
| GET | `/me/authentication/passwordlessMicrosoftAuthenticatorMethods/{id}` | beta | Application, Delegated | Application | UserAuthMethod-MicrosoftAuthApp.Read (Delegated) | Get-MgBetaUserAuthenticationPasswordlessMicrosoftAuthenticatorMethod |
| GET | `/me/authentication/passwordMethods` | v1.0, beta | Application, Delegated | Application | UserAuthMethod-Password.Read (Delegated) | Get-MgUserAuthenticationPasswordMethod, Get-MgBetaUserAuthenticationPasswordMethod |
| GET | `/me/authentication/passwordMethods/{id}` | v1.0, beta | Application, Delegated | Application | UserAuthMethod-Password.Read (Delegated) | Get-MgUserAuthenticationPasswordMethod, Get-MgBetaUserAuthenticationPasswordMethod |
| GET | `/me/authentication/phoneMethods` | v1.0, beta | Application, Delegated | Application | UserAuthMethod-Phone.Read (Delegated) | Get-MgUserAuthenticationPhoneMethod, Get-MgBetaUserAuthenticationPhoneMethod |
| GET | `/me/authentication/phoneMethods/{id}` | v1.0, beta | Application, Delegated | Application | UserAuthMethod-Phone.Read (Delegated) | Get-MgUserAuthenticationPhoneMethod, Get-MgBetaUserAuthenticationPhoneMethod |
| GET | `/me/authentication/platformCredentialMethods` | v1.0, beta | Application, Delegated | Application | UserAuthMethod-PlatformCred.Read (Delegated) | Get-MgUserAuthenticationPlatformCredentialMethod, Get-MgBetaUserAuthenticationPlatformCredentialMethod |
| GET | `/me/authentication/platformCredentialMethods/{id}` | v1.0, beta | Application, Delegated | Application | UserAuthMethod-PlatformCred.Read (Delegated) | Get-MgUserAuthenticationPlatformCredentialMethod, Get-MgBetaUserAuthenticationPlatformCredentialMethod |
| GET | `/me/authentication/qrCodePinMethod` | beta | Application, Delegated | Application | UserAuthMethod-QR.Read (Delegated) | Get-MgBetaUserAuthenticationQrCodePinMethod |
| GET | `/me/authentication/qrcodepinmethod/pin` | beta | Application, Delegated | Application | UserAuthMethod-QR.Read (Delegated) | Get-MgBetaUserAuthenticationQrCodePinMethodPin |
| GET | `/me/authentication/qrCodePinMethod/standardQRCode` | v1.0, beta | Application, Delegated | Application | UserAuthMethod-QR.Read (Delegated) | Get-MgBetaUserAuthenticationQrCodePinMethodStandardQrCode |
| GET | `/me/authentication/qrCodePinMethod/temporaryQRCode` | v1.0, beta | Application, Delegated | Application | UserAuthMethod-QR.Read (Delegated) | Get-MgBetaUserAuthenticationQrCodePinMethodTemporaryQrCode |
| GET | `/me/authentication/softwareOathMethods` | v1.0, beta | Application, Delegated | Application | UserAuthMethod-SoftwareOATH.Read (Delegated) | Get-MgUserAuthenticationSoftwareOathMethod, Get-MgBetaUserAuthenticationSoftwareOathMethod |
| GET | `/me/authentication/softwareOathMethods/{id}` | v1.0, beta | Application, Delegated | Application | UserAuthMethod-SoftwareOATH.Read (Delegated) | Get-MgUserAuthenticationSoftwareOathMethod, Get-MgBetaUserAuthenticationSoftwareOathMethod |
| GET | `/me/authentication/temporaryAccessPassMethods` | v1.0, beta | Application, Delegated | Application | UserAuthMethod-TAP.Read (Delegated) | Get-MgUserAuthenticationTemporaryAccessPassMethod, Get-MgBetaUserAuthenticationTemporaryAccessPassMethod |
| GET | `/me/authentication/temporaryAccessPassMethods/{id}` | v1.0, beta | Application, Delegated | Application | UserAuthMethod-TAP.Read (Delegated) | Get-MgUserAuthenticationTemporaryAccessPassMethod, Get-MgBetaUserAuthenticationTemporaryAccessPassMethod |
| GET | `/me/authentication/windowsHelloForBusinessMethods` | v1.0, beta | Application, Delegated | Application | UserAuthMethod-WindowsHello.Read (Delegated) | Get-MgUserAuthenticationWindowsHelloForBusinessMethod, Get-MgBetaUserAuthenticationWindowsHelloForBusinessMethod |
| GET | `/me/authentication/windowsHelloForBusinessMethods/{id}` | v1.0, beta | Application, Delegated | Application | UserAuthMethod-WindowsHello.Read (Delegated) | Get-MgUserAuthenticationWindowsHelloForBusinessMethod, Get-MgBetaUserAuthenticationWindowsHelloForBusinessMethod |
| GET | `/users/{id}/authentication/applicationPushMethods` | v1.0, beta | Application, Delegated |  | UserAuthenticationMethod.Read (Delegated) |  |
| GET | `/users/{id}/authentication/applicationPushMethods/{id}` | v1.0, beta | Application, Delegated |  | UserAuthenticationMethod.Read (Delegated) |  |
| GET | `/users/{id}/authentication/emailmethods` | v1.0, beta | Application, Delegated |  | UserAuthMethod-Email.Read.All (Application), UserAuthMethod-Email.Read (Delegated) | Get-MgUserAuthenticationEmailMethod, Get-MgBetaUserAuthenticationEmailMethod |
| GET | `/users/{id}/authentication/emailmethods/{id}` | v1.0, beta | Application, Delegated |  | UserAuthMethod-Email.Read.All (Application), UserAuthMethod-Email.Read (Delegated) | Get-MgUserAuthenticationEmailMethod, Get-MgBetaUserAuthenticationEmailMethod |
| GET | `/users/{id}/authentication/externalauthenticationmethods` | v1.0, beta | Application, Delegated |  | UserAuthMethod-External.Read.All (Application), UserAuthMethod-External.Read (Delegated) | Get-MgUserAuthenticationExternalAuthenticationMethod, Get-MgBetaUserAuthenticationExternalAuthenticationMethod |
| GET | `/users/{id}/authentication/externalauthenticationmethods/{id}` | v1.0, beta | Application, Delegated |  | UserAuthMethod-External.Read.All (Application), UserAuthMethod-External.Read (Delegated) | Get-MgUserAuthenticationExternalAuthenticationMethod, Get-MgBetaUserAuthenticationExternalAuthenticationMethod |
| GET | `/users/{id}/authentication/federatedIdentityCredentialMethods` | v1.0, beta | Application, Delegated | Application | UserAuthenticationMethod.Read (Delegated) |  |
| GET | `/users/{id}/authentication/federatedIdentityCredentialMethods/{id}` | v1.0, beta | Application, Delegated | Application | UserAuthenticationMethod.Read (Delegated) |  |
| GET | `/users/{id}/authentication/fido2Methods/{id}` | v1.0, beta | Application, Delegated |  | UserAuthMethod-Passkey.Read.All (Application), UserAuthMethod-Passkey.Read (Delegated) | Get-MgUserAuthenticationFido2Method, Get-MgBetaUserAuthenticationFido2Method |
| GET | `/users/{id}/authentication/hardwareOathMethods` | beta | Application, Delegated |  | UserAuthMethod-HardwareOATH.Read.All (Application), UserAuthMethod-HardwareOATH.Read (Delegated) | Get-MgBetaUserAuthenticationHardwareOathMethod |
| GET | `/users/{id}/authentication/hardwareOathMethods/{id}` | beta | Application, Delegated |  | UserAuthMethod-HardwareOATH.Read.All (Application), UserAuthMethod-HardwareOATH.Read (Delegated) | Get-MgBetaUserAuthenticationHardwareOathMethod |
| GET | `/users/{id}/authentication/methods` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserAuthenticationMethod, Get-MgBetaUserAuthenticationMethod |
| GET | `/users/{id}/authentication/methods/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaUserAuthenticationMethod |
| GET | `/users/{id}/authentication/microsoftauthenticatormethods` | v1.0, beta | Application, Delegated |  | UserAuthMethod-MicrosoftAuthApp.Read.All (Application), UserAuthMethod-MicrosoftAuthApp.Read (Delegated) | Get-MgUserAuthenticationMicrosoftAuthenticatorMethod, Get-MgBetaUserAuthenticationMicrosoftAuthenticatorMethod |
| GET | `/users/{id}/authentication/microsoftauthenticatormethods/{id}` | v1.0, beta | Application, Delegated |  | UserAuthMethod-MicrosoftAuthApp.Read.All (Application), UserAuthMethod-MicrosoftAuthApp.Read (Delegated) | Get-MgUserAuthenticationMicrosoftAuthenticatorMethod, Get-MgBetaUserAuthenticationMicrosoftAuthenticatorMethod |
| GET | `/users/{id}/authentication/operations/{id}` | v1.0 | Delegated | Delegated |  | Get-MgUserAuthenticationOperation |
| GET | `/users/{id}/authentication/passwordlessmicrosoftauthenticatormethods` | beta | Application, Delegated |  | UserAuthMethod-MicrosoftAuthApp.Read.All (Application), UserAuthMethod-MicrosoftAuthApp.Read (Delegated) | Get-MgBetaUserAuthenticationPasswordlessMicrosoftAuthenticatorMethod |
| GET | `/users/{id}/authentication/passwordlessmicrosoftauthenticatormethods/{id}` | beta | Application, Delegated |  | UserAuthMethod-MicrosoftAuthApp.Read.All (Application), UserAuthMethod-MicrosoftAuthApp.Read (Delegated) | Get-MgBetaUserAuthenticationPasswordlessMicrosoftAuthenticatorMethod |
| GET | `/users/{id}/authentication/passwordmethods` | v1.0, beta | Application, Delegated |  | UserAuthMethod-Password.Read.All (Application), UserAuthMethod-Password.Read (Delegated) | Get-MgUserAuthenticationPasswordMethod, Get-MgBetaUserAuthenticationPasswordMethod |
| GET | `/users/{id}/authentication/passwordmethods/{id}` | v1.0, beta | Application, Delegated |  | UserAuthMethod-Password.Read.All (Application), UserAuthMethod-Password.Read (Delegated) | Get-MgUserAuthenticationPasswordMethod, Get-MgBetaUserAuthenticationPasswordMethod |
| GET | `/users/{id}/authentication/phonemethods` | v1.0, beta | Application, Delegated |  | UserAuthMethod-Phone.Read.All (Application), UserAuthMethod-Phone.Read (Delegated) | Get-MgUserAuthenticationPhoneMethod, Get-MgBetaUserAuthenticationPhoneMethod |
| GET | `/users/{id}/authentication/phonemethods/{id}` | v1.0, beta | Application, Delegated |  | UserAuthMethod-Phone.Read.All (Application), UserAuthMethod-Phone.Read (Delegated) | Get-MgUserAuthenticationPhoneMethod, Get-MgBetaUserAuthenticationPhoneMethod |
| GET | `/users/{id}/authentication/platformCredentialMethods` | v1.0, beta | Application, Delegated |  | UserAuthMethod-PlatformCred.Read.All (Application), UserAuthMethod-PlatformCred.Read (Delegated) | Get-MgUserAuthenticationPlatformCredentialMethod, Get-MgBetaUserAuthenticationPlatformCredentialMethod |
| GET | `/users/{id}/authentication/platformCredentialMethods/{id}` | v1.0, beta | Application, Delegated |  | UserAuthMethod-PlatformCred.Read.All (Application), UserAuthMethod-PlatformCred.Read (Delegated) | Get-MgUserAuthenticationPlatformCredentialMethod, Get-MgBetaUserAuthenticationPlatformCredentialMethod |
| GET | `/users/{id}/authentication/qrCodePinMethod` | v1.0 | Application, Delegated |  | UserAuthMethod-QR.Read.All (Application), UserAuthMethod-QR.Read (Delegated) |  |
| GET | `/users/{id}/authentication/qrcodepinmethod/pin` | beta | Application, Delegated |  | UserAuthMethod-QR.Read.All (Application), UserAuthMethod-QR.Read (Delegated) | Get-MgBetaUserAuthenticationQrCodePinMethodPin |
| GET | `/users/{id}/authentication/qrcodepinmethod/standardqrcode` | beta | Application, Delegated |  | UserAuthMethod-QR.Read.All (Application), UserAuthMethod-QR.Read (Delegated) | Get-MgBetaUserAuthenticationQrCodePinMethodStandardQrCode |
| GET | `/users/{id}/authentication/qrcodepinmethod/temporaryqrcode` | beta | Application, Delegated |  | UserAuthMethod-QR.Read.All (Application), UserAuthMethod-QR.Read (Delegated) | Get-MgBetaUserAuthenticationQrCodePinMethodTemporaryQrCode |
| GET | `/users/{id}/authentication/resourceAccountKeyAuthenticationMethods` | v1.0, beta | Application, Delegated |  | UserAuthMethod-ResourceKey.Read.All (Application) | Get-MgUserAuthenticationResourceAccountKeyAuthenticationMethod, Get-MgBetaUserAuthenticationResourceAccountKeyAuthenticationMethod |
| GET | `/users/{id}/authentication/resourceAccountKeyAuthenticationMethods/{id}` | v1.0, beta | Application, Delegated |  | UserAuthMethod-ResourceKey.Read.All (Application) | Get-MgUserAuthenticationResourceAccountKeyAuthenticationMethod, Get-MgBetaUserAuthenticationResourceAccountKeyAuthenticationMethod |
| GET | `/users/{id}/authentication/resourcekeyauthenticationmethods` | v1.0, beta | Application, Delegated |  | UserAuthMethod-ResourceKey.Read.All (Application) |  |
| GET | `/users/{id}/authentication/resourcekeyauthenticationmethods/{id}` | v1.0, beta | Application, Delegated |  | UserAuthMethod-ResourceKey.Read.All (Application) |  |
| GET | `/users/{id}/authentication/softwareoathmethods` | v1.0, beta | Application, Delegated |  | UserAuthMethod-SoftwareOATH.Read.All (Application), UserAuthMethod-SoftwareOATH.Read (Delegated) | Get-MgUserAuthenticationSoftwareOathMethod, Get-MgBetaUserAuthenticationSoftwareOathMethod |
| GET | `/users/{id}/authentication/softwareoathmethods/{id}` | v1.0, beta | Application, Delegated |  | UserAuthMethod-SoftwareOATH.Read.All (Application), UserAuthMethod-SoftwareOATH.Read (Delegated) | Get-MgUserAuthenticationSoftwareOathMethod, Get-MgBetaUserAuthenticationSoftwareOathMethod |
| GET | `/users/{id}/authentication/temporaryaccesspassmethods` | v1.0, beta | Application, Delegated |  | UserAuthMethod-TAP.Read.All (Application), UserAuthMethod-TAP.Read (Delegated) | Get-MgUserAuthenticationTemporaryAccessPassMethod, Get-MgBetaUserAuthenticationTemporaryAccessPassMethod |
| POST | `/users/{id}/authentication/temporaryAccessPassMethods` | v1.0, beta | Application, Delegated |  | UserAuthMethod-TAP.Read.All (Application), UserAuthMethod-TAP.Read (Delegated) | New-MgUserAuthenticationTemporaryAccessPassMethod, New-MgBetaUserAuthenticationTemporaryAccessPassMethod |
| GET | `/users/{id}/authentication/temporaryaccesspassmethods/{id}` | v1.0, beta | Application, Delegated |  | UserAuthMethod-TAP.Read.All (Application), UserAuthMethod-TAP.Read (Delegated) | Get-MgUserAuthenticationTemporaryAccessPassMethod, Get-MgBetaUserAuthenticationTemporaryAccessPassMethod |
| GET | `/users/{id}/authentication/windowshelloforbusinessmethods` | v1.0, beta | Application, Delegated |  | UserAuthMethod-WindowsHello.Read.All (Application), UserAuthMethod-WindowsHello.Read (Delegated) | Get-MgUserAuthenticationWindowsHelloForBusinessMethod, Get-MgBetaUserAuthenticationWindowsHelloForBusinessMethod |
| GET | `/users/{id}/authentication/windowshelloforbusinessmethods/{id}` | v1.0, beta | Application, Delegated |  | UserAuthMethod-WindowsHello.Read.All (Application), UserAuthMethod-WindowsHello.Read (Delegated) | Get-MgUserAuthenticationWindowsHelloForBusinessMethod, Get-MgBetaUserAuthenticationWindowsHelloForBusinessMethod |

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
- [resourceAccountKeyAuthenticationMethod](https://learn.microsoft.com/graph/api/resources/resourceaccountkeyauthenticationmethod?view=graph-rest-1.0)
- [softwareOathAuthenticationMethod](https://learn.microsoft.com/graph/api/resources/softwareoathauthenticationmethod?view=graph-rest-1.0)
- [temporaryAccessPassAuthenticationMethod](https://learn.microsoft.com/graph/api/resources/temporaryaccesspassauthenticationmethod?view=graph-rest-1.0)
- [temporaryAccessPassAuthenticationMethodConfiguration](https://learn.microsoft.com/graph/api/resources/temporaryaccesspassauthenticationmethodconfiguration?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
- [windowsHelloForBusinessAuthenticationMethod](https://learn.microsoft.com/graph/api/resources/windowshelloforbusinessauthenticationmethod?view=graph-rest-1.0)
