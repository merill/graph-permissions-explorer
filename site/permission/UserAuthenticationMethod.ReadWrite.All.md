# UserAuthenticationMethod.ReadWrite.All

>  Allows the app to read and write authentication methods of all users in your organization that the signed-in user has access to.                       Authentication methods include things like a user's phone numbers and Authenticator app settings. This                      does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.

Source: https://graphpermissions.merill.net/permission/UserAuthenticationMethod.ReadWrite.All.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Read and write all users' authentication methods 
- Description: Allows the application to read and write authentication methods of all users in your organization, without a signed-in user.                       Authentication methods include things like a user's phone numbers and Authenticator app settings. This                      does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods
- ID: 50483e42-d915-4231-9639-7fdb7fd190e5
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

### Delegated

- Display name: Read and write all users' authentication methods
- Description:  Allows the app to read and write authentication methods of all users in your organization that the signed-in user has access to.                       Authentication methods include things like a user's phone numbers and Authenticator app settings. This                      does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.
- ID: b7887744-6746-4312-813d-72daeaee7e2d
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

## APIs (94)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/directory/authenticationMethodDevices/hardwareOathDevices` | beta | Delegated |  | Policy.ReadWrite.AuthenticationMethod (Delegated) | New-MgBetaDirectoryAuthenticationMethodDeviceHardwareOathDevice |
| PATCH | `/directory/authenticationMethodDevices/hardwareOathDevices` | beta | Delegated |  | Policy.ReadWrite.AuthenticationMethod (Delegated) |  |
| GET | `/identityGovernance/roleManagementAlerts/operations/{id}` | beta | Delegated |  | UserAuthenticationMethod.Read.All (Delegated) | Get-MgBetaIdentityGovernanceRoleManagementAlertOperation |
| GET | `/me/authentication/emailMethods` | v1.0, beta | Application, Delegated | Application | UserAuthMethod-Email.Read (Delegated) | Get-MgUserAuthenticationEmailMethod, Get-MgBetaUserAuthenticationEmailMethod |
| GET | `/me/authentication/emailMethods/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserAuthenticationEmailMethod, Get-MgBetaUserAuthenticationEmailMethod |
| DELETE | `/me/authentication/emailMethods/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgUserAuthenticationEmailMethod, Remove-MgBetaUserAuthenticationEmailMethod |
| GET | `/me/authentication/externalAuthenticationMethods` | v1.0, beta | Application, Delegated |  | UserAuthMethod-External.Read.All (Application), UserAuthMethod-External.Read (Delegated) | Get-MgUserAuthenticationExternalAuthenticationMethod, Get-MgBetaUserAuthenticationExternalAuthenticationMethod |
| GET | `/me/authentication/externalAuthenticationMethods/{id}` | v1.0, beta | Application, Delegated |  | UserAuthMethod-External.Read.All (Application), UserAuthMethod-External.Read (Delegated) | Get-MgUserAuthenticationExternalAuthenticationMethod, Get-MgBetaUserAuthenticationExternalAuthenticationMethod |
| POST | `/me/authentication/fido2Methods` | v1.0 | Application, Delegated |  | UserAuthMethod-Passkey.ReadWrite.All (Application), UserAuthMethod-Passkey.ReadWrite (Delegated) |  |
| GET | `/me/authentication/fido2Methods/{id}` | v1.0, beta | Application, Delegated |  | UserAuthMethod-Passkey.Read.All (Application), UserAuthMethod-Passkey.Read (Delegated) | Get-MgUserAuthenticationFido2Method, Get-MgBetaUserAuthenticationFido2Method |
| DELETE | `/me/authentication/fido2Methods/{id}` | v1.0, beta | Application, Delegated |  | UserAuthMethod-Passkey.ReadWrite.All (Application), UserAuthMethod-Passkey.ReadWrite (Delegated) | Remove-MgUserAuthenticationFido2Method, Remove-MgBetaUserAuthenticationFido2Method |
| GET | `/me/authentication/hardwareOathMethods` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaUserAuthenticationHardwareOathMethod |
| POST | `/me/authentication/hardwareOathMethods` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaUserAuthenticationHardwareOathMethod |
| GET | `/me/authentication/hardwareOathMethods/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaUserAuthenticationHardwareOathMethod |
| DELETE | `/me/authentication/hardwareOathMethods/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaUserAuthenticationHardwareOathMethod |
| POST | `/me/authentication/hardwareOathMethods/{id}/activate` | beta | Application, Delegated | Application, Delegated |  | Initialize-MgBetaUserAuthenticationHardwareOathMethod |
| POST | `/me/authentication/hardwareOathMethods/{id}/deactivate` | beta | Application, Delegated | Application, Delegated |  | Invoke-MgBetaDeactivateUserAuthenticationHardwareOathMethod |
| PUT | `/me/authentication/hardwareOathMethods/{id}/device/assignTo/$ref` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/me/authentication/hardwareOathMethods/assignAndActivate` | beta | Application, Delegated | Application, Delegated |  | Set-MgBetaUserAuthenticationHardwareOathMethodAndActivate |
| POST | `/me/authentication/hardwareOathMethods/assignAndActivateBySerialNumber` | beta | Application, Delegated | Application, Delegated |  | Set-MgBetaUserAuthenticationHardwareOathMethodAndActivateBySerialNumber |
| POST | `/me/authentication/hardwareOathMethods/deactivate` | beta | Application, Delegated | Application | UserAuthMethod-HardwareOATH.ReadWrite (Delegated) |  |
| GET | `/me/authentication/methods` | v1.0, beta | Application, Delegated |  | UserAuthenticationMethod.Read.All (Application), UserAuthenticationMethod.Read (Delegated) | Get-MgUserAuthenticationMethod, Get-MgBetaUserAuthenticationMethod |
| GET | `/me/authentication/methods/{id}` | v1.0, beta | Application, Delegated |  | UserAuthenticationMethod.Read.All (Application), UserAuthenticationMethod.Read (Delegated) | Get-MgUserAuthenticationMethod, Get-MgBetaUserAuthenticationMethod |
| GET | `/me/authentication/microsoftAuthenticatorMethods` | v1.0, beta | Application, Delegated |  | UserAuthenticationMethod.Read.All (Application), UserAuthMethod-MicrosoftAuthApp.Read (Delegated) | Get-MgUserAuthenticationMicrosoftAuthenticatorMethod, Get-MgBetaUserAuthenticationMicrosoftAuthenticatorMethod |
| GET | `/me/authentication/microsoftAuthenticatorMethods/{id}` | v1.0, beta | Application, Delegated | Application | UserAuthMethod-MicrosoftAuthApp.Read (Delegated) | Get-MgUserAuthenticationMicrosoftAuthenticatorMethod, Get-MgBetaUserAuthenticationMicrosoftAuthenticatorMethod |
| DELETE | `/me/authentication/microsoftAuthenticatorMethods/{id}` | v1.0, beta | Application, Delegated | Application | UserAuthenticationMethod.ReadWrite (Delegated) | Remove-MgUserAuthenticationMicrosoftAuthenticatorMethod, Remove-MgBetaUserAuthenticationMicrosoftAuthenticatorMethod |
| GET | `/me/authentication/passwordlessMicrosoftAuthenticatorMethods` | beta | Application, Delegated |  | UserAuthenticationMethod.Read.All (Application), UserAuthMethod-MicrosoftAuthApp.Read (Delegated) | Get-MgBetaUserAuthenticationPasswordlessMicrosoftAuthenticatorMethod |
| GET | `/me/authentication/passwordlessMicrosoftAuthenticatorMethods/{id}` | beta | Application, Delegated | Application | UserAuthMethod-MicrosoftAuthApp.Read (Delegated) | Get-MgBetaUserAuthenticationPasswordlessMicrosoftAuthenticatorMethod |
| DELETE | `/me/authentication/passwordlessMicrosoftAuthenticatorMethods/{id}` | beta | Application, Delegated | Application | UserAuthenticationMethod.ReadWrite (Delegated) | Remove-MgBetaUserAuthenticationPasswordlessMicrosoftAuthenticatorMethod |
| GET | `/me/authentication/passwordMethods` | v1.0, beta | Application, Delegated |  | UserAuthMethod-Password.Read.All (Application), UserAuthMethod-Password.Read (Delegated) | Get-MgUserAuthenticationPasswordMethod, Get-MgBetaUserAuthenticationPasswordMethod |
| GET | `/me/authentication/passwordMethods/{id}` | v1.0, beta | Application, Delegated |  | UserAuthMethod-Password.Read.All (Application), UserAuthMethod-Password.Read (Delegated) | Get-MgUserAuthenticationPasswordMethod, Get-MgBetaUserAuthenticationPasswordMethod |
| GET | `/me/authentication/phoneMethods` | v1.0, beta | Application, Delegated | Application | UserAuthMethod-Phone.Read (Delegated) | Get-MgUserAuthenticationPhoneMethod, Get-MgBetaUserAuthenticationPhoneMethod |
| GET | `/me/authentication/phoneMethods/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserAuthenticationPhoneMethod, Get-MgBetaUserAuthenticationPhoneMethod |
| DELETE | `/me/authentication/phoneMethods/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgUserAuthenticationPhoneMethod, Remove-MgBetaUserAuthenticationPhoneMethod |
| POST | `/me/authentication/phoneMethods/{id}/disableSmsSignIn` | v1.0, beta | Application, Delegated | Application | UserAuthMethod-Phone.ReadWrite (Delegated) | Disable-MgUserAuthenticationPhoneMethodSmsSignIn |
| POST | `/me/authentication/phoneMethods/{id}/enableSmsSignIn` | v1.0, beta | Application, Delegated | Application | UserAuthMethod-Phone.ReadWrite (Delegated) | Enable-MgUserAuthenticationPhoneMethodSmsSignIn |
| GET | `/me/authentication/platformCredentialMethods` | v1.0, beta | Application, Delegated |  | UserAuthenticationMethod.Read.All (Application), UserAuthMethod-PlatformCred.Read (Delegated) | Get-MgUserAuthenticationPlatformCredentialMethod, Get-MgBetaUserAuthenticationPlatformCredentialMethod |
| GET | `/me/authentication/platformCredentialMethods/{id}` | v1.0, beta | Application, Delegated | Application | UserAuthMethod-PlatformCred.Read (Delegated) | Get-MgUserAuthenticationPlatformCredentialMethod, Get-MgBetaUserAuthenticationPlatformCredentialMethod |
| DELETE | `/me/authentication/platformCredentialMethods/{id}` | v1.0, beta | Application, Delegated | Application | UserAuthenticationMethod.ReadWrite (Delegated) | Remove-MgUserAuthenticationPlatformCredentialMethod, Remove-MgBetaUserAuthenticationPlatformCredentialMethod |
| PATCH | `/me/authentication/qrcodepinmethod` | beta | Application, Delegated | Application | UserAuthMethod-QR.ReadWrite (Delegated) |  |
| GET | `/me/authentication/qrCodePinMethod` | beta | Application, Delegated |  | UserAuthMethod-QR.Read.All (Application), UserAuthMethod-QR.Read (Delegated) | Get-MgBetaUserAuthenticationQrCodePinMethod |
| PUT | `/me/authentication/qrCodePinMethod` | v1.0, beta | Application, Delegated | Application | UserAuthMethod-QR.ReadWrite (Delegated) |  |
| DELETE | `/me/authentication/qrCodePinMethod` | beta | Application, Delegated |  | UserAuthMethod-QR.ReadWrite.All (Application), UserAuthMethod-QR.ReadWrite (Delegated) | Remove-MgBetaUserAuthenticationQrCodePinMethod |
| GET | `/me/authentication/qrcodepinmethod/pin` | beta | Application, Delegated | Application | UserAuthMethod-QR.Read (Delegated) | Get-MgBetaUserAuthenticationQrCodePinMethodPin |
| DELETE | `/me/authentication/qrcodepinmethod/pin` | beta | Application, Delegated | Application | UserAuthMethod-QR.ReadWrite (Delegated) | Remove-MgBetaUserAuthenticationQrCodePinMethodPin |
| PATCH | `/me/authentication/qrCodePinMethod/pin` | v1.0, beta | Application, Delegated | Application | UserAuthMethod-QR.ReadWrite (Delegated) | Update-MgBetaUserAuthenticationQrCodePinMethodPin |
| GET | `/me/authentication/qrCodePinMethod/standardQRCode` | v1.0, beta | Application, Delegated | Application | UserAuthMethod-QR.Read (Delegated) | Get-MgBetaUserAuthenticationQrCodePinMethodStandardQrCode |
| PATCH | `/me/authentication/qrCodePinMethod/standardQRCode` | v1.0, beta | Application, Delegated | Application | UserAuthMethod-QR.ReadWrite (Delegated) | Update-MgBetaUserAuthenticationQrCodePinMethodStandardQrCode |
| DELETE | `/me/authentication/qrCodePinMethod/standardQRCode` | v1.0, beta | Application, Delegated | Application | UserAuthMethod-QR.ReadWrite (Delegated) | Remove-MgBetaUserAuthenticationQrCodePinMethodStandardQrCode |
| GET | `/me/authentication/qrCodePinMethod/temporaryQRCode` | v1.0, beta | Application, Delegated | Application | UserAuthMethod-QR.Read (Delegated) | Get-MgBetaUserAuthenticationQrCodePinMethodTemporaryQrCode |
| PATCH | `/me/authentication/qrCodePinMethod/temporaryQRCode` | v1.0, beta | Application, Delegated | Application | UserAuthMethod-QR.ReadWrite (Delegated) | Update-MgBetaUserAuthenticationQrCodePinMethodTemporaryQrCode |
| DELETE | `/me/authentication/qrCodePinMethod/temporaryQRCode` | v1.0, beta | Application, Delegated | Application | UserAuthMethod-QR.ReadWrite (Delegated) | Remove-MgBetaUserAuthenticationQrCodePinMethodTemporaryQrCode |
| GET | `/me/authentication/softwareOathMethods` | v1.0, beta | Application, Delegated |  | UserAuthenticationMethod.Read.All (Application), UserAuthMethod-SoftwareOATH.Read (Delegated) | Get-MgUserAuthenticationSoftwareOathMethod, Get-MgBetaUserAuthenticationSoftwareOathMethod |
| GET | `/me/authentication/softwareOathMethods/{id}` | v1.0, beta | Application, Delegated | Application | UserAuthMethod-SoftwareOATH.Read (Delegated) | Get-MgUserAuthenticationSoftwareOathMethod, Get-MgBetaUserAuthenticationSoftwareOathMethod |
| DELETE | `/me/authentication/softwareOathMethods/{id}` | v1.0, beta | Application, Delegated | Application | UserAuthenticationMethod.ReadWrite (Delegated) | Remove-MgUserAuthenticationSoftwareOathMethod, Remove-MgBetaUserAuthenticationSoftwareOathMethod |
| GET | `/me/authentication/temporaryAccessPassMethods` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgUserAuthenticationTemporaryAccessPassMethod, Get-MgBetaUserAuthenticationTemporaryAccessPassMethod |
| GET | `/me/authentication/temporaryAccessPassMethods/{id}` | v1.0, beta | Application, Delegated | Application | UserAuthMethod-TAP.Read (Delegated) | Get-MgUserAuthenticationTemporaryAccessPassMethod, Get-MgBetaUserAuthenticationTemporaryAccessPassMethod |
| DELETE | `/me/authentication/temporaryAccessPassMethods/{id}` | v1.0, beta | Application, Delegated | Application | UserAuthMethod-TAP.ReadWrite (Delegated) | Remove-MgUserAuthenticationTemporaryAccessPassMethod, Remove-MgBetaUserAuthenticationTemporaryAccessPassMethod |
| GET | `/me/authentication/windowsHelloForBusinessMethods` | v1.0, beta | Application, Delegated |  | UserAuthenticationMethod.Read.All (Application), UserAuthMethod-WindowsHello.Read (Delegated) | Get-MgUserAuthenticationWindowsHelloForBusinessMethod, Get-MgBetaUserAuthenticationWindowsHelloForBusinessMethod |
| GET | `/me/authentication/windowsHelloForBusinessMethods/{id}` | v1.0, beta | Application, Delegated | Application | UserAuthMethod-WindowsHello.Read (Delegated) | Get-MgUserAuthenticationWindowsHelloForBusinessMethod, Get-MgBetaUserAuthenticationWindowsHelloForBusinessMethod |
| DELETE | `/me/authentication/windowsHelloForBusinessMethods/{id}` | v1.0, beta | Application, Delegated | Application | UserAuthenticationMethod.ReadWrite (Delegated) | Remove-MgUserAuthenticationWindowsHelloForBusinessMethod, Remove-MgBetaUserAuthenticationWindowsHelloForBusinessMethod |
| POST | `/users/{id}/authentication/emailMethods` | v1.0, beta | Application, Delegated | Application | UserAuthMethod-Email.ReadWrite (Delegated) | New-MgUserAuthenticationEmailMethod, New-MgBetaUserAuthenticationEmailMethod |
| PATCH | `/users/{id}/authentication/emailMethods/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgUserAuthenticationEmailMethod, Update-MgBetaUserAuthenticationEmailMethod |
| POST | `/users/{id}/authentication/externalAuthenticationMethods` | v1.0, beta | Application, Delegated |  | UserAuthMethod-External.ReadWrite.All (Application), UserAuthMethod-External.ReadWrite (Delegated) | New-MgUserAuthenticationExternalAuthenticationMethod, New-MgBetaUserAuthenticationExternalAuthenticationMethod |
| DELETE | `/users/{id}/authentication/externalauthenticationmethods/{id}` | v1.0, beta | Application, Delegated |  | UserAuthMethod-External.ReadWrite.All (Application), UserAuthMethod-External.ReadWrite (Delegated) | Remove-MgUserAuthenticationExternalAuthenticationMethod, Remove-MgBetaUserAuthenticationExternalAuthenticationMethod |
| DELETE | `/users/{id}/authentication/externalAuthenticationMethods/{id}/$ref` | v1.0, beta | Application, Delegated |  | UserAuthMethod-External.ReadWrite.All (Application), UserAuthMethod-External.ReadWrite (Delegated) |  |
| GET | `/users/{id}/authentication/federatedIdentityCredentialMethods` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/users/{id}/authentication/federatedIdentityCredentialMethods` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/authentication/federatedIdentityCredentialMethods/{id}` | v1.0, beta | Application, Delegated | Application | UserAuthenticationMethod.Read (Delegated) |  |
| DELETE | `/users/{id}/authentication/federatedIdentityCredentialMethods/{id}` | v1.0, beta | Application, Delegated | Application | UserAuthenticationMethod.ReadWrite (Delegated) |  |
| POST | `/users/{id}/authentication/fido2Methods` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/users/{id}/authentication/fido2Methods/{id}` | v1.0, beta | Application, Delegated |  | UserAuthMethod-Passkey.ReadWrite.All (Application), UserAuthMethod-Passkey.ReadWrite (Delegated) |  |
| GET | `/users/{id}/authentication/fido2Methods/creationOptions` | v1.0 | Application, Delegated |  | UserAuthMethod-Passkey.ReadWrite.All (Application), UserAuthMethod-Passkey.ReadWrite (Delegated) | Invoke-MgCreationUserAuthenticationFido2MethodOption |
| GET | `/users/{id}/authentication/fido2Methods/creationOptions(challengeTimeoutInMinutes={id})` | beta | Application, Delegated | Application, Delegated |  | Invoke-MgBetaCreationUserAuthenticationFido2MethodOption |
| GET | `/users/{id}/authentication/methods/{id}` | beta | Application, Delegated |  | UserAuthenticationMethod.Read.All (Application), UserAuthenticationMethod.Read (Delegated) | Get-MgBetaUserAuthenticationMethod |
| PUT | `/users/{id}/authentication/methods/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/users/{id}/authentication/methods/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/users/{id}/authentication/methods/{id}/disablesmssignin` | beta | Delegated | Delegated |  | Disable-MgBetaUserAuthenticationMethodSmsSignIn |
| POST | `/users/{id}/authentication/methods/{id}/enablesmssignin` | beta | Delegated | Delegated |  | Enable-MgBetaUserAuthenticationMethodSmsSignIn |
| POST | `/users/{id}/authentication/methods/{id}/resetPassword` | v1.0, beta | Delegated | Delegated |  | Reset-MgUserAuthenticationMethodPassword, Reset-MgBetaUserAuthenticationMethodPassword |
| GET | `/users/{id}/authentication/operations/{id}` | v1.0 | Delegated |  | UserAuthenticationMethod.Read.All (Delegated) | Get-MgUserAuthenticationOperation |
| POST | `/users/{id}/authentication/passwordmethods/{id}/resetpassword` | v1.0, beta | Delegated |  | UserAuthMethod-Password.ReadWrite.All (Delegated) |  |
| POST | `/users/{id}/authentication/phoneMethods` | v1.0, beta | Application, Delegated | Application | UserAuthMethod-Phone.ReadWrite (Delegated) | New-MgUserAuthenticationPhoneMethod, New-MgBetaUserAuthenticationPhoneMethod |
| PUT | `/users/{id}/authentication/phonemethods/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| PATCH | `/users/{id}/authentication/phoneMethods/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgUserAuthenticationPhoneMethod, Update-MgBetaUserAuthenticationPhoneMethod |
| GET | `/users/{id}/authentication/qrCodePinMethod` | v1.0 | Application, Delegated | Application | UserAuthMethod-QR.Read (Delegated) |  |
| DELETE | `/users/{id}/authentication/qrCodePinMethod` | v1.0 | Application, Delegated | Application | UserAuthMethod-QR.ReadWrite (Delegated) |  |
| GET | `/users/{id}/authentication/resourceAccountKeyAuthenticationMethods` | v1.0, beta | Application, Delegated |  | UserAuthMethod-ResourceKey.Read.All (Application) | Get-MgBetaUserAuthenticationResourceAccountKeyAuthenticationMethod |
| GET | `/users/{id}/authentication/resourceAccountKeyAuthenticationMethods/{id}` | v1.0, beta | Application, Delegated |  | UserAuthMethod-ResourceKey.Read.All (Application) | Get-MgBetaUserAuthenticationResourceAccountKeyAuthenticationMethod |
| DELETE | `/users/{id}/authentication/resourceAccountKeyAuthenticationMethods/{id}` | v1.0, beta | Application, Delegated |  | UserAuthMethod-ResourceKey.ReadWrite.All (Application) | Remove-MgBetaUserAuthenticationResourceAccountKeyAuthenticationMethod |
| GET | `/users/{id}/authentication/resourcekeyauthenticationmethods/{id}` | v1.0, beta | Application, Delegated |  | UserAuthMethod-ResourceKey.Read.All (Application) |  |
| DELETE | `/users/{id}/authentication/resourcekeyauthenticationmethods/{id}` | v1.0, beta | Application, Delegated |  | UserAuthMethod-ResourceKey.ReadWrite.All (Application) |  |
| PATCH | `/users/{id}/authentication/signInPreferences` | beta | Application, Delegated |  | Policy.ReadWrite.AuthenticationMethod (Application), UserAuthenticationMethod.ReadWrite (Delegated) | Update-MgBetaUserAuthenticationSignInPreference |
| POST | `/users/{id}/authentication/temporaryAccessPassMethods` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgUserAuthenticationTemporaryAccessPassMethod, New-MgBetaUserAuthenticationTemporaryAccessPassMethod |

## Data it exposes

- [authenticationMethod](https://learn.microsoft.com/graph/api/resources/authenticationmethod?view=graph-rest-1.0)
- [authenticationmethods-overview](https://learn.microsoft.com/graph/api/resources/authenticationmethods-overview?view=graph-rest-1.0)
- [authenticationmethods-usage-insights-overview](https://learn.microsoft.com/graph/api/resources/authenticationmethods-usage-insights-overview?view=graph-rest-1.0)
- [emailAuthenticationMethod](https://learn.microsoft.com/graph/api/resources/emailauthenticationmethod?view=graph-rest-1.0)
- [externalAuthenticationMethod](https://learn.microsoft.com/graph/api/resources/externalauthenticationmethod?view=graph-rest-1.0)
- [fido2AuthenticationMethod](https://learn.microsoft.com/graph/api/resources/fido2authenticationmethod?view=graph-rest-1.0)
- [hardwareOathAuthenticationMethod](https://learn.microsoft.com/graph/api/resources/hardwareoathauthenticationmethod?view=graph-rest-1.0)
- [hardwareOathTokenAuthenticationMethodDevice](https://learn.microsoft.com/graph/api/resources/hardwareoathtokenauthenticationmethoddevice?view=graph-rest-1.0)
- [identity](https://learn.microsoft.com/graph/api/resources/identity?view=graph-rest-1.0)
- [longRunningOperation](https://learn.microsoft.com/graph/api/resources/longrunningoperation?view=graph-rest-1.0)
- [microsoftAuthenticatorAuthenticationMethod](https://learn.microsoft.com/graph/api/resources/microsoftauthenticatorauthenticationmethod?view=graph-rest-1.0)
- [passwordAuthenticationMethod](https://learn.microsoft.com/graph/api/resources/passwordauthenticationmethod?view=graph-rest-1.0)
- [passwordlessmicrosoftauthenticatorauthenticationmethod](https://learn.microsoft.com/graph/api/resources/passwordlessmicrosoftauthenticatorauthenticationmethod?view=graph-rest-1.0)
- [passwordResetResponse](https://learn.microsoft.com/graph/api/resources/passwordresetresponse?view=graph-rest-1.0)
- [phoneAuthenticationMethod](https://learn.microsoft.com/graph/api/resources/phoneauthenticationmethod?view=graph-rest-1.0)
- [platformCredentialAuthenticationMethod](https://learn.microsoft.com/graph/api/resources/platformcredentialauthenticationmethod?view=graph-rest-1.0)
- [qrCode](https://learn.microsoft.com/graph/api/resources/qrcode?view=graph-rest-1.0)
- [qrCodePinAuthenticationMethod](https://learn.microsoft.com/graph/api/resources/qrcodepinauthenticationmethod?view=graph-rest-1.0)
- [qrPin](https://learn.microsoft.com/graph/api/resources/qrpin?view=graph-rest-1.0)
- [resourceAccountKeyAuthenticationMethod](https://learn.microsoft.com/graph/api/resources/resourceaccountkeyauthenticationmethod?view=graph-rest-1.0)
- [softwareOathAuthenticationMethod](https://learn.microsoft.com/graph/api/resources/softwareoathauthenticationmethod?view=graph-rest-1.0)
- [strongAuthenticationRequirements](https://learn.microsoft.com/graph/api/resources/strongauthenticationrequirements?view=graph-rest-1.0)
- [temporaryAccessPassAuthenticationMethod](https://learn.microsoft.com/graph/api/resources/temporaryaccesspassauthenticationmethod?view=graph-rest-1.0)
- [temporaryAccessPassAuthenticationMethodConfiguration](https://learn.microsoft.com/graph/api/resources/temporaryaccesspassauthenticationmethodconfiguration?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
- [webauthnCredentialCreationOptions](https://learn.microsoft.com/graph/api/resources/webauthncredentialcreationoptions?view=graph-rest-1.0)
- [webauthnPublicKeyCredential](https://learn.microsoft.com/graph/api/resources/webauthnpublickeycredential?view=graph-rest-1.0)
- [windowsHelloForBusinessAuthenticationMethod](https://learn.microsoft.com/graph/api/resources/windowshelloforbusinessauthenticationmethod?view=graph-rest-1.0)
